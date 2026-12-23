# Coding Harness Research — Task 02

Repo này tổng hợp nghiên cứu về cách thiết kế **coding harness**: hệ thống giúp agent tìm đúng mã nguồn, lắp ráp ngữ cảnh phù hợp và duy trì ngữ cảnh hữu ích trong suốt một phiên làm việc.

## Yêu cầu bài toán

Nghiên cứu cách hỗ trợ agent làm việc hiệu quả trên codebase lớn và phiên làm việc dài, trong giới hạn thời gian, token và context window. Các câu hỏi trọng tâm:

- Làm sao tìm được khoảng 5–10 tệp liên quan trong repository lớn mà không phải đọc toàn bộ mã nguồn?
- Nên chọn và sắp xếp thông tin nào trong context để agent làm đúng tác vụ, đồng thời kiểm soát chi phí và độ trễ?
- Làm sao rút gọn context của phiên dài mà vẫn giữ các quyết định, trạng thái và ràng buộc quan trọng?

## Kết quả mong muốn

Tài liệu trình bày các hướng tiếp cận, chiến lược và ví dụ từ những công cụ hoặc dự án hiện có. Mục tiêu là tạo cơ sở để đánh giá hoặc thiết kế coding harness; repo này là tài liệu nghiên cứu và thuyết trình, không phải một ứng dụng có thể chạy.

## Nội dung chính

1. **Repo Indexing & Retrieval — Lập chỉ mục và truy xuất mã nguồn:** phân tích cấu trúc bằng AST, dependency graph và repo map; tìm kiếm ngữ nghĩa, lập chỉ mục tăng dần; hoặc để agent tìm kiếm trực tiếp bằng công cụ như `ripgrep`, `glob` và LSP.
2. **Context Assembly & Prompt Caching — Lắp ráp ngữ cảnh và tối ưu cache:** quản lý ngân sách token; nạp project rules theo phạm vi; sắp xếp prompt từ phần ổn định đến phần biến đổi để tăng khả năng tái sử dụng cache.
3. **Dynamic Context Management & Compaction — Quản lý động và nén hội thoại:** cắt tỉa output không cần thiết, tóm tắt hoặc thu gọn lịch sử, và cách ly tác vụ lớn bằng sub-agent.

## Tổng hợp theo từng part

### Part 1 — Repo Indexing & Retrieval

**Bài toán:** Trong repository lớn, agent cần tìm một nhóm nhỏ file liên quan mà không phải đọc toàn bộ codebase, tránh tốn thời gian và token.

**Các hướng tiếp cận chính:**
- **Structural indexing:** phân tích cú pháp bằng Tree-sitter/AST, trích xuất cấu trúc code và dependency graph để tạo repo map.
- **Semantic và incremental indexing:** tìm theo ý nghĩa, chia code theo khối cú pháp, chỉ cập nhật chỉ mục cho phần đã thay đổi.
- **Agentic search:** để agent tìm trực tiếp bằng `ripgrep`, `glob` và LSP, sau đó đọc các đoạn code liên quan.

**Ý chính:** Có thể kết hợp bản đồ cấu trúc, tìm kiếm ngữ nghĩa và công cụ tìm kiếm trực tiếp để thu hẹp phạm vi trước khi đưa code vào context. Khung nghiên cứu và nguồn tham khảo nằm trong [`docs/task.md`](docs/task.md).

### Part 2 — Context Assembly & Prompt Caching

**Bài toán:** Sau khi tìm được dữ liệu liên quan, cần chọn và sắp xếp thông tin trong context window để agent làm đúng việc, đồng thời kiểm soát token, chi phí và độ trễ.

**Các ý chính:**
- Phân bổ ngân sách cho system prompt/rules, repo map hoặc file đang sửa, lịch sử; dự trữ dung lượng cho output và tool calls. Không có tỷ lệ cố định phù hợp mọi tác vụ.
- Nạp project rules theo phạm vi và chỉ đưa hướng dẫn liên quan đến module đang làm việc.
- Xếp phần ít thay đổi trước phần động để tăng khả năng tái sử dụng prompt prefix; cơ chế cache cụ thể tùy nền tảng.

