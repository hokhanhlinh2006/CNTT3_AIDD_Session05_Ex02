# Quy ước dự án

## 1. Lưu trữ & Dữ liệu lịch đặt phòng (`server/db.js`)
- Bảng `bookings` phải có cột `cancelled_at TEXT` (mặc định `NULL` khi tạo mới).
- Nếu `server/data.db` đã tồn tại nhưng chưa có cột `cancelled_at`, phải tự kiểm tra bằng `PRAGMA table_info(bookings)` và chạy `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` khi khởi động.

## 2. Quy tắc hủy lịch (Soft Delete)
- Hủy lịch **không được xóa dòng dữ liệu** (`DELETE FROM bookings` bị cấm). Chỉ ghi thời điểm hủy chuẩn ISO-8601 (`new Date().toISOString()`) vào cột `cancelled_at` tại bản ghi có `cancelled_at IS NULL`.
- API hủy lịch là `PATCH /api/bookings/:id/cancel`:
  - Hủy thành công: trả HTTP `200` với `{"ok": true}`.
  - Không tìm thấy `id` hoặc lịch đã được hủy trước đó (`cancelled_at IS NOT NULL`): trả HTTP `404` với `{"error": "Không tìm thấy"}`.
- Giao diện (`src/MyBookings.jsx`) phải gọi `PATCH /api/bookings/${id}/cancel` khi người dùng xác nhận `"Chắc chắn hủy"`.

## 3. Hiển thị danh sách & Đặt lại khung giờ (`server/index.js`)
- `GET /api/bookings` (cả khi có và không có query `owner`) chỉ trả về các lịch chưa hủy (`WHERE b.cancelled_at IS NULL`). Lịch đã hủy không hiện trong danh sách trả về của API và UI, nhưng vẫn giữ nguyên dòng kèm `cancelled_at` trong bảng `bookings` (kiểm chứng bằng `npm run show:bookings`).
- `POST /api/bookings` kiểm tra trùng giờ chỉ trên các lịch còn hiệu lực (`AND cancelled_at IS NULL`), đảm bảo khung giờ của một lịch đã hủy có thể đặt lại được (trả HTTP `201`).

## 4. Giao diện & Kiểm chứng sau sửa
- Màn `"Lịch của tôi"`: hiển thị dạng thẻ (không dùng bảng), ngày `"Thứ Hai, 14/12"`, giờ `"09:00–10:00"`, màu chính `#b3121b`, nút bo góc `8px`, xác nhận hủy trên thẻ bằng nút `"Chắc chắn hủy"` (không dùng `confirm()`), khi không còn lịch nào hiện lời nhắn và nút `"Đặt phòng"`.
- Sau khi chỉnh sửa, phải chạy `npm run build` sạch không lỗi và kiểm tra lại cơ sở dữ liệu bằng `npm run show:bookings`.
