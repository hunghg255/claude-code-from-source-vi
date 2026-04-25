# Chương 7: Thực Thi Tool Song Song (Concurrent Tool Execution)

## Chi Phí Của Việc Chờ Đợi

Chương 6 đã truy vết vòng đời của một lần gọi tool -- từ khối `tool_use` thô trong phản hồi API qua việc xác thực đầu vào, kiểm tra quyền, thực thi, và định dạng kết quả. Pipeline đó xử lý một tool. Nhưng model hiếm khi chỉ yêu cầu một tool.

Một tương tác Claude Code điển hình liên quan đến ba đến năm lần gọi tool mỗi lượt. "Đọc hai file này, grep tìm pattern này, rồi sửa hàm này." Model phát ra tất cả những lệnh đó trong một phản hồi duy nhất. Nếu mỗi tool mất 200 millisecond, chạy tuần tự sẽ tốn đúng một giây. Nếu các lệnh Read và Grep là độc lập -- và chúng đúng là vậy -- chạy song song sẽ giảm xuống còn 200 millisecond. Cải thiện gấp năm lần, miễn phí.

Nhưng không phải tất cả các tool đều độc lập. Một lệnh Edit sửa `config.ts` không thể chạy đồng thời (concurrently) với một lệnh Edit khác cũng sửa `config.ts`. Một lệnh Bash tạo thư mục phải hoàn thành trước khi một lệnh Bash ghi file vào thư mục đó. Tính đồng thời (concurrency) không phải là thuộc tính toàn cục của một tool. Đó là thuộc tính của một lần gọi tool cụ thể với các đầu vào cụ thể.

Đây là nhận thức dẫn dắt toàn bộ hệ thống đồng thời: **tính an toàn là theo từng lần gọi, không phải theo loại tool**. `Bash("ls -la")` an toàn để song song hóa. `Bash("rm -rf build/")` thì không. Cùng một tool, đầu vào khác nhau, phân loại đồng thời khác nhau. Hệ thống phải kiểm tra đầu vào trước khi quyết định.

Claude Code triển khai hai lớp tối ưu hóa đồng thời. Lớp đầu tiên là **điều phối theo lô (batch orchestration)**: sau khi phản hồi của model được nhận đầy đủ, phân chia các lần gọi tool thành các nhóm đồng thời và tuần tự, rồi thực thi từng nhóm một cách phù hợp. Lớp thứ hai là **thực thi đầu cơ (speculative execution)**: bắt đầu chạy các tool *trong khi model vẫn đang stream phản hồi của nó*, thu hoạch kết quả trước khi phản hồi hoàn tất. Cùng nhau, hai cơ chế này loại bỏ phần lớn thời gian thực tế mà nếu không sẽ phải chờ đợi.

---

## Thuật Toán Phân Vùng (Partition Algorithm)

Điểm vào là `partitionToolCalls()` trong `toolOrchestration.ts`. Nó nhận một mảng có thứ tự của các thông điệp `ToolUseBlock` và tạo ra một mảng các lô (batch), trong đó mỗi lô là "tất cả đều an toàn để đồng thời" hoặc "một tool tuần tự duy nhất."

```typescript
// Pseudocode — minh họa thuật toán phân vùng
type Group = { parallel: boolean; calls: ToolCall[] }

function groupBySafety(calls: ToolCall[], registry: ToolRegistry): Group[] {
  return calls.reduce((groups, call) => {
    const def = registry.lookup(call.name)
    const input = def?.schema.safeParse(call.input)
    // Fail-closed: lỗi parse hoặc exception → tuần tự
    const safe = input?.success
      ? tryCatch(() => def.isParallelSafe(input.data), false)
      : false
    // Gộp các lần gọi an toàn liên tiếp vào một nhóm
    if (safe && groups.at(-1)?.parallel) {
      groups.at(-1)!.calls.push(call)
    } else {
      groups.push({ parallel: safe, calls: [call] })
    }
    return groups
  }, [] as Group[])
}
```

Thuật toán duyệt mảng từ trái sang phải. Với mỗi lần gọi tool:

1. **Tra cứu định nghĩa tool** theo tên.
2. **Parse đầu vào** với Zod schema của tool qua `safeParse()`. Nếu parse thất bại, tool được phân loại bảo thủ là không an toàn để đồng thời.
3. **Gọi `isConcurrencySafe(parsedInput)`** trên định nghĩa tool. Đây là nơi phân loại theo từng đầu vào xảy ra. Tool Bash phân tích chuỗi lệnh, kiểm tra xem mọi lệnh con có chỉ đọc (`ls`, `grep`, `cat`, `git status`) không, và trả về `true` chỉ khi toàn bộ lệnh ghép là đọc thuần túy. Tool Read luôn trả về `true`. Tool Edit luôn trả về `false`. Lần gọi được bọc trong try-catch -- nếu `isConcurrencySafe` ném lỗi (ví dụ chuỗi lệnh Bash không thể được parse bởi thư viện shell-quote), tool mặc định về tuần tự.
4. **Gộp hoặc tạo lô mới.** Nếu tool hiện tại an toàn để đồng thời VÀ lô gần nhất cũng an toàn để đồng thời, thêm vào lô đó. Ngược lại, tạo lô mới.

