# Chương 5: Vòng lặp Agent

## Nhịp Tim

Chương 4 đã trình bày cách tầng API biến đổi cấu hình thành các HTTP request stream — cách client được xây dựng, cách system prompt được lắp ráp, cách phản hồi đến dưới dạng server-sent event. Tầng đó xử lý *cơ chế* nói chuyện với model. Nhưng một lời gọi API đơn lẻ không phải là agent. Một agent là một vòng lặp: gọi model, thực thi tool, đưa kết quả trở lại, gọi model lại, cho đến khi công việc hoàn thành.

Mọi hệ thống đều có một trung tâm trọng lực. Trong cơ sở dữ liệu, đó là storage engine. Trong compiler, đó là biểu diễn trung gian. Trong Claude Code, đó là `query.ts` — một file đơn 1.730 dòng chứa async generator chạy mọi tương tác, từ lần nhấn phím đầu tiên trong REPL đến lời gọi tool cuối cùng của một lần gọi headless `--print`.

Đây không phải là cường điệu. Chỉ có đúng một code path nói chuyện với model, thực thi tool, quản lý ngữ cảnh, phục hồi lỗi, và quyết định khi nào dừng. Code path đó là hàm `query()`. REPL gọi nó. SDK gọi nó. Sub-agent gọi nó. Headless runner gọi nó. Nếu bạn đang dùng Claude Code, bạn đang ở bên trong `query()`.

File này dày đặc, nhưng nó không phức tạp theo cách mà các hệ thống phân cấp kế thừa rối rắm là phức tạp. Nó phức tạp theo cách mà một tàu ngầm phức tạp: một thân tàu duy nhất với nhiều hệ thống dự phòng, mỗi cái được thêm vào vì đại dương đã tìm ra đường vào. Mỗi nhánh `if` đều có một câu chuyện. Mỗi thông báo lỗi bị giữ lại đại diện cho một lỗi thực tế nơi một consumer SDK ngắt kết nối giữa chừng phục hồi. Mỗi ngưỡng circuit breaker đã được tinh chỉnh dựa trên các phiên thực tế đã đốt hàng nghìn lời gọi API trong vòng lặp vô hạn.

Chương này truy vết toàn bộ vòng lặp, từ đầu đến cuối. Cuối cùng, bạn sẽ hiểu không chỉ những gì xảy ra, mà còn tại sao mỗi cơ chế tồn tại và điều gì phá vỡ nếu không có nó.

---

## Tại sao là Async Generator

Câu hỏi kiến trúc đầu tiên: tại sao vòng lặp agent là một generator và không phải là một event emitter dựa trên callback?

```typescript
// Đơn giản hóa — cho thấy khái niệm, không phải kiểu chính xác
async function* agentLoop(params: LoopParams): AsyncGenerator<Message | Event, TerminalReason>
```

Chữ ký thực tế yield một số kiểu tin nhắn và sự kiện và trả về một discriminated union mã hóa lý do vòng lặp dừng.

Ba lý do, theo thứ tự quan trọng.

**Backpressure.** Một event emitter kích hoạt cho dù consumer có sẵn sàng hay không. Một generator chỉ yield khi consumer gọi `.next()`. Khi React renderer của REPL đang bận vẽ frame trước, generator tự nhiên tạm dừng. Khi một consumer SDK đang xử lý kết quả tool, generator chờ. Không có buffer overflow, không có tin nhắn bị mất, không có vấn đề "producer nhanh / consumer chậm".

**Ngữ nghĩa giá trị trả về.** Kiểu trả về của generator là `Terminal` — một discriminated union mã hóa chính xác lý do vòng lặp dừng. Đó là hoàn thành bình thường? Người dùng hủy? Cạn kiệt token budget? Can thiệp stop hook? Giới hạn max-turns? Lỗi model không thể phục hồi? Có 10 trạng thái terminal riêng biệt. Caller không cần subscribe vào sự kiện "end" và hy vọng payload chứa lý do. Họ nhận nó như một giá trị trả về có kiểu từ `for await...of` hay `yield*`.

**Khả năng kết hợp qua `yield*`.** Hàm `query()` bên ngoài ủy quyền cho `queryLoop()` với `yield*`, minh bạch chuyển tiếp mọi giá trị được yield và kết quả trả về cuối cùng. Các sub-generator như `handleStopHooks()` dùng cùng pattern. Điều này tạo ra một chuỗi trách nhiệm sạch sẽ không cần callback, không cần promise bọc promise, không cần boilerplate chuyển tiếp sự kiện.

Lựa chọn này có một chi phí — async generator trong JavaScript không thể được "tua lại" hay fork. Nhưng vòng lặp agent không cần cái nào. Nó là một state machine di chuyển nghiêm ngặt về phía trước.

