# Chương 6: Tools — Từ Định nghĩa đến Thực thi

## Hệ thống Thần kinh

Chương 5 đã trình bày vòng lặp agent — `while(true)` stream các phản hồi model, thu thập lời gọi tool, và đưa kết quả trở lại. Vòng lặp là nhịp tim. Nhưng nhịp tim vô nghĩa nếu không có hệ thống thần kinh dịch "model muốn chạy `git status`" thành một lệnh shell thực tế, với kiểm tra quyền hạn, ngân sách kết quả, và xử lý lỗi.

Hệ thống tool là hệ thống thần kinh đó. Nó trải dài qua 40+ triển khai tool, một registry tập trung có feature-flag gating, một pipeline thực thi 14 bước, một bộ giải quyết quyền hạn với bảy chế độ, và một streaming executor bắt đầu tool trước khi model hoàn thành phản hồi.

Mọi lời gọi tool trong Claude Code — mỗi lần đọc file, mỗi lệnh shell, mỗi grep, mỗi điều phối sub-agent — đều chạy qua cùng một pipeline. Sự đồng nhất là mục đích: cho dù tool là Bash executor tích hợp hay MCP server bên thứ ba, nó nhận cùng validation, cùng kiểm tra quyền hạn, cùng ngân sách kết quả, cùng phân loại lỗi.

Interface `Tool` có khoảng 45 thành viên. Nghe có vẻ áp đảo, nhưng chỉ có năm thứ quan trọng để hiểu cách hệ thống hoạt động:

1. **`call()`** — thực thi tool
2. **`inputSchema`** — xác thực và phân tích đầu vào
3. **`isConcurrencySafe()`** — cái này có thể chạy song song không?
4. **`checkPermissions()`** — cái này có được phép không?
5. **`validateInput()`** — đầu vào này có ý nghĩa ngữ nghĩa không?

Mọi thứ khác — 12 phương thức rendering, hook analytics, gợi ý tìm kiếm — tồn tại để hỗ trợ các tầng UI và telemetry. Bắt đầu với năm cái, và phần còn lại sẽ rõ ràng.

---

## Interface Tool

### Ba Tham số Kiểu

Mọi tool được tham số hóa trên ba kiểu:

```typescript
Tool<Input extends AnyObject, Output, P extends ToolProgressData>
```

`Input` là một Zod object schema phục vụ hai nhiệm vụ: nó tạo ra JSON Schema gửi đến API (để model biết tham số nào cần cung cấp), và nó xác thực phản hồi của model tại runtime qua `safeParse`. `Output` là kiểu TypeScript của kết quả tool. `P` là kiểu progress event mà tool phát ra khi chạy — BashTool phát ra các chunk stdout, GrepTool phát ra số lượng kết quả khớp, AgentTool phát ra transcript sub-agent.

### buildTool() và Các Mặc định Fail-Closed

Không có định nghĩa tool nào trực tiếp xây dựng đối tượng `Tool`. Mọi tool đều đi qua `buildTool()`, một factory trải đối tượng mặc định dưới định nghĩa cụ thể của tool:

```typescript
// Pseudocode — minh họa pattern fail-closed
const SAFE_DEFAULTS = {
  isEnabled:         () => true,
  isParallelSafe:    () => false,   // Fail-closed: tool mới chạy tuần tự
  isReadOnly:        () => false,   // Fail-closed: được coi là ghi
  isDestructive:     () => false,
  checkPermissions:  (input) => ({ behavior: 'allow', updatedInput: input }),
}

function buildTool(definition) {
  return { ...SAFE_DEFAULTS, ...definition }  // Định nghĩa ghi đè mặc định
}
```

Các mặc định là fail-closed một cách có chủ ý nơi quan trọng cho an toàn. Một tool mới quên triển khai `isConcurrencySafe` mặc định thành `false` — nó chạy tuần tự, không bao giờ song song. Một tool quên `isReadOnly` mặc định thành `false` — hệ thống coi nó là thao tác ghi. Một tool quên `toAutoClassifierInput` trả về chuỗi rỗng — bộ phân loại bảo mật auto-mode bỏ qua nó, nghĩa là hệ thống quyền hạn chung xử lý nó thay vì bypass tự động.

