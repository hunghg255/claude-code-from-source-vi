# Chương 1: Kiến trúc của một AI Agent

## Bạn đang nhìn vào gì

Một CLI truyền thống là một hàm. Nó nhận đối số, thực hiện công việc, và thoát. `grep` không tự quyết định chạy thêm `sed`. `curl` không mở file và vá nó dựa trên những gì nó tải về. Hợp đồng rất đơn giản: một lệnh, một hành động, đầu ra xác định.

Một agentic CLI (giao diện dòng lệnh tác nhân) phá vỡ toàn bộ hợp đồng đó. Nó nhận một prompt ngôn ngữ tự nhiên, tự quyết định dùng tool nào, thực thi chúng theo thứ tự mà tình huống đòi hỏi, đánh giá kết quả, và lặp lại cho đến khi nhiệm vụ hoàn thành hoặc người dùng dừng lại. "Chương trình" không phải là một chuỗi lệnh cố định — nó là một vòng lặp xung quanh một language model (mô hình ngôn ngữ) tự tạo ra chuỗi lệnh của chính nó tại runtime. Các lời gọi tool là các side effect. Lý luận của model là luồng điều khiển (control flow).

Claude Code là triển khai production của Anthropic cho ý tưởng này: một monolith TypeScript gần hai nghìn file biến một terminal thành môi trường phát triển đầy đủ được cấp nguồn bởi Claude. Nó được phát hành đến hàng trăm nghìn lập trình viên, nghĩa là mọi quyết định kiến trúc đều mang hậu quả thực tế. Chương này cho bạn mô hình tư duy. Sáu abstraction (lớp trừu tượng) định nghĩa toàn bộ hệ thống. Một luồng dữ liệu duy nhất kết nối chúng. Khi bạn đã nội tâm hóa con đường vàng từ lần nhấn phím đến đầu ra cuối cùng, mỗi chương tiếp theo là một cái zoom vào một đoạn của con đường đó.

Những gì tiếp theo là một phân tích hồi cứu — sáu abstraction này không được thiết kế sẵn trên bảng trắng. Chúng xuất hiện từ áp lực của việc phát hành một agent production đến tệp người dùng lớn. Hiểu chúng như chúng đang là, không phải như chúng đã được lên kế hoạch, đặt ra kỳ vọng đúng đắn cho phần còn lại của cuốn sách.

---

## Sáu Abstraction Chính

Claude Code được xây dựng trên sáu abstraction cốt lõi. Tất cả mọi thứ khác — hơn 400 file utility, renderer terminal được fork, giả lập vim, bộ theo dõi chi phí — đều tồn tại để hỗ trợ sáu thứ này.

```mermaid
graph TD
    User([Người dùng]) --> REPL["REPL (Ink/React)<br/>Input, hiển thị, keybinding"]
    REPL --> QL["Vòng lặp Query<br/>Async generator, yields Message"]
    QL --> TS["Hệ thống Tool<br/>40+ tool, Tool&lt;I,O,P&gt;"]
    QL --> SL["Tầng State<br/>Bootstrap STATE + AppState store"]
    TS -->|kết quả tool| QL
    QL -->|sinh ra| Tasks["Tasks<br/>Sub-agent, state machine"]
    Tasks -->|vòng lặp query riêng| QL
    QL -->|kích hoạt| Hooks["Hooks<br/>27 sự kiện lifecycle"]
    Hooks -->|có thể chặn tool| TS
    Memory["Memory<br/>CLAUDE.md, MEMORY.md<br/>LLM-powered relevance"] -->|được inject vào system prompt| QL
```

Đây là những gì mỗi thứ làm và tại sao nó tồn tại.

**1. Vòng lặp Query** (`query.ts`, ~1.700 dòng). Một async generator là nhịp tim của toàn bộ hệ thống. Nó stream một phản hồi từ model, thu thập các lời gọi tool, thực thi chúng, gắn thêm kết quả vào lịch sử tin nhắn, và lặp lại. Mọi tương tác — REPL, SDK, sub-agent, headless `--print` — đều chạy qua hàm đơn này. Nó yield các đối tượng `Message` mà UI tiêu thụ. Kiểu trả về của nó là một discriminated union (kiểu hợp nhất phân biệt) được gọi là `Terminal` mã hóa chính xác lý do vòng lặp dừng: hoàn thành bình thường, người dùng hủy, cạn kiệt token budget, can thiệp stop hook, đạt max turns, hoặc lỗi không thể phục hồi. Pattern generator — thay vì callback hay event emitter — cho backpressure tự nhiên, hủy bỏ sạch sẽ, và các trạng thái terminal có kiểu. Chương 5 bao gồm nội bộ của vòng lặp đầy đủ.

