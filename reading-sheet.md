# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Cao Chí Thiện
Lớp: HN-K24-CNTT2

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh                                                   | Mã HTTP | Các việc trả về hoặc mã lỗi |
| ------------------------------------------------------ | ------- | --------------------------- |
| `node scripts/try-request.js GET /tasks`               | 200     | #1, #2, #3, #4, #5, #6      |
| `node scripts/try-request.js GET "/tasks?done=false"`  | 200     | #2, #3, #4, #5, #6          |
| `node scripts/try-request.js GET "/tasks?done=maybe"`  | 400     | INVALID_QUERY               |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200     | #1, #2, #3, #4, #5, #6      |
| `node scripts/try-request.js GET "/tasks?assignee=3"`  | 200     | #1, #2, #3, #4, #5, #6      |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server bỏ qua các tham số không được hỗ trợ (hiện tại chỉ kiểm tra tham số `done`) và trả về HTTP 200 cùng toàn bộ danh sách công việc.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số  | Lời (rút gọn)                                                                                  | Ai nói   | Thuộc phần      | Thành gì trong spec                                                                                                                                                        |
| --- | ---------------------------------------------------------------------------------------------- | -------- | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Gõ một phần tên việc là phải ra                                                                | Hà       | Ô tìm           | Tiêu chí tìm kiếm theo chuỗi con (substring) trong trường `title` của công việc.                                                                                           |
| 2   | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách                                    | Hà       | Ô tìm           | Tiêu chí chuẩn hóa từ khóa tìm kiếm (bỏ dấu tiếng Việt, không phân biệt hoa/thường, loại bỏ khoảng trắng thừa ở đầu, cuối và giữa các từ).                                 |
| 3   | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau                          | Chị Linh | Ngoài phạm vi   | Ghi vào mục Ngoài phạm vi: chưa hỗ trợ tìm kiếm theo tên người phụ trách trong lần này (chỉ tìm theo `title`).                                                             |
| 4   | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà       | Bộ lọc          | Các tiêu chí lọc theo `assignee_id`, `done`, khoảng `due_date` (từ ngày đến ngày) và kết hợp theo logic AND khi bật nhiều bộ lọc cùng lúc.                                 |
| 5   | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần                                     | Chị Linh | Bộ lọc          | Tiêu chí lọc theo khoảng ngày hạn: các công việc có `due_date` là `null` bị loại khỏi kết quả khi áp dụng bộ lọc hạn.                                                      |
| 6   | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách                           | Hà       | Cách làm        | Quy định cách xử lý khi client gửi tham số tìm kiếm có giá trị rỗng: coi như không áp dụng điều kiện tìm và trả về toàn bộ danh sách (vẫn áp dụng các bộ lọc khác nếu có). |
| 7   | Không tìm thấy gì thì trả mảng rỗng                                                            | Hà       | Dạng phản hồi   | Quy định phản hồi khi không có công việc nào khớp điều kiện: trả về HTTP 200 với mảng JSON rỗng `[]`.                                                                      |
| 8   | Gửi tham số mà server không hiểu thì báo lỗi                                                   | Hà       | Lỗi             | Quy định kiểm tra tên tham số query: nếu có tham số không hợp lệ hoặc không được hỗ trợ, server trả về lỗi HTTP 400 với mã `INVALID_QUERY` thay vì bỏ qua.                 |
| 9   | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay                                             | Hà       | Dạng phản hồi   | Giữ nguyên cấu trúc phản hồi JSON là mảng các đối tượng công việc với đầy đủ các trường như `GET /tasks` hiện tại.                                                         |
| 10  | Lần này chưa cần sắp xếp hay chia trang                                                        | Chị Linh | Ngoài phạm vi   | Ghi vào mục Ngoài phạm vi: chưa triển khai sắp xếp (sorting) và phân trang (pagination), giữ nguyên thứ tự hiện tại của danh sách.                                         |
| 11  | Chiều nay ai đi lấy bánh sinh nhật cho Bình                                                    | An       | Không liên quan | Bỏ qua, không đưa vào spec vì là tin nhắn trao đổi cá nhân không liên quan đến tính năng `GET /tasks`.                                                                     |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- Lọc theo hạn "từ ngày đến ngày" có bao gồm cả hai ngày biên (`from <= due_date <= to`) hay không, định dạng ngày hợp lệ là gì (ví dụ `YYYY-MM-DD`), và có cho phép chỉ truyền một đầu (chỉ ngày bắt đầu hoặc chỉ ngày kết thúc) hay bắt buộc phải truyền cả hai?
- Khi truyền tham số lọc có giá trị rỗng (như `assignee=`, `done=`, `from=`) hoặc giá trị sai định dạng/không tồn tại (như `assignee=abc`, `assignee=999` không có thành viên tương ứng, ngày không hợp lệ, hoặc ngày bắt đầu lớn hơn ngày kết thúc), API nên trả về lỗi `400 INVALID_QUERY` hay xử lý thế nào?
- Tên chính thức của các tham số query mới trên `GET /tasks` (ví dụ `q`, `assignee_id` hay `assignee`, `due_from`/`due_to` hay `from`/`to`) là gì và khi truyền trùng một tham số nhiều lần (ví dụ `?assignee=1&assignee=2`) thì hệ thống xử lý ra sao?
- Khi từ khóa tìm kiếm chỉ gồm khoảng trắng (ví dụ `"   "`), API coi là chuỗi tìm kiếm rỗng (trả về toàn bộ danh sách) hay tìm theo khoảng trắng, và việc bỏ dấu tiếng Việt có bao gồm chuẩn hóa chữ `đ`/`Đ` thành `d`/`D` hay không?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): Chưa kiểm tra được (không thể truy cập giao diện Settings của Antigravity IDE từ môi trường dòng lệnh).

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [ ] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [ ] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [ ] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.
