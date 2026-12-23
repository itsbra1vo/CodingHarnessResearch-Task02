# So sánh Context Assembly và Prompt Caching: Claude và OpenAI

> **Phạm vi:** So sánh hành vi được tài liệu hóa ở cấp Claude API và OpenAI API, không mô tả đầy đủ cách ứng dụng Claude hay ChatGPT quản lý prompt nội bộ. Cơ chế, giới hạn, model hỗ trợ và giá có thể thay đổi; kiểm tra tài liệu API hiện hành trước khi triển khai. Thông tin được đối chiếu ngày 23-12-2026.

## Tóm tắt nhanh

- **Context Assembly** là phần việc của ứng dụng hoặc coding harness: chọn instructions, rules, tools, lịch sử và bằng chứng cần thiết, sau đó đóng gói chúng thành request. Cả hai API đều cần ứng dụng quyết định dữ liệu nào liên quan; model không tự đọc repository nếu harness không cung cấp nội dung hoặc công cụ truy xuất.
- **Prompt Caching** là tối ưu riêng cho phần prefix lặp lại. Nó có thể giảm tính toán lặp, chi phí input và độ trễ, nhưng không thay cho việc chọn lọc context và không làm prompt đã cache thôi chiếm chỗ trong context window.
- **Claude Messages API** cho phép bật caching bằng `cache_control`, tự động hoặc trên block cụ thể. Cách này thuận tiện khi cần điều khiển breakpoint và TTL.
- **OpenAI API** bật caching tự động trên các model hỗ trợ; một số model/API hỗ trợ breakpoint tường minh và cấu hình cache chi tiết hơn. Cách mặc định đơn giản, còn mức kiểm soát phụ thuộc model.
- Không có bên nào luôn tốt hơn: chọn theo API, model, hình dạng workload, mức kiểm soát cần thiết và số liệu đo được.

## 1. Context Assembly là gì?

Context Assembly là quy trình tạo input hữu ích cho mỗi lần gọi model. Harness thường cần:

1. Chọn system/developer instructions và project rules áp dụng cho tác vụ.
2. Chỉ đưa vào các file, đoạn code, kết quả tìm kiếm, log hoặc tài liệu cần thiết.
3. Đưa tool definitions và lịch sử liên quan vào đúng cấu trúc API.
4. Dự trữ token cho tool results và output model.
5. Theo dõi request theo từng lượt; cập nhật, rút gọn hoặc loại bỏ phần không còn hữu ích.

Context window là giới hạn làm việc cho input **và** output; việc cache không làm giảm số token logic cần thiết để model xử lý ngữ cảnh. Context dài hơn cũng không mặc nhiên tốt hơn: dữ liệu nhiễu có thể làm bằng chứng quan trọng khó được khai thác.

## 2. So sánh cách đóng gói context

| Khía cạnh | Claude API — Messages | OpenAI API — Responses |
| --- | --- | --- |
| Cấu trúc request | `system`, `messages`, `tools` và các tham số như `max_tokens`. | `instructions` tùy lượt, `input` gồm message/items, `tools` và các tham số của Responses API. |
| Duy trì hội thoại | Ứng dụng thường gửi lại danh sách `messages` cần thiết ở request tiếp theo. Kết quả tool được biểu diễn trong luồng message/content blocks thích hợp. | Có thể tự gửi lại lịch sử và output cần thiết, nối tiếp bằng `previous_response_id`, hoặc dùng Conversations API để duy trì conversation state. |
| Tool flow | Đưa tool definitions vào request; xử lý tool use ở ứng dụng rồi gửi tool result theo cấu trúc Messages API. | Đưa tools vào request; ứng dụng thực thi function call và gửi `function_call_output` để model tiếp tục. |
| Rules và dữ liệu dự án | Ứng dụng đặt instructions trong system prompt và thêm rules/bằng chứng phù hợp vào message hoặc content blocks. | Ứng dụng đặt hướng dẫn trong `instructions` hoặc developer message và thêm rules/bằng chứng vào `input`. |
| Phạm vi lựa chọn nội dung | Do ứng dụng/harness quyết định; API không tự biết file nào trong repository cần đọc. | Do ứng dụng/harness quyết định; API không tự biết file nào trong repository cần đọc. |
| Token và giới hạn | Messages, tool definitions, dữ liệu đa phương thức và output đều có thể chiếm context. Có token counting API để ước lượng input. | Input, tool definitions và output tiêu thụ giới hạn theo model/API. Kiểm tra usage của response và giới hạn model đang dùng. |

### Cách assembly thực tế

**Với Claude Messages API**