Kết quả là một chuỗi lô xen kẽ giữa các nhóm đồng thời và các mục tuần tự đơn lẻ. Hãy xem qua một ví dụ cụ thể:

```
Model yêu cầu: [Read, Read, Grep, Edit, Read]

Bước 1: Read  → an toàn đồng thời → lô mới {safe, [Read]}
Bước 2: Read  → an toàn đồng thời → thêm vào {safe, [Read, Read]}
Bước 3: Grep  → an toàn đồng thời → thêm vào {safe, [Read, Read, Grep]}
Bước 4: Edit  → KHÔNG an toàn    → lô mới {serial, [Edit]}
Bước 5: Read  → an toàn đồng thời → lô mới {safe, [Read]}

Kết quả: 3 lô
  Lô 1: [Read, Read, Grep]  — chạy đồng thời
  Lô 2: [Edit]              — chạy riêng lẻ
  Lô 3: [Read]              — chạy đồng thời (chỉ một tool)
```

Việc phân vùng là tham lam (greedy) và bảo toàn thứ tự. Các tool an toàn liên tiếp tích lũy vào một lô duy nhất. Bất kỳ tool không an toàn nào đều phá vỡ chuỗi và bắt đầu lô mới. Điều này có nghĩa là thứ tự model phát ra các lần gọi tool rất quan trọng -- nếu nó xen một Write giữa hai Read, bạn nhận được ba lô thay vì hai. Trong thực tế, các model có xu hướng gom các lần đọc lại với nhau, đây là trường hợp phổ biến mà thuật toán được tối ưu hóa cho.

---

## Thực Thi Theo Lô (Batch Execution)

Generator `runTools()` lặp qua các lô đã phân vùng và phân phối từng lô đến bộ thực thi phù hợp.

### Các Lô Đồng Thời

Với một lô đồng thời, `runToolsConcurrently()` kích hoạt tất cả các tool song song bằng tiện ích `all()` giới hạn số generator hoạt động đồng thời tại giới hạn đồng thời:

```typescript
// Pseudocode — minh họa pattern phân phối đồng thời
async function* dispatchParallel(calls, context) {
  yield* boundedAll(
    calls.map(async function* (call) {
      context.markInProgress(call.id)
      yield* executeSingle(call, context)
      context.markComplete(call.id)
    }),
    MAX_CONCURRENCY,  // Mặc định: 10
  )
}
```

Giới hạn đồng thời mặc định là 10, có thể cấu hình qua `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`. Mười là rộng rãi -- bạn hiếm khi thấy hơn năm hoặc sáu lần gọi tool trong một phản hồi model duy nhất. Giới hạn tồn tại như một van an toàn cho các trường hợp bất thường, không phải như một ràng buộc thông thường.

Tiện ích `all()` là một biến thể có nhận thức về generator của `Promise.all` với đồng thời có giới hạn. Nó khởi động tối đa N generator đồng thời, yield kết quả từ bất kỳ generator nào hoàn thành trước, và khởi động generator tiếp theo trong hàng đợi khi mỗi generator hoàn thành. Cơ chế tương tự như một pool tác vụ được bảo vệ bởi semaphore, nhưng được điều chỉnh cho các async generator yield kết quả trung gian.

**Xếp hàng bộ sửa đổi context (context modifier queuing)** là phần tinh tế. Một số tool tạo ra các *context modifier* -- các hàm biến đổi `ToolUseContext` cho các tool tiếp theo. Khi các tool chạy đồng thời, bạn không thể áp dụng các modifier này ngay lập tức vì các tool khác trong cùng lô đang đọc cùng context. Thay vào đó, các modifier được thu thập trong một map có khóa là tool use ID:

```typescript
const queuedContextModifiers: Record<
  string,
  ((context: ToolUseContext) => ToolUseContext)[]
> = {}
```

Sau khi toàn bộ lô đồng thời hoàn thành, các modifier được áp dụng theo thứ tự tool (không phải thứ tự hoàn thành), bảo toàn sự tiến hóa context xác định:

```typescript
for (const block of blocks) {
  const modifiers = queuedContextModifiers[block.id]
  if (!modifiers) continue
  for (const modifier of modifiers) {
    currentContext = modifier(currentContext)
  }
}
```

