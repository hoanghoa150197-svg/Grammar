# Grammar Studio – Structured Practice Edition 2.0

Ứng dụng tĩnh học ngữ pháp Anh/Trung, dùng Supabase của phiên bản gốc. Entry point: `index.html`.

## Triển khai
1. Trên phiên bản cũ, đăng nhập và xuất JSON ở Tài khoản & Sao lưu; nên xuất thêm JSON trong thư viện.
2. Giải nén ZIP, upload nội dung thư mục lên repository GitHub Pages hiện tại, giữ cấu trúc và tên `index.html`, `sw.js`, manifest, icon. Không cần thay đổi SQL Supabase.
3. Đợi GitHub Pages cập nhật, đóng tab cũ và mở lại. Nếu thấy giao diện cũ, tải lại mạnh (Ctrl+F5); nếu cần unregister service worker và tải lại, không xóa LocalStorage trước khi sao lưu.
4. Đăng nhập bằng tài khoản cũ, mở ứng dụng. Kiểm tra dữ liệu trước khi đồng bộ; nếu có cảnh báo xung đột, sao lưu trước khi chọn bản máy hoặc bản máy chủ.

## Sử dụng
- Prompt: mở nút Prompt, chọn mẫu Anh/Trung, sao chép; hoặc Thêm Prompt để dán nội dung của bạn. Có thể sửa mẫu bất cứ lúc nào.
- Tạo ngữ pháp mới: chọn ngôn ngữ, sao chép Prompt tổng hợp, gửi cho AI với chủ điểm/tài liệu. Dán kết quả Markdown, nhập tên, lưu. Lý thuyết và câu luyện tập được tách.
- Luyện tập: chọn chủ điểm, Luyện tập, chọn mục. Gợi ý hiện dưới nghĩa khi bật. Điền đáp án, đúng chuyển xanh; Kiểm tra báo chưa khớp. Nút mắt mở đáp án, phiên âm có nút riêng. Reset không xóa bộ câu.
- Quản lý bài tập: chọn chính xác mục cần sửa; thêm/sửa/xóa hoặc Dán bộ câu mới, Xem trước, Thêm vào/Thay thế. Nút Sao chép Prompt tạo bộ câu với ngữ cảnh của mục.
- Tự đặt câu: chức năng cũ riêng biệt.
- Sao lưu JSON thư viện có cả Prompt và bài tập; sao lưu cấp tài khoản có toàn bộ key. Đồng bộ qua cơ chế Supabase gốc.

## Tài liệu
- SPEC.md: đặc tả kỹ thuật và chức năng.
- CHANGELOG.md: thay đổi phiên bản.
- prompts/: 4 mẫu Prompt Markdown, cũng được nhúng trong app.
- TEST-REPORT.md: kết quả kiểm thử.
- index1.html, index2.html: phiên bản cũ giữ làm tham chiếu; không dùng để thay index.html mới.

## Lưu ý
Không tích hợp API AI: việc tạo kiến thức/câu mới thực hiện ở AI bên ngoài. Web so khớp các đáp án lưu sẵn, không chấm được mọi cách dịch đúng. Supabase thật chưa được kiểm thử bằng tài khoản người dùng. Đồng bộ vẫn gửi snapshot toàn bộ; lưu trữ trình duyệt có giới hạn. Không xóa dữ liệu trình duyệt trước khi sao lưu.
