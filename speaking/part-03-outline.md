# Phần 3 — Dàn ý thuyết trình 4 slide

Thời lượng dự kiến: 3 phút 20 giây (200 giây)

Tài liệu đi kèm: [Bản nghiên cứu và danh mục tài liệu tham khảo](../docs/part-03-research.md). Các mã nguồn tham khảo bên dưới tương ứng với danh mục trong bản nghiên cứu. Sơ đồ là minh họa cho nội dung trình chiếu.

## Slide 1 — Context tích lũy khi agent hoạt động lâu (30 giây)

**Nội dung trên slide**

- Context overflow — input vượt quá dung lượng context cho phép.
- Context rot — model có thể khó khai thác thông tin quan trọng, ngay cả khi context chưa đầy.
- Nghiên cứu về long context cho thấy hiệu quả xử lý tác vụ có thể phụ thuộc vào độ dài, thông tin gây nhiễu và vị trí thông tin.

**Bài toán cốt lõi** — Làm sao thu gọn context trong session dài mà vẫn giữ đủ thông tin để agent hoàn thành tác vụ ban đầu?

**Minh họa** — ba thanh context tăng dần qua các vòng lặp của coding agent. Giữ mục tiêu tác vụ cùng một màu xuyên suốt các hàng. Thông tin tích lũy dùng màu trung tính, bằng chứng mới dùng màu xanh dương.

```text
                    Đọc code → Sửa code → Chạy test → Phân tích lỗi → Lặp lại

Bước đầu      [Mục tiêu][Code][Test]
Sau nhiều bước [Mục tiêu][Code][Test][Edit][Log][Code][Test]
Session dài   [Mục tiêu][Code][Test][Edit][Log][Code][Test][Log][Fix][Test] | Giới hạn
                                                ^
                                  Thông tin quan trọng bị nhiễu
```

Nguồn dưới slide: Chroma (2025) [R2], Liu và cộng sự (2023) [R3], Anthropic (2025) [R1].

**Lời thoại gợi ý**

Khi coding agent đọc code, chỉnh sửa, chạy test rồi phân tích lỗi, mỗi lượt lại bổ sung dữ liệu vào context. Sau nhiều tool call, agent phải xử lý lượng thông tin lớn hơn đáng kể. Context overflow xảy ra khi vượt dung lượng cho phép. Context rot là sự suy giảm khả năng khai thác thông tin, có thể xảy ra trước khi đầy context. Các nghiên cứu của Chroma và Lost in the Middle cho thấy độ dài, thông tin gây nhiễu và vị trí của dữ liệu đều có thể ảnh hưởng đến kết quả. Vậy harness phải quản lý phần lịch sử đang tăng dần này như thế nào để vẫn hoàn thành mục tiêu ban đầu?

## Slide 2 — Pruning, Compaction & Offloading (70 giây)

**Nội dung trên slide**

- Pruning — cắt ngắn output dư thừa, loại bỏ kết quả tool đã cũ.
- Compaction — giữ mục tiêu, quyết định, tiến độ và bằng chứng mới trong một biểu diễn ngắn gọn hơn.
- Offloading — lưu bằng chứng chính xác và ghi chú tiến độ ra ngoài context.

**Minh họa** — ba hàng ngang thể hiện trạng thái trước và sau khi xử lý. Màu sắc các khối thông tin nhất quán với slide 1. Khối tài liệu biểu thị thông tin được lưu trong file.

```text
PRUNING    [Log build dài | Lỗi | Stack trace]
                 ↓
           [Lỗi | Stack trace]

COMPACTION [Mục tiêu][Các bước và kết quả cũ][Test mới]
                 ↓
           [Mục tiêu][Compact state][Test mới]

OFFLOADING [Toàn bộ log và tiến độ]
                 ↓
           [Phát hiện + đường dẫn] ───→ integration.log / progress.md
                                  ←─── Đọc lại khi cần
```

**Cần giữ** — mục tiêu, ràng buộc, quyết định, file đã sửa, lỗi chưa giải quyết và bước tiếp theo.

Nguồn dưới slide: Anthropic [R1, R7], OpenAI [R10, R16].

**Lời thoại gợi ý**

Có bốn nhóm giải pháp. Ba nhóm đầu tác động trực tiếp lên context hiện tại. Pruning cắt output quá dài hoặc bỏ kết quả tool cũ sau khi đã dùng, ví dụ giữ lỗi và stack trace của build. Compaction xử lý lịch sử dài hơn. Sliding window giữ các lượt gần đây, còn LLM summarization hoặc native compaction chuyển phần thông tin cũ sang dạng ngắn hơn. Harness cũng có thể giữ mục tiêu ban đầu và các kết quả gần đây trong khi tóm tắt phần lịch sử ở giữa. Compaction có thể bỏ sót chi tiết, nên cần giữ mục tiêu, ràng buộc, quyết định, file đã sửa và các lỗi chưa giải quyết. Offloading giữ thông tin bên ngoài context, ví dụ lưu log đầy đủ và ghi chú tiến độ vào file, để agent chỉ giữ đường dẫn, kết quả quan trọng và đọc lại chi tiết khi cần. Ba kỹ thuật này có thể được áp dụng cùng nhau.

