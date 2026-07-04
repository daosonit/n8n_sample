# GIÁO TRÌNH: TRỞ THÀNH KIẾN TRÚC SƯ N8N (MASTERING N8N)

## 🟢 GIAI ĐOẠN 1: TÂN BINH (The Fundamentals)

_Mục tiêu: Hiểu cách n8n suy nghĩ và cách lắp ráp những viên gạch đầu tiên._

- **Bài 1: Giải phẫu một Workflow.** Triggers (Điểm kích hoạt), Actions (Hành động), và cách dữ liệu chảy qua các Node.
- **Bài 2: Cú pháp "Kéo & Thả" dữ liệu (Expressions).** Cách lấy dữ liệu từ Node A gắn vào Node B một cách linh hoạt.
- **Bài 3: Logic rẽ nhánh cơ bản.** Sử dụng `IF`, `Switch`, và `Filter` để điều hướng dữ liệu theo các kịch bản khác nhau.

## 🟡 GIAI ĐOẠN 2: THỢ SĂN DỮ LIỆU (Data Manipulation)

_Mục tiêu: Xử lý, biến đổi và nhào nặn mọi loại dữ liệu (đặc biệt là JSON) theo ý muốn._

- **Bài 4: Ma trận dữ liệu n8n (The n8n Data Structure).** Hiểu sâu về cấu trúc mảng `[ { json: {} } ]` cốt lõi của n8n. Nếu không hiểu cái này, bạn không thể làm n8n!
- **Bài 5: Node `Set` & `Edit Fields`.** Phù thủy biến đổi dữ liệu không cần code.
- **Bài 6: Vòng lặp (Loops).** Xử lý hàng trăm record cùng lúc với `Loop` (trước đây là `Split In Batches`) mà không bị kẹt hệ thống.

## 🟠 GIAI ĐOẠN 3: KẺ THỐNG TRỊ API (API & Integrations)

_Mục tiêu: Kết nối với BẤT KỲ phần mềm nào trên thế giới, kể cả khi n8n không có sẵn Node cho nó._

- **Bài 7: HTTP Request Node.** Vũ khí tối thượng. Cách gọi REST API (GET, POST, PUT, DELETE).
- **Bài 8: Nghệ thuật Webhook.** Lắng nghe dữ liệu realtime từ hệ thống bên ngoài gửi về n8n.
- **Bài 9: Quản lý Authentication (Xác thực).** Vượt qua các rào cản bảo mật API Keys, Bearer Tokens và OAuth2.

## 🔴 GIAI ĐOẠN 4: HACKER (Custom Code & Advanced Logic)

_Mục tiêu: Phá vỡ mọi giới hạn của No-code bằng JavaScript._

- **Bài 10: Node `Code` (Vua của các Node).** Viết JavaScript/Python trực tiếp để xử lý các logic phức tạp mà các node thường không làm được.
- **Bài 11: Tương tác với File & Binary Data.** Tải file, đọc file CSV, thao tác với hình ảnh/PDF bên trong workflow.

## 🟣 GIAI ĐOẠN 5: KIẾN TRÚC SƯ HỆ THỐNG (Enterprise Architecture)

_Mục tiêu: Xây dựng hệ thống ổn định, không bao giờ sập và dễ bảo trì._

- **Bài 12: Quản lý rủi ro (Error Handling).** Dùng `Error Trigger` và `Continue on Fail` để hệ thống tự động báo lỗi qua Telegram/Slack thay vì "chết đứng".
- **Bài 13: Sub-workflows (Execute Sub-workflow Node).** Module hóa các quy trình lớn thành các khối nhỏ để tái sử dụng (giống như viết hàm trong lập trình).
- **Bài 14: Variables & Environments.** Cách dùng biến môi trường để phân tách môi trường Dev và Production.

---

## 🎯 PHƯƠNG PHÁP HỌC

1. **Thực hành thực tế:** Học qua các Use-case cụ thể áp dụng vào doanh nghiệp.
2. **Tư duy Best Practice:** Không chỉ làm cho nó chạy, mà làm cho nó tối ưu và chuẩn mực.
3. **Bài tập trên Server:** Áp dụng ngay trên server n8n self-hosted (Yêu cầu: **n8n Version 2.28.6** trở lên để đảm bảo giao diện và tính năng đồng nhất với bài giảng).