Một chi tiết tinh tế nữa: cú pháp `function*` làm cho hàm *lười*. Body không thực thi cho đến lần gọi `.next()` đầu tiên. Điều này có nghĩa là `query()` trả về ngay lập tức — tất cả quá trình khởi tạo nặng (snapshot cấu hình, prefetch memory, budget tracker) chỉ xảy ra khi consumer bắt đầu kéo giá trị. Trong REPL, điều này có nghĩa là rendering pipeline React đã được thiết lập trước khi dòng đầu tiên của vòng lặp chạy.

---

## Những gì Caller Cung cấp

Trước khi truy vết vòng lặp, cần biết những gì đưa vào:

```typescript
// Đơn giản hóa — minh họa các trường chính
type LoopParams = {
  messages: Message[]
  prompt: SystemPrompt
  permissionCheck: CanUseToolFn
  context: ToolUseContext
  source: QuerySource         // 'repl', 'sdk', 'agent:xyz', 'compact', v.v.
  maxTurns?: number
  budget?: { total: number }  // Task budget cấp API
  deps?: LoopDeps             // Được inject để kiểm thử
}
```

Các trường đáng chú ý:

- **`querySource`**: Một chuỗi discriminant như `'repl_main_thread'`, `'sdk'`, `'agent:xyz'`, `'compact'`, hay `'session_memory'`. Nhiều điều kiện rẽ nhánh trên trường này. Agent compact dùng `querySource: 'compact'` để guard giới hạn blocking không gây deadlock (agent compact cần chạy để *giảm* số lượng token).

- **`taskBudget`**: Task budget cấp API (`output_config.task_budget`). Khác với tính năng token budget auto-continue `+500k`. `total` là ngân sách cho toàn bộ lượt agentic; `remaining` được tính mỗi lần lặp từ sử dụng API tích lũy và điều chỉnh qua các ranh giới compaction.

- **`deps`**: Dependency injection tùy chọn. Mặc định là `productionDeps()`. Đây là điểm nối nơi kiểm thử hoán đổi các lời gọi model giả, compaction giả, và UUID xác định.

- **`canUseTool`**: Một hàm trả về liệu một tool nhất định có được phép không. Đây là tầng quyền hạn — nó kiểm tra cài đặt tin cậy, quyết định hook, và chế độ quyền hạn hiện tại.

---

## Điểm Vào Hai Tầng

API công khai là một wrapper mỏng xung quanh vòng lặp thực:

Hàm bên ngoài bọc vòng lặp bên trong, theo dõi các lệnh xếp hàng nào được tiêu thụ trong lượt. Sau khi vòng lặp bên trong hoàn thành, các lệnh đã tiêu thụ được đánh dấu là `'completed'`. Nếu vòng lặp ném hoặc generator bị đóng qua `.return()`, các thông báo hoàn thành không bao giờ kích hoạt — một lượt thất bại không nên đánh dấu các lệnh là đã được xử lý thành công. Các lệnh được xếp hàng trong một lượt (qua lệnh slash `/` hay thông báo task) được đánh dấu `'started'` bên trong vòng lặp và `'completed'` trong wrapper. Nếu vòng lặp ném hoặc generator bị đóng qua `.return()`, các thông báo hoàn thành không bao giờ kích hoạt. Đây là có chủ ý — một lượt thất bại không nên đánh dấu các lệnh là đã được xử lý thành công.

---

## Đối tượng State

Vòng lặp mang state của nó trong một đối tượng có kiểu duy nhất:

```typescript
// Đơn giản hóa — minh họa các trường chính
type LoopState = {
  messages: Message[]
  context: ToolUseContext
  turnCount: number
  transition: Continue | undefined
  // ... cộng với bộ đếm phục hồi, theo dõi compaction, summary đang chờ, v.v.
}
```

Mười trường. Mỗi trường xứng đáng có mặt:

| Trường | Tại sao Tồn tại |
|--------|-----------------|
| `messages` | Lịch sử hội thoại, tăng mỗi lần lặp |
| `toolUseContext` | Ngữ cảnh có thể thay đổi: tool, abort controller, state agent, tùy chọn |
| `autoCompactTracking` | Theo dõi state compaction: bộ đếm lượt, ID lượt, số lần thất bại liên tiếp, cờ compacted |
| `maxOutputTokensRecoveryCount` | Số lần thử phục hồi đa lượt cho giới hạn output token (tối đa 3) |
| `hasAttemptedReactiveCompact` | Guard một lần để chống vòng lặp reactive compaction vô hạn |
| `maxOutputTokensOverride` | Được đặt thành 64K trong quá trình leo thang, xóa sau đó |
| `pendingToolUseSummary` | Một promise từ summary Haiku của lần lặp trước, được giải quyết trong quá trình stream hiện tại |
| `stopHookActive` | Ngăn chạy lại stop hook sau lần thử lại blocking |
| `turnCount` | Bộ đếm đơn điệu, được kiểm tra đối chiếu với `maxTurns` |
| `transition` | Lý do lần lặp trước tiếp tục — `undefined` ở lần lặp đầu tiên |

