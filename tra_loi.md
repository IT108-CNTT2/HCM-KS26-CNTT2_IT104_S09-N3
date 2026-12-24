# Kết quả kiểm tra bố cục ô tìm đĩa (`.search-form`)

> **Lưu ý:** Thay các giá trị `[... px]` bằng số đo thực tế bạn xem được trong DevTools (mục **Computed** hoặc hộp kích thước khi trỏ vào `<input>` ở từng độ rộng màn hình), sau đó xóa dòng lưu ý này trước khi nộp bài.

## 1. Bề rộng ô nhập (`.search-form input`)

- **Ở độ rộng màn hình `390 px`:** `[... px]`
- **Ở độ rộng màn hình `1280 px`:** `[... px]`

## 2. Đối chiếu vị trí nút "Tìm"

- **Ở `390 px`:** Mép phải của nút **"Tìm"** trùng khớp với mép phải của vùng nội dung biểu mẫu `.search-form` (phần màu xanh lam khi trỏ vào biểu mẫu trong DevTools); cuối dòng không còn khoảng trống thừa.
- **Ở `1280 px`:** Mép phải của nút **"Tìm"** trùng khớp với mép phải của vùng nội dung biểu mẫu `.search-form` (phần màu xanh lam khi trỏ vào biểu mẫu trong DevTools); cuối dòng không còn khoảng trống thừa.

## 3. Giải thích ngắn gọn

Do `.search-form` sử dụng `display: flex` và ô nhập `.search-form input` được đặt `flex: 1`, ô nhập sẽ tự động giãn ra để chiếm toàn bộ phần không gian trống còn lại trên dòng ở mọi kích thước màn hình, đẩy nút **"Tìm"** sát về mép phải vùng nội dung của biểu mẫu.