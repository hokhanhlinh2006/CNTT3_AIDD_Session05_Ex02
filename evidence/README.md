# Evidence

- `verification-output.txt`: Kết quả chạy thực tế trước và sau khi sửa (đối chiếu API `PATCH /api/bookings/1/cancel`, `GET /api/bookings?owner=Nam`, `POST /api/bookings` đặt lại khung giờ đã hủy, và bảng `npm run show:bookings`).
- Có thể bổ sung ảnh chụp màn hình terminal `npm run show:bookings` và giao diện web tại `http://localhost:5190/` vào thư mục này nếu cần.
