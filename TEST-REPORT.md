# Kiểm thử Structured Practice 2.0

Môi trường: Chromium headless; app iframe gốc với adapter lưu trữ giả lập trong bộ nhớ, không truy cập tài khoản Supabase; thư viện PDF ngoài mạng bị chặn trong test.

| Kịch bản | Kết quả |
|---|---|
| Nhập hai khối bài tập vào hai heading con, tách bảng khỏi lý thuyết | PASS |
| So khớp đáp án thay thế, không phân biệt chữ hoa và dấu kết thúc | PASS |
| Đáp án vẫn ẩn khi trả lời đúng | PASS |
| Bật gợi ý, Reset câu | PASS |
| Thay bộ câu riêng một mục, giữ câu mục còn lại | PASS |
| Thêm Prompt, lưu cùng bốn mẫu ban đầu | PASS |
| Dữ liệu cũ: đọc câu tự đặt và giữ trạng thái đã học | PASS |
| Tiếng Trung: chuẩn hóa khoảng trắng, gợi ý phân từ, hiển thị Pinyin | PASS |
| Lỗi JavaScript trong hai luồng kiểm thử trên | Không phát hiện |

Chưa kiểm thử toàn diện: Supabase thật (đăng nhập, CAS, xung đột, đồng bộ nhiều thiết bị), cài PWA thực tế, PDF, phục hồi backup và mọi trường hợp chỉnh sửa heading phức tạp. Cần sao lưu dữ liệu trước khi triển khai. Các kiểm thử không xác nhận mọi chức năng cũ đều không có lỗi.
