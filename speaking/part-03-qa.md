# Phần 3 — Chuẩn bị câu hỏi và trả lời (Q&A)

Tham khảo [bản nghiên cứu](../docs/part-03-research.md) để đọc chi tiết các cơ chế và tài liệu gốc. Các mã nguồn tham khảo dưới đây tương ứng với danh mục trong bản nghiên cứu.

## Khái niệm nền tảng

**1. Context rot có thể xảy ra với model có context window 1 triệu token không?**

Có. Context window thể hiện lượng thông tin model có thể tiếp nhận. Khả năng sử dụng thông tin hiệu quả phụ thuộc vào tác vụ, vị trí và mức độ liên quan của bằng chứng cũng như năng lực của model. Báo cáo năm 2025 của Chroma và nghiên cứu Lost in the Middle chứng minh điều này thông qua các thí nghiệm có kiểm soát. Các coding model có context lớn hiện nay có thể có đặc điểm khác nhau, và input dài hơn vẫn có thể cải thiện kết quả nếu bổ sung thông tin liên quan. [R2, R3]

**2. Tại sao không đơn giản tăng kích thước context window?**

Context window lớn chứa được nhiều bằng chứng hơn, đồng thời cũng có thể chứa nhiều output lặp lại và quyết định đã lỗi thời. Lượng input cần xử lý ở mỗi lượt có thể tăng. Dynamic context management giúp giữ thông tin cần thiết cho tác vụ hiện tại trong ngân sách context khả dụng.

**3. Output truncation khác compaction như thế nào?**

Truncation giới hạn kích thước của một kết quả quan sát, ví dụ output của một lệnh terminal. Compaction chuyển đổi phần lịch sử hội thoại lớn hơn thành một biểu diễn thay thế ngắn gọn hơn. Hai cơ chế có thể hoạt động ở các thời điểm khác nhau trong cùng một agent loop. [R7, R11]

**4. Sliding window khác rolling summarization như thế nào?**

Sliding window giữ nội dung gần đây và loại bỏ nội dung cũ hơn, có thể giữ cố định một số message quan trọng. Rolling summarization định kỳ thay thế các sự kiện cũ được chọn bằng bản tóm tắt, đồng thời giữ những thông tin quan trọng ở đầu và chi tiết gần đây. Việc tạo bản tóm tắt cần thêm inference và có nguy cơ mất thông tin. [R19]

**5. Thông tin nào cần được giữ lại sau compaction?**

Mục tiêu và ràng buộc hiện tại của người dùng, quyết định và lý do, đường dẫn chính xác của file đã sửa, phần công việc đã hoàn thành, lỗi chưa giải quyết, trạng thái kiểm thử và nhiệm vụ tiếp theo. Khi phù hợp, lưu bằng chứng không thể tái tạo vào artifact bên ngoài. Kiểm tra lại source code và chạy test khi bằng chứng có thể đã lỗi thời.

## Câu hỏi về triển khai

**6. Claude Code có thực sự dùng tool clearing và thinking clearing của Claude API không?**

Claude API cung cấp các tính năng này cùng những chính sách có thể cấu hình. Tài liệu chính thức của Claude Code xác nhận cơ chế compaction dựa trên tóm tắt, được kích hoạt tự động hoặc thủ công. Các tài liệu công khai đã khảo sát chưa xác nhận Claude Code gọi trực tiếp những chính sách context editing cụ thể đó. [R4, R7, R8]

**7. Bên trong `encrypted_content` của Codex có gì?**

OpenAI mô tả đây là một biểu diễn dành cho model, mang theo tri thức và hiểu biết từ hội thoại trước đó. Định dạng bên trong là opaque, tức không được công khai để người dùng đọc hiểu. Source code mở của harness cho thấy cách xử lý item này. Cách model mã hóa nội dung bên trong vẫn chưa được công bố. [R10, R14]

**8. Codex hiện tại còn gọi `/responses/compact` không?**

