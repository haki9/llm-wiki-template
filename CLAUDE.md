# {{TOPIC_NAME}} Wiki — Schema & Quy trình

Wiki này lưu trữ tri thức về chủ đề **{{TOPIC_NAME}}** theo mô hình hai lớp mà Andrej Karpathy mô tả cho việc xây dựng wiki cá nhân bằng LLM: tách biệt **nguồn thô** (raw) khỏi **tri thức đã chưng cất** (wiki), và dùng LLM làm cầu nối giữa hai lớp đó thay vì để nó tự bịa nội dung.

## Cấu trúc thư mục

```
{{topic-slug}}/
├── CLAUDE.md          # file này — schema & quy trình
├── purpose.md         # mục tiêu, câu hỏi nghiên cứu chính, phạm vi, luận điểm đang tiến hóa
├── raw/               # nguồn thô, bất biến — LLM chỉ đọc, không sửa
│   ├── articles/      # bài báo, bài blog dạng markdown
│   ├── papers/        # bài nghiên cứu (PDF hoặc text)
│   └── assets/        # hình ảnh tải về cục bộ
└── wiki/
    ├── index.md       # mục lục — danh sách các trang wiki và mô tả ngắn
    ├── overview.md    # tóm tắt tổng quan cấp cao của toàn bộ chủ đề
    ├── log.md         # nhật ký thay đổi — mỗi lần ingest/edit đều được ghi lại
    ├── hot.md         # bối cảnh "nóng" của phiên gần nhất — bị ghi đè mỗi phiên, giúp AI bắt nhịp nhanh
    ├── review.md      # hàng đợi nhẹ các mục cần con người quyết định — không chặn Ingest
    ├── sources/       # tóm tắt các nguồn đã nạp
    ├── concepts/      # trang khái niệm chi tiết
    ├── entities/      # tổ chức, cá nhân, mô hình
    ├── comparisons/   # phân tích so sánh
    └── syntheses/     # tổng hợp trả lời câu hỏi có giá trị lâu dài
```

