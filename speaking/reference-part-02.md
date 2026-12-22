# Lời thuyết trình và tài liệu tham khảo — Phần 2

## Slide 1 — Context Assembly - Prompt Caching

Phần này nói về hai bước liền nhau khi gửi yêu cầu cho một mô hình. Context Assembly chọn và sắp xếp thông tin cần thiết trong request. Prompt Caching giúp tái sử dụng phần tính toán của nội dung lặp lại giữa nhiều request. Một bên quyết định đưa gì vào; bên kia tối ưu việc xử lý lại phần nào.

**Tài liệu tham khảo:**
- [Context windows — Anthropic](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Prompt caching — OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching)

## Slide 2 — Những gì được lắp vào context?

Context window là working memory của mô hình. Trong đó có thể có system hoặc developer instructions, quy tắc dự án, mô tả tools, yêu cầu hiện tại, lịch sử hội thoại, file hoặc tài liệu đã truy xuất và kết quả từ tools. Phần output mô hình tạo ra cũng có thể dùng dung lượng của context window.

Tài liệu Claude mô tả system, messages, tool definitions và tool results cùng đóng góp vào context. Trong OpenAI Responses API, ứng dụng có thể gửi instructions, input và lịch sử; nếu mô hình gọi tool, định nghĩa tool, tool call và kết quả được đưa vào các bước tiếp theo. Đây là ví dụ theo tài liệu API, không phải khẳng định giao diện ChatGPT hiển thị toàn bộ cấu trúc nội bộ.

Khi phân bổ token, tính cả phần hướng dẫn, bằng chứng liên quan và lịch sử; dành chỗ cho câu trả lời dự kiến. Không có một tỷ lệ cố định phù hợp mọi tác vụ.

**Tài liệu tham khảo:**
- [Context windows — Anthropic](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Explore the context window — Claude Code](https://code.claude.com/docs/en/context-window)
- [Conversation state — OpenAI](https://developers.openai.com/api/docs/guides/conversation-state)
- [Function calling — OpenAI](https://developers.openai.com/api/docs/guides/function-calling)

## Slide 3 — Context Rot và Context Overflow

Hai vấn đề này không giống nhau. Context Rot là vấn đề chất lượng: khi context dài hoặc chứa nhiều nội dung nhiễu, mô hình có thể khó tập trung và nhớ đúng thông tin liên quan, dù chưa vượt giới hạn.

Context Overflow là vấn đề dung lượng: input cộng với output dự kiến vượt cửa sổ context của model. Khi gần giới hạn, cần bỏ dữ liệu không cần, rút gọn lịch sử hoặc giảm phần output dành trước. Tóm lại: Rot cần tuyển chọn thông tin; Overflow cần kiểm soát dung lượng.

**Tài liệu tham khảo:**
- [Context windows — Anthropic: context rot and capacity](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Explore the context window — Claude Code](https://code.claude.com/docs/en/context-window)

## Slide 4 — Vì sao có Prompt Caching?

Các request lặp lại thường chứa cùng instructions, tool definitions và tài liệu nền. Nếu phải tính lại toàn bộ prefix chung ở mỗi request, sẽ lặp lại công việc. Prompt caching lưu trạng thái trung gian KV của prefix đủ điều kiện.

Trong hình, request đầu xử lý prefix ổn định và ghi cache. Request sau gửi lại prefix đó cùng một câu hỏi mới. Nếu phần prefix khớp và đáp ứng điều kiện của provider, hệ thống có thể đọc lại KV cache rồi xử lý phần mới. Prefix, cache state, breakpoint và suffix là các phần giúp giải thích luồng; cách bật và điều kiện cụ thể không giống nhau giữa các API.

**Tài liệu tham khảo:**
- [Prompt caching — OpenAI: prefix reuse and breakpoints](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Prompt caching — Anthropic: cached prefixes and breakpoints](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

## Slide 5 — Claude và OpenAI trong thực tế

Với Claude API, tài liệu hướng dẫn bật caching tự động bằng `cache_control` hoặc đặt breakpoint tường minh trên block. Usage có thể phân biệt token ghi cache và token đọc cache.

Với OpenAI API trên các model được hỗ trợ, prompt caching bật tự động. Prefix được render phải khớp để tái sử dụng; thay đổi tool schema hoặc thứ tự có thể ảnh hưởng việc khớp. Có thể kiểm tra cached tokens trong usage.

Hai lưu ý cuối: tài liệu này mô tả API, không phải toàn bộ cách ứng dụng ChatGPT quản lý prompt nội bộ; và cache giúp tránh tính toán lặp, chứ không làm nội dung cache biến mất khỏi context window.

**Tài liệu tham khảo:**
- [Prompt caching — Anthropic API](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Prompt caching — OpenAI API](https://developers.openai.com/api/docs/guides/prompt-caching)