### Transition Bất biến trong Vòng lặp Có thể Thay đổi

Đây là pattern xuất hiện ở mọi câu lệnh `continue` trong vòng lặp:

```typescript
const next: State = {
  messages: [...messagesForQuery, ...assistantMessages, ...toolResults],
  toolUseContext: toolUseContextWithQueryTracking,
  autoCompactTracking: tracking,
  turnCount: nextTurnCount,
  maxOutputTokensRecoveryCount: 0,
  hasAttemptedReactiveCompact: false,
  pendingToolUseSummary: nextPendingToolUseSummary,
  maxOutputTokensOverride: undefined,
  stopHookActive,
  transition: { reason: 'next_turn' },
}
state = next
```

Mọi điểm tiếp tục đều xây dựng một đối tượng `State` mới hoàn chỉnh. Không phải `state.messages = newMessages`. Không phải `state.turnCount++`. Tái xây dựng đầy đủ. Lợi ích là mọi transition đều tự mô tả. Bạn có thể đọc bất kỳ điểm `continue` nào và thấy chính xác trường nào thay đổi và trường nào được giữ nguyên. Trường `transition` trên state mới ghi lại *lý do* vòng lặp tiếp tục — các kiểm thử assert trên trường này để xác minh rằng đường phục hồi đúng đã kích hoạt.

---

## Thân Vòng lặp

Đây là luồng thực thi đầy đủ của một lần lặp duy nhất, nén thành skeleton của nó:

```mermaid
stateDiagram-v2
    [*] --> ContextPipeline: Destructure state,\nbắt đầu prefetch

    ContextPipeline --> ModelStreaming: Message sẵn sàng
    note right of ContextPipeline
        Ngân sách kết quả tool
        → Snip compact
        → Microcompact
        → Context collapse
        → Auto-compact
        → Guard giới hạn blocking
    end note

    ModelStreaming --> PostStream: Stream hoàn thành
    ModelStreaming --> ErrorHandling: Ngoại lệ được ném

    note right of ModelStreaming
        Cấu hình streaming executor
        Chọn model (có thể thay đổi)
        Backfill observable input
        Giữ lại lỗi có thể phục hồi
        Cấp tool cho streaming executor
        Xả kết quả đã hoàn thành
    end note

    ErrorHandling --> Terminal_Error: Không thể phục hồi
    ErrorHandling --> ContextPipeline: Thử lại model dự phòng

    PostStream --> DoneCheck: Không có tool use
    PostStream --> ToolExecution: Có tool use

    DoneCheck --> Terminal_Complete: Tất cả kiểm tra qua
    DoneCheck --> ContextPipeline: Cần phục hồi\n(413, max_output,\nstop hook blocking)

    ToolExecution --> Terminal_Abort: Người dùng hủy / hook dừng
    ToolExecution --> ContextPipeline: Tái xây dựng state,\ntiếp tục vòng lặp
    note right of ToolExecution
        Thực thi tool (stream hoặc batch)
        Tạo summary cho lần lặp tiếp
        Inject attachment, memory, skill
        Xả hàng đợi lệnh
        Làm mới tool (MCP)
        Kiểm tra max turns
    end note
```

Đó là toàn bộ vòng lặp. Mọi tính năng trong Claude Code — từ memory đến sub-agent đến phục hồi lỗi — đều đưa vào hoặc lấy ra từ cấu trúc lần lặp đơn này.

---

## Quản lý Ngữ cảnh: Bốn Tầng Nén

Trước mỗi lời gọi API, lịch sử tin nhắn đi qua tối đa bốn giai đoạn quản lý ngữ cảnh. Chúng chạy theo một thứ tự cụ thể, và thứ tự đó quan trọng.

```mermaid
graph TD
    A[Tin nhắn thô] --> B[Ngân sách Kết quả Tool]
    B --> C[Snip Compact]
    C --> D[Microcompact]
    D --> E[Context Collapse]
    E --> F[Auto-Compact]
    F --> G[Tin nhắn cho lời gọi API]

    B -.- B1[Thực thi giới hạn kích thước mỗi tin nhắn]
    C -.- C1[Vật lý loại bỏ tin nhắn cũ]
    D -.- D1[Loại bỏ kết quả tool theo tool_use_id]
    E -.- E1[Thay thế span bằng summary]
    F -.- F1[Tóm tắt toàn bộ hội thoại]
```

