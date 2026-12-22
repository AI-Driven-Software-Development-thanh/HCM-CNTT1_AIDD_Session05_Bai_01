---
trigger: always_on
description: Quy ước giao diện và hiển thị cho ứng dụng đặt phòng họp
---

# Quy ước giao diện (`src/`)

- Màu chính (`--primary`): `#b3121b` (không dùng `#1d4ed8`).
- Ngày hiển thị theo dạng `"Thứ Hai, 14/12"` (ví dụ `formatDate` trong `src/MyBookings.jsx`).
- Không dùng hộp thoại `window.confirm()`; mọi xác nhận phải hiển thị trực tiếp trên giao diện (inline).
