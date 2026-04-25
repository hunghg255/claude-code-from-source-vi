# Claude Code from Source

**Kiến trúc, Mẫu thiết kế & Nội tại của AI Coding Agent của Anthropic**

<p align="center">
  <img src="./web/public/cover.jpg" alt="Claude Code from Source — Bìa sách" width="400" />
  <br/><br/>
  <a href="https://claude-code-from-source.com"><strong>Đọc trực tuyến tại claude-code-from-source.com</strong></a>
</p>

---

> **Repository này hoàn toàn mang mục đích giáo dục.** Nó không chứa bất kỳ dòng source code nào từ Claude Code — dù chỉ một dòng. Tất cả các khối code đều là pseudocode gốc được viết để minh họa các mẫu kiến trúc. Mục tiêu là giúp các kỹ sư hiểu cách xây dựng production AI agent, không phải để sao chép hay phân phối lại phần mềm độc quyền.

---

Khi Anthropic phát hành Claude Code lên npm, các file `.js.map` source map chứa trường `sourcesContent` với toàn bộ TypeScript gốc. Cuốn sách này là kết quả của quá trình nghiên cứu kiến trúc đó và chắt lọc các mẫu thiết kế, sự đánh đổi, và các quyết định thiết kế thành một tường thuật kỹ thuật mà bất kỳ kỹ sư nào cũng có thể học hỏi từ đó.

**18 chương trải dài qua 7 phần.** Tương đương ~400 trang bản in.