**2. Hệ thống Tool** (`Tool.ts`, `tools.ts`, `services/tools/`). Một tool là bất cứ thứ gì agent có thể làm trong thế giới: đọc file, chạy lệnh shell, chỉnh sửa code, tìm kiếm web. Sự đơn giản của mục đích đó ẩn giấu cơ chế đáng kể. Mỗi tool triển khai một interface phong phú bao gồm danh tính, schema, thực thi, quyền hạn, và rendering. Tool không chỉ là các hàm — chúng mang logic quyền hạn riêng, khai báo concurrency, báo cáo tiến trình, và rendering UI. Hệ thống phân vùng các lời gọi tool thành batch đồng thời và tuần tự, và một streaming executor bắt đầu các tool an toàn về concurrency trước khi model thậm chí hoàn thành phản hồi của nó. Chương 6 bao gồm interface tool đầy đủ và pipeline thực thi.

**3. Tasks** (`Task.ts`, `tasks/`). Task là các đơn vị công việc nền — chủ yếu là sub-agent. Chúng tuân theo một state machine: `pending -> running -> completed | failed | killed`. `AgentTool` sinh ra một generator `query()` mới với lịch sử tin nhắn, bộ tool, và chế độ quyền hạn riêng. Task trao cho Claude Code khả năng đệ quy: một agent có thể ủy quyền cho sub-agent, những sub-agent đó có thể ủy quyền tiếp.

**4. State** (hai tầng). Hệ thống duy trì state ở hai cấp độ. Một singleton có thể thay đổi (`STATE`) giữ ~80 trường cơ sở hạ tầng cấp phiên: thư mục làm việc, cấu hình model, theo dõi chi phí, bộ đếm telemetry, session ID. Nó được đặt một lần khi khởi động và được thay đổi trực tiếp — không có reactivity. Một reactive store tối giản (34 dòng, hình dạng Zustand) điều khiển UI: tin nhắn, chế độ input, phê duyệt tool, chỉ báo tiến trình. Sự tách biệt là có chủ ý: state cơ sở hạ tầng thay đổi hiếm khi và không cần kích hoạt re-render; state UI thay đổi liên tục và phải. Chương 3 bao gồm kiến trúc hai tầng chuyên sâu.

**5. Memory** (`memdir/`). Ngữ cảnh liên tục của agent qua các phiên làm việc. Ba tầng: cấp dự án (các file `CLAUDE.md` trong repo), cấp người dùng (`~/.claude/MEMORY.md`), và cấp nhóm (chia sẻ qua symlink). Khi bắt đầu phiên, hệ thống quét tất cả các file memory, phân tích frontmatter, và một LLM chọn những memory nào liên quan đến cuộc trò chuyện hiện tại. Memory là cách Claude Code "nhớ" các quy ước codebase, quyết định kiến trúc, và lịch sử debug của bạn.

**6. Hooks** (`hooks/`, `utils/hooks/`). Các interceptor lifecycle do người dùng định nghĩa, kích hoạt tại 27 sự kiện riêng biệt trên 4 loại thực thi: lệnh shell, prompt LLM một lần, cuộc trò chuyện agent nhiều lượt, và HTTP webhook. Hook có thể chặn thực thi tool, sửa đổi đầu vào, inject thêm ngữ cảnh, hoặc ngắt toàn bộ vòng lặp query. Hệ thống quyền hạn chính nó được triển khai một phần qua hook — hook `PreToolUse` có thể từ chối lời gọi tool trước khi prompt quyền hạn tương tác kịp kích hoạt.

---

## Con đường Vàng: Từ Phím nhấn đến Đầu ra

Truy vết một yêu cầu đơn qua hệ thống. Người dùng gõ "thêm xử lý lỗi vào hàm đăng nhập" và nhấn Enter.

```mermaid
sequenceDiagram
    participant U as Người dùng/REPL
    participant Q as Vòng lặp Query
    participant M as Model API
    participant SE as StreamingToolExecutor
    participant T as Hệ thống Tool
    participant R as Renderer

    U->>Q: UserMessage
    Q->>Q: Kiểm tra số token (auto-compact nếu cần)
    Q->>M: callModel() stream request
    M-->>Q: Token stream về
    M-->>SE: Phát hiện khối tool_use
    SE->>T: Bắt đầu tool an toàn về concurrency sớm
    T-->>SE: Kết quả (có thể hoàn thành trước model)
    M-->>Q: Phản hồi hoàn thành
    Q->>T: Thực thi các tool còn lại (tuần tự/đồng thời)
    T->>T: Xác thực → Hooks → Quyền hạn → Thực thi
    T-->>Q: ToolResultMessage
    Q->>R: Yield Message
    R->>U: Đầu ra terminal
    Q->>Q: Kiểm tra dừng: còn lời gọi tool? Tiếp tục vòng lặp
```

