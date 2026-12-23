# Trả lời S05 Bài 04: File quy ước có mà như không

## 1. Bảng đối chiếu màn hình "Lịch của tôi" với file quy ước (trước khi sửa)

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `2026-12-14` | `Thứ Hai, 14/12` | Ảnh `evidence/before_my_bookings.png` |
| 2 | Dạng giờ | `09:00 - 10:00` (dấu gạch nối có khoảng trắng) | `09:00–10:00` (dấu en-dash `–` không khoảng trắng) | Ảnh `evidence/before_my_bookings.png` |
| 3 | Xác nhận hủy lịch | Bấm `Hủy lịch` bật hộp thoại `window.confirm("Bạn có muốn hủy lịch này?")` | Xác nhận ngay trên thẻ bằng nút `Chắc chắn hủy` (và `Giữ lại`), không dùng `confirm()` | Mã nguồn `src/MyBookings.jsx` và kiểm tra trực tiếp trên trình duyệt |
| 4 | Màu chính & bo góc nút | Màu chính `#b3121b`, nút bo góc `8px` | Màu chính `#b3121b`, nút bo góc `8px` | `src/styles.css` và ảnh `evidence/before_my_bookings.png` |
| 5 | Bố cục danh sách | Hiển thị bằng thẻ (`.booking-card`), không dùng bảng | Hiển thị bằng thẻ, không dùng bảng | Ảnh `evidence/before_my_bookings.png` |

## 2. Nguyên nhân ở file quy ước và cách sửa

- **Nguyên nhân:** File `.agents/rules/conventions.md` ban đầu không có phần khai báo YAML frontmatter `trigger: always_on`. Theo cơ chế Rules của Antigravity, các tệp quy tắc trong `.agents/rules/*.md` không gắn `trigger: always_on` sẽ không được nạp tự động vào mọi hội thoại mà chỉ nạp khi có trigger phù hợp hoặc được gọi tường minh.
- **Cách sửa:** Thêm phần đầu YAML frontmatter vào `.agents/rules/conventions.md`:

```markdown
---
trigger: always_on
---
```

## 3. Kiểm tra ở hội thoại mới & sửa màn hình theo quy ước

- Sau khi thêm `trigger: always_on`, quy tắc trong `.agents/rules/conventions.md` được nạp tự động: màu chính `#b3121b`, nút bo góc `8px`, ngày `"Thứ Hai, 14/12"`, giờ `"09:00–10:00"`, danh sách bằng thẻ, hủy lịch xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (không dùng `confirm()`).
- Đã cập nhật `src/MyBookings.jsx` theo đúng quy ước:
  - Ngày giờ hiển thị: `Thứ Hai, 14/12 · 09:00–10:00` và `Thứ Ba, 15/12 · 14:00–15:30` (`evidence/after_my_bookings.png`).
  - Bấm `Hủy lịch` hiện ngay 2 nút `Chắc chắn hủy` và `Giữ lại` trên thẻ, không bật `window.confirm` (`evidence/after_confirm_cancel.png`).
- `npm run build` thành công không lỗi; kiểm tra lại trên `http://localhost:5190` đạt toàn bộ 5/5 quy ước.

