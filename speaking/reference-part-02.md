# Lời thuyết trình — Phần 2: Context Assembly & Prompt Caching

**Thời lượng dự kiến:** khoảng 8–9 phút  
**Mạch trình bày:** phân bổ context → nạp quy ước đúng phạm vi → giữ tiền tố ổn định để tái sử dụng cache → quản lý session dài.

## Slide 1 — Context Assembly & Caching

Ở phần trước, chúng ta đã nói về cách tìm ra những file có khả năng liên quan đến tác vụ. Nhưng tìm được file mới chỉ giải quyết một nửa bài toán. Bước tiếp theo là quyết định đưa thông tin nào vào request, sắp xếp chúng ra sao và làm thế nào để không khiến ngữ cảnh ngày càng cồng kềnh.

Hãy hình dung context như working memory của agent trong một lượt làm việc. Nó có giới hạn, và mọi thứ được đưa vào đều cạnh tranh sự chú ý của mô hình. Vì vậy, thêm càng nhiều thông tin không đồng nghĩa với câu trả lời càng tốt. Ba ý chính của phần này là: phân bổ context theo nhu cầu, nạp quy ước của dự án đúng phạm vi, và sắp xếp prompt để có thể tái sử dụng tiền tố ổn định.

**Tài liệu tham khảo:**
- [Context windows — Anthropic](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Context window — Claude Code](https://code.claude.com/docs/en/context-window)
- [Prompt caching — OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching)

## Slide 2 — Những gì đang chiếm context

Context không chỉ là đoạn chat mà chúng ta nhìn thấy. Trong một request, system prompt, định nghĩa tool, hướng dẫn dự án, nội dung file, kết quả từ tool và lịch sử hội thoại đều có thể góp vào lượng context được sử dụng. Khi agent đọc file hoặc chạy lệnh, kết quả đó thường trở thành đầu vào cho các bước tiếp theo.

Điều này tạo ra hiệu ứng tích luỹ: một file dài, nhiều kết quả terminal và lịch sử không còn cần thiết có thể chiếm chỗ trong các request sau. Khi ngữ cảnh quá dài hoặc chứa nhiều chi tiết không liên quan, mô hình có thể khó tập trung hơn — đây là vấn đề thường được gọi là *context rot*.

Vì vậy, thay vì chỉ tiếp tục thêm thông tin, harness nên chủ động tuyển chọn: giữ phần cần cho quyết định hiện tại, còn nội dung chỉ phục vụ bước đã qua thì có thể loại bỏ hoặc tóm tắt. Không có một tỷ lệ phân bổ token cố định phù hợp cho mọi dự án; ngân sách cần tuỳ theo tác vụ, context window và cách mỗi harness hoạt động.

**Tài liệu tham khảo:**
- [Context windows — Anthropic](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Context breakdown — Claude Code](https://code.claude.com/docs/en/context-window)

## Slide 3 — Quy ước theo phạm vi, không tải tất cả

Một nguồn context quan trọng khác là quy tắc của dự án: cách chạy test, quy ước đặt tên, hay yêu cầu riêng cho một thư mục. Nếu tải mọi hướng dẫn ở mọi nơi vào mọi tác vụ, chúng ta vừa tốn context vừa có thể khiến các chỉ dẫn không liên quan gây nhiễu.

Giải pháp là nạp hướng dẫn theo phạm vi. Chẳng hạn, Claude Code có thể dùng `CLAUDE.md` và các quy tắc theo đường dẫn; Codex xây dựng hướng dẫn từ `AGENTS.md` ở các cấp thư mục; GitHub Copilot hỗ trợ hướng dẫn cho toàn repository và hướng dẫn gắn với đường dẫn. Trong VS Code cũng có các cơ chế instruction phù hợp với workspace và công cụ đang dùng.

Điểm chung không phải là mọi công cụ dùng cùng một tên file hay cùng một quy tắc nạp. Điểm chung là hướng dẫn nên được đặt gần phạm vi mà nó áp dụng và chỉ được đưa vào khi phù hợp với tác vụ. Ví dụ, khi sửa phần giao diện, hướng dẫn riêng cho module giao diện có ích hơn một tập hợp quy tắc của toàn bộ repository.

**Tài liệu tham khảo:**
- [Project memory — Claude Code](https://code.claude.com/docs/en/memory)
- [AGENTS.md — OpenAI Codex](https://developers.openai.com/codex/guides/agents-md)
- [Repository instructions — GitHub Copilot](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot)
- [Custom instructions — VS Code](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

## Slide 4 — Giữ tiền tố ổn định để cache hit

Tiếp theo là prompt caching. Một số nền tảng có thể tái sử dụng trạng thái tính toán trung gian khi phần đầu của prompt được gửi lại giống với request trước. Có thể hiểu đơn giản: nếu tiền tố ổn định được dùng lặp lại, hệ thống có cơ hội tránh tính toán lại toàn bộ phần đó, từ đó có thể giảm chi phí input hoặc độ trễ.

Để tăng khả năng tái sử dụng, ta có thể sắp xếp nội dung theo thứ tự từ ít thay đổi đến hay thay đổi: system prompt, định nghĩa tool, quy tắc và ngữ cảnh repository ổn định, rồi đến lịch sử hội thoại và dữ liệu động của tác vụ hiện tại. Đây là nguyên tắc thiết kế, không phải một thứ tự bắt buộc cho mọi sản phẩm.

Nếu nội dung ở đầu prompt thay đổi, phần tiền tố được gửi đi có thể không còn khớp với cache trước đó. Tuy nhiên, chi tiết cache hit phụ thuộc vào nền tảng, cách prompt được dựng và cơ chế cache của nhà cung cấp; không nên hiểu rằng chỉ một thay đổi nhỏ luôn làm mất toàn bộ cache. Khi tối ưu, cần xem tài liệu của nhà cung cấp và đo kết quả thực tế, thay vì giả định rằng cache tự động hoạt động giống nhau ở mọi harness.

**Tài liệu tham khảo:**
- [Prompt caching — OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Prompt caching — Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

## Slide 5 — Khi session dài, thay đổi cách giữ context

Ngay cả khi ban đầu chỉ nạp những thông tin cần thiết, một session dài vẫn có thể phình ra do nhiều lượt trao đổi, kết quả tool và lần thử nghiệm. Khi đó, thay vì giữ nguyên mọi thứ, có thể dùng *compaction*: thay một phần các lượt cũ bằng bản tóm tắt về trạng thái hiện tại, đồng thời giữ lại những lượt gần đây cần thiết. Claude Code, chẳng hạn, cung cấp lệnh `/compact` để tạo bản tóm tắt có cấu trúc.

Một cách khác là tách tác vụ lớn sang sub-agent. Ví dụ, agent phụ có thể tìm kiếm trong repository hoặc xem log dài, rồi chỉ gửi lại kết luận và các chi tiết cần thiết. Nhờ đó, agent chính không phải đưa toàn bộ kết quả thô vào cuộc hội thoại của mình.

Trong cả hai trường hợp, mục tiêu không phải là lưu giữ mọi dòng đã xuất hiện. Điều cần giữ là quyết định đã thống nhất, trạng thái hiện tại, ràng buộc quan trọng và bước tiếp theo. Khi tóm tắt hoặc chuyển việc cho agent khác, cần bảo toàn những thông tin này để không làm mất mạch công việc.

**Tài liệu tham khảo:**
- [Compaction — Anthropic](https://platform.claude.com/docs/en/build-with-claude/compaction)
- [Context window — Claude Code](https://code.claude.com/docs/en/context-window)
- [Subagents — Claude Code](https://code.claude.com/docs/en/sub-agents)

## Slide 6 — Ba câu hỏi để đánh giá harness

Để đánh giá cách một harness lắp ráp và quản lý context, chúng ta có thể bắt đầu bằng ba câu hỏi. Thứ nhất: request đang nạp những gì — system prompt, rules, tool definitions, lịch sử hay file nào? Thứ hai: phần nào ổn định và có thể được tái sử dụng, còn phần nào biến đổi có khả năng ảnh hưởng đến cache? Thứ ba: khi session dài, nên tóm tắt hay tách tác vụ nào để context chính vẫn tập trung?

Đây không chỉ là bài toán nối các đoạn văn bản lại với nhau. Harness cần chọn lọc thông tin, quản lý thứ tự và duy trì trạng thái hữu ích cho bước tiếp theo. Cuối cùng, instruction giúp định hướng mô hình nhưng không bảo đảm mô hình luôn tuân thủ. Vì vậy, test và code review vẫn là những lớp kiểm chứng cần thiết.

**Tài liệu tham khảo:**
- [Context windows — Anthropic](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Prompt caching — OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Compaction — Anthropic](https://platform.claude.com/docs/en/build-with-claude/compaction)
- [Subagents — Claude Code](https://code.claude.com/docs/en/sub-agents)
- [Custom instructions — VS Code](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

**Chuyển tiếp:** Phần tiếp theo sẽ đi sâu hơn vào cách quản lý context động và nén hội thoại khi agent thực hiện nhiều bước liên tiếp.