Endpoint đó thuộc kiến trúc được OpenAI mô tả trong bài viết tháng 1 năm 2026. Source code công khai hiện tại trên nhánh `main` sử dụng remote V2 cho provider hỗ trợ cơ chế này. `compact_remote_v2_attempt.rs` thêm `CompactionTrigger`, sau đó `compact_remote_v2.rs` mở một Responses stream riêng để nhận compaction output. Public API còn hỗ trợ tự động compaction phía server khi đạt ngưỡng token, đây là một cơ chế cấu hình riêng. Source code đã khảo sát xác nhận luồng xử lý phía client hiện tại. Chi tiết server triển khai thực tế và client phiên bản cũ phụ thuộc phiên bản. [R9, R10, R12–R14]

**9. Compaction của Codex có lossless không?**

Chưa có cam kết công khai rằng cơ chế này bảo toàn toàn bộ thông tin. Biểu diễn compacted được thiết kế để giữ hiểu biết liên quan đến tác vụ. Vì chi tiết có thể bị bỏ sót, cần đánh giá quá trình tiếp tục công việc qua test và mức độ tuân thủ ràng buộc, đồng thời lưu các chi tiết quan trọng cần độ chính xác cao trong artifact bền vững. [R9, R10]

**10. Điều gì xảy ra khi provider không hỗ trợ native compaction của Codex?**

Source code hiện tại chọn cơ chế dựa trên khả năng remote compaction của provider. Provider không hỗ trợ sẽ dùng luồng local compaction của harness, gọi model tạo bản tóm tắt văn bản rồi xây dựng lịch sử thay thế. [R12, R15]

**11. OpenHands loại bỏ các event khỏi context như thế nào?**

Summarizer tạo một `Condensation` chứa ID của các event cần loại bỏ, bản tóm tắt tùy chọn và vị trí chèn bản tóm tắt. Conversation view áp dụng thao tác đó khi replay lịch sử. Các event cũ vẫn thuộc lịch sử lưu trữ theo chính sách retention của event store. Model nhận active view đã được thu gọn. [R18–R20]

**12. OpenHands có thể dùng model khác để tóm tắt lịch sử không?**

Có. Có thể cấu hình `LLMSummarizingCondenser.llm` độc lập với LLM của agent. LLM của agent có thể được sử dụng để ước tính mức sử dụng token. Cách này cho phép cân đối chi phí và chất lượng của lần gọi model để tóm tắt. [R19]

**13. Có phải luôn nên compact khi context đạt 70–80% dung lượng?**

Đây là một lựa chọn thiết kế. Ngưỡng kích hoạt cần tính đến ngân sách input khả dụng, phần output tiếp theo, nguy cơ tool output tăng đột biến và chính chi phí compaction. Codex dùng ngưỡng phụ thuộc model và cho phép cấu hình lại. OpenHands cũng hỗ trợ ngưỡng theo token và số lượng event. [R11, R19]

**14. Amortized forgetting là gì?**

Harness cho phép lịch sử tăng đến một ngưỡng, sau đó loại bỏ hoặc tóm tắt theo nhóm các sự kiện cũ. Chi phí của lần xử lý này được phân bổ qua nhiều bước tiếp theo. Khi active window bị giới hạn ở kích thước cố định, tổng lượng token lịch sử model phải xử lý tăng gần tuyến tính theo số bước, so với tăng bậc hai nếu giữ toàn bộ lịch sử, với giả định lượng token mới trung bình mỗi bước không đổi. Đây là mô hình ước tính lượng token. Chi phí tính tiền và độ trễ thực tế còn phụ thuộc triển khai. [R21]

## Offloading, memory và delegation

**15. Memory và compaction khác nhau như thế nào?**

Compaction tạo biểu diễn ngắn gọn hơn để mang theo trong cuộc hội thoại đang tiếp tục. Memory lưu thông tin để truy xuất về sau, ở giai đoạn khác của cùng tác vụ hoặc qua các session khác nhau. Một harness có thể sử dụng đồng thời cả hai. [R1, R5, R17]

**16. Codex có tự động ghi nhớ tất cả session trước đó không?**