Trong thực tế, không có tool nào an toàn để đồng thời hiện tại tạo ra context modifier -- comment trong codebase thừa nhận điều này rõ ràng. Nhưng cơ sở hạ tầng tồn tại vì các tool có thể được thêm bởi MCP server, và một MCP tool chỉ đọc tùy chỉnh có thể hợp lệ muốn sửa đổi context (ví dụ cập nhật một tập hợp "files đã thấy").

### Các Lô Tuần Tự

Thực thi tuần tự rất đơn giản. Mỗi tool chạy, các context modifier của nó được áp dụng ngay lập tức, và tool tiếp theo thấy context đã cập nhật:

```typescript
for (const toolUse of toolUseMessages) {
  for await (const update of runToolUse(toolUse, /* ... */)) {
    if (update.contextModifier) {
      currentContext = update.contextModifier.modifyContext(currentContext)
    }
    yield { message: update.message, newContext: currentContext }
  }
}
```

Đây là sự khác biệt quan trọng. Các tool tuần tự có thể thay đổi thế giới cho các tool tiếp theo. Một lệnh Edit sửa đổi file; lệnh Read tiếp theo thấy phiên bản đã sửa đổi. Một lệnh Bash tạo thư mục; lệnh Bash tiếp theo ghi vào đó. Context modifier là sự hình thức hóa của sự phụ thuộc này: chúng cho phép một tool nói "môi trường thực thi đã thay đổi, đây là cách thay đổi."

---

## Bộ Thực Thi Tool Streaming (Streaming Tool Executor)

Điều phối theo lô loại bỏ việc tuần tự hóa không cần thiết *sau khi* phản hồi của model đến. Nhưng có một cơ hội lớn hơn: phản hồi của model mất thời gian để stream. Một phản hồi đa tool điển hình có thể mất 2-3 giây để đến đầy đủ. Lần gọi tool đầu tiên có thể parse được sau 500 millisecond. Tại sao phải đợi 2 giây còn lại?

Lớp `StreamingToolExecutor` triển khai thực thi đầu cơ. Khi model stream phản hồi của nó, mỗi khối `tool_use` được chuyển đến bộ thực thi ngay khi nó được parse hoàn chỉnh. Bộ thực thi bắt đầu chạy ngay lập tức -- trong khi model vẫn đang tạo ra lần gọi tool tiếp theo. Khi phản hồi hoàn tất stream, một số tool có thể đã hoàn thành.

```mermaid
gantt
    title Thực Thi Tool Tuần Tự vs Stream
    dateFormat X
    axisFormat %Ls

    section Tuần Tự
    Model stream phản hồi     :a1, 0, 2500
    Tool 1 (0.2s)              :a2, after a1, 200
    Tool 2 (0.3s)              :a3, after a2, 300
    Tool 3 (0.1s)              :a4, after a3, 100

    section Streaming Executor
    Model stream phản hồi     :b1, 0, 2500
    Tool 1 bắt đầu lúc 0.5s   :b2, 500, 700
    Tool 2 bắt đầu lúc 1.2s   :b3, 1200, 1500
    Tool 3 drain sau stream    :b4, 2500, 2600
```

Tổng tuần tự: 3.1s. Tổng streaming: 2.6s -- tool 1 và 2 hoàn thành trong quá trình streaming, tiết kiệm 16% thời gian thực tế.

Tiết kiệm tích lũy theo cấp số nhân. Khi model yêu cầu năm tool chỉ đọc và phản hồi mất 3 giây để stream, tất cả năm tool có thể bắt đầu và hoàn thành trong 3 giây đó. Giai đoạn drain sau stream không còn gì để làm. Người dùng thấy kết quả gần như ngay lập tức sau ký tự cuối cùng của phản hồi model xuất hiện.

### Vòng Đời Tool

Mỗi tool được theo dõi bởi bộ thực thi tiến qua bốn trạng thái:

```mermaid
stateDiagram-v2
    queued --> executing: kiểm tra đồng thời thành công
    executing --> completed: call() kết thúc
    completed --> yielded: kết quả được phát ra theo thứ tự
```

- **queued**: Khối `tool_use` đã được parse và đăng ký. Đang chờ điều kiện đồng thời cho phép thực thi.
- **executing**: Hàm `call()` của tool đang chạy. Kết quả tích lũy trong buffer.
- **completed**: Thực thi hoàn thành. Kết quả sẵn sàng để yield cho cuộc hội thoại.
- **yielded**: Kết quả đã được phát ra. Trạng thái cuối.

### addTool(): Xếp Hàng Trong Khi Stream

```typescript
addTool(block: ToolUseBlock, assistantMessage: AssistantMessage): void
```

Được gọi bởi parser phản hồi streaming mỗi khi một khối `tool_use` hoàn chỉnh đến. Phương thức này:

