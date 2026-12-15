# Bằng chứng kiểm thử — Bài 03

Các ảnh dưới đây được chụp từ ứng dụng web trong lúc chạy các tiêu chí. Thông tin lưu trữ của ca thành công được đối chiếu riêng bằng `npm run show:bookings`.

| Ca kiểm thử | Ảnh | Kết quả quan sát |
|---|---|---|
| 4 ký tự | [cancel-reason-under-5.png](./cancel-reason-under-5.png) | Báo cần ít nhất 5 ký tự; lịch vẫn còn. |
| Chỉ có dấu cách | [cancel-reason-whitespace.png](./cancel-reason-whitespace.png) | Báo cần ít nhất 5 ký tự; lịch vẫn còn. |
| 201 ký tự | [cancel-reason-over-200.png](./cancel-reason-over-200.png) | Báo không được vượt quá 200 ký tự; lịch vẫn còn. |
| Đúng 200 ký tự | [Trước khi gửi](./cancel-reason-exact-200-before-submit.png) ghi nhận ô nhập đã được điền chuỗi 200 ký tự; [sau khi gửi](./cancel-reason-exact-200-after-submit.png) lịch không còn trong danh sách đang đặt. `npm run show:bookings` xác nhận lý do được lưu đúng 200 ký tự. |
| Bấm "Giữ lại" | [keep-booking-unchanged.png](./keep-booking-unchanged.png) | Hộp xác nhận đóng; lịch vẫn hiện. |
| Đúng 5 ký tự, trước khi xác nhận | [cancel-reason-valid-5-before-submit.png](./cancel-reason-valid-5-before-submit.png) | Lý do hợp lệ đã nhập; lịch vẫn đang chờ thao tác xác nhận. |
| Đúng 5 ký tự, sau khi xác nhận | [cancel-reason-valid-5-after-submit.png](./cancel-reason-valid-5-after-submit.png) | Lịch đã hủy và không còn trong danh sách lịch đang đặt. |

Sau khi chụp ảnh, dữ liệu mẫu ban đầu được khôi phục.
