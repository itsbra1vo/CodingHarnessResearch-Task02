# Phần 1: Repo Indexing & Retrieval (Bản 3–4 phút)

> **Chủ đề lớn:** Context Management & Repo Indexing trong Coding Harness  
> **Slide HTML tương ứng:** [index.html](file:///c:/Users/Gigabyte/OneDrive/Máy%20tính/Nội%20dung%20slide%20thuyết%20trình/index.html)  
> **Thời lượng mục tiêu:** ~3 phút 40 giây – 4 phút (5 Slides)

---

## Slide 1: Bài toán cốt lõi & Tổng quan 3 trường phái (~30 giây)

* **Bài toán:** Codebase có **hàng nghìn file** — nhồi tất cả vào Context Window gây **tốn chi phí**, **độ trễ cao** và **Context Rot**.
* **Mục tiêu Phần 1:** Lọc đúng **5–10 file liên quan nhất** thật nhanh và tiết kiệm token.
* **3 trường phái triển khai chính:**
  1. **Structural Indexing — AST Repo Map** (*Aider*, *Cline*, *Cody*)
  2. **Semantic & Incremental Indexing** (*Cursor*, *Continue.dev*, *Windsurf*)
  3. **Agentic Search (Zero-indexing)** (*Claude Code*, *OpenAI Codex CLI*, *OpenCode*)

---

## Slide 2: 1. Structural Indexing — AST Repo Map (~55 giây)

* **Đại diện tiêu biểu:** **Aider** (`aider/repomap.py`), cùng **Cline / Roo Code** (`list_code_definition_names`), **Sourcegraph Cody** (Code Graph).
* **Mục đích:** Nén toàn bộ codebase thành một bản mục lục chữ ký cấu trúc vừa khít hạn mức token (thường **1.000–4.000 token**), giúp LLM nhìn thấy bức tranh kiến trúc và quan hệ phụ thuộc mà không cần nạp phần thân hàm.

### Luồng hoạt động 5 bước
1. **Tree-sitter Parsing:** Phân tích mã nguồn thành AST theo cơ chế **GLR chịu lỗi** (vẫn đọc được cả khi code đang viết dở) và lưu cache theo `mtime`.
2. **Tag Extraction:** Dùng truy vấn mẫu (**S-expression**) để trích xuất hai danh sách: nơi khai báo (`def`) và nơi gọi/import (`ref`).
3. **Dependency Graph + Trọng số kiểu IDF:** Dựng đồ thị có hướng nối `ref → def` giữa các file. Áp dụng trọng số kiểu **IDF** để giảm điểm các hàm tiện ích dùng chung đại trà (`log()`, `toString()`) và tăng điểm các định danh đặc thù hoặc xuất hiện trong prompt.
4. **Personalized PageRank (PPR):** Đặt nguồn điểm khởi tạo (**seed**) ngay tại các file đang mở trong phiên chat rồi lan truyền điểm theo chiều mũi tên phụ thuộc, xếp hạng toàn bộ symbol theo mức độ liên quan với tác vụ hiện tại.
5. **Binary Search Token Budgeting & Rendering:** Dùng tìm kiếm nhị phân (chỉ mất $\log_2 N$ lần thử) để chốt đúng con số cắt $k$ lớn nhất sao cho chuỗi Repo Map sau khi render (chỉ giữ chữ ký, lược thân hàm bằng dấu `⋮`) không vượt quá trần hạn mức token được cấp cho Repo Map.

---

## Slide 3: 2. Semantic & Incremental Indexing (~60 giây)

* **Đại diện tiêu biểu:** **Cursor**, **Continue.dev** (`core/indexing/`), cùng **Windsurf**, **Augment Code**.
* **Mục đích:** Cho phép tìm kiếm code theo **ý nghĩa tự nhiên** (không cần nhớ chính xác tên hàm hay biến) trên codebase lớn, đồng thời **cập nhật chỉ mục gần như tức thì** mỗi khi file thay đổi mà không phải tính lại từ đầu.

### Cơ chế hoạt động (2 trụ cột)
1. **Semantic Indexing (Hiểu nghĩa code):**
   * **AST-aware Chunking:** Dùng Tree-sitter cắt file theo ranh giới logic (trọn vẹn hàm hoặc class) thay vì cắt cứng theo số dòng.
   * **Vector Embedding:** Mã hóa từng chunk thành vector số học để các đoạn code cùng mục đích nằm gần nhau.
   * **Hybrid Retrieval & Reranking:** Chạy song song **Vector Search (ngữ nghĩa)** và **BM25 (từ khóa chính xác)**, sau đó dùng mô hình **Reranker** lọc lại để lấy **top 5–10 đoạn code** sát nhất.
2. **Incremental Indexing (Cập nhật tăng dần):**
   * **Merkle Tree:** Băm nội dung từ từng file lá lên thư mục cha thành một **Top Hash**. Khi đồng bộ, hệ thống chỉ đi xuống những nhánh có mã băm thay đổi để khoanh vùng đúng vài file vừa sửa.
   * **Content-addressed Caching:** Tra cứu cache theo mã băm của từng chunk để **tái sử dụng vector cũ** cho những hàm không đổi, chỉ gọi mô hình embedding cho đúng phần code mới sửa.

---

## Slide 4: 3. Agentic Search (Zero-indexing) (~55 giây)

* **Đại diện tiêu biểu:** **Claude Code**, **OpenAI Codex CLI**, cùng **OpenCode**, **Gemini CLI**.
* **Mục đích:** Loại bỏ hoàn toàn hạ tầng lập chỉ mục trước; trao công cụ tìm kiếm tốc độ cao cho agent tự suy luận và truy vết đa bước theo thời gian thực (giống thao tác của lập trình viên trên IDE), đảm bảo dữ liệu luôn **mới 100%**.

### Bộ công cụ cốt lõi
* **`glob / ls`:** Quét cây thư mục để định vị module.
* **`ripgrep (rg)`:** Tìm chính xác chuỗi, regex, thông báo lỗi ở tốc độ mili-giây.
* **`read_file` (Partial Read):** Chỉ đọc đúng dải dòng cần thiết thay vì nạp cả file dài.
* **`LSP` (Language Server Protocol):** Giao thức chuẩn hóa giúp harness (đóng vai trò **headless Language Client**) hỏi trực tiếp Language Server (`tsserver`, `Roslyn`, `Pyright`) để thực hiện `go-to-definition` (nhảy thẳng từ nơi gọi sang nơi định nghĩa hàm) và `find-references` chính xác ở mức trình biên dịch.

### Luồng hoạt động
* Chạy theo vòng lặp **ReAct (`Thinking → Action → Observation`)**: định vị bằng `glob` → tìm từ khóa bằng `rg` → đọc hé bằng `read_file` → tự kiểm chứng loại nhiễu → nhảy tiếp sang file đích bằng import hoặc `LSP go-to-definition` cho đến khi đủ ngữ cảnh.
* Khi cần lục soát diện rộng, agent chính tách **Explore Sub-agent** chạy riêng rồi chỉ nhận về bản tóm tắt cuối cùng.

---

## Slide 5: Tổng kết & Cầu nối sang Phần 2 (~35 giây)

| Trường phái | Điểm trọng tâm nổi bật | Đánh đổi (Trade-off) | Coding Harness |
| :--- | :--- | :--- | :--- |
| **① Structural (AST Map)** | Nén chữ ký vừa trần **1K–4K token** (`GLR`, `IDF`, `PPR`, Binary Search `log₂ N`, dấu `⋮`) | Yếu khi hỏi theo mô tả ngữ nghĩa mơ hồ | **Aider**, Cline, Cody |
| **② Semantic + Incr.** | Vector + BM25 + **Reranker**; sync **Merkle Tree** & **Content-addressed Cache** | Hạ tầng nặng (Embedding, Vector DB, Reranker) | **Cursor**, **Continue.dev**, Windsurf |
| **③ Agentic Search** | **Zero-indexing**, mới **100%**, **ReAct** + `LSP` chuẩn compiler, tách **Explore Sub-agent** | Tốn độ trễ nhiều lượt gọi tool | **Claude Code**, **Codex CLI**, OpenCode |

* **Thực tế thiết kế (Hybrid):** Dùng **Repo Map / Semantic** để khoanh vùng nhanh → dùng **`ripgrep` + `LSP`** để chốt chính xác 5–10 đoạn code sống trước khi sửa.
* **Chuyển sang Phần 2:** Đã có **5–10 file đúng** → *Sắp xếp thế nào để tối ưu **Token Budget**, **Project Rules** & **Prompt Caching**?*