- Giữ hướng dẫn ổn định trong `system`; đưa yêu cầu hiện tại và lịch sử cần thiết vào `messages`.
- Chỉ đưa `tools` mà tác vụ cần, cùng kết quả tool liên quan.
- Với hội thoại dài, ứng dụng kiểm soát lịch sử cần gửi lại; có thể tóm tắt hoặc cắt bỏ phần cũ khi phù hợp.
- Dùng token counting API và `usage` để kiểm tra kích thước thực tế thay vì dựa vào số từ.

**Với OpenAI Responses API**

- Dùng `input` để truyền message và các input item; dùng developer message cho hướng dẫn ổn định cần nằm trong lịch sử/prefix có thể tái sử dụng.
- Chọn cách giữ state theo nhu cầu: tự quản lý lịch sử, tiếp tục bằng `previous_response_id`, hoặc dùng Conversations API.
- Khi dùng function calling, đưa kết quả tool trở lại dưới dạng input item gắn với call tương ứng.
- Kiểm tra usage ở response; lưu ý một số hướng dẫn ở `instructions` có thể được xử lý khác với developer message khi tái sử dụng prefix.

**Cả hai bên:** nạp rules theo phạm vi. Ví dụ `CLAUDE.md`, `AGENTS.md` hoặc `.cursor/rules` chỉ là các định dạng/vị trí mà một số harness nhận biết; không giả định mọi API tự động tìm và áp dụng chúng. Harness nên phát hiện đúng quy ước của chính nó rồi chỉ đưa rules liên quan đến module đang xử lý vào request.

### Ưu và nhược điểm của hai cách assembly

| Nền tảng | Ưu điểm | Hạn chế / lưu ý |
| --- | --- | --- |
| Claude Messages API | Cấu trúc message/content blocks rõ; dễ kiểm soát chính xác system, lịch sử và tool results. Có token counting API và tài liệu context window để ước lượng request. | Ứng dụng thường phải tự quản lý/replay lịch sử và quyết định nội dung nào cần giữ. Việc tối ưu context vẫn là trách nhiệm của harness; một request lớn vẫn tốn context và chi phí. |
| OpenAI Responses API | Có nhiều cách duy trì state, từ tự quản lý input đến `previous_response_id` và Conversations API; thuận tiện cho ứng dụng nhiều lượt hoặc workflow cần lưu state. | Các cơ chế lưu state không tự động đồng nghĩa với context nhỏ hơn, cache hit hay chi phí thấp hơn. Cần hiểu nội dung nào được replay/giữ và kiểm tra usage; lựa chọn API state có thể ảnh hưởng cách ứng dụng kiểm soát lịch sử. |

## 3. So sánh cơ chế Prompt Caching

| Khía cạnh | Claude API | OpenAI API |
| --- | --- | --- |
| Mặc định | Messages API cần bật caching bằng `cache_control`; có thể đặt ở cấp request hoặc block. Sản phẩm managed khác có thể bật sẵn. | Tự động bật trên model hỗ trợ. Không cần thêm cấu hình để dùng hành vi mặc định. |
| Chọn vùng cache | Automatic caching áp dụng breakpoint lên block cacheable cuối; block-level `cache_control` cho phép kiểm soát breakpoint cụ thể. | Caching mặc định chọn breakpoint ngầm định theo model/API; các model/API hỗ trợ cho phép đặt explicit breakpoints. |
| Matching | Tái sử dụng prefix đủ điều kiện; cache breakpoint phải nằm ở vị trí hợp lệ và nội dung đứng trước phải giữ ổn định. | Cần prefix đã render khớp và settings tương thích. Thay đổi model, tools/schema/thứ tự hoặc nội dung trước điểm khớp có thể làm giảm tái sử dụng. |
| TTL | Mặc định 5 phút; có tùy chọn 1 giờ trên API/model hỗ trợ, với giá ghi cache cao hơn. | TTL và retention phụ thuộc model/API. Tài liệu một số model Responses mới có tùy chọn TTL riêng; không áp dụng một giá trị chung cho mọi model. |
| Ngưỡng cache | Ngưỡng token tối thiểu và điểm cache phụ thuộc model, loại nội dung và nền tảng. | Ngưỡng token tối thiểu và boundary phụ thuộc model; ví dụ model mới có thể yêu cầu prefix tối thiểu 1.024 token. Kiểm tra bảng model hiện hành. |
| Metrics | `usage.cache_read_input_tokens` và `usage.cache_creation_input_tokens` cho biết token đọc/ghi cache. | `usage.input_tokens_details.cached_tokens` cho biết token được tái sử dụng; một số model/API có thêm cache-write metrics hoặc diagnostics. |
| Tác động context | Cache-read và cache-creation tokens vẫn được tính trong context window. | Cached tokens vẫn là một phần input/context của request. Caching không thay thế pruning hay compaction. |

