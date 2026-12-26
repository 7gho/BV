# Tóm tắt Công nghệ Frontend — Ôn bảo vệ (Tối đa 2 trang)

> Phạm vi: Công nghệ, lý do lựa chọn, bảo mật, realtime và hiệu năng cho **giao diện React/TypeScript** (Khách hàng & Nhân viên). Không nhắc lại luồng chức năng hay chi tiết code.

---

## 1. Stack công nghệ & lý do lựa chọn

| Công nghệ | Vai trò | Vì sao chọn (điểm trả lời hội đồng) |
| :--- | :--- | :--- |
| **React 19** | Xây dựng giao diện theo component (SPA) | Tái sử dụng tốt (thẻ xe, bảng so sánh, biểu mẫu, hộp thoại); cập nhật giao diện tối ưu qua cơ chế render chọn lọc. |
| **TypeScript 6** | Kiểu tĩnh cho dữ liệu API, props, state | Phát hiện sai lệch hợp đồng dữ liệu FE–BE ngay lúc biên dịch (`tsc`). **Lưu ý:** không thay thế validate ở backend vì kiểu tĩnh biến mất khi chạy thật. |
| **Vite 8** | Máy chủ dev & bundler production | Khởi động/HMR nhanh hơn công cụ cũ; đóng gói tách chunk tối ưu cho React SPA. |
| **React Router 7** | Điều hướng phía client & bảo vệ route | Chia tách layout công khai và cổng nhân viên; kết hợp `React.lazy` (code-splitting) và Route Guard theo vai trò. |
| **Zustand 5** | Quản lý trạng thái dùng chung | Nhẹ, ít boilerplate hơn Redux; tách rõ store xác thực, store ứng dụng/hồ sơ và store trải nghiệm xe. Trạng thái lọc/so sánh đặt thêm trên **URL** để chia sẻ link & không mất khi tải lại. |
| **Fetch API + SSE** | Giao tiếp Backend (REST & Realtime) | Đủ gọn không cần Axios/WebSocket; dùng `AbortController` kiểm soát timeout (45s) và hủy request khi rời trang. |
| **framer-motion** | Hiệu ứng chuyển cảnh | Mượt mà và tôn trọng cài đặt giảm chuyển động của thiết bị (`reducedMotion`). |
| **Recharts / Leaflet / i18next** | Biểu đồ / Bản đồ trạm sạc / Đa ngôn ngữ (vi/en) | Recharts chỉ tải ở chunk cổng nhân viên (không làm nặng trang khách); Leaflet hiển thị trạm sạc nhẹ; i18next chuẩn hóa nhãn giao diện. |
| **Sentry & PostHog** | Giám sát lỗi & hành vi người dùng | Bắt lỗi runtime trên trình duyệt (ẩn & xóa source map khỏi bản build public); PostHog không cookie, không theo dõi trang `/staff`. |

---

## 2. Giao tiếp API & Cập nhật thời gian thực (SSE)

- **Chuẩn hóa một lớp gọi API duy nhất:** Tự động đính kèm token, đặt timeout, ánh xạ lỗi chuẩn (`401` hết hạn, `403` không quyền, `404` không thấy, `422` dữ liệu sai, `409` xung đột) thành thông báo dễ hiểu.
- **Vì sao chọn SSE (Server-Sent Events) thay vì WebSocket hay Polling?**
  - Thông báo lead/lịch hẹn chỉ cần **1 chiều** từ server xuống trình duyệt (mọi thao tác ghi đều đi qua REST API).
  - SSE chạy trên HTTP chuẩn, đi qua reverse proxy (Nginx/Caddy) dễ dàng, tiết kiệm tài nguyên hơn polling liên tục.
- **Vì sao đọc SSE bằng `fetch` streaming thay vì `EventSource` mặc định?**
  - `EventSource` không gửi được header `Authorization`. Nếu nhét JWT vào URL sẽ bị lộ trong log server/proxy/trình duyệt. Dùng `fetch` + `TextDecoderStream` giúp giữ token an toàn trong header.
- **Chịu lỗi kết nối:** Tự kết nối lại theo *exponential backoff* (`1s → 30s`); mỗi lần kết nối lại hoặc nhận `resync` (tràn hàng đợi) sẽ tải lại dữ liệu từ REST API để không mất sự kiện; có polling chậm dự phòng `60s` (tạm dừng khi tab ẩn) và dừng hẳn khi gặp `401/403`.

---

## 3. Bảo mật & Quản lý phiên phía Frontend

- **Phòng thủ nhiều lớp:** Ẩn menu và Route Guard chỉ để cải thiện trải nghiệm (UX), **không phải bảo mật thật**. Mọi phân quyền và phạm vi dữ liệu đều do backend kiểm tra lại trên từng request.
- **Tách phiên theo cổng & theo tab:**
  - Hai khóa token riêng cho cổng **Khách** và cổng **Nhân viên**.
  - Đọc phiên runtime chỉ từ **`sessionStorage` của riêng tab đó** (`localStorage` chỉ giữ bản sao khi bật *Ghi nhớ* để nạp một lần khi mở tab mới) → mở 2 tab song song không bị ghi đè tài khoản.
