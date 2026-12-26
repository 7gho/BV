# Tài liệu ôn bảo vệ Đồ án Tốt nghiệp — Phần Giao diện Khách hàng & Nhân viên

> **Mục đích:** Tổng hợp ngắn gọn, chính xác những gì cần nắm để **trả lời câu hỏi phản biện của hội đồng** (không phải kịch bản thuyết trình, không đi sâu vào chi tiết mã nguồn hay tên file).
>
> **Phạm vi cá nhân phụ trách:** Phát triển giao diện React/TypeScript cho khách hàng và nhân viên gồm **Catalogue (danh mục & chi tiết xe), So sánh phiên bản, Dự toán chi phí/TCO, Tư vấn & Đặt lịch lái thử, Theo dõi Lead & Lịch hẹn** (cả phía khách hàng và phía nhân viên/tư vấn viên).
>
> **Nguyên tắc trả lời:** Dựa trên đúng báo cáo [Đồ án Bảo vệ Tốt nghiệp.pdf](./Đồ%20án%20Bảo%20vệ%20Tốt%20nghiệp.pdf) và **đối chiếu với bản hệ thống hiện tại**. Các điểm chênh lệch giữa báo cáo và bản chạy thực tế được liệt kê riêng ở **Mục 6** để tránh nói nhầm trước hội đồng.

---

## 1. Bức tranh tổng thể toàn hệ thống (nắm để không bị hỏi chéo sân)

### 1.1. Bài toán & mục tiêu
- **Đề tài:** *AI Agent tư vấn chọn xe điện theo nhu cầu và ngân sách* (nền tảng O2O **V-Showroom / VF AI Car Platform**).
- **Vấn đề thực tế:** Khách mua ô tô điện (BEV) thường mô tả nhu cầu bằng tình huống đời thường (số người đi, ngân sách 700 triệu nhưng chưa rõ giá xe hay lăn bánh, điều kiện sạc…), khó tự đối chiếu nhiều phiên bản. Khi đăng ký tư vấn/lái thử ở các web truyền thống, nhu cầu đã tìm hiểu trước đó thường bị đứt gãy khiến tư vấn viên phải hỏi lại từ đầu.
- **Giải pháp:** Kết nối xuyên suốt 3 mảng trên cùng một nền tảng web:
  1. **Khám phá & ra quyết định (khách hàng):** Catalogue, chi tiết xe, so sánh, dự toán lăn bánh/TCO, bản đồ trạm sạc, gợi ý xe theo nhu cầu.
  2. **Trợ lý AI hội thoại:** Hỏi làm rõ nhu cầu tiếng Việt, lọc cứng theo điều kiện bắt buộc, xếp hạng theo tiêu chí ưu tiên, giải thích lý do và đánh đổi.
  3. **Chuyển giao O2O tới showroom (nhân viên & quản trị):** Hồ sơ tư vấn (Lead) định tuyến về đúng showroom, nhận lead theo thời gian thực, xử lý cuộc gọi và lịch lái thử trên cổng nhân viên.
- **Ngoài phạm vi đồ án (rất hay bị hỏi):** Không triển khai **đặt cọc, thanh toán trực tuyến, xử lý hồ sơ trả góp**; không có dữ liệu trạng thái trống/hỏng của từng trụ sạc theo thời gian thực; lịch lái thử khách chọn chỉ là *thời gian mong muốn*, lịch chính thức do showroom xác nhận.

### 1.2. Bốn tác nhân (vai trò) trong hệ thống

| Vai trò | Đăng nhập | Phạm vi quyền chính |
| :--- | :--- | :--- |
| **Khách vãng lai (Guest)** | Không cần đăng nhập | Xem catalogue, chi tiết xe, so sánh, tính lăn bánh/TCO, tìm trạm sạc, xem gợi ý xe (bản chạy hiện tại), chat AI giới hạn lượt (**5 lượt/client**), có thể hợp nhất hội thoại khi đăng nhập. |
| **Khách hàng (Customer)** | Cổng `/login` (`portal=customer`) | Toàn bộ chức năng Guest + chat không giới hạn lượt, lưu hồ sơ nhu cầu (`/onboarding`, `/profile`), gửi yêu cầu tư vấn/lái thử, theo dõi tiến độ & nhận cập nhật trực tiếp tại `/my-leads`. |
| **Tư vấn viên (Consultant)** | Cổng `/staff/login` (`portal=staff`) | Xem hàng đợi lead của showroom (Lead Pool), nhận lead (First-Claim-Wins), xem hồ sơ 360° & duyệt đề xuất AI, ghi kết quả cuộc gọi, đóng lead, xác nhận/hoàn thành/hủy lịch lái thử, xem thống kê cá nhân. |
| **Quản trị viên (Admin)** | Cổng `/staff/login` (`portal=staff`) | Toàn bộ nghiệp vụ theo dõi/điều phối lead & lịch lái thử ở phạm vi toàn hệ thống + quản lý showroom/đội ngũ, tra cứu khách hàng, quản lý catalogue/màu sắc/media, phê duyệt dữ liệu & xem nhật ký kiểm toán (Audit Log). |

### 1.3. Kiến trúc tổng quan

```mermaid
flowchart LR
    U["Khách hàng & Nhân viên\n(Trình duyệt)"] --> FE["React 19 + TypeScript SPA\n(Vite, React Router, Zustand)"]
    FE -->|"REST API + SSE\n(Header Authorization)"| Proxy["Reverse Proxy\n(Nginx local / Caddy TLS prod)"]
    Proxy --> BE["FastAPI Modular Monolith\n(Middleware: RequestID, RateLimit, CORS)"]
    BE --> LG["AI Agent (LangGraph)\n& Bộ gợi ý 2 tầng (Rule + LightGBM)"]
    BE --> DB[("PostgreSQL\nNguồn dữ liệu duy nhất")]
    BE --> RD[("Redis\nRate limit / cache tùy chọn")]
    BE -.->|"SSE 1 chiều"| FE
```

- **Vì sao chọn Modular Monolith thay vì Microservices?** Nhóm nhỏ, hạ tầng gọn trên một máy chủ, nghiệp vụ liên kết chặt (catalog, lead, notification, AI cùng dùng một nguồn dữ liệu PostgreSQL) nên tránh chi phí vận hành/giao tiếp mạng nội bộ nhưng vẫn tách rõ tầng API, tầng nghiệp vụ, tầng truy cập dữ liệu để có thể tách sau này.
- **Vì sao tách riêng Frontend SPA và Backend API?** Dễ triển khai độc lập (Frontend lên CDN Vercel, Backend Docker trên AWS EC2), tối ưu tải tài nguyên tĩnh, phân tách rõ trách nhiệm giao diện và kiểm soát nghiệp vụ/bảo mật tại máy chủ.

---

## 2. Chi tiết luồng & chức năng thuộc phần việc của bạn

### 2.1. Catalogue & Chi tiết xe (`/catalog`, `/vehicles/:vehicleId`)

**Luồng chính:**
1. Khách vào `/catalog` → hệ thống tải danh sách xe đang kinh doanh và giới hạn bộ lọc từ backend.
2. Khách tìm kiếm theo tên, lọc theo kiểu dáng, giá tối đa, số chỗ, tầm hoạt động tối thiểu, tính năng nổi bật, sắp xếp (giá tăng/giảm, tầm hoạt động, tình trạng sẵn có…).
3. Chọn 1 xe → vào `/vehicles/:vehicleId` → xem phiên bản, màu ngoại/nội thất, giá bán, nhóm thông số kỹ thuật đã xác minh, hình ảnh thực tế, trải nghiệm **360° / 3D / khám phá bộ phận / nội thất** (tùy dữ liệu xe đó có sẵn).
4. Từ chi tiết xe, khách có thể chuyển thẳng sang **So sánh**, **Tính chi phí/TCO**, hoặc **Đặt lái thử** (mang theo sẵn phiên bản & màu đã chọn qua URL).

