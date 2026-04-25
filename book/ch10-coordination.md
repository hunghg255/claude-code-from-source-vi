# Chương 10: Task, Điều Phối, và Swarm

## Giới Hạn Của Một Luồng Đơn

Chương 8 đã trình bày cách tạo một sub-agent -- vòng đời 15 bước để xây dựng một ngữ cảnh thực thi độc lập từ một định nghĩa agent. Chương 9 đã trình bày cách làm cho các lần spawn song song trở nên kinh tế thông qua việc khai thác prompt cache. Nhưng tạo agent và quản lý agent là hai vấn đề khác nhau. Chương này giải quyết vấn đề thứ hai.

Một agent loop đơn -- một model, một cuộc hội thoại, một tool tại một thời điểm -- có thể hoàn thành một lượng công việc đáng kể. Nó có thể đọc file, chỉnh sửa code, chạy test, tìm kiếm web, và lý luận về các vấn đề phức tạp. Nhưng nó có giới hạn.

Giới hạn đó không phải là về trí tuệ. Đó là về tính song song (parallelism) và phạm vi (scope). Một lập trình viên đang thực hiện tái cấu trúc lớn cần cập nhật 40 file, chạy test sau mỗi batch, và xác minh không có gì bị hỏng. Một cuộc di chuyển codebase đụng đến frontend, backend, và tầng database cùng lúc. Một review code kỹ lưỡng đọc hàng chục file trong khi chạy bộ test ở nền. Đây không phải là những vấn đề khó hơn -- chúng rộng hơn. Chúng đòi hỏi khả năng làm nhiều việc cùng lúc, ủy quyền công việc cho các chuyên gia, và điều phối các kết quả.

Câu trả lời của Claude Code cho vấn đề này không phải là một cơ chế mà là một tập hợp các pattern điều phối (orchestration patterns) theo lớp, mỗi pattern phù hợp với một hình dạng công việc khác nhau. Background task cho các lệnh fire-and-forget. Coordinator mode cho kiến trúc quản lý-nhân viên. Swarm team cho cộng tác ngang hàng (peer-to-peer). Và một giao thức truyền thông thống nhất kết nối tất cả lại với nhau.

Tầng điều phối trải rộng khoảng 40 file trong `tools/AgentTool/`, `tasks/`, `coordinator/`, `tools/SendMessageTool/`, và `utils/swarm/`. Mặc dù rộng như vậy, thiết kế được neo vào một state machine duy nhất mà tất cả các pattern đều chia sẻ. Hiểu state machine đó -- trừu tượng hóa `Task` trong `Task.ts` -- là điều kiện tiên quyết để hiểu mọi thứ khác.

Chương này truy vết toàn bộ stack, từ nền tảng task state machine lên đến các topology đa agent phức tạp nhất.

---

## Task State Machine

Mọi thao tác nền trong Claude Code -- một lệnh shell, một sub-agent, một phiên remote, một workflow script -- đều được theo dõi như một *task*. Trừu tượng hóa task nằm trong `Task.ts` và cung cấp mô hình trạng thái thống nhất mà phần còn lại của tầng điều phối xây dựng trên đó.

### Bảy Loại Task

Hệ thống định nghĩa bảy loại task, mỗi loại đại diện cho một mô hình thực thi khác nhau:

Bảy loại task là: `local_bash` (lệnh shell nền), `local_agent` (sub-agent nền), `remote_agent` (phiên remote), `in_process_teammate` (teammate trong swarm), `local_workflow` (thực thi workflow script), `monitor_mcp` (giám sát MCP server), và `dream` (suy nghĩ nền đầu cơ).

`local_bash` và `local_agent` là những workhorse -- lần lượt là lệnh shell nền và sub-agent nền. `in_process_teammate` là primitive (nguyên tố) của swarm. `remote_agent` kết nối đến các môi trường Claude Code Runtime từ xa. `local_workflow` chạy các script đa bước. `monitor_mcp` giám sát sức khỏe MCP server. `dream` là loại bất thường nhất -- một task nền để agent suy nghĩ đầu cơ trong khi chờ input từ người dùng.

Mỗi loại có một tiền tố một ký tự ID để nhận dạng trực quan ngay lập tức:

| Loại | Tiền tố | Ví dụ ID |
|------|--------|------------|
| `local_bash` | `b` | `b4k2m8x1` |
| `local_agent` | `a` | `a7j3n9p2` |
| `remote_agent` | `r` | `r1h5q6w4` |
| `in_process_teammate` | `t` | `t3f8s2v5` |
| `local_workflow` | `w` | `w6c9d4y7` |
| `monitor_mcp` | `m` | `m2g7k1z8` |
| `dream` | `d` | `d5b4n3r6` |

Task ID sử dụng tiền tố một ký tự (a cho agent, b cho bash, t cho teammate, v.v.) theo sau là 8 ký tự chữ-số ngẫu nhiên từ bảng chữ cái an toàn không phân biệt hoa thường (chữ số cộng với chữ thường). Điều này tạo ra khoảng 2,8 nghìn tỷ tổ hợp -- đủ để chống lại các cuộc tấn công symlink brute-force vào các file đầu ra task trên đĩa.

Khi bạn thấy `a7j3n9p2` trong một dòng log, bạn biết ngay đó là một background agent. Khi thấy `b4k2m8x1`, là một lệnh shell. Tiền tố là một tối ưu vi mô cho người đọc, nhưng trong một hệ thống có thể có hàng chục task đồng thời, nó rất quan trọng.

### Năm Trạng Thái

Vòng đời là một đồ thị có hướng đơn giản không có chu trình:

```mermaid
stateDiagram-v2
    pending --> running: bắt đầu thực thi
    running --> completed: kết thúc bình thường
    running --> failed: lỗi
    running --> killed: hủy / người dùng dừng
```

`pending` là trạng thái ngắn giữa khi đăng ký và lần thực thi đầu tiên. `running` có nghĩa là task đang tích cực thực hiện công việc. Ba trạng thái kết thúc là `completed` (thành công), `failed` (lỗi), và `killed` (bị dừng rõ ràng bởi người dùng, coordinator, hoặc tín hiệu hủy). Một hàm trợ giúp bảo vệ chống tương tác với các task đã kết thúc:

```typescript
export function isTerminalTaskStatus(status: TaskStatus): boolean {
  return status === 'completed' || status === 'failed' || status === 'killed'
}
```

Hàm này xuất hiện ở khắp nơi -- trong các guard kiểm tra message injection, logic eviction, dọn dẹp orphan, và routing SendMessage quyết định liệu có nên xếp hàng một message hay resume một agent đã chết.

### Trạng Thái Cơ Sở

Mọi trạng thái task đều mở rộng `TaskStateBase`, mang các trường mà tất cả bảy loại đều chia sẻ:

```typescript
export type TaskStateBase = {
  id: string              // ID ngẫu nhiên có tiền tố
  type: TaskType          // Discriminator
  status: TaskStatus      // Vị trí vòng đời hiện tại
  description: string     // Tóm tắt có thể đọc được bởi người
  toolUseId?: string      // Khối tool_use đã tạo ra task này
  startTime: number       // Timestamp tạo ra
  endTime?: number        // Timestamp trạng thái kết thúc
  totalPausedMs?: number  // Thời gian tạm dừng tích lũy
  outputFile: string      // Đường dẫn đĩa cho đầu ra streaming
  outputOffset: number    // Con trỏ đọc cho đầu ra tăng dần
  notified: boolean       // Liệu việc hoàn thành đã được báo cáo cho parent chưa
}
```

