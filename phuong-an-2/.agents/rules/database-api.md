---
trigger: always_on
description: Quy ước dữ liệu SQLite và API backend cho ứng dụng đặt phòng họp
---

# Quy ước dữ liệu & API (`server/`)

- Hủy lịch không xóa dòng trong bảng `bookings`, chỉ cập nhật cột `cancelled_at` (soft delete).
- Đặt lịch hoặc đổi giờ bị trùng giờ trên cùng phòng (`cancelled_at IS NULL`) phải trả về HTTP `409`.
- Không được xóa cứng phòng đã từng có lịch đặt (`bookings`); nếu ngừng sử dụng phòng, phải giữ nguyên lịch sử đặt phòng.