Mặc định duy nhất *không* fail-closed là `checkPermissions`, trả về `allow`. Điều này có vẻ ngược lại cho đến khi bạn hiểu mô hình quyền hạn nhiều lớp: `checkPermissions` là logic cụ thể của tool chạy *sau* khi hệ thống quyền hạn chung đã đánh giá các quy tắc, hook, và chính sách dựa trên chế độ. Một tool trả về `allow` từ `checkPermissions` đang nói "Tôi không có phản đối cụ thể của tool" — nó không cấp quyền truy cập toàn bộ.

### Concurrency Phụ thuộc vào Đầu vào

Chữ ký `isConcurrencySafe(input: z.infer<Input>): boolean` nhận đầu vào đã được phân tích vì cùng một tool có thể an toàn với một số đầu vào và không an toàn với các đầu vào khác. BashTool là ví dụ chuẩn: `ls -la` là chỉ đọc và an toàn về concurrency, nhưng `rm -rf /tmp/build` thì không. Tool phân tích lệnh, phân loại mỗi lệnh con dựa trên các tập đã biết là an toàn, và chỉ trả về `true` khi mọi phần không trung tính đều là thao tác tìm kiếm hay đọc.

### Kiểu Trả về ToolResult

Mọi `call()` trả về một `ToolResult<T>`:

```typescript
type ToolResult<T> = {
  data: T
  newMessages?: (UserMessage | AssistantMessage | AttachmentMessage | SystemMessage)[]
  contextModifier?: (context: ToolUseContext) => ToolUseContext
}
```

`data` là đầu ra có kiểu được serialize thành khối nội dung `tool_result` của API. `newMessages` cho phép một tool inject thêm tin nhắn vào cuộc trò chuyện — AgentTool dùng điều này để gắn thêm transcript sub-agent. `contextModifier` là một hàm thay đổi `ToolUseContext` cho các tool tiếp theo — đây là cách `EnterPlanMode` chuyển chế độ quyền hạn. Context modifier chỉ được tôn trọng cho các tool không an toàn về concurrency; nếu tool của bạn chạy song song, modifier của nó được xếp hàng cho đến khi batch hoàn thành.

---

## ToolUseContext: God Object

`ToolUseContext` là túi ngữ cảnh lớn được xuyên qua mọi lời gọi tool. Nó có khoảng 40 trường. Đó là, theo bất kỳ định nghĩa hợp lý nào, một god object. Nó tồn tại vì sự thay thế còn tệ hơn.

Một tool như BashTool cần abort controller, file state cache, app state, lịch sử tin nhắn, bộ tool, kết nối MCP, và nửa chục UI callback. Threading những thứ này như các tham số riêng lẻ sẽ tạo ra các chữ ký hàm với 15+ đối số. Giải pháp thực dụng là một đối tượng ngữ cảnh duy nhất, được nhóm theo mối quan tâm:

**Cấu hình** (sub-object `options`): Bộ tool, tên model, kết nối MCP, cờ debug. Được đặt một lần khi bắt đầu query, hầu hết bất biến.

**State thực thi**: `abortController` để hủy, `readFileState` cho LRU file cache, `messages` cho toàn bộ lịch sử hội thoại. Chúng thay đổi trong quá trình thực thi.

**UI callback**: `setToolJSX`, `addNotification`, `requestPrompt`. Chỉ được nối dây trong các ngữ cảnh tương tác (REPL). Các chế độ SDK và headless để chúng là undefined.

**Ngữ cảnh agent**: `agentId`, `renderedSystemPrompt` (prompt cha đóng băng cho fork sub-agent — re-rendering có thể phân kỳ do feature flag warm-up và phá vỡ cache).

Biến thể sub-agent của `ToolUseContext` đặc biệt tiết lộ. Khi `createSubagentContext()` xây dựng ngữ cảnh cho agent con, nó đưa ra các lựa chọn có chủ ý về trường nào để chia sẻ và trường nào để cô lập: `setAppState` trở thành no-op cho async agent, `localDenialTracking` nhận một đối tượng mới, `contentReplacementState` được clone từ cha. Mỗi lựa chọn mã hóa một bài học học được từ một lỗi production.

---

## Registry

### getAllBaseTools(): Nguồn Sự thật Duy nhất

Hàm `getAllBaseTools()` trả về danh sách đầy đủ của mọi tool có thể tồn tại trong process hiện tại. Các tool luôn có mặt đến trước, sau đó là các tool được đưa vào có điều kiện được kiểm soát bởi feature flag:

```typescript
const SleepTool = feature('PROACTIVE') || feature('KAIROS')
  ? require('./tools/SleepTool/SleepTool.js').SleepTool
  : null
```

Import `feature()` từ `bun:bundle` được giải quyết tại thời điểm bundle. Khi `feature('AGENT_TRIGGERS')` là false tĩnh, bundler loại bỏ toàn bộ lời gọi `require()` — dead code elimination giữ binary nhỏ gọn.

### assembleToolPool(): Hợp nhất Tool Tích hợp và MCP

Bộ tool cuối cùng đến với model đến từ `assembleToolPool()`:

1. Lấy các tool tích hợp (với lọc deny-rule, ẩn chế độ REPL, và kiểm tra `isEnabled()`)
2. Lọc MCP tool theo deny rule
3. Sắp xếp mỗi phân vùng theo thứ tự bảng chữ cái theo tên
4. Nối: tool tích hợp (tiền tố) + MCP tool (hậu tố)

Cách tiếp cận sort-then-concatenate không phải là sở thích thẩm mỹ. API server đặt một điểm ngắt prompt-cache sau tool tích hợp cuối cùng. Một sort phẳng trên tất cả tool sẽ xen kẽ MCP tool vào danh sách tool tích hợp, và thêm hoặc xóa một MCP tool sẽ dịch chuyển vị trí tool tích hợp, vô hiệu hóa cache.

---

## Pipeline Thực thi 14 Bước

Hàm `checkPermissionsAndCallTool()` là nơi ý định trở thành hành động. Mọi lời gọi tool đều đi qua 14 bước này.

```mermaid
graph TD
    S1[1. Tra cứu Tool] --> S2[2. Kiểm tra Hủy]
    S2 --> S3[3. Xác thực Zod]
    S3 -->|Thất bại| ERR1[Lỗi xác thực đầu vào]
    S3 -->|Qua| S4[4. Xác thực Ngữ nghĩa]
    S4 -->|Thất bại| ERR2[Lỗi cụ thể tool]
    S4 -->|Qua| S5[5. Bắt đầu Classifier Đầu cơ]
    S5 --> S6[6. Backfill Đầu vào - clone, không mutate]
    S6 --> S7[7. Hook PreToolUse]
    S7 -->|Hook từ chối| ERR3[Từ chối hook]
    S7 -->|Hook dừng| STOP[Hủy thực thi]
    S7 -->|Qua| S8[8. Giải quyết Quyền hạn]
    S8 --> S9{9. Quyền hạn Bị từ chối?}
    S9 -->|Có| ERR4[Kết quả từ chối quyền hạn]
    S9 -->|Không| S10[10. Thực thi Tool]
    S10 --> S11[11. Ngân sách Kết quả]
    S11 --> S12[12. Hook PostToolUse]
    S12 --> S13[13. Tin nhắn Mới]
    S13 --> S14[14. Xử lý Lỗi]
    S14 --> DONE[Kết quả Tool → Lịch sử Hội thoại]

    S10 -->|Ném| S14

    style ERR1 fill:#f66
    style ERR2 fill:#f66
    style ERR3 fill:#f66
    style ERR4 fill:#f66
    style STOP fill:#f66
```

### Bước 1-4: Validation

**Tra cứu Tool** dự phòng sang `getAllBaseTools()` cho các kết quả khớp alias, xử lý transcript từ các phiên cũ hơn nơi tool được đổi tên. **Kiểm tra Hủy** ngăn tính toán lãng phí trên các lời gọi tool được xếp hàng trước khi Ctrl+C lan truyền. **Xác thực Zod** bắt sự không khớp kiểu; cho các tool bị trì hoãn, lỗi gắn thêm một gợi ý để gọi ToolSearch trước. **Xác thực Ngữ nghĩa** vượt ra ngoài tuân thủ schema — FileEditTool từ chối các chỉnh sửa no-op, BashTool chặn `sleep` độc lập khi MonitorTool có sẵn.

### Bước 5-6: Chuẩn bị

**Bắt đầu Classifier Đầu cơ** khởi động bộ phân loại bảo mật auto-mode song song cho các lệnh Bash, cắt giảm hàng trăm mili giây khỏi common path. **Backfill Đầu vào** clone đầu vào đã phân tích và thêm các trường phái sinh (mở rộng `~/foo.txt` thành đường dẫn tuyệt đối) cho hook và quyền hạn, bảo tồn bản gốc cho sự ổn định transcript.