Hai trường đáng chú ý. `outputFile` là cầu nối giữa thực thi bất đồng bộ và cuộc hội thoại của parent -- mọi task ghi đầu ra của nó vào một file trên đĩa, và parent có thể đọc nó tăng dần thông qua `outputOffset`. `notified` ngăn chặn các thông báo trùng lặp; một khi parent đã được thông báo rằng một task đã hoàn thành, cờ chuyển sang `true` và thông báo không bao giờ được gửi lại. Không có guard này, một task hoàn thành giữa hai lần polling liên tiếp của hàng đợi thông báo sẽ tạo ra các thông báo trùng lặp, khiến model nghĩ rằng hai task đã hoàn thành khi chỉ có một.

### Trạng Thái Agent Task

`LocalAgentTaskState` là biến thể phức tạp nhất, mang mọi thứ cần thiết để quản lý vòng đời đầy đủ của một background sub-agent:

```typescript
export type LocalAgentTaskState = TaskStateBase & {
  type: 'local_agent'
  agentId: string
  prompt: string
  selectedAgent?: AgentDefinition
  agentType: string
  model?: string
  abortController?: AbortController
  pendingMessages: string[]       // Xếp hàng qua SendMessage
  isBackgrounded: boolean         // Task này ban đầu có phải là foreground agent không?
  retain: boolean                 // UI đang giữ task này
  diskLoaded: boolean             // Transcript sidechain đã được tải
  evictAfter?: number             // Thời hạn GC
  progress?: AgentProgress
  lastReportedToolCount: number
  lastReportedTokenCount: number
  // ... các trường vòng đời bổ sung
}
```

Ba trường tiết lộ các quyết định thiết kế quan trọng. `pendingMessages` là hộp thư đến -- khi `SendMessage` nhắm vào một agent đang chạy, message được xếp hàng ở đây thay vì inject ngay lập tức. Messages được drain tại các ranh giới tool-round, điều này bảo toàn cấu trúc lượt của agent. `isBackgrounded` phân biệt các agent được sinh ra bất đồng bộ với những agent bắt đầu là foreground sync agent và sau đó được người dùng chuyển sang nền bằng cách nhấn một phím. `evictAfter` là một cơ chế thu gom rác: các task đã hoàn thành không được giữ lại có một khoảng thời gian ân hạn trước khi trạng thái của chúng bị xóa khỏi bộ nhớ.

Tất cả trạng thái task được lưu trong `AppState.tasks` như một `Record<string, TaskState>`, được đánh khóa bởi ID có tiền tố. Đây là một bản đồ phẳng, không phải cây -- hệ thống không mô hình hóa mối quan hệ parent-child trong bộ lưu trữ trạng thái. Mối quan hệ parent-child là ngầm định trong luồng hội thoại: parent giữ `toolUseId` đã spawn child.

### Task Registry

Mỗi loại task được hỗ trợ bởi một đối tượng `Task` với một interface tối thiểu:

```typescript
export type Task = {
  name: string
  type: TaskType
  kill(taskId: string, setAppState: SetAppState): Promise<void>
}
```

Registry thu thập tất cả các triển khai task:

```typescript
export function getAllTasks(): Task[] {
  return [
    LocalShellTask,
    LocalAgentTask,
    RemoteAgentTask,
    DreamTask,
    ...(LocalWorkflowTask ? [LocalWorkflowTask] : []),
    ...(MonitorMcpTask ? [MonitorMcpTask] : []),
  ]
}
```

Chú ý việc đưa vào có điều kiện -- `LocalWorkflowTask` và `MonitorMcpTask` được feature-gated và có thể không tồn tại lúc runtime. Interface `Task` được cố ý tối thiểu. Các lần lặp trước bao gồm các phương thức `spawn()` và `render()`, nhưng chúng đã bị loại bỏ khi trở nên rõ ràng rằng spawn và render không bao giờ được gọi đa hình. Mỗi loại task có logic spawn riêng, quản lý trạng thái riêng, và rendering riêng. Thao tác duy nhất thực sự cần dispatch theo loại là `kill()`, và đó là tất cả những gì interface yêu cầu.

Đây là ví dụ về sự tiến hóa interface thông qua phép trừ. Thiết kế ban đầu tưởng tượng rằng tất cả các loại task sẽ chia sẻ một interface vòng đời chung. Trong thực tế, các loại đã phân kỳ đủ để interface chung trở thành một điều hư cấu -- `spawn()` cho một lệnh shell và `spawn()` cho một in-process teammate hầu như không có gì chung. Thay vì duy trì một trừu tượng bị rò rỉ, team đã loại bỏ mọi thứ trừ phương thức duy nhất thực sự được hưởng lợi từ đa hình.

---

## Các Pattern Truyền Thông

Một task chạy ở nền chỉ hữu ích nếu parent có thể quan sát tiến trình và nhận kết quả của nó. Claude Code hỗ trợ ba kênh truyền thông, mỗi kênh được tối ưu hóa cho một pattern truy cập khác nhau.

### Foreground: Generator Chain

Khi một agent chạy đồng bộ, parent lặp qua async generator `runAgent()` của nó trực tiếp, yield từng message trở lại lên call stack. Cơ chế thú vị ở đây là background escape hatch -- vòng lặp đồng bộ đua giữa "message tiếp theo từ agent" và "tín hiệu background":

```typescript
const agentIterator = runAgent({ ...params })[Symbol.asyncIterator]()

while (true) {
  const nextMessagePromise = agentIterator.next()
  const raceResult = backgroundPromise
    ? await Promise.race([nextMessagePromise.then(...), backgroundPromise])
    : { type: 'message', result: await nextMessagePromise }

  if (raceResult.type === 'background') {
    // Người dùng kích hoạt backgrounding -- chuyển sang async
    await agentIterator.return(undefined)
    void runAgent({ ...params, isAsync: true })
    return { data: { status: 'async_launched' } }
  }

  agentMessages.push(message)
}
```

Nếu người dùng quyết định giữa chừng thực thi rằng một sync agent nên trở thành background task, foreground iterator được trả về sạch sẽ (kích hoạt khối `finally` của nó để dọn dẹp tài nguyên), và agent được spawn lại như một async task với cùng ID. Sự chuyển đổi là liền mạch -- không có công việc nào bị mất, và agent tiếp tục từ nơi nó đã dừng với một async abort controller không được liên kết với phím ESC của parent.

Đây là một chuyển đổi trạng thái thực sự khó để thực hiện đúng. Foreground agent chia sẻ abort controller của parent (ESC giết cả hai). Background agent cần controller riêng (ESC không nên giết nó). Các message của agent cần chuyển từ foreground generator stream sang hệ thống thông báo nền. Trạng thái task cần chuyển `isBackgrounded` để UI biết hiển thị nó trong panel nền. Và tất cả điều này phải xảy ra nguyên tử -- không mất message nào trong quá trình chuyển đổi, không có zombie iterator nào bị bỏ lại đang chạy. `Promise.race` giữa message tiếp theo và tín hiệu background là cơ chế làm cho điều này có thể.

### Background: Ba Kênh

Background agent giao tiếp qua đĩa, thông báo, và message xếp hàng.

**File đầu ra trên đĩa.** Mọi task ghi vào đường dẫn `outputFile` -- một symlink đến transcript của agent ở định dạng JSONL. Parent (hoặc bất kỳ observer nào) có thể đọc file này tăng dần bằng `outputOffset`, theo dõi đến đâu trong file đã được tiêu thụ. `TaskOutputTool` hiển thị điều này cho model:

```typescript
inputSchema = z.strictObject({
  task_id: z.string(),
  block: z.boolean().default(true),
  timeout: z.number().default(30000),
})
```

Khi `block: true`, tool thăm dò cho đến khi task đạt trạng thái kết thúc hoặc hết thời gian chờ. Đây là cơ chế chính cho một coordinator spawn một worker và chờ kết quả của nó.

**Thông báo task.** Khi một background agent hoàn thành, hệ thống tạo ra một thông báo XML và xếp hàng để gửi vào cuộc hội thoại của parent:

