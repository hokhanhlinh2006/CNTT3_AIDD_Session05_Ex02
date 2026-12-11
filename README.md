# CNTT3_AIDD_Session05_Ex02

Bài tập Session 05 - Bài 02: Quy ước chung chung làm mất dữ liệu (`ex02/app`).

## Cấu trúc thư mục

- `app/`: Mã nguồn ứng dụng đặt phòng họp đã viết lại `app/AGENTS.md` rõ ràng, kiểm chứng được và sửa chức năng hủy lịch (soft-delete bằng `cancelled_at`, `PATCH /api/bookings/:id/cancel`, lọc danh sách và cho phép đặt lại khung giờ đã hủy).
- `ai-log.md`: Nhật ký giao việc (gồm cả lời giao ở hội thoại mới không nhắc lại quy tắc) và bảng đối chiếu các dòng mơ hồ/thiếu trong `AGENTS.md`.
- `evidence/`: Kết quả kiểm chứng dữ liệu `npm run show:bookings` và hướng dẫn ảnh minh chứng.

## Chạy và kiểm tra

```bash
cd app
npm install
npm run server
# Mở terminal khác:
npm run dev
# Xem dữ liệu bảng bookings:
npm run show:bookings
```
