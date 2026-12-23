# Tài liệu nền — Phần 2: Context Assembly & Prompt Caching

Đây là tài liệu đọc hiểu và tự học, không phải lời thoại thuyết trình. Tài liệu dẫn người đọc từ các khái niệm nền tảng đến cách áp dụng Context Assembly và Prompt Caching trong một tác vụ thực tế. Nội dung được mở rộng từ [bộ slide đầy đủ](../presentation/index.html), đặc biệt là các slide Phần 2; có thể xem thêm [deck riêng của Phần 2](../presentation/Phan-2-Context-Assembly-Prompt-Caching.html) và [tài liệu so sánh Claude với OpenAI](./comparison-context-assembly-caching-claude-openai.md). Các liên kết nguồn được đặt gần phần giải thích để người đọc có thể kiểm chứng và tìm hiểu sâu hơn.

Các ví dụ về Claude, OpenAI, Cursor, Claude Code, Codex, GitHub Copilot và VS Code minh họa những cách triển khai cụ thể. Chúng không có nghĩa mọi coding harness đều dùng cùng định dạng, thứ tự nạp hay cơ chế cache. Hãy xem tài liệu của sản phẩm/API đang sử dụng để xác nhận hành vi hiện hành; đặc biệt, tài liệu API không nhất thiết mô tả chi tiết nội bộ của giao diện ChatGPT.

## Lộ trình đọc

1. Bắt đầu từ **token**, **context window** và cách agent nhận thông tin.
2. Tìm hiểu **Context Assembly**: các thành phần của request, cách chọn lọc và quản lý ngân sách token.
3. Phân biệt **Context Rot** (chất lượng sử dụng thông tin) với **Context Overflow** (giới hạn dung lượng).
4. Tìm hiểu **Prompt Caching**: prefix, KV state, breakpoint, suffix và cách hai request dùng chung phần cache.
5. Đối chiếu cách Claude và OpenAI mô tả caching; thực hành áp dụng cùng các kỹ thuật quản lý context cho phiên dài.

## 1. Nền tảng: agent nhìn thấy gì?

### 1.1 Coding harness là gì?

Trong tài liệu này, có thể hình dung coding harness là lớp điều phối xung quanh mô hình: nó chọn hướng dẫn và dữ liệu từ repository, gửi request đến mô hình, thực thi hoặc chuyển tiếp tool call, rồi đưa kết quả trở lại phiên làm việc. Harness quyết định thông tin nào được cung cấp và cách quản lý nó; bản thân mô hình không tự động đọc toàn bộ repository.

Một vòng lặp đơn giản:

```text
Hướng dẫn + yêu cầu + context liên quan
                 ↓
             Mô hình
                 ↓
       Câu trả lời hoặc tool call
                 ↓
        Tool chạy và trả kết quả
                 └──────────→ context cho bước tiếp theo
```

Chi tiết request khác nhau giữa API và sản phẩm. Sơ đồ này chỉ mô tả ý tưởng chung: kết quả tool và các lượt trao đổi có thể trở thành đầu vào cho lần gọi tiếp theo.

### 1.2 Token và context window

- **Token** là đơn vị văn bản mà mô hình xử lý; token không tương ứng chính xác với một từ.
- **Context window** là vùng làm việc mà mô hình có thể tham chiếu trong một lần xử lý. Hãy xem nó như working memory, không phải toàn bộ kiến thức mô hình đã học hay toàn bộ dữ liệu trong repository.
- **Lịch sử hội thoại** là một phần có thể được giữ trong context; nó không đồng nghĩa với toàn bộ context.