```xml
<task-notification>
  <task-id>a7j3n9p2</task-id>
  <tool-use-id>toolu_abc123</tool-use-id>
  <output-file>/path/to/output</output-file>
  <status>completed</status>
  <summary>Agent "Investigate auth bug" đã hoàn thành</summary>
  <result>Tìm thấy null pointer trong src/auth/validate.ts:42...</result>
  <usage>
    <total_tokens>15000</total_tokens>
    <tool_uses>8</tool_uses>
    <duration_ms>12000</duration_ms>
  </usage>
</task-notification>
```

Thông báo được inject như một message có vai trò user trong cuộc hội thoại của parent, nghĩa là model thấy nó trong luồng message bình thường. Nó không cần một tool đặc biệt để kiểm tra các hoàn thành -- chúng đến như ngữ cảnh. Cờ `notified` trên trạng thái task ngăn chặn việc gửi trùng lặp.

**Hàng đợi lệnh.** Mảng `pendingMessages` trên `LocalAgentTaskState` là kênh thứ ba. Khi `SendMessage` nhắm vào một agent đang chạy, message được xếp hàng:

```typescript
if (isLocalAgentTask(task) && task.status === 'running') {
  queuePendingMessage(agentId, input.message, setAppState)
  return { data: { success: true, message: 'Message đã được xếp hàng...' } }
}
```

Các message này được drain tại các ranh giới tool-round bởi `drainPendingMessages()` và inject như các user message vào cuộc hội thoại của agent. Đây là một lựa chọn thiết kế quan trọng -- các message đến giữa các tool-round, không phải giữa chừng thực thi. Agent hoàn thành suy nghĩ hiện tại của nó, sau đó nhận thông tin mới. Không có race condition, không có trạng thái bị hỏng.

### Theo Dõi Tiến Trình

`ProgressTracker` cung cấp khả năng hiển thị thời gian thực về hoạt động của agent:

```typescript
export type ProgressTracker = {
  toolUseCount: number
  latestInputTokens: number        // Tích lũy (giá trị mới nhất, không phải tổng)
  cumulativeOutputTokens: number   // Tổng qua các lượt
  recentActivities: ToolActivity[] // 5 lần sử dụng tool gần nhất
}
```

Sự phân biệt giữa theo dõi input và output token là có chủ đích và phản ánh một sự tinh tế của mô hình thanh toán API. Input token là tích lũy theo mỗi API call vì toàn bộ cuộc hội thoại được gửi lại mỗi lần -- lượt thứ 15 bao gồm tất cả 14 lượt trước, vì vậy số lượng input token được API báo cáo đã phản ánh tổng số. Giữ giá trị mới nhất là tổng hợp đúng. Output token là theo từng lượt -- model tạo ra token mới mỗi lần -- vì vậy tổng hợp là tổng hợp đúng. Làm sai điều này sẽ tính quá nhiều một cách ngoạn mục (tổng hợp input token tích lũy) hoặc tính quá ít một cách ngoạn mục (chỉ giữ output token mới nhất).

Mảng `recentActivities` (giới hạn ở 5 mục) cung cấp một luồng có thể đọc được của những gì agent đang làm: "Đọc src/auth/validate.ts", "Bash: npm test", "Chỉnh sửa src/auth/validate.ts". Điều này xuất hiện trong panel VS Code subagent và chỉ báo background task của terminal, cung cấp cho người dùng khả năng hiển thị về công việc của agent mà không yêu cầu họ đọc transcript đầy đủ.

Đối với background agent, tiến trình được ghi vào `AppState` thông qua `updateAsyncAgentProgress()` và phát ra như SDK event thông qua `emitTaskProgress()`. Panel VS Code subagent tiêu thụ các event này để render các thanh tiến trình trực tiếp, số lượng tool, và luồng hoạt động. Theo dõi tiến trình không chỉ là trang trí -- đó là cơ chế phản hồi chính cho người dùng biết liệu một background agent có đang tiến triển hay bị kẹt trong vòng lặp.

---

## Coordinator Mode

Coordinator mode biến đổi Claude Code từ một agent đơn với các helper nền thành một kiến trúc quản lý-nhân viên thực sự. Đây là pattern điều phối có ý kiến nhất trong hệ thống, và thiết kế của nó tiết lộ suy nghĩ sâu sắc về cách LLM nên và không nên ủy quyền công việc.

### Vấn Đề Coordinator Mode Giải Quyết

Agent loop tiêu chuẩn có một cuộc hội thoại và một context window. Khi nó spawn một background agent, background agent chạy độc lập và báo cáo kết quả thông qua task notification. Điều này hoạt động tốt cho việc ủy quyền đơn giản -- "chạy test trong khi tôi tiếp tục chỉnh sửa" -- nhưng bị hỏng đối với các workflow đa bước phức tạp.

Hãy xem xét một cuộc di chuyển codebase. Agent cần: (1) hiểu các pattern hiện tại trên 200 file, (2) thiết kế chiến lược di chuyển, (3) áp dụng các thay đổi cho mỗi file, và (4) xác minh không có gì bị hỏng. Bước 1 và 3 được hưởng lợi từ tính song song. Bước 2 yêu cầu tổng hợp kết quả của bước 1. Bước 4 phụ thuộc vào bước 3. Một agent đơn thực hiện tuần tự điều này sẽ dành hầu hết ngân sách token của nó để đọc lại các file. Nhiều background agent thực hiện điều này mà không có sự điều phối sẽ tạo ra các thay đổi không nhất quán.

Coordinator mode giải quyết vấn đề này bằng cách tách agent "suy nghĩ" khỏi các agent "thực hiện". Coordinator xử lý bước 1 và 2 (điều phối các worker nghiên cứu, sau đó tổng hợp). Worker xử lý bước 3 và 4 (áp dụng thay đổi, chạy test). Coordinator thấy toàn bộ bức tranh; worker thấy nhiệm vụ cụ thể của họ.

### Kích Hoạt

Một biến môi trường duy nhất bật chế độ này:

```typescript
export function isCoordinatorMode(): boolean {
  if (feature('COORDINATOR_MODE')) {
    return isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)
  }
  return false
}
```

Khi resume phiên, `matchSessionMode()` kiểm tra liệu mode đã lưu của phiên được resume có khớp với môi trường hiện tại không. Nếu chúng khác nhau, biến môi trường được lật để khớp. Điều này ngăn chặn tình huống khó hiểu khi một phiên coordinator resume như một agent thông thường (mất nhận thức về các worker của nó) hoặc một phiên thông thường resume như một coordinator (mất quyền truy cập vào các tool của nó). Mode của phiên là nguồn sự thật; biến môi trường là tín hiệu runtime.

### Hạn Chế Tool

Sức mạnh của coordinator không đến từ việc có nhiều tool hơn, mà từ việc có ít hơn. Trong coordinator mode, coordinator agent nhận chính xác ba tool:

- **Agent** -- spawn worker
- **SendMessage** -- giao tiếp với các worker hiện có
- **TaskStop** -- kết thúc các worker đang chạy

Chỉ vậy thôi. Không đọc file. Không chỉnh sửa code. Không có lệnh shell. Coordinator không thể trực tiếp chạm vào codebase. Hạn chế này không phải là giới hạn -- đó là nguyên tắc thiết kế cốt lõi. Công việc của coordinator là suy nghĩ, lên kế hoạch, phân tách, và tổng hợp. Worker thực hiện công việc.

Ngược lại, worker nhận đầy đủ bộ tool trừ các tool điều phối nội bộ:

```typescript
const INTERNAL_WORKER_TOOLS = new Set([
  TEAM_CREATE_TOOL_NAME,
  TEAM_DELETE_TOOL_NAME,
  SEND_MESSAGE_TOOL_NAME,
  SYNTHETIC_OUTPUT_TOOL_NAME,
])
```