### Tầng 0: Ngân sách Kết quả Tool

Trước bất kỳ nén nào, `applyToolResultBudget()` thực thi giới hạn kích thước mỗi tin nhắn trên kết quả tool. Các tool không có `maxResultSizeChars` hữu hạn được miễn trừ.

### Tầng 1: Snip Compact

Thao tác nhẹ nhất. Snip vật lý loại bỏ các tin nhắn cũ khỏi mảng, yield một tin nhắn ranh giới để báo hiệu việc loại bỏ cho UI. Nó báo cáo số lượng token được giải phóng, và con số đó được đưa vào kiểm tra ngưỡng của auto-compact.

### Tầng 2: Microcompact

Microcompact loại bỏ các kết quả tool không còn cần thiết, được xác định bằng `tool_use_id`. Đối với microcompact được cache (chỉnh sửa API cache), tin nhắn ranh giới được trì hoãn cho đến sau phản hồi API. Lý do: ước tính token phía client không đáng tin cậy. `cache_deleted_input_tokens` thực tế từ phản hồi API cho bạn biết những gì thực sự được giải phóng.

### Tầng 3: Context Collapse

Context collapse thay thế các span hội thoại bằng summary. Nó chạy trước auto-compact, và thứ tự này có chủ ý: nếu collapse giảm ngữ cảnh xuống dưới ngưỡng auto-compact, auto-compact trở thành no-op. Điều này bảo tồn ngữ cảnh chi tiết thay vì thay thế mọi thứ bằng một summary nguyên khối duy nhất.

### Tầng 4: Auto-Compact

Thao tác nặng nhất: nó fork toàn bộ cuộc trò chuyện Claude để tóm tắt lịch sử. Triển khai có một circuit breaker — sau 3 lần thất bại liên tiếp, nó ngừng thử. Điều này ngăn chặn tình huống ác mộng quan sát được trong production: các phiên bị kẹt trên giới hạn ngữ cảnh đốt 250K lời gọi API mỗi ngày trong vòng lặp compact-fail-retry vô hạn.

### Ngưỡng Auto-Compact

Các ngưỡng được rút ra từ cửa sổ ngữ cảnh của model:

```
effectiveContextWindow = contextWindow - min(modelMaxOutput, 20000)

Ngưỡng (tương đối với effectiveContextWindow):
  Auto-compact kích hoạt:      effectiveWindow - 13.000
  Giới hạn blocking (cứng):   effectiveWindow - 3.000
```

| Hằng số | Giá trị | Mục đích |
|---------|---------|---------|
| `AUTOCOMPACT_BUFFER_TOKENS` | 13.000 | Khoảng đệm dưới cửa sổ hiệu quả cho trigger auto-compact |
| `MANUAL_COMPACT_BUFFER_TOKENS` | 3.000 | Dự trữ không gian để `/compact` vẫn hoạt động |
| `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES` | 3 | Ngưỡng circuit breaker |

Bộ đệm 13.000 token có nghĩa là auto-compact kích hoạt rõ rệt trước giới hạn cứng. Khoảng cách giữa ngưỡng auto-compact và giới hạn blocking là nơi reactive compact hoạt động — nếu auto-compact chủ động thất bại hay bị tắt, reactive compact bắt lỗi 413 và compact theo yêu cầu.

### Đếm Token

Hàm chuẩn `tokenCountWithEstimation` kết hợp số lượng token được API báo cáo có thẩm quyền (từ phản hồi gần đây nhất) với ước tính thô cho các tin nhắn được thêm sau phản hồi đó. Xấp xỉ là bảo thủ — nó sai về phía số lượng cao hơn, có nghĩa là auto-compact kích hoạt hơi sớm thay vì hơi muộn.

---

## Model Streaming

### Vòng lặp callModel()

Lời gọi API xảy ra bên trong vòng lặp `while(attemptWithFallback)` cho phép model fallback:

```typescript
let attemptWithFallback = true
while (attemptWithFallback) {
  attemptWithFallback = false
  try {
    for await (const message of deps.callModel({ messages, systemPrompt, tools, signal })) {
      // Xử lý mỗi tin nhắn được stream
    }
  } catch (innerError) {
    if (innerError instanceof FallbackTriggeredError && fallbackModel) {
      currentModel = fallbackModel
      attemptWithFallback = true
      continue
    }
    throw innerError
  }
}
```