Trong tài liệu Anthropic, context của request gồm system prompt, message history, tool definitions và dữ liệu như kết quả tool; phần output được sinh ra cũng sử dụng giới hạn context. OpenAI cũng mô tả việc duy trì conversation state và đưa tool call cùng kết quả tool qua các bước xử lý. Những ví dụ này tương ứng với sơ đồ trên slide 2: instructions/rules, tools, yêu cầu/lịch sử, tài liệu/tool results và output. Cấu trúc request, cách tính token và giới hạn cụ thể tùy nền tảng. [Anthropic: Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows), [OpenAI: Conversation state](https://developers.openai.com/api/docs/guides/conversation-state), [OpenAI: Function calling](https://developers.openai.com/api/docs/guides/function-calling)

Context lớn hơn không tự động đem lại câu trả lời tốt hơn: khi lượng thông tin tăng, chi tiết liên quan có thể khó được sử dụng chính xác hơn, hiện tượng thường được gọi là **context rot**.

**Context Overflow** là cách gọi chung trong tài liệu này cho tình huống tổng input và output dự kiến chạm hoặc vượt giới hạn context của model. Đây là vấn đề dung lượng; cách hệ thống xử lý (chặn request, cắt output hay yêu cầu rút gọn) tùy nền tảng. Context Rot khác ở chỗ chất lượng sử dụng thông tin có thể giảm ngay cả khi chưa chạm giới hạn.

### 1.3 Ba khái niệm không nên nhầm lẫn

| Khái niệm | Câu hỏi trả lời | Tác dụng chính |
| --- | --- | --- |
| Context assembly | Request này cần chứa thông tin nào? | Chọn và sắp xếp dữ liệu phù hợp cho tác vụ. |
| Prompt caching | Phần prefix nào có thể được tái sử dụng giữa các request? | Có thể giảm xử lý lặp lại, chi phí hoặc độ trễ theo cơ chế của nhà cung cấp. |
| Compaction | Khi phiên dài, nên thay phần lịch sử nào bằng bản tóm tắt? | Giữ phiên làm việc trong giới hạn mà vẫn bảo toàn trạng thái hữu ích. |

**Prompt caching không phải compaction:** cache có thể tái sử dụng tính toán cho prefix lặp lại, nhưng nội dung vẫn thuộc request/context. Compaction mới là thao tác thay một phần lịch sử bằng bản tóm tắt. **Pruning** lại là việc bỏ hoặc rút gọn phần output không còn cần thiết. Ba cách này xử lý những vấn đề liên quan nhưng không thể thay thế lẫn nhau.

**Ví dụ thực tế**

1. Khi coding agent đọc một file rồi chạy test, phần nội dung file và kết quả test mà harness gửi lại có thể trở thành input cho bước model tiếp theo; model không tự nhìn thấy mọi file trong repository. [Claude Code: Context window](https://code.claude.com/docs/en/context-window)
2. Với OpenAI API, một ứng dụng có thể giữ hội thoại nhiều lượt bằng cách đưa các message trước vào request tiếp theo. Lịch sử đó giúp giữ mạch trao đổi nhưng cũng chiếm input/context. [OpenAI: Conversation state](https://developers.openai.com/api/docs/guides/conversation-state)

## 2. Context assembly: chọn đúng thông tin

### 2.1 Những thành phần có thể chiếm context

Tùy harness và nền tảng, request có thể gồm:

- system/developer instructions và project rules;
- định nghĩa tool mà mô hình có thể gọi;
- yêu cầu hiện tại và lịch sử hội thoại;
- file, đoạn mã, kết quả tìm kiếm hoặc tài liệu được đọc;
- stdout, stderr, kết quả test và phản hồi từ tool;
- phần output mô hình tạo ra; output cũng có thể chiếm dung lượng context tùy model và cách hệ thống quản lý lượt xử lý.

Vì vậy, “đã đọc một file” không chỉ là một hành động bên ngoài cuộc hội thoại: nội dung file có thể được thêm vào ngữ cảnh mà mô hình xử lý. Trong ví dụ minh họa của Claude Code, file đọc, rules, tool output và các phần khởi tạo phiên đều đóng góp vào tổng context. [Claude Code: Context window](https://code.claude.com/docs/en/context-window)

#### Ví dụ: hai API có thể đóng gói context khác nhau

- **Claude API:** request có `system` và `messages`; tool definitions và kết quả tool tham gia vào luồng làm việc. File hoặc hình ảnh có thể được gửi theo định dạng API hỗ trợ.
- **OpenAI API:** ứng dụng gửi instructions và input/conversation state; khi dùng function calling, model trả tool call, ứng dụng chạy tool rồi gửi kết quả để tiếp tục bước xử lý.

Đây là ví dụ theo tài liệu API, không phải cam kết rằng mọi ứng dụng dùng cùng một cấu trúc. Riêng giao diện ChatGPT có thể tự quản lý prompt và lịch sử; không suy ra cấu trúc nội bộ của giao diện từ API.

### 2.2 Nguyên tắc chọn lọc

Trước khi thêm dữ liệu, hãy hỏi:

1. **Nó có cần để hiểu yêu cầu hoặc ra quyết định tiếp theo không?**
2. **Có thể lấy một đoạn liên quan thay vì toàn bộ file/log không?**
3. **Thông tin đã có trong context chưa?**
4. **Nếu chỉ cần kết luận, có thể giữ bản tóm tắt kèm nguồn/vị trí không?**

Một cách thực hành là phân loại dữ liệu:

- **Cần thiết:** yêu cầu hiện tại, ràng buộc quan trọng, mã trực tiếp liên quan, lỗi đang chẩn đoán.
- **Có ích:** test liên quan, cách triển khai tương tự, quy ước của module.
- **Để sau hoặc bỏ:** output dài không còn liên quan, file ngoài phạm vi, nội dung lặp lại.

Đây là cách suy nghĩ, không phải thuật toán xếp hạng cố định. Nên bắt đầu với lượng thông tin nhỏ, tìm thêm khi có câu hỏi cụ thể và ghi nhận nguồn để có thể kiểm tra lại.

### 2.3 Ngân sách token không có một tỷ lệ chung

Các nhóm như system prompt, project rules, repo map, file đang sửa và lịch sử đều cạnh tranh cùng một context window. Có thể theo dõi chúng như các hạng mục ngân sách, nhưng không nên đặt một tỷ lệ phần trăm áp dụng cho mọi tác vụ. Tác vụ nhỏ, tác vụ đọc nhiều file và tác vụ cần output dài sẽ có nhu cầu khác nhau.

Trong thực tế:

- kiểm tra giới hạn của model/harness đang dùng;
- dành chỗ cho output và các vòng gọi tool dự kiến; tool call có thể kéo theo kết quả mới cần đưa lại vào context;
- ưu tiên bằng chứng trực tiếp liên quan đến yêu cầu;
- theo dõi usage/token nếu nền tảng cung cấp và điều chỉnh bằng kết quả đo;
- tóm tắt hoặc loại bỏ dữ liệu cũ khi giá trị của nó thấp hơn chi phí giữ lại.

Không có một tỷ lệ chia token hay ngưỡng phần trăm chung để bắt đầu dọn context. Ngưỡng phù hợp phụ thuộc vào giới hạn model, độ dài output dự kiến, số bước tool và khả năng compact của hệ thống. Hãy để lại headroom thay vì lập kế hoạch sử dụng hết context cho input.

**Ví dụ thực tế**

1. Với lỗi trong một hàm thanh toán, bắt đầu bằng yêu cầu, rules liên quan, hàm đó, caller cần thiết và test thất bại; chưa cần nạp toàn repository. Khi test trả nhiều log, chỉ giữ đoạn lỗi và dấu vết để tra lại.
2. Với thay đổi ảnh hưởng nhiều module, thêm các interface/caller liên quan, test và tài liệu quyết định; chia việc khảo sát thành bước nhỏ nếu lượng bằng chứng làm hết chỗ cho câu trả lời dự kiến. Cả hai cách đều áp dụng nguyên tắc chọn context theo tác vụ, không phải tỷ lệ token cố định. [Claude Code: Context window](https://code.claude.com/docs/en/context-window), [Anthropic: Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)

## 3. Project instructions: đưa đúng quy tắc vào đúng phạm vi

### 3.1 Instructions, memory và source code có vai trò khác nhau

- **Instructions/rules** nêu cách agent nên làm việc: lệnh test, quy ước, ràng buộc hoặc cấu trúc dự án.
- **Project/auto memory** lưu hiểu biết hoặc bài học có thể cần dùng lại. Trong Claude Code, file `CLAUDE.md` là hướng dẫn do người dùng viết; auto memory là ghi chú mà Claude tích lũy. Chúng được đưa vào context, không phải cấu hình bắt buộc ở cấp hệ điều hành. [Claude Code: Project memory](https://code.claude.com/docs/en/memory)
- **Source code và dữ liệu tác vụ** là bằng chứng cụ thể mà agent cần đọc để làm công việc hiện tại.

Ví dụ về tệp quy tắc gồm `CLAUDE.md`, `AGENTS.md` và `.cursor/rules`; tên tệp không bảo đảm mọi harness đều tự động phát hiện hoặc áp dụng chúng. Quy tắc nên ngắn, cụ thể và đặt gần phạm vi áp dụng. Hướng dẫn cho một module không nhất thiết cần được nạp khi đang sửa module khác.

### 3.2 Các công cụ không nhất thiết dùng cùng quy ước

| Công cụ | Cơ chế được tài liệu hóa | Lưu ý |
| --- | --- | --- |
| Claude Code | `CLAUDE.md`; hỗ trợ `AGENTS.md`; `.claude/rules/` có thể dùng quy tắc theo đường dẫn. | Có các scope khác nhau và cơ chế auto memory riêng. |
| OpenAI Codex | Chuỗi `AGENTS.md` từ phạm vi global đến thư mục làm việc; hướng dẫn gần hơn được nối sau hướng dẫn ở root. | `AGENTS.override.md` có thể thay thế file thường tại cùng cấp; cách khám phá còn phụ thuộc cấu hình. |
| Cursor | `.cursor/rules` là ví dụ về vị trí lưu project rules. | Nạp rules liên quan đến module đang sửa; kiểm tra tài liệu và cấu hình của phiên bản đang dùng. |
| GitHub Copilot | `.github/copilot-instructions.md` cho repository; `.github/instructions/*.instructions.md` cho đường dẫn; agent có thể dùng `AGENTS.md`. | Mức hỗ trợ phụ thuộc tính năng và client đang sử dụng. |
| VS Code | Có custom instructions; harness được chọn quyết định file hướng dẫn nào được đọc. | VS Code là môi trường; không nên mặc định mọi harness trong đó xử lý instruction giống nhau. |

Nguồn chi tiết: [Codex: AGENTS.md](https://developers.openai.com/codex/guides/agents-md), [GitHub Copilot: Repository instructions](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot) và [VS Code: Custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions).

### 3.3 Instructions định hướng, không bảo đảm tuân thủ

Instructions giúp mô hình có thêm hướng dẫn nhưng không phải cơ chế kiểm soát tuyệt đối. Một instruction file được phát hiện không chứng minh rằng mọi yêu cầu trong đó đã được làm theo. Cần kiểm tra nội dung được nạp, xem thay đổi thực tế và chạy test/code review phù hợp. Khi cần chặn hành động một cách đáng tin cậy, hãy dùng cơ chế kiểm soát hoặc quyền hạn của công cụ, không chỉ dựa vào câu chữ trong prompt.

**Ví dụ thực tế**

1. Trong Claude Code, có thể để quy ước chung như lệnh test ở `CLAUDE.md`, rồi đặt hướng dẫn riêng cho các đường dẫn API trong `.claude/rules/`. Như vậy, quy tắc chuyên biệt không cần áp dụng cho mọi file. [Claude Code: Project memory](https://code.claude.com/docs/en/memory)
2. Trong Codex, có thể đặt `AGENTS.md` ở root cho hướng dẫn chung và một file `AGENTS.md` trong thư mục module cho chi tiết cục bộ; Codex đọc hướng dẫn theo phạm vi thư mục. Đây là ví dụ về Codex, không phải quy tắc áp dụng cho tất cả harness. [OpenAI Codex: AGENTS.md](https://developers.openai.com/codex/guides/agents-md)

## 4. Prompt caching: tái sử dụng tiền tố

### 4.1 Cache giữ lại điều gì?

Khi mô hình xử lý token, nó tính toán trạng thái trung gian (thường gọi là **KV state**). Prompt caching cho phép nền tảng tái sử dụng một phần trạng thái này khi request sau lặp lại cùng một tiền tố phù hợp. Cache lưu trạng thái tính toán chứ không đơn giản là lưu một đoạn văn bản để thay thế cho context.

Trong hình ở slide 4, có thể hiểu các thành phần như sau:

- **Prefix:** phần đầu ổn định của prompt được gửi đi, chẳng hạn instructions, tools và tài liệu nền.
- **Cache state:** trạng thái tính toán của prefix mà provider có thể giữ và tái sử dụng.
- **Breakpoint:** ranh giới kết thúc prefix có thể được cache. Tùy API, hệ thống có thể chọn điểm này tự động hoặc cho phép ứng dụng đặt tường minh.
- **Suffix:** phần thay đổi giữa request, như câu hỏi hoặc dữ liệu mới; phần này vẫn phải được xử lý.

Ví dụ hai request: request đầu tính prefix đủ điều kiện và tạo cache; request kế tiếp gửi lại prefix phù hợp cùng câu hỏi mới. Nếu cache còn khả dụng và request đạt điều kiện của provider, prefix có thể được đọc lại rồi model tiếp tục xử lý suffix. Đây là mô hình giải thích, không bảo đảm cache hit ở mọi lần gọi.

Theo tài liệu OpenAI, cache reuse phụ thuộc vào phần rendered prefix khớp; nếu nội dung khác ở một điểm, phần sau điểm đó không còn khớp với prefix cũ. Một phần prefix trước vị trí khác biệt vẫn có thể được tái sử dụng nếu thỏa điều kiện của nền tảng. [OpenAI: Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)

**Ví dụ thực tế**

1. Một dịch vụ gửi nhiều câu hỏi khác nhau về cùng bộ tài liệu dài có thể giữ instructions, tool definitions và tài liệu chung ở prefix; đặt câu hỏi hiện tại ở phần sau để request có cơ hội dùng chung prefix đủ điều kiện.
2. Nếu mỗi lần gọi đổi thứ tự tools hoặc sửa phần đầu prompt, prefix được render có thể không còn khớp như trước. OpenAI yêu cầu prefix đủ điều kiện khớp; hãy kiểm tra cache usage thay vì đoán từ nội dung “gần giống”. [OpenAI: Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)

### 4.2 Vì sao sắp xếp nội dung ổn định trước?

Một nguyên tắc thiết kế thường dùng là đặt phần ít thay đổi trước, phần động sau:

```text
System/developer instructions
→ Tool definitions
→ Project rules và context ổn định
→ Lịch sử phù hợp
→ Yêu cầu/dữ liệu động của lượt hiện tại
```

Ý tưởng là các request lặp lại có thể chia sẻ cùng một tiền tố dài hơn. Đây là gợi ý triển khai, không phải thứ tự bắt buộc cho mọi API. Hãy tránh đưa timestamp, dữ liệu ngẫu nhiên hoặc nội dung thay đổi thường xuyên vào đầu prompt nếu không cần thiết; đồng thời đừng làm thay đổi thứ tự tool hay format một cách tùy tiện nếu muốn giữ tiền tố giống nhau.

### 4.3 Cache hit/miss, cách kiểm tra và giới hạn của tối ưu

- **Cache hit:** hệ thống tìm được tiền tố phù hợp và có thể tái sử dụng trạng thái đã tính.
- **Cache miss:** request không tìm được tiền tố cache phù hợp; hệ thống phải xử lý phần đó như yêu cầu mới.
- Cache có thể giảm xử lý lặp lại, chi phí input hoặc độ trễ; mức lợi ích phụ thuộc model, nền tảng, kích thước tiền tố, thời gian sống và cách gửi request.
- Cache **không** làm nội dung biến mất khỏi context window. Anthropic tính cả cache-read và cache-creation input vào context window.
- Một request đang dùng session dài không tự động bảo đảm có cache hit. Nên đo usage/cache metrics và kiểm tra điều kiện của nền tảng thay vì suy luận từ việc prompt “trông giống nhau”.

OpenAI và Anthropic có cơ chế khác nhau. OpenAI mô tả cache reuse tự động trên model hỗ trợ khi prefix đủ điều kiện khớp; có thể kiểm tra `usage.input_tokens_details.cached_tokens`. Anthropic hỗ trợ automatic caching và breakpoint tường minh qua `cache_control`, tùy API/model; usage có thể phân biệt `cache_read_input_tokens` và `cache_creation_input_tokens`. Tên trường và điều kiện có thể thay đổi; hãy đối chiếu tài liệu tương ứng trước khi dùng. [OpenAI: Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching), [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

## 5. Giữ context hữu ích trong phiên dài: pruning, compaction và sub-agent

Context Assembly không chỉ diễn ra một lần ở đầu tác vụ. Mỗi tool call và kết quả mới có thể làm context dài thêm; các kỹ thuật dưới đây giúp hạn chế Context Rot và giảm nguy cơ Context Overflow. Chọn kỹ thuật theo loại dữ liệu cần giữ, không chỉ theo số token.

### 5.1 Pruning — cắt tỉa output

Tool output thường có nhiều nội dung hơn agent cần giữ. Có thể chỉ giữ:

- phần kết quả liên quan trực tiếp đến câu hỏi;
- thông báo lỗi và đoạn stack trace cần chẩn đoán;
- đường dẫn file, số dòng hoặc lệnh đã chạy để truy nguyên;
- bản tóm tắt ngắn nếu toàn bộ output không cần cho bước kế tiếp.

Không nên cắt bỏ bằng chứng quan trọng một cách mù quáng. Với log lỗi, chẳng hạn, chỉ giữ vài dòng đầu có thể bỏ sót lỗi thực sự ở cuối; cần giữ phần có ích cho chẩn đoán và khả năng tra lại nguồn.

### 5.2 Compaction — tóm tắt lịch sử cũ

Compaction thay các lượt cũ bằng một bản tóm tắt để tiếp tục trong giới hạn context. Tùy cách triển khai, một số lượt gần đây có thể được giữ nguyên. Anthropic mô tả compaction theo nhiều cách, gồm compact theo yêu cầu, theo ngưỡng token hoặc do ứng dụng tự tóm tắt; không phải harness nào cũng có cùng cơ chế. [Anthropic: Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction)

Với Claude Code, `/compact` là cách yêu cầu compact cuộc trò chuyện. Đây là tính năng riêng của sản phẩm, không phải lệnh chung của mọi agent. Xem thêm [Claude Code: Context window](https://code.claude.com/docs/en/context-window).

Một bản tóm tắt hữu ích nên giữ:

```text
Mục tiêu:
Quyết định đã thống nhất:
Ràng buộc/hướng dẫn quan trọng:
Trạng thái hiện tại và file liên quan:
Lệnh/test đã chạy và kết quả:
Vấn đề còn mở hoặc điều chưa xác nhận:
Bước tiếp theo:
```

Compaction có thể làm mất chi tiết nếu tóm tắt quá mạnh. Nếu cần, giữ đường dẫn, định danh, thông báo lỗi nguyên văn hoặc kết quả kiểm chứng để tra lại sau.

### 5.3 Sub-agent — tách công việc nặng khỏi context chính

Sub-agent có context window riêng để xử lý tác vụ phụ như tìm kiếm repository hoặc đọc log dài; agent chính nhận lại kết luận ngắn thay vì toàn bộ dữ liệu thô. Đây là cách **cô lập context**, không phải cách làm cho việc đọc/tra cứu miễn phí: sub-agent vẫn dùng tài nguyên và có thể có giới hạn/quyền tool riêng.

Một yêu cầu giao việc tốt nêu rõ mục tiêu, phạm vi, bằng chứng cần trả về và định dạng kết quả. Ví dụ:

```text
Tìm nguyên nhân test của module X thất bại.
Chỉ đọc các file và log liên quan đến module X.
Trả về: nguyên nhân có bằng chứng (file/dòng hoặc log),
những giả thuyết đã loại trừ và các bước kiểm tra tiếp theo.
Không sửa file.
```

Tài liệu Claude Code mô tả sub-agent như một trợ lý chuyên biệt có context riêng, phù hợp khi kết quả tìm kiếm/log sẽ làm ngập cuộc hội thoại chính. Cách cài đặt và quyền hạn phụ thuộc harness. [Claude Code: Subagents](https://code.claude.com/docs/en/sub-agents)

### 5.4 Chọn đúng kỹ thuật

| Tình huống | Kỹ thuật phù hợp |
| --- | --- |
| Một output lớn chỉ chứa ít dòng cần thiết | Pruning hoặc tóm tắt output, vẫn giữ phần lỗi/evidence cần thiết. |
| Lịch sử phiên dài nhưng cùng một tác vụ tiếp tục | Compaction, giữ mục tiêu, quyết định, trạng thái và bước tiếp theo. |
| Tác vụ phụ cần đọc nhiều file/log nhưng agent chính không cần toàn bộ nội dung | Sub-agent, trả về kết luận có căn cứ. |
| Thông tin là quy ước ổn định cho nhiều tác vụ | Đưa vào project instructions đúng phạm vi, không lặp lại trong từng prompt. |
| Nhiều request lặp lại cùng phần đầu prompt | Thiết kế và đo prompt caching; caching không thay thế việc chọn lọc context. |

**Ví dụ thực tế**

1. Nếu chạy test sinh hàng trăm dòng output, giữ tên test thất bại, thông báo assertion, đoạn stack trace liên quan và lệnh đã chạy; bỏ các dòng thành công lặp lại nhưng vẫn giữ đủ thông tin để kiểm chứng.
2. Nếu agent khảo sát nhiều module rồi tiếp tục sửa một module, giao việc tìm kiếm rộng cho sub-agent và yêu cầu kết luận kèm file/vị trí. Khi phiên chính dài, compact mục tiêu, quyết định, trạng thái test và bước tiếp theo thay vì giữ nguyên toàn bộ log. Cách dùng compaction và sub-agent tùy sản phẩm. [Anthropic: Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction), [Claude Code: Subagents](https://code.claude.com/docs/en/sub-agents)

## 6. Quy trình áp dụng trong một tác vụ coding

Ví dụ: agent được yêu cầu sửa một lỗi trong module thanh toán.

Trước khi gửi request, có thể lập bảng chọn context:

| Đưa vào context hiện tại | Chưa cần đưa vào |
| --- | --- |
| Yêu cầu và điều kiện để xem là đã sửa đúng. | Toàn bộ repository hoặc file không liên quan đến module. |
| Project rules áp dụng cho repo/module này. | Toàn bộ log khi chỉ một đoạn báo lỗi cần thiết. |
| Hàm liên quan, caller cần thiết và test thất bại tương ứng. | Lịch sử cũ đã được thay bằng kết luận có thể kiểm chứng. |
| Lỗi và kết quả test có liên quan; đường dẫn/vị trí để tra cứu lại. | Tool output lặp lại hoặc dữ liệu không ảnh hưởng đến quyết định. |

Sau đó làm theo chu trình:

1. **Xác định mục tiêu và ràng buộc:** lỗi nào cần sửa, hành vi nào không được thay đổi, test nào cần chạy.
2. **Nạp instructions đúng phạm vi:** quy tắc chung của repo và quy tắc trong module thanh toán; tránh đưa rules không liên quan vào mọi request.
3. **Tìm bằng chứng có mục tiêu:** xác định implementation, caller và test liên quan; đọc đoạn cần thiết thay vì toàn repo.
4. **Lắp request:** kết hợp hướng dẫn, bằng chứng đã chọn và yêu cầu hiện tại; dành ngân sách cho câu trả lời và tool calls dự kiến.
5. **Thực hiện và kiểm chứng:** chạy test phù hợp, giữ lỗi/kết quả cần thiết để quyết định bước tiếp theo.
6. **Quản lý context qua các lượt:** prune output dư; compact lịch sử nếu phiên dài; giao phần khảo sát rộng cho sub-agent nếu kết quả ngắn gọn là đủ.
7. **Chỉ tối ưu cache khi có phần lặp:** giữ prefix ổn định nếu API hỗ trợ, rồi kiểm tra cache usage và lợi ích thực tế.
8. **Review kết quả:** instructions và cache không chứng minh code đúng; vẫn cần kiểm tra diff, test và review.

Ví dụ bố cục request có thể hình dung như sau; nội dung và thứ tự thực tế phụ thuộc API:

```text
[Project instructions phù hợp]
[Mục tiêu + điều kiện chấp nhận]
[Đoạn code/test/error liên quan, kèm nguồn]
[Yêu cầu cho bước tiếp theo]
```

Nếu nhiều request liên tiếp dùng cùng instructions, tool definitions và tài liệu nền, các phần ổn định đó có thể tạo prefix chung; câu hỏi hoặc dữ liệu của lượt hiện tại nên được xem là phần biến đổi. Không cần tối ưu cache cho tác vụ đơn lẻ nếu chi phí thiết kế/đo lường lớn hơn lợi ích dự kiến.

**Ví dụ thứ hai: hỏi nhiều câu trên cùng tài liệu kỹ thuật**

Giữ tài liệu nền và hướng dẫn định dạng ở phần ổn định; thay câu hỏi cụ thể ở cuối mỗi request. Nếu dùng Claude API, chọn automatic caching hoặc breakpoint phù hợp; nếu dùng OpenAI API, caching tự động trên model hỗ trợ. Sau đó kiểm tra cache-read/cached-token metrics để xác nhận có tái sử dụng. Điều kiện và thời hạn khác nhau giữa các API, nên không coi cách cấu hình của một provider là cú pháp dùng chung. [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [OpenAI: Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)

<a id="faq"></a>
## 7. Câu hỏi thường gặp (Q & A)

### Context window có phải là bộ nhớ dài hạn của agent không?

Không. Đây là working memory của một lần xử lý/phiên theo cách sản phẩm quản lý. Hướng dẫn hoặc memory có thể được nạp lại từ file hay cơ chế riêng, nhưng không đồng nghĩa toàn bộ cuộc trò chuyện luôn nằm trong context.

### Context Rot khác Context Overflow như thế nào?

Context Rot là suy giảm chất lượng khi context dài hoặc nhiều nhiễu khiến thông tin liên quan khó được sử dụng chính xác. Context Overflow là giới hạn dung lượng: input cộng output dự kiến chạm hoặc vượt mức model hỗ trợ. Rot cần tuyển chọn thông tin; Overflow cần kiểm soát tổng dung lượng.

**Ví dụ phân biệt:** nếu model vẫn trả lời nhưng bỏ sót yêu cầu quan trọng bị chôn trong lịch sử dài, hãy xem xét Context Rot và lọc/ưu tiên lại context. Nếu request không vừa giới hạn hoặc không còn chỗ cho output, đó là vấn đề Overflow; giảm input hoặc output dự kiến.

### Có phải nên đưa càng nhiều file vào context càng tốt?

Không. Chỉ thêm dữ liệu có ích cho tác vụ; tìm kiếm và đọc có mục tiêu thường tốt hơn đọc tràn lan. Context lớn không tự động tăng chất lượng và có thể làm giảm khả năng tập trung vào chi tiết quan trọng.

### Có nên dành một tỷ lệ token cố định cho rules, file code và lịch sử?

Không có tỷ lệ phổ quát trong các nguồn của slide. Theo dõi tác vụ thực tế, giới hạn model và output dự kiến rồi điều chỉnh theo đo lường.

### Prompt caching có làm context nhỏ hơn không?

Không. Caching có thể tái sử dụng tính toán cho tiền tố lặp lại và có thể giảm chi phí/độ trễ, nhưng prompt vẫn là nội dung request. Cache không thay pruning hay compaction.

### Prefix, cache state, breakpoint và suffix liên hệ với nhau ra sao?

Prefix là phần đầu có thể lặp lại; cache state là trạng thái tính toán được giữ để tái sử dụng; breakpoint là ranh giới cache mà API có thể chọn tự động hoặc cho phép đặt tường minh; suffix là phần mới vẫn cần xử lý. Không phải API nào cũng cung cấp cùng một cách đặt breakpoint.

### Vì sao thay đổi phần đầu prompt có thể làm cache miss?

Cache thường cần một prefix được render giống nhau. Khi có khác biệt, đoạn sau vị trí đó không còn thuộc cùng prefix. Phần trước điểm khác biệt có thể vẫn tái sử dụng được nếu đáp ứng điều kiện của nhà cung cấp.

### Cache của OpenAI và Anthropic có giống nhau không?

Không nên giả định như vậy. Nguyên tắc prefix ổn định có thể dùng để tư duy, nhưng cách bật cache, breakpoint, thời hạn, điều kiện và metrics là riêng theo sản phẩm/API/model.

### Tài liệu OpenAI API có mô tả chính xác những gì giao diện ChatGPT gửi vào model không?

Không nhất thiết. Tài liệu API giải thích cách ứng dụng sử dụng API; giao diện ChatGPT có thể tự quản lý prompt, lịch sử và công cụ. Không nên khẳng định cấu trúc nội bộ của giao diện dựa trên ví dụ API.

### `AGENTS.md`, `CLAUDE.md` và Copilot instructions có thể thay thế lẫn nhau không?

Không mặc định. Mỗi harness có quy tắc khám phá và phạm vi hỗ trợ riêng. Kiểm tra tài liệu của harness cụ thể; nếu nhiều định dạng cùng tồn tại, xác minh file nào thực sự được nạp.

### Instructions có bắt buộc agent tuân theo không?

Không. Chúng hướng dẫn mô hình; cần kiểm tra việc áp dụng và dùng test, review hoặc cơ chế quyền hạn phù hợp để kiểm chứng/hạn chế hành vi.

### Khi nào nên compact? Có phải chờ tới 70–80% context window?

Không có ngưỡng phần trăm chung trong tài liệu slide. Cân nhắc compact khi context còn ít chỗ cho các bước tiếp theo hoặc lịch sử cũ không còn cần ở dạng nguyên văn; nếu API có usage/threshold, dùng số đo và cấu hình của chính hệ thống.

### Compact có làm mất thông tin không?

Có thể, vì lịch sử được thay bằng tóm tắt. Hãy giữ mục tiêu, quyết định, ràng buộc, trạng thái, kết quả kiểm thử và điều chưa giải quyết; lưu nguyên văn các chi tiết cần thiết để truy nguyên.

### Sub-agent có giảm tổng lượng công việc hoặc chi phí về không?

Không nhất thiết. Nó chủ yếu ngăn dữ liệu phụ làm phình context chính và có thể chuyên biệt hóa công việc. Sub-agent vẫn tiêu thụ tài nguyên; chi phí/latency tổng thể cần được đo.

## 8. Nguồn tham khảo và đọc thêm

Các liên kết dưới đây gồm nguồn được dùng cho slide và tài liệu mở rộng để tìm hiểu cách áp dụng. Khi nguồn mô tả một API hoặc sản phẩm cụ thể, chỉ áp dụng kết luận đó cho phạm vi được tài liệu nêu. Hành vi có thể thay đổi theo model, client và phiên bản.

**Ví dụ chọn nguồn khi thực hành**

1. Muốn hiểu dữ liệu nào được gửi lại qua nhiều lượt hoặc cách tool call tiếp tục, đọc tài liệu context window/conversation state và function calling của đúng API.
2. Muốn bật cache hoặc chẩn đoán cache hit, đọc tài liệu Prompt Caching của provider đang dùng; không lấy tên trường metrics hay breakpoint của provider này áp sang provider khác.

### Context assembly, context window và token

- [Anthropic — Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Claude Code — Context window](https://code.claude.com/docs/en/context-window)
- [OpenAI — Conversation state](https://developers.openai.com/api/docs/guides/conversation-state)
- [OpenAI — Function calling](https://developers.openai.com/api/docs/guides/function-calling)

### Project instructions và phạm vi quy tắc

- [Claude Code — Project memory](https://code.claude.com/docs/en/memory)
- [OpenAI Codex — AGENTS.md](https://developers.openai.com/codex/guides/agents-md)
- [GitHub Copilot — Repository custom instructions](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot)
- [VS Code — Custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

### Prompt caching và cache metrics

- [OpenAI — Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Anthropic — Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

### Compaction và sub-agent

- [Anthropic — Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction)
- [Claude Code — Subagents](https://code.claude.com/docs/en/sub-agents)

