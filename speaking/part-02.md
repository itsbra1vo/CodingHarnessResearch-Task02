# Lời thuyết trình — Phần 2: Context Assembly & Prompt Caching

**Thời lượng mục tiêu:** khoảng 3–4 phút

**Mạch nội dung:** Từ các tệp liên quan tìm được ở Phần 1, chọn và sắp xếp context phù hợp; sau đó tận dụng cache cho phần prompt ổn định.

## Slide 1 — Context Assembly & Prompt Caching

Ở Phần 1, chúng ta đã tìm ra một nhóm nhỏ các tệp liên quan. Nhưng trước khi gửi yêu cầu đến model, coding harness vẫn phải quyết định đưa những tệp nào, rules nào, tools nào và phần lịch sử nào vào request. Đó là Context Assembly: chọn lọc và sắp xếp thông tin theo ngân sách token để request gọn mà vẫn đủ căn cứ.

Một việc khác là Prompt Caching. Khi nhiều request dùng chung phần prompt mở đầu, cache có thể giúp tái sử dụng kết quả tính toán của phần đó. Vì vậy, Assembly trả lời câu hỏi “đưa gì vào?”, còn caching trả lời “phần nào có thể dùng lại?”. Hai việc bổ trợ nhau nhưng không thay thế nhau.

## Slide 2 — Những gì được lắp vào Context?

Hãy hình dung context window như working memory hữu hạn của model. Trong đó có thể có system hoặc developer instructions, project rules, mô tả tools, yêu cầu hiện tại, lịch sử hội thoại, code hoặc tài liệu được truy xuất, kết quả từ tools; cả phần output tạo ra cũng dùng dung lượng.

Chi tiết request phụ thuộc API. Chẳng hạn, tài liệu Claude mô tả system, messages, tool definitions và tool results; với OpenAI API, ứng dụng có thể gửi instructions, input và history, rồi nối tool call cùng kết quả vào các bước tiếp theo. Đây là cách mô tả ở cấp API, không có nghĩa giao diện ChatGPT cho thấy toàn bộ cấu trúc nội bộ.

Khi assembly, harness nên nạp rules theo phạm vi — ví dụ chỉ lấy `CLAUDE.md`, `AGENTS.md` hoặc `.cursor/rules` liên quan đến module đang sửa. Ngân sách cần tính cho hướng dẫn, bằng chứng, lịch sử và phần output dự kiến. Không có một tỷ lệ token cố định phù hợp với mọi tác vụ; điểm quan trọng là tránh đưa dữ liệu thừa và vẫn chừa chỗ cho câu trả lời.

## Slide 3 — Context Rot và Context Overflow

Khi context lớn dần, có hai vấn đề khác nhau. Context Rot là vấn đề chất lượng: context dài, có nhiều log lặp hoặc thông tin ngoài phạm vi có thể khiến model khó khai thác đúng tín hiệu, kể cả khi vẫn còn chỗ trong cửa sổ.

Context Overflow là vấn đề dung lượng: input cộng với output dự kiến vượt giới hạn của model, dẫn đến lỗi hoặc phải cắt bớt nội dung. Cách xử lý cũng khác nhau: với Rot, cần tuyển chọn thông tin, ưu tiên bằng chứng trực tiếp và nạp rules đúng phạm vi; với Overflow, cần giảm input dư, rút gọn lịch sử và dự trữ dung lượng cho output.

## Slide 4 — Vì sao cần Prompt Caching?

Nhiều request lặp lại cùng system prompt, tools, rules hoặc repo map nhưng chỉ thay đổi câu hỏi. Nếu phải tính lại phần mở đầu đó ở mỗi lần, sẽ lặp lại công việc. Prompt caching cho phép tái sử dụng KV state của prefix đủ điều kiện.

Trong sơ đồ, request đầu xử lý prefix ổn định và ghi cache. Request tiếp theo gửi lại prefix đó cùng câu hỏi mới; nếu prefix khớp và thỏa điều kiện của provider, model có thể đọc lại cache rồi xử lý phần mới phía sau breakpoint. Vì vậy, thứ tự prompt nên đi từ phần ít thay đổi đến phần động, chẳng hạn: system prompt, tools, rules hoặc repo map, rồi đến hội thoại. Chèn dữ liệu thay đổi lên đầu có thể làm các phần sau không còn khớp. Ngưỡng token, thời gian lưu cache và breakpoint cụ thể vẫn tùy provider.

## Slide 5 — Claude và OpenAI: Cache theo cách nào?

Ở Claude API, có thể dùng automatic caching qua `cache_control` hoặc đặt breakpoint tường minh, thường ở sau phần dài và ổn định được dùng lại. Usage cho biết token dùng để tạo cache và token đọc từ cache.

Với OpenAI API, prompt caching tự động hoạt động trên các model được hỗ trợ. Phần prefix đã render cần khớp để tái sử dụng; thay đổi thứ tự hoặc tool schema có thể làm cache không khớp. Có thể kiểm tra số cached tokens trong `usage.input_tokens_details.cached_tokens`.

Lưu ý, đây là mô tả hành vi ở cấp API; ứng dụng ChatGPT có thể tự quản lý prompt nội bộ. Quan trọng hơn, caching giảm việc tính toán lặp lại, chứ không làm prompt đã cache thôi chiếm chỗ trong context window.

Như vậy, assembly giúp chọn đúng thông tin, còn caching tận dụng phần ổn định để giảm công việc lặp. Nhưng trong một phiên dài, context vẫn tiếp tục tích lũy — đó là vấn đề Phần 3 sẽ giải quyết bằng quản lý động và compaction.
