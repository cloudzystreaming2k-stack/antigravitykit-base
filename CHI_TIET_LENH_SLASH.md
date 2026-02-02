# Hướng dẫn chi tiết các lệnh Slash (Slash Commands)

Các lệnh Slash giúp kích hoạt các quy trình làm việc (workflows) chuẩn hóa. Bạn chỉ cần gõ `/` kèm tên lệnh trong khung chat để bắt đầu.

## 1. `/brainstorm` - Thảo luận và Tìm giải pháp
Dùng khi bạn có một ý tưởng nhưng chưa biết nên triển khai thế nào. AI sẽ đưa ra ít nhất 3 phương án kèm ưu/nhược điểm.

- **Mục đích:** Khám phá các lựa chọn trước khi viết code.
- **Ví dụ:**
  - `/brainstorm hệ thống phân quyền user`
  - `/brainstorm phương án quản lý state cho form phức tạp`
  - `/brainstorm cấu trúc database cho ứng dụng mạng xã hội`

## 2. `/plan` - Lập kế hoạch chi tiết (Không viết code)
Dùng để phân rã một yêu cầu lớn thành các nhiệm vụ nhỏ hơn. Lệnh này chỉ tạo file kế hoạch (`.md`), không chỉnh sửa code.

- **Mục đích:** Tạo lộ trình triển khai rõ ràng.
- **Ví dụ:**
  - `/plan xây dựng tính năng giỏ hàng cho web e-commerce`
  - `/plan tích hợp cổng thanh toán Stripe`
  - `/plan refactor module quản lý sản phẩm`

## 3. `/create` - Tạo tính năng hoặc Ứng dụng mới
Dùng để bắt đầu viết code cho một tính năng hoặc ứng dụng hoàn chỉnh dựa trên kế hoạch.

- **Mục đích:** Triển khai code thực tế sau khi đã có kế hoạch hoặc yêu cầu rõ ràng.
- **Ví dụ:**
  - `/create trang landing page giới thiệu dịch vụ`
  - `/create hệ thống login với Google và Facebook`
  - `/create dashboard quản trị cho admin`

## 4. `/debug` - Tìm và Sửa lỗi hệ thống
Kích hoạt quy trình điều tra lỗi một cách khoa học: Thu thập thông tin -> Đưa ra giả thuyết -> Kiểm tra -> Sửa lỗi -> Đề xuất phòng ngừa.

- **Mục đích:** Giải quyết các lỗi runtime, logic hoặc lỗi hiển thị.
- **Ví dụ:**
  - `/debug lỗi không gửi được form đăng ký`
  - `/debug api trả về lỗi 500 khi upload ảnh`
  - `/debug nút bấm không hoạt động trên mobile`

## 5. `/ui-ux-pro-max` - Thiết kế Giao diện Đỉnh cao
Dùng để thiết kế UI với các tiêu chuẩn chuyên nghiệp nhất (50+ style, 90+ bảng màu).

- **Mục đích:** Tạo ra giao diện có tính thẩm mỹ cao, đúng chuẩn UX.
- **Ví dụ:**
  - `/ui-ux-pro-max thiết kế trang chủ phong cách tối giản (minimalism)`
  - `/ui-ux-pro-max giao diện dashboard phong cách glassmorphism`
  - `/ui-ux-pro-max review và cải thiện UX cho trang thanh toán`

## 6. `/test` - Viết và Chạy kiểm thử
Tự động viết unit test, integration test hoặc chạy các bộ test hiện có.

- **Mục đích:** Đảm bảo code chạy đúng và không bị lỗi sau khi sửa đổi.
- **Ví dụ:**
  - `/test viết unit test cho hàm tính tổng giỏ hàng`
  - `/test chạy tất cả các test liên quan đến module auth`

## 7. `/enhance` - Nâng cấp và Tối ưu code
Dùng để cải thiện chất lượng code hiện có (Refactor, tối ưu hiệu năng).

- **Mục đích:** Làm cho code sạch hơn, nhanh hơn mà không đổi logic.
- **Ví dụ:**
  - `/enhance tối ưu hiệu năng render của danh sách sản phẩm`
  - `/enhance refactor component này để dùng React Hooks`

## 8. `/orchestrate` - Phối hợp nhiều Agent
Dùng cho các tác vụ cực kỳ phức tạp cần sự kết hợp của nhiều chuyên gia cùng lúc.

- **Mục đích:** Giải quyết các vấn đề đa chuyên môn (ví dụ: vừa làm backend vừa lo bảo mật).
- **Ví dụ:**
  - `/orchestrate triển khai hệ thống chat real-time có mã hóa đầu cuối`

## 9. Các lệnh hỗ trợ khác
- `/status`: Kiểm tra trạng thái dự án, các file đã thay đổi.
- `/preview`: Khởi động server demo để xem trước thay đổi (nếu có script hỗ trợ).
- `/deploy`: Kiểm tra các tiêu chuẩn trước khi triển khai (security, lint, test).

---
**Mẹo:** Bạn luôn có thể hỏi AI "Cách dùng lệnh /xxx như thế nào?" để nhận được hướng dẫn cụ thể cho tình huống của bạn.
