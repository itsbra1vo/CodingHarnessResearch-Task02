# Lời thuyết trình và tài liệu tham khảo — Phần 2

**Thời lượng mục tiêu:** khoảng 3 phút

## Slide 1 — Context Assembly

Ở phần trước, chúng ta đã tìm ra các file liên quan. Giờ là lúc chọn thông tin nào cần đưa vào context. Không chỉ đoạn chat, system prompt, tool definitions, quy tắc dự án, file đã đọc và kết quả tool đều chiếm working memory.

Khi phân bổ token, có thể chia ngân sách cho system prompt và rules, repo map hoặc file đang làm việc, lịch sử hội thoại và phần output/tool calls dự kiến. Không có tỷ lệ cố định phù hợp mọi tác vụ. Khi phiên dài, dữ liệu cũ tích lũy và có thể gây nhiễu, nên giữ bằng chứng sát tác vụ và bỏ hoặc tóm tắt phần đã hết hữu ích.

**Tài liệu tham khảo:**
- [Context windows — context limits and context rot](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Explore the context window — files, rules, and tool output](https://code.claude.com/docs/en/context-window)

## Slide 2 — Project Memory & Rules

Quy tắc dự án giúp agent làm việc đúng cách, nhưng chỉ nên nạp khi liên quan. Claude Code dùng `CLAUDE.md` và rules theo đường dẫn; Codex dùng `AGENTS.md`; Copilot và VS Code hỗ trợ instruction theo repository hoặc đường dẫn, tùy harness.

Tên file và cách nạp khác nhau giữa các công cụ; hãy kiểm tra hướng dẫn của harness đang dùng. Instructions chỉ định hướng, không bảo đảm tuân thủ, nên vẫn cần kiểm tra thay đổi, chạy test và review.

**Tài liệu tham khảo:**
- [How Claude remembers your project](https://code.claude.com/docs/en/memory)
- [Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md)
- [Adding repository custom instructions for GitHub Copilot](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot)
- [Use custom instructions in VS Code](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

## Slide 3 — Prompt Caching

Prompt caching cho phép một số nền tảng tái sử dụng tính toán khi phần đầu request mới khớp request trước. Có thể đặt phần ổn định trước — instructions, tools, repo context — rồi đến lịch sử và dữ liệu động.

Nếu prefix khác, phần sau đó có thể không được tái sử dụng. Cơ chế tùy nhà cung cấp. Cache có thể giảm xử lý lặp, chi phí hoặc độ trễ, nhưng không làm context nhỏ đi; hãy kiểm tra bằng số liệu thực tế.

**Tài liệu tham khảo:**
- [Prompt caching — matching prefixes](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Prompt caching — automatic and explicit breakpoints](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

## Slide 4 — Quản lý phiên dài

Với phiên dài, hãy cắt output dư, compact lượt cũ thành bản tóm tắt, hoặc giao việc tìm kiếm/log lớn cho sub-agent để nhận kết luận có bằng chứng.

Khi compact, giữ mục tiêu, quyết định, ràng buộc và trạng thái. Hãy hỏi: đang nạp gì, phần nào tái sử dụng được, cần dọn gì? Dù instructions và caching hữu ích, tests và code review vẫn là lớp kiểm chứng.

**Tài liệu tham khảo:**
- [Compaction overview](https://platform.claude.com/docs/en/build-with-claude/compaction)
- [Explore the context window — /compact](https://code.claude.com/docs/en/context-window)
- [Create custom subagents](https://code.claude.com/docs/en/sub-agents)
