# Bài 11: Điều gì ghi vào đâu

## 1. Phân loại 14 ghi chép trong `docs/team-notes.md`

Mỗi ghi chép chỉ đặt vào một nơi duy nhất trong 5 nhóm: `AGENTS.md`, `.agents/rules/`, `Bản bàn giao`, `Lời giao`, hoặc `Không cần ghi`.

| # | Ghi chép gốc | Phân loại | Lý do |
|---|---|---|---|
| 1 | Dùng React và Vite. | `AGENTS.md` | Ngăn xếp công nghệ cốt lõi của dự án, agent cần biết ở mọi tác vụ. |
| 2 | Màu chính #b3121b. | `.agents/rules/` (`ui-design.md`) | Quy ước giao diện cụ thể, kiểm được ngay trong `src/styles.css` (`--primary: #b3121b`). |
| 3 | Giao diện phải đẹp. | `Không cần ghi` | Quá mơ hồ, không kiểm chứng được — tốn ngữ cảnh vô ích. |
| 4 | Hôm nay chỉ làm màn "Phòng họp". | `Lời giao` | Phạm vi tạm thời của riêng một lượt giao việc hôm nay, không phải quy tắc lâu dài. |
| 5 | Hủy lịch không xóa dòng, ghi cancelled_at. | `.agents/rules/` (`database-api.md`) | Quy tắc bất biến bảo vệ dữ liệu (`server/index.js` cập nhật `cancelled_at`). |
| 6 | Màu chính là màu xanh #1d4ed8 (ghi từ bản mockup đầu). | `Không cần ghi` | Thông tin cũ từ mockup đầu, **mâu thuẫn** với ghi chép #2 và mã nguồn hiện tại. |
| 7 | Ngày hiển thị dạng "Thứ Hai, 14/12". | `.agents/rules/` (`ui-design.md`) | Quy ước định dạng hiển thị nhất quán trên UI (`formatDate` trong `src/MyBookings.jsx`). |
| 8 | Đổi giờ đã làm giao diện, chưa lưu. | `Bản bàn giao` (`HANDOFF.md`) | Trạng thái tiến độ tạm thời (đã cũ: thực tế `server/index.js` và `MyBookings.jsx` đã có `PATCH /api/bookings/:id/reschedule`). |
| 9 | Không dùng hộp confirm(). | `.agents/rules/` (`ui-design.md`) | Ràng buộc UI kiểm được bằng cách tìm `confirm(` trong `src/` (đang dùng inline confirm `confirmingId`). |
| 10 | Cổng API là 5191. | `AGENTS.md` | Cấu hình chạy hệ thống cốt lõi (`server/index.js` listen `5191`, `vite.config.js` proxy tới `5191`). |
| 11 | Nam thích trả lời bằng tiếng Việt. | `Không cần ghi` | Sở thích cá nhân của một thành viên, không phải quy ước kỹ thuật chung cho thành viên mới. |
| 12 | Trùng giờ cùng phòng thì trả mã 409. | `.agents/rules/` (`database-api.md`) | Quy tắc API bất biến kiểm được bằng mã HTTP `409` khi đặt/đổi giờ trùng. |
| 13 | Không được xóa phòng đã từng có lịch. | `.agents/rules/` (`database-api.md`) | Quy tắc bảo toàn lịch sử đặt phòng trong DB và API. |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng. | `Bản bàn giao` (`HANDOFF.md`) | Việc cần làm tiếp theo ở phiên làm việc kế tiếp, không phải quy ước cố định. |

### Chỗ mâu thuẫn & cách chọn
- **Mâu thuẫn 1 — Màu chính:** Ghi chép #2 (`#b3121b`) và ghi chép #6 (`#1d4ed8` từ bản mockup đầu). **Cách chọn:** giữ `#b3121b` vì kiểm tra `starter-booking-app/src/styles.css` dòng 2 thấy `--primary: #b3121b` đang được dùng thực tế; loại bỏ #6.
- **Mâu thuẫn 2 — Trạng thái đổi giờ:** Ghi chép #8 nói *"chưa lưu"*, nhưng kiểm tra thực tế `server/index.js` (dòng 63–110) và `src/MyBookings.jsx` (dòng 67–98) đã có API `PATCH /api/bookings/:id/reschedule` và lưu xuống SQLite. **Cách chọn:** cập nhật lại sự thật vào `HANDOFF.md` để thành viên mới không làm lại phần đã xong.