- **Quản lý trạng thái xác thực tường minh (4 trạng thái):** `loading | authenticated | anonymous | expired`.
  - Gặp `401` (khi có gửi token) → chuyển `expired`, giữ bản nháp đang thao tác để đăng nhập lại.
  - Gặp `403` (sai quyền) → **không** coi là hết hạn phiên.
  - Đăng xuất → xóa token và cô lập dữ liệu người dùng cũ để người sau không thấy lại.
- **Chống XSS, CSRF & gửi trùng:**
  - React tự escape khi render (không render HTML thô); làm sạch chuỗi & kiểm tra định dạng phía form (phản hồi nhanh), backend validate lại toàn bộ.
  - Gửi JWT qua header `Authorization` (không dùng cookie tự động) → tránh CSRF cổ điển; backend giới hạn `CORS_ORIGINS`.
  - Khóa nút submit + đính kèm `idempotency_key` (UUID) tránh bấm đúp/retry mạng tạo dữ liệu trùng.
  - Giám sát không gửi thông tin định danh cá nhân (PII).
- **Hạn chế bảo mật cần nắm (nếu hội đồng vặn):** Lưu JWT ở Web Storage (`sessionStorage`/`localStorage`) có rủi ro nếu ứng dụng dính XSS. *Hướng nâng cấp:* **Access Token ngắn hạn + Refresh Token trong Cookie `HttpOnly; Secure; SameSite`** kèm **CSP (Content Security Policy)**.

---

## 4. Hiệu năng, Đóng gói & Triển khai

- **Tối ưu tải trang:** Code-splitting theo từng route (`React.lazy` + `Suspense`), tách riêng chunk biểu đồ Recharts của trang nhân viên; ảnh tĩnh được nén (`.webp`) và đặt cache dài hạn; tài nguyên build có hash cache `immutable`.
- **Kiểm tra chất lượng:** Kiểm tra kiểu tĩnh (`tsc`), lint (`oxlint`), kiểm thử E2E trình duyệt bằng **Playwright** (hành trình khách, nhân viên, realtime, responsive, nút chết, cô lập phiên).
- **Triển khai:**
  - *Cục bộ:* Build tĩnh chạy trong container **Nginx**, reverse proxy `/api/` về FastAPI.
  - *Trực tuyến:* Deploy lên **Vercel** (CDN tĩnh + rewrite SPA về `index.html`), gọi backend qua `HTTPS` với cấu hình `CORS` khớp domain.

---

## 5. Giới hạn kỹ thuật & Câu hỏi vặn nhanh

| Câu hỏi dễ bị hỏi | Trả lời ngắn gọn |
| :--- | :--- |
| **TypeScript có giúp an toàn dữ liệu lúc chạy không?** | Không. TypeScript chỉ kiểm tra lúc phát triển/build; backend vẫn phải kiểm tra dữ liệu thực tế bằng Pydantic. |
| **Vì sao tách SPA riêng thay vì render SSR (Next.js)?** | Hệ thống thiên về ứng dụng tương tác (showroom, so sánh, tính toán, cổng CRM nội bộ), không phụ thuộc SEO sâu; SPA + CDN đơn giản, triển khai độc lập với FastAPI. |
| **Khi backend chạy nhiều worker thì SSE có ảnh hưởng gì?** | Broker SSE hiện là `in-process`, nên có thể lỡ push nếu client và request ở 2 worker khác nhau. Dữ liệu vẫn an toàn nhờ reload khi reconnect/poll và DB quyết định tính đúng đắn; nâng cấp sau bằng Redis Pub/Sub hoặc PostgreSQL `LISTEN/NOTIFY`. |
| **Nếu người dùng bật F12 sửa giao diện để vào trang Admin?** | Giao diện chỉ bị đổi phía trình duyệt; mọi API nhân viên/quản trị đều bị backend chặn **`403 Forbidden`** vì không có JWT đúng vai trò. |
| **Vì sao không dùng `localStorage` trực tiếp cho mọi tab?** | Dùng `sessionStorage` theo từng tab giúp tách biệt an toàn phiên Khách và Nhân viên khi mở song song, giảm rủi ro nhầm/ghi đè tài khoản. |
| **Frontend tính toán hay Backend tính toán (TCO, So sánh)?** | **So sánh** gọi API backend làm chuẩn; **Lăn bánh** tính theo biểu phí pháp quy cố định trên client; **TCO dài hạn** tính phản hồi tức thời trên client và gọi đồng bộ API backend nền — hướng hoàn thiện là lấy kết quả API backend làm nguồn hiển thị duy nhất. |