### Bước 7-9: Quyền hạn

**Hook PreToolUse** là cơ chế mở rộng — chúng có thể đưa ra quyết định quyền hạn, sửa đổi đầu vào, inject ngữ cảnh, hoặc dừng thực thi hoàn toàn. **Giải quyết Quyền hạn** bắc cầu hook và hệ thống quyền hạn chung: nếu một hook đã quyết định, đó là cuối cùng; nếu không `canUseTool()` kích hoạt khớp quy tắc, kiểm tra cụ thể tool, mặc định dựa trên chế độ, và prompt tương tác. **Xử lý Từ chối Quyền hạn** xây dựng thông báo lỗi và thực thi hook `PermissionDenied`.

### Bước 10-14: Thực thi và Dọn dẹp

**Thực thi Tool** chạy `call()` thực tế với đầu vào gốc. **Ngân sách Kết quả** lưu đầu ra quá lớn vào `~/.claude/tool-results/{hash}.txt` và thay thế bằng một preview. **Hook PostToolUse** có thể sửa đổi đầu ra MCP hoặc chặn tiếp tục. **Tin nhắn Mới** được gắn thêm (transcript sub-agent, system reminder). **Xử lý Lỗi** phân loại lỗi cho telemetry, trích xuất các chuỗi an toàn từ các tên có thể bị xáo trộn, và phát OTel event.

---

## Hệ thống Quyền hạn

### Bảy Chế độ

| Chế độ | Hành vi |
|--------|---------|
| `default` | Kiểm tra cụ thể tool; hỏi người dùng cho các thao tác không được nhận dạng |
| `acceptEdits` | Tự động cho phép chỉnh sửa file; hỏi cho các thao tác khác |
| `plan` | Chỉ đọc — từ chối tất cả thao tác ghi |
| `dontAsk` | Tự động từ chối bất cứ thứ gì thường sẽ hỏi (agent nền) |
| `bypassPermissions` | Cho phép mọi thứ mà không hỏi |
| `auto` | Dùng bộ phân loại transcript để quyết định (feature-flagged) |
| `bubble` | Chế độ nội bộ cho sub-agent leo thang lên cha |

### Chuỗi Giải quyết

Khi một lời gọi tool đến giải quyết quyền hạn:

1. **Quyết định hook**: Nếu một hook PreToolUse đã trả về `allow` hoặc `deny`, đó là cuối cùng.
2. **Khớp quy tắc**: Ba bộ quy tắc — `alwaysAllowRules`, `alwaysDenyRules`, `alwaysAskRules` — khớp trên tên tool và các mẫu nội dung tùy chọn. `Bash(git *)` khớp bất kỳ lệnh Bash nào bắt đầu bằng `git`.
3. **Kiểm tra cụ thể tool**: Phương thức `checkPermissions()` của tool. Hầu hết trả về `passthrough`.
4. **Mặc định dựa trên chế độ**: `bypassPermissions` cho phép mọi thứ. `plan` từ chối ghi. `dontAsk` từ chối hỏi.
5. **Prompt tương tác**: Trong chế độ `default` và `acceptEdits`, các quyết định chưa được giải quyết hiển thị một prompt.
6. **Bộ phân loại auto-mode**: Một bộ phân loại hai giai đoạn (model nhanh, sau đó extended thinking cho các trường hợp mơ hồ).

Biến thể `safetyCheck` có một boolean `classifierApprovable`: các chỉnh sửa `.claude/` và `.git/` là `classifierApprovable: true` (bất thường nhưng đôi khi hợp lệ), trong khi các nỗ lực bypass đường dẫn Windows là `classifierApprovable: false` (hầu như luôn là đối nghịch).

### Quy tắc Quyền hạn và Khớp

Quy tắc quyền hạn được lưu dưới dạng đối tượng `PermissionRule` với ba phần: `source` truy vết xuất xứ (userSettings, projectSettings, localSettings, cliArg, policySettings, session, v.v.), `ruleBehavior` (allow, deny, ask), và `ruleValue` với tên tool và mẫu nội dung tùy chọn.

Trường `ruleContent` cho phép khớp chi tiết. `Bash(git *)` cho phép bất kỳ lệnh Bash nào bắt đầu bằng `git`. `Edit(/src/**)` cho phép chỉnh sửa chỉ trong `/src`. `Fetch(domain:example.com)` cho phép lấy từ một domain cụ thể. Quy tắc không có `ruleContent` khớp tất cả lời gọi của tool đó.

