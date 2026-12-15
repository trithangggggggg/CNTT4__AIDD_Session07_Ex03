# Nhật ký sử dụng AI — Bài 03

## Mục tiêu

Hoàn thiện tiêu chí nghiệm thu cho tính năng ghi lý do khi hủy lịch; kiểm tra từng trường hợp trên web và đối chiếu dữ liệu bằng `npm run show:bookings`.

## Nhật ký giao việc

| Lượt | Yêu cầu / việc giao | Kết quả |
|---|---|---|
| 1 | Chuyển yêu cầu và tin nhắn đã chốt thành tiêu chí có dữ liệu, thao tác và kết quả nhìn thấy. | Cập nhật `app/docs/specs/cancel-reason.md` với bảng Cho trước / Khi / Thì / Kết quả thử. |
| 2 | Kiểm tra logic hiện tại ở giao diện và máy chủ. | Phát hiện máy chủ chưa bỏ khoảng trắng ở hai đầu và chưa giới hạn 200 ký tự. |
| 3 | Sửa kiểm tra lý do hủy và chạy thử các trường hợp đúng/sai trên web. | Máy chủ trim, nhận độ dài 5–200, từ chối ngoài khoảng; kiểm tra và lưu dữ liệu bằng `npm run show:bookings`. |
| 4 | Bổ sung bằng chứng trực quan cho bài nộp. | Lưu ảnh web trong `evidence/`; các ảnh ghi rõ trạng thái và thông báo của từng ca. |

## Thay đổi và lý do kỹ thuật

- Dùng `trim()` ở máy chủ trước khi kiểm tra độ dài, vì khoảng trắng đầu/cuối không được tính là ký tự có nghĩa.
- Chấp nhận từ 5 đến 200 ký tự, tính cả hai đầu mút; trả lỗi riêng cho lý do quá ngắn và quá dài để người dùng biết cần sửa gì.
- Chỉ cập nhật lịch sau khi lý do hợp lệ. Vì vậy yêu cầu không hợp lệ không đánh dấu hủy và không ghi lý do vào dữ liệu.
- Nút "Giữ lại" chỉ đóng phần xác nhận, không gửi yêu cầu hủy đến API.

## Kết quả tự kiểm

Đã thử trên web: 4 ký tự (từ chối), 5 dấu cách (từ chối), 201 ký tự (từ chối), 200 ký tự (chấp nhận), 5 ký tự (chấp nhận), và bấm "Giữ lại" (lịch còn nguyên). Đã kiểm tra lý do và trạng thái hủy trong cơ sở dữ liệu bằng `npm run show:bookings`. Các ảnh tương ứng được liệt kê trong [evidence/README.md](./evidence/README.md).

Build Vite thành công. Sau kiểm thử, dữ liệu mẫu được khôi phục để không lưu các lần hủy phục vụ thử nghiệm.

## Phạm vi hỗ trợ

Đây là nhật ký do AI hỗ trợ soạn dựa trên thay đổi và lần kiểm thử đã thực hiện; không ghi nhận một agent lập trình độc lập đã sửa code. Người nộp cần tự rà soát nội dung và bổ sung nhận xét cá nhân nếu được yêu cầu.