Worker không thể spawn các sub-team riêng hoặc gửi message cho các đồng nghiệp. Chúng báo cáo kết quả thông qua cơ chế hoàn thành task bình thường, và coordinator tổng hợp trên chúng.

### System Prompt 370 Dòng

System prompt của coordinator là tài liệu có nhiều thông tin nhất trong codebase về cách sử dụng LLM cho orchestration, tính theo từng dòng. Nó chạy khoảng 370 dòng và mã hóa các bài học khó học về các pattern ủy quyền. Các dạy học chính:

**"Không bao giờ ủy quyền sự hiểu biết."** Đây là luận điểm trung tâm. Coordinator phải tổng hợp các phát hiện nghiên cứu thành các prompt cụ thể với đường dẫn file, số dòng, và các thay đổi chính xác. Prompt rõ ràng chỉ ra các anti-pattern như "dựa trên phát hiện của bạn, sửa bug" -- một prompt ủy quyền *sự hiểu biết* cho worker, buộc nó phải rút ra lại ngữ cảnh mà coordinator đã có. Pattern đúng là: "Trong `src/auth/validate.ts` tại dòng 42, tham số `userId` có thể là null khi được gọi từ OAuth flow. Thêm kiểm tra null trả về phản hồi 401."

**"Tính song song là siêu năng lực của bạn."** Prompt thiết lập một mô hình concurrency rõ ràng. Các task chỉ đọc chạy tự do song song -- nghiên cứu, khám phá, đọc file. Các task write-heavy tuần tự hóa theo từng file set. Coordinator được kỳ vọng lý luận về các task nào có thể chồng chéo và cái nào phải tuần tự. Một coordinator tốt spawn năm worker nghiên cứu đồng thời, chờ tất cả chúng, tổng hợp, sau đó spawn ba worker triển khai chạm vào các file set rời nhau. Một coordinator xấu spawn một worker, chờ, spawn cái tiếp theo, chờ lại -- tuần tự hóa công việc có thể đã song song.

**Các giai đoạn workflow task.** Prompt định nghĩa bốn giai đoạn:

```mermaid
graph LR
    R[Nghiên cứu] -->|kết quả nghiên cứu| S[Tổng hợp]
    S -->|hướng dẫn cụ thể| I[Triển khai]
    I -->|kết quả test| V[Xác minh]

    R -.- R1[3-5 worker song song\nđọc file, chạy test]
    S -.- S1[Chỉ coordinator\nkhông spawn worker]
    I -.- I1[Worker theo file set\ncác thay đổi rời nhau]
    V -.- V1[Worker chạy test\nxác minh thay đổi]
```

1. **Nghiên cứu** -- worker khám phá codebase song song, đọc file, chạy test, thu thập thông tin
2. **Tổng hợp** -- coordinator (không phải worker) đọc tất cả kết quả nghiên cứu và xây dựng sự hiểu biết thống nhất
3. **Triển khai** -- worker nhận các hướng dẫn chính xác từ quá trình tổng hợp
4. **Xác minh** -- worker chạy test và xác minh các thay đổi

Coordinator không nên bỏ qua các giai đoạn. Chế độ thất bại phổ biến nhất là nhảy từ nghiên cứu trực tiếp đến triển khai mà không có tổng hợp. Khi điều này xảy ra, coordinator ủy quyền sự hiểu biết cho các worker triển khai -- mỗi worker phải rút ra lại ngữ cảnh từ đầu, dẫn đến các thay đổi không nhất quán và lãng phí token.

**Quyết định tiếp tục so với spawn.** Khi một worker hoàn thành và coordinator có công việc tiếp theo, nên gửi message cho worker hiện có (thông qua SendMessage) hay spawn một worker mới (thông qua Agent)? Quyết định là hàm của sự chồng chéo ngữ cảnh:

- **Chồng chéo cao, cùng file**: Tiếp tục. Worker đã có nội dung file trong ngữ cảnh của nó, hiểu các pattern, và có thể xây dựng trên công việc trước đó của nó. Spawn mới sẽ buộc đọc lại cùng các file và rút ra lại cùng sự hiểu biết.
- **Chồng chéo thấp, domain khác**: Spawn mới. Một worker vừa điều tra hệ thống xác thực mang 20.000 token của ngữ cảnh cụ thể auth là trọng lượng chết cho một task tái cấu trúc CSS. Bắt đầu sạch thì rẻ hơn.
- **Chồng chéo cao nhưng worker thất bại**: Spawn mới với hướng dẫn rõ ràng về những gì đã sai. Tiếp tục một worker thất bại thường có nghĩa là chiến đấu chống lại ngữ cảnh bị lẫn lộn. Bắt đầu mới với "lần thử trước đã thất bại vì X, tránh Y" thì đáng tin cậy hơn.
- **Tiếp theo yêu cầu đầu ra của worker**: Tiếp tục, với đầu ra được đưa vào SendMessage. Worker không cần rút ra lại kết quả của chính nó.

**Viết prompt worker và các anti-pattern.** Prompt dạy coordinator cách viết các prompt worker hiệu quả và đánh dấu rõ ràng các pattern xấu:

Anti-pattern: *"Dựa trên phát hiện nghiên cứu của bạn, hãy triển khai bản sửa lỗi."* Điều này ủy quyền sự hiểu biết. Worker không phải là người đã thực hiện nghiên cứu -- coordinator đã đọc các kết quả nghiên cứu.

Anti-pattern: *"Sửa bug trong module auth."* Không có đường dẫn file, không có số dòng, không mô tả bug. Worker phải tìm kiếm toàn bộ codebase từ đầu.

Anti-pattern: *"Thực hiện cùng thay đổi đó cho tất cả các file khác."* Những file nào? Thay đổi gì? Coordinator biết; nó nên liệt kê chúng.

Pattern tốt: *"Trong `src/auth/validate.ts` tại dòng 42, tham số `userId` có thể là null khi được gọi từ `src/oauth/callback.ts:89`. Thêm kiểm tra null: nếu `userId` là null, trả về `{ error: 'unauthorized', status: 401 }`. Sau đó cập nhật test trong `src/auth/__tests__/validate.test.ts` để bao quát trường hợp null."*

Chi phí viết một prompt cụ thể chỉ tốn một lần, bởi coordinator. Lợi ích -- một worker thực thi đúng trong lần thử đầu tiên -- là rất lớn. Các prompt mơ hồ tạo ra một nền kinh tế giả: coordinator tiết kiệm 30 giây viết prompt và worker lãng phí 5 phút khám phá.

### Worker Context

Coordinator inject thông tin về các tool có sẵn vào ngữ cảnh của chính nó, để model biết worker có thể làm gì:

```typescript
export function getCoordinatorUserContext(mcpClients, scratchpadDir?) {
  return {
    workerToolsContext: `Các worker được spawn qua Agent có quyền truy cập vào: ${workerTools}`
      + (mcpClients.length > 0
        ? `\nWorker cũng có MCP tool từ: ${serverNames}` : '')
      + (scratchpadDir ? `\nScratchpad: ${scratchpadDir}` : '')
  }
}
```

Thư mục scratchpad (được gated bởi feature flag `tengu_scratch`) là một vị trí filesystem được chia sẻ nơi các worker có thể đọc và ghi mà không cần các prompt quyền. Nó cho phép chia sẻ kiến thức bền vững giữa các worker -- ghi chú nghiên cứu của một worker trở thành input của worker khác, được trung gian thông qua filesystem thay vì thông qua token window của coordinator.

Điều này quan trọng vì nó giải quyết một giới hạn cơ bản của pattern coordinator. Không có scratchpad, tất cả thông tin chảy qua coordinator: Worker A tạo ra phát hiện, coordinator đọc chúng qua TaskOutput, tổng hợp chúng vào prompt của Worker B. Context window của coordinator trở thành nút cổ chai -- nó phải giữ tất cả kết quả trung gian đủ lâu để tổng hợp. Với scratchpad, Worker A ghi phát hiện vào `/tmp/scratchpad/auth-analysis.md`, và coordinator nói với Worker B: "Đọc phân tích auth tại `/tmp/scratchpad/auth-analysis.md` và áp dụng pattern cho module OAuth." Coordinator di chuyển thông tin theo tham chiếu, không phải theo giá trị.

