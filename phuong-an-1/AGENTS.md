# Quy ước dự án Đặt phòng họp (Phương án 1: một AGENTS.md duy nhất)

## Công nghệ & chạy dự án
- Ngăn xếp: React 19 + Vite (frontend, cổng `5190`), Node.js HTTP + `node:sqlite` (backend, cổng `5191`).
- Lệnh chạy: `npm run server` và `npm run dev`.

## Quy ước giao diện (`src/`)
- Màu chính (`--primary`): `#b3121b` (không dùng `#1d4ed8`).
- Ngày hiển thị theo dạng `"Thứ Hai, 14/12"`.
- Không dùng hộp thoại `window.confirm()`; dùng xác nhận trực tiếp trên giao diện (inline).

## Quy ước dữ liệu & API (`server/`)
- Hủy lịch không xóa dòng trong `bookings`, chỉ ghi `cancelled_at`.
- Trùng giờ cùng phòng trả về HTTP `409`.
- Không được xóa phòng đã từng có lịch đặt.