Khi được bật, một `StreamingToolExecutor` bắt đầu thực thi tool ngay khi các khối `tool_use` của chúng đến trong quá trình stream — không phải sau khi phản hồi đầy đủ hoàn thành. Cách các tool được phối hợp thành các batch đồng thời là chủ đề của Chương 7.

### Pattern Giữ lại

Đây là một trong những pattern quan trọng nhất trong file. Các lỗi có thể phục hồi bị ẩn khỏi yield stream:

```typescript
let withheld = false
if (contextCollapse?.isWithheldPromptTooLong(message)) withheld = true
if (reactiveCompact?.isWithheldPromptTooLong(message)) withheld = true
if (isWithheldMaxOutputTokens(message)) withheld = true
if (!withheld) yield yieldMessage
```

Tại sao giữ lại? Vì các consumer SDK — Cowork, ứng dụng desktop — kết thúc phiên trên bất kỳ tin nhắn nào có trường `error`. Nếu bạn yield một lỗi prompt-too-long rồi thành công phục hồi qua reactive compaction, consumer đã ngắt kết nối rồi. Vòng lặp phục hồi tiếp tục chạy, nhưng không ai đang lắng nghe. Vì vậy lỗi bị giữ lại, đẩy vào `assistantMessages` để các kiểm tra phục hồi downstream có thể tìm thấy nó. Nếu tất cả các đường phục hồi thất bại, tin nhắn bị giữ lại cuối cùng được hiển thị.

### Model Fallback

Khi `FallbackTriggeredError` bị bắt (nhu cầu cao trên model chính), vòng lặp chuyển model và thử lại. Nhưng thinking signature gắn với model — phát lại một khối protected-thinking từ một model sang model dự phòng khác gây ra lỗi 400. Code loại bỏ các khối signature trước khi thử lại. Tất cả các tin nhắn assistant mồ côi từ lần thử thất bại được đặt tombstone để UI loại bỏ chúng.

---

## Phục hồi Lỗi: Thang Leo thang

Phục hồi lỗi trong query.ts không phải là một chiến lược đơn lẻ. Đó là một thang của các can thiệp ngày càng quyết liệt hơn, mỗi cái được kích hoạt khi cái trước thất bại.

```mermaid
graph TD
    E[Phát hiện lỗi] --> W[Giữ lại khỏi stream]

    W --> P{Prompt quá dài?}
    W --> M{Max output token?}
    W --> I{Lỗi kích thước media?}

    P -->|Có| C1[1. Xả context collapse]
    C1 -->|Vẫn 413| C2[2. Reactive compact]
    C2 -->|Thất bại| S1[Hiển thị lỗi, thoát]

    M -->|Có| M1[1. Leo thang 8K → 64K]
    M1 -->|Vẫn đạt| M2[2. Phục hồi đa lượt x3]
    M2 -->|Cạn kiệt| S2[Hiển thị lỗi, thoát]

    I -->|Có| I1[1. Reactive compact]
    I1 -->|Thất bại| S3[Hiển thị lỗi, thoát]

    style S1 fill:#f66
    style S2 fill:#f66
    style S3 fill:#f66
```

### Guard Vòng Xoáy Tử thần

Chế độ thất bại nguy hiểm nhất là vòng lặp vô hạn. Code có nhiều guard:

1. **`hasAttemptedReactiveCompact`**: Cờ một lần. Reactive compact kích hoạt một lần mỗi loại lỗi.
2. **`MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3`**: Giới hạn cứng trên số lần thử phục hồi đa lượt.
3. **Circuit breaker trên auto-compact**: Sau 3 lần thất bại liên tiếp, auto-compact ngừng thử hoàn toàn.
4. **Không có stop hook trên phản hồi lỗi**: Code trả về rõ ràng trước khi đến stop hook khi tin nhắn cuối cùng là lỗi API. Chú thích giải thích: "lỗi -> hook blocking -> thử lại -> lỗi -> ... (hook inject thêm token mỗi chu kỳ)."
5. **`hasAttemptedReactiveCompact` được bảo tồn qua các lần thử lại stop hook**: Khi một stop hook trả về lỗi blocking và buộc thử lại, guard reactive compact được bảo tồn. Chú thích ghi lại bug: "Đặt lại thành false ở đây gây ra vòng lặp vô hạn đốt hàng nghìn lời gọi API."

Mỗi guard này được thêm vào vì ai đó đã gặp chế độ thất bại trong production.

---

## Ví dụ Cụ thể: "Sửa bug trong auth.ts"

Để làm cho vòng lặp cụ thể, hãy truy vết một tương tác thực qua ba lần lặp.