### Loại Trừ Lẫn Nhau với Fork

Coordinator mode và fork-based subagent là loại trừ lẫn nhau:

```typescript
export function isForkSubagentEnabled(): boolean {
  if (feature('FORK_SUBAGENT')) {
    if (isCoordinatorMode()) return false
    // ...
  }
}
```

Xung đột là cơ bản. Fork agent kế thừa toàn bộ ngữ cảnh hội thoại của parent -- chúng là các bản sao rẻ chia sẻ prompt cache. Coordinator worker là các agent độc lập với ngữ cảnh mới và hướng dẫn cụ thể. Đây là các triết lý đối lập về ủy quyền, và hệ thống thực thi lựa chọn ở cấp độ feature flag.

---

## Hệ Thống Swarm

Coordinator mode là phân cấp: một manager, nhiều worker, kiểm soát từ trên xuống. Hệ thống swarm là thay thế ngang hàng -- nhiều instance Claude Code làm việc như một team, với một leader điều phối nhiều teammate thông qua message passing.

### Team Context

Team được xác định bởi một `teamName` và được theo dõi trong `AppState.teamContext`:

```typescript
teamContext?: {
  teamName: string
  teammates: {
    [id: string]: { name: string; color?: string; ... }
  }
}
```

Mỗi teammate được đặt tên (để đánh địa chỉ) và một màu sắc (để phân biệt trực quan trong UI). File team được lưu trên đĩa để thành viên team tồn tại sau khi khởi động lại tiến trình.

### Agent Name Registry

Background agent có thể được đặt tên tại thời điểm spawn, điều này làm cho chúng có thể được đánh địa chỉ bởi định danh có thể đọc được bởi người thay vì ID task ngẫu nhiên:

```typescript
if (name) {
  rootSetAppState(prev => {
    const next = new Map(prev.agentNameRegistry)
    next.set(name, asAgentId(asyncAgentId))
    return { ...prev, agentNameRegistry: next }
  })
}
```

`agentNameRegistry` là một `Map<string, AgentId>`. Khi `SendMessage` giải quyết trường `to`, registry được kiểm tra trước:

```typescript
const registered = appState.agentNameRegistry.get(input.to)
const agentId = registered ?? toAgentId(input.to)
```

Điều này có nghĩa là bạn có thể gửi message đến `"researcher"` thay vì `a7j3n9p2`. Sự gián tiếp đơn giản nhưng nó cho phép coordinator nghĩ theo vai trò thay vì ID -- một cải tiến đáng kể cho khả năng lý luận của model về các workflow đa agent.

### In-Process Teammate

In-process teammate chạy trong cùng tiến trình Node.js với leader, được cô lập thông qua `AsyncLocalStorage`. Trạng thái của chúng mở rộng base với các trường cụ thể của team:

```typescript
export type InProcessTeammateTaskState = TaskStateBase & {
  type: 'in_process_teammate'
  identity: TeammateIdentity
  prompt: string
  messages?: Message[]                  // Giới hạn ở 50
  pendingUserMessages: string[]
  isIdle: boolean
  shutdownRequested: boolean
  awaitingPlanApproval: boolean
  permissionMode: PermissionMode
  onIdleCallbacks?: Array<() => void>
  currentWorkAbortController?: AbortController
}
```

Giới hạn `messages` ở 50 mục cần được giải thích. Trong quá trình phát triển, phân tích cho thấy mỗi in-process agent tích lũy khoảng 20MB RSS ở 500+ lượt. Các phiên whale -- người dùng chạy các workflow mở rộng -- đã được quan sát khởi chạy 292 agent trong 2 phút, đẩy RSS lên 36,8GB. Giới hạn 50 message cho biểu diễn UI là một van an toàn bộ nhớ. Cuộc hội thoại thực tế của agent tiếp tục với lịch sử đầy đủ; chỉ có snapshot đối mặt với UI bị cắt bớt.

Cờ `isIdle` cho phép một pattern work-stealing. Một teammate nhàn rỗi không tiêu thụ token hoặc API call -- nó chỉ đơn giản là đang chờ message tiếp theo. Mảng `onIdleCallbacks` cho phép hệ thống hook vào sự chuyển đổi từ active sang idle, cho phép các pattern điều phối như "chờ tất cả teammate hoàn thành, sau đó tiếp tục."

`currentWorkAbortController` khác với abort controller chính của teammate. Hủy controller công việc hiện tại hủy lượt đang diễn ra của teammate nhưng không giết teammate. Điều này cho phép một pattern "chuyển hướng": leader gửi một message ưu tiên cao hơn, công việc hiện tại của teammate bị hủy, và teammate nhận message mới. Abort controller chính, khi bị hủy, giết teammate hoàn toàn. Hai cấp độ ngắt cho hai cấp độ mục đích.

Cờ `shutdownRequested` triển khai việc kết thúc hợp tác. Khi leader gửi yêu cầu shutdown, cờ này được đặt. Teammate có thể kiểm tra nó tại các điểm dừng tự nhiên và dừng gracefully -- hoàn thành việc ghi file hiện tại, commit các thay đổi, hoặc gửi cập nhật trạng thái cuối cùng. Điều này nhẹ nhàng hơn một hard kill, có thể để lại các file ở trạng thái không nhất quán.

### Mailbox

Teammate giao tiếp thông qua hệ thống mailbox dựa trên file. Khi `SendMessage` nhắm vào một teammate, message được ghi vào file mailbox của người nhận trên đĩa:

```typescript
await writeToMailbox(recipientName, {
  from: senderName,
  text: content,
  summary,
  timestamp: new Date().toISOString(),
  color: senderColor,
}, teamName)
```

Message có thể là plain text, các message protocol có cấu trúc (yêu cầu shutdown, phê duyệt kế hoạch), hoặc broadcast (`to: "*"` gửi cho tất cả thành viên team trừ người gửi). Một poller hook xử lý các message đến và định tuyến chúng vào cuộc hội thoại của teammate.

Cách tiếp cận dựa trên file là có chủ đích đơn giản. Không có message broker, không có event bus, không có kênh shared memory. File là bền vững (tồn tại sau khi tiến trình bị crash), có thể kiểm tra (bạn có thể `cat` một mailbox), và rẻ (không có phụ thuộc cơ sở hạ tầng). Đối với một hệ thống nơi khối lượng message được đo bằng hàng chục mỗi phiên, không phải hàng nghìn mỗi giây, đây là sự đánh đổi đúng. Một hàng đợi message được hỗ trợ bởi Redis sẽ thêm độ phức tạp vận hành, một phụ thuộc, và các chế độ thất bại -- tất cả đều vì một yêu cầu thông lượng mà một filesystem call xử lý tầm thường.

Cơ chế broadcast xứng đáng được chú ý. Khi một message được gửi đến `"*"`, người gửi lặp qua tất cả thành viên team từ file team, bỏ qua chính nó (so sánh không phân biệt hoa thường), và ghi vào mailbox của từng thành viên riêng lẻ:

```typescript
for (const member of teamFile.members) {
  if (member.name.toLowerCase() === senderName.toLowerCase()) continue
  recipients.push(member.name)
}
for (const recipientName of recipients) {
  await writeToMailbox(recipientName, { from: senderName, text: content, ... }, teamName)
}
```

