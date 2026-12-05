# Grammar Studio – Structured Practice Edition 2.0

## 1. Phạm vi và nguyên tắc
Nâng cấp `index.html` từ bản Grammar-main có Supabase. Giữ thư viện thư mục/chủ điểm, Markdown/PDF văn bản, trình đọc, tiến độ lý thuyết, câu tự đặt, tài khoản, cơ chế đồng bộ CAS và PWA. Bổ sung ngân hàng bài tập và Prompt Library. Không AI API, không backend mới. `index1.html` và `index2.html` là bản cũ lưu tham chiếu, không phải entry point.

## 2. Luồng nghiệp vụ
1. Mở Prompt Library hoặc hộp tạo chủ điểm; chọn tiếng Anh/Trung, sao chép Prompt tổng hợp.
2. Gửi Prompt cùng nguồn cho AI ngoài website, sao chép Markdown trả về.
3. Dán Markdown trong hộp tạo chủ điểm, chọn ngôn ngữ, nhập tiêu đề và lưu. Hệ thống phân tách lý thuyết/bài tập; từ chối khối sai định dạng trước khi lưu.
4. Mở chủ điểm, chọn Luyện tập; chọn toàn bộ, mục lớn hoặc mục nhỏ. Tự đặt câu vẫn là chế độ độc lập.
5. Quản lý bài tập tại mục cụ thể: tạo, sửa, xóa, sắp xếp, nhập thêm hoặc thay thế bộ câu, sao chép Prompt động.

## 3. Hợp đồng Markdown
- `##` (hoặc `#`) là mục chính, `###`–`######` là các mục nhỏ phân cấp. Bài có khối luyện tập phải bắt đầu bằng heading chính. Các tài liệu cũ không có khối bài tập tiếp tục dùng parser cũ.
- Một khối bài tập thuộc heading gần nhất. Prompt mặc định yêu cầu đúng 5 câu cho mỗi công thức/cách dùng độc lập; web chấp nhận một hay nhiều câu để hỗ trợ sửa/thêm.
- Nhãn bắt đầu/kết thúc đứng riêng dòng. Bảng có 3 cột bắt buộc, cột thứ tư tùy chọn. Không xuống dòng trong ô; escape dấu `|` thành `\|`. Đáp án khác phân cách `;;`. Không in đậm trong ô bài tập. Có thể dán cả khối code Markdown bọc ngoài.

```markdown
## II. CÔNG THỨC
### 1. Khẳng định
Công thức: **S + will + V-inf**
[BAT_DAU_LUYEN_TAP]
| Nghĩa | Câu | Phiên âm | Đáp án khác |
|---|---|---|---|
| Tôi sẽ gọi bạn. | I will call you. | /aɪ wɪl kɔl ju/ | I'll call you. |
[KET_THUC_LUYEN_TAP]
```
Ví dụ trên minh họa 1 dòng, không phải bộ 5 câu. Import riêng trong quản lý bài tập chỉ cần bảng (có thể có nhãn bao quanh). Kiểm tra tên cột, separator, số cột, trường bắt buộc; câu trùng cùng mục được bỏ qua. Không tự xác thực ngữ pháp, nghĩa hay IPA/Pinyin.

## 4. Giao diện và hành vi
- Lý thuyết: render Markdown sạch, không chứa bảng luyện tập; giữ tiến độ cũ.
- Luyện tập: cây heading với số câu, phạm vi cha gồm các câu con, toàn bộ gồm mọi câu. Hiển thị thống kê lý thuyết, số câu đúng/tổng và số câu tự đặt. Mỗi hàng: số thứ tự/trạng thái, nghĩa Việt, gợi ý ngay dưới nghĩa, đáp án mặc định ẩn (nút mắt), IPA/Pinyin ẩn, ô nhập, Kiểm tra/Reset/Phát âm. Tất cả câu của phạm vi cùng một trang.
- Đúng tự động: ô nhập xanh; đáp án mẫu không tự lộ. Kiểm tra câu chưa khớp: đỏ; lúc gõ không báo đỏ. Chấp nhận đáp án thay thế đã lưu. EN chuẩn hóa NFC, hoa thường, dấu nháy cong, khoảng trắng và dấu kết thúc; ZH chuẩn hóa NFC, khoảng trắng, dấu kết thúc. Không suy diễn đồng nghĩa hoặc sửa chính tả. Gợi ý sinh bằng xáo trộn token; EN theo khoảng trắng, ZH dùng Intl.Segmenter khi có, nếu thiếu thì phân theo khoảng trắng và có thể nhập token thủ công. Giữ từ lặp, không xáo liên tục khi gõ. IPA/Pinyin và gợi ý bật/tắt theo từng câu hoặc toàn phạm vi.
- Reset câu/mục/chủ điểm xóa input/trạng thái, ẩn đáp án và gợi ý/phiên âm của câu được reset, tạo lại gợi ý; reset chủ điểm cần xác nhận. Không xóa câu hỏi, lý thuyết, Prompt hay câu tự đặt.
- Quản lý bài tập: thao tác trên câu trực thuộc mục đã chọn; chọn mục con để sửa câu của mục con. Thay thế chỉ câu trực thuộc, xác nhận trước, reset tiến độ câu thay thế; thêm bỏ qua trùng. Sửa nội dung nghĩa/đáp án/đáp án khác đặt lại tiến độ câu; sửa phiên âm/gợi ý không đặt lại. Sắp xếp trong mục. Xem trước bảng trước khi nhập.
- Prompt Library: nút Prompt ở thư viện và chủ điểm; thêm, xem, sửa, xóa, tìm theo tên, lọc ngôn ngữ, sao chép. 4 mặc định EN/ZH × tổng hợp/tạo bài tập. Nút sao chép Prompt động thêm ngữ cảnh và câu hiện có. Nếu có nhiều Prompt cùng loại/ngôn ngữ, dùng mục đầu tiên; nếu không có dùng mẫu tích hợp. Sao chép clipboard có phương án chọn văn bản thủ công.