Bộ khớp quyền hạn của BashTool phân tích lệnh qua `parseForSecurity()` (bộ phân tích cú pháp AST bash) và tách các lệnh ghép thành các lệnh con. Nếu phân tích cú pháp AST thất bại (cú pháp phức tạp với heredoc hoặc subshell lồng nhau), bộ khớp trả về `() => true` — fail-safe, nghĩa là hook luôn chạy. Giả định là nếu lệnh quá phức tạp để phân tích, nó quá phức tạp để tự tin loại trừ khỏi kiểm tra an toàn.

### Chế độ Bubble cho Sub-Agent

Sub-agent trong các pattern coordinator-worker không thể hiển thị prompt quyền hạn — chúng không có terminal. Chế độ `bubble` khiến các yêu cầu quyền hạn lan truyền lên ngữ cảnh cha. Agent coordinator, chạy trong thread chính với quyền truy cập terminal, xử lý prompt và gửi quyết định xuống.

---

## Tải Tool Trì hoãn

Các tool với `shouldDefer: true` được gửi đến API với `defer_loading: true` — tên và mô tả nhưng không phải schema tham số đầy đủ. Điều này giảm kích thước prompt ban đầu. Để sử dụng một tool bị trì hoãn, model phải trước tiên gọi `ToolSearchTool` để tải schema của nó. Chế độ thất bại rất mang tính chỉ dẫn: gọi một tool bị trì hoãn mà không tải nó khiến Zod validation thất bại (tất cả tham số có kiểu đến dưới dạng chuỗi), và hệ thống gắn thêm một gợi ý phục hồi có mục tiêu.

Tải trì hoãn cũng cải thiện tỷ lệ cache hit: các tool được gửi với `defer_loading: true` chỉ đóng góp tên của chúng vào prompt, vì vậy thêm hoặc xóa một MCP tool bị trì hoãn thay đổi prompt bằng một vài token thay vì hàng trăm.

---

## Ngân sách Kết quả

### Giới hạn Kích thước Mỗi Tool

Mỗi tool khai báo `maxResultSizeChars`:

| Tool | maxResultSizeChars | Lý do |
|------|-------------------|-------|
| BashTool | 30.000 | Đủ cho hầu hết đầu ra hữu ích |
| FileEditTool | 100.000 | Diff có thể lớn nhưng model cần chúng |
| GrepTool | 100.000 | Kết quả tìm kiếm với dòng ngữ cảnh tích lũy nhanh |
| FileReadTool | Vô hạn | Tự giới hạn qua giới hạn token riêng; lưu trữ sẽ tạo ra vòng lặp Read vô hạn |

Khi kết quả vượt quá ngưỡng, nội dung đầy đủ được lưu vào đĩa và được thay thế bằng wrapper `<persisted-output>` chứa một preview và đường dẫn file. Model sau đó có thể dùng `Read` để truy cập đầu ra đầy đủ nếu cần.

### Ngân sách Tổng cộng Mỗi Cuộc trò chuyện

Ngoài giới hạn mỗi tool, `ContentReplacementState` theo dõi một ngân sách tổng cộng trên toàn bộ cuộc trò chuyện, ngăn chặn cái chết bởi nghìn vết cắt — nhiều tool mỗi cái trả về 90% giới hạn cá nhân của chúng vẫn có thể áp đảo cửa sổ ngữ cảnh.

---

## Điểm nổi bật Của Từng Tool

### BashTool: Tool Phức tạp Nhất

BashTool là tool phức tạp nhất của hệ thống cho đến nay. Nó phân tích các lệnh ghép, phân loại lệnh con là chỉ đọc hay ghi, quản lý task nền, phát hiện đầu ra hình ảnh bằng magic byte, và triển khai mô phỏng sed để xem trước chỉnh sửa an toàn.

Phân tích lệnh ghép đặc biệt thú vị. `splitCommandWithOperators()` chia lệnh như `cd /tmp && mkdir build && ls build` thành các lệnh con riêng lẻ. Mỗi cái được phân loại dựa trên các tập lệnh đã biết là an toàn (`BASH_SEARCH_COMMANDS`, `BASH_READ_COMMANDS`, `BASH_LIST_COMMANDS`). Một lệnh ghép là chỉ đọc chỉ khi TẤT CẢ các phần không trung tính đều an toàn. Tập trung tính (echo, printf) bị bỏ qua — chúng không làm cho lệnh chỉ đọc, nhưng cũng không làm cho nó ghi.