**Điểm thiết kế & UX quan trọng cần nắm:**
- **Đồng bộ bộ lọc lên URL (`query params`):** Giúp chia sẻ link kết quả lọc, bấm Back trình duyệt không mất điều kiện lọc, và các menu từ trang chủ mở thẳng danh sách đã lọc sẵn.
- **Tìm kiếm tiếng Việt không dấu phía client** (sau khi tải danh sách canonical): gõ `"vf 8"`, `"vf8"`, có dấu hay không dấu đều khớp nhanh, không bắn request thừa lên backend.
- **Xử lý trạng thái rỗng & thiếu dữ liệu:** Không có xe khớp → hiện trạng thái rỗng và nút xóa bộ lọc; xe chưa có ảnh 360°/dữ liệu bộ phận/bản 3D → tự fallback về ảnh/thông tin hiện có, không bị vỡ giao diện.
- **Trung thực nguồn dữ liệu:** Mặc định chỉ hiển thị thông số kỹ thuật ở trạng thái đã xác minh (kèm chuẩn đo `NEDC`/`WLTP`, đơn vị rõ ràng); xe sắp ra mắt/ngừng bán có nhãn riêng.
- **Tối ưu hiệu năng phía giao diện:** Tách code theo từng trang (lazy-loading), cache ảnh tĩnh dài hạn, chỉ tải biểu đồ Recharts ở các trang nhân viên cần biểu đồ (không làm nặng gói tải của khách).

---

### 2.2. So sánh phiên bản (`/compare`)

**Luồng chính:**
1. Khách chọn **2–3 phiên bản** (có thể thêm từ trang Catalogue, Chi tiết xe hoặc bộ chọn trực quan trong trang So sánh).
2. Hệ thống gọi API so sánh backend để lấy ma trận thông số và dựng bảng đối chiếu theo các nhóm chuẩn hóa (*Tổng quan, Kích thước, Vận hành, Pin, Sạc, Ngoại thất, Nội thất, An toàn, ADAS, Thông minh*).
3. Khách có thể bật chế độ **"Chỉ xem điểm khác biệt"** để thu gọn bảng.

**Nguyên tắc trung thực dữ liệu (rất ghi điểm với hội đồng):**
- **Phân biệt rõ 3 trạng thái dữ liệu:**
  - *Đã xác minh là KHÔNG có* → hiển thị **"Không"**.
  - *Hãng chưa/không công bố* → hiển thị **"Không công bố"** (hoặc *"Chưa công bố"* với xe chưa mở bán).
  - *Có mặt* → hiển thị giá trị/trang bị cụ thể.
- **Dấu nổi bật (★):** Chỉ đánh dấu khi là khác biệt **Có vs Không đã được xác minh**. Tuyệt đối **không** gắn dấu ★ khi so với ô "Không công bố" (tránh kết luận sai lệch do thiếu dữ liệu).
- **Cảnh báo chuẩn đo tầm hoạt động (`NEDC` vs `WLTP`):** Không đặt hai con số khác chuẩn đo cạnh nhau như thể tương đương tuyệt đối mà phải ghi chú chuẩn đo.
- **Duy trì ngữ cảnh:** Danh sách phiên bản đang so sánh được đồng bộ lên URL và lưu tạm ở trình duyệt; nếu người dùng đã đăng nhập và có phiên tư vấn, việc so sánh còn gắn với phiên (`session`) để tư vấn viên có thể nhìn thấy khách từng so sánh xe nào khi nhận Lead.

---

### 2.3. Dự toán Chi phí Lăn bánh & Tổng chi phí sở hữu — TCO (`/tco`)

**Luồng chính:** Khách chọn 1 phiên bản xe (hoặc nhận danh sách xe mang sang từ trang So sánh/Chi tiết xe) rồi chuyển đổi giữa **2 tab dự toán**:

| Hạng mục | Tab 1: Chi phí Lăn bánh (một lần) | Tab 2: Chi phí sử dụng dài hạn (TCO) |
| :--- | :--- | :--- |
| **Mục đích** | Ước tính số tiền để xe ra biển hợp pháp | Ước tính tổng chi phí sở hữu sau 3 / 5 / 7 / 10 năm |
| **Đầu vào chính** | Giá xe, số chỗ, khu vực đăng ký biển số (KV I / KV II) | Số năm, km/tháng, giá điện (₫/kWh), mức tiêu thụ (kWh/100km), ưu đãi miễn phí sạc V-GREEN (0/12/24 tháng), mua đứt pin hay thuê pin, bảo hiểm thân vỏ, bảo dưỡng, giá trị bán lại dự kiến |
| **Cơ sở chính sách / giả định** | Lệ phí trước bạ BEV **0%** (NĐ 51/2025 & NĐ 202/2026 đến hết 31/12/2030); Phí biển số lần đầu (KV I: 14 triệu, KV II: 140 nghìn — TT 155/2025); Phí đường bộ 1,56 triệu/năm; Bảo hiểm TNDS bắt buộc (+10% VAT, phân theo dưới 6 chỗ / 6–9 chỗ); Phí kiểm định/cấp tem xe mới 90 nghìn | Biểu giá sạc công cộng V-GREEN **3.858 ₫/kWh**, gợi ý sạc tại nhà **2.600 ₫/kWh**; mức tiêu thụ ưu tiên lấy từ thông số công bố/tính từ dung lượng pin ÷ tầm hoạt động, cho phép khách tự chỉnh; trừ giá trị thu hồi/bán lại cuối kỳ |
| **Lưu ý hiển thị** | Luôn ghi rõ **mang tính ước tính**, kèm nguồn văn bản pháp lý để đối chiếu | Công thức minh bạch, hiện cả **tổng TCO** lẫn **chi phí trung bình/tháng** |

**Điểm tinh tế cần biết trước nếu hội đồng hỏi sâu:**
- *"TCO được tính ở Frontend hay Backend?"*
  - Phiên bản hiện tại dùng công cụ **tính toán tất định (deterministic)** (không để LLM tự nhẩm số liệu tránh ảo giác).
  - Giao diện **Lăn bánh** tính trực tiếp theo biểu phí cố định có dẫn nguồn văn bản pháp quy.
  - Giao diện **TCO dài hạn** tính phản hồi tức thời trên trình duyệt để khách kéo/nhập số mượt mà, đồng thời gọi đồng bộ API backend (`/api/v1/tco/calculate` sau độ trễ 350ms). Tuy nhiên **kết quả hiển thị hiện chưa tự ghi đè bằng phản hồi từ API backend** (để tránh giật màn hình khi người dùng đang gõ). Nếu nâng cấp cho production nghiêm ngặt, nên lấy số liệu từ API backend làm nguồn chuẩn duy nhất (single source of truth) và đồng bộ quy ước tháng 30 ngày / 365 ngày giữa hai bên.
- *"Nếu người dùng nhập quãng đường 0 km hoặc giá trị âm?"* → Giao diện giới hạn min/max; Backend kiểm tra chặt bằng Pydantic và trả `HTTP 422` (đã kiểm chứng trong báo cáo kiểm thử chức năng).

---

### 2.4. Tư vấn & Đặt lịch lái thử (`/contact`, `/test-drive`)

**So sánh 2 luồng tạo yêu cầu:**

| Tiêu chí | Yêu cầu tư vấn (`/contact`) | Đặt lịch lái thử (`/test-drive`) |
| :--- | :--- | :--- |
| **Điều kiện đăng nhập** | Bắt buộc đăng nhập tài khoản khách hàng (trên kênh biểu mẫu) | Bắt buộc đăng nhập tài khoản khách hàng (trên kênh biểu mẫu) |
| **Showroom** | Khuyến khích chọn (không bắt buộc — nếu bỏ trống sẽ định tuyến theo thành phố → toàn hệ thống) | **Bắt buộc chọn** thành phố và showroom cụ thể |
| **Thời gian** | Khung giờ muốn được gọi lại (Sáng / Chiều / Tối / Bất kỳ) | **Bắt buộc chọn** ngày (tối đa +90 ngày) & khung giờ lái thử (5 khung từ 08:00 đến 20:00) |
| **Đồng hồ thời gian thực** | Không áp dụng | **Có:** cứ 30 giây (hoặc khi quay lại tab) kiểm tra lại giờ hiện tại theo múi giờ showroom (`Asia/Ho_Chi_Minh`) và **tự khóa các khung giờ đã bắt đầu trong ngày hôm nay**; nếu hết khung giờ trong ngày thì đẩy ngày sớm nhất sang ngày mai |
| **Kế thừa ngữ cảnh** | Tự điền họ tên, SĐT, email, khu vực từ tài khoản; giữ xe/phiên bản từ trang trước | Tự điền thông tin tài khoản + giữ nguyên **mẫu xe, phiên bản và cả màu ngoại thất** từ trang Chi tiết xe |
| **Xác nhận & chống trùng** | Sinh `idempotency_key` (UUID) + khóa nút khi đang gửi; bắt buộc tích đồng ý xử lý dữ liệu (`consent_accepted` + `consent_version`) | Tương tự + tạo đồng thời **1 hồ sơ Lead** và **1 yêu cầu Lái thử** trong **một giao dịch (transaction)** ở DB |
| **Phân biệt nguồn gốc** | `contact` (form trực tiếp) hoặc `chat_form` (mở form từ chat) | `test_drive` (mở từ form lái thử) — còn nhãn `chat` chỉ dành riêng cho lead do AI tự tạo sau khi khách xác nhận trong hội thoại |