Ba điều cần chú ý về luồng này.

Thứ nhất, vòng lặp query là một generator, không phải chuỗi callback. REPL kéo tin nhắn từ nó qua `for await`, nghĩa là backpressure là tự nhiên — nếu UI không theo kịp, generator tạm dừng. Đây là lựa chọn có chủ ý so với event emitter hay observable stream.

Thứ hai, thực thi tool chồng lấp với stream từ model. `StreamingToolExecutor` không chờ model hoàn thành trước khi bắt đầu các tool an toàn về concurrency. Một lời gọi `Read` có thể hoàn thành và trả về kết quả trong khi model vẫn đang tạo ra phần còn lại của phản hồi. Đây là thực thi đầu cơ (speculative execution) — nếu đầu ra cuối cùng của model làm mất hiệu lực lời gọi tool (hiếm nhưng có thể), kết quả bị loại bỏ.

Thứ ba, toàn bộ vòng lặp là re-entrant. Khi model thực hiện lời gọi tool, kết quả được gắn thêm vào lịch sử tin nhắn, và vòng lặp gọi model lại với ngữ cảnh được cập nhật. Không có giai đoạn "xử lý kết quả tool" riêng biệt — tất cả là một vòng lặp. Model tự quyết định khi nào nó xong bằng cách đơn giản là không tạo thêm lời gọi tool nào nữa.

---

## Hệ thống Quyền hạn

Claude Code chạy các lệnh shell tùy ý trên máy của bạn. Nó chỉnh sửa file của bạn. Nó có thể sinh subprocess, thực hiện yêu cầu mạng, và sửa đổi lịch sử git của bạn. Không có hệ thống quyền hạn, đây là thảm họa bảo mật.

Hệ thống định nghĩa bảy chế độ quyền hạn, được sắp xếp từ được phép nhiều nhất đến ít nhất:

| Chế độ | Hành vi |
|--------|---------|
| `bypassPermissions` | Mọi thứ đều được phép. Không kiểm tra. Chỉ dùng nội bộ/kiểm thử. |
| `dontAsk` | Tất cả được phép, nhưng vẫn được ghi log. Không hỏi người dùng. |
| `auto` | Bộ phân loại transcript (LLM) quyết định cho phép/từ chối. |
| `acceptEdits` | Chỉnh sửa file tự động phê duyệt; tất cả các thay đổi khác yêu cầu xác nhận. |
| `default` | Chế độ tương tác tiêu chuẩn. Người dùng phê duyệt từng hành động. |
| `plan` | Chỉ đọc. Tất cả các thay đổi bị chặn. |
| `bubble` | Leo thang quyết định lên agent cha (chế độ sub-agent). |

Khi một lời gọi tool cần quyền hạn, việc giải quyết tuân theo một chuỗi nghiêm ngặt:

```mermaid
flowchart TD
    A["Lời gọi tool cần quyền hạn"] --> B{"Khớp quy tắc hook?"}
    B -->|Có| C["Dùng quyết định của hook"]
    B -->|Không| D{"tool.checkPermissions"}
    D -->|cho phép/từ chối| E["Xong"]
    D -->|hỏi/passthrough| F{"Chế độ quyền hạn?"}
    F -->|bypassPermissions/dontAsk| G["Cho phép"]
    F -->|plan| H["Từ chối thay đổi"]
    F -->|acceptEdits| I{"Ghi file?"}
    I -->|Có| G
    I -->|Không| J["Hỏi người dùng"]
    F -->|default| J
    F -->|auto| K["Bộ phân loại LLM đánh giá transcript"]
    F -->|bubble| L["Leo thang lên agent cha"]
    J --> M["Người dùng: cho phép một lần/phiên/mãi mãi hoặc từ chối"]
```

Chế độ `auto` đáng được chú ý đặc biệt. Nó chạy một lời gọi LLM riêng biệt, nhẹ nhàng để phân loại lời gọi tool đối chiếu với transcript cuộc trò chuyện. Bộ phân loại thấy một biểu diễn gọn của đầu vào tool và quyết định xem hành động có nhất quán với những gì người dùng yêu cầu không. Đây là chế độ cho phép Claude Code hoạt động bán tự động — phê duyệt các thao tác thông thường trong khi đánh dấu bất cứ thứ gì trông có vẻ lệch khỏi ý định của người dùng.

