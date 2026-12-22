# Tài liệu nền — Phần 2: Context Assembly & Prompt Caching

Tài liệu này diễn giải các khái niệm trong [slide phần 2](../presentation/Phan-2-Context-Assembly-Prompt-Caching.html) theo thứ tự từ nền tảng đến cách áp dụng. Mục tiêu là giúp người nghe hiểu thuật ngữ, theo dõi lập luận trong buổi thuyết trình và chuẩn bị trả lời câu hỏi.

Các ví dụ về Claude Code, Codex, GitHub Copilot và VS Code minh họa những cách triển khai cụ thể. Chúng không có nghĩa mọi coding harness đều dùng cùng định dạng, thứ tự nạp hay cơ chế cache. Hãy xem tài liệu của sản phẩm đang sử dụng để xác nhận hành vi hiện hành.

## Lộ trình đọc

1. Nắm mô hình **context window** và vòng lặp làm việc của agent.
2. Tìm hiểu cách **lắp ráp context** và chọn thông tin liên quan.
3. Tìm hiểu **project instructions** và cách giới hạn chúng theo phạm vi.
4. Phân biệt **prompt caching** với việc giảm kích thước context.
5. Học cách giữ phiên dài gọn bằng **pruning**, **compaction** và **sub-agent**.
6. Dùng phần [câu hỏi thường gặp](#faq) để ôn tập trước Q&A.

## 1. Nền tảng: agent nhìn thấy gì?

### 1.1 Coding harness là gì?

Trong phạm vi bài thuyết trình, có thể hình dung coding harness là lớp điều phối xung quanh mô hình: nó chọn hướng dẫn và dữ liệu từ repository, gửi request đến mô hình, thực thi hoặc chuyển tiếp tool call, rồi đưa kết quả trở lại phiên làm việc. Harness quyết định thông tin nào được cung cấp và cách quản lý nó; bản thân mô hình không tự động đọc toàn bộ repository.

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

Trong tài liệu Anthropic, context của request gồm system prompt, message history, tool definitions và dữ liệu như kết quả tool; phần output được sinh ra cũng sử dụng giới hạn context. Số liệu và cách tính cụ thể tùy nền tảng. Context lớn hơn không tự động đem lại câu trả lời tốt hơn: khi lượng thông tin tăng, chi tiết liên quan có thể khó được sử dụng chính xác hơn, hiện tượng thường được gọi là **context rot**. [Anthropic: Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)

**Context Overflow** là cách gọi chung trong tài liệu này cho tình huống tổng input và output dự kiến chạm hoặc vượt giới hạn context của model. Đây là vấn đề dung lượng; cách hệ thống xử lý (chặn request, cắt output hay yêu cầu rút gọn) tùy nền tảng. Context Rot khác ở chỗ chất lượng sử dụng thông tin có thể giảm ngay cả khi chưa chạm giới hạn.

### 1.3 Ba khái niệm không nên nhầm lẫn

| Khái niệm | Câu hỏi trả lời | Tác dụng chính |
| --- | --- | --- |
| Context assembly | Request này cần chứa thông tin nào? | Chọn và sắp xếp dữ liệu phù hợp cho tác vụ. |
| Prompt caching | Phần prompt nào được phép tái sử dụng khi gửi lại? | Có thể giảm xử lý lặp lại, chi phí input hoặc độ trễ theo cơ chế của nhà cung cấp. |
| Compaction | Khi phiên dài, nên thay phần lịch sử nào bằng bản tóm tắt? | Giữ phiên làm việc trong giới hạn mà vẫn bảo toàn trạng thái hữu ích. |

**Prompt caching không phải compaction:** cache có thể tái sử dụng tính toán cho tiền tố lặp lại, nhưng nội dung vẫn thuộc request/context. Compaction mới là thao tác thay một phần lịch sử bằng bản tóm tắt.

## 2. Context assembly: chọn đúng thông tin

### 2.1 Những thành phần có thể chiếm context

Tùy harness và nền tảng, request có thể gồm:

- system/developer instructions và project rules;
- định nghĩa tool mà mô hình có thể gọi;
- yêu cầu hiện tại và lịch sử hội thoại;
- file, đoạn mã, kết quả tìm kiếm hoặc tài liệu được đọc;
- stdout, stderr, kết quả test và phản hồi từ tool;
- phần output mô hình tạo ra, nếu được đưa vào các lượt sau.

Vì vậy, “đã đọc một file” không chỉ là một hành động bên ngoài cuộc hội thoại: nội dung file có thể được thêm vào ngữ cảnh mà mô hình xử lý. Trong ví dụ minh họa của Claude Code, file đọc, rules, tool output và các phần khởi tạo phiên đều đóng góp vào tổng context. [Claude Code: Context window](https://code.claude.com/docs/en/context-window)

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
- dành chỗ cho output và các bước tool dự kiến;
- ưu tiên bằng chứng trực tiếp liên quan đến yêu cầu;
- theo dõi usage/token và điều chỉnh bằng kết quả đo;
- tóm tắt hoặc loại bỏ dữ liệu cũ khi giá trị của nó thấp hơn chi phí giữ lại.

Tài liệu slide không quy định một ngưỡng cố định như 70–80% để bắt đầu dọn context. Ngưỡng phù hợp phụ thuộc vào giới hạn, độ dài output dự kiến và khả năng compact của hệ thống.

## 3. Project instructions: đưa đúng quy tắc vào đúng phạm vi

### 3.1 Instructions, memory và source code có vai trò khác nhau

- **Instructions/rules** nêu cách agent nên làm việc: lệnh test, quy ước, ràng buộc hoặc cấu trúc dự án.
- **Project/auto memory** lưu hiểu biết hoặc bài học có thể cần dùng lại. Trong Claude Code, file `CLAUDE.md` là hướng dẫn do người dùng viết; auto memory là ghi chú mà Claude tích lũy. Chúng được đưa vào context, không phải cấu hình bắt buộc ở cấp hệ điều hành. [Claude Code: Project memory](https://code.claude.com/docs/en/memory)
- **Source code và dữ liệu tác vụ** là bằng chứng cụ thể mà agent cần đọc để làm công việc hiện tại.

Quy tắc nên ngắn, cụ thể và đặt gần phạm vi áp dụng. Hướng dẫn cho một module không nhất thiết cần được nạp khi đang sửa module khác.

### 3.2 Các công cụ không nhất thiết dùng cùng quy ước

| Công cụ | Cơ chế được tài liệu hóa | Lưu ý |
| --- | --- | --- |
| Claude Code | `CLAUDE.md`; hỗ trợ `AGENTS.md`; `.claude/rules/` có thể dùng quy tắc theo đường dẫn. | Có các scope khác nhau và cơ chế auto memory riêng. |
| OpenAI Codex | Chuỗi `AGENTS.md` từ phạm vi global đến thư mục làm việc; hướng dẫn gần hơn được nối sau hướng dẫn ở root. | `AGENTS.override.md` có thể thay thế file thường tại cùng cấp; cách khám phá còn phụ thuộc cấu hình. |
| GitHub Copilot | `.github/copilot-instructions.md` cho repository; `.github/instructions/*.instructions.md` cho đường dẫn; agent có thể dùng `AGENTS.md`. | Mức hỗ trợ phụ thuộc tính năng và client đang sử dụng. |
| VS Code | Có custom instructions; harness được chọn quyết định file hướng dẫn nào được đọc. | VS Code là môi trường; không nên mặc định mọi harness trong đó xử lý instruction giống nhau. |

Nguồn chi tiết: [Codex: AGENTS.md](https://developers.openai.com/codex/guides/agents-md), [GitHub Copilot: Repository instructions](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot) và [VS Code: Custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions).

### 3.3 Instructions định hướng, không bảo đảm tuân thủ

Instructions giúp mô hình có thêm hướng dẫn nhưng không phải cơ chế kiểm soát tuyệt đối. Một instruction file được phát hiện không chứng minh rằng mọi yêu cầu trong đó đã được làm theo. Cần kiểm tra nội dung được nạp, xem thay đổi thực tế và chạy test/code review phù hợp. Khi cần chặn hành động một cách đáng tin cậy, hãy dùng cơ chế kiểm soát hoặc quyền hạn của công cụ, không chỉ dựa vào câu chữ trong prompt.

## 4. Prompt caching: tái sử dụng tiền tố

### 4.1 Cache giữ lại điều gì?

Khi mô hình xử lý token, nó tính toán trạng thái trung gian (thường gọi là **KV state**). Prompt caching cho phép nền tảng tái sử dụng một phần trạng thái này khi request sau lặp lại cùng một tiền tố phù hợp. Cache lưu trạng thái tính toán chứ không đơn giản là lưu một đoạn văn bản để thay thế cho context.

Theo tài liệu OpenAI, cache reuse yêu cầu phần rendered prefix khớp hoàn toàn; nếu nội dung thay đổi ở một điểm, phần sau điểm khác biệt đó không còn khớp với tiền tố cũ. Phần tiền tố trước vị trí khác biệt vẫn có thể được tái sử dụng nếu thỏa điều kiện của nền tảng. [OpenAI: Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)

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

### 4.3 Cache hit/miss và giới hạn của tối ưu

- **Cache hit:** hệ thống tìm được tiền tố phù hợp và có thể tái sử dụng trạng thái đã tính.
- **Cache miss:** request không tìm được tiền tố cache phù hợp; hệ thống phải xử lý phần đó như yêu cầu mới.
- Cache có thể giảm xử lý lặp lại, chi phí input hoặc độ trễ; mức lợi ích phụ thuộc model, nền tảng, kích thước tiền tố, thời gian sống và cách gửi request.
- Cache **không** làm nội dung biến mất khỏi context window. Anthropic tính cả cache-read và cache-creation input vào context window.
- Một request đang dùng session dài không tự động bảo đảm có cache hit. Nên đo usage/cache metrics và kiểm tra điều kiện của nền tảng thay vì suy luận từ việc prompt “trông giống nhau”.

OpenAI và Anthropic có cơ chế khác nhau. OpenAI mô tả cache reuse theo tiền tố khớp; Anthropic hỗ trợ automatic caching hoặc explicit cache breakpoints qua `cache_control`, với khả năng và thời hạn phụ thuộc API/model/platform. Xem [OpenAI Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) và [Anthropic Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) trước khi áp dụng chi tiết cụ thể.

## 5. Phiên dài: pruning, compaction và sub-agent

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

## 6. Quy trình áp dụng trong một tác vụ coding

Ví dụ: agent được yêu cầu sửa một lỗi trong module thanh toán.

1. **Xác định mục tiêu và ràng buộc:** lỗi nào cần sửa, hành vi nào không được thay đổi, test nào cần chạy.
2. **Nạp instructions phù hợp:** quy tắc chung của repo và quy tắc trong module thanh toán; không tải rules không liên quan.
3. **Tìm bằng chứng tối thiểu:** tìm implementation, caller, test liên quan và đọc đúng đoạn cần thiết thay vì toàn repo.
4. **Lắp request:** đưa chỉ dẫn, bằng chứng đã chọn và yêu cầu hiện tại vào context; giữ output budget cần thiết cho câu trả lời/tool tiếp theo.
5. **Thực hiện và kiểm chứng:** chạy test phù hợp, giữ lỗi và kết quả có liên quan.
6. **Quản lý phiên:** cắt output dư; nếu phiên dài, compact trạng thái; nếu cần khảo sát rộng, giao sub-agent và yêu cầu tóm tắt có nguồn.
7. **Tối ưu cache khi có lặp lại:** giữ phần đầu ổn định nếu API hỗ trợ, rồi đo cache usage/latency/cost.
8. **Review kết quả:** instruction và cache không chứng minh code đúng; kiểm tra diff, test và review vẫn cần thiết.

<a id="faq"></a>
## 7. Câu hỏi thường gặp (Q & A)

### Context window có phải là bộ nhớ dài hạn của agent không?

Không. Đây là working memory của một lần xử lý/phiên theo cách sản phẩm quản lý. Hướng dẫn hoặc memory có thể được nạp lại từ file hay cơ chế riêng, nhưng không đồng nghĩa toàn bộ cuộc trò chuyện luôn nằm trong context.

### Context Rot khác Context Overflow như thế nào?

Context Rot là suy giảm chất lượng khi context dài hoặc nhiều nhiễu khiến thông tin liên quan khó được sử dụng chính xác. Context Overflow là giới hạn dung lượng: input cộng output dự kiến chạm hoặc vượt mức model hỗ trợ. Rot cần tuyển chọn thông tin; Overflow cần kiểm soát tổng dung lượng.

### Có phải nên đưa càng nhiều file vào context càng tốt?

Không. Chỉ thêm dữ liệu có ích cho tác vụ; tìm kiếm và đọc có mục tiêu thường tốt hơn đọc tràn lan. Context lớn không tự động tăng chất lượng và có thể làm giảm khả năng tập trung vào chi tiết quan trọng.

### Có nên dành một tỷ lệ token cố định cho rules, file code và lịch sử?

Không có tỷ lệ phổ quát trong các nguồn của slide. Theo dõi tác vụ thực tế, giới hạn model và output dự kiến rồi điều chỉnh theo đo lường.

### Prompt caching có làm context nhỏ hơn không?

Không. Caching có thể tái sử dụng tính toán cho tiền tố lặp lại và có thể giảm chi phí/độ trễ, nhưng prompt vẫn là nội dung request. Cache không thay pruning hay compaction.

### Vì sao thay đổi phần đầu prompt có thể làm cache miss?

Cache thường cần một prefix được render giống nhau. Khi có khác biệt, đoạn sau vị trí đó không còn thuộc cùng prefix. Phần trước điểm khác biệt có thể vẫn tái sử dụng được nếu đáp ứng điều kiện của nhà cung cấp.

### Cache của OpenAI và Anthropic có giống nhau không?

Không nên giả định như vậy. Nguyên tắc prefix ổn định có thể dùng để tư duy, nhưng cách bật cache, breakpoint, thời hạn, điều kiện và metrics là riêng theo sản phẩm/API/model.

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

## 8. Tài liệu tham khảo trong slide

Các liên kết dưới đây là tài liệu gốc dùng để xây dựng nội dung phần 2. Hành vi sản phẩm có thể thay đổi theo model, client và phiên bản; khi triển khai, hãy đối chiếu tài liệu mới nhất.

### Context và context window

- [Anthropic — Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Claude Code — Context window](https://code.claude.com/docs/en/context-window)

### Project instructions và memory

- [Claude Code — Project memory](https://code.claude.com/docs/en/memory)
- [OpenAI Codex — AGENTS.md](https://developers.openai.com/codex/guides/agents-md)
- [GitHub Copilot — Repository custom instructions](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot)
- [VS Code — Custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

### Prompt caching

- [OpenAI — Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Anthropic — Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

### Compaction và sub-agent

- [Anthropic — Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction)
- [Claude Code — Subagents](https://code.claude.com/docs/en/sub-agents)