**Luồng định tuyến (Routing) sau khi gửi yêu cầu:**
1. Khách gửi biểu mẫu → Backend kiểm tra quyền sở hữu phiên (`session_id`), chuẩn hóa SĐT VN (10 số `0xxxxxxxxx` hoặc `+84xxxxxxxxx`), kiểm tra chống trùng bằng `idempotency_key`.
2. Hệ thống xác định **nhóm tư vấn viên nhận thông báo (Lead Pool)** theo thứ tự ưu tiên:
   - **Ưu tiên 1:** Tư vấn viên đang hoạt động của **showroom khách chọn** (`assignment_reason = showroom`).
   - **Ưu tiên 2:** Nếu showroom đó không có nhân viên hoạt động → rơi về tất cả tư vấn viên **cùng thành phố** (`city`).
   - **Ưu tiên 3:** Nếu vẫn không có → rơi về **toàn bộ tư vấn viên đang hoạt động** (`global`).
3. Lead được để trạng thái **`new` (chưa gán ai)** và hệ thống phát thông báo realtime (SSE) + tạo bản ghi `lead_pool` cho mọi tư vấn viên trong pool.
4. **Cảnh báo thông minh cho Admin** (không làm nhiễu Admin bằng mọi lead mới): chỉ báo Admin khi xảy ra ngoại lệ:
   - `lead_no_team`: showroom khách chọn không có tư vấn viên hoạt động.
   - `lead_unclaimed`: lead ở trạng thái `new` quá **30 phút** chưa có ai nhận.

---

### 2.5. Theo dõi Lead & Lịch hẹn — Phía Khách hàng (`/my-leads`)

- **Chức năng:** Một nơi duy nhất để khách xem thông tin liên hệ (có thể chỉnh sửa để tự điền cho các form sau), hồ sơ nhu cầu AI đã ghi nhận, và danh sách mọi yêu cầu tư vấn/lái thử đã gửi kèm **thanh tiến độ 4 bước** (*Đã gửi yêu cầu → Tư vấn viên liên hệ → Xác nhận & lái thử → Hoàn tất*).
- **Cập nhật thời gian thực:** Mở kết nối **SSE** (`/api/v1/leads/stream`). Khi tư vấn viên nhận hồ sơ, xác nhận lịch, hoàn thành lái thử hoặc đóng hồ sơ, khách nhận thông báo trực tiếp và danh sách tự làm mới mà không cần bấm F5.
- **Bảo vệ quyền riêng tư:**
  - Khách **chỉ** xem được yêu cầu thuộc chính tài khoản mình (backend lọc theo `customer_id`).
  - Khách thấy được *hành động tiếp theo*, tên showroom, tên tư vấn viên phụ trách, ngày giờ hẹn; **không bao giờ thấy ghi chú nội bộ khi đóng lead (`close_note`)** hay ghi chú đánh giá của tư vấn viên.
  - Nếu lead đã đóng với trạng thái `lost`, giao diện thông báo trung lập, lịch sự và cho phép gửi yêu cầu mới bất cứ lúc nào.

---

### 2.6. Theo dõi Lead & Lịch hẹn — Phía Nhân viên (`/staff/*`)

#### a) Mô hình Lead Pool & First-Claim-Wins (Ai nhận trước người đó phụ trách)
- **Vì sao chọn Pool + Claim thay vì tự động chia vòng tròn (round-robin)?** Theo bài toán thực tế showroom: đảm bảo phản hồi nhanh nhất khi có tư vấn viên rảnh tại đúng chi nhánh, tránh dồn lead cho người đang bận hoặc nghỉ.
- **Xử lý tranh chấp đồng thời (Race Condition):** Khi 2 tư vấn viên cùng bấm **"Nhận lead"** ở cùng một thời điểm:
  - Giao diện cố ý **không** bật hộp thoại xác nhận ở nút "Nhận lead" để người phản hồi nhanh thắng ngay.
  - Quyết định thắng/thua nằm **100% ở Database** bằng **một câu cập nhật có điều kiện (atomic conditional UPDATE)** — chỉ gán nếu `consultant_id IS NULL`.
  - Người đến trước nhận `HTTP 200` (lead chuyển sang `claimed`).
  - Người đến sau nhận `HTTP 409 Conflict` với thông báo *"Lead đã được tiếp nhận."* (**cố ý ẩn tên người thắng** đối với đồng đội theo quyết định nghiệp vụ 14/10/2026; chỉ Admin thấy rõ ai đang phụ trách).
  - Sự kiện SSE lập tức đẩy cập nhật làm biến mất nút nhận trên màn hình người còn lại.
- **Thu hồi tự động theo SLA:** Tiến trình nền backend kiểm tra **mỗi 60 giây**. Nếu một lead đã nhận (`claimed`) nhưng không có hoạt động quá **4 giờ** (`LEAD_CLAIM_SLA_MINUTES = 240` mặc định), hệ thống thu hồi trả về pool mở (`sla_reclaimed`), gửi SSE cho cả đội ngũ lẫn khách hàng.

#### b) Vòng đời Lead (Bản chất là cuộc gọi tư vấn, KHÔNG phải chốt đơn bán hàng)

```mermaid
stateDiagram-v2
    [*] --> new: Khách gửi yêu cầu
    new --> claimed: Tư vấn viên Claim / Admin gán
    new --> lost: Đóng sớm (không liên hệ được...)
    claimed --> consulted: Đã gọi & phân loại khách
    claimed --> lost: Đóng sớm (lý do hợp lệ)
    consulted --> completed: Đóng lead (đã tư vấn xong)
    consulted --> lost: Đóng lead (không còn nhu cầu/trùng/khác...)
    completed --> [*]
    lost --> [*]
```

- **Lý do chuyển ngữ nghĩa:** Trong nghiệp vụ showroom thực tế, đóng một lead không đồng nghĩa đã bán được xe; nó có nghĩa tư vấn viên đã liên hệ xong, đánh giá độ tiềm năng và xác định có hẹn lái thử hay không.
- **Ràng buộc chuyển trạng thái (chặn ở cả giao diện lẫn backend `HTTP 409`):**
  - Chuyển sang **`consulted` (Đã tư vấn)**: **bắt buộc** chọn mức độ tiềm năng (`hot` – Tiềm năng cao / `considering` – Đang cân nhắc / `no_need` – Chưa có nhu cầu).
  - Chuyển sang **`completed` (Hoàn tất)** hoặc **`lost`**: thực hiện qua **một thao tác "Đóng lead"** có hộp thoại chọn lý do (`consulted_done` → Hoàn tất; `unreachable`, `no_need`, `duplicate`, `other` → Đóng/Lost; riêng `other` **bắt buộc nhập ghi chú** tối đa 500 ký tự).
  - **Không cho phép đóng lead khi còn lịch lái thử đang mở** (`requested` hoặc `scheduled`). Mọi lịch lái thử phải được đánh dấu `completed` hoặc `cancelled` trước.
  - **Trạng thái cuối là chỉ đọc (read-only):** Khi đã đóng, không ai chỉnh sửa thêm được; khách gửi yêu cầu mới sẽ sinh lead mới.
  - **Mọi thay đổi trạng thái** đều ghi vào lịch sử (`lead_history`: ai thao tác, từ trạng thái nào, sang trạng thái nào, lúc nào).

