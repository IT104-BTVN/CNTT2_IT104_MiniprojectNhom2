# Lựa chọn kỹ thuật và lý do

## 1. Cách dựng lưới dự án (1, 2, 4 thẻ mỗi dòng)

Lựa chọn: Dùng Flexbox với `flex-wrap: wrap`, `gap: 24px`. Quy tắc gốc đặt `.project-card { flex: 1 1 280px; }`, từ 1024px đổi thành `flex: 1 1 200px`.

Lý do: Với kích thước cơ sở 280px, vùng nội dung 358px chỉ chứa được một thẻ, còn vùng 704px chứa đúng hai thẻ. Ở vùng 960px, bốn thẻ 200px cộng ba khoảng cách 24px là 872px nên nằm vừa một dòng. Hệ số giãn bằng 1 giúp các thẻ cùng dòng rộng bằng nhau và lấp kín hàng.

## 2. Cách đặt điểm ngắt và thứ tự viết

Lựa chọn: Viết quy tắc gốc cho điện thoại trước, sau đó đặt đúng hai khối `@media (min-width: 768px)` và `@media (min-width: 1024px)` theo thứ tự từ nhỏ đến lớn ở cuối tệp. Khối 768px chuyển phần đầu trang, Giới thiệu, chân trang sang hàng ngang; khối 1024px xếp 6 kỹ năng, 4 dự án một dòng và đặt Liên hệ thành hai cột.

Lý do: Điện thoại chủ yếu xếp dọc nên quy tắc gốc đơn giản, màn hình lớn chỉ cần ghi phần thay đổi. Hai mốc này trùng với bản bàn giao thiết kế. Khối viết sau được ưu tiên khi cùng độ đặc hiệu, nên thứ tự từ nhỏ đến lớn cho kết quả đúng.

## 3. Cách căn giữa vùng nội dung và giữ trang không cuộn ngang

Lựa chọn: Dùng `.container` với `max-width: 1152px`, `margin: 0 auto`, đệm ngang 16px (32px từ 768px). Đặt `box-sizing: border-box` cho mọi phần tử và `max-width: 100%; height: auto` cho ảnh.

Lý do: Trên màn hình rộng, nội dung dừng ở 1152px và nằm giữa, còn nền của từng mục vẫn trải hết bề ngang. Đệm và viền được tính trong bề rộng của phần tử, ảnh co theo hộp chứa nên không đẩy trang rộng hơn màn hình.