## 5. Mô hình dữ liệu và tương thích
Storage adapter `parent.appStorage`, giữ APP_ID và các key cũ. `grammar_studio_topics_v1` lưu mảng topic; giữ trường `id`, `title`, `parts`, `folderId`, `created`, `practice`, `practiceLang` và các trường cũ. Thêm:
- `exerciseLang`: en/zh, chọn khi tạo/sửa chủ điểm. Từng câu tự nhận dạng ngôn ngữ theo chữ Hán.
- `parts[].spSections`: bản ghi `{id,title,depth}` cho heading con; heading chính dùng ID part cũ.
- `exercises[]`: `{id,node,lang,vn,en,ipa,alts[],tokens[]?,input,checked}`. `node` tham chiếu section ID hoặc `root`. Một câu chỉ lưu một lần; thống kê tính từ nguồn này.
- `grammar_studio_prompts_v2`: mảng `{name,kind,lang,text}`. Khi chưa có key dùng 4 mẫu mặc định. Lưu key khi sửa/thêm/xóa.
- Trạng thái bật/tắt gợi ý, đáp án, IPA là trạng thái phiên giao diện; input và checked được lưu. Tiến độ đúng tính động, không lưu một kết quả trùng lặp.
- Khi sửa Markdown, giữ ID phần theo tiêu đề; nếu số phần không đổi, có thể nhận diện đổi tên theo vị trí khi không mâu thuẫn. Heading con được đối chiếu tên/cấp, đổi tên theo vị trí khi không mâu thuẫn; hỗ trợ chuyển heading con duy nhất sang mục chính khác. Không thể suy ra mọi thao tác đổi tên/di chuyển từ văn bản tùy ý (nhất là heading trùng tên); câu mất liên kết sẽ có cảnh báo và chỉ được giữ ở gốc khi người dùng xác nhận. Câu tự đặt cũ vẫn lưu nguyên; liên kết chi tiết của câu tự đặt dùng cơ chế cũ.
- Backup thư viện v3: `{version:3,topics,folders,prompts}`; đọc bản cũ không có prompts mà không ghi đè Prompt hiện tại. Backup tài khoản dùng snapshot tất cả key theo tài khoản.
- Supabase: giữ nguyên RPC và cấu hình gốc, không migration SQL. Dữ liệu mới nằm trong snapshot tài khoản. Cơ chế snapshot toàn bộ không phải incremental sync; giới hạn LocalStorage và backend vẫn tồn tại. PWA cache shell, không bảo đảm đăng nhập ngoại tuyến hoặc tải PDF CDN khi mất mạng.

## 6. Tiêu chí nghiệm thu
- Import Markdown EN/ZH đúng mục, lý thuyết không lộ bảng bài tập; import sai không làm mất dữ liệu.
- Đáp án đúng/đáp án thay thế xanh ngay, mẫu luôn ẩn cho tới khi bấm mắt; gợi ý dưới nghĩa; Reset chỉ ảnh hưởng phạm vi đã chọn.
- Quản lý câu độc lập và không thay đổi phần lý thuyết, không ảnh hưởng bộ câu mục khác. Không trùng câu cùng mục.
- Prompt có thể dán, sửa và sao chép; 4 mẫu ban đầu đúng hợp đồng Markdown; Prompt động chứa ngữ cảnh.
- Giữ dữ liệu cũ, sao lưu/khôi phục có bài tập và Prompt; mã đăng nhập/đồng bộ cũ vẫn hiện diện. Kiểm thử Supabase thật cần tài khoản người dùng.
- Không yêu cầu API AI. Responsive theo bố cục hiện tại.

## 7. Kiểm thử và giới hạn
Kiểm thử tự động Chromium trên app iframe với adapter lưu trữ giả lập: nhập/tách Markdown, đáp án thay thế, ẩn đáp án, gợi ý, reset, thay bộ câu và tạo Prompt. Không thực hiện đăng nhập hay ghi dữ liệu vào Supabase thật. Xem TEST-REPORT.md để biết phạm vi kiểm chứng. Các tính năng kế thừa không được kiểm thử hồi quy toàn diện.
