# Tóm tắt Công nghệ Toàn Dự án — Ôn bảo vệ (Tối đa 2 trang)

> Tổng hợp ngắn gọn **toàn bộ công nghệ** theo báo cáo [Xây dựng AI Agent tư vấn chọn xe điện theo nhu cầu và ngân sách.docx](./Xây%20dựng%20AI%20Agent%20tư%20vấn%20chọn%20xe%20điện%20theo%20nhu%20cầu%20và%20ngân%20sách.docx) và cấu hình triển khai `docker-compose.yml` của đồ án **V-Showroom**.

---

## 1. Kiến trúc công nghệ tổng thể

```text
Trình duyệt (React + TypeScript SPA, Vite, React Router, Zustand)
    │  REST API + SSE (JWT qua Header)
    ▼
Reverse Proxy (Nginx ở Docker cục bộ / Caddy HTTPS trên AWS EC2)
    ▼
Backend FastAPI (Python, Pydantic, SQLAlchemy, LangGraph Agent, LightGBM)
    ├──► LLM API (GPT-4o mini tham chiếu; dự phòng Gemini 2.5 Flash)
    ├──► Retrieval / RAG (BM25 + Vector Cosine; tùy chọn BGE-M3 + Qdrant)
    ├──► PostgreSQL 16 (Dữ liệu nghiệp vụ chính, ACID, JSON) ◄── Alembic
    └──► Redis 7 (Cache-Aside & Rate Limit; có fallback bộ nhớ)
```

---

## 2. Nhóm công nghệ theo từng tầng

### A. Trí tuệ nhân tạo (AI Agent, RAG & ML)
| Công nghệ | Vai trò | Lý do chọn & điểm cần nhớ |
| :--- | :--- | :--- |
| **LLM qua API** (*GPT-4o mini* mặc định; *Gemini 2.5 Flash* dự phòng) | Hiểu tiếng Việt tự nhiên, trích xuất nhu cầu & diễn đạt phản hồi | Không tốn hạ tầng GPU và chưa có tập hội thoại tiếng Việt chuẩn để tinh chỉnh cục bộ (LoRA). **GPT-4o mini** chi phí thấp (0,15 / 0,60 USD/triệu token), ổn định hơn thử nghiệm khác; tách lớp provider để dễ đổi mô hình. *Giá, thông số, TCO không để LLM tự bịa mà lấy từ DB/công cụ.* |
| **LangGraph** | Điều phối hội thoại theo đồ thị trạng thái (`StateGraph`) | Kết hợp **State, Node, Edge, Conditional Edge** (9 nút từ kiểm tra đầu vào → nhận diện ý định → trích xuất → hỏi bổ sung/xác nhận → truy xuất → gợi ý → phản hồi). Kiểm soát chặt thứ tự nghiệp vụ hơn việc để LLM tự do quyết định. |
| **RAG & Hybrid Search** (*BM25 + Cosine Vector*) | Truy xuất thông tin kết hợp từ khóa & tương đồng vector | **BM25** bắt chính xác tên xe/thuật ngữ; **vector** đối chiếu cách diễn đạt. Mặc định dùng chỉ mục trong bộ nhớ (`HashingEmbedder`), mã nguồn hỗ trợ mở rộng **BGE-M3 + Qdrant** (vector DB). *Lưu ý đúng báo cáo:* phần phản hồi hiện dựa chính vào dữ liệu danh mục có cấu trúc; tích hợp trực tiếp đoạn truy xuất vào ngữ cảnh sinh câu trả lời đang tiếp tục hoàn thiện. |
| **LightGBM (LambdaRank)** | Học xếp hạng (Learning to Rank) tầng 2 | Quy trình 2 tầng: **Lọc cứng** (ngân sách, số chỗ) → **Xếp hạng** bằng LightGBM kết hợp điểm luật (fallback về luật nếu lỗi tải model). Chọn **LightGBM** vì phát triển cây theo nút lá tối ưu NDCG@3 và **suy luận nhanh nhất** trong nhóm ML (P95 **0,1477 ms** vs XGBoost 0,3768 ms, CatBoost 0,9104 ms). *Lưu ý:* benchmark dùng nhãn giả lập (luật `1,0000`, LightGBM `0,9891` trên 45 ca khác nhãn), cần đánh giá thêm trên nhãn độc lập. |