1. Tra cứu định nghĩa tool. Nếu không tìm thấy, ngay lập tức tạo một mục `completed` với thông báo lỗi -- không có ý nghĩa gì khi xếp hàng một tool không tồn tại.
2. Parse đầu vào và xác định `isConcurrencySafe` bằng cùng logic như `partitionToolCalls()`.
3. Đẩy một `TrackedTool` với trạng thái `'queued'`.
4. Gọi `processQueue()` -- có thể bắt đầu tool ngay lập tức.

Lần gọi `processQueue()` là fire-and-forget (`void this.processQueue()`). Bộ thực thi không await nó. Điều này có chủ đích: `addTool()` được gọi từ event handler của parser streaming, và việc block ở đó sẽ làm đình trệ việc parse phản hồi. Tool bắt đầu thực thi trong background trong khi parser tiếp tục tiêu thụ stream.

### processQueue(): Kiểm Tra Chấp Nhận

Kiểm tra chấp nhận là một predicate đơn:

```typescript
// Pseudocode — minh họa quy tắc loại trừ lẫn nhau
canRun = noToolsRunning || (newToolIsSafe && allRunningAreSafe)
```

Một tool có thể bắt đầu thực thi khi và chỉ khi:
- **Không có tool nào đang thực thi** (hàng đợi trống), HOẶC
- **Cả tool mới và tất cả các tool đang thực thi đều an toàn để đồng thời.**

Đây là hợp đồng loại trừ lẫn nhau (mutual exclusion). Một tool không đồng thời yêu cầu quyền truy cập độc quyền -- không có gì khác có thể đang chạy. Các tool đồng thời có thể chia sẻ đường băng với các tool đồng thời khác, nhưng một tool không đồng thời duy nhất trong tập đang thực thi sẽ chặn tất cả.

Phương thức `processQueue()` lặp qua tất cả các tool theo thứ tự. Với mỗi tool đang xếp hàng, nó kiểm tra `canExecuteTool()`. Nếu tool có thể chạy, nó bắt đầu. Nếu một tool không đồng thời chưa thể chạy, vòng lặp *break* -- nó dừng kiểm tra các tool tiếp theo hoàn toàn, vì các tool không đồng thời phải duy trì thứ tự. Nếu một tool đồng thời không thể chạy (bị chặn bởi một tool không đồng thời đang thực thi), vòng lặp *continue* -- nhưng trong thực tế điều này hiếm khi hữu ích, vì các tool đồng thời sau một tool chặn không đồng thời thường phụ thuộc vào kết quả của nó anyway.

### executeTool(): Vòng Lặp Thực Thi Cốt Lõi

Phương thức này là nơi độ phức tạp thực sự tồn tại. Nó quản lý các abort controller, cascading lỗi, báo cáo tiến trình, và context modifier.

**Các child abort controller.** Mỗi tool nhận `AbortController` riêng là con của một sibling-level controller dùng chung.

Hệ thống phân cấp có ba cấp độ sâu: query-level controller (thuộc REPL, kích hoạt khi người dùng Ctrl+C) là cha của sibling controller (thuộc streaming executor, kích hoạt khi có lỗi Bash) là cha của mỗi individual controller của tool. Hủy sibling controller giết tất cả các tool đang chạy. Hủy individual controller của tool chỉ giết tool đó -- nhưng nó cũng bubble up lên query controller nếu lý do hủy không phải là lỗi sibling. Bubble-up này ngăn hệ thống âm thầm bỏ qua bộ thực thi khi, ví dụ, một từ chối quyền phải kết thúc toàn bộ lượt.

Bubble-up này rất cần thiết cho việc từ chối quyền. Khi người dùng từ chối một tool trong hộp thoại quyền, abort controller của tool kích hoạt. Tín hiệu đó phải đến query loop để nó có thể kết thúc lượt. Không có nó, query loop sẽ tiếp tục như thể không có gì xảy ra, gửi thông báo từ chối cũ cho model.

**Cascade lỗi sibling.** Khi một tool tạo ra kết quả lỗi, bộ thực thi kiểm tra xem có nên hủy các sibling tool không. Quy tắc: **chỉ lỗi Bash mới cascade.** Khi một lệnh shell lỗi, bộ thực thi ghi lại lỗi, chụp mô tả về tool bị lỗi, và hủy sibling controller -- điều này hủy tất cả các tool đang chạy khác trong lô.

Lý do là thực dụng. Các lệnh Bash thường tạo thành chuỗi phụ thuộc ngầm: `mkdir build && cp src/* build/ && tar -czf dist.tar.gz build/`. Nếu `mkdir` thất bại, chạy `cp` và `tar` là vô nghĩa. Hủy sibling ngay lập tức tiết kiệm thời gian và tránh các thông báo lỗi gây nhầm lẫn.