#### c) Danh sách, Bộ lọc, Kanban & Hồ sơ 360°
- **Trang Lead (`/staff/leads`):** Chuyển đổi giữa **Danh sách phân trang** và **Bảng Kanban**. Các bộ lọc (trạng thái, nguồn AI/form, phân loại, dòng xe, khoảng thời gian, showroom/tư vấn viên cho Admin) được đồng bộ lên URL.
- **Vì sao Kanban chỉ cho kéo thả trực tiếp sang `lost`?** Vì sang `Đã tư vấn` cần chọn phân loại khách, sang `Hoàn tất` cần kiểm tra lịch lái thử & chọn lý do đóng — những bước bắt buộc nhập liệu này buộc phải mở trang chi tiết Lead.
- **Hồ sơ Lead 360° (`/staff/leads/:leadId`):** Giúp tư vấn viên nắm trọn bối cảnh trong 30 giây mà **không hỏi lại khách**:
  - Thông tin liên hệ + nút gọi nhanh.
  - Tóm tắt nhanh nhu cầu khách (ngân sách, số chỗ, quãng đường/ngày, điều kiện sạc, khu vực, ưu tiên).
  - Các xe khách đã **đặt lái thử / yêu cầu tư vấn / đã so sánh / được AI đề xuất**.
  - **Duyệt đề xuất AI (Human-in-the-Loop):** Tư vấn viên chọn 1 trong 3 quyết định — *Giữ đề xuất (`approved`)*, *Điều chỉnh (`adjusted` — chọn tối đa 3 phiên bản thay thế + bắt buộc lý do)*, hoặc *Từ chối (`rejected` — bắt buộc lý do)*.
  - Quản lý lịch lái thử liên quan + nhật ký lịch sử chuyển trạng thái + nút Đóng lead.
- **Hộp thoại xác nhận thao tác rủi ro:** Đổi showroom, khóa nhân viên, giao/bỏ phụ trách lead, kéo Kanban, xác nhận/hoàn thành/hủy lịch lái thử, đóng lead đều có hộp xác nhận rõ ràng (trừ nút "Nhận lead" cần nhanh).

#### d) Lịch lái thử tuần (`/staff/test-drives`)
- Hiển thị dạng lịch tuần **Thứ 2 – Chủ nhật**, chia theo buổi (**Sáng 08:00–12:00 / Chiều 12:00–17:30 / Tối 17:30–20:00**), lọc theo trạng thái và theo showroom (với Admin).
- **Vòng đời lịch lái thử:** `requested` (Chờ xác nhận) → `scheduled` (Đã xác nhận) → `completed` (Đã hoàn thành); có thể `cancelled` từ `requested` hoặc `scheduled`.
- **Quy tắc nghiệp vụ quan trọng:**
  - **Phải gọi tư vấn cho khách trước** (`consulted` hoặc `completed`) mới được bấm **Xác nhận** hoặc **Hoàn thành** lịch lái thử.
  - Có thể **điều chỉnh lại ngày/khung giờ** tại bước xác nhận (nhưng không cho chọn giờ đã qua).
  - Nếu **Hủy** sau khi đã liên hệ → **bắt buộc chọn/nhập lý do hủy** và lý do này sẽ hiển thị cho khách hàng. Nếu hủy trước khi liên hệ → hệ thống ghi nhận lý do không liên hệ được.
  - **Về trùng lịch (overlap):** Hệ thống hiện **cho phép** nhiều lịch lái thử cùng mẫu xe, cùng ngày và khung giờ tại một showroom (đây là quyết định nghiệp vụ có chủ đích vì showroom có thể bố trí nhiều xe/ca lái thử thực tế, không chặn cứng trên hệ thống).

#### e) Cơ chế cập nhật thời gian thực bằng SSE (Server-Sent Events)
- **Vì sao chọn SSE thay vì WebSocket hay Polling liên tục?**
  - Bài toán chỉ cần **1 chiều** từ máy chủ đẩy thông báo xuống trình duyệt (các thao tác như Nhận lead, Cập nhật trạng thái đều là REST API thông thường).
  - SSE chạy trực tiếp trên HTTP chuẩn, đi qua reverse proxy dễ dàng (có header tắt buffering và gửi `: keepalive` mỗi **15 giây** để proxy không ngắt kết nối nhàn rỗi).
  - Tiết kiệm tải hơn polling liên tục mỗi vài giây.
- **Độ tin cậy ("Best effort, không bao giờ mất dữ liệu"):**
  - Tự kết nối lại theo **exponential backoff** (1s → 2s → 4s… tối đa 30s).
  - Mỗi lần kết nối lại thành công hoặc nhận tín hiệu **`resync`** (khi hàng đợi server bị tràn quá 100 sự kiện do client treo), giao diện tự **tải lại danh sách từ REST API**.
  - Kết hợp polling chậm dự phòng (**60 giây**, tự tạm dừng khi tab bị ẩn) cho danh sách lead của tư vấn viên và chuông cảnh báo Admin.
  - Gặp `401`/`403` thì **dừng reconnect ngay**, không gây vòng lặp lỗi.
  - Ở phía Backend, endpoint SSE **trả lại kết nối DB ngay sau khi xác thực**, tránh chiếm giữ connection pool suốt nhiều giờ mở stream.

---

## 3. Bảo mật, Xác thực & Kiểm soát truy cập (Trọng tâm hội đồng hay hỏi)

### 3.1. Nguyên tắc phòng thủ nhiều lớp (Defense in Depth)
1. **Lớp giao diện (UX, không phải bảo mật thật):** Ẩn menu không thuộc vai trò, chặn route bằng Route Guard (`RequireCustomer`, `RequireStaff`, `RequireStaff roles=['admin']`). Nếu tư vấn viên cố gõ thẳng URL trang Admin → hiện màn hình từ chối quyền (`NoPermission`).
2. **Lớp cổng đăng nhập (Portal Isolation):**
   - `/login` gửi `portal=customer` → Backend từ chối tài khoản nhân viên (`403`).
   - `/staff/login` gửi `portal=staff` → Backend từ chối tài khoản khách (`403`), không có ô chọn vai trò gây nhầm lẫn; Client kiểm tra lại vai trò một lần nữa trước khi lưu phiên.
   - **Quan trọng:** Hệ thống kiểm tra **`portal` SAU khi đã xác minh mật khẩu**, để kẻ tấn công nhập sai mật khẩu không bao giờ đoán được tài khoản đó thuộc vai trò khách hay nhân viên (chống dò vai trò / enumeration).
3. **Lớp API Backend (Chốt chặn thật sự):** Mọi API nghiệp vụ đều kiểm tra chữ ký JWT, trạng thái `active`, vai trò (`require_customer`, `require_consultant`, `require_admin`, `require_staff`), **và phạm vi sở hữu dữ liệu** (khách chỉ xem session/lead của mình; tư vấn viên chỉ nhận lead trong pool của mình và chỉ sửa lead do mình phụ trách).

### 3.2. Quản lý phiên & tách biệt giữa các tab
- JWT được ký thuật toán **HS256** (hết hạn mặc định 24 giờ; chỉ chứa thông tin định danh cơ bản, **không chứa mật khẩu hay thông tin nhạy cảm** vì payload JWT chỉ mã hóa Base64 chứ không mã hóa bí mật).
- **Tách khóa token theo cổng:** Khách dùng `p088_token`, nhân viên dùng `p088_token_staff`.
- **Cô lập theo từng tab:** Đọc phiên lúc chạy **chỉ từ `sessionStorage` của riêng tab đó** (`localStorage` chỉ giữ bản sao khi người dùng bật *Ghi nhớ đăng nhập* để khởi tạo tab mới một lần lúc mở trang). Nhờ vậy mở 2 tab (1 tab Khách, 1 tab Nhân viên) không bị ghi đè/đồng bộ nhầm tài khoản.
- **Tách bạch 4 trạng thái xác thực:** `loading | authenticated | anonymous | expired`. Khi API trả **`401`** (chỉ khi request có mang token): chuyển sang `expired`, **giữ lại bản nháp chat/dữ liệu chưa gửi** của chủ sở hữu cũ để đăng nhập lại không bị mất; còn **`403`** (sai quyền) **tuyệt đối không** bị coi là hết hạn phiên.
- **Khi đăng xuất / đổi tài khoản:** Xóa ngay token cổng hiện tại, cô lập toàn bộ dữ liệu người dùng (hồ sơ, hội thoại, danh sách tạm) và xoay mã khách vãng lai (`guest_client_id`) mới để người sau không bao giờ thấy lại lịch sử cũ.
- **Kiểm tra khóa bí mật khi khởi động Production:** Nếu `APP_ENV=production` mà `JWT_SECRET_KEY` vẫn là khóa dev mặc định hoặc ngắn hơn 32 ký tự → Backend **từ chối khởi động**.