Local Memories mặc định tắt. Khi được bật, hệ thống xem xét các cuộc trò chuyện trước đó đủ điều kiện sau một khoảng thời gian không hoạt động, trích xuất thông tin hữu ích và tổng hợp vào các file local. Các tùy chọn ở cấp chat và cấp toàn cục kiểm soát việc tạo và sử dụng memory. Việc dùng file Markdown bền vững để lưu kế hoạch cũng là workflow được OpenAI hướng dẫn. Auto Memory của Claude Code mặc định bật ở local session, tùy một số ngoại lệ về môi trường chạy. [R5, R16, R17]

**17. Nếu cần thông tin đã lưu ra ngoài context, agent khôi phục bằng cách nào?**

Giữ đường dẫn hoặc tham chiếu đến artifact kèm mô tả ngắn về bằng chứng. Agent mở artifact khi có nhu cầu. Với code đã thay đổi, đọc lại working tree và chạy lại test liên quan khi cần. Ghi chú có thể lỗi thời. Nếu artifact đã mất, chỉ giữ đường dẫn sẽ không đủ để khôi phục nội dung.

**18. Subagent có luôn tiết kiệm token không?**

Subagent có thể tiết kiệm context của main agent bằng cách giữ log trung gian trong các thread riêng. Tổng lượng token sử dụng có thể tăng do prompt riêng, thêm model call, quá trình khám phá trùng lặp và chi phí phối hợp. Mức chênh lệch thực tế phụ thuộc khối lượng công việc và mức độ độc lập của các nhiệm vụ. [R22, R23]

**19. Context isolation có ngăn xung đột khi chỉnh sửa code không?**

Context window riêng tạo ra ranh giới thông tin. Cách ly filesystem cần một cơ chế riêng, ví dụ Git worktree hoặc phân công các file không trùng nhau. Các subagent làm việc trên cùng filesystem vẫn có thể gây xung đột.

## Đánh đổi và đánh giá

**20. Harness nào tốt nhất?**

Có thể xác định sự khác biệt về kiến trúc. Việc xếp hạng cần nghiên cứu có kiểm soát với cùng model, tác vụ và điều kiện chạy. Native compaction có mức độ tích hợp phụ thuộc provider và khó kiểm tra nội dung bên trong. Text summary và event-based condenser có những lựa chọn cấu hình và đặc tính minh bạch khác nhau.

**21. Compaction có chứng minh rằng độ chính xác của agent được cải thiện không?**

Chưa có cơ sở để khẳng định điều đó trong mọi trường hợp. OpenHands báo cáo tỷ lệ giải được bài toán trung bình là 54% khi có condensation và 53% ở baseline trên một tập con SWE-bench Verified trong tháng 4 năm 2025, với chi phí mỗi lượt thấp hơn. Đây là so sánh trong cùng hệ thống tại một thời điểm cụ thể. Chi tiết triển khai hiện tại được xác minh qua SDK source. [R19, R21]

**22. Đánh giá một thuật toán compaction có hiệu quả hay không bằng cách nào?**

Chạy cùng tác vụ với các chính sách khác nhau, đo tỷ lệ hoàn thành, mức độ tuân thủ ràng buộc, khả năng khôi phục thông tin, số lần đọc lại, tổng số token và độ trễ. Đánh giá trường hợp có ràng buộc quan trọng được nêu từ đầu, lỗi nằm sâu trong log, nhiều lần compaction liên tiếp, một output rất lớn và lỗi khi compaction. Kiểm tra repository thực tế bằng acceptance test.

**23. Harness khôi phục như thế nào nếu chính bước compaction bị lỗi?**

Harness nên giữ trạng thái hợp lệ gần nhất, thử lại khi phù hợp và thông báo lỗi nếu các lần thử liên tiếp không làm giảm context hiệu quả. Claude Code có tài liệu về điều kiện dừng khi xảy ra compaction thrashing. Remote V2 của Codex hiện tại kiểm tra response đã hoàn tất và có compaction item hợp lệ trước khi thay thế lịch sử. [R4, R14]

**24. Compaction có ảnh hưởng gì đến prompt caching?**

Viết lại lịch sử cũ có thể làm thay đổi prefix được tái sử dụng và tăng chi phí xử lý của request tiếp theo. Condensation định kỳ phân bổ chi phí này qua nhiều lần gọi sau đó. Chi tiết prompt caching thuộc phần 2 của nhóm. [R21]