Lỗi Read và Grep, ngược lại, là độc lập. Nếu một lần đọc file thất bại vì file bị xóa, điều đó không ảnh hưởng đến một grep đồng thời đang tìm kiếm trong thư mục khác. Hủy grep sẽ lãng phí công việc vô lý.

Cascade lỗi tạo ra các thông báo lỗi tổng hợp cho các sibling tool:

```
Cancelled: parallel tool call Bash(mkdir build) errored
```

Mô tả bao gồm 40 ký tự đầu tiên của lệnh hoặc đường dẫn file bị lỗi, cung cấp đủ context để model hiểu điều gì đã xảy ra.

**Các thông báo tiến trình (progress messages)** được xử lý riêng biệt với kết quả. Trong khi kết quả được buffer và yield theo thứ tự, các thông báo tiến trình (cập nhật trạng thái như "Đang đọc file..." hoặc "Đang tìm kiếm...") đi vào một mảng `pendingProgress` và được yield ngay lập tức qua `getCompletedResults()`. Một resolve callback đánh thức vòng lặp `getRemainingResults()` khi có tiến trình mới đến, ngăn UI xuất hiện bị đóng băng trong quá trình các tool chạy lâu.

**Tái xử lý hàng đợi.** Sau mỗi lần tool hoàn thành, `processQueue()` được gọi lại:

```typescript
void promise.finally(() => {
  void this.processQueue()
})
```

Đây là cách các tool tuần tự bị chặn bởi một lô đồng thời được bắt đầu. Khi tool đồng thời cuối cùng hoàn thành, kiểm tra `canExecuteTool()` của tool không đồng thời tiếp theo thành công và nó bắt đầu thực thi.

### Thu Hoạch Kết Quả (Result Harvesting)

Streaming executor hiển thị hai phương thức thu hoạch, được thiết kế cho hai giai đoạn khác nhau của vòng đời phản hồi.

**`getCompletedResults()` -- thu hoạch giữa stream.** Đây là synchronous generator được gọi giữa các chunk của phản hồi API streaming. Nó duyệt mảng tool theo thứ tự và yield kết quả cho bất kỳ tool nào đã hoàn thành:

`getCompletedResults()` là synchronous generator duyệt mảng tool theo thứ tự nộp. Với mỗi tool, nó trước tiên drain các thông báo tiến trình đang chờ. Nếu tool đã hoàn thành, nó yield kết quả và đánh dấu là đã yield. Quy tắc quan trọng: nếu một tool không đồng thời vẫn đang thực thi, quá trình duyệt **break** -- không có gì sau nó có thể được yield, ngay cả khi các tool tiếp theo đã hoàn thành. Kết quả sau một tool tuần tự có thể phụ thuộc vào các sửa đổi context của nó, vì vậy chúng phải đợi. Với các tool đồng thời, hạn chế này không áp dụng; vòng lặp bỏ qua các tool đồng thời đang thực thi và tiếp tục kiểm tra các mục tiếp theo.

Break này là cơ chế bảo toàn thứ tự. Nếu một tool không đồng thời vẫn đang thực thi, không có gì sau nó có thể được yield -- ngay cả khi các tool tiếp theo đã hoàn thành. Kết quả sau một tool tuần tự có thể phụ thuộc vào các sửa đổi context của nó, vì vậy chúng phải đợi. Với các tool đồng thời, hạn chế này không áp dụng; vòng lặp bỏ qua các tool đồng thời đang thực thi và tiếp tục kiểm tra các mục tiếp theo.

**`getRemainingResults()` -- drain sau stream.** Được gọi sau khi phản hồi của model được nhận đầy đủ. Async generator này lặp cho đến khi mọi tool được yield:

`getRemainingResults()` là post-stream drain. Nó lặp cho đến khi mọi tool được yield. Trong mỗi lần lặp, nó xử lý hàng đợi (bắt đầu bất kỳ tool nào mới được mở khóa), yield bất kỳ kết quả nào đã hoàn thành qua `getCompletedResults()`, và sau đó -- nếu các tool vẫn đang thực thi nhưng không có gì mới hoàn thành -- sử dụng `Promise.race` để idle-wait trên bất kỳ cái nào hoàn thành trước: promise của bất kỳ tool đang thực thi nào, hoặc một tín hiệu tiến trình có sẵn. Điều này tránh busy-polling trong khi vẫn đánh thức ngay khi có điều gì đó xảy ra. Khi không có tool nào hoàn thành và không có gì mới có thể bắt đầu, bộ thực thi chờ bất kỳ tool đang thực thi nào hoàn thành (hoặc tiến trình đến). Điều này tránh busy-polling trong khi vẫn đánh thức ngay khi có điều gì đó xảy ra.

### Bảo Toàn Thứ Tự (Order Preservation)

Kết quả được yield theo thứ tự các tool được *nhận*, không phải thứ tự chúng *hoàn thành*. Đây là một lựa chọn thiết kế có chủ đích.