Không có tối ưu hóa fan-out -- mỗi người nhận nhận một file write riêng. Một lần nữa, ở quy mô của các agent team (thường 3-8 thành viên), điều này hoàn toàn đủ. Nếu một team có 100 thành viên, điều này cần phải được suy nghĩ lại. Nhưng giới hạn bộ nhớ 50 message ngăn chặn các tình huống RSS 36GB cũng ngầm giới hạn kích thước team hiệu quả.

### Chuyển Tiếp Quyền

Swarm worker hoạt động với quyền hạn chế nhưng có thể leo thang lên leader khi họ cần phê duyệt cho các thao tác nhạy cảm:

```typescript
const request = createPermissionRequest({
  toolName, toolUseId, input, description, permissionSuggestions
})
registerPermissionCallback({ requestId, toolUseId, onAllow, onReject })
void sendPermissionRequestViaMailbox(request)
```

Luồng là: worker gặp một tool yêu cầu quyền, bash classifier cố gắng tự động phê duyệt, và nếu thất bại, yêu cầu được chuyển đến leader thông qua hệ thống mailbox. Leader thấy yêu cầu trong UI của họ và có thể phê duyệt hoặc từ chối. Callback kích hoạt và worker tiếp tục. Điều này cho phép worker hoạt động tự chủ cho các thao tác an toàn trong khi duy trì giám sát của con người cho các thao tác nguy hiểm.

---

## Giao Tiếp Giữa Agent: SendMessage

`SendMessageTool` là primitive giao tiếp phổ quát. Nó xử lý bốn chế độ định tuyến riêng biệt thông qua một interface tool duy nhất, được chọn bởi hình dạng của trường `to`.

### Input Schema

```typescript
inputSchema = z.object({
  to: z.string(),
  // "teammate-name", "*", "uds:<socket>", "bridge:<session-id>"
  summary: z.string().optional(),
  message: z.union([
    z.string(),
    z.discriminatedUnion('type', [
      z.object({ type: z.literal('shutdown_request'), reason: z.string().optional() }),
      z.object({ type: z.literal('shutdown_response'), request_id, approve, reason }),
      z.object({ type: z.literal('plan_approval_response'), request_id, approve, feedback }),
    ]),
  ]),
})
```

Trường `message` là union của plain text và các message protocol có cấu trúc. Điều này có nghĩa là SendMessage phục vụ hai vai trò -- nó vừa là kênh chat không chính thức ("đây là phát hiện của tôi") vừa là tầng protocol chính thức ("Tôi phê duyệt kế hoạch của bạn" / "vui lòng tắt máy").

### Dispatch Định Tuyến

Phương thức `call()` theo một chuỗi dispatch theo thứ tự ưu tiên:

```mermaid
graph TD
    START["SendMessage(to: X)"] --> B{bắt đầu bằng 'bridge:'?}
    B -->|Có| BRIDGE[Bridge relay\nxuyên máy qua Remote Control]
    B -->|Không| U{bắt đầu bằng 'uds:'?}
    U -->|Có| UDS[Unix Domain Socket\ninter-process cục bộ]
    U -->|Không| R{tìm thấy trong agentNameRegistry\nhoặc AppState.tasks?}
    R -->|Có, đang chạy| Q[Xếp hàng message đang chờ\ngiao tại ranh giới tool-round]
    R -->|Có, kết thúc| RESUME[Tự động resume agent\ntừ transcript đĩa]
    R -->|Không| T{team context đang hoạt động?}
    T -->|Có| MAIL[Ghi vào file mailbox]
    T -->|Không| ERR[Lỗi: không tìm thấy người nhận]

    style BRIDGE fill:#69b
    style UDS fill:#69b
    style Q fill:#6b6
    style RESUME fill:#b96
    style MAIL fill:#6b6
    style ERR fill:#f66
```

**1. Bridge message** (`bridge:<session-id>`). Giao tiếp xuyên máy thông qua Remote Control server của Anthropic. Đây là phạm vi rộng nhất -- hai instance Claude Code trên các máy khác nhau, có thể ở các lục địa khác nhau, giao tiếp qua relay. Hệ thống yêu cầu sự đồng ý rõ ràng của người dùng trước khi gửi bridge message -- một kiểm tra an toàn ngăn chặn một agent tự mình thiết lập giao tiếp với một phiên remote. Không có cổng này, một agent bị xâm phạm hoặc nhầm lẫn có thể lọc thông tin ra một phiên remote. Kiểm tra đồng ý sử dụng `postInterClaudeMessage()`, xử lý tuần tự hóa và vận chuyển qua relay Remote Control.

**2. UDS message** (`uds:<socket-path>`). Giao tiếp inter-process cục bộ thông qua Unix Domain Socket. Điều này dành cho các instance Claude Code chạy trên cùng một máy nhưng trong các tiến trình khác nhau -- ví dụ: VS Code extension hosting một instance và terminal hosting một instance khác. Giao tiếp UDS nhanh (không có round-trip mạng), an toàn (quyền filesystem kiểm soát truy cập), và đáng tin cậy (kernel xử lý việc giao hàng). Hàm `sendToUdsSocket()` tuần tự hóa message và ghi nó vào đường dẫn socket được chỉ định trong trường `to`. Peer khám phá nhau thông qua tool `ListPeers` quét các endpoint UDS đang hoạt động.

**3. Định tuyến in-process subagent** (tên đơn giản hoặc agent ID). Đây là đường dẫn phổ biến nhất. Logic định tuyến:

- Tra cứu `input.to` trong `agentNameRegistry`
- Nếu tìm thấy và đang chạy: `queuePendingMessage()` -- message chờ đến ranh giới tool-round tiếp theo
- Nếu tìm thấy nhưng ở trạng thái kết thúc: `resumeAgentBackground()` -- agent được khởi động lại một cách trong suốt
- Nếu không trong `AppState`: cố gắng resume từ transcript đĩa

**4. Team mailbox** (dự phòng khi team context đang hoạt động). Người nhận được đặt tên nhận message được ghi vào các file mailbox của họ. Ký tự đại diện `"*"` kích hoạt broadcast cho tất cả thành viên team.

### Protocol Có Cấu Trúc

Ngoài plain text, SendMessage mang hai protocol chính thức.

**Protocol shutdown.** Leader gửi `{ type: 'shutdown_request', reason: '...' }` cho một teammate. Teammate phản hồi với `{ type: 'shutdown_response', request_id, approve: true/false, reason }`. Nếu được phê duyệt, in-process teammate hủy controller của chúng; teammate dựa trên tmux nhận cuộc gọi `gracefulShutdown()`. Protocol là hợp tác -- một teammate có thể từ chối yêu cầu shutdown nếu nó đang ở giữa công việc quan trọng, và leader phải xử lý trường hợp đó.

**Protocol phê duyệt kế hoạch.** Teammate hoạt động ở plan mode phải nhận được phê duyệt trước khi thực thi. Họ gửi một kế hoạch, và leader phản hồi với `{ type: 'plan_approval_response', request_id, approve, feedback }`. Chỉ có team lead mới có thể phê duyệt. Điều này tạo ra một review gate -- leader có thể xem xét cách tiếp cận dự định của worker trước khi bất kỳ file nào bị chạm vào, phát hiện sự hiểu nhầm sớm.

### Pattern Auto-Resume

Tính năng thanh lịch nhất của hệ thống định tuyến là việc tự động resume agent trong suốt. Khi `SendMessage` nhắm vào một agent đã hoàn thành hoặc bị giết, thay vì trả về lỗi, nó hồi sinh agent:

```typescript
if (task.status !== 'running') {
  const result = await resumeAgentBackground({
    agentId,
    prompt: input.message,
    toolUseContext: context,
    canUseTool,
  })
  return {
    data: {
      success: true,
      message: `Agent "${input.to}" đã dừng; được resume với message của bạn`
    }
  }
}
```

Hàm `resumeAgentBackground()` tái tạo agent từ transcript đĩa của nó:

1. Đọc transcript JSONL sidechain
2. Tái tạo lịch sử message, lọc các thinking block orphaned và tool use chưa được giải quyết
3. Xây dựng lại trạng thái thay thế nội dung cho sự ổn định prompt cache
4. Giải quyết định nghĩa agent gốc từ metadata đã lưu
5. Đăng ký lại như một background task với abort controller mới
6. Gọi `runAgent()` với lịch sử đã khôi phục cộng với message mới làm prompt

Từ góc độ của coordinator, gửi message cho một agent đã chết và gửi message cho một agent đang sống là cùng một thao tác. Tầng định tuyến xử lý độ phức tạp. Điều này có nghĩa là coordinator không cần theo dõi agent nào đang sống -- chúng chỉ đơn giản gửi message và hệ thống tìm ra.

Các tác động là đáng kể. Không có auto-resume, coordinator sẽ cần duy trì một mô hình tâm lý về tính sống của agent: "Researcher có còn đang chạy không? Hãy kiểm tra. Nó đã hoàn thành. Tôi cần spawn một agent mới. Nhưng khoan, tôi có nên dùng cùng tên không? Nó có cùng ngữ cảnh không?" Với auto-resume, tất cả điều đó thu gọn thành: "Gửi message cho `researcher`." Nếu nó còn sống, message được xếp hàng. Nếu nó đã chết, nó được hồi sinh với lịch sử đầy đủ. Độ phức tạp prompt của coordinator giảm đáng kể.

Tất nhiên có chi phí. Resume từ transcript đĩa có nghĩa là đọc lại hàng nghìn message, tái tạo trạng thái nội bộ, và thực hiện một API call mới với context window đầy đủ. Đối với một agent sống lâu, điều này có thể tốn kém cả về độ trễ và token. Nhưng giải pháp thay thế -- yêu cầu coordinator quản lý thủ công vòng đời agent -- tệ hơn. Coordinator là một LLM. Nó giỏi lý luận về các vấn đề và viết hướng dẫn. Nó không giỏi kế toán. Auto-resume phát huy điểm mạnh của LLM bằng cách loại bỏ hoàn toàn một danh mục kế toán.

---

## TaskStop: Kill Switch

`TaskStopTool` là phần bổ sung cho Agent và SendMessage -- nó kết thúc các task đang chạy:

```typescript
inputSchema = z.strictObject({
  task_id: z.string().optional(),
  shell_id: z.string().optional(),  // Không dùng nữa -- tương thích ngược
})
```

Triển khai ủy quyền cho `stopTask()`, dispatch dựa trên loại task:

1. Tra cứu task trong `AppState.tasks`
2. Gọi `getTaskByType(task.type).kill(taskId, setAppState)`
3. Đối với agent: hủy controller, đặt trạng thái thành `'killed'`, bắt đầu bộ đếm eviction
4. Đối với shell: giết process group

Tool có một alias kế thừa `"KillShell"` -- một lời nhắc nhở rằng hệ thống task đã phát triển từ nguồn gốc đơn giản hơn nơi thao tác nền duy nhất là một lệnh shell.

Cơ chế kill thay đổi theo loại task, nhưng pattern là nhất quán. Đối với agent, giết có nghĩa là hủy abort controller (khiến vòng lặp `query()` thoát tại điểm yield tiếp theo), đặt trạng thái thành `'killed'`, và bắt đầu bộ đếm eviction để trạng thái task được dọn dẹp sau khoảng thời gian ân hạn. Đối với shell, giết có nghĩa là gửi tín hiệu đến process group -- `SIGTERM` trước, sau đó `SIGKILL` nếu tiến trình không thoát trong thời gian chờ. Đối với in-process teammate, giết cũng kích hoạt thông báo shutdown cho team để các thành viên khác biết teammate đã ra đi.

Bộ đếm eviction đáng được chú ý. Khi một agent bị giết, trạng thái của nó không bị xóa ngay lập tức. Nó vẫn trong `AppState.tasks` trong khoảng thời gian ân hạn (được kiểm soát bởi `evictAfter`) để UI có thể hiển thị trạng thái bị giết, bất kỳ đầu ra cuối cùng nào có thể được đọc, và auto-resume thông qua SendMessage vẫn có thể. Sau khoảng thời gian ân hạn, trạng thái được thu gom rác. Đây là pattern tương tự được sử dụng cho các task đã hoàn thành -- hệ thống phân biệt giữa "đã xong" (kết quả có sẵn) và "đã quên" (trạng thái đã xóa).

---

## Chọn Giữa Các Pattern

(Một lưu ý về đặt tên: codebase cũng chứa các tool `TaskCreate`/`TaskGet`/`TaskList`/`TaskUpdate` quản lý một danh sách todo có cấu trúc -- một hệ thống hoàn toàn tách biệt với background task state machine được mô tả ở đây. `TaskStop` hoạt động trên `AppState.tasks`; `TaskUpdate` hoạt động trên một kho lưu trữ dữ liệu theo dõi dự án. Sự chồng chéo đặt tên là lịch sử và là nguồn gây nhầm lẫn cho model.)

Với ba pattern điều phối có sẵn -- background delegation, coordinator mode, và swarm team -- câu hỏi tự nhiên là khi nào nên dùng cái nào.

**Ủy quyền đơn giản** (Agent tool với `run_in_background: true`) phù hợp khi parent có một hoặc hai task độc lập để offload. Chạy test ở nền trong khi tiếp tục chỉnh sửa. Tìm kiếm codebase trong khi chờ build. Parent duy trì kiểm soát, kiểm tra kết quả khi sẵn sàng, và không bao giờ cần một giao thức truyền thông phức tạp. Overhead là tối thiểu -- một mục trạng thái task, một file đầu ra đĩa, một thông báo khi hoàn thành.

**Coordinator mode** phù hợp khi vấn đề phân rã thành giai đoạn nghiên cứu, giai đoạn tổng hợp, và giai đoạn triển khai -- và khi coordinator cần lý luận qua các kết quả của nhiều worker trước khi hướng dẫn bước tiếp theo. Coordinator không thể chạm vào file, điều này buộc tách biệt mối quan tâm rõ ràng: suy nghĩ xảy ra trong một ngữ cảnh, thực hiện xảy ra trong một ngữ cảnh khác. System prompt 370 dòng không phải là nghi lễ -- nó mã hóa các pattern ngăn chặn chế độ thất bại phổ biến nhất của ủy quyền LLM, là ủy quyền sự hiểu biết thay vì ủy quyền hành động.

**Swarm team** phù hợp cho các phiên cộng tác dài hạn nơi các agent cần giao tiếp ngang hàng, nơi công việc đang diễn ra thay vì theo batch, và nơi các agent có thể cần nghỉ và resume dựa trên các message đến. Hệ thống mailbox hỗ trợ các pattern bất đồng bộ mà coordinator mode (là đồng bộ spawn-wait-synthesize) không hỗ trợ. Review gate phê duyệt kế hoạch thêm một tầng review. Chuyển tiếp quyền duy trì bảo mật mà không yêu cầu mọi agent có đầy đủ quyền.

Bảng quyết định thực tế:

| Kịch bản | Pattern | Lý do |
|----------|---------|-----|
| Chạy test trong khi chỉnh sửa | Ủy quyền đơn giản | Một background task, không cần điều phối |
| Tìm kiếm tất cả usage trong codebase | Ủy quyền đơn giản | Fire-and-forget, đọc đầu ra khi xong |
| Tái cấu trúc 40 file qua 3 module | Coordinator | Giai đoạn nghiên cứu tìm pattern, tổng hợp lên kế hoạch thay đổi, worker thực hiện song song theo module |
| Phát triển tính năng nhiều ngày với review gate | Swarm | Agent sống lâu, protocol phê duyệt kế hoạch, giao tiếp ngang hàng |
| Sửa một bug ở vị trí đã biết | Không cái nào -- agent đơn | Overhead điều phối vượt quá lợi ích cho công việc tập trung, tuần tự |
| Di chuyển schema database + cập nhật API + cập nhật frontend | Coordinator | Ba luồng công việc độc lập sau giai đoạn nghiên cứu/lên kế hoạch chung |
| Pair programming với giám sát người dùng | Swarm với plan mode | Worker đề xuất, leader phê duyệt, worker thực thi |