## Slide 3 — Subagent Context Isolation (35 giây)

**Nội dung trên slide**

- Context window riêng cho từng tác vụ phân tích độc lập.
- Trả phát hiện ngắn gọn và bằng chứng về agent chính.
- Đánh đổi — thêm model call, token và chi phí phối hợp.

**Minh họa** — agent chính ở phía trên, hai subagent với context riêng ở phía dưới. Mũi tên đưa nhiệm vụ xuống subagent và trả kết quả về agent chính.

```text
                 ┌─────────────────────────────┐
                 │ Main agent: mục tiêu, ràng buộc │
                 └──────────┬─────────┬────────┘
                    Giao việc ↓ ↑ Kết quả ↑ ↓ Giao việc
           ┌─────────────────┐  ┌─────────────────┐
           │ Phân tích lỗi   │  │ Review code     │
           │ Log, test       │  │ Diff, kiểm tra  │
           │ Nguyên nhân     │  │ Phát hiện       │
           └─────────────────┘  └─────────────────┘
```

Nguồn dưới slide: Claude Code subagents [R22], Codex subagents [R23], Gemini CLI subagents [R30].

**Lời thoại gợi ý**

Giải pháp thứ tư là subagent context isolation. Agent chính có thể giao một nhiệm vụ phân tích lỗi integration test cho một subagent, và giao review code cho một subagent khác. Mỗi agent có context window riêng, tự đọc file, chạy lệnh và xử lý log. Khi hoàn thành, mỗi subagent trả về phát hiện và bằng chứng ngắn gọn để agent chính ra quyết định. Nhờ vậy, lịch sử chính ít bị nhiễu bởi các thao tác trung gian và agent có thể tập trung vào tác vụ tổng thể. Đổi lại, mỗi subagent cần thêm model call, token và chi phí phối hợp.

## Slide 4 — So sánh ba coding harness qua bốn kỹ thuật (65 giây)

**Nội dung trên slide**

| Kỹ thuật | Claude Code | Codex | Gemini CLI |
| --- | --- | --- | --- |
| Pruning | Rút gọn output lớn (preview) | Giới hạn token từng tool output | Reverse token budgeting & experimental masking |
| Compaction | Text summary / `/compact` + focus | Native encrypted item + message giữ lại | Rolling summary (~70% cũ), giữ ~30% gần đây + LLM verification |
| Offloading và memory | File log, Auto Memory | Markdown notes, Memories (opt-in) | File output, Markdown memory |
| Subagent isolation | Context window riêng | Context window riêng | Context window riêng |

**Minh họa** — bảng so sánh theo bốn kỹ thuật. Ba cơ chế compaction có thể được giải thích bằng sơ đồ sau trong Q&A.

```text
Claude Code           Codex                      Gemini CLI
[Lịch sử]             [Lịch sử]                  [Lịch sử]
    ↓                     ↓                          ↓
[Bản tóm tắt]         [Encrypted checkpoint]     [Tóm tắt][Lượt gần đây]
    ↓                 + message giữ lại              ↓
[Tiếp tục]            [Tiếp tục]                 [Tiếp tục]
```

Nguồn dưới slide: Claude Code [R4, R5, R26], Codex source [R11–R14, R17], Gemini CLI [R27–R30].

**Lời thoại gợi ý**

Claude Code, Codex và Gemini CLI đều kết hợp các kỹ thuật trên. Với pruning, Claude Code lưu output lớn ra file rồi đưa preview vào context, Codex giới hạn token cho mỗi tool output, còn Gemini CLI có truncation và cấu hình masking. Khác biệt chính nằm ở cơ chế compaction. Claude Code dùng tóm tắt văn bản và hỗ trợ hướng dẫn `/compact` giữ thông tin cụ thể. Codex dùng native compaction với provider tương thích. Source hiện tại cho thấy harness thực hiện request streaming riêng có compaction trigger, nhận encrypted compaction item và mang nó sang context tiếp theo cùng một số message được giữ lại. Gemini CLI dùng LLM để tóm tắt khoảng 70% lịch sử cũ, giữ khoảng 30% gần đây và gọi LLM lần thứ hai để kiểm tra bản tóm tắt. Tỷ lệ được ước lượng theo số ký tự JSON và điều chỉnh theo ranh giới hội thoại. Có thể kích hoạt thủ công bằng `/compress`. Cả ba cũng có cơ chế memory qua các session và subagent với context riêng. Có thể kết hợp bốn kỹ thuật để giữ context đủ gọn, đồng thời bảo toàn quyết định và bằng chứng cần thiết giúp agent tiếp tục công việc.

## Lưu ý khi thuyết trình

- Tổng thời gian: 30 + 70 + 35 + 65 = 200 giây. Tập với đồng hồ và rút ngắn phần giải thích quy trình của Codex nếu cần. Chi tiết về API có thể giải đáp trong Q&A.
- Dùng cùng quy ước màu sắc cho các thanh context và khối thông tin. Ưu tiên sơ đồ chính, tiêu đề lớn và nguồn ngắn trên mỗi slide.
- Giữ các thuật ngữ kỹ thuật tiếng Anh nhất quán với slide HTML và phần thuyết trình của nhóm.


