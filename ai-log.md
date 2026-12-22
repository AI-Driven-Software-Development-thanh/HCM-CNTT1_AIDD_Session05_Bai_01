# Nhật ký giao việc (Bài 11: Điều gì ghi vào đâu)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Phân loại 14 ghi chép trong `ex11/docs/team-notes.md` vào đúng nơi (`AGENTS.md`, `.agents/rules/`, bản bàn giao, lời giao, hoặc không cần ghi), chỉ ra chỗ mâu thuẫn bằng cách đối chiếu mã nguồn `starter-booking-app`, dựng 2 phương án cấu trúc và đặt phương án chọn vào `starter-booking-app`. | Đã lập bảng phân loại 14 ghi chép trong `answers.md`, tạo `phuong-an-1/AGENTS.md`, `phuong-an-2/` và đặt `AGENTS.md` + `.agents/rules/ui-design.md`, `database-api.md` vào `starter-booking-app/`. | Đối chiếu từng dòng `src/styles.css` (`--primary: #b3121b`), `server/index.js` (cổng `5191`, `cancelled_at`, mã `409`, `/reschedule`), `src/MyBookings.jsx` (`formatDate`, không dùng `confirm()`). |
| 2 | (Hội thoại mới) Hỏi 3 câu kiểm tra: màu chính & `confirm()`, xử lý hủy lịch/ngừng phòng & cổng API, mã HTTP khi trùng giờ. | Agent trả lời chính xác `#b3121b`, cấm `confirm()`, ghi `cancelled_at`, cổng `5191`, không xóa phòng có lịch, trả `409`. | So câu trả lời với nội dung `AGENTS.md` và `.agents/rules/*.md` trong `starter-booking-app/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Không thấy chỗ lệch:** Đã kiểm tra toàn bộ 14 ghi chép trong `ex11/docs/team-notes.md` đều có mặt trong bảng ở `answers.md`; phát hiện đúng 2 chỗ mâu thuẫn/lỗi thời (`#2` vs `#6` về màu chính; `#8` về chức năng đổi giờ thực tế đã lưu được ở `server/index.js`); tệp `AGENTS.md` và `.agents/rules/*.md` trong `starter-booking-app/` ngắn gọn, kiểm chứng được và không chứa thông tin thừa hay nhạy cảm.
