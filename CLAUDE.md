# {{TOPIC_NAME}} Wiki — Schema & Quy trình

Wiki này lưu trữ tri thức về chủ đề **{{TOPIC_NAME}}** theo mô hình hai lớp mà Andrej Karpathy mô tả cho việc xây dựng wiki cá nhân bằng LLM: tách biệt **nguồn thô** (raw) khỏi **tri thức đã chưng cất** (wiki), và dùng LLM làm cầu nối giữa hai lớp đó thay vì để nó tự bịa nội dung.

## Cấu trúc thư mục

```
{{topic-slug}}/
├── CLAUDE.md          # file này — schema & quy trình
├── raw/               # nguồn thô: transcript, note, bài báo, link, trích dẫn nguyên văn
└── wiki/
    ├── index.md       # mục lục — danh sách các trang wiki và mô tả ngắn
    ├── overview.md    # tóm tắt tổng quan cấp cao của toàn bộ chủ đề
    ├── log.md         # nhật ký thay đổi — mỗi lần ingest/edit đều được ghi lại
    └── hot.md         # bối cảnh "nóng" của phiên gần nhất — bị ghi đè mỗi phiên, giúp AI bắt nhịp nhanh
```

Nguyên tắc cốt lõi: **wiki/ không được chứa thông tin không truy nguyên được về raw/**. Mọi khẳng định trong wiki phải bắt nguồn từ một tài liệu cụ thể trong `raw/`, hoặc được đánh dấu rõ là suy luận/tổng hợp.

## Thao tác Ingest (Nạp dữ liệu)

Mục tiêu của Ingest là chuyển đổi tài liệu thô thành kiến thức đã được "biên dịch" và đan cài vào hệ thống hiện có.
**Lệnh:** `ingest [đường dẫn_file]` **Quy trình thực hiện:**
1. **Đọc nguồn:** Đọc file tài liệu trong thư mục `raw/`.
2. **Thảo luận:** Tóm tắt 3-5 điểm mấu chốt để người dùng xác nhận hoặc điều chỉnh trọng tâm.
3. **Tạo trang nguồn:** Tạo tóm tắt mới tại `wiki/sources/summary-[slug].md`.
4. **Cập nhật diện rộng:** Cập nhật hoặc tạo mới các trang khái niệm (`concepts/`) và thực thể (`entities/`) liên quan. Một lần nạp có thể chạm đến 10-15 trang wiki.
5. **Xử lý mâu thuẫn:** Nếu thông tin mới trái ngược thông tin cũ, gắn thẻ `> [!contradiction]` và trích dẫn cả hai nguồn thay vì ghi đè.
6. **Cập nhật hệ thống:** Thêm trang mới vào `wiki/index.md` và ghi nhật ký vào `wiki/log.md`.

**Ví dụ lệnh thực tế:** `"Ingest raw/articles/ten-bai-viet.md"`
## Quy trình Query (truy vấn)

**Lệnh:** `query [câu hỏi của bạn]` **Quy trình thực hiện:**

1. **Định vị:** Đọc `wiki/index.md` để xác định các trang wiki liên quan nhất.
2. **Tổng hợp:** Đọc trực tiếp các trang wiki đó và đưa ra câu trả lời có trích dẫn dưới dạng `[[wikilinks]]`.
3. **Lưu trữ (Compounding):** Nếu câu trả lời có giá trị, AI phải đề xuất lưu nó thành một trang mới trong `wiki/comparisons/` hoặc `wiki/syntheses/` để kiến thức tích lũy lâu dài.

**Ví dụ lệnh thực tế:** `"query: Sự đánh đổi giữa kỹ thuật A và B trong {{TOPIC_NAME}} là gì?"`. Sau đó có thể dùng lệnh: `"File answer as wiki/comparisons/tech-a-vs-b.md"`

## Quy trình Checkpoint (cập nhật wiki/hot.md)

Mục tiêu: giúp AI "bắt nhịp" nhanh ở phiên làm việc kế tiếp mà không phải đọc lại toàn bộ lịch sử — khác với `log.md` (nhật ký vĩnh viễn, chỉ nối thêm), `hot.md` chỉ giữ **một lát cắt bối cảnh gần nhất**, bị **ghi đè hoàn toàn** mỗi lần cập nhật.

**Lệnh:** `checkpoint` **Thời điểm gọi:** cuối mỗi phiên làm việc, hoặc khi người dùng yêu cầu "lưu bối cảnh"/"chốt phiên".

**Quy trình thực hiện:**
1. Nhìn lại toàn bộ phiên làm việc hiện tại (các lệnh ingest/query đã chạy, quyết định đã chốt, câu hỏi còn bỏ ngỏ).
2. Viết lại **toàn bộ** `wiki/hot.md` (ghi đè, không nối thêm) với độ dài khoảng 500 từ, gồm các mục:
   - **Đang làm gì:** chủ đề/nhánh công việc của phiên này.
   - **Quyết định đã chốt:** các lựa chọn/kết luận quan trọng, kèm lý do ngắn gọn.
   - **Thay đổi đã thực hiện:** file/trang wiki nào vừa được tạo hoặc sửa (tham chiếu `wiki/...`, `raw/...`).
   - **Câu hỏi/việc còn dang dở:** những gì chưa xong hoặc cần người dùng xác nhận thêm.
   - **Gợi ý bước tiếp theo:** 1-3 việc nên làm ở phiên sau.
3. Không cần cập nhật `index.md` hay `log.md` cho riêng thao tác checkpoint — trừ khi trong phiên đã có ingest/edit thực sự (thì các mục đó vẫn cập nhật theo quy trình Ingest ở trên).
4. Ở đầu phiên làm việc mới, AI nên chủ động đọc `wiki/hot.md` trước tiên (trước cả `index.md`/`overview.md`) để nắm bối cảnh gần nhất.

## Quy trình Lint (kiểm tra chất lượng)

Chạy định kỳ hoặc sau mỗi đợt ingest lớn:

1. **Liên kết mồ côi (orphan pages)**: mọi file `.md` trong `wiki/` (trừ `index.md`, `log.md`, `overview.md`, `hot.md`) phải được liệt kê trong `index.md`.
2. **Liên kết gãy**: mọi tham chiếu `raw/...` hoặc `wiki/...` trong nội dung phải trỏ đến file thực sự tồn tại.
3. **Truy nguyên nguồn**: các khẳng định cụ thể (số liệu, trích dẫn, tuyên bố kỹ thuật) trong wiki nên có ít nhất một tham chiếu đến `raw/`. Đoạn nào không có nguồn và không phải suy luận hiển nhiên thì gắn cờ để xem lại.
4. **Nhật ký đầy đủ**: mỗi lần `wiki/` thay đổi nội dung phải có mục tương ứng trong `log.md` — nếu thiếu, coi là vi phạm quy trình.
5. **Trùng lặp/mâu thuẫn**: rà soát các trang wiki liên quan để phát hiện nội dung mâu thuẫn nhau; nếu có, ưu tiên nguồn raw mới nhất và ghi chú lại trong trang bị ảnh hưởng.

Kết quả lint nên được báo cáo dạng danh sách vấn đề (file, dòng nếu có, mô tả), không tự động sửa mà không xác nhận với người dùng trừ khi lỗi rõ ràng và không gây tranh cãi (ví dụ: sửa một đường dẫn liên kết bị gõ sai).
