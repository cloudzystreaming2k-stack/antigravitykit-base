# Hướng dẫn sử dụng Antigravity Kit

Tài liệu này hướng dẫn cách sử dụng Antigravity Kit đã được tích hợp vào dự án của bạn.

## 1. Tổng quan
Antigravity Kit là bộ công cụ cung cấp các "nhân viên ảo" (Agents), kỹ năng chuyên môn (Skills) và quy trình làm việc chuẩn (Workflows) để hỗ trợ lập trình.

## 2. Các thành phần cốt lõi

### 🤖 Agents (Tác nhân AI)
Agents là các chuyên gia AI trong từng lĩnh vực cụ thể.
- **Frontend Specialist**: Chuyên về UI/UX, React, CSS.
- **Backend Specialist**: Chuyên về API, Database, Logic.
- **Security Auditor**: Chuyên về bảo mật.
- **Mobile Developer**: Chuyên về iOS/Android.
- ... và nhiều agent khác (xem trong `.agent/agents/`).

### 📚 Skills (Kỹ năng)
Là các module kiến thức mà Agent có thể "đọc" để học cách giải quyết vấn đề.
Ví dụ: `react-best-practices`, `clean-code`, `api-design`.
Bạn không cần gọi skill thủ công, Agent sẽ tự động load khi cần.

### ⚡ Workflows (Quy trình)
Là các quy trình chuẩn được kích hoạt bằng lệnh slash `/`.
Ví dụ: `/brainstorm` để thảo luận ý tưởng, `/debug` để sửa lỗi.

## 3. Cách tương tác

Có 3 cách chính để làm việc với hệ thống:

### Cách 1: Tự động (Khuyên dùng) - Luôn hoạt động
Ngay cả khi bạn chat bình thường mà không dùng lệnh `/`, hệ thống **Intelligent Routing** vẫn luôn tự động phân tích và chọn Agent phù hợp nhất.
> **Ví dụ:**
> - Bạn: "Nút đăng nhập bị lệch trên mobile"
> - AI: 🤖 *Applying @frontend-specialist + @mobile-developer...*

### Cách 2: Sử dụng Slash Commands
Khi bạn muốn thực hiện một quy trình cụ thể đã được định nghĩa. Xem chi tiết tại [CHI_TIET_LENH_SLASH.md](file:///d:/project1/CHI_TIET_LENH_SLASH.md).
- `/plan`: Lên kế hoạch dự án.
- `/create`: Tạo tính năng mới.
- `/debug`: Tìm và sửa lỗi.
- `/brainstorm`: Thảo luận tìm giải pháp, ý tưởng.

### Cách 3: Chỉ định Agent (Override)
Nếu bạn muốn ép buộc sử dụng một Agent cụ thể.
> **Ví dụ:** "@security-auditor hãy kiểm tra lại file này xem có lỗ hổng không."

## 4. Các quy tắc quan trọng (GEMINI.md)

Hệ thống hoạt động dựa trên các luật trong file `.agent/rules/GEMINI.md`.

### 🛑 Socratic Gate (Hỏi trước khi làm)
Với các yêu cầu phức tạp, AI **bắt buộc** phải đặt câu hỏi (3-5 câu) để làm rõ yêu cầu trước khi viết code.
> **Mục đích:** Tránh hiểu sai ý và làm lại từ đầu.

### 🧹 Clean Code
Mọi code được viết ra đều phải tuân thủ chuẩn `clean-code`:
- Đơn giản, trực tiếp.
- Có test đi kèm (nếu cần).
- Tuân thủ các nguyên tắc thiết kế hiện đại.

## 5. Tài liệu tham khảo
- **Danh sách đầy đủ Agents/Skills**: Xem thư mục `.agent/agents` và `.agent/skills`.
- **CLI**: Sử dụng `ag-kit status` để kiểm tra trạng thái cài đặt.