**Người dùng gõ:** `Sửa bug null pointer trong src/auth/validate.ts`

**Lần lặp 1: Model đọc file.**

Vòng lặp vào. Quản lý ngữ cảnh chạy (không cần nén — hội thoại ngắn). Model stream một phản hồi: "Hãy để tôi xem file." Nó phát ra một khối `tool_use` đơn: `Read({ file_path: "src/auth/validate.ts" })`. Streaming executor thấy một tool an toàn về concurrency và bắt đầu ngay lập tức. Đến khi model hoàn thành văn bản phản hồi, nội dung file đã ở trong bộ nhớ.

Xử lý sau stream: model đã dùng một tool, vì vậy chúng ta vào đường tool-use. Kết quả Read (nội dung file với số dòng) được đẩy vào `toolResults`. Một promise summary Haiku được khởi động ở nền. State được tái xây dựng với các tin nhắn mới, `transition: { reason: 'next_turn' }`, và vòng lặp tiếp tục.

**Lần lặp 2: Model chỉnh sửa file.**

Quản lý ngữ cảnh chạy lại (vẫn dưới ngưỡng). Model stream: "Tôi thấy bug trên dòng 42 — `userId` có thể là null." Nó phát ra `Edit({ file_path: "src/auth/validate.ts", old_string: "const user = getUser(userId)", new_string: "if (!userId) return { error: 'unauthorized' }\nconst user = getUser(userId)" })`.

Edit không an toàn về concurrency, vì vậy streaming executor xếp hàng nó cho đến khi phản hồi hoàn thành. Sau đó pipeline thực thi 14 bước kích hoạt: xác thực Zod qua, backfill đầu vào mở rộng đường dẫn, hook PreToolUse kiểm tra quyền hạn (người dùng phê duyệt), và bản chỉnh sửa được áp dụng. Summary Haiku đang chờ từ lần lặp 1 giải quyết trong quá trình stream — kết quả của nó được yield như một `ToolUseSummaryMessage`. State được tái xây dựng, vòng lặp tiếp tục.

**Lần lặp 3: Model tuyên bố hoàn thành.**

Model stream: "Tôi đã sửa bug null pointer bằng cách thêm một mệnh đề guard." Không có khối `tool_use`. Chúng ta vào đường "done". Phục hồi prompt-too-long? Không cần. Max output token? Không. Stop hook chạy — không có lỗi blocking. Kiểm tra token budget qua. Vòng lặp trả về `{ reason: 'completed' }`.

Tổng cộng: ba lời gọi API, hai thực thi tool, một prompt quyền hạn người dùng. Vòng lặp xử lý thực thi tool stream, tóm tắt Haiku chồng lấp với lời gọi API, và toàn bộ pipeline quyền hạn — tất cả qua cùng một cấu trúc `while(true)`.

---

## Token Budget

Người dùng có thể yêu cầu token budget cho một lượt (ví dụ `+500k`). Hệ thống budget quyết định có nên tiếp tục hay dừng sau khi model hoàn thành phản hồi.

`checkTokenBudget` đưa ra quyết định nhị phân tiếp tục/dừng với ba quy tắc:

1. **Subagent luôn dừng.** Budget là khái niệm cấp cao nhất.
2. **Ngưỡng hoàn thành ở 90%.** Nếu `turnTokens < budget * 0.9`, tiếp tục.
3. **Phát hiện lợi nhuận giảm dần.** Sau 3+ lần tiếp tục, nếu cả delta hiện tại và trước đó đều dưới 500 token, dừng sớm. Model đang tạo ra ngày càng ít đầu ra hơn mỗi lần tiếp tục.

Khi quyết định là "tiếp tục", một tin nhắn nudge được inject cho model biết còn bao nhiêu budget.

---

## Stop Hook: Buộc Model Tiếp tục Làm việc

Stop hook chạy khi model hoàn thành mà không yêu cầu bất kỳ tool use nào — nó nghĩ nó đã xong. Các hook đánh giá liệu nó có thực sự *xong* không.

Pipeline chạy phân loại template job, kích hoạt các task nền (gợi ý prompt, trích xuất memory), và sau đó thực thi stop hook đúng nghĩa. Khi một stop hook trả về lỗi blocking — "bạn nói bạn đã xong, nhưng linter tìm thấy 3 lỗi" — các lỗi được gắn thêm vào lịch sử tin nhắn và vòng lặp tiếp tục với `stopHookActive: true`. Cờ này ngăn chạy lại các hook giống nhau trong lần thử lại.

Khi một stop hook báo hiệu `preventContinuation`, vòng lặp thoát ngay lập tức với `{ reason: 'stop_hook_prevented' }`.

---

