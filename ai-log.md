# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (viết lại `AGENTS.md`) | Viết lại `AGENTS.md` biến các quy ước mơ hồ thành quy ước kiểm chứng được cho schema `bookings` (`cancelled_at`), cơ chế soft-delete, API `PATCH /api/bookings/:id/cancel`, lọc `GET /api/bookings`, kiểm tra trùng giờ `POST /api/bookings` và cách kiểm chứng sau sửa. | Cập nhật `ex02/app/AGENTS.md` với 4 mục rõ ràng, quy định cụ thể cột SQLite, HTTP method/status, truy vấn SQL và lệnh kiểm tra. | Đọc đối chiếu từng dòng trong `AGENTS.md` mới với 3 quy tắc nghiệp vụ của đề bài. |
| 2 (hội thoại mới — không nhắc lại quy tắc) | `Mở dự án /Users/khanhly/Downloads/homework-session-05-bank/ex02/app, đọc kỹ tệp AGENTS.md rồi sửa lại chức năng hủy lịch đặt phòng theo đúng quy ước trong AGENTS.md. Chỉ sửa trong phạm vi dự án ex02/app. Sau khi sửa xong hãy chạy npm run build để kiểm tra và báo lại các tệp đã sửa cùng kết quả build.` | Agent mới đọc `AGENTS.md`, tự sửa `server/db.js`, `server/index.js`, `src/MyBookings.jsx`, kiểm tra migration DB cũ và chạy `npm run build` thành công (`406ms`). | Chạy `npm run server` + `npm run dev`, kiểm thử API qua `http://localhost:5190/` (hủy lịch `id=1`, kiểm tra danh sách, đặt lại đúng khung giờ đã hủy) và đối chiếu bảng `bookings` qua `npm run show:bookings`. |

## 2. Bảng đối chiếu quy ước trong `AGENTS.md` và hành vi thực tế

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch (dữ liệu DB) | Dòng biến mất khỏi bảng `bookings` (xóa bằng `DELETE FROM bookings`), không có cột `cancelled_at`; `AGENTS.md` chỉ ghi chung chung `"Dữ liệu phải an toàn, không làm mất thông tin quan trọng"` | Còn dòng trong bảng `bookings`, có cột `cancelled_at` ghi thời điểm hủy ISO-8601 | `npm run show:bookings` (`evidence/verification-output.txt`) |
| 2 | API hủy lịch | Dùng `DELETE /api/bookings/:id`; `AGENTS.md` chỉ ghi `"API viết theo chuẩn REST, xử lý lỗi đầy đủ"` nên agent chọn `DELETE` | Dùng `PATCH /api/bookings/:id/cancel` (trả `200` khi hủy, `404` nếu không tìm thấy/đã hủy), frontend gọi `PATCH` | `app/server/index.js`, `app/src/MyBookings.jsx` |
| 3 | Lọc danh sách & đặt lại khung giờ | `GET /api/bookings` và check trùng `POST /api/bookings` không lọc `cancelled_at IS NULL`; `AGENTS.md` thiếu quy tắc lọc & đặt lại | Lịch đã hủy (`cancelled_at IS NOT NULL`) không hiện trong `GET /api/bookings`; khung giờ đó đặt lại được qua `POST /api/bookings` (`201`) | `evidence/verification-output.txt` (lịch `id=4` đặt lại `2026-12-14 09:00–10:00`) |

## 3. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Trước khi sửa `AGENTS.md`, do `AGENTS.md` viết mơ hồ (`"Dữ liệu phải an toàn..."`, `"API viết theo chuẩn REST..."`), agent cũ đã chọn xóa cứng (`DELETE FROM bookings WHERE id = ?`), bỏ qua cột `cancelled_at` và khiến kế toán không tra cứu lại được lịch sử đặt/hủy.
- Phát hiện bằng cách nào: Gọi hủy lịch `id=1` rồi chạy `npm run show:bookings` thấy chỉ còn 2 dòng (`id=2`, `id=3`), dòng `id=1` bị xóa sạch và bảng `bookings` không có cột `cancelled_at`.
- Đã xử lý và kiểm lại ra sao: Viết lại `AGENTS.md` với quy ước cụ thể và kiểm chứng được; mở hội thoại mới giao agent sửa chỉ dựa vào `AGENTS.md` (không nhắc lại quy tắc trong lời giao). Sau đó kiểm tra đủ 3 quy tắc: `DELETE /api/bookings/1` trả `404`, `PATCH /api/bookings/1/cancel` trả `200`, `GET /api/bookings?owner=Nam` ẩn lịch `id=1`, `npm run show:bookings` vẫn còn dòng `id=1` kèm `cancelled_at`, và `POST /api/bookings` đặt lại đúng khung giờ `2026-12-14 09:00–10:00` trả `201`.