Sub-agent mặc định ở chế độ `bubble`, nghĩa là chúng không thể tự phê duyệt các hành động nguy hiểm của mình. Các yêu cầu quyền hạn lan truyền lên agent cha hoặc cuối cùng đến người dùng. Điều này ngăn một sub-agent chạy các lệnh phá hủy một cách lặng lẽ mà người dùng không bao giờ thấy.

---

## Kiến trúc Đa Provider

Claude Code nói chuyện với Claude qua bốn đường cơ sở hạ tầng khác nhau, tất cả đều trong suốt với phần còn lại của hệ thống.

```mermaid
graph LR
    F["getAnthropicClient()"] --> D["Direct API<br/>API key hoặc OAuth"]
    F --> B["AWS Bedrock<br/>AWS credentials + SSO"]
    F --> V["Google Vertex AI<br/>Google Auth + caching"]
    F --> A["Azure Foundry<br/>Azure credentials"]
    D --> SDK["Anthropic SDK Client"]
    B --> SDK
    V --> SDK
    A --> SDK
    SDK --> CL["callModel() trong vòng lặp query"]
```

Điểm mấu chốt là Anthropic SDK cung cấp các lớp wrapper cho từng nhà cung cấp cloud trình bày cùng một interface như direct API client. Factory `getAnthropicClient()` đọc biến môi trường và cấu hình để xác định provider nào sẽ dùng, xây dựng client phù hợp, và trả về nó. Từ điểm đó trở đi, `callModel()` và mọi consumer khác coi nó là Anthropic client chung.

Lựa chọn provider được xác định khi khởi động và lưu trong `STATE`. Vòng lặp query không bao giờ kiểm tra provider nào đang hoạt động. Điều này có nghĩa là chuyển từ Direct API sang Bedrock là thay đổi cấu hình, không phải thay đổi code — vòng lặp agent, hệ thống tool, và mô hình quyền hạn hoàn toàn không phụ thuộc vào provider.

---

## Hệ thống Build

Claude Code được phát hành vừa là công cụ nội bộ Anthropic vừa là npm package công khai. Cùng một codebase phục vụ cả hai, với các feature flag (cờ tính năng) tại compile-time kiểm soát những gì được đưa vào.

```typescript
// Import có điều kiện được bảo vệ bởi feature flag
const reactiveCompact = feature('REACTIVE_COMPACT')
  ? require('./services/compact/reactiveCompact.js')
  : null
```

Hàm `feature()` đến từ `bun:bundle`, API bundler tích hợp của Bun. Tại build time, mỗi feature flag giải quyết thành một boolean literal. Sau đó quá trình loại bỏ dead code của bundler loại bỏ hoàn toàn lời gọi `require()` khi flag là false — module không bao giờ được tải, không bao giờ được đưa vào bundle, và không bao giờ được phát hành.

Pattern này nhất quán: một guard `feature()` ở cấp cao nhất bao quanh lời gọi `require()`. `require()` được dùng thay vì `import` chính xác vì `require()` động có thể được loại bỏ hoàn toàn bởi bundler khi guard là false, trong khi `import()` động thì không thể (nó trả về một Promise mà bundler phải giữ lại).

Có một điều trớ trêu đáng chú ý. Các source map được phát hành với các bản npm đầu tiên chứa `sourcesContent` — TypeScript gốc đầy đủ, bao gồm các code path chỉ dùng nội bộ. Các feature flag đã loại bỏ thành công code runtime nhưng để lại source trong các map. Đây là cách source Claude Code trở nên có thể đọc công khai.

---

## Cách các Mảnh kết nối

Sáu abstraction tạo thành một đồ thị phụ thuộc:

```mermaid
graph TD
    Memory -->|"được tải khi bắt đầu phiên,<br/>được inject vào system prompt"| QL["Vòng lặp Query"]
    User --> REPL --> QL
    QL -->|lời gọi tool| TS["Hệ thống Tool"]
    TS -->|kết quả tool| QL
    QL -->|sinh ra| Tasks
    Tasks -->|vòng lặp query riêng| QL
    Tasks -->|bubble quyền hạn lên| REPL
    QL -->|kích hoạt| Hooks
    Hooks -->|PreToolUse: có thể chặn| TS
    Hooks -->|PostToolUse: có thể sửa đổi| TS
    Hooks -->|Stop hook: có thể kết thúc| QL
    QL -->|đọc/ghi| State
    State -->|STATE: singleton bootstrap| QL
    State -->|AppState: reactive store| REPL
```