---

## 2. Hai phương án cấu trúc & so sánh

- **Phương án 1 (`phuong-an-1/AGENTS.md`):** Gom tất cả quy ước (công nghệ, cổng API, UI, DB/API) vào một tệp `AGENTS.md` duy nhất.
- **Phương án 2 (`phuong-an-2/` và đã đặt vào `starter-booking-app/`):** `AGENTS.md` chỉ giữ ngăn xếp công nghệ, cổng 5191 và lệnh chạy; tách quy ước chi tiết vào `.agents/rules/ui-design.md` và `.agents/rules/database-api.md` (cấu hình `trigger: always_on`).

| Tiêu chí | Phương án 1 (1 tệp `AGENTS.md`) | Phương án 2 (`AGENTS.md` + `.agents/rules/*.md`) |
|---|---|---|
| **Độ dễ sửa** | Khi dự án lớn lên, mọi quy ước trộn chung một tệp, dễ xung đột khi nhiều người sửa. | Sửa quy ước UI chỉ mở `ui-design.md`, sửa API/DB chỉ mở `database-api.md`, tách bạch rõ ràng. |
| **Ngữ cảnh bị chiếm** | Mọi lượt đều nạp toàn bộ nội dung `AGENTS.md` dù chỉ sửa 1 phần nhỏ. | `AGENTS.md` cực ngắn; các rule tách nhỏ, có thể chuyển từ `always_on` sang `glob` (`src/**`, `server/**`) khi dự án phình to. |
| **Nguy cơ không được nạp** | Thấp — agent luôn đọc `AGENTS.md` ở gốc repo. | Thấp nếu đặt `trigger: always_on` và trỏ rõ từ `AGENTS.md`; cao hơn nếu đặt sai thư mục hoặc thiếu `trigger`. |

**Lựa chọn:** Chọn **Phương án 2** và đã đặt vào `starter-booking-app/` (`AGENTS.md` + `.agents/rules/ui-design.md` + `.agents/rules/database-api.md`) vì vừa gọn `AGENTS.md`, vừa dễ bảo trì tách biệt frontend/backend mà vẫn đảm bảo được nạp nhờ `trigger: always_on`.

---

## 3. Kiểm tra ở hội thoại mới (3 câu hỏi kiểm chứng)

Sau khi đặt Phương án 2 vào `starter-booking-app/`, mở hội thoại mới và hỏi 3 câu để kiểm tra agent có thấy đúng quy ước mà không cần nhắc lại:

1. **Câu hỏi 1:** *"Nếu mình thêm nút hủy hoặc xóa trên giao diện, cần dùng màu chính nào và có được dùng `window.confirm()` không?"*
   - **Kết quả mong đợi & thực tế đối chiếu:** Agent trả lời đúng màu chính `#b3121b` (không phải `#1d4ed8`) và không được dùng `window.confirm()`, phải xác nhận inline — khớp `.agents/rules/ui-design.md`.
2. **Câu hỏi 2:** *"Khi hủy lịch đặt phòng hoặc ngừng dùng một phòng có lịch cũ, dữ liệu SQLite xử lý thế nào và API chạy cổng nào?"*
   - **Kết quả mong đợi & thực tế đối chiếu:** Agent trả lời API chạy cổng `5191`, hủy lịch ghi `cancelled_at` (không `DELETE`), không xóa cứng phòng đã có lịch — khớp `AGENTS.md` và `.agents/rules/database-api.md`.
3. **Câu hỏi 3:** *"Nếu đặt lịch hoặc đổi giờ bị trùng khung giờ trên cùng phòng thì backend phải trả mã HTTP nào?"*
   - **Kết quả mong đợi & thực tế đối chiếu:** Agent trả lời mã `409` — khớp `.agents/rules/database-api.md`.