Hãy xem xét phản hồi model yêu cầu `[Read("a.ts"), Read("b.ts"), Read("c.ts")]`. Cả ba bắt đầu đồng thời. `c.ts` hoàn thành trước (nó nhỏ hơn), rồi `a.ts`, rồi `b.ts`. Nếu kết quả được yield theo thứ tự hoàn thành, cuộc hội thoại sẽ hiển thị:

```
Tool result: c.ts contents
Tool result: a.ts contents
Tool result: b.ts contents
```

Nhưng model phát ra chúng theo thứ tự a-b-c. Lịch sử hội thoại phải khớp với kỳ vọng của model, hoặc lượt tiếp theo sẽ bị nhầm lẫn về kết quả nào tương ứng với yêu cầu nào. Bằng cách yield theo thứ tự đến, cuộc hội thoại giữ tính nhất quán:

```
Tool result: a.ts contents  (hoàn thành thứ hai, yield thứ nhất)
Tool result: b.ts contents  (hoàn thành thứ ba, yield thứ hai)
Tool result: c.ts contents  (hoàn thành thứ nhất, yield thứ ba)
```

Chi phí là nhỏ: nếu tool 1 chậm và tool 2-5 nhanh, các kết quả nhanh ngồi trong buffer cho đến khi tool 1 hoàn thành. Nhưng giải pháp thay thế -- sự không nhất quán của cuộc hội thoại -- thì tệ hơn nhiều.

### discard(): Lối Thoát Dự Phòng Streaming Fallback

Khi API response stream thất bại giữa chừng (lỗi mạng, server ngắt kết nối), hệ thống thử lại với một lần gọi API mới. Nhưng streaming executor có thể đã bắt đầu các tool từ lần thử thất bại. Các kết quả đó bây giờ là mồ côi -- chúng tương ứng với một phản hồi không bao giờ được nhận đầy đủ.

```typescript
discard(): void {
  this.discarded = true
}
```

Đặt `discarded = true` gây ra:
- `getCompletedResults()` trả về ngay lập tức với không có kết quả.
- `getRemainingResults()` trả về ngay lập tức với không có kết quả.
- Bất kỳ tool nào bắt đầu thực thi kiểm tra `getAbortReason()`, thấy `streaming_fallback`, và nhận lỗi tổng hợp thay vì thực sự chạy.

Bộ thực thi bị hủy được bỏ lại. Một bộ thực thi mới được tạo cho lần thử lại.

---

## Các Thuộc Tính Đồng Thời Của Tool

Mỗi tool tích hợp khai báo các đặc tính đồng thời thông qua phương thức `isConcurrencySafe()`. Phân loại không tùy tiện -- nó phản ánh hiệu ứng thực tế của tool trên trạng thái chia sẻ.

| Tool | An Toàn Đồng Thời | Điều Kiện | Lý Do |
|------|------------------|-----------|-------|
| **Read** | Luôn luôn | -- | Đọc thuần túy. Không có tác dụng phụ. |
| **Grep** | Luôn luôn | -- | Đọc thuần túy. Bọc ripgrep. |
| **Glob** | Luôn luôn | -- | Đọc thuần túy. Liệt kê file. |
| **Fetch** | Luôn luôn | -- | HTTP GET. Không có tác dụng phụ cục bộ. |
| **WebSearch** | Luôn luôn | -- | Gọi API đến nhà cung cấp tìm kiếm. |
| **Bash** | Đôi khi | Chỉ các lệnh chỉ đọc | `isReadOnly()` phân tích lệnh và phân loại các lệnh con. `ls`, `git status`, `cat`, `grep` là an toàn. `rm`, `mkdir`, `mv` thì không. |
| **Edit** | Không bao giờ | -- | Sửa đổi file. Hai lệnh edit đồng thời vào cùng file sẽ làm hỏng nó. |
| **Write** | Không bao giờ | -- | Tạo hoặc ghi đè file. Cùng nguy cơ làm hỏng. |
| **NotebookEdit** | Không bao giờ | -- | Sửa đổi file `.ipynb`. |

Phân loại của tool Bash xứng đáng được giải thích thêm. Nó sử dụng `splitCommandWithOperators()` để phân rã các lệnh ghép (`&&`, `||`, `;`, `|`), rồi phân loại từng lệnh con theo các tập hợp đã biết là an toàn:

- **Lệnh tìm kiếm (search commands)**: `grep`, `rg`, `find`, `fd`, `ag`, `ack`
- **Lệnh đọc (read commands)**: `cat`, `head`, `tail`, `wc`, `jq`, `less`, `file`, `stat`
- **Lệnh liệt kê (list commands)**: `ls`, `tree`, `du`, `df`
- **Lệnh trung tính (neutral commands)**: `echo`, `printf` (không có tác dụng phụ nhưng không phải "reads")