Nguyên tắc cốt lõi: **wiki/ không được chứa thông tin không truy nguyên được về raw/**. Mọi khẳng định trong wiki phải bắt nguồn từ một tài liệu cụ thể trong `raw/`, hoặc được đánh dấu rõ là suy luận/tổng hợp.

## Quy ước chung

- **Frontmatter**: mọi trang trong `wiki/` bắt đầu bằng YAML frontmatter `type` (concept/entity/source/comparison/synthesis), `title`, `sources` (danh sách đường dẫn `raw/...` mà trang này bắt nguồn), `created`, `updated`. Trường `sources[]` là nền tảng để ưu tiên liên kết theo nguồn chung (xem Ingest, Giai đoạn 1) và để phát hiện nội dung không đổi khi ingest lại.
- **Đặt tên file**: `kebab-case.md`.
- **Liên kết**: luôn dùng `[[wikilinks]]` kiểu Obsidian.
- **Mâu thuẫn**: nếu nguồn mới trái ngược kiến thức cũ, gắn thẻ `> [!contradiction]` và trích dẫn cả hai nguồn thay vì ghi đè.

## `purpose.md`

Ghi *lý do* wiki tồn tại — khác với `CLAUDE.md` (quy tắc cấu trúc/quy trình). Gồm: mục tiêu, câu hỏi nghiên cứu chính, phạm vi, và luận điểm đang tiến hóa (cập nhật khi có insight mới đủ lớn để đổi hướng nghiên cứu). LLM đọc file này ở đầu **mỗi lần Ingest và Query** để bám sát mục tiêu thay vì chỉ máy móc theo cấu trúc.

## Thao tác Ingest (Nạp dữ liệu)

Mục tiêu của Ingest là chuyển đổi tài liệu thô thành kiến thức đã được "biên dịch" và đan cài vào hệ thống hiện có. Quy trình có **2 giai đoạn, với một điểm dừng bắt buộc ở giữa** — không được bỏ qua điểm dừng này dù nội dung có vẻ đơn giản hay rõ ràng đến đâu.

**Lệnh:** `ingest [đường dẫn_file]`

### Giai đoạn 1 — Phân tích (không tạo/sửa file trong `wiki/`)

1. Đọc file nguồn trong `raw/`. Nếu nội dung không đổi so với lần ingest trước (so với `log.md` hoặc frontmatter `updated` của trang nguồn liên quan), báo lại và dừng — không sang Giai đoạn 2.
2. Đọc `purpose.md` để bám sát mục tiêu/phạm vi trước khi phân tích.
3. Trình bày một **phân tích chi tiết** (không chỉ 3-5 gạch đầu dòng ngắn), gồm:
   - Các thực thể/khái niệm chính trong nguồn.
   - Kết nối với các trang wiki đã có — ưu tiên nêu các trang **cùng nguồn** (`sources[]` trùng) trước, sau đó mới đến liên kết theo từ khóa/tên trùng nhau.
   - Mâu thuẫn/căng thẳng với kiến thức hiện tại (nếu có).
   - Danh sách cụ thể các file dự kiến sẽ **tạo mới** hay **cập nhật** (đường dẫn đầy đủ), kèm lý do ngắn cho mỗi file.
4. Dừng lại ở đây và chờ xác nhận. Tuyệt đối không tạo, sửa, hay ghi bất kỳ file nào trong `wiki/` (kể cả `index.md`, `log.md`) cho đến khi người dùng xác nhận rõ ràng là đồng ý với phân tích.

### Giai đoạn 2 — Sinh/cập nhật trang (chỉ sau khi được xác nhận)

Nếu người dùng yêu cầu điều chỉnh phân tích, áp dụng điều chỉnh đó và có thể xin xác nhận lại trước khi ghi file. Sau khi được xác nhận:

5. Tạo/cập nhật trang tóm tắt trong `wiki/sources/`.
6. Cập nhật `wiki/index.md` và `wiki/log.md`.
7. Cập nhật tất cả các trang khái niệm và thực thể liên quan đúng theo danh sách đã thống nhất ở Giai đoạn 1 (thường chạm đến 10-15 file).
8. Nếu gặp mâu thuẫn chưa rõ nguồn nào đúng, hoặc khái niệm mơ hồ chưa chắc nên tách trang riêng, thêm mục vào `wiki/review.md` thay vì tự quyết định.

**Ví dụ lệnh thực tế:** `"Ingest raw/articles/ten-bai-viet.md"`

## Quy trình Query (truy vấn)

**Lệnh:** `query [câu hỏi của bạn]` **Quy trình thực hiện:**

1. Đọc `purpose.md` và `wiki/index.md` để xác định các trang wiki liên quan nhất.
2. Đọc trực tiếp các trang wiki đó và đưa ra câu trả lời có trích dẫn dưới dạng `[[wikilinks]]`.
3. Nếu câu trả lời có giá trị lâu dài, đề xuất lưu nó thành một trang mới trong `wiki/comparisons/` hoặc `wiki/syntheses/`.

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
4. Ở đầu phiên làm việc mới, AI nên chủ động đọc `wiki/hot.md` trước tiên (trước cả `purpose.md`/`index.md`/`overview.md`) để nắm bối cảnh gần nhất.

## Quy trình Lint (kiểm tra chất lượng)

Chạy định kỳ hoặc sau mỗi đợt ingest lớn:

1. **Liên kết mồ côi (orphan pages)**: mọi file `.md` trong `wiki/` (trừ `index.md`, `log.md`, `overview.md`, `hot.md`, `review.md`) phải được liệt kê trong `index.md` và có ít nhất một liên kết trỏ tới.
2. **Liên kết gãy**: mọi tham chiếu `raw/...` hoặc `wiki/...` trong nội dung phải trỏ đến file thực sự tồn tại.
3. **Truy nguyên nguồn**: các khẳng định cụ thể (số liệu, trích dẫn, tuyên bố kỹ thuật) trong wiki nên có ít nhất một tham chiếu đến `raw/`. Đoạn nào không có nguồn và không phải suy luận hiển nhiên thì gắn cờ để xem lại.
4. **Nhật ký đầy đủ**: mỗi lần `wiki/` thay đổi nội dung phải có mục tương ứng trong `log.md` — nếu thiếu, coi là vi phạm quy trình.
5. **Mâu thuẫn chưa xử lý**: rà soát các trang wiki liên quan để phát hiện nội dung mâu thuẫn nhau chưa được gắn thẻ `[!contradiction]` hoặc chưa vào `wiki/review.md`; nếu có, ưu tiên nguồn raw mới nhất và ghi chú lại trong trang bị ảnh hưởng.
6. **Khái niệm chưa có trang riêng**: liệt kê các khái niệm xuất hiện >3 lần trong các trang khác nhau nhưng chưa có trang riêng trong `concepts/`.
7. **Bridge node**: tìm các trang nối từ 3 cụm chủ đề trở lên — thường là điểm mấu chốt đáng đào sâu hoặc tách trang.
8. **Cụm thưa liên kết**: tìm các cụm chủ đề có nhiều trang cùng chủ đề nhưng mật độ liên kết chéo nội bộ thấp.
9. Đề xuất 3-5 hướng nghiên cứu hoặc nguồn dữ liệu cần tìm thêm.

Kết quả lint nên được báo cáo dạng danh sách vấn đề (file, dòng nếu có, mô tả), không tự động sửa mà không xác nhận với người dùng trừ khi lỗi rõ ràng và không gây tranh cãi (ví dụ: sửa một đường dẫn liên kết bị gõ sai).

## File hệ thống đặc biệt

- **`wiki/index.md`**: danh mục toàn bộ trang wiki, cập nhật sau mỗi lần nạp.
- **`wiki/log.md`**: nhật ký hoạt động theo thời gian (append-only). Định dạng: `## [YYYY-MM-DD] operation | title`.
- **`wiki/hot.md`**: bối cảnh ~500 từ gần nhất, ghi đè mỗi phiên (xem Checkpoint).
- **`wiki/review.md`**: hàng đợi nhẹ các mục cần con người quyết định (mâu thuẫn chưa rõ, khái niệm mơ hồ...). Không chặn Ingest; xử lý khi rảnh.