## State Transition: Danh mục Đầy đủ

Mọi lần thoát khỏi vòng lặp đều là một trong hai loại: một `Terminal` (vòng lặp trả về) hoặc một `Continue` (vòng lặp lặp lại).

### Trạng thái Terminal (10 lý do)

| Lý do | Trigger |
|-------|---------|
| `blocking_limit` | Số token ở giới hạn cứng, auto-compact TẮT |
| `image_error` | ImageSizeError, ImageResizeError, hoặc lỗi media không thể phục hồi |
| `model_error` | Ngoại lệ API/model không thể phục hồi |
| `aborted_streaming` | Người dùng hủy trong quá trình stream model |
| `prompt_too_long` | 413 bị giữ lại sau khi tất cả phục hồi cạn kiệt |
| `completed` | Hoàn thành bình thường (không có tool use, hoặc budget cạn, hoặc lỗi API) |
| `stop_hook_prevented` | Stop hook rõ ràng chặn tiếp tục |
| `aborted_tools` | Người dùng hủy trong quá trình thực thi tool |
| `hook_stopped` | Hook PreToolUse dừng tiếp tục |
| `max_turns` | Đạt giới hạn `maxTurns` |

### Trạng thái Continue (7 lý do)

| Lý do | Trigger |
|-------|---------|
| `collapse_drain_retry` | Context collapse đã xả các collapse được staged trên 413 |
| `reactive_compact_retry` | Reactive compact thành công sau 413 hoặc lỗi media |
| `max_output_tokens_escalate` | Đạt giới hạn 8K, leo thang lên 64K |
| `max_output_tokens_recovery` | 64K vẫn bị đạt, phục hồi đa lượt (tối đa 3 lần) |
| `stop_hook_blocking` | Stop hook trả về lỗi blocking, phải thử lại |
| `token_budget_continuation` | Token budget chưa cạn, tin nhắn nudge được inject |
| `next_turn` | Tiếp tục tool-use bình thường |

---

## Kết quả Tool Mồ côi: Lưới An toàn Giao thức

Giao thức API yêu cầu mỗi khối `tool_use` phải được theo sau bởi một `tool_result`. Hàm `yieldMissingToolResultBlocks` tạo các tin nhắn `tool_result` lỗi cho mọi khối `tool_use` mà model đã phát nhưng không bao giờ nhận được kết quả tương ứng. Không có lưới an toàn này, một sự cố trong quá trình stream sẽ để lại các khối `tool_use` mồ côi gây ra lỗi giao thức trong lần gọi API tiếp theo.

Nó kích hoạt ở ba nơi: handler lỗi bên ngoài (model crash), handler dự phòng (chuyển model giữa stream), và handler hủy (người dùng ngắt). Mỗi đường có một thông báo lỗi khác nhau, nhưng cơ chế là giống nhau.

---

## Xử lý Hủy: Hai Đường

Hủy có thể xảy ra ở hai điểm: trong quá trình stream và trong quá trình thực thi tool. Mỗi có hành vi riêng biệt.

**Hủy trong quá trình stream**: Streaming executor (nếu hoạt động) xả các kết quả còn lại, tạo ra `tool_result` tổng hợp cho các tool đã xếp hàng. Không có executor, `yieldMissingToolResultBlocks` lấp đầy khoảng trống. Kiểm tra `signal.reason` phân biệt giữa hủy cứng (Ctrl+C) và submit-interrupt (người dùng gõ một tin nhắn mới) — submit-interrupt bỏ qua tin nhắn ngắt vì tin nhắn người dùng đã xếp hàng đã cung cấp ngữ cảnh.

**Hủy trong quá trình thực thi tool**: Logic tương tự, với tham số `toolUse: true` trên tin nhắn ngắt báo hiệu cho UI rằng các tool đang trong tiến trình.

---

## Quy tắc Thinking

Các khối thinking/redacted_thinking của Claude có ba quy tắc bất khả xâm phạm:

1. Một tin nhắn chứa khối thinking phải là một phần của query có `max_thinking_length > 0`
2. Một khối thinking không thể là khối cuối cùng trong tin nhắn
3. Các khối thinking phải được bảo tồn trong suốt quỹ đạo assistant

Vi phạm bất kỳ quy tắc nào trong số này tạo ra các lỗi API mờ ám. Code xử lý chúng ở một số nơi: handler dự phòng loại bỏ các khối signature (gắn với model), pipeline compaction bảo tồn phần đuôi được bảo vệ, và tầng microcompact không bao giờ chạm vào các khối thinking.

---

## Dependency Injection

Kiểu `QueryDeps` cố tình hẹp — bốn dependency, không phải bốn mươi:

