# Nhật ký làm việc với AI (giữ - sửa - loại bỏ)

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Cấu trúc HTML5 biểu mẫu liên hệ gồm `.contact-form`, `label` gắn `for`-`id`, `required`, `minlength`, `type="email"` | Giữ | Đúng ngữ nghĩa, có xác thực trình duyệt sẵn mà không cần dùng JavaScript. | 390 px: ô nhập rộng 302 px, cao 44 px; trình duyệt tự báo lỗi khi nhập thiếu hoặc sai định dạng email. |
| CSS cho nút gửi biểu mẫu có dùng hiệu ứng `:hover` và `transition` đổi màu nền | Loại bỏ | Vi phạm quy định kỹ thuật của bài (chưa học lớp giả `:hover` và chuyển động `transition`). | Đã xóa khỏi `css/style.css` để tuân thủ đúng giới hạn kiến thức tới Session 12. |
| CSS nút bấm và liên kết `.nav-link`, `.footer-link` ban đầu có `padding: 6px 10px` (chiều cao thực tế khoảng 32 px) | Sửa | Chưa đạt chuẩn vùng chạm tối thiểu 44 px trên điện thoại theo Session 12. | Đã thêm `min-height: 2.75rem` (44 px) và `display: flex; align-items: center`; đo lại ở 390 px đều đạt đúng 44 px. |
| HTML và CSS do Claude viết lại theo bản bàn giao thiết kế (đổi tên lớp, `id`, lưới Flexbox, biểu mẫu); thay cho mã mô tả ở các dòng trên | Sửa | Bản trước chỉ đạt 77/139 mục, ảnh dự án trỏ tới tệp không tồn tại. | `python kiem_tra.py`: 139/139 mục đạt; đo bằng Chromium ở 320 đến 1400 px không cuộn ngang. |

## Câu lệnh đã gửi AI

Tôi được cấp quyền sử dụng AI cho bài này, đọc kĩ quy định kỹ thuật, mục tiêu. Làm một bài hoàn chỉnh đúng với yêu cầu đầu ra. Không được vi phạm phạm vi cấm.

Lần sau: dựa vào công cụ Python để kiểm tra index.html và CSS đã đủ tiêu chí chấm chưa, nếu chưa hoàn chỉnh thì sửa giúp.
