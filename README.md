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

## Cấu trúc repository

| Đường dẫn | Nội dung |
| --- | --- |
| [`docs/task.md`](docs/task.md) | Khung nghiên cứu đầy đủ: bài toán, các hướng tiếp cận và tài liệu nên đọc cho cả ba chủ đề. |
| [`docs/document.md`](docs/document.md) | Tài liệu nền phần 2, giải thích khái niệm theo trình tự học và có câu hỏi gợi ý cho Q&A. |
| [`presentation/Phan-2-Context-Assembly-Prompt-Caching.html`](presentation/Phan-2-Context-Assembly-Prompt-Caching.html) | Slide thuyết trình phần 2 về context assembly, project rules, prompt caching và quản lý session dài. |
| [`speaking/part-02.md`](speaking/part-02.md) | Lời thoại cho người thuyết trình theo từng slide phần 2. |
| [`speaking/reference-part-02.md`](speaking/reference-part-02.md) | Lời thoại phần 2 kèm danh sách liên kết tài liệu tham khảo dưới mỗi slide. |

## Cách đọc repo

1. Đọc README này để nắm mục tiêu và cấu trúc.
2. Đọc [`docs/task.md`](docs/task.md) để hiểu toàn bộ phạm vi nghiên cứu và các câu hỏi cần giải quyết.
3. Đọc [`docs/document.md`](docs/document.md) để nắm kiến thức nền và chuẩn bị Q&A cho phần 2.
4. Mở slide HTML để theo dõi nội dung trực quan của phần 2.
5. Dùng [`speaking/part-02.md`](speaking/part-02.md) làm lời thuyết trình; tra cứu nguồn theo từng slide trong [`speaking/reference-part-02.md`](speaking/reference-part-02.md).

**Lưu ý về phạm vi hiện tại:** tài liệu khung bao quát cả ba chủ đề; slide và tài liệu thuyết trình hiện có trong repo tập trung vào phần 2.