Bốn dependency được inject: caller model, bộ compact, bộ microcompact, và UUID generator. Các kiểm thử truyền `deps` vào tham số vòng lặp để inject fake trực tiếp. Dùng `typeof fn` cho các định nghĩa kiểu giữ cho các chữ ký đồng bộ tự động. Bên cạnh `State` có thể thay đổi và `QueryDeps` có thể inject, một `QueryConfig` bất biến được chụp ảnh một lần tại điểm vào `query()` — feature flag, state phiên, và biến môi trường được nắm bắt một lần và không bao giờ đọc lại. Sự phân tách ba chiều (state có thể thay đổi, config bất biến, dep có thể inject) làm cho vòng lặp có thể kiểm thử và làm cho việc tái cấu trúc cuối cùng thành một reducer `step(state, event, config)` thuần túy trở nên đơn giản.

---

## Áp dụng Điều này: Xây dựng Vòng lặp Agent của Bạn

**Dùng generator, không phải callback.** Backpressure là miễn phí. Ngữ nghĩa giá trị trả về là miễn phí. Khả năng kết hợp qua `yield*` là miễn phí. Vòng lặp agent di chuyển nghiêm ngặt về phía trước — bạn không bao giờ cần tua lại hay fork.

**Làm cho state transition rõ ràng.** Tái xây dựng đối tượng state đầy đủ tại mọi điểm `continue`. Sự dài dòng là tính năng — nó ngăn các lỗi cập nhật một phần và làm cho mỗi transition tự mô tả.

**Giữ lại các lỗi có thể phục hồi.** Nếu consumer của bạn ngắt kết nối khi có lỗi, đừng yield lỗi cho đến khi bạn biết phục hồi đã thất bại. Đẩy chúng vào buffer nội bộ, thử phục hồi, và hiển thị chỉ khi cạn kiệt.

**Phân tầng quản lý ngữ cảnh của bạn.** Các thao tác nhẹ trước (loại bỏ), các thao tác nặng sau (tóm tắt). Điều này bảo tồn ngữ cảnh chi tiết khi có thể và chỉ dự phòng sang summary nguyên khối khi cần thiết.

**Thêm circuit breaker cho mọi lần thử lại.** Mỗi cơ chế phục hồi trong `query.ts` có một giới hạn rõ ràng: 3 lần thất bại auto-compact, 3 lần thử phục hồi max-output, 1 lần thử reactive compact. Không có các giới hạn này, phiên production đầu tiên kích hoạt vòng lặp retry-on-failure sẽ đốt ngân sách API của bạn qua đêm.

Skeleton vòng lặp agent tối thiểu, nếu bạn bắt đầu từ đầu:

```
async function* agentLoop(params) {
  let state = initState(params)
  while (true) {
    const context = compressIfNeeded(state.messages)
    const response = await callModel(context)
    if (response.error) {
      if (canRecover(response.error, state)) { state = recoverState(state); continue }
      return { reason: 'error' }
    }
    if (!response.toolCalls.length) return { reason: 'completed' }
    const results = await executeTools(response.toolCalls)
    state = { ...state, messages: [...context, response.message, ...results] }
  }
}
```

Mọi tính năng trong vòng lặp của Claude Code đều là sự mở rộng của một trong các bước này. Bốn tầng nén mở rộng bước 3 (nén). Pattern giữ lại mở rộng lời gọi model. Thang leo thang mở rộng phục hồi lỗi. Stop hook mở rộng lối thoát "không có tool use". Bắt đầu với skeleton này. Chỉ thêm mỗi sự mở rộng khi bạn gặp vấn đề mà nó giải quyết.

---

## Tóm tắt

Vòng lặp agent là 1.730 dòng của một `while(true)` đơn lẻ làm tất cả mọi thứ. Nó stream các phản hồi model, thực thi tool đồng thời, nén ngữ cảnh qua bốn tầng, phục hồi từ năm danh mục lỗi, theo dõi token budget với phát hiện lợi nhuận giảm dần, chạy stop hook có thể buộc model trở lại làm việc, quản lý pipeline prefetch cho memory và skill, và tạo ra một discriminated union có kiểu về chính xác lý do nó dừng.

Đây là file quan trọng nhất trong hệ thống vì nó là file duy nhất chạm vào mọi subsystem khác. Pipeline ngữ cảnh đưa vào nó. Hệ thống tool đưa ra khỏi nó. Phục hồi lỗi bao quanh nó. Hook chặn nó. Tầng state tồn tại qua nó. UI render từ nó.

Nếu bạn hiểu `query()`, bạn hiểu Claude Code. Mọi thứ khác là ngoại vi.