**Ý chính:** Context cần được tuyển chọn, rules cần đúng phạm vi, còn caching là tối ưu cho phần prompt lặp lại chứ không thay thế việc quản lý context. Slide và lời thuyết trình hiện có trong [`presentation/Phan-2-Context-Assembly-Prompt-Caching.html`](presentation/Phan-2-Context-Assembly-Prompt-Caching.html), [`speaking/part-02.md`](speaking/part-02.md) và [`speaking/reference-part-02.md`](speaking/reference-part-02.md).

Để đối chiếu cơ chế, cách triển khai, ưu/nhược điểm và trường hợp sử dụng theo từng API, xem [tài liệu so sánh Context Assembly và Prompt Caching của Claude và OpenAI](docs/comparison-context-assembly-caching-claude-openai.md).

### Part 3 — Dynamic Context Management & Compaction

**Bài toán:** Trong phiên dài với nhiều lượt gọi tool, đọc log và chạy test, context tích lũy có thể làm mô hình mất tập trung hoặc vượt giới hạn. Cần giảm phần dư mà vẫn giữ thông tin quan trọng.

**Các hướng tiếp cận chính:**
- **Output pruning:** rút gọn kết quả tool dài, giữ lỗi và phần bằng chứng cần thiết; loại nội dung cũ không còn liên quan.
- **Context compaction:** thay một phần lịch sử cũ bằng bản tóm tắt; có thể giữ nguyên các lượt gần đây tùy cơ chế.
- **Sub-agent isolation:** chuyển tác vụ tìm kiếm hoặc đọc log lớn sang context riêng, chỉ đưa kết luận ngắn gọn trở lại agent chính.

**Ý chính:** Khi dọn hoặc tóm tắt context, cần bảo toàn mục tiêu, quyết định, ràng buộc, trạng thái và bước tiếp theo. Khung nghiên cứu và nguồn tham khảo nằm trong [`docs/task.md`](docs/task.md).

### Mạch kết nối giữa ba part

Ba chủ đề tạo thành một quy trình: **tìm đúng code → lắp ráp context phù hợp → duy trì context gọn trong suốt phiên làm việc**. Hiệu quả của coding harness phụ thuộc vào cả ba bước, không chỉ vào khả năng tìm kiếm hay kích thước context window.

## Cấu trúc repository

| Đường dẫn | Nội dung |
| --- | --- |
| [`docs/`](docs/) | Đề bài, khung nghiên cứu và các tài liệu nền liên quan đến những chủ đề của repo. |
| [`presentation/`](presentation/) | Slide trình bày các nội dung nghiên cứu, được tổ chức theo chủ đề hoặc phần. |
| [`speaking/`](speaking/) | Lời thoại thuyết trình và tài liệu tham khảo đi kèm các nội dung trình bày. |

## Cách đọc repo

1. Đọc README để nắm mục tiêu, phạm vi và cách các chủ đề liên kết với nhau.
2. Bắt đầu từ đề bài và khung nghiên cứu trong `docs/` để hiểu câu hỏi, thuật ngữ và hướng tiếp cận.
3. Mở tài liệu trong `presentation/` để xem nội dung cô đọng theo từng chủ đề.
4. Dùng tài liệu trong `speaking/` để theo dõi mạch trình bày và tra cứu các nguồn tham khảo.
5. Đối chiếu slide với tài liệu nền và nguồn gốc khi cần tìm hiểu sâu hoặc chuẩn bị thảo luận.

Các tệp trình bày và tài liệu hỗ trợ có thể được bổ sung dần; xem nội dung thực tế trong từng thư mục để biết phần nào đã có tài liệu chi tiết.