Memory đưa vào vòng lặp query như một phần của system prompt. Vòng lặp query điều khiển thực thi tool. Kết quả tool đưa trở lại vào vòng lặp query dưới dạng tin nhắn. Task là các vòng lặp query đệ quy với lịch sử tin nhắn bị cô lập. Hook chặn vòng lặp query tại các điểm được định nghĩa. State được đọc và ghi bởi mọi thứ, với reactive store bắc cầu đến UI.

Phụ thuộc vòng tròn giữa vòng lặp query và hệ thống tool là đặc trưng định nghĩa của hệ thống. Model tạo ra lời gọi tool. Tool thực thi và tạo ra kết quả. Kết quả được gắn thêm vào lịch sử tin nhắn. Model thấy kết quả và quyết định làm gì tiếp theo. Chu kỳ này tiếp tục cho đến khi model ngừng tạo lời gọi tool hoặc một ràng buộc bên ngoài (token budget, max turns, người dùng hủy) chấm dứt nó.

Đây là cách chúng kết nối với các chương tiếp theo: con đường vàng từ đầu vào đến đầu ra là sợi chỉ chạy xuyên suốt toàn bộ cuốn sách. Chương 2 truy vết cách hệ thống khởi động đến điểm mà con đường này có thể thực thi. Chương 3 giải thích kiến trúc state hai tầng mà con đường đọc và ghi. Chương 4 bao gồm tầng API mà vòng lặp query gọi. Mỗi chương tiếp theo zoom vào một đoạn của con đường bạn vừa thấy từ đầu đến cuối.

---

## Áp dụng Điều này

Nếu bạn đang xây dựng một hệ thống agentic — bất kỳ hệ thống nào mà LLM quyết định hành động nào cần thực hiện tại runtime — đây là các pattern từ kiến trúc Claude Code có thể chuyển dùng.

**Pattern vòng lặp generator.** Dùng async generator làm vòng lặp agent của bạn, không phải callback hay event emitter. Generator cho bạn backpressure tự nhiên (consumer kéo theo tốc độ của họ), hủy bỏ sạch sẽ (`.return()` trên generator), và giá trị trả về có kiểu cho các trạng thái terminal. Vấn đề nó giải quyết: trong các vòng lặp agent dựa trên callback, khó biết khi nào vòng lặp "xong" và tại sao. Generator biến việc kết thúc thành một phần hạng nhất của hệ thống kiểu.

**Interface tool tự mô tả.** Mỗi tool nên khai báo sự an toàn concurrency, yêu cầu quyền hạn, và hành vi rendering của chính nó. Đừng đặt logic này trong một orchestrator trung tâm "biết về" từng tool. Vấn đề nó giải quyết: một orchestrator trung tâm trở thành god object phải được cập nhật mỗi khi thêm tool. Tool tự mô tả mở rộng tuyến tính — thêm tool N+1 không cần thay đổi code hiện có.

**Tách state cơ sở hạ tầng khỏi reactive state.** Không phải tất cả state đều cần kích hoạt cập nhật UI. Cấu hình phiên, theo dõi chi phí, và telemetry thuộc về một đối tượng đơn giản có thể thay đổi. Lịch sử tin nhắn, chỉ báo tiến trình, và hàng đợi phê duyệt thuộc về một reactive store. Vấn đề nó giải quyết: làm mọi thứ reactive thêm overhead subscription và độ phức tạp vào state thay đổi một lần khi khởi động và được đọc hàng nghìn lần. Hai tầng khớp với hai pattern truy cập.

**Chế độ quyền hạn, không phải kiểm tra quyền hạn.** Định nghĩa một bộ nhỏ các chế độ được đặt tên (plan, default, auto, bypass) và giải quyết mọi quyết định quyền hạn qua chế độ đó. Đừng rải các kiểm tra `if (isAllowed)` qua các triển khai tool. Vấn đề nó giải quyết: thực thi quyền hạn không nhất quán. Khi mọi tool đi qua cùng một chuỗi giải quyết dựa trên chế độ, bạn có thể lý luận về tư thế bảo mật của hệ thống bằng cách biết chế độ nào đang hoạt động.

**Kiến trúc agent đệ quy qua task.** Sub-agent nên là các instance mới của cùng một vòng lặp agent với lịch sử tin nhắn riêng, không phải các code path đặc biệt. Leo thang quyền hạn chảy lên trên qua chế độ `bubble`. Vấn đề nó giải quyết: logic sub-agent phân kỳ khỏi vòng lặp agent chính, dẫn đến các khác biệt tinh tế trong hành vi và xử lý lỗi. Nếu sub-agent là cùng một vòng lặp, nó kế thừa tất cả các đảm bảo giống nhau.