Các pattern về nguyên tắc không loại trừ lẫn nhau, nhưng trong thực tế chúng là vậy. Coordinator mode vô hiệu hóa fork subagent. Swarm team có giao thức truyền thông riêng không trộn lẫn với coordinator task notification. Lựa chọn được thực hiện khi khởi động phiên thông qua biến môi trường và feature flag, và nó định hình toàn bộ mô hình tương tác.

Một quan sát cuối cùng: pattern đơn giản nhất hầu như luôn là điểm khởi đầu đúng. Hầu hết các task không cần coordinator mode hoặc swarm team. Một agent đơn với việc ủy quyền nền thỉnh thoảng xử lý phần lớn công việc phát triển. Các pattern phức tạp tồn tại cho 5% trường hợp khi vấn đề thực sự rộng, thực sự song song, hoặc thực sự kéo dài. Tiếp cận coordinator mode cho một bug đơn file cũng giống như triển khai Kubernetes cho một website tĩnh -- về mặt kỹ thuật có thể, nhưng không phù hợp về mặt kiến trúc.

---

## Chi Phí Của Orchestration

Trước khi xem xét những gì tầng orchestration tiết lộ về mặt triết học, đáng để thừa nhận những gì nó tốn về mặt thực tế.

Mọi background agent là một cuộc hội thoại API riêng. Nó có context window riêng, ngân sách token riêng, và slot prompt cache riêng. Một coordinator spawn 5 worker nghiên cứu đang thực hiện 6 API call đồng thời, mỗi cái với system prompt riêng, định nghĩa tool riêng, và injection CLAUDE.md riêng. Overhead token không tầm thường -- system prompt một mình có thể là hàng nghìn token, và mỗi worker đọc lại các file mà các worker khác có thể đã đọc.

Các kênh truyền thông thêm độ trễ. File đầu ra đĩa yêu cầu filesystem I/O. Task notification được giao tại các ranh giới tool-round, không phải ngay lập tức. Hàng đợi lệnh giới thiệu một độ trễ round-trip đầy đủ -- coordinator gửi message, message chờ worker hoàn thành tool use hiện tại, worker xử lý message, và kết quả được ghi vào đĩa để coordinator đọc.

Quản lý trạng thái thêm độ phức tạp. Bảy loại task, năm trạng thái, và hàng chục trường cho mỗi trạng thái task. Logic eviction, bộ đếm thu gom rác, giới hạn bộ nhớ -- tất cả điều này tồn tại vì tăng trưởng trạng thái không bị ràng buộc gây ra các sự cố sản xuất thực sự (RSS 36,8GB).

Không có nghĩa là orchestration là sai. Điều đó có nghĩa là orchestration là một công cụ có chi phí, và chi phí nên được so sánh với lợi ích. Chạy 5 worker song song để tìm kiếm codebase là đáng khi tìm kiếm sẽ mất 5 phút tuần tự. Chạy một coordinator để sửa một lỗi chính tả trong một file là overhead thuần túy.

---

## Những Gì Tầng Orchestration Tiết Lộ

Khía cạnh thú vị nhất của hệ thống này không phải là bất kỳ cơ chế riêng lẻ nào -- trạng thái task, mailbox, và thông báo XML đều là kỹ thuật đơn giản. Điều thú vị là *triết lý thiết kế* nổi lên từ cách chúng phù hợp với nhau.

"Không bao giờ ủy quyền sự hiểu biết" của coordinator prompt không chỉ là lời khuyên tốt cho LLM orchestration. Đó là tuyên bố về giới hạn cơ bản của lý luận dựa trên context window. Một worker với context window mới không thể hiểu những gì coordinator đã hiểu sau khi đọc 50 file và tổng hợp ba báo cáo nghiên cứu. Cách duy nhất để thu hẹp khoảng cách đó là coordinator chắt lọc sự hiểu biết của nó thành một prompt cụ thể, có thể thực hiện được. Ủy quyền mơ hồ không chỉ là kém hiệu quả -- nó là mất mát thông tin theo lý thuyết thông tin.

Pattern auto-resume trong SendMessage tiết lộ sở thích *tính đơn giản bề ngoài hơn tính đơn giản thực sự*. Triển khai là phức tạp -- đọc transcript đĩa, tái tạo trạng thái thay thế nội dung, tái giải quyết định nghĩa agent. Nhưng interface là tầm thường: gửi message, và nó hoạt động bất kể người nhận còn sống hay đã chết. Độ phức tạp được hấp thụ bởi cơ sở hạ tầng để model (và người dùng) có thể lý luận theo các thuật ngữ đơn giản hơn.

Và giới hạn bộ nhớ 50 message trên in-process teammate là lời nhắc nhở rằng các hệ thống orchestration hoạt động dưới các ràng buộc vật lý thực sự. 292 agent trong 2 phút đạt 36,8GB RSS không phải là mối quan tâm lý thuyết -- nó đã xảy ra trong sản xuất. Các trừu tượng là thanh lịch, nhưng chúng chạy trên phần cứng với bộ nhớ hữu hạn, và hệ thống phải suy giảm gracefully khi người dùng đẩy nó đến cực điểm.

Cũng có một bài học trong kiến trúc theo lớp chính nó. Task state machine là agnostic -- nó không biết về coordinator hay swarm. Các kênh truyền thông là agnostic -- SendMessage không biết liệu nó đang được gọi bởi một coordinator, một swarm leader, hay một agent độc lập. Coordinator prompt được lớp trên đỉnh, thêm phương pháp luận mà không thay đổi máy móc cơ bản. Mỗi lớp có thể được hiểu độc lập, kiểm tra độc lập, và phát triển độc lập. Khi team thêm hệ thống swarm, họ không cần sửa đổi task state machine. Khi họ thêm coordinator prompt, họ không cần sửa đổi SendMessage.

Đây là đặc điểm của orchestration được factor tốt: các primitive là chung, và các pattern được tổ hợp từ chúng. Một coordinator chỉ là một agent với các tool bị hạn chế và một system prompt chi tiết. Một swarm leader chỉ là một agent với team context và quyền truy cập mailbox. Một background worker chỉ là một agent với abort controller độc lập và file đầu ra đĩa. Bảy loại task, năm trạng thái, và bốn chế độ định tuyến kết hợp để tạo ra các pattern orchestration lớn hơn tổng các phần của chúng.

Tầng orchestration là nơi Claude Code dừng là một công cụ thực thi đơn luồng và trở thành thứ gì đó gần hơn với một team phát triển. Task state machine cung cấp sổ sách kế toán. Các kênh truyền thông cung cấp luồng thông tin. Coordinator prompt cung cấp phương pháp luận. Và hệ thống swarm cung cấp topology ngang hàng cho các vấn đề không phù hợp với một phân cấp chặt chẽ. Cùng nhau, chúng làm cho một ngôn ngữ model có thể thực hiện những gì không một model invocation đơn nào có thể: làm việc trên các vấn đề rộng, song song, với sự điều phối.

Chương tiếp theo xem xét hệ thống quyền -- tầng an toàn xác định agent nào có thể làm gì, và cách các thao tác nguy hiểm được leo thang từ worker lên con người. Orchestration không có kiểm soát quyền sẽ là một bộ khuếch đại lực cho các sai lầm. Hệ thống quyền đảm bảo rằng nhiều agent hơn có nghĩa là nhiều khả năng hơn, không phải nhiều rủi ro hơn.