Mô phỏng sed (`_simulatedSedEdit`) đáng được chú ý đặc biệt. Khi người dùng phê duyệt một lệnh sed trong hộp thoại quyền hạn, hệ thống tính trước kết quả bằng cách chạy lệnh sed trong sandbox và nắm bắt đầu ra. Kết quả được tính trước được inject vào đầu vào như `_simulatedSedEdit`. Khi `call()` thực thi, nó áp dụng bản chỉnh sửa trực tiếp, bỏ qua thực thi shell. Điều này đảm bảo rằng những gì người dùng xem trước là chính xác những gì được ghi — không phải là một lần thực thi lại có thể tạo ra kết quả khác nếu file thay đổi giữa preview và thực thi.

### FileEditTool: Phát hiện Staleness

FileEditTool tích hợp với `readFileState`, LRU cache của nội dung file và timestamp được duy trì qua cuộc trò chuyện. Trước khi áp dụng chỉnh sửa, nó kiểm tra liệu file có bị sửa đổi kể từ khi model đọc nó lần cuối không. Nếu file bị cũ — bị sửa đổi bởi một process nền, một tool khác, hoặc người dùng — chỉnh sửa bị từ chối với một thông báo yêu cầu model đọc lại file trước.

Khớp mờ trong `findActualString()` xử lý trường hợp phổ biến nơi model sai một chút về khoảng trắng. Nó chuẩn hóa khoảng trắng và kiểu trích dẫn trước khi khớp, vì vậy một chỉnh sửa nhắm vào `old_string` với khoảng trắng ở cuối vẫn khớp với nội dung thực tế của file. Cờ `replace_all` cho phép thay thế hàng loạt; không có nó, các kết quả khớp không duy nhất bị từ chối, yêu cầu model cung cấp đủ ngữ cảnh để xác định một vị trí duy nhất.

### FileReadTool: Trình đọc Linh hoạt

FileReadTool là tool tích hợp duy nhất với `maxResultSizeChars: Infinity`. Nếu đầu ra Read được lưu vào đĩa, model sẽ cần Read file được lưu trữ, bản thân nó có thể vượt quá giới hạn, tạo ra vòng lặp vô hạn. Tool thay vào đó tự giới hạn qua ước tính token và cắt bớt tại nguồn.

Tool này đặc biệt linh hoạt: nó đọc các file văn bản với số dòng, hình ảnh (trả về các khối nội dung multimodal base64), PDF (qua `extractPDFPages()`), Jupyter notebook (qua `readNotebook()`), và thư mục (dự phòng sang `ls`). Nó chặn các đường dẫn thiết bị nguy hiểm (`/dev/zero`, `/dev/random`, `/dev/stdin`) và xử lý các quirk tên file screenshot macOS (U+202F narrow no-break space vs khoảng trắng thông thường trong tên file "Screen Shot").

### GrepTool: Phân trang qua head_limit

GrepTool bọc `ripGrep()` và thêm cơ chế phân trang qua `head_limit`. Mặc định là 250 mục — đủ cho kết quả hữu ích nhưng đủ nhỏ để tránh bùng nổ ngữ cảnh. Khi bị cắt bớt, phản hồi bao gồm `appliedLimit: 250`, báo hiệu model dùng `offset` trong lần gọi tiếp theo để phân trang. Một `head_limit: 0` rõ ràng tắt giới hạn hoàn toàn.

GrepTool tự động loại trừ sáu thư mục VCS (`.git`, `.svn`, `.hg`, `.bzr`, `.jj`, `.sl`). Tìm kiếm bên trong `.git/objects` hầu như không bao giờ là điều model muốn, và việc vô tình đưa vào các file pack nhị phân sẽ vượt qua ngân sách token.

### AgentTool và Context Modifier

AgentTool sinh ra các sub-agent chạy vòng lặp query của riêng chúng. `call()` của nó trả về `newMessages` chứa transcript của sub-agent, và tùy chọn là một `contextModifier` lan truyền các thay đổi state trở lại cha. Vì AgentTool mặc định không an toàn về concurrency, nhiều lời gọi tool Agent trong một phản hồi đơn chạy tuần tự — context modifier của mỗi sub-agent được áp dụng trước khi sub-agent tiếp theo bắt đầu. Trong chế độ coordinator, pattern đảo ngược: coordinator điều phối các sub-agent cho các task độc lập, và kiểm tra `isAgentSwarmsEnabled()` mở khóa thực thi agent song song.