### Cách bật và kiểm tra

#### Claude Messages API

1. Tách phần ổn định (system instructions, tools và tài liệu nền được dùng lại) khỏi phần thay đổi theo lượt.
2. Bật `cache_control` ở cấp request để dùng automatic caching, hoặc gắn `cache_control` vào block cần làm breakpoint.
3. Đặt breakpoint sau phần dài, ổn định và có khả năng được dùng lại; giữ thứ tự `tools` → `system` → `messages` nhất quán theo quy tắc cache của Messages API.
4. Dùng TTL mặc định cho lượt lặp gần nhau; chỉ cân nhắc TTL dài hơn nếu workload có khoảng nghỉ dài và mức phí ghi cache vẫn hợp lý.
5. Đọc `cache_read_input_tokens` và `cache_creation_input_tokens` trong `usage`; so sánh nhiều request để xác nhận cache thực sự được dùng.

Ví dụ cấu hình ở mức khái niệm:

```json
{
  "cache_control": { "type": "ephemeral" },
  "system": "Hướng dẫn ổn định được dùng lại",
  "messages": [
    { "role": "user", "content": "Câu hỏi thay đổi theo lượt" }
  ]
}
```

#### OpenAI Responses API

1. Dùng caching mặc định trên model hỗ trợ; đưa nội dung ổn định vào đầu prefix có thể tái sử dụng.
2. Để developer instructions dùng chung vào developer message trong `input` nếu cần chúng thuộc prefix; dùng top-level `instructions` cho hướng dẫn chỉ áp dụng một lượt khi phù hợp.
3. Giữ nguyên model, thứ tự/nội dung tools, cấu trúc và các settings liên quan giữa các request lặp lại.
4. Chỉ cấu hình explicit breakpoint hoặc TTL khi model/API đang dùng hỗ trợ và đo được lợi ích so với caching mặc định.
5. Đọc `usage.input_tokens_details.cached_tokens`; trên API/model có hỗ trợ diagnostics, so sánh request với response trước để tìm nguyên nhân cache miss.

Ví dụ bố cục request:

```json
{
  "model": "MODEL_HO_TRO",
  "input": [
    { "role": "developer", "content": "Hướng dẫn ổn định được dùng lại" },
    { "role": "user", "content": "Câu hỏi thay đổi theo lượt" }
  ]
}
```

Tên model trong ví dụ là chỗ giữ chỗ, không phải tên model cụ thể. Cấu hình explicit breakpoints, TTL, ngưỡng tối thiểu và metrics phụ thuộc model/API version; tham khảo tài liệu Prompt Caching trước khi dùng.

### Ưu và nhược điểm của caching

| Nền tảng | Ưu điểm | Hạn chế / chi phí vận hành |
| --- | --- | --- |
| Claude API | `cache_control` cho phép bật rõ ràng; automatic caching tiện cho hội thoại nhiều lượt; breakpoint tường minh hữu ích khi muốn đánh dấu nội dung ổn định; metrics đọc/ghi cache tách biệt. | Cần bật và bố trí breakpoint; phải giữ prefix/thứ tự phù hợp. Cache write có thể đắt hơn input thường; TTL dài hơn có thể làm tăng giá. Ngưỡng và hỗ trợ block phụ thuộc model/API. |
| OpenAI API | Caching tự động giảm cấu hình ban đầu; metrics usage và dashboard hỗ trợ theo dõi; một số model/API có explicit breakpoints và công cụ diagnostics. | Mặc định không bảo đảm cache hit. Prefix, model, tools và settings cần tương thích; hành vi, ngưỡng, TTL và khả năng explicit control thay đổi theo model/API. Cần theo dõi giá ghi/đọc và cache miss. |

## 4. Khi nào nên ưu tiên phương án nào?

### Chọn và tối ưu Context Assembly khi:

- Mỗi yêu cầu có file/evidence khác nhau hoặc có quá nhiều dữ liệu không liên quan.
- Context Rot đang làm model bỏ sót thông tin, dù chưa chạm giới hạn.
- Request tiến gần giới hạn input/output.
- Chi phí/độ trễ chủ yếu đến từ việc gửi lại dữ liệu động, không phải prefix ổn định.