### B. Backend & Giao tiếp
| Công nghệ | Vai trò | Lý do chọn & điểm cần nhớ |
| :--- | :--- | :--- |
| **FastAPI** *(Python, Starlette, Pydantic)* | Cung cấp REST API, xác thực dữ liệu, sinh tài liệu **OpenAPI** | Khai báo kiểu tĩnh + **Pydantic** chặn đầu vào sai sớm (HTTP `422`), hỗ trợ `async/await` tốt cho tác vụ chờ DB/LLM. Tách lớp Router mỏng và lớp nghiệp vụ dùng chung cho cả web lẫn AI Agent. |
| **JWT (HS256)** | Xác thực & phân quyền | Gồm Header–Payload–Signature giúp kiểm tra tính toàn vẹn token. **Lưu ý:** ký JWT *không* mã hóa Payload → không nhét dữ liệu nhạy cảm. Phân quyền thực hiện tại **máy chủ** (không dựa vào việc ẩn nút trên giao diện). |
| **SSE (Server-Sent Events)** | Thông báo thời gian thực tới cổng nhân viên | Truyền **1 chiều** từ server → client trên HTTP chuẩn, nhẹ hơn WebSocket và tiết kiệm hơn polling liên tục. Khi mất kết nối/tải lại, giao diện tự gọi REST API tải lại danh sách để không mất dữ liệu. |

### C. Frontend
| Công nghệ | Vai trò | Lý do chọn & điểm cần nhớ |
| :--- | :--- | :--- |
| **React** & **TypeScript** | Xây dựng SPA theo component & kiểu tĩnh | Tái sử dụng component (thẻ xe, bảng so sánh, biểu mẫu, chat); TypeScript phát hiện lỗi cấu trúc dữ liệu lúc phát triển/build (**không thay thế** kiểm tra dữ liệu phía server khi chạy thật). |
| **Vite** | Máy chủ phát triển & bundler | Khởi động/HMR nhanh, đóng gói tối ưu tài nguyên tĩnh chạy trên trình duyệt. |
| **React Router** | Điều hướng URL & Route Guard | Tách khu vực khách hàng và cổng nhân viên; dùng `React.lazy` (lazy-load) tải mã trang khi cần, giảm dung lượng tải lần đầu. |
| **Zustand** | Quản lý trạng thái dùng chung | Gọn nhẹ; lưu phiên đăng nhập, bản nháp/hồ sơ và trạng thái giao diện hội thoại. |

### D. Cơ sở dữ liệu, ORM, Migration & Cache
| Công nghệ | Vai trò | Lý do chọn & điểm cần nhớ |
| :--- | :--- | :--- |
| **PostgreSQL 16** | CSDL quan hệ chính (nguồn dữ liệu duy nhất) | Bảo đảm **ACID** (toàn vẹn giao dịch); dùng cập nhật có điều kiện để chống tranh chấp khi nhiều tư vấn viên cùng nhận 1 lead; hỗ trợ kiểu **JSON** cho dữ liệu linh hoạt (bản nháp hội thoại, tùy chọn lái thử). |
| **SQLAlchemy** | ORM ánh xạ bảng ↔ đối tượng Python | Thống nhất cách truy cập dữ liệu, quản lý quan hệ khóa ngoại, connection pool và giao dịch an toàn. |
| **Alembic** | Quản lý phiên bản lược đồ DB (Migration) | Theo dõi mọi thay đổi bảng/cột/chỉ mục theo thứ tự phiên bản, tránh lệch cấu trúc DB giữa các máy và môi trường. |
| **Redis 7** | Lưu trữ trong bộ nhớ (Cache-Aside & Rate Limit) | Giảm tải DB cho dữ liệu danh mục đọc nhiều và chia sẻ bộ đếm chống spam. Có cơ chế fallback về bộ nhớ tiến trình nếu mất Redis; **không thay thế PostgreSQL** cho dữ liệu cần bền vững. |
| **Qdrant** *(tùy chọn)* | Cơ sở dữ liệu vector | Lưu/tìm vector theo độ tương đồng kèm metadata lọc; tách biệt rõ dữ liệu tìm kiếm khỏi dữ liệu nghiệp vụ chính trong PostgreSQL. |