### 3.3. Chống tấn công brute-force, spam & giả mạo
- **Băm mật khẩu:** `bcrypt` (giới hạn 72 byte UTF-8). Độ dài tối thiểu: **khách 8 ký tự**, **nhân viên 12 ký tự** (do tài khoản nhân viên truy cập dữ liệu liên hệ khách hàng).
- **Khóa tạm tài khoản nhân viên:** Đăng nhập sai **5 lần trong 15 phút** → khóa tạm trả `HTTP 429` kèm thời gian chờ (`Retry-After`).
- **Xác thực email bằng OTP** (khi bật `EMAIL_OTP_ENABLED`): mã 6 chữ số, hiệu lực **10 phút**, tối đa **5 lần nhập sai**, chờ **60 giây** giữa hai lần gửi lại; trong DB **chỉ lưu mã băm HMAC** chứ không lưu OTP dạng rõ.
- **Giới hạn tần suất (Rate Limiting) theo cửa sổ trượt (Sliding Window):** Dùng **Redis Lua script** khi có `REDIS_URL` (để dùng chung giữa nhiều worker), tự động fallback về bộ nhớ tiến trình khi không có Redis. Mặc định:
  - Đăng nhập: `10 lần / phút / IP` → `429`.
  - Đăng ký khách: `10 lần / giờ / IP` → `429`.
  - Yêu cầu OTP: `10 lần / giờ / IP` → `429`.
  - Chat AI: `30 lần / phút / IP` → `429`.
  - Chat khách vãng lai: `30 lượt / ngày / IP` (bất kể đổi mã client) → `403`.
- **Chống giả mạo IP sau proxy:** Chỉ tin header `X-Real-IP` khi bật `TRUST_PROXY_HEADERS=true` (trong cấu hình production, Caddy ghi đè header này bằng IP thật của kết nối).

### 3.4. An toàn giao diện, dữ liệu cá nhân & SSE
- **Bảo mật token trên SSE:** Không dùng `EventSource` mặc định vì không đính kèm được header HTTP (nếu nhét JWT vào URL sẽ bị lộ trong log server/proxy/trình duyệt). Thay vào đó dùng **`fetch` streaming + `TextDecoderStream`** để truyền `Authorization: Bearer <token>` qua header.
- **Kiểm tra dữ liệu đầu vào & chống XSS:** Kiểm tra định dạng tên, SĐT VN, email, giới hạn độ dài, loại bỏ ký tự điều khiển và `< >` ngay ở frontend để phản hồi nhanh — đồng thời backend luôn xác thực lại toàn bộ bằng Pydantic. React tự escape khi render JSX, hạn chế nguy cơ chèn mã độc.
- **Phòng chống CSRF & CORS:** Vì token gửi qua header `Authorization` (không tự động đính kèm như cookie), ứng dụng tránh được CSRF cổ điển; Backend giới hạn `CORS_ORIGINS` theo đúng domain frontend được phép.
- **Chống tạo bản ghi trùng lặp (Idempotency):** Mọi form Tư vấn và Lái thử đều kèm `idempotency_key` (ràng buộc `UNIQUE` trong DB) + khóa nút submit tránh click đúp hoặc retry mạng tạo 2 lead trùng.
- **Quyền riêng tư & Giám sát (Observability):**
  - Theo dõi hành vi showroom (`/behavior/events`) dùng từ vựng sự kiện đóng, **không gửi PII** (không lưu tên/SĐT/email).
  - Sentry cấu hình không gửi PII; source map upload lên rồi **xóa khỏi bản build public** (`dist`).
  - PostHog cấu hình không cookie và **không theo dõi trang `/staff`**.
  - Mọi dữ liệu nhạy cảm của khách trên màn hình nhân viên không cho khách khác xem; ghi chú đóng lead nội bộ không lộ ra `/my-leads`.

### 3.5. Hạn chế bảo mật cần thẳng thắn nhận diện (nếu hội đồng hỏi "có lỗ hổng gì?")
- **Lưu JWT ở Web Storage (`sessionStorage` / `localStorage`):** An toàn với CSRF nhưng **có rủi ro bị đọc trộm nếu ứng dụng dính lỗ hổng XSS**. *Hướng cải thiện:* chuyển sang cặp **Access Token ngắn hạn + Refresh Token trong Cookie `HttpOnly; Secure; SameSite`**, kết hợp Content Security Policy (CSP) chặt chẽ.
- **Chưa có danh sách thu hồi token tức thì (Token Revocation / Blacklist):** Trước khi hết hạn 24h, token vẫn có hiệu lực nếu tài khoản chưa bị đặt `active=false` (hệ thống hiện kiểm tra `user.active` ở mỗi request nên khóa tài khoản sẽ chặn ngay).

---

## 4. Kiến thức phần còn lại của hệ thống (nắm ngắn để trả lời khi bị hỏi liên quan)

- **AI Agent (LangGraph — 9 nút):** `guardrails` (chặn prompt injection, ép giá, xử lý khẩn cấp) → `intent` → `extractor` (bóc ngân sách, số chỗ, loại ngân sách giá xe hay lăn bánh) → `questioner` (hỏi bổ sung nếu thiếu) / `confirmation` (xác nhận trước khi ghi đè hồ sơ) → `retrieval` (BM25 + vector/semantic) → `recommend` → `respond` (dùng dữ kiện DB & công cụ tất định `calculate_tco`) → `next_action`.
- **Bộ gợi ý 2 tầng:**
  - *Tầng 1 (lọc cứng):* Loại bỏ 100% xe không đạt ngân sách (hỗ trợ cả `ex_showroom` và `on_road` trừ phí ước tính ~25 triệu) hoặc số chỗ tối thiểu. Nếu không có xe nào đạt → nêu rõ xung đột ràng buộc.
  - *Tầng 2 (xếp hạng):* Kết hợp mô hình **LightGBM (LambdaRank)** với điểm theo luật; nếu không tải được mô hình thì fallback về bộ luật.
- **Quản trị Admin:** Phê duyệt dữ liệu catalog theo quy trình 2 bước (có nguồn `source_id` và khoảng thời gian hiệu lực `[effective_from, effective_to)`), ghi **Admin Audit Log** bất biến (trước/sau/lý do).
- **Triển khai & Giám sát:** Docker Compose cục bộ; bản trực tuyến trên Vercel (Frontend) + AWS EC2 (Caddy TLS, FastAPI, PostgreSQL) kèm Prometheus, Alertmanager, Grafana, Sentry, PostHog.

---

## 5. Số liệu kiểm thử & đánh giá chính trong báo cáo (học thuộc để dẫn chứng)

| Hạng mục | Kết quả chính | Lưu ý phạm vi (tránh nói quá!) |
| :--- | :--- | :--- |
| **Kiểm thử chức năng & hành trình** | Tạo tài khoản/đăng nhập `200`; tạo lái thử `201`; API tính sạc `540.000 đ/tháng` (15 kWh/100km), nhập `0 km` bị từ chối `422`; tìm trạm sạc đề xuất trạm gần nhất; chạy lại bộ test tự động **38/38 đạt (6,88s)**. | Kiểm thử trên môi trường Docker cục bộ với dữ liệu kiểm thử. |
| **Kiểm thử chịu tải (k6 — AWS `t3.medium`, 16/10/2026)** | Nhóm API đọc catalogue (list/filter/detail):<br>• **1 worker:** 97,1% thành công (**368 lỗi**), 100 VU sụp còn ~2 req/s, P50/P95 > 10s, **162 lần chạm giới hạn pool DB**.<br>• **2 worker:** **100% thành công (0 lỗi)**, TB 42 req/s, ở 100 VU đạt 45 req/s, P50 1,5s / P95 4,2s, CPU ~98%. | Chỉ đo nhóm API đọc catalogue trên máy `t3.medium` (khác bản online `t3.small` ở mục triển khai). Chưa đo tải riêng cho AI Chat, đăng nhập hay tạo lead. |
| **Hiệu năng API cục bộ (Docker, tuần tự 30 lần)** | So sánh 2 phiên bản: P50 **5,12 ms** / P95 **7,29 ms**<br>Dự toán tiền sạc: P50 **9,86 ms** / P95 **17,29 ms**<br>Gợi ý từ hồ sơ: P50 **98,06 ms** / P95 **225,37 ms** | Đo tuần tự cục bộ đầu vào cố định; chưa tính thời gian render giao diện hay độ trễ LLM/bản đồ ngoài. |
| **Kiểm thử hồi quy hội thoại AI** | **111/116 đạt (95,7%)** trước sửa → **116/116 đạt** sau sửa trên PostgreSQL. | Bộ Golden ngày 17/10/2026 đạt **45/50 (90%)** — cần đánh giá độc lập thêm cho bản bàn giao mới. |
| **Benchmark bộ gợi ý (nhãn giả lập)** | Trên 45 hồ sơ có thể phân biệt thứ hạng: **LightGBM NDCG@3 = 0,9891** vs **Bộ luật = 1,0000** (chênh lệch 0,0109). | **Trung thực học thuật:** vì nhãn giả lập sinh ra từ chính điểm luật (+ nhiễu) nên bộ luật đạt tối đa; chưa chứng minh mô hình nào tốt hơn với người dùng thật (50 hồ sơ độc lập đang chờ gán nhãn). |

