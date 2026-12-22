Phần 1: Repo Indexing & Retrieval (Lập chỉ mục & Truy xuất mã nguồn)
Bài toán cốt lõi: Làm sao tìm ra đúng 5–10 file liên quan trong một codebase hàng nghìn file mà không tốn quá nhiều thời gian hay token?

Trường phái 1 — Structural Indexing (Phân tích cấu trúc): Dùng Tree-sitter để parse mã nguồn thành cây cú pháp (AST), trích xuất chữ ký hàm/class và xây dựng đồ thị phụ thuộc (dependency graph). Sau đó áp dụng thuật toán xếp hạng như PageRank để tạo bản đồ tổng quan (Repo Map).

Trường phái 2 — Semantic & Incremental Indexing: Cắt code theo khối cú pháp (AST-aware chunking) thay vì cắt theo số dòng, nhúng thành vector embedding. Kết hợp Merkle Tree để phát hiện nhanh file thay đổi và chỉ re-index phần mới sửa.

Trường phái 3 — Agentic Search (Không cần index trước): Trao cho agent các công cụ dòng lệnh (ripgrep, glob, đọc theo dải dòng) và LSP (Language Server Protocol) để tự truy vết định nghĩa và tham chiếu giống lập trình viên.

Gợi ý đọc sâu: aider/repomap.py (Aider), core/indexing/ (Continue.dev), và bài blog "Securely indexing large codebases" của Cursor.

Phần 2: Context Assembly & Prompt Caching (Lắp ráp ngữ cảnh & Tối ưu chi phí)
Bài toán cốt lõi: Khi đã có dữ liệu, sắp xếp chúng vào context window như thế nào để LLM chú ý đúng chỗ, tuân thủ quy ước dự án và tối ưu chi phí/độ trễ?

Phân bổ ngân sách Token (Token Budgeting): Chia tỷ lệ rõ ràng giữa System Prompt, Project Rules, Repo Map, nội dung file đang sửa và lịch sử hội thoại.

Project Memory & Rules phân cấp: Cơ chế tự động phát hiện và nạp các file quy ước (CLAUDE.md, AGENTS.md, .cursor/rules) theo đường dẫn thư mục — chỉ nạp rule của module nào khi agent thực sự đụng vào module đó.

Tối ưu Prompt Caching: Sắp xếp cấu trúc prompt theo thứ tự từ ít thay đổi nhất đến hay thay đổi nhất (System prompt → Tools → Repo Map/Rules → Hội thoại). Nếu chèn dữ liệu động vào đầu prompt, cache sẽ bị phá vỡ (cache miss) khiến chi phí và độ trễ tăng vọt.

Gợi ý đọc sâu: Tài liệu về Prompt Caching của Anthropic/OpenAI và cách cline (src/core/context/) quản lý prompt assembly.

Phần 3: Dynamic Context Management & Compaction (Quản lý động & Nén hội thoại)
Bài toán cốt lõi: Khi agent chạy qua hàng chục bước (tool call, đọc log lỗi, chạy test), context sẽ phình to và gây hiện tượng Context Rot (mô hình mất tập trung, quên mục tiêu ban đầu). Làm sao dọn dẹp mà không mất thông tin quan trọng?

Output Pruning (Cắt tỉa kết quả tool): Tự động rút gọn stdout/stderr quá dài từ terminal (chỉ giữ phần đầu và stack trace ở cuối) và loại bỏ nội dung các file cũ không còn liên quan đến bước hiện tại.

Context Compaction (Nén lịch sử): Các chiến lược xử lý khi hội thoại chạm 70–80% giới hạn context window — bao gồm Sliding Window, LLM Summarization (tóm tắt các bước cũ thành bản ghi trạng thái) và Amortized Forgetting.

Sub-agent Isolation (Cách ly ngữ cảnh): Tách các tác vụ tốn nhiều token (như tìm kiếm khắp repo hoặc đọc log build lớn) sang một sub-agent riêng. Sub-agent chỉ trả về một đoạn tóm tắt ngắn gọn cho agent chính, giúp context chính luôn sạch.

Gợi ý đọc sâu: Thư mục openhands/memory/condenser/ trong OpenHands và cơ chế quản lý sub-agent/compaction trong tài liệu kỹ thuật của Claude Code.
