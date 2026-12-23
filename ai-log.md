# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm tra `.agents/rules/conventions.md` và giải thích vì sao quy ước không được áp dụng tự động trong mọi hội thoại, sau đó sửa để luôn nạp. | Agent chỉ ra `.agents/rules/conventions.md` thiếu YAML frontmatter `trigger: always_on` và đã thêm frontmatter vào tệp. | Đọc lại `.agents/rules/conventions.md` thấy đủ 4 quy ước cùng `trigger: always_on`. |
| 2 | Sửa màn hình "Lịch của tôi" trong `src/MyBookings.jsx` cho đúng các quy ước giao diện của dự án. | Agent thêm `formatDate`, đổi dấu ngăn giờ thành `–`, thay `window.confirm` bằng nút xác nhận `Chắc chắn hủy` / `Giữ lại` ngay trên thẻ. | Chạy `npm run build` (thành công), mở `http://localhost:5190` vào tab `Lịch của tôi`, đối chiếu 5 quy ước và chụp `evidence/after_my_bookings.png`, `evidence/after_confirm_cancel.png`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch sau khi sửa `.agents/rules/conventions.md`. Trước đó, giao diện ban đầu của `src/MyBookings.jsx` lệch 3 điểm (định dạng ngày ISO `2026-12-14`, dấu `-` có khoảng trắng thay vì `–`, và dùng `window.confirm()`).
- Phát hiện bằng cách nào: Đối chiếu trực tiếp từng dòng trong `.agents/rules/conventions.md` với ảnh chụp `evidence/before_my_bookings.png` và bấm thử nút `Hủy lịch` trên trình duyệt.
- Đã xử lý và kiểm lại ra sao: Thêm `trigger: always_on` vào `.agents/rules/conventions.md`, sửa `src/MyBookings.jsx`, chạy `npm run build` và kiểm tra trực tiếp trên `http://localhost:5190` (ngày `Thứ Hai, 14/12 · 09:00–10:00`, xác nhận inline `Chắc chắn hủy` / `Giữ lại`).