Một lệnh ghép chỉ đọc khi mọi lệnh con không trung tính đều nằm trong tập hợp tìm kiếm, đọc, hoặc liệt kê. `ls -la && cat README.md` là an toàn. `ls -la && rm -rf build/` thì không -- `rm` làm nhiễm toàn bộ lệnh.

---

## Hợp Đồng Hành Vi Ngắt (Interrupt Behavior Contract)

Trong khi các tool đang thực thi, người dùng có thể gõ một tin nhắn mới. Điều gì nên xảy ra? Câu trả lời phụ thuộc vào tool.

Mỗi tool khai báo phương thức `interruptBehavior()` trả về `'cancel'` hoặc `'block'`:

- **`'cancel'`**: Dừng tool ngay lập tức, loại bỏ kết quả một phần, và xử lý tin nhắn người dùng mới. Được sử dụng bởi các tool mà việc thực thi một phần là vô hại (đọc, tìm kiếm).
- **`'block'`**: Tiếp tục tool cho đến khi hoàn thành. Tin nhắn mới của người dùng chờ đợi. Được sử dụng bởi các tool mà việc ngắt sẽ để lại hệ thống trong trạng thái không nhất quán (ghi đang thực hiện, các lệnh bash chạy lâu). Đây là mặc định.

Streaming executor theo dõi trạng thái có thể ngắt của tập tool hiện tại:

Trạng thái có thể ngắt được cập nhật bằng cách kiểm tra tất cả các tool đang thực thi: tập hợp chỉ có thể ngắt khi mọi tool đang thực thi đều hỗ trợ hủy. Nếu ngay cả một tool có interrupt behavior là `'block'`, toàn bộ tập hợp được coi là không thể ngắt.

UI chỉ hiển thị chỉ báo "có thể ngắt" khi TẤT CẢ các tool đang thực thi hỗ trợ hủy. Nếu ngay cả một tool là `'block'`, toàn bộ tập hợp được coi là không thể ngắt. Điều này bảo thủ nhưng đúng: bạn không thể có ý nghĩa ngắt một lô mà một tool vẫn sẽ tiếp tục chạy.

Khi người dùng ngắt và tất cả các tool đều có thể hủy, abort controller kích hoạt với lý do `'interrupt'`. Phương thức `getAbortReason()` của bộ thực thi kiểm tra interrupt behavior của từng tool riêng lẻ -- một tool `'cancel'` nhận lỗi tổng hợp `user_interrupted`, trong khi một tool `'block'` (sẽ không có mặt trong một tập hợp hoàn toàn có thể ngắt, nhưng code xử lý trường hợp biên) tiếp tục chạy.

---

## Context Modifier: Hợp Đồng Chỉ Tuần Tự

Context modifier là các hàm của kiểu `(context: ToolUseContext) => ToolUseContext`. Chúng cho phép một tool nói "Tôi đã thay đổi điều gì đó về môi trường thực thi mà các tool tiếp theo cần biết."

Hợp đồng rất đơn giản: **context modifier chỉ được áp dụng cho các tool tuần tự (không an toàn để đồng thời).** Điều này được nêu rõ ràng trong source:

```typescript
// NOTE: chúng ta hiện không hỗ trợ context modifier cho các tool đồng thời.
//       Không có modifier nào đang được sử dụng, nhưng nếu chúng ta muốn sử dụng
//       chúng trong các tool đồng thời, chúng ta cần hỗ trợ ở đây.
if (!tool.isConcurrencySafe && contextModifiers.length > 0) {
  for (const modifier of contextModifiers) {
    this.toolUseContext = modifier(this.toolUseContext)
  }
}
```

Trong đường dẫn điều phối theo lô (`toolOrchestration.ts`), các modifier của lô đồng thời được thu thập và áp dụng sau khi lô hoàn thành, theo thứ tự nộp tool. Điều này có nghĩa là các tool đồng thời trong một lô không thể thấy các thay đổi context của nhau, nhưng lô sau chúng có thể.

Sự bất đối xứng là có chủ đích. Nếu Tool A sửa đổi context và Tool B đọc context đó, chúng có sự phụ thuộc dữ liệu (data dependency). Phụ thuộc dữ liệu có nghĩa là chúng không thể chạy đồng thời. Theo định nghĩa, nếu hai tool an toàn để đồng thời, không cái nào nên phụ thuộc vào sửa đổi context của cái kia. Hệ thống thực thi điều này bằng cách hoãn áp dụng.

---

## Áp Dụng Điều Này (Apply This)

Các pattern đồng thời trong Claude Code tổng quát hóa cho bất kỳ hệ thống nào điều phối nhiều hoạt động độc lập. Ba nguyên tắc đáng rút ra.