---

## 3. Docker, Reverse Proxy & Triển khai hệ thống

| Công nghệ | Vai trò | Cách hoạt động trong đồ án |
| :--- | :--- | :--- |
| **Docker** | Đóng gói container cô lập | Gom ứng dụng + thư viện + cấu hình vào container độc lập → giảm lỗi *"chạy được trên máy em nhưng lỗi trên máy khác"*. |
| **Docker Compose** | Điều phối đa dịch vụ cục bộ | Khởi động toàn hệ thống bằng 1 lệnh: `docker compose --profile frontend up --build -d`. Tự quản lý **mạng nội bộ** (`backend-net`), **volume bền vững** (`postgres_data` giữ dữ liệu DB qua các lần restart), và **thứ tự khởi động bằng `healthcheck`**: `postgres` & `redis` khỏe → `migrate` (Alembic) → `seed` (catalog & demo) → `backend` (FastAPI) → `frontend` (React + Nginx). |
| **Nginx** *(cục bộ)* | Web server tĩnh & Reverse Proxy | Phục vụ bản build tĩnh của React và chuyển tiếp yêu cầu `/api/` sang container FastAPI; ghi đè header `X-Real-IP` để backend xác định đúng IP khách. |
| **Vercel + AWS EC2 + Caddy** *(trực tuyến)* | Triển khai production | **Vercel** phục vụ giao diện React (CDN tĩnh). **AWS EC2** (`t3.small`, 2 vCPU, 2 GB RAM, `ap-southeast-2`) chạy Docker cho FastAPI và PostgreSQL 16 (lưu volume trên ổ máy chủ). **Caddy** đứng trước nhận HTTPS/TLS và chuyển tiếp về FastAPI; backend chỉ chấp nhận CORS từ domain được cấu hình. |

> **Lưu ý số liệu Docker & Load Test:** Theo báo cáo Chương 5, trên Docker cục bộ API so sánh đạt P50 `5,12 ms`, tính tiền sạc `9,86 ms`, gợi ý hồ sơ `98,06 ms`. Phép thử chịu tải **k6** chạy trên một máy EC2 riêng (`t3.medium`, Postgres 18.6): cấu hình **2 worker** đạt 100% thành công ở 100 VU (`45 req/s`, P95 `4,2s`, CPU ~98%), không dùng số liệu này để suy trực tiếp cho máy `t3.small`.

---

## 4. Câu hỏi hội đồng hay hỏi nhanh về công nghệ

1. **Vì sao dùng Docker Compose mà không dùng Kubernetes?** — Quy mô đồ án & một máy chủ EC2; Docker Compose đủ điều phối DB, Redis, migration, backend, frontend gọn nhẹ, dễ tái lập mà không gánh chi phí vận hành phức tạp của Kubernetes.
2. **Container tắt đi bật lại có mất dữ liệu PostgreSQL không?** — Không, vì dữ liệu gắn ra **Docker Volume** (`postgres_data`) nằm ngoài vòng đời container.
3. **Làm sao đảm bảo Backend không chạy trước khi Database migrate xong?** — Nhờ `depends_on` kết hợp **`healthcheck`** (`pg_isready`, `redis-cli ping`) và `condition: service_completed_successfully` cho các bước `migrate` và `seed`.
4. **Redis chết thì hệ thống có sập không?** — Không sập. PostgreSQL vẫn là nguồn dữ liệu chính; Redis chỉ hỗ trợ cache/rate limit và có fallback về bộ nhớ tiến trình.
5. **Khác nhau giữa Nginx (local) và Caddy (prod) là gì?** — Cả hai đều làm Reverse Proxy đứng trước FastAPI; Caddy được chọn trên EC2 vì tự động cấp và gia hạn chứng chỉ **HTTPS/TLS** rất gọn.
6. **Tại sao tách riêng Qdrant / chỉ mục truy xuất khỏi PostgreSQL?** — PostgreSQL tối ưu cho dữ liệu có cấu trúc & giao dịch ACID; vector DB tối ưu cho tìm kiếm tương đồng ngữ nghĩa. Tách vai trò giúp không làm rối lược đồ nghiệp vụ.