Mỗi chương có độ sâu nhiều tầng: một luồng tường thuật cho các technical leader, các phần deep-dive cho người triển khai, và phần kết **"Apply This" (Áp dụng điều này)** trích xuất các mẫu thiết kế có thể chuyển dùng mà bạn có thể áp dụng cho hệ thống của mình. Sơ đồ sử dụng [Mermaid](https://mermaid.js.org/) và render trực tiếp trên GitHub.

---

## Dành cho ai

- **Kỹ sư cao cấp đang xây dựng hệ thống agentic** — lấy các mẫu thiết kế, hiểu sự đánh đổi, triển khai vào stack của bạn
- **Technical leader đánh giá kiến trúc** — theo dõi tường thuật mà không cần đọc từng khối code
- **Bất kỳ ai tò mò về cách các công cụ AI production thực sự hoạt động** bên trong

---

## Mục lục

### Phần I: Nền tảng
*Trước khi agent có thể suy nghĩ, process phải tồn tại.*

| # | Chương | Bạn sẽ học gì |
|---|---------|-------------------|
| 1 | [Kiến trúc của một AI Agent](./book/ch01-architecture.md) | 6 abstraction chính, luồng dữ liệu, hệ thống phân quyền, build system |
| 2 | [Khởi động Nhanh — Pipeline Bootstrap](./book/ch02-bootstrap.md) | 5 giai đoạn khởi tạo, I/O song song ở cấp module, ranh giới tin cậy |
| 3 | [State — Kiến trúc Hai Tầng](./book/ch03-state.md) | Singleton bootstrap, AppState store, sticky latch, theo dõi chi phí |
| 4 | [Giao tiếp với Claude — Tầng API](./book/ch04-api-layer.md) | Multi-provider client, prompt cache, streaming, phục hồi lỗi |

### Phần II: Vòng lặp cốt lõi
*Nhịp tim của agent: stream, hành động, quan sát, lặp lại.*

| # | Chương | Bạn sẽ học gì |
|---|---------|-------------------|
| 5 | [Vòng lặp Agent](./book/ch05-agent-loop.md) | Deep dive vào query.ts, nén 4 tầng, phục hồi lỗi, token budget |
| 6 | [Tools — Từ Định nghĩa đến Thực thi](./book/ch06-tools.md) | Tool interface, pipeline 14 bước, hệ thống phân quyền |
| 7 | [Thực thi Tool Song song](./book/ch07-concurrency.md) | Thuật toán phân vùng, streaming executor, speculative execution |

### Phần III: Điều phối đa Agent
*Một agent là mạnh mẽ. Nhiều agent làm việc cùng nhau là biến đổi.*

| # | Chương | Bạn sẽ học gì |
|---|---------|-------------------|
| 8 | [Khởi tạo Sub-Agent](./book/ch08-sub-agents.md) | AgentTool, vòng đời runAgent 15 bước, các loại agent có sẵn |
| 9 | [Fork Agent và Prompt Cache](./book/ch09-fork-agents.md) | Kỹ thuật prefix đồng nhất byte-for-byte, chia sẻ cache, tối ưu chi phí |
| 10 | [Tasks, Điều phối và Swarm](./book/ch10-coordination.md) | State machine của task, chế độ coordinator, swarm messaging |

### Phần IV: Bộ nhớ và Trí thông minh
*Một agent không có bộ nhớ sẽ mắc đi mắc lại cùng một lỗi mãi mãi.*

| # | Chương | Bạn sẽ học gì |
|---|---------|-------------------|
| 11 | [Bộ nhớ — Học qua các Cuộc trò chuyện](./book/ch11-memory.md) | Bộ nhớ dạng file, phân loại 4 kiểu, LLM recall, độ cũ dữ liệu |
| 12 | [Khả năng Mở rộng — Skills và Hooks](./book/ch12-extensibility.md) | Tải skill hai giai đoạn, lifecycle hook, bảo mật snapshot |

### Phần V: Giao diện
*Mọi thứ người dùng thấy đều đi qua tầng này.*

| # | Chương | Bạn sẽ học gì |
|---|---------|-------------------|
| 13 | [Giao diện Terminal](./book/ch13-terminal-ui.md) | Fork Ink tùy chỉnh, pipeline rendering, double-buffer, pool |
| 14 | [Input và Tương tác](./book/ch14-input-interaction.md) | Phân tích phím, keybinding, hỗ trợ chord, chế độ vim |

### Phần VI: Kết nối
*Agent vươn ra ngoài localhost.*

| # | Chương | Bạn sẽ học gì |
|---|---------|-------------------|
| 15 | [MCP — Giao thức Tool Phổ quát](./book/ch15-mcp.md) | 8 transport, OAuth cho MCP, bọc tool |
| 16 | [Điều khiển từ xa và Thực thi trên Cloud](./book/ch16-remote.md) | Bridge v1/v2, CCR, upstream proxy |

### Phần VII: Kỹ thuật Hiệu năng
*Làm cho mọi thứ đủ nhanh để con người không nhận ra cỗ máy đằng sau.*

| # | Chương | Bạn sẽ học gì |
|---|---------|-------------------|
| 17 | [Hiệu năng — Mỗi Mili giây và Token đều Quan trọng](./book/ch17-performance.md) | Khởi động, cửa sổ ngữ cảnh, prompt cache, rendering, tìm kiếm |
| 18 | [Lời kết — Những gì Chúng ta Học được](./book/ch18-epilogue.md) | 5 quyết định kiến trúc mạo hiểm, cái gì có thể chuyển dùng, hướng đi của agent |

---

## 10 Mẫu thiết kế Làm cho Nó Hoạt động

Nếu bạn chỉ đọc một phần:

1. **AsyncGenerator làm vòng lặp agent** — yields Message, kiểu trả về Terminal có định kiểu, backpressure và cancellation tự nhiên
2. **Speculative tool execution** — bắt đầu các tool chỉ đọc trong khi model đang stream, trước khi response hoàn thành
3. **Batching an toàn với concurrency** — phân vùng tool theo độ an toàn, chạy read song song, serialize write
4. **Fork agent để chia sẻ cache** — các agent con song song chia sẻ prefix prompt đồng nhất byte-for-byte, tiết kiệm ~95% token đầu vào
5. **Nén ngữ cảnh 4 tầng** — snip, microcompact, collapse, autocompact — mỗi tầng nhẹ hơn tầng trước
6. **Bộ nhớ dạng file với LLM recall** — Sonnet side-query chọn các bộ nhớ liên quan, không phải khớp từ khóa
7. **Tải skill hai giai đoạn** — chỉ frontmatter khi khởi động, nội dung đầy đủ khi gọi
8. **Sticky latch để ổn định cache** — một khi beta header đã được gửi, không bao giờ hủy trong phiên làm việc
9. **Slot reservation** — giới hạn output mặc định 8K, tăng lên 64K khi cần (tiết kiệm ngữ cảnh trong 99% request)
10. **Hook config snapshot** — đóng băng khi khởi động để ngăn chặn các cuộc tấn công injection trong runtime

---

## Cuốn sách Này được Tạo ra như thế nào

Source được trích xuất từ npm source map. 36 AI agent đã phân tích gần hai nghìn file TypeScript qua bốn giai đoạn:

1. **Khám phá**: 6 agent song song đọc mọi file trong cây source
2. **Phân tích**: 12 agent viết 494KB tài liệu kỹ thuật thô
3. **Viết**: 15 agent viết lại tất cả từ đầu thành các chương tường thuật
4. **Đánh giá & Sửa đổi**: 3 biên tập viên tạo ra 900 dòng phản hồi; 3 agent sửa đổi áp dụng tất cả các sửa chữa

Toàn bộ quá trình — từ trích xuất source đến bản sách đã được sửa đổi cuối cùng — mất khoảng 6 giờ.

---

## Tuyên bố miễn trách nhiệm

**Repository này không chứa bất kỳ source code nào từ Claude Code.** Tất cả các khối code đều là pseudocode gốc sử dụng tên biến khác nhau, được viết để minh họa các mẫu kiến trúc. Không có văn bản prompt độc quyền, hằng số nội bộ, hay triển khai hàm chính xác nào được đưa vào. Dự án này tồn tại hoàn toàn vì mục đích giáo dục — để giúp các kỹ sư hiểu các mẫu thiết kế đằng sau các AI coding agent trong production.

Bìa "NO'REILLY" là một parody/meme chỉ mang mục đích minh họa. Dự án này không có liên kết với O'Reilly Media. Con cua chỉ là con cua.

Đây là một phân tích độc lập. Claude Code là sản phẩm của Anthropic. Cuốn sách này không liên kết với, không được xác nhận bởi, hay được tài trợ bởi Anthropic.