**Cách làm:** thu hẹp phạm vi tìm kiếm, nạp rules đúng module, chỉ đọc đoạn cần thiết, rút gọn log và giữ lại nguồn/vị trí để truy xuất lại. Đây là việc cần làm trước khi kỳ vọng caching cải thiện workload.

### Ưu tiên Prompt Caching khi:

- Có nhiều request lặp lại cùng system/developer instructions, tool schema hoặc tài liệu nền dài.
- Cùng một hội thoại/agent workflow gọi model nhiều lần trong khoảng TTL phù hợp.
- Prefix ổn định đủ dài để vượt ngưỡng cache của model và phần biến đổi có thể đặt sau nó.
- Usage cho thấy cache hit đủ thường xuyên để bù chi phí ghi cache và độ phức tạp triển khai.

### Chọn Claude API nếu:

- Ứng dụng đã chạy trên Claude và cần chủ động đánh dấu breakpoint bằng `cache_control`.
- Muốn automatic caching cho history tăng dần hoặc cache block cụ thể một cách tường minh.
- Khoảng tái sử dụng phù hợp với TTL/giá của Claude và đội ngũ có thể theo dõi cache-read/cache-creation tokens.

### Chọn OpenAI API nếu:

- Ứng dụng đã chạy trên model OpenAI hỗ trợ và muốn bắt đầu bằng caching tự động.
- Muốn quản lý state bằng Responses/Conversations API, đồng thời tách rõ state persistence khỏi cache reuse.
- Model/API hiện tại hỗ trợ mức explicit breakpoint/TTL/diagnostics cần thiết cho workload; cần xác minh trước khi thiết kế phụ thuộc vào tính năng đó.

### Khi nào không nên tối ưu caching trước?

- Chỉ có một request hoặc prompt thay đổi đáng kể mỗi lần.
- Prefix quá ngắn hoặc không đạt ngưỡng cache của model.
- Thay đổi liên tục ở đầu prompt làm mất phần dùng chung.
- Chi phí ghi cache, độ phức tạp hoặc yêu cầu lưu trữ/retention không phù hợp.
- Chưa có baseline về token, latency, tỷ lệ cache hit và chi phí để chứng minh caching giúp ích.

## 5. Quy trình ra quyết định và triển khai

1. **Assembly trước:** liệt kê system/rules, tools, dữ liệu truy xuất, lịch sử, tool results và output dự kiến; loại phần ngoài phạm vi.
2. **Đo baseline:** với vài request đại diện, ghi input/output tokens, latency, chi phí và mức context sử dụng.
3. **Tìm prefix chung:** xác định chính xác phần giống nhau giữa các request và đặt nội dung biến đổi sau phần này khi hợp lý.
4. **Dùng cơ chế mặc định trước:** Claude — bật automatic caching nếu phù hợp; OpenAI — bắt đầu với caching mặc định trên model hỗ trợ.
5. **Kiểm tra metrics:** xác nhận cached/read tokens xuất hiện, so sánh cache hit rate và thời gian đáp ứng; điều chỉnh khi có cache miss.
6. **Chỉ thêm breakpoint/TTL tường minh khi cần:** cân nhắc giá ghi cache, khoảng cách giữa request, model support và rủi ro prefix thay đổi.
7. **Giữ context đúng dung lượng:** dù có cache, tiếp tục giới hạn lịch sử/file/log và compact khi phiên dài.

## 6. Kết luận

Context Assembly và Prompt Caching giải quyết hai câu hỏi khác nhau:

```text
Context Assembly: Model cần nhận thông tin nào cho tác vụ này?
Prompt Caching: Phần prefix lặp lại nào có thể tái sử dụng?
```

Claude nổi bật ở cơ chế `cache_control` rõ ràng và breakpoint có thể điều khiển; OpenAI thường dễ bắt đầu nhờ caching tự động trên model hỗ trợ và có mức kiểm soát bổ sung tùy model. Trong cả hai trường hợp, lựa chọn thực tế nên dựa trên chất lượng assembly, cache metrics, giá và độ trễ đo được — không chỉ dựa vào kích thước context window hoặc tên nhà cung cấp.

## Nguồn tham khảo chính thức

- [Anthropic — Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Anthropic — Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Anthropic — Token counting](https://platform.claude.com/docs/en/build-with-claude/token-counting)
- [OpenAI — Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- [OpenAI — Conversation state](https://developers.openai.com/api/docs/guides/conversation-state)
- [OpenAI — Function calling](https://developers.openai.com/api/docs/guides/function-calling)
- [OpenAI — Prompt cache diagnostics](https://developers.openai.com/api/docs/guides/prompt-caching/diagnostics)