---

## Cách Tool Tương tác với Lịch sử Tin nhắn

Kết quả tool không chỉ đơn giản là trả dữ liệu về model. Chúng tham gia vào cuộc trò chuyện như các tin nhắn có cấu trúc.

API mong đợi kết quả tool như các đối tượng `ToolResultBlockParam` tham chiếu khối `tool_use` gốc bằng ID. Hầu hết tool serialize thành văn bản. FileReadTool có thể serialize thành các khối nội dung hình ảnh (base64-encoded) cho các phản hồi multimodal. BashTool phát hiện đầu ra hình ảnh bằng cách kiểm tra magic byte trong stdout và chuyển sang các khối hình ảnh tương ứng.

`ToolResult.newMessages` là cách tool mở rộng cuộc trò chuyện vượt ra ngoài pattern gọi-và-phản hồi đơn giản. **Transcript agent**: AgentTool inject lịch sử tin nhắn của sub-agent như các attachment message. **System reminder**: Các tool memory inject các system message xuất hiện sau kết quả tool — hiển thị với model ở lượt tiếp theo nhưng bị loại bỏ ở ranh giới `normalizeMessagesForAPI`. **Attachment message**: Kết quả hook, ngữ cảnh bổ sung, và chi tiết lỗi mang metadata có cấu trúc mà model có thể tham chiếu ở các lượt tiếp theo.

Hàm `contextModifier` là cơ chế cho các tool thay đổi môi trường thực thi. Khi `EnterPlanMode` thực thi, nó trả về một modifier đặt chế độ quyền hạn thành `'plan'`. Khi `ExitWorktree` thực thi, nó sửa đổi thư mục làm việc. Các modifier này là cách duy nhất để một tool ảnh hưởng đến các tool tiếp theo — mutation trực tiếp của `ToolUseContext` là không thể vì ngữ cảnh được spread-copy trước mỗi lời gọi tool. Hạn chế chỉ tuần tự được thực thi bởi tầng phối hợp: nếu hai tool đồng thời đều sửa đổi thư mục làm việc, cái nào thắng?

---

## Áp dụng Điều này: Thiết kế Hệ thống Tool

**Mặc định fail-closed.** Các tool mới nên bảo thủ cho đến khi được đánh dấu rõ ràng khác. Một lập trình viên quên đặt một cờ nhận hành vi an toàn, không phải hành vi nguy hiểm.

**An toàn phụ thuộc vào đầu vào.** `isConcurrencySafe(input)` và `isReadOnly(input)` nhận đầu vào đã phân tích vì cùng một tool với các đầu vào khác nhau có hồ sơ an toàn khác nhau. Một registry tool đánh dấu BashTool là "luôn tuần tự" là đúng nhưng lãng phí.

**Phân tầng quyền hạn của bạn.** Kiểm tra cụ thể tool, khớp dựa trên quy tắc, mặc định dựa trên chế độ, prompt tương tác, và bộ phân loại tự động đều xử lý các trường hợp khác nhau. Không có cơ chế đơn lẻ nào là đủ.

**Ngân sách kết quả, không chỉ đầu vào.** Giới hạn token trên đầu vào là tiêu chuẩn. Nhưng kết quả tool có thể có kích thước tùy ý và chúng tích lũy qua các lượt. Giới hạn mỗi tool ngăn chặn bùng nổ cá nhân. Giới hạn cuộc trò chuyện tổng cộng ngăn chặn tràn tích lũy.

**Làm cho phân loại lỗi an toàn với telemetry.** Trong các build minified, `error.constructor.name` bị xáo trộn. Hàm `classifyToolError()` trích xuất chuỗi an toàn thông tin nhất có sẵn — các thông báo an toàn với telemetry, mã errno, tên lỗi ổn định — mà không bao giờ ghi thông báo lỗi thô vào analytics.

---

## Tiếp theo là Gì

Chương này truy vết cách một lời gọi tool đơn lẻ chảy từ định nghĩa qua validation, quyền hạn, thực thi, và ngân sách kết quả. Nhưng model hiếm khi chỉ yêu cầu một tool tại một thời điểm. Cách các tool được phối hợp thành các batch đồng thời là chủ đề của Chương 7.