---

## 6. CẢNH BÁO: Các điểm lệch giữa Báo cáo PDF, Tài liệu cũ và Bản chạy hiện tại

> **Rất quan trọng!** Hội đồng có thể đọc báo cáo và mở demo trực tiếp cùng lúc. Nếu nắm rõ bảng này, bạn sẽ trả lời cực kỳ tự tin và trung thực.

| Hạng mục | Báo cáo PDF / Tài liệu cũ nói | Bản hệ thống hiện tại thực tế | Cách trả lời khéo léo |
| :--- | :--- | :--- | :--- |
| **Truy cập trang `/recommendations`** | Báo cáo UC-10 (tr.75–76) và tài liệu kiến trúc ghi **bắt buộc đăng nhập**. | Router hiện tại đã **mở công khai cho cả Guest** (dùng được trước khi đăng nhập). | *"Trong thiết kế ban đầu ở báo cáo nhóm giới hạn cho khách đã đăng nhập để gắn hồ sơ lưu sẵn; khi hoàn thiện trải nghiệm O2O nhóm mở thêm cho khách vãng lai thử nghiệm nhanh theo tiêu chí nhập trực tiếp."* |
| **Xác thực Email OTP** | Báo cáo ghi *"khi cấu hình yêu cầu"*. | Mặc định **tắt (`EMAIL_OTP_ENABLED=false`)** ở local; bật qua SMTP trên môi trường triển khai thật. | *"Hệ thống hỗ trợ đầy đủ OTP (6 số, 10 phút, HMAC, chống spam gửi lại) và bật/tắt bằng biến cấu hình để thuận tiện kiểm thử tự động cục bộ."* |
| **Lưu trữ Rate Limiter** | Tài liệu kiến trúc cũ ghi đếm trong bộ nhớ tiến trình (in-process). | Code hiện tại **ưu tiên Redis (sliding window Lua script)**, tự fallback về bộ nhớ tiến trình nếu không có Redis. | *"Khi triển khai có Redis, bộ đếm dùng chung giữa nhiều worker; môi trường gọn không bật Redis thì tự động fallback về bộ nhớ tiến trình."* |
| **Thu hồi Lead quá SLA** | Tài liệu cũ ghi chưa tự động thu hồi; README ghi ngắn gọn *"60s"*. | Worker chạy nền **chu kỳ 60 giây** kiểm tra: (1) cảnh báo Admin khi lead mới **30 phút** chưa ai nhận, (2) thu hồi lead đã nhận nhưng không hoạt động quá **4 giờ** (`240 phút`) trả về pool. | *Đọc đúng 3 con số: **quét mỗi 60 giây** — **cảnh báo sau 30 phút** — **thu hồi sau 4 giờ** (cấu hình được qua biến môi trường).* |
| **SSE khi chạy 2 worker** | `docs/architecture/00-overview.md` nêu rủi ro: SSE broker nằm **trong bộ nhớ process**. | Đúng — `NotificationBroker` hiện vẫn là in-process. Nếu prod chạy 2 worker, sự kiện phát ở worker A có thể không đẩy tới kết nối ở worker B. | *"Đây là giới hạn đã biết: Claim vẫn tuyệt đối chính xác nhờ khóa điều kiện ở PostgreSQL, và giao diện tự reload khi reconnect/poll 60s nên không mất dữ liệu. Hướng nâng cấp đa worker là chuyển broker sang Redis Pub/Sub hoặc PostgreSQL `LISTEN/NOTIFY`."* |
| **Nơi tính TCO dài hạn** | Báo cáo mô tả gọi công cụ tất định `calculate_tco`. | UI tính phản hồi tức thời phía trình duyệt + gọi đồng bộ API backend (debounce 350ms), **nhưng chưa lấy JSON API về ghi đè số đang hiển thị**. | *"Cả hai bên cùng áp dụng công thức tất định; ở bản tiếp theo nhóm sẽ chốt lấy phản hồi API làm nguồn hiển thị duy nhất để đảm bảo đồng nhất tuyệt đối giữa UI và AI Copilot."* |
| **Thông số máy chủ triển khai** | Báo cáo mục 5.1.1.2 ghi `t3.small`, `ap-southeast-2`, Postgres 16; mục 5.3 load test ghi `t3.medium`, Postgres 18.6. | Hai bản/môi trường thử nghiệm khác nhau (như chính báo cáo mục 5.3.3 đã lưu ý). | *Không gộp kết quả load test của `t3.medium` để kết luận cho máy `t3.small`.* |

---

## 7. Ngân hàng câu hỏi hội đồng hay hỏi & gợi ý trả lời ngắn gọn

### Nhóm 1 — Tổng quan & Nghiệp vụ
1. **Điểm mới/khác biệt của nền tảng so với website VinFast hiện có là gì?**
   - Web truyền thống tách rời việc xem thông số, tính chi phí và form lái thử — khách tự lọc, tự đối chiếu, gửi form chỉ còn thông tin liên hệ. Hệ thống của nhóm nối liền mạch: **nhu cầu & bối cảnh (kể cả xe đã so sánh/AI đề xuất) → lọc & xếp hạng kèm lý do → chuyển giao có cấu trúc tới đúng showroom → xử lý & duyệt đề xuất (HITL) trên cổng nhân viên**.
2. **Phần bạn phụ trách đóng vai trò gì trong bức tranh chung?**
   - Tôi xây dựng toàn bộ lớp tương tác người dùng (khách hàng và nhân viên) cho luồng nghiệp vụ chính từ khám phá xe, so sánh, dự toán chi phí, đặt tư vấn/lái thử đến tiếp nhận, theo dõi lead và quản lý lịch lái thử — đồng thời đảm bảo tính nhất quán dữ liệu, trạng thái xác thực và trải nghiệm thời gian thực với backend.
3. **Tại sao không làm chức năng đặt cọc hay trả góp?**
   - Vì đề tài tập trung giải quyết bài toán cốt lõi trước quyết định mua (làm rõ nhu cầu, so sánh, chi phí sở hữu, chuyển giao showroom). Đặt cọc/thanh toán/tín dụng đòi hỏi tích hợp cổng thanh toán, KYC và quy định pháp lý ngân hàng nằm ngoài phạm vi thời gian đồ án.

### Nhóm 2 — Catalogue, So sánh & TCO
4. **Dữ liệu xe lấy từ đâu? Làm sao tránh hiển thị thông tin sai hoặc lỗi thời?**
   - Dữ liệu được nhóm thu thập từ nguồn công khai chính thức của VinFast, chuẩn hóa và gắn kèm nguồn (`source_id`), trạng thái xác minh và thời gian hiệu lực. Trên giao diện catalogue/chi tiết chỉ ưu tiên thông số đã xác minh; Admin có quy trình duyệt 2 bước và lưu Audit Log khi cập nhật.
5. **Trong bảng So sánh, vì sao không dùng dấu "-" cho cả "không có" và "chưa công bố"?**
   - Vì gây hiểu nhầm nghiêm trọng cho người mua: *"Không"* nghĩa là hãng xác nhận phiên bản không trang bị tính năng đó; *"Không công bố"* nghĩa là thiếu nguồn xác minh. Ngoài ra dấu ★ đánh dấu ưu thế chỉ được bật khi hai xe chênh lệch **có vs không đã xác minh**.