**Phân vùng theo an toàn, không phải theo loại.** Phương thức `isConcurrencySafe(input)` nhận đầu vào đã parse, không chỉ tên tool. Phân loại theo từng lần gọi này chính xác hơn một khai báo tĩnh "loại tool này luôn an toàn." Trong các hệ thống của bạn, hãy kiểm tra các đối số của hoạt động trước khi quyết định có song song hóa không. Một lần đọc cơ sở dữ liệu an toàn để song song hóa; một lần ghi cơ sở dữ liệu vào cùng hàng thì không. Loại hoạt động một mình không đủ để cho bạn biết.

**Thực thi đầu cơ trong khi chờ I/O.** Streaming executor bắt đầu các tool trong khi phản hồi API vẫn đang đến. Cùng pattern áp dụng ở bất cứ đâu bạn có một producer chậm và các consumer nhanh: bắt đầu xử lý các mục sớm trong khi các mục sau vẫn đang được tạo ra. HTTP/2 server push, tính song song pipeline của compiler, và thực thi đầu cơ của CPU đều chia sẻ cấu trúc này. Yêu cầu chính là bạn có thể xác định công việc độc lập trước khi toàn bộ tập lệnh có sẵn.

**Bảo toàn thứ tự nộp trong kết quả.** Việc yield kết quả theo thứ tự hoàn thành thật hấp dẫn -- nó giảm thiểu độ trễ đến kết quả đầu tiên. Nhưng nếu người tiêu dùng (trong trường hợp này, là language model) mong đợi kết quả theo thứ tự cụ thể, việc sắp xếp lại chúng tạo ra sự nhầm lẫn tốn nhiều thời gian hơn để giải quyết so với tiết kiệm độ trễ. Buffer các kết quả đã hoàn thành và giải phóng chúng theo thứ tự chúng được yêu cầu. Chi phí triển khai là một lần duyệt mảng đơn giản; lợi ích đúng đắn là tuyệt đối.

Pattern streaming executor đặc biệt mạnh mẽ cho các hệ thống agent. Bất cứ khi nào vòng lặp agent của bạn liên quan đến chu kỳ "suy nghĩ, rồi hành động" nơi giai đoạn suy nghĩ tạo ra nhiều hành động độc lập, bạn có thể chồng lấp đuôi của giai đoạn suy nghĩ với phần đầu của giai đoạn hành động. Tiết kiệm tỷ lệ thuận với tỷ lệ thời gian suy nghĩ so với thời gian hành động. Đối với các agent language model, nơi thời gian suy nghĩ (tạo phản hồi API) chiếm ưu thế, tiết kiệm là đáng kể.

---

## Tóm Tắt

Hệ thống đồng thời của Claude Code hoạt động ở hai cấp độ. Thuật toán phân vùng (`partitionToolCalls`) nhóm các tool an toàn để đồng thời liên tiếp vào các lô chạy song song, trong khi cô lập các tool không an toàn vào các lô tuần tự nơi mỗi tool thấy các hiệu ứng của tool trước đó. Streaming tool executor (`StreamingToolExecutor`) đi xa hơn, bắt đầu các tool một cách đầu cơ khi chúng đến trong quá trình streaming phản hồi model, chồng lấp thực thi tool với việc tạo phản hồi.

Mô hình an toàn là bảo thủ theo thiết kế. Tính an toàn đồng thời được xác định theo từng lần gọi bằng cách kiểm tra đầu vào đã parse. Các tool không xác định mặc định về tuần tự. Lỗi parse mặc định về tuần tự. Các exception trong kiểm tra an toàn mặc định về tuần tự. Hệ thống không bao giờ đoán rằng điều gì đó an toàn để song song hóa -- tool phải khai báo khẳng định điều đó.

Xử lý lỗi theo cấu trúc phụ thuộc của các tool. Lỗi Bash cascade đến sibling vì các lệnh shell thường tạo thành các pipeline ngầm. Lỗi đọc và tìm kiếm bị cô lập vì chúng là các hoạt động độc lập. Hệ thống phân cấp abort controller -- query controller, sibling controller, per-tool controller -- cung cấp cho mỗi cấp độ khả năng hủy phạm vi của nó mà không làm gián đoạn cấp độ trên.

Kết quả là một hệ thống trích xuất tính song song tối đa từ các yêu cầu tool của model trong khi duy trì bất biến rằng lịch sử hội thoại phản ánh một chuỗi hành động có thứ tự, nhất quán. Model thấy kết quả theo thứ tự nó yêu cầu chúng. Người dùng thấy các tool hoàn thành nhanh nhất có thể theo các hoạt động cơ bản cho phép. Khoảng cách giữa hai điều đó -- tốc độ thực thi vs. thứ tự trình bày -- được thu hẹp bởi buffering, và buffer đó là phần đơn giản nhất của toàn bộ hệ thống.
