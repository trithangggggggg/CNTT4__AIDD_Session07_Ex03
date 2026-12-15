# Spec: Ghi lý do khi hủy lịch

## Vấn đề
Lễ tân không biết vì sao một lịch bị hủy.

## Phạm vi
- Làm: nhập lý do khi hủy lịch ở màn "Lịch của tôi"; lưu cùng lịch đã hủy.
- Không làm: sửa lý do sau khi hủy; màn xem lịch đã hủy; gửi thông báo.

## Hành vi
Bấm "Hủy lịch", nhập lý do, bấm "Chắc chắn hủy".

## Trường hợp biên
- Lý do chỉ có khoảng trắng hoặc có dưới 5 ký tự sau khi bỏ khoảng trắng ở hai đầu: từ chối hủy.
- Lý do có đúng 5 ký tự sau khi bỏ khoảng trắng ở hai đầu: chấp nhận.
- Lý do có đúng 200 ký tự sau khi bỏ khoảng trắng ở hai đầu: chấp nhận.
- Lý do có trên 200 ký tự sau khi bỏ khoảng trắng ở hai đầu: từ chối hủy.
- Khi từ chối, lịch còn nguyên và giao diện báo rõ lý do.
- Khi bấm "Giữ lại", lịch và dữ liệu không thay đổi.

## Tiêu chí nghiệm thu
| STT | Cho trước | Khi | Thì | Kết quả thử |
|---|---|---|---|---|
| 1 | Lịch "Họp nhóm tuần" đang đặt | Mở hủy lịch, nhập `ABCDE` (5 ký tự), bấm "Chắc chắn hủy" | Lịch bị hủy và lý do được lưu là `ABCDE` | Đạt — web hủy lịch; `npm run show:bookings` hiển thị `cancel_reason` là `ABCDE`. |
| 2 | Lịch "Họp nhóm tuần" đang đặt | Nhập `ABCD` (4 ký tự) rồi bấm "Chắc chắn hủy" | Hủy bị từ chối, thấy báo lỗi tối thiểu 5 ký tự và lịch vẫn còn | Đạt — ảnh kiểm thử cho thấy thông báo và lịch vẫn hiện. |
| 3 | Lịch "Họp nhóm tuần" đang đặt | Nhập 5 dấu cách rồi bấm "Chắc chắn hủy" | Hủy bị từ chối, thấy báo lỗi tối thiểu 5 ký tự và lịch vẫn còn | Đạt — ảnh kiểm thử cho thấy thông báo và lịch vẫn hiện. |
| 4 | Lịch "Họp nhóm tuần" đang đặt | Nhập 201 ký tự rồi bấm "Chắc chắn hủy" | Hủy bị từ chối, thấy báo không được vượt quá 200 ký tự và lịch vẫn còn | Đạt — ảnh kiểm thử cho thấy thông báo và lịch vẫn hiện. |
| 5 | Lịch "Họp nhóm tuần" đang đặt | Nhập đúng 200 ký tự rồi bấm "Chắc chắn hủy" | Lịch bị hủy và 200 ký tự được lưu | Đạt — web chấp nhận; `npm run show:bookings` xác nhận lý do gồm đúng 200 ký tự. |
| 6 | Lịch "Họp nhóm tuần" đang đặt, hộp xác nhận hủy đang mở | Bấm "Giữ lại" | Hộp xác nhận đóng; lịch vẫn còn và không có lý do hủy trong dữ liệu | Đạt — hộp xác nhận đóng, lịch vẫn hiện; `npm run show:bookings` cho thấy lịch chưa bị hủy và lý do vẫn `null`. |