6. **Khách so sánh 2 xe mà một xe đo theo `NEDC`, một xe đo theo `WLTP` thì xử lý sao?**
   - Hiển thị kèm rõ nhãn chuẩn đo và ghi chú không nên so sánh cơ học trực tiếp hai con số vì phương pháp thử nghiệm khác nhau.
7. **Vì sao phải tách riêng Chi phí lăn bánh và TCO dài hạn?**
   - Hai khái niệm phục vụ 2 câu hỏi tài chính khác nhau: *Lăn bánh* là số tiền cần bỏ ra ngay lúc mua theo quy định pháp luật hiện hành (trước bạ 0% BEV, biển số, đường bộ, TNDS, đăng kiểm); *TCO dài hạn* là chi phí vận hành & khấu hao sau 3–10 năm phụ thuộc thói quen đi lại, giá điện và ưu đãi miễn phí sạc/thuê pin.
8. **Nếu người dùng không chọn mua pin mà thuê pin, hoặc được miễn phí sạc V-GREEN thì TCO xử lý thế nào?**
   - Người dùng chọn trực tiếp số tháng miễn phí sạc (0 / 12 / 24 tháng — chỉ tính tiền điện cho phần tháng vượt ưu đãi) và chuyển đổi *Mua đứt pin / Thuê pin* để cộng phí thuê pin hàng tháng vào tổng chi phí vận hành.
9. **Số tiền TCO trên web và khi hỏi AI Copilot có bị lệch nhau không?**
   - Cả hai đều dùng công thức tính toán tất định (không để LLM tự tính). Tuy nhiên ở bản hiện tại, UI tính phản hồi nhanh phía trình duyệt và gọi API đồng bộ nền nhưng chưa ghi đè hiển thị bằng kết quả API — nhóm đã xác định điểm cần chuẩn hóa để backend làm nguồn duy nhất (`single source of truth`) ở giai đoạn tiếp theo.
10. **Tại sao chính sách lệ phí trước bạ lại là 0%?**
    - Theo Nghị định 51/2025/NĐ-CP và Nghị định 202/2026/NĐ-CP, ô tô điện chạy pin (BEV) đăng ký lần đầu được miễn 100% lệ phí trước bạ đến hết ngày **31/12/2030**.

### Nhóm 3 — Tư vấn, Lái thử, Lead & Lịch hẹn
11. **Nếu khách bấm nút "Gửi đăng ký" 2 lần liên tiếp hoặc mạng chập chờn tự retry thì có sinh 2 lead trùng không?**
    - Không. Phía giao diện khóa thao tác ngay khi đang gửi (`busy`/flag) và tạo một mã **`idempotency_key`** (UUID) gắn với biểu mẫu. Phía DB đặt ràng buộc duy nhất `(customer_id, idempotency_key)` nên các request lặp lại đều hội tụ về cùng một bản ghi.
12. **Tại sao form Đặt lái thử bắt buộc chọn showroom còn form Yêu cầu tư vấn thì không?**
    - Lái thử đòi hỏi khách đến đúng địa điểm có xe phục vụ thực tế nên bắt buộc chọn showroom. Tư vấn qua điện thoại thì linh hoạt hơn; nếu khách chưa chọn showroom, hệ thống tự định tuyến dự phòng theo thành phố của khách rồi đến toàn hệ thống.
13. **Khách mở trang đặt lái thử buổi sáng rồi để tab tới chiều mới bấm gửi thì khung giờ sáng xử lý sao?**
    - Trang có đồng hồ nội bộ tự kiểm tra lại mỗi 30 giây (và khi focus lại tab) theo múi giờ showroom để tự khóa các khung giờ đã bắt đầu; backend cũng kiểm tra lại lần nữa trước khi lưu.
14. **Nếu showroom khách chọn không còn tư vấn viên nào đang làm việc thì lead có bị treo không?**
    - Không. Thuật toán định tuyến tự mở rộng pool theo thứ tự **Showroom → Thành phố → Toàn hệ thống**, đồng thời gửi cảnh báo ngoại lệ **`lead_no_team`** tới Admin để kịp thời phân bổ nhân sự.
15. **Hai tư vấn viên cùng nhìn thấy 1 lead mới và bấm "Nhận lead" đúng cùng một mili-giây thì ai thắng?**
    - Giao diện không tự quyết định. Backend thực hiện **một câu UPDATE nguyên tử có điều kiện** (`WHERE consultant_id IS NULL`) trong PostgreSQL: đúng **1 người thắng** (`200`), người đến sau nhận `409 Conflict` (*"Lead đã được tiếp nhận."*) và ẩn tên người thắng đối với đồng đội.
16. **Nếu một tư vấn viên nhận lead xong rồi bỏ quên không gọi thì sao?**
    - Tiến trình nền backend kiểm tra mỗi **60 giây**. Nếu lead `claimed` không có hoạt động quá **4 giờ** (`LEAD_CLAIM_SLA_MINUTES = 240`), hệ thống tự thu hồi đưa về pool mở (`sla_reclaimed`) và đẩy SSE thông báo cho đội ngũ và khách. Trước đó, nếu lead `new` quá **30 phút** chưa ai nhận, Admin cũng nhận cảnh báo `lead_unclaimed`.
17. **Vì sao đóng lead không gọi là "Chốt bán thành công (Converted)"?**
    - Vì thực tế gọi điện tư vấn không đồng nghĩa khách đã mua xe. Nhóm chuẩn hóa vòng đời thành **Mới → Đã nhận → Đã tư vấn → Hoàn tất** (hoặc *Không liên hệ được / lost*) kèm phân loại độ tiềm năng (`hot` / `considering` / `no_need`), khớp đúng công việc thực tế và giúp báo cáo phân tích không đánh đồng số cuộc gọi với doanh số.
18. **Vì sao không cho phép đóng lead khi vẫn còn lịch lái thử đang chờ?**
    - Để tránh trạng thái dữ liệu mâu thuẫn (hồ sơ cha đã đóng mà lịch hẹn con vẫn đang mở chờ khách tới showroom). Mọi lịch lái thử phải chuyển sang `completed` hoặc `cancelled` trước khi đóng lead.
19. **Tại sao bảng Kanban không cho kéo thả thẳng sang cột "Đã tư vấn" hay "Hoàn tất"?**
    - Vì chuyển sang hai trạng thái đó bắt buộc có dữ liệu nghiệp vụ đi kèm (phân loại mức độ tiềm năng; kiểm tra lịch lái thử & chọn lý do đóng lead). Kanban chỉ cho kéo thả trực tiếp sang `lost` (có hộp xác nhận); hai bước kia hướng người dùng mở trang chi tiết lead để nhập đầy đủ.
20. **Vì sao hệ thống cho phép 2 khách đặt trùng cùng một khung giờ, cùng mẫu xe tại cùng showroom?**
    - Đây là quyết định nghiệp vụ được nhóm thống nhất: một showroom có thể bố trí nhiều xe lái thử/nhân viên cùng khung giờ; không chặn cứng giúp tránh từ chối sai khách hàng. Tư vấn viên sẽ kiểm tra khả năng phục vụ thực tế khi xác nhận lịch.
21. **Nhân viên có thể sửa lại lead sau khi đã đóng không?**
    - Không. Lead ở trạng thái cuối (`completed` / `lost`) là **chỉ đọc (read-only)** để bảo toàn tính toàn vẹn lịch sử; nếu khách phát sinh nhu cầu mới sẽ tạo một lead mới.

### Nhóm 4 — Realtime & Kỹ thuật giao diện
22. **Tại sao dùng SSE mà không dùng WebSocket hay Polling?**
    - Thông báo lead/lịch hẹn chỉ cần truyền **một chiều** từ server xuống client (mọi hành động ghi đều qua REST). SSE nhẹ hơn WebSocket, chạy trên HTTP thuần đi qua proxy/firewall dễ hơn, có giữ kết nối tự động; so với polling thì độ trễ gần như tức thời và tiết kiệm tài nguyên hơn.
23. **Mạng chập chờn làm đứt luồng SSE thì nhân viên có bị mất lead không?**
    - Không. Dữ liệu thật luôn nằm ở PostgreSQL. Client tự reconnect theo backoff (1s → 30s) và **tự gọi REST API tải lại danh sách** mỗi lần kết nối lại hoặc khi nhận sự kiện `resync` (tràn queue 100 tin), kèm poll dự phòng chậm 60 giây.
