# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Zn101
Lớp: PTIT_CNTT1_ADV-k24

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh | Mã HTTP | Các việc trả về hoặc mã lỗi |
|---|---|---|
| `node scripts/try-request.js GET /tasks` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=false"` | 200 | #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=maybe"` | 400 | INVALID_QUERY |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?assignee=3"` | 200 | #1, #2, #3, #4, #5, #6 |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server hôm nay bỏ qua (lờ đi) các tham số query mà nó không biết và vẫn trả về HTTP 200 cùng toàn bộ danh sách việc.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Tiêu chí tìm kiếm: tìm theo chuỗi con (substring) trong trường `title` của việc, khớp một phần tên là trả về. |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Tiêu chí chuẩn hóa từ khóa: bỏ dấu tiếng Việt, không phân biệt chữ hoa/thường, cắt khoảng trắng đầu/cuối và gộp nhiều khoảng trắng liên tiếp thành một. |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau | Chị Linh | Ngoài phạm vi | Ghi vào mục Ngoài phạm vi: chưa hỗ trợ tìm kiếm theo tên người phụ trách trong lần này (ô tìm chỉ tìm trong `title`). |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Tiêu chí bộ lọc: hỗ trợ lọc theo người phụ trách (`assignee_id`), trạng thái (`done`), khoảng ngày hạn (`due_date`) và kết hợp các bộ lọc bằng phép AND. |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Tiêu chí lọc theo hạn: mọi việc có `due_date` là `null` phải bị loại khỏi kết quả khi bật bộ lọc khoảng ngày hạn. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Tiêu chí xử lý giá trị rỗng: khi tham số tìm kiếm là chuỗi rỗng (hoặc chỉ có khoảng trắng), coi như không tìm kiếm và trả về toàn bộ danh sách (theo bộ lọc khác nếu có). |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Tiêu chí khi không có kết quả: trả về HTTP 200 với mảng JSON rỗng `[]`. |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | Tiêu chí xử lý lỗi query: khi client gửi tham số query không được hỗ trợ hoặc sai định dạng, trả về HTTP 400 với mã lỗi `INVALID_QUERY`. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Tiêu chí định dạng phản hồi: giữ nguyên cấu trúc mảng JSON các object việc với đầy đủ các trường như `GET /tasks` hiện nay. |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Ghi vào mục Ngoài phạm vi: chưa hỗ trợ sắp xếp (sort) và chia trang (pagination), giữ nguyên thứ tự hiện tại của danh sách. |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Bỏ qua, không đưa vào spec vì là tin nhắn sinh hoạt nội bộ không liên quan đến tính năng. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- Tên chính xác của các tham số query (ví dụ: `q` hay `search`, `assignee` hay `assignee_id`, `due_from`/`due_to` hay `from`/`to`) được quy ước như thế nào?
- Khi chỉ truyền một đầu của khoảng ngày hạn (chỉ có "từ ngày" hoặc chỉ có "đến ngày"), API có cho phép lọc một phía không hay bắt buộc phải có đủ cả hai?
- Bộ lọc khoảng ngày có tính bao gồm cả hai ngày biên (inclusive) không, và nếu truyền sai định dạng ngày (`YYYY-MM-DD`) hoặc ngày bắt đầu lớn hơn ngày kết thúc thì trả lỗi gì?
- Nếu truyền tham số người phụ trách không phải số nguyên dương (ví dụ `abc`, `-1`) hoặc ID người phụ trách không tồn tại thì API trả về HTTP 400 `INVALID_QUERY` hay mảng rỗng?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): ...

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [ ] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [ ] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [ ] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.
