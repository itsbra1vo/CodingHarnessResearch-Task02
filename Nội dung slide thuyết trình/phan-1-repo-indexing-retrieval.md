# Phần 1: Repo Indexing & Retrieval — Nội dung đầy đủ & Nguồn xác thực

> **Chủ đề lớn:** Context Management & Repo Indexing trong Coding Harness  
> **Slide HTML tương ứng:** [index.html](index.html)  
> **Thời lượng mục tiêu thuyết trình:** ~3 phút 40 giây – 4 phút (5 Slides)  
> **Phạm vi tài liệu:** Diễn giải đầy đủ nội dung 5 slide Phần 1, bổ sung chi tiết kỹ thuật đã đối chiếu trực tiếp từ tài liệu chính thức, bài viết kỹ thuật và mã nguồn công khai (kiểm tra liên kết ngày 23/12/2026), cùng **bảng xác thực Coding Harness** theo từng trường phái.

---

## Mục lục

1. [Slide 1 — Bài toán cốt lõi & Tổng quan 3 trường phái](#slide-1)
2. [Slide 2 — Trường phái 1: Structural Indexing (AST Repo Map)](#slide-2)
3. [Slide 3 — Trường phái 2: Semantic & Incremental Indexing](#slide-3)
4. [Slide 4 — Trường phái 3: Agentic Search (Zero-indexing)](#slide-4)
5. [Slide 5 — Tổng kết, Kiến trúc Hybrid & Cầu nối sang Phần 2](#slide-5)
6. [Bảng xác thực Coding Harness theo trường phái](#verification-matrix)
7. [Danh mục tài liệu tham khảo & Liên kết dẫn chứng](#references)

---

<a id="slide-1"></a>
## Slide 1: Bài toán cốt lõi & Tổng quan 3 trường phái (~30 giây)

### 1.1 Bài toán cốt lõi

Một repository thực tế thường chứa **hàng nghìn đến hàng chục nghìn tệp mã nguồn**. Ngay cả khi các LLM hiện đại có context window lớn (128K–1M+ token), việc nạp toàn bộ codebase vào prompt vẫn thất bại vì 3 lý do:

1. **Tốn chi phí & vượt ngưỡng token:** Nạp hàng triệu token cho mỗi lượt hỏi làm chi phí API tăng theo cấp số nhân và nhanh chóng chạm giới hạn dung lượng (**Context Overflow**).
2. **Độ trễ cao (Latency):** Prefill trên context khổng lồ làm thời gian phản hồi đầu tiên chậm đi rõ rệt, phá vỡ trải nghiệm tương tác của lập trình viên.
3. **Suy giảm chất lượng chú ý (Context Rot & Lost in the Middle):** Khi context chứa quá nhiều mã nguồn nhiễu hoặc không liên quan, khả năng mô hình truy xuất đúng chi tiết quan trọng bị suy giảm ngay cả khi chưa chạm trần context window.

**Dẫn chứng nghiên cứu cho hiện tượng Context Rot / Lost in the Middle:**
* Báo cáo thực nghiệm **Context Rot** trên 18 mô hình của Chroma (07/2025) cho thấy chất lượng xử lý thông tin ở context dài phụ thuộc mạnh vào độ nhiễu và cấu trúc đầu vào: [Chroma — Context Rot](https://www.trychroma.com/research/context-rot).
* Nghiên cứu **Lost in the Middle** của Liu et al. (2023) chỉ ra hiệu suất suy giảm khi thông tin quan trọng nằm ở giữa context dài: [arXiv:2307.03172](https://arxiv.org/abs/2307.03172).
* Tài liệu kỹ thuật của Anthropic về thiết kế ngữ cảnh cho agent và cơ chế context window: [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) · [Anthropic Docs — Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows).

### 1.2 Mục tiêu của Phần 1

Thu hẹp phạm vi từ hàng nghìn file xuống đúng **5–10 tệp (hoặc đoạn mã) liên quan nhất**, đủ nhanh, tiết kiệm token và không bỏ sót các quan hệ phụ thuộc quan trọng — trước khi chuyển sang **Phần 2: Context Assembly & Prompt Caching**.

### 1.3 Ba trường phái triển khai chính

| # | Trường phái | Ý tưởng cốt lõi | Đại diện đã xác thực |
| :--- | :--- | :--- | :--- |
| **1** | **Structural Indexing (AST Repo Map)** | Phân tích cú pháp (AST), trích xuất chữ ký & đồ thị phụ thuộc, xếp hạng để nén bản đồ repo vừa ngân sách token | **Aider**, **Roo Code** (và lịch sử Cline), **Continue.dev** (`RepoMapContextProvider`), **Sourcegraph Cody** (Code Graph) |
| **2** | **Semantic & Incremental Indexing** | Cắt chunk theo AST, nhúng vector + tìm kiếm lai/rerank, đồng bộ tăng dần bằng Merkle Tree & Content Hash Cache | **Cursor**, **Continue.dev** (`core/indexing/`), **Windsurf / Devin Desktop**, **Augment Code**, **Roo Code** (`codebase_search`) |
| **3** | **Agentic Search (Zero-indexing)** | Không dựng chỉ mục trước; cấp công cụ (`glob`, `ripgrep`, `read_file`, `LSP`) để agent tự suy luận & truy vết theo thời gian thực | **Claude Code**, **OpenAI Codex CLI**, **OpenCode**, **Gemini CLI** |

> **Lưu ý thực tế:** Trong các hệ thống production mới nhất, ranh giới giữa 3 trường phái không tách biệt cứng nhắc mà thường kết hợp theo kiến trúc **Hybrid** (xem [Slide 5](#slide-5)).

---

<a id="slide-2"></a>
## Slide 2: 1. Structural Indexing — AST Repo Map (~55 giây)

### 2.1 Mục đích & đại diện tiêu biểu

* **Mục đích:** Nén toàn bộ codebase thành một **bản mục lục chữ ký cấu trúc** vừa khít hạn mức token (thường khoảng **1.000–4.000 token**; mặc định trong Aider là `--map-tokens 1024`, và có thể tự mở rộng gấp `map_mul_no_files = 8` khi chưa có file nào được thêm vào phiên chat), giúp LLM nắm được kiến trúc tổng thể và quan hệ phụ thuộc giữa các module mà **không cần nạp phần thân hàm**.
* **Đại diện tiêu biểu & dẫn chứng xác thực:**
  * **Aider** *(triển khai chuẩn mực đầy đủ 5 bước)*: [aider/repomap.py](https://github.com/Aider-AI/aider/blob/main/aider/repomap.py) · [Aider Docs — Repository map](https://aider.chat/docs/repomap.html) · [Aider Blog — Building a better repository map with tree sitter](https://aider.chat/2023/10/22/repomap.html) · [Aider-AI/grep-ast](https://github.com/Aider-AI/grep-ast).
  * **Roo Code** *(nhánh tách từ Cline, còn giữ `list_code_definition_names` dựa trên Tree-sitter)*: [src/services/tree-sitter/index.ts](https://github.com/RooCodeInc/Roo-Code/blob/main/src/services/tree-sitter/index.ts) · [Roo Code Docs — list_code_definition_names](https://roocodeinc.github.io/Roo-Code/features/tools/list-code-definition-names/).  
    *Lưu ý tiến hóa đối với **Cline**:* Các phiên bản Cline trước đây dùng `list_code_definition_names` với `web-tree-sitter`, nhưng trong nhánh `main` hiện tại của `ClineCore`, bộ công cụ chuẩn tập trung vào `read_files`, `search_codebase` (dùng `ripgrep`), `run_commands` và `Subagents`: [Cline Tools Reference](https://docs.cline.bot/tools-reference/all-cline-tools.md) · [file-search.ts](https://github.com/cline/cline/blob/main/apps/vscode/src/services/search/file-search.ts).
  * **Continue.dev** *(cung cấp `RepoMapContextProvider` song song với vector indexing)*: [RepoMapContextProvider.ts](https://github.com/continuedev/continue/blob/main/core/context/providers/RepoMapContextProvider.ts).
  * **Sourcegraph Cody** *(dùng **Code Graph** và giao thức **SCIP** để ánh xạ cấu trúc định nghĩa – tham chiếu liên file/liên repo)*: [Sourcegraph Docs — Cody context](https://sourcegraph.com/docs/cody/core-concepts/context) · [scip-code/scip](https://github.com/sourcegraph/scip).

### 2.2 Luồng hoạt động 5 bước (đối chiếu từ `aider/repomap.py`)

1. **Tree-sitter Parsing (GLR chịu lỗi + cache theo `mtime`):**
   * Tree-sitter phân tích mã nguồn thành cây cú pháp bằng thuật toán **GLR (Generalized LR)** có cơ chế khôi phục lỗi (`ERROR` / `MISSING` nodes), nhờ đó vẫn parse được cả khi code đang viết dở hoặc thiếu dấu đóng ngoặc ([Tree-sitter Docs](https://tree-sitter.github.io/tree-sitter/) · [Grammar Conflicts & GLR](https://tree-sitter.github.io/tree-sitter/creating-parsers/3-writing-the-grammar.html)).
   * Trong `aider/repomap.py` (`get_tags`), kết quả tag được lưu cache trên đĩa qua `diskcache` (`.aider.tags.cache.v4`) gắn với dấu thời gian sửa đổi `mtime` của file để tránh parse lại các file không đổi.

2. **Tag Extraction bằng truy vấn `S-expression`:**
   * Sử dụng file truy vấn `.scm` (S-expression pattern matching của Tree-sitter) để trích xuất hai loại thẻ (`Tag`): nơi khai báo (`name.definition.*` → `def`) và nơi gọi/tham chiếu (`name.reference.*` → `ref`). Nếu ngôn ngữ có query chỉ trả `def` mà không trả `ref`, Aider dùng `pygments` để bổ sung `ref` ([Tree-sitter Queries Docs](https://tree-sitter.github.io/tree-sitter/using-parsers/queries/index.html) · [`get_tags_raw`](https://github.com/Aider-AI/aider/blob/main/aider/repomap.py)).

3. **Dependency Graph + Trọng số kiểu `IDF` & Ngữ cảnh Prompt:**
   * Dựng đồ thị có hướng `networkx.MultiDiGraph` nối từ file tham chiếu sang file định nghĩa (`referencer → definer`).
   * **Cơ chế trọng số kiểu IDF (heuristic trong `aider/repomap.py`):** Thay vì công thức $\log(N/\text{df})$ thuần túy, Aider áp dụng bộ nhân trọng số thực dụng:
     * **Tăng trọng số** (`× 10`) nếu định danh được nhắc trực tiếp trong prompt (`mentioned_idents`) hoặc có cấu trúc tên dài, rõ nghĩa (`snake_case`, `kebab-case`, `camelCase` với độ dài $\ge 8$); và nhân mạnh (`× 50`) nếu file gọi nằm trong tập `chat_rel_fnames`.
     * **Giảm trọng số** (`× 0.1`) với định danh bắt đầu bằng `_` hoặc định danh xuất hiện ở quá nhiều nơi (`len(defines[ident]) > 5`), đồng thời lấy $\sqrt{\text{num\_refs}}$ để các hàm tiện ích dùng đại trà như `log()`, `toString()` không lấn át các symbol nghiệp vụ cốt lõi.

4. **Personalized PageRank (PPR):**
   * Gọi `nx.pagerank(G, weight="weight", personalization=..., dangling=...)` ([NetworkX PageRank](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.link_analysis.pagerank_alg.pagerank.html)).
   * Đặt nguồn điểm khởi tạo (**seed**) vào các file đang mở trong chat (`chat_fnames`), file được nhắc tên (`mentioned_fnames`), và file có đường dẫn khớp với `mentioned_idents`, rồi lan truyền điểm theo mũi tên phụ thuộc để xếp hạng toàn bộ symbol theo mức độ liên quan với tác vụ hiện tại.

5. **Binary Search Token Budgeting & Rendering (`⋮`):**
   * Dùng tìm kiếm nhị phân (`lower_bound`..`upper_bound`, chỉ cần $O(\log_2 N)$ lần thử trong `get_ranked_tags_map_uncached`) để tìm ngưỡng cắt `k` lớn nhất sao cho số token sau khi render nằm trong trần `max_map_tokens` (chấp nhận sai số `pct_err < 0.15`).
   * Lớp render (`TreeContext` từ `grep-ast`) chỉ giữ các dòng chữ ký/khai báo quan trọng và lược toàn bộ thân hàm bằng ký hiệu `⋮`.

### 2.3 Điểm nổi bật & đánh đổi

* **Ưu điểm:** Không cần embedding model hay Vector DB; chạy hoàn toàn cục bộ, chịu lỗi cú pháp tốt (GLR); nhờ PPR + trọng số, bản đồ tự xoay quanh đúng module đang sửa mà luôn vừa khít ngân sách token.
* **Đánh đổi:** Phụ thuộc vào phân tích cú pháp/định danh tường minh; **yếu khi người dùng truy vấn bằng mô tả ngữ nghĩa mơ hồ** (ví dụ *"luồng retry thanh toán ở đâu?"* khi tên hàm không chứa chữ `retry` hoặc `payment`), và có thể thiếu liên kết trong các ngôn ngữ dynamic dispatch / reflection mạnh.

---

<a id="slide-3"></a>
## Slide 3: 2. Semantic & Incremental Indexing (~60 giây)

### 3.1 Mục đích & đại diện tiêu biểu

* **Mục đích:** Cho phép tìm kiếm code theo **ý nghĩa tự nhiên** (không cần nhớ chính xác tên hàm, tên class hay biến) trên repository lớn, đồng thời **cập nhật chỉ mục gần như tức thì** khi lập trình viên sửa code mà không phải tính lại embedding cho toàn bộ repo.
* **Đại diện tiêu biểu & dẫn chứng xác thực:**
  * **Cursor:** [Cursor Blog — Securely indexing large codebases](https://cursor.com/blog/secure-codebase-indexing) · [Turbopuffer Case Study — Cursor](https://turbopuffer.com/customers) · [Cursor Blog — Fast regex search](https://cursor.com/blog/fast-regex-search). *(Lưu ý cập nhật: tài liệu sản phẩm gần đây tại `cursor.com/docs/context/codebase-indexing` điều hướng sang Grok Build tại [docs.grok.com/build/agents-window/agent/tools/search](https://docs.grok.com/build/agents-window/agent/tools/search), nơi cũng nhấn mạnh Instant Grep cục bộ và Explore subagent.)*
  * **Continue.dev** *(mã nguồn mở tham chiếu trực tiếp)*: [core/indexing/](https://github.com/continuedev/continue/tree/main/core/indexing) · [`CodebaseIndexer.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/CodebaseIndexer.ts) · [`LanceDbIndex.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/LanceDbIndex.ts) · [`FullTextSearchCodebaseIndex.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/FullTextSearchCodebaseIndex.ts) · [`chunk/code.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/chunk/code.ts) · [`refreshIndex.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/refreshIndex.ts) · [`RerankerRetrievalPipeline.ts`](https://github.com/continuedev/continue/blob/main/core/context/retrieval/pipelines/RerankerRetrievalPipeline.ts) · [Continue Docs — Codebase & Docs Awareness](https://docs.continue.dev/guides/codebase-documentation-awareness).
  * **Windsurf / Devin Desktop:** [Context Awareness Overview](https://docs.devin.ai/desktop/context-awareness/overview) *(chuyển tiếp từ `docs.windsurf.com/context-awareness/overview`)* · [Fast Context](https://docs.devin.ai/desktop/context-awareness/fast-context).
  * **Augment Code:** [Augment Context Engine MCP Overview](https://docs.augmentcode.com/context-services/mcp/overview).
  * **Roo Code** *(tùy chọn bật semantic index qua Qdrant)*: [`CodebaseSearchTool.ts`](https://github.com/RooCodeInc/Roo-Code/blob/main/src/core/tools/CodebaseSearchTool.ts) · [Roo Code Docs — Codebase Indexing](https://roocodeinc.github.io/Roo-Code/features/codebase-indexing/).

### 3.2 Cơ chế hoạt động (2 trụ cột)

#### Trụ cột 1 — Semantic Indexing (Hiểu nghĩa code)

1. **AST-aware Chunking:**
   * Dùng Tree-sitter (`web-tree-sitter`) để chia file theo **ranh giới cú pháp logic** (trọn vẹn hàm, method, class) thay vì cắt cứng theo số dòng hoặc số ký tự, tránh làm đứt gãy ngữ nghĩa của khối code.
   * **Dẫn chứng mã nguồn:** Continue triển khai trực tiếp trong [`core/indexing/chunk/code.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/chunk/code.ts) (tự động thu gọn các block con thành `{ ... }` nếu node vượt `maxChunkSize`); Cursor mô tả việc chia *"syntactic chunks"* trong [Securely indexing large codebases](https://cursor.com/blog/secure-codebase-indexing); Roo Code dùng Tree-sitter cắt block hàm/class trước khi embed ([Roo Code Codebase Indexing](https://roocodeinc.github.io/Roo-Code/features/codebase-indexing/)).

2. **Vector Embedding & Lưu trữ:**
   * Mã hóa từng chunk thành vector ngữ nghĩa để các đoạn code cùng mục đích nằm gần nhau trong không gian vector.
   * Hạ tầng lưu trữ có thể chạy **cục bộ** (như Continue dùng **LanceDB** nhúng trong [`LanceDbIndex.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/LanceDbIndex.ts) hoặc **Qdrant** trong Roo Code) hoặc **serverless trên object storage** (như Cursor dùng **Turbopuffer** với mô hình 1 namespace cho mỗi codebase: [Turbopuffer — Cursor](https://turbopuffer.com/customers)).
   * Đánh giá nội bộ của Cursor cho thấy semantic search giúp cải thiện độ chính xác phản hồi của agent trung bình **12,5%** ([Cursor Blog](https://cursor.com/blog/secure-codebase-indexing)).

3. **Hybrid Retrieval & Reranking:**
   * Tìm kiếm vector thuần túy dễ trượt với tên biến, mã lỗi hoặc chuỗi chính xác; ngược lại từ khóa thuần túy yếu với câu hỏi mô tả ý định. Do đó, các hệ thống thường chạy kết hợp **Vector Search (ngữ nghĩa)** + **Keyword / BM25 / Full-Text Search (từ khóa chính xác)** rồi qua **Reranker** để lọc lấy **top 5–10 đoạn code** sát nhất.
   * **Dẫn chứng mã nguồn mở rõ nhất:** Trong Continue.dev, [`RerankerRetrievalPipeline.ts`](https://github.com/continuedev/continue/blob/main/core/context/retrieval/pipelines/RerankerRetrievalPipeline.ts) hợp nhất kết quả từ `FullTextSearchCodebaseIndex` (SQLite FTS5 trigram với `bm25Threshold` trong [`FullTextSearchCodebaseIndex.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/FullTextSearchCodebaseIndex.ts)), `LanceDbIndex` (vector), file vừa sửa và `RepoMap`, sau đó chạy qua reranker. *(Với các sản phẩm closed-source như Cursor hay Windsurf, việc dùng Reranker/BM25 ở tầng backend không được công bố chi tiết mã nguồn, nên không gán cứng thông số nội bộ ngoài tài liệu công khai.)*

#### Trụ cột 2 — Incremental Indexing (Cập nhật tăng dần)

1. **Merkle Tree (Phát hiện thay đổi tối ưu băng thông):**
   * Băm SHA-256 nội dung từng file lá rồi băm đệ quy lên thư mục cha thành một **Top Hash (Root Hash)**. Khi đồng bộ client–server, hệ thống chỉ đi xuống các nhánh có hash sai khác để khoanh vùng đúng vài file vừa sửa.
   * **Số liệu xác thực từ Cursor:** Trong workspace 50.000 file, chỉ riêng danh sách tên file + SHA-256 đã nặng ~3,2 MB; nhờ Merkle Tree, Cursor không phải truyền lại toàn bộ cây mỗi lần đồng bộ ([Cursor — Securely indexing large codebases](https://cursor.com/blog/secure-codebase-indexing)).

2. **Content-addressed Caching (Tái sử dụng embedding theo hash chunk):**
   * Khi một file thay đổi, chỉ một vài hàm trong file đó thực sự bị sửa. Hệ thống băm nội dung từng chunk và tra cứu cache: các hàm không đổi được **tái sử dụng vector cũ**, chỉ gọi mô hình embedding cho đúng chunk mới sửa.
   * **Dẫn chứng:** Cursor xác nhận *"caches embeddings by chunk content"* ([Cursor Blog](https://cursor.com/blog/secure-codebase-indexing)); Continue.dev triển khai cơ chế `cacheKey` theo nội dung trong bảng `tag_catalog` và `global_cache` của [`refreshIndex.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/refreshIndex.ts).

3. **SimHash & Content Proofs (Tái sử dụng index cho cả team — mở rộng của Cursor):**
   * Vì các bản clone cùng một codebase trong tổ chức trùng nhau trung bình **92%**, Cursor tính **SimHash** từ Merkle Tree để tìm index có sẵn của đồng đội làm điểm khởi đầu, đồng thời dùng Merkle Tree làm **bằng chứng mật mã (cryptographic content proofs)** nhằm đảm bảo người dùng không bao giờ nhận kết quả tìm kiếm cho file mình không có trên máy.
   * Kết quả công bố: time-to-first-query giảm từ **7,87 giây → 525 ms** (median), **2,82 phút → 1,87 giây** (p90), và **4,03 giờ → 21 giây** (p99) ([Cursor Blog](https://cursor.com/blog/secure-codebase-indexing)).

### 3.3 Điểm nổi bật & đánh đổi

* **Ưu điểm:** Hiểu được ý định tự nhiên khi không nhớ tên symbol; cập nhật tăng dần rất nhanh nhờ Merkle Tree & Chunk Hash Cache; kết hợp tốt với từ khóa/BM25.
* **Đánh đổi:** Hạ tầng nặng hơn đáng kể (embedding model, Vector DB, đồng bộ/bảo mật index khi upload cloud); vẫn tồn tại độ trễ đồng bộ (**eventual consistency**) giữa lúc vừa gõ code và lúc index kịp cập nhật.

---

<a id="slide-4"></a>
## Slide 4: 3. Agentic Search (Zero-indexing) (~55 giây)

### 4.1 Mục đích & đại diện tiêu biểu

* **Mục đích:** Loại bỏ hoàn toàn hạ tầng lập chỉ mục trước (không cần Vector DB hay embedding pipeline); trao bộ công cụ tìm kiếm tốc độ cao cho agent tự suy luận và truy vết đa bước theo thời gian thực — giống cách lập trình viên thao tác trên IDE — đảm bảo dữ liệu đọc được luôn **mới 100%**.
* **Đại diện tiêu biểu & dẫn chứng xác thực:**
  * **Claude Code:** Anthropic mô tả trực tiếp kiến trúc của Claude Code là mô hình **"just-in-time" context retrieval** dùng `glob` và `grep` để tránh hoàn toàn vấn đề chỉ mục cũ (*"effectively bypassing the issues of stale indexing and complex syntax trees"*): [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) · [Claude Code Docs — How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) · [Tools reference](https://code.claude.com/docs/en/tools-reference) · [Subagents (`Explore`)](https://code.claude.com/docs/en/sub-agents) · [Code intelligence (LSP plugins)](https://code.claude.com/docs/en/plugins/code-intelligence).
  * **OpenAI Codex CLI:** Agent loop đọc repo trực tiếp qua shell & file tools; system prompt công khai chỉ rõ ưu tiên `rg` và `rg --files` thay cho `grep` truyền thống, kết hợp multi-agent threads: [OpenAI — Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) · [Codex CLI Docs](https://developers.openai.com/codex/cli) · [`gpt-5.2-codex_prompt.md`](https://github.com/openai/codex/blob/main/codex-rs/core/gpt-5.2-codex_prompt.md) · [`codex-rs/core/src/tools/`](https://github.com/openai/codex/tree/main/codex-rs/core/src/tools).
  * **OpenCode:** Cung cấp sẵn `glob`, `grep` (dựa trên `ripgrep`), `read` (đọc theo `offset`/`limit`), `lsp` (tích hợp Language Server) và subagents: [OpenCode Docs — Tools](https://opencode.ai/docs/tools/) · [OpenCode Docs — LSP Servers](https://opencode.ai/docs/lsp/) · [OpenCode Docs — Agents](https://opencode.ai/docs/agents/) · [`packages/core/src/tool/search.ts`](https://github.com/anomalyco/opencode/blob/dev/packages/core/src/tool/search.ts).
  * **Gemini CLI:** Tích hợp `glob`, `grep_search` (dựa trên `ripgrep` và fallback Node), `read_file` (hỗ trợ `offset`/`limit`), và subagents cách ly context: [Gemini CLI Docs — File system tools](https://geminicli.com/docs/tools/file-system/) · [Subagents](https://geminicli.com/docs/core/subagents/) · [`grep.ts`](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/tools/grep.ts) · [`ripGrep.ts`](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/tools/ripGrep.ts) · [`glob.ts`](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/tools/glob.ts) · [`read-file.ts`](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/tools/read-file.ts).

### 4.2 Bộ 4 công cụ cốt lõi

1. **`glob / ls`:** Quét cây thư mục và mẫu tên file (ví dụ `src/**/*auth*.ts`), tự động tôn trọng `.gitignore` và thường ưu tiên các file sửa gần nhất (xem `sortFileEntries` trong [`glob.ts` của Gemini CLI](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/tools/glob.ts)).
2. **`ripgrep (rg)`:** Tìm kiếm chính xác chuỗi, regex, tên hàm hoặc thông báo lỗi ở tốc độ mili-giây trên phần lớn repo vừa và nhỏ, tự bỏ qua `node_modules` / file nhị phân theo `.gitignore`.
3. **`read_file` (Partial Read):** Đọc theo dải dòng (`offset` và `limit`, ví dụ giới hạn 2.000 dòng / 50 KiB mỗi lượt trong [OpenCode `read`](https://opencode.ai/docs/tools/)) thay vì nạp trọn vẹn file dài hàng nghìn dòng.
4. **`LSP` (Language Server Protocol — Headless Language Client):**
   * Theo đặc tả [Microsoft LSP](https://microsoft.github.io/language-server-protocol/), harness đóng vai trò **headless Language Client** giao tiếp JSON-RPC trực tiếp với Language Server của ngôn ngữ (`tsserver`, `Pyright`, `rust-analyzer`, `gopls`, `Roslyn`...).
   * Giúp agent thực hiện `go-to-definition`, `find-references`, kiểm tra kiểu và nhận diagnostics ngay sau khi sửa code ở **độ chính xác mức trình biên dịch**, khắc phục điểm yếu của regex thuần túy (ví dụ phân biệt 2 hàm cùng tên ở 2 class khác nhau).
   * Xác thực thực tế: được tài liệu hóa trong [Claude Code (`LSP` tool & code-intelligence plugins)](https://code.claude.com/docs/en/plugins/code-intelligence) và [OpenCode (`LSP Servers`)](https://opencode.ai/docs/lsp/).

### 4.3 Luồng hoạt động & Cách ly ngữ cảnh

* **Vòng lặp ReAct (`Thinking → Action → Observation`):** Dựa trên mô hình suy luận kết hợp hành động của [Yao et al. (2022) — ReAct](https://arxiv.org/abs/2210.03629): agent định vị cấu trúc bằng `glob` → tìm vị trí nghi vấn bằng `rg` → đọc hé dải dòng bằng `read_file` → tự kiểm chứng để loại nhiễu → truy vết tiếp qua `import` hoặc `LSP go-to-definition` cho đến khi đủ bằng chứng sống.
* **Tách `Explore Sub-agent` khi lục soát diện rộng:** Khi cần quét hàng chục file để trả lời câu hỏi kiến trúc, agent chính tách subagent đọc-chỉ (ví dụ built-in **`Explore`** subagent trong [Claude Code Subagents](https://code.claude.com/docs/en/sub-agents)) chạy trong context window riêng rồi chỉ trả về bản tóm tắt ngắn gọn kèm đường dẫn/dòng code, giữ cho ngữ cảnh chính không bị phình to.

### 4.4 Điểm nổi bật & đánh đổi

* **Ưu điểm:** Xóa sổ hiện tượng **silent staleness** (dữ liệu luôn phản ánh chính xác trạng thái file trên đĩa 100%); không cần hạ tầng Vector DB hay thời gian build index ban đầu; tách subagent bảo vệ context chính.
* **Đánh đổi:** Tốn **độ trễ nhiều vòng gọi tool (multi-turn round-trip)** khi câu hỏi mơ hồ; trên monorepo khổng lồ, ngay cả `ripgrep` quét toàn bộ file vẫn có thể mất >15 giây mỗi lượt ([Cursor — Fast regex search](https://cursor.com/blog/fast-regex-search)).

---

<a id="slide-5"></a>
## Slide 5: Tổng kết, Kiến trúc Hybrid & Cầu nối sang Phần 2 (~35 giây)

### 5.1 Bảng so sánh 3 trường phái

| Trường phái | Điểm trọng tâm nổi bật | Đánh đổi (Trade-off) | Coding Harness đại diện |
| :--- | :--- | :--- | :--- |
| **① Structural (AST Repo Map)** | Nén chữ ký vừa trần **1K–4K token** (Tree-sitter GLR, S-expression, trọng số kiểu IDF, Personalized PageRank, Binary Search `log₂ N`, lược thân hàm `⋮`) | Yếu khi truy vấn theo mô tả ngữ nghĩa mơ hồ hoặc dynamic dispatch | **Aider**, **Roo Code** (AST defs), **Continue.dev** (`RepoMap`), **Cody** (Code Graph) |
| **② Semantic + Incremental** | AST-aware chunking + Vector + BM25/FTS + Reranker; đồng bộ bằng **Merkle Tree** & **Content-addressed Cache** (+ SimHash ở Cursor) | Hạ tầng nặng (Embedding, Vector DB, đồng bộ/bảo mật); có độ trễ eventual consistency | **Cursor**, **Continue.dev**, **Windsurf / Devin Desktop**, **Augment Code**, **Roo Code** (`codebase_search`) |
| **③ Agentic Search (Zero-indexing)** | **Zero-indexing**, dữ liệu mới **100%**, vòng lặp **ReAct** + `glob` + `rg` + `read_file` + `LSP` chuẩn compiler, tách **Explore Sub-agent** | Tốn độ trễ qua nhiều lượt gọi tool; `rg` chậm khi monorepo cực lớn nếu không có index hỗ trợ | **Claude Code**, **OpenAI Codex CLI**, **OpenCode**, **Gemini CLI** |

### 5.2 Xu hướng thực tế: Kiến trúc Hybrid hội tụ

Thực tế triển khai năm 2025–2026 cho thấy các coding harness hàng đầu đang hội tụ về **mô hình lai (Hybrid)** để bù trừ điểm yếu của nhau:

1. **Khoanh vùng nhanh (Index / Map):** Dùng **Repo Map** hoặc **Semantic Index** để định vị nhóm file ứng viên trong vài trăm mili-giây — ví dụ [`RerankerRetrievalPipeline.ts`](https://github.com/continuedev/continue/blob/main/core/context/retrieval/pipelines/RerankerRetrievalPipeline.ts) của Continue kết hợp cùng lúc FTS5, LanceDB vector, file vừa sửa và `RepoMap`.
2. **Tăng tốc tìm kiếm agentic bằng Index hoặc RL Subagent:**
   * **Cursor** bổ sung **Instant Grep** (trigram / sparse n-gram inverted index cục bộ) để tăng tốc chính thao tác tìm regex của agent khi `ripgrep` bị chậm trên monorepo lớn ([Cursor — Fast regex search](https://cursor.com/blog/fast-regex-search)).
   * **Windsurf / Devin Desktop** bổ sung subagent **Fast Context** dùng mô hình `SWE-grep` / `SWE-grep-mini` (học tăng cường để gọi song song tới 8 tool `grep`/`read`/`glob` mỗi lượt) nhằm kết hợp tốc độ của embedding với độ chính xác của agentic search ([Devin Docs — Fast Context](https://docs.devin.ai/desktop/context-awareness/fast-context)).
   * **Augment Code** cho phép cắm **Context Engine** qua MCP vào các agent thiên về zero-indexing như Claude Code, Codex CLI hay OpenCode ([Augment Docs — Context Engine MCP](https://docs.augmentcode.com/context-services/mcp/overview)).
3. **Chốt bằng chứng sống trước khi sửa:** Agent luôn dùng **`ripgrep` + `read_file` (partial read) + `LSP`** để xác minh code thực tế trên đĩa trước khi sinh patch.

### 5.3 Cầu nối sang Phần 2

> Khi Phần 1 đã lọc ra được đúng **5–10 tệp / đoạn mã liên quan nhất**, bài toán chuyển sang **Phần 2: Context Assembly & Prompt Caching**:  
> *Sắp xếp System Prompt, Project Rules, Repo Map, nội dung file và lịch sử hội thoại theo ngân sách token và thứ tự prefix như thế nào để vừa giữ độ chính xác chú ý, vừa tối ưu Prompt Caching?*

---

<a id="verification-matrix"></a>
## Bảng xác thực Coding Harness theo trường phái

Bảng dưới đây ghi nhận **bằng chứng trực tiếp** (mã nguồn hoặc tài liệu chính thức) để xác minh từng coding harness thực sự triển khai cơ chế nào, đồng thời chỉ rõ các trường hợp **hybrid** hoặc **thay đổi theo phiên bản** tránh gán nhãn sai.

| Coding Harness | Trường phái chính | Cơ chế đã xác minh trực tiếp | Ghi chú kiểm chứng & Tiến hóa | Liên kết xác thực tin cậy |
| :--- | :--- | :--- | :--- | :--- |
| **Aider** | ① Structural (AST Repo Map) | Tree-sitter S-expression (`def`/`ref`), `diskcache` theo `mtime`, đồ thị `MultiDiGraph`, trọng số kiểu IDF, Personalized PageRank (`nx.pagerank`), Binary Search theo `--map-tokens`, render `⋮` via `grep-ast` | Toàn bộ thuật toán mở nguồn và đọc kiểm chứng trực tiếp được từng dòng | [`aider/repomap.py`](https://github.com/Aider-AI/aider/blob/main/aider/repomap.py) · [Aider Docs](https://aider.chat/docs/repomap.html) · [Aider Blog](https://aider.chat/2023/10/22/repomap.html) |
| **Roo Code** | ① Structural + ② Semantic *(Hybrid tùy chọn)* | Giữ `web-tree-sitter` (`parseSourceCodeForDefinitionsTopLevel`) cho `list_code_definition_names`, đồng thời có `codebase_search` dùng Tree-sitter + Qdrant vector DB | Tách từ Cline; hỗ trợ cả AST structural definitions lẫn semantic indexing | [`src/services/tree-sitter/index.ts`](https://github.com/RooCodeInc/Roo-Code/blob/main/src/services/tree-sitter/index.ts) · [`CodebaseSearchTool.ts`](https://github.com/RooCodeInc/Roo-Code/blob/main/src/core/tools/CodebaseSearchTool.ts) · [Docs: list_code_definition_names](https://roocodeinc.github.io/Roo-Code/features/tools/list-code-definition-names/) · [Docs: Codebase Indexing](https://roocodeinc.github.io/Roo-Code/features/codebase-indexing/) |
| **Cline** | Lịch sử ① → Hiện tại thiên về ③ | Bản cũ nổi tiếng với `list_code_definition_names` (Tree-sitter); kiến trúc `ClineCore` hiện tại dùng `read_files`, `search_codebase` (`ripgrep` / host index), `Subagents` | Cần phân biệt rõ giữa phiên bản cũ và `ClineCore` trên nhánh `main` hiện nay | [Cline Tools Reference](https://docs.cline.bot/tools-reference/all-cline-tools.md) · [Cline Subagents](https://docs.cline.bot/features/subagents.md) · [`file-search.ts`](https://github.com/cline/cline/blob/main/apps/vscode/src/services/search/file-search.ts) |
| **Sourcegraph Cody** | ① Structural (Code Graph / SCIP) + Search | Kết hợp Keyword Search, Sourcegraph Search API và **Code Graph** (dựa trên cấu trúc symbol & SCIP) để lấy ngữ cảnh liên repo | Khác với Aider Repo Map ở chỗ dùng hạ tầng Code Graph / Search enterprise thay vì PPR nén 1K–4K token | [Cody Context Docs](https://sourcegraph.com/docs/cody/core-concepts/context) · [SCIP Repo](https://github.com/sourcegraph/scip) |
| **Cursor** | ② Semantic + Incremental *(+ ③ / Instant Grep Hybrid)* | Merkle Tree (SHA-256) sync tăng dần, syntactic chunking, chunk-content embedding cache, SimHash + cryptographic content proofs, vector DB **Turbopuffer**; gần đây thêm **Instant Grep** (trigram inverted index cục bộ) & Explore subagent | Sản phẩm closed-source: Merkle, SimHash, Turbopuffer và Instant Grep được xác minh qua blog kỹ thuật chính thức; các tham số reranker nội bộ không công khai | [Securely indexing large codebases](https://cursor.com/blog/secure-codebase-indexing) · [Turbopuffer Case Study](https://turbopuffer.com/customers) · [Fast regex search](https://cursor.com/blog/fast-regex-search) · [Grok Build Search Docs](https://docs.grok.com/build/agents-window/agent/tools/search) |
| **Continue.dev** | ② Semantic + Incremental *(+ ① RepoMap & Agent tools)* | `web-tree-sitter` AST chunking (`chunk/code.ts`), LanceDB (`LanceDbIndex.ts`), SQLite FTS5 trigram BM25 (`FullTextSearchCodebaseIndex.ts`), cache theo `cacheKey` (`refreshIndex.ts`), `RerankerRetrievalPipeline.ts` + `RepoMapContextProvider` | Mã nguồn mở xác minh đầy đủ Hybrid Retrieval + Reranking; tài liệu mới khuyến khích Agent tools (`readFile`, `grepSearch`, `viewRepoMap`) thay `@Codebase` cũ | [`core/indexing/`](https://github.com/continuedev/continue/tree/main/core/indexing) · [`RerankerRetrievalPipeline.ts`](https://github.com/continuedev/continue/blob/main/core/context/retrieval/pipelines/RerankerRetrievalPipeline.ts) · [`RepoMapContextProvider.ts`](https://github.com/continuedev/continue/blob/main/core/context/providers/RepoMapContextProvider.ts) · [Continue Docs](https://docs.continue.dev/guides/codebase-documentation-awareness) |
| **Windsurf (Devin Desktop)** | ② Semantic RAG + Hybrid RL Search | RAG context engine lập chỉ mục toàn bộ local/remote repo + subagent **Fast Context** dùng `SWE-grep` / `SWE-grep-mini` (gọi song song `grep`, `read`, `glob`) | Tài liệu `docs.windsurf.com` hiện chuyển tiếp sang `docs.devin.ai/desktop/...` | [Context Awareness Overview](https://docs.devin.ai/desktop/context-awareness/overview) · [Fast Context](https://docs.devin.ai/desktop/context-awareness/fast-context) |
| **Augment Code** | ② Semantic + Incremental | Context Engine hiểu ngữ nghĩa, quan hệ liên repo, Context Lineage (tóm tắt git commit), đồng bộ cục bộ thời gian thực & remote; tích hợp qua MCP | Sản phẩm thương mại closed-source; tài liệu mô tả kiến trúc & MCP công khai | [Context Engine MCP Overview](https://docs.augmentcode.com/context-services/mcp/overview) |
| **Claude Code** | ③ Agentic Search (Zero-indexing) | Mô hình "just-in-time" bằng `Glob`, `Grep` (`ripgrep`), `Read`, `LSP` (qua code intelligence plugins) và built-in `Explore` subagent | Được Anthropic nêu rõ là chọn agentic search để tránh stale indexing | [Anthropic Context Engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) · [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) · [Tools reference](https://code.claude.com/docs/en/tools-reference) · [Subagents](https://code.claude.com/docs/en/sub-agents) · [Code Intelligence](https://code.claude.com/docs/en/plugins/code-intelligence) |
| **OpenAI Codex CLI** | ③ Agentic Search (Zero-indexing) | Agent loop qua Responses API + shell/exec; system prompt chỉ định ưu tiên `rg` / `rg --files` thay `grep`, hỗ trợ multi-agent threads | Xác minh trực tiếp từ bài kỹ thuật OpenAI & mã nguồn Rust công khai | [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) · [Codex CLI Docs](https://developers.openai.com/codex/cli) · [`gpt-5.2-codex_prompt.md`](https://github.com/openai/codex/blob/main/codex-rs/core/gpt-5.2-codex_prompt.md) |
| **OpenCode** | ③ Agentic Search (Zero-indexing) | Công cụ `glob`, `grep` (dựa trên `ripgrep`), `read` (`offset`/`limit`), `lsp` (tích hợp nhiều Language Server có sẵn) và subagents | Lưu ý nhánh mặc định trên GitHub là `dev`; LSP agent tool đang ở trạng thái experimental trong tài liệu | [OpenCode Tools](https://opencode.ai/docs/tools/) · [OpenCode LSP](https://opencode.ai/docs/lsp/) · [OpenCode Agents](https://opencode.ai/docs/agents/) · [`search.ts`](https://github.com/anomalyco/opencode/blob/dev/packages/core/src/tool/search.ts) |
| **Gemini CLI** | ③ Agentic Search (Zero-indexing) | Công cụ `glob`, `grep_search` (dùng `ripgrep` và fallback Node), `read_file` (`offset`/`limit`), và subagents | Xác minh trực tiếp trong mã nguồn TypeScript và tài liệu chính thức | [File system tools](https://geminicli.com/docs/tools/file-system/) · [Subagents](https://geminicli.com/docs/core/subagents/) · [`grep.ts`](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/tools/grep.ts) · [`ripGrep.ts`](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/tools/ripGrep.ts) · [`glob.ts`](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/tools/glob.ts) |

---

<a id="references"></a>
## Danh mục tài liệu tham khảo & Liên kết dẫn chứng

Tất cả liên kết dưới đây đã được kiểm tra truy cập trực tiếp (HTTP 200) vào ngày **23/12/2026**. Các liên kết tới nhánh `main` hoặc `dev` trên GitHub phản ánh snapshot tại thời điểm kiểm tra.

### Nền tảng học thuật & Khái niệm cốt lõi
* **Context Rot & Long Context:** Chroma, [Context Rot](https://www.trychroma.com/research/context-rot) (07/2025); Liu et al., [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) (2023); Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) (09/2025); Anthropic Docs, [Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows).
* **Tree-sitter (GLR & S-expression Queries):** [Tree-sitter Documentation](https://tree-sitter.github.io/tree-sitter/); [Writing a Grammar — Conflicts & GLR](https://tree-sitter.github.io/tree-sitter/creating-parsers/3-writing-the-grammar.html); [Pattern Matching with Queries](https://tree-sitter.github.io/tree-sitter/using-parsers/queries/index.html).
* **PageRank:** NetworkX Documentation, [`pagerank`](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.link_analysis.pagerank_alg.pagerank.html).
* **ReAct & Language Server Protocol:** Yao et al., [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) (2022); Microsoft, [Language Server Protocol Specification](https://microsoft.github.io/language-server-protocol/).

### Trường phái 1 — Structural Indexing (AST Repo Map)
* **Aider:** [`aider/repomap.py`](https://github.com/Aider-AI/aider/blob/main/aider/repomap.py) · [Aider Docs — Repository map](https://aider.chat/docs/repomap.html) · [Aider Blog — Building a better repository map with tree sitter](https://aider.chat/2023/10/22/repomap.html) · [Aider-AI/grep-ast](https://github.com/Aider-AI/grep-ast).
* **Roo Code & Cline:** [`RooCodeInc/Roo-Code` `src/services/tree-sitter/index.ts`](https://github.com/RooCodeInc/Roo-Code/blob/main/src/services/tree-sitter/index.ts) · [Roo Code Docs — `list_code_definition_names`](https://roocodeinc.github.io/Roo-Code/features/tools/list-code-definition-names/) · [Cline Tools Reference](https://docs.cline.bot/tools-reference/all-cline-tools.md) · [`cline/cline` `file-search.ts`](https://github.com/cline/cline/blob/main/apps/vscode/src/services/search/file-search.ts).
* **Sourcegraph Cody:** [Sourcegraph Docs — Cody context](https://sourcegraph.com/docs/cody/core-concepts/context) · [SCIP Code Intelligence Protocol](https://github.com/sourcegraph/scip).

### Trường phái 2 — Semantic & Incremental Indexing
* **Cursor:** [Securely indexing large codebases](https://cursor.com/blog/secure-codebase-indexing) · [Turbopuffer — Cursor Case Study](https://turbopuffer.com/customers) · [Fast regex search: indexing text for agent tools](https://cursor.com/blog/fast-regex-search) · [Dynamic context discovery](https://cursor.com/blog/dynamic-context-discovery).
* **Continue.dev:** [`core/indexing/`](https://github.com/continuedev/continue/tree/main/core/indexing) · [`CodebaseIndexer.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/CodebaseIndexer.ts) · [`LanceDbIndex.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/LanceDbIndex.ts) · [`FullTextSearchCodebaseIndex.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/FullTextSearchCodebaseIndex.ts) · [`chunk/code.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/chunk/code.ts) · [`refreshIndex.ts`](https://github.com/continuedev/continue/blob/main/core/indexing/refreshIndex.ts) · [`RerankerRetrievalPipeline.ts`](https://github.com/continuedev/continue/blob/main/core/context/retrieval/pipelines/RerankerRetrievalPipeline.ts) · [`RepoMapContextProvider.ts`](https://github.com/continuedev/continue/blob/main/core/context/providers/RepoMapContextProvider.ts) · [Continue Docs — Codebase & Documentation Awareness](https://docs.continue.dev/guides/codebase-documentation-awareness).
* **Windsurf / Devin Desktop:** [Context Awareness Overview](https://docs.devin.ai/desktop/context-awareness/overview) · [Fast Context](https://docs.devin.ai/desktop/context-awareness/fast-context).
* **Augment Code:** [Context Engine MCP Overview](https://docs.augmentcode.com/context-services/mcp/overview).
* **Roo Code (Semantic):** [`CodebaseSearchTool.ts`](https://github.com/RooCodeInc/Roo-Code/blob/main/src/core/tools/CodebaseSearchTool.ts) · [Roo Code Docs — Codebase Indexing](https://roocodeinc.github.io/Roo-Code/features/codebase-indexing/).

### Trường phái 3 — Agentic Search (Zero-indexing)
* **Claude Code:** [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) · [Tools reference](https://code.claude.com/docs/en/tools-reference) · [Subagents (`Explore`)](https://code.claude.com/docs/en/sub-agents) · [Code intelligence (LSP)](https://code.claude.com/docs/en/plugins/code-intelligence).
* **OpenAI Codex CLI:** [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) · [Codex CLI Docs](https://developers.openai.com/codex/cli) · [`openai/codex` `gpt-5.2-codex_prompt.md`](https://github.com/openai/codex/blob/main/codex-rs/core/gpt-5.2-codex_prompt.md).
* **OpenCode:** [OpenCode Tools](https://opencode.ai/docs/tools/) · [OpenCode LSP Servers](https://opencode.ai/docs/lsp/) · [OpenCode Agents](https://opencode.ai/docs/agents/) · [`anomalyco/opencode` `search.ts`](https://github.com/anomalyco/opencode/blob/dev/packages/core/src/tool/search.ts).
* **Gemini CLI:** [File system tools](https://geminicli.com/docs/tools/file-system/) · [Subagents](https://geminicli.com/docs/core/subagents/) · [`grep.ts`](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/tools/grep.ts) · [`ripGrep.ts`](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/tools/ripGrep.ts) · [`glob.ts`](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/tools/glob.ts) · [`read-file.ts`](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/tools/read-file.ts).
