# Coding Harness Research Task 02

## Nội dung nghiên cứu

Tài liệu nghiên cứu ba khía cạnh trọng yếu trong thiết kế coding harness: lập chỉ mục mã nguồn, lắp ráp ngữ cảnh và nén hội thoại.

## Mục lục

1. [Repo Indexing & Retrieval](#repo-indexing)
2. [Context Assembly & Prompt Caching](#context-assembly)
3. [Dynamic Context Management & Compaction](#context-compaction)

---

<a id="repo-indexing"></a>
## 1. Repo Indexing & Retrieval (Lập chỉ mục & Truy xuất mã nguồn)

### Bài toán cốt lõi

Làm sao tìm ra đúng 5–10 file liên quan trong một codebase hàng nghìn file mà không tốn quá nhiều thời gian hoặc token?

### Các hướng tiếp cận

#### 1.1 Structural Indexing — Phân tích cấu trúc

- Dùng Tree-sitter để phân tích mã nguồn thành cây cú pháp (AST).
- Trích xuất chữ ký hàm và class.
- Xây dựng đồ thị phụ thuộc (dependency graph).
- Áp dụng thuật toán xếp hạng, ví dụ PageRank, để tạo bản đồ tổng quan của repository (Repo Map).

#### 1.2 Semantic & Incremental Indexing — Phân tích ngữ nghĩa và tăng dần

- Cắt code theo khối cú pháp (AST-aware chunking) thay vì theo số dòng.
- Nhúng các khối code thành vector embedding.
- Kết hợp Merkle Tree để phát hiện nhanh file thay đổi.
- Chỉ lập chỉ mục lại phần mã nguồn mới hoặc vừa được sửa.

#### 1.3 Agentic Search — Tìm kiếm bằng agent

- Cung cấp cho agent các công cụ dòng lệnh như ripgrep và glob.
- Cho phép agent đọc mã theo dải dòng.
- Sử dụng Language Server Protocol (LSP) để truy vết định nghĩa và tham chiếu.
- Tìm kiếm không cần lập chỉ mục trước, gần với cách làm của lập trình viên.

### Tài liệu nên đọc

- `aider/repomap.py` trong dự án Aider
- `core/indexing/` trong Continue.dev
- Bài viết **“Securely indexing large codebases”** của Cursor

---

<a id="context-assembly"></a>
## 2. Context Assembly & Prompt Caching (Lắp ráp ngữ cảnh & Tối ưu chi phí)

### Bài toán cốt lõi

Khi đã có dữ liệu liên quan, làm sao sắp xếp chúng trong context window để mô hình chú ý đúng nơi, tuân thủ quy tắc dự án và tối ưu chi phí cũng như độ trễ?

### Các nội dung cần xem xét

#### 2.1 Phân bổ ngân sách Token

Chia tỷ lệ rõ ràng giữa:

- System Prompt
- Project Rules
- Repo Map
- Nội dung file đang sửa
- Lịch sử hội thoại

#### 2.2 Project Memory & Rules phân cấp

- Tự động phát hiện và nạp các file quy tắc như `CLAUDE.md`, `AGENTS.md` hoặc `.cursor/rules`.
- Nạp quy tắc theo đường dẫn thư mục.
- Chỉ tải quy tắc của module mà agent đang thực sự làm việc.

#### 2.3 Tối ưu Prompt Caching

Sắp xếp prompt theo thứ tự ít thay đổi đến hay thay đổi:

```text
System Prompt → Tools → Repo Map / Rules → Hội thoại
```

Nếu chèn dữ liệu động vào đầu prompt:

- Cache bị phá vỡ (cache miss).
- Chi phí tăng.
- Độ trễ tăng.

### Tài liệu nên đọc

- [Tài liệu Prompt Caching của Anthropic](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [Tài liệu Prompt Caching của OpenAI](https://platform.openai.com/docs/guides/prompt-caching)
- [Cách quản lý prompt assembly trong `apps/vscode/src/core/context/` của Cline](https://github.com/cline/cline/tree/main/apps/vscode/src/core/context)

---

<a id="context-compaction"></a>
## 3. Dynamic Context Management & Compaction (Quản lý động & Nén hội thoại)

### Bài toán cốt lõi

Khi agent chạy qua hàng chục bước—gọi tool, đọc log lỗi và chạy test—context sẽ phình to, gây hiện tượng **Context Rot**. Mô hình có thể mất tập trung hoặc quên mục tiêu ban đầu.

Vấn đề cần giải quyết là làm sao dọn dẹp context mà không mất thông tin quan trọng.

### Các chiến lược

#### 3.1 Output Pruning — Cắt tỉa kết quả từ tool

- Rút gọn `stdout` và `stderr` quá dài.
- Chỉ giữ phần đầu của kết quả.
- Giữ stack trace ở cuối để hỗ trợ chẩn đoán.
- Loại bỏ nội dung file cũ không còn liên quan đến bước hiện tại.

#### 3.2 Context Compaction — Nén lịch sử hội thoại

Các chiến lược có thể dùng khi hội thoại chạm 70–80% giới hạn context window:

- **Sliding Window:** Chỉ giữ một số lượng bước gần nhất.
- **LLM Summarization:** Tóm tắt các bước cũ thành bản ghi trạng thái.
- **Amortized Forgetting:** Dần loại bỏ thông tin ít liên quan theo thời gian.

#### 3.3 Sub-agent Isolation — Cách ly ngữ cảnh

- Chuyển tác vụ tốn nhiều token sang sub-agent riêng.
- Ví dụ: tìm kiếm toàn bộ repository hoặc đọc log build lớn.
- Sub-agent chỉ trả về một đoạn tóm tắt ngắn gọn cho agent chính.
- Nhờ đó, context của agent chính luôn gọn và tập trung.

### Tài liệu nên đọc

- Thư mục `openhands/memory/condenser/` trong OpenHands
- Cơ chế quản lý sub-agent và compaction trong tài liệu kỹ thuật của Claude Code