24. **Hệ thống chạy 2 worker backend thì SSE có vấn đề gì không?**
    - Có — đây là giới hạn đã biết do broker hiện nằm trong bộ nhớ tiến trình (`in-process`). Nếu người nhận nối vào worker B trong khi request tạo lead chạy ở worker A, thông báo tức thời có thể bị lỡ cho đến khi reconnect/poll lại. Tuy nhiên thao tác **Claim** vẫn chính xác 100% nhờ DB. Hướng nâng cấp là dùng **Redis Pub/Sub** hoặc **PostgreSQL `LISTEN/NOTIFY`**.
25. **Tại sao trong dự án nói có TypeScript nhưng vẫn phải kiểm tra dữ liệu ở Backend?**
    - TypeScript chỉ kiểm tra kiểu **tĩnh lúc biên dịch/phát triển**; khi chạy thật trên trình duyệt, dữ liệu HTTP có thể bị thay đổi hoặc gửi thẳng bằng công cụ như Postman/curl bỏ qua giao diện. Do đó Backend luôn là chốt chặn kiểm tra duy nhất đáng tin cậy.

### Nhóm 5 — Bảo mật & Phân quyền
26. **Nếu một khách hàng biết đường dẫn `/staff/leads` và cố tình gõ vào trình duyệt (hoặc gọi thẳng API `/api/v1/admin/...`) thì chuyện gì xảy ra?**
    - Ở giao diện, Route Guard chặn và chuyển về trang phù hợp; quan trọng hơn, ở backend mọi API nhân viên/quản trị đều xác minh JWT + vai trò (`require_staff`/`require_admin`) và trả **`HTTP 403 Forbidden`**.
27. **Tại sao sai cổng đăng nhập (ví dụ Admin đăng nhập ở trang Khách) lại kiểm tra mật khẩu trước rồi mới báo lỗi 403?**
    - Để kẻ tấn công thử mật khẩu sai không thể dựa vào thông báo lỗi mà đoán được tài khoản đó là khách hàng, tư vấn viên hay admin (tránh lộ thông tin vai trò / user enumeration).
28. **Tại sao lại lưu token tách riêng cho từng cổng và theo `sessionStorage` của từng tab?**
    - Để một người (hoặc khi demo/kiểm thử) có thể mở song song 1 tab Khách và 1 tab Nhân viên mà không bị ghi đè phiên đăng nhập sang nhau; đồng thời giới hạn ảnh hưởng khi đăng xuất hoặc hết hạn phiên.
29. **Vì sao không dùng `EventSource` mặc định cho SSE?**
    - Vì `EventSource` chuẩn không cho đính kèm header `Authorization: Bearer ...`; nếu đưa JWT lên query string URL thì rất dễ bị lộ trong log của reverse proxy, server hoặc lịch sử trình duyệt. Nhóm dùng `fetch` streaming để giữ token an toàn trong header.
30. **Hội đồng thấy JWT lưu ở `sessionStorage`/`localStorage` có thể bị đánh cắp nếu dính XSS — em giải quyết thế nào?**
    - Hiện tại nhóm giảm thiểu bề mặt XSS bằng React auto-escape, làm sạch chuỗi đầu vào (`sanitizeText`), không render HTML thô và luôn kiểm tra lại ở backend. Nếu đưa vào vận hành thương mại thực tế, hướng nâng cấp chuẩn là **Access Token ngắn hạn + Refresh Token trong Cookie `HttpOnly; Secure; SameSite`** kết hợp header **CSP**.
31. **Làm sao đảm bảo hệ thống chống spam và brute-force đăng nhập?**
    - 4 lớp: (1) Mật khẩu băm bcrypt, tối thiểu 8 ký tự (khách) / 12 ký tự (nhân viên); (2) Khóa tạm tài khoản nhân viên sau **5 lần sai / 15 phút** (`429`); (3) Rate limiting sliding window theo IP (Redis + fallback in-process) cho đăng nhập, đăng ký, OTP và chat; (4) Hỗ trợ xác thực OTP email (mã băm HMAC, hết hạn 10 phút, tối đa 5 lần thử).

### Nhóm 6 — Đánh giá & Hướng phát triển
32. **Kết quả kiểm thử chịu tải chứng minh điều gì và chưa chứng minh điều gì?**
    - Đã chứng minh khi tăng từ 1 lên **2 worker**, nhóm API đọc catalogue trên máy `t3.medium` đạt **100% thành công ở 100 VU (45 req/s, P95 4,2s)** thay vì nghẽn pool DB gây 368 lỗi. Chưa chứng minh khả năng chịu tải của AI Chat, xác thực, ghi lead/lái thử, hay của bản online `t3.small` — cần kịch bản tải riêng và cần cấu hình/tối ưu thêm pool DB & Redis cache dùng chung.
33. **Nếu có thêm thời gian, bạn sẽ cải tiến gì ở phần giao diện và luồng của mình?**
    - (1) Lấy phản hồi API backend làm nguồn hiển thị duy nhất cho TCO dài hạn; (2) Chuyển SSE broker sang **Redis Pub/Sub** để hỗ trợ nhiều worker/replica không bị trễ thông báo; (3) Nâng cấp lưu phiên sang **HttpOnly Cookie + Refresh Token** + CSP; (4) Bổ sung kiểm soát **khung giờ/số lượng xe lái thử thực tế tại từng showroom** và tự động nhắc lịch SMS/email; (5) Hoàn thiện đánh giá người dùng thật trên giao diện khách & tư vấn viên.

---

## 8. Checklist 60 giây trước khi vào phòng bảo vệ

- [ ] **Phạm vi mình làm:** Giao diện React/TypeScript cho **Catalogue, Chi tiết xe, So sánh, Lăn bánh/TCO, Tư vấn/Lái thử, Theo dõi Lead & Lịch hẹn** (khách + nhân viên).
- [ ] **Ngoài phạm vi:** Không đặt cọc, không thanh toán online, không hồ sơ trả góp, không trạng thái trống trụ sạc theo thời gian thực.
- [ ] **Con số vàng:**
  - Guest chat **5 lượt**; Rate limit chat khách **30/ngày/IP**, login **10/phút**, register **10/giờ**.
  - Mật khẩu tối thiểu: khách **8**, nhân viên **12**; Khóa nhân viên: **5 lần sai / 15 phút**.
  - OTP: **6 số**, **10 phút**, tối đa **5 lần thử**, chờ gửi lại **60 giây**, lưu **HMAC**.
  - Lệ phí trước bạ BEV **0%** đến **31/12/2030**; Biển số KV I **14 triệu** / KV II **140 nghìn**; Đường bộ **1,56 triệu/năm**; V-GREEN **3.858 ₫/kWh** vs tại nhà **2.600 ₫/kWh**.
  - Routing Lead: **Showroom → Thành phố → Toàn hệ thống**.
  - SLA: Quét nền mỗi **60 giây** | Cảnh báo Admin chưa ai nhận sau **30 phút** | Thu hồi lead không hoạt động sau **4 giờ (240 phút)**.
  - SSE: Keepalive **15 giây**, queue **100**, reconnect backoff **1s → 30s**, poll dự phòng **60 giây**.
  - Kiểm thử: **38/38** test nhóm chức năng; k6 2 worker **100% (45 req/s, P95 4,2s, 100 VU)** trên `t3.medium`; hồi quy chat **116/116**; LightGBM NDCG@3 **0,9891** vs luật **1,0000** (nhãn giả lập).
- [ ] **3 nguyên tắc trả lời ghi điểm nhất:**
  1. **Trung thực dữ liệu:** Phân biệt *"Không"* vs *"Không công bố"*, cảnh báo `NEDC` vs `WLTP`, công khai việc nhãn LightGBM là giả lập.
  2. **Backend là chốt chặn cuối:** UI/TypeScript chỉ hỗ trợ UX, mọi phân quyền, validate, chống trùng (`idempotency_key`), tranh chấp (`UPDATE ... WHERE consultant_id IS NULL` → `409`) đều do server & DB quyết định.
  3. **Chủ động nêu rõ giới hạn:** SSE broker còn in-process khi chạy nhiều worker; JWT lưu web storage (hướng nâng cấp `HttpOnly` cookie); TCO dài hạn cần chốt backend làm single source of truth; chưa chặn trùng lịch lái thử theo quyết định nghiệp vụ.
