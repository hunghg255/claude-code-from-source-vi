# Chương 9: Fork Agent và Prompt Cache

## Hiểu Biết Chín Mươi Lăm Phần Trăm

Khi một agent cha sinh ra năm agent con song song, phần lớn nội dung trong mỗi API request của agent con là giống hệt nhau. System prompt giống nhau. Định nghĩa tool giống nhau. Lịch sử hội thoại giống nhau. Thông điệp assistant đã kích hoạt các lần spawn giống nhau. Điều duy nhất khác biệt là chỉ thị cuối cùng: "mày xử lý migration database," "mày viết test," "mày cập nhật docs."

Trong một lần fork điển hình với hội thoại đã có sẵn (warm conversation), tiền tố chung có thể là 80.000 token. Chỉ thị cho mỗi agent con có thể là 200 token. Đó là 99,75% trùng lặp. Prompt cache của Anthropic cho phép giảm 90% giá trên các input token đã được cache. Nếu bạn có thể khiến 80.000 token đó đánh trúng cache cho các agent con thứ 2 đến thứ 5, bạn vừa cắt giảm 90% chi phí input của bốn request đó. Đối với agent cha, đây là sự khác biệt giữa chi $4 và chi $0,50 cho cùng một lần dispatch song song.

Vấn đề là prompt caching phải khớp byte chính xác. Không phải "đủ giống." Không phải "tương đương về mặt ngữ nghĩa." Các byte phải khớp, từng ký tự một, từ byte đầu tiên của system prompt cho đến byte cuối cùng trước khi nội dung riêng của từng agent con bắt đầu phân kỳ. Một khoảng trắng thừa, một định nghĩa tool bị đảo thứ tự, một feature flag cũ thay đổi một đoạn system prompt -- và cache bị bỏ lỡ (cache miss). Toàn bộ tiền tố được xử lý lại với giá đầy đủ.

Fork agent là câu trả lời của Claude Code cho ràng buộc này. Chúng không chỉ là tiện ích để "sinh ra một agent con có đầy đủ context" -- chúng là cơ chế khai thác prompt cache được ngụy trang dưới dạng tính năng điều phối (orchestration). Mọi quyết định thiết kế trong hệ thống fork đều xuất phát từ một câu hỏi: làm thế nào để đảm bảo các tiền tố giống nhau byte-chính-xác trên nhiều agent con song song?

---

## Những Gì Fork Child Kế Thừa

Một fork agent con kế thừa bốn thứ từ agent cha, và nó kế thừa chúng bằng cách tham chiếu hoặc sao chép byte-chính-xác, không phải bằng tính toán lại.

**1. System prompt.** Không được tạo lại -- được truyền qua. Các byte system prompt đã được render sẵn của agent cha được truyền qua `override.systemPrompt`, lấy từ `toolUseContext.renderedSystemPrompt`. Đây là chuỗi chính xác đã được gửi trong API call gần nhất của agent cha.

**2. Định nghĩa tool.** Định nghĩa fork agent khai báo `tools: ['*']`, nhưng với flag `useExactTools` được đặt thành true, agent con nhận trực tiếp mảng tool đã được tổng hợp của agent cha. Không có lọc, không đảo thứ tự, không serialize lại.

**3. Lịch sử hội thoại.** Mọi thông điệp mà agent cha đã trao đổi với API -- các lượt user, lượt assistant, các lời gọi tool, kết quả tool -- đều được nhân bản vào context của agent con thông qua `forkContextMessages`.

**4. Cấu hình thinking và model.** Định nghĩa fork chỉ định `model: 'inherit'`, được resolve thành model chính xác của agent cha. Cùng model nghĩa là cùng tokenizer, cùng cửa sổ context, cùng không gian cache.

Định nghĩa fork agent là tối giản -- gần như không làm gì:

Định nghĩa fork agent được cố tình làm tối giản -- nó kế thừa mọi thứ từ agent cha. Nó chỉ định tất cả tool (`'*'`), kế thừa model của agent cha, sử dụng chế độ bubble cho permissions (để các prompt hiển thị trên terminal của agent cha), và cung cấp một hàm system prompt no-op không bao giờ thực sự được gọi -- prompt thực tế đến qua kênh override, đã được render sẵn và ổn định về mặt byte.

---

## Thủ Thuật Tiền Tố Giống Nhau Byte-Chính-Xác

API request gửi đến Claude có cấu trúc cụ thể: system prompt, rồi đến tool, rồi đến messages. Để prompt cache đánh trúng, mọi byte từ đầu request cho đến một ranh giới tiền tố nào đó phải giống hệt nhau trên tất cả các request.

Fork agent đạt được điều này bằng cách đảm bảo ba lớp được đóng băng:

**Lớp 1: System prompt qua truyền qua, không tính toán lại.**

Khi system prompt của agent cha được render cho API call gần nhất của nó, kết quả được lưu lại trong `toolUseContext.renderedSystemPrompt`. Đây là chuỗi sau tất cả quá trình nội suy động -- các feature flag GrowthBook, chi tiết môi trường, mô tả máy chủ MCP, nội dung skill, các file CLAUDE.md. Agent con fork nhận chuỗi chính xác này.

Tại sao không chỉ gọi lại `getSystemPrompt()`? Vì việc tạo system prompt không thuần túy (not pure). Các flag GrowthBook chuyển đổi từ trạng thái cold sang warm khi SDK fetch cấu hình từ xa. Một flag trả về `false` trong lượt đầu tiên của agent cha có thể trả về `true` khi fork child khởi động. Nếu system prompt bao gồm một khối điều kiện được kiểm soát bởi flag đó, prompt được render lại sẽ khác đi dù chỉ một ký tự. Cache bị bỏ lỡ. Xử lý lại toàn bộ 80.000 token với giá đầy đủ, nhân với năm agent con.

Truyền qua các byte đã render loại bỏ hoàn toàn lớp phân kỳ này.

**Lớp 2: Định nghĩa tool qua passthrough chính xác.**

Các sub-agent thông thường đi qua `resolveAgentTools()`, lọc pool tool dựa trên mảng `tools` và `disallowedTools` của định nghĩa agent, áp dụng các khác biệt chế độ permission, và có thể đảo thứ tự tool. Mảng tool được serialize kết quả sẽ khác với của agent cha -- subset khác, thứ tự khác, chú thích permission khác.

Fork agent bỏ qua hoàn toàn bước này:

```typescript
const resolvedTools = useExactTools
  ? availableTools  // mảng chính xác của agent cha
  : resolveAgentTools(agentDefinition, availableTools, isAsync).resolvedTools
```

Flag `useExactTools` chỉ được đặt thành true trên đường dẫn fork. Agent con nhận pool tool của agent cha nguyên vẹn. Cùng tool, cùng thứ tự, cùng serialization. Điều này bao gồm việc giữ nguyên tool Agent trong pool của agent con, ngay cả khi agent con bị cấm sử dụng nó -- việc xóa nó sẽ thay đổi mảng tool và phá vỡ cache.

**Lớp 3: Xây dựng mảng message.**

Đây là nơi `buildForkedMessages()` thực hiện công việc cẩn thận của nó. Hàm xây dựng hai message cuối cùng nằm giữa lịch sử chung và chỉ thị riêng của từng agent con:

Hàm `buildForkedMessages()` xây dựng hai message cuối cùng nằm giữa lịch sử chung và chỉ thị riêng của từng agent con. Thuật toán:

1. Nhân bản thông điệp assistant của agent cha (giữ nguyên tất cả các khối `tool_use` với ID gốc của chúng).
2. Với mỗi khối `tool_use`, tạo một `tool_result` với chuỗi placeholder hằng số (giống hệt nhau trên tất cả agent con).
3. Xây dựng một user message duy nhất chứa tất cả kết quả placeholder theo sau bởi chỉ thị riêng của từng agent con được bọc trong thẻ boilerplate.
4. Trả về `[clonedAssistantMessage, userMessageWithPlaceholdersAndDirective]`.

```typescript
// Pseudocode — minh họa cách xây dựng message
function buildChildMessages(directive, parentAssistant) {
  const cloned = cloneMessage(parentAssistant)
  const placeholders = parentAssistant.toolUseBlocks.map(b =>
    toolResult(b.id, CONSTANT_PLACEHOLDER)  // Giống nhau byte-chính-xác trên tất cả agent con
  )
  const userMsg = createUserMessage([...placeholders, wrapDirective(directive)])
  return [cloned, userMsg]
}
```

Mảng message kết quả cho mỗi agent con trông như sau:

```
[...shared_history, assistant(all_tool_uses), user(placeholder_results..., directive)]
```

Mọi phần tử trước chỉ thị đều giống hệt nhau trên tất cả agent con. `FORK_PLACEHOLDER_RESULT` -- một chuỗi hằng số `'Fork started -- processing in background'` -- đảm bảo ngay cả các khối kết quả tool cũng giống nhau byte-chính-xác. Các giá trị `tool_use_id` giống nhau vì chúng tham chiếu cùng một thông điệp assistant. Chỉ có khối text cuối cùng, chứa chỉ thị riêng của từng agent con, mới khác nhau.

Ranh giới cache nằm ngay trước khối text cuối đó. Mọi thứ phía trên nó -- có thể hàng chục nghìn token của system prompt, định nghĩa tool, lịch sử hội thoại, và kết quả placeholder -- đánh trúng cache với mức giảm giá 90% cho mỗi agent con sau agent con đầu tiên.

---

## Thẻ Boilerplate Fork

Chỉ thị của mỗi agent con được bọc trong một thẻ XML boilerplate phục vụ hai mục đích: nó hướng dẫn agent con cách hành xử, và nó hoạt động như một marker để phát hiện fork đệ quy.

Boilerplate chứa khoảng 10 quy tắc. Những quy tắc chính:

- **Ghi đè chỉ thị forking của agent cha.** System prompt của agent cha nói "mặc định là fork" -- boilerplate nói rõ với agent con: "chỉ thị đó dành cho agent cha. Mày LÀ fork. ĐỪNG sinh ra sub-agent."
- **Thực thi âm thầm, báo cáo một lần.** Không có text hội thoại giữa các lời gọi tool. Sử dụng tool trực tiếp, sau đó tạo một bản tóm tắt có cấu trúc.
- **Ở trong phạm vi.** Agent con không được mở rộng ra ngoài chỉ thị của nó.
- **Định dạng đầu ra có cấu trúc.** Phản hồi phải theo mẫu Scope/Result/Key files/Files changed/Issues giúp agent cha dễ dàng phân tích kết quả khi nhiều agent con báo cáo lại cùng lúc.

Quy tắc 1 đặc biệt thú vị. System prompt của agent cha -- mà fork child kế thừa nguyên vẹn vì lý do cache -- chứa các chỉ thị như "mặc định là fork khi có công việc song song." Nếu agent con tuân theo chỉ thị đó, nó sẽ cố gắng fork agent con của chính nó, tạo ra đệ quy vô hạn của các agent. Boilerplate ghi đè rõ ràng: "chỉ thị đó dành cho agent cha. Mày LÀ fork."

Định dạng đầu ra có cấu trúc (Scope/Result/Key files/Files changed/Issues) không phải là trang trí. Nó hạn chế đầu ra của agent con vào việc báo cáo thực tế, giúp agent cha dễ dàng phân tích và tổng hợp khi năm agent con báo cáo lại cùng lúc.

---

## Ngăn Chặn Fork Đệ Quy

Fork child giữ tool Agent trong pool tool của nó. Nó phải giữ -- việc xóa nó sẽ thay đổi mảng tool đã serialize và phá vỡ cache. Nhưng nếu agent con thực sự gọi tool Agent mà không có `subagent_type`, đường dẫn fork sẽ được kích hoạt lại, tạo ra một fork cháu. Fork cháu này sẽ kế thừa một context thậm chí còn lớn hơn (hội thoại agent cha + agent con), sinh ra các fork của riêng nó, và cứ thế tiếp tục.

Hai biện pháp bảo vệ ngăn chặn điều này:

**Biện pháp bảo vệ chính: kiểm tra querySource.** Khi một fork child được sinh ra, `context.options.querySource` của nó được đặt thành `'agent:builtin:fork'`. Phương thức `call()` kiểm tra điều này trước khi cho phép đường dẫn fork:

```typescript
// Trong AgentTool.call():
if (effectiveType === undefined) {
  // Đường dẫn fork -- nhưng chúng ta đã ở trong một fork chưa?
  if (querySource === 'agent:builtin:fork') {
    // Từ chối: đã là fork child
  }
}
```

Đây là đường dẫn nhanh. Nó kiểm tra một chuỗi duy nhất trong đối tượng options.

**Biện pháp bảo vệ dự phòng: quét message.** Ngăn chặn fork sử dụng hai biện pháp bảo vệ: thẻ `querySource` được đặt tại thời điểm spawn (đường dẫn nhanh -- so sánh chuỗi đơn), và một dự phòng quét lịch sử message để tìm thẻ XML boilerplate. Biện pháp dự phòng tồn tại vì `querySource` tồn tại qua autocompact, nhưng trong các trường hợp biên nơi nó không được truyền qua đúng cách, biện pháp dự phòng quét message sẽ bắt được đệ quy. Đây là cách tiếp cận đeo-cả-dây-lưng-lẫn-dây-suspender nơi chi phí kiểm tra (quét message) không đáng kể so với chi phí của việc fork đệ quy vô tình (chi phí API bùng nổ).

Tại sao cần biện pháp dự phòng? Vì Claude Code có tính năng autocompact viết lại mảng message khi context quá dài. Autocompact có thể viết lại nội dung message nhưng giữ nguyên `querySource` trong options. Về lý thuyết, chỉ cần `querySource` là đủ. Trong thực tế, biện pháp dự phòng quét message bắt các trường hợp biên nơi `querySource` không được truyền qua đúng cách -- một cách tiếp cận đeo-cả-dây-lưng-lẫn-dây-suspender nơi chi phí kiểm tra (quét message) không đáng kể so với chi phí của việc fork đệ quy vô tình (chi phí API bùng nổ).

---

## Chuyển Đổi Từ Đồng Bộ Sang Bất Đồng Bộ

Một fork child bắt đầu chạy ở tiền cảnh (foreground): các message của nó được stream đến terminal của agent cha, và agent cha bị chặn chờ hoàn thành. Nhưng nếu agent con mất quá lâu thì sao? Claude Code cho phép chuyển sang hậu cảnh (background) trong khi đang thực thi -- người dùng (hoặc auto-timeout) có thể đẩy một agent đang chạy ở tiền cảnh vào hậu cảnh mà không mất bất kỳ công việc nào.

Cơ chế này đáng ngạc nhiên vì sự đơn giản của nó:

1. Khi một foreground agent được đăng ký qua `registerAgentForeground()`, một background signal promise được tạo ra.

2. Vòng lặp đồng bộ của agent cha tranh đua giữa stream message của agent và background signal:

```
while (true) {
  const result = await Promise.race([
    iterator.next(),         // message tiếp theo từ agent
    backgroundSignal,        // tín hiệu "chuyển sang hậu cảnh"
  ])
  if (result === BACKGROUND_SIGNAL) break
  // ... xử lý message
}
```

3. Khi background signal kích hoạt, foreground iterator được kết thúc nhẹ nhàng qua `iterator.return()`. Điều này kích hoạt khối `finally` của generator, xử lý việc dọn dẹp.

4. Một instance `runAgent()` mới được sinh ra với `isAsync: true`, sử dụng cùng agent ID và lịch sử message đã tích lũy cho đến nay. Agent tiếp tục từ nơi nó dừng lại, bây giờ chạy ở hậu cảnh.

5. `call()` đồng bộ gốc trả về `{ status: 'async_launched' }`, và agent cha tiếp tục hội thoại của nó.

Không có công việc nào bị mất vì lịch sử message là trạng thái của agent. Bản ghi sidechain trên đĩa có mọi message mà agent đã tạo ra. Instance async mới phát lại từ bản ghi này và tiếp tục từ nơi instance đồng bộ dừng lại.

---

## Tự Động Chuyển Sang Hậu Cảnh

Khi biến môi trường `CLAUDE_AUTO_BACKGROUND_TASKS` hoặc flag GrowthBook `tengu_auto_background_agents` được bật, các foreground agent tự động được chuyển sang hậu cảnh sau 120 giây:

Khi được bật qua biến môi trường hoặc feature flag, các foreground agent tự động được chuyển sang hậu cảnh sau 120 giây. Khi bị tắt, hàm trả về 0 (không tự động chuyển sang hậu cảnh).

Đây là quyết định UX với các tác động về chi phí. Một foreground agent chặn terminal của agent cha -- người dùng không thể gõ, không thể đưa ra chỉ thị mới, không thể sinh ra các agent khác. Hai phút đủ dài để agent hoàn thành hầu hết các tác vụ nhanh chóng một cách đồng bộ (nơi đầu ra streaming là phản hồi hữu ích), nhưng đủ ngắn để các tác vụ chạy lâu không chiếm giữ terminal.

Trong thử nghiệm fork, câu hỏi về tự động chuyển sang hậu cảnh không còn liên quan: tất cả các fork spawn đều bị buộc là async ngay từ đầu. Tham số `run_in_background` bị ẩn hoàn toàn khỏi schema. Mỗi fork child chạy ở hậu cảnh, báo cáo lại qua `<task-notification>` khi hoàn thành, và agent cha không bao giờ bị chặn.

---

## Khi Nào Fork KHÔNG Được Sử Dụng

Fork là một trong nhiều chế độ điều phối, và nó bị loại trừ có chủ đích trong ba trường hợp:

**Chế độ Coordinator.** Chế độ coordinator và chế độ fork loại trừ lẫn nhau. Một coordinator có mô hình phân công có cấu trúc: nó duy trì một kế hoạch, phân công tác vụ cho các worker với prompt rõ ràng, và theo dõi tiến trình. Cách tiếp cận "kế thừa mọi thứ" của fork sẽ phá hoại điều này. Một coordinator được fork sẽ kế thừa system prompt của coordinator cha (nói rằng "mày là coordinator, hãy phân công công việc"), và agent con sẽ cố gắng điều phối thay vì thực thi. Hàm `isForkSubagentEnabled()` kiểm tra `isCoordinatorMode()` trước và trả về false nếu đang hoạt động.

**Các phiên không tương tác.** Người dùng SDK và API (`--print` mode, Claude Agent SDK) hoạt động không có terminal. `permissionMode: 'bubble'` của fork đưa các prompt permission lên terminal của agent cha -- không tồn tại trong chế độ không tương tác. Thay vì xây dựng một luồng permission riêng biệt, đường dẫn fork đơn giản là bị tắt. Người dùng SDK sử dụng lựa chọn `subagent_type` rõ ràng thay thế.

**subagent_type rõ ràng.** Khi model chỉ định một `subagent_type` (ví dụ: `"Explore"`, `"Plan"`, `"general-purpose"`), đường dẫn fork không được kích hoạt. Fork chỉ kích hoạt khi `subagent_type` bị bỏ qua. Điều này cho phép model lựa chọn giữa "tôi muốn một agent chuyên biệt với system prompt và tool set riêng" (type rõ ràng) và "tôi muốn một bản sao kế thừa context của chính tôi để xử lý điều này song song" (type bị bỏ qua).

---

## Kinh Tế Học

Hãy xem xét một kịch bản cụ thể. Một developer yêu cầu Claude Code refactor một module. Agent cha phân tích codebase, lập kế hoạch, và gửi năm fork child song song: một để cập nhật database schema, một để viết lại service layer, một để cập nhật router, một để sửa các test, và một để cập nhật các type.

Tại thời điểm này trong hội thoại, context chung là đáng kể:
- System prompt: ~4.000 token
- Định nghĩa tool (40+ tool): ~12.000 token
- Lịch sử hội thoại (phân tích + lập kế hoạch): ~30.000 token
- Thông điệp assistant với năm khối tool_use: ~2.000 token
- Kết quả tool placeholder: ~500 token

Tổng tiền tố chung: ~48.500 token. Chỉ thị cho mỗi agent con: ~200 token.

Không dùng fork (năm agent độc lập, mỗi agent có context mới và system prompt riêng):
- Mỗi agent con xử lý system prompt riêng + tool + task prompt
- Không có chia sẻ cache (system prompt khác nhau, tool set khác nhau)
- Chi phí: 5 x xử lý input đầy đủ

Dùng fork (tiền tố giống nhau byte-chính-xác):
- Agent con 1: 48.700 token với giá đầy đủ (cache miss trong request đầu tiên)
- Agent con 2-5: 48.500 token với giá 10% (cache hit) + 200 token với giá đầy đủ mỗi agent
- Chi phí hiệu quả cho agent con 2-5: ~4.850 + 200 = ~5.050 token tương đương mỗi agent

Khoản tiết kiệm tăng lên theo kích thước context và số lượng agent con. Đối với một phiên warm có 100K token lịch sử sinh ra 8 fork song song, khoản tiết kiệm cache có thể vượt quá 90% những gì các input token sẽ tiêu tốn mà không có chia sẻ.

Đây là lý do tại sao mọi quyết định thiết kế trong hệ thống fork -- truyền qua thay vì tính toán lại, passthrough tool chính xác, kết quả placeholder, thậm chí giữ tool Agent trong pool của agent con mặc dù nó bị cấm -- đều tối ưu hóa cho một điều: tiền tố giống nhau byte-chính-xác. Mỗi quyết định đánh đổi một chút tao nhã hay an toàn để đổi lấy mức giảm chi phí API có thể đo lường được.

---

## Những Căng Thẳng Thiết Kế

Hệ thống fork thực hiện các đánh đổi rõ ràng đáng để hiểu:

**Cô lập vs. hiệu quả cache.** Fork child kế thừa mọi thứ, bao gồm lịch sử hội thoại có thể không liên quan đến tác vụ của chúng. Một agent con viết lại các test không cần 15 message nơi agent cha thảo luận về thiết kế database schema. Nhưng việc bao gồm các message đó là điều làm cho tiền tố giống hệt nhau. Việc loại bỏ lịch sử không liên quan sẽ tiết kiệm không gian cửa sổ context với cái giá là phá vỡ cache. Cược thiết kế là khoản tiết kiệm cache vượt trội hơn chi phí context thừa.

**An toàn vs. hiệu quả cache.** Tool Agent ở lại trong pool tool của fork child ngay cả khi agent con không được sử dụng nó. Việc xóa nó sẽ an toàn hơn (agent con thậm chí không thể cố gắng fork), nhưng sẽ thay đổi serialization mảng tool. Thẻ boilerplate và các biện pháp bảo vệ fork đệ quy là các biện pháp kiểm soát bù trừ -- ngăn chặn runtime thay vì loại bỏ tĩnh.

**Đơn giản vs. hiệu quả cache.** Các kết quả tool placeholder là một lời nói dối. Agent con thấy `'Fork started -- processing in background'` cho mọi khối tool_use trong thông điệp assistant của agent cha, bất kể những lời gọi tool đó thực sự làm gì. Điều này không sao vì chỉ thị của agent con cho nó biết phải làm gì -- nó không cần kết quả tool chính xác từ lượt dispatch của agent cha. Nhưng nó có nghĩa là lịch sử hội thoại của agent con về mặt kỹ thuật là không nhất quán. Placeholder được chọn vì tính ngắn gọn và đồng nhất, không phải độ chính xác.

Mỗi đánh đổi này phản ánh cùng một ưu tiên: khi bạn trả tiền theo từng token cho các API call ở quy mô lớn, các tiền tố giống nhau byte-chính-xác đáng để bóp méo kiến trúc xung quanh.

---

## Áp Dụng: Thiết Kế Cho Hiệu Quả Prompt Cache

Mẫu fork agent có thể tổng quát hóa ra ngoài Claude Code. Bất kỳ hệ thống nào dispatch nhiều lời gọi LLM song song từ cùng một context đều có thể hưởng lợi từ việc xây dựng request có nhận thức về cache. Các nguyên tắc:

**1. Truyền qua prompt đã render, không tính toán lại.** Nếu system prompt của bạn bao gồm bất kỳ nội dung động nào -- feature flag, timestamp, user preference, A/B test variant -- hãy nắm lấy kết quả đã render và truyền nó cho các agent con theo giá trị. Việc tính toán lại có nguy cơ phân kỳ.

**2. Đóng băng mảng tool.** Nếu các agent con của bạn cần các tool set khác nhau, bạn đang từ bỏ chia sẻ cache trên khối tool. Hãy xem xét việc giữ nguyên toàn bộ tool set và sử dụng các biện pháp bảo vệ runtime (như boilerplate fork's "không sử dụng Agent") thay vì loại bỏ tại compile-time.

**3. Tối đa hóa tiền tố chung, tối thiểu hóa hậu tố riêng của từng agent con.** Cấu trúc mảng message của bạn sao cho mọi thứ chung đến trước và nội dung riêng của từng agent con được nối vào cuối. Việc xen kẽ nội dung chung và nội dung riêng sẽ phân mảnh ranh giới cache.

**4. Sử dụng placeholder hằng số cho nội dung biến thiên.** Khi cấu trúc message yêu cầu phản hồi cho các lời gọi tool trước đó, hãy sử dụng các chuỗi placeholder giống hệt nhau trên tất cả agent con thay vì kết quả thực tế (phân kỳ).

**5. Đo điểm hòa vốn.** Chia sẻ cache có chi phí phụ: cửa sổ context lớn hơn cho mỗi agent con (chúng mang theo lịch sử không liên quan), các biện pháp bảo vệ runtime thay vì an toàn tĩnh, độ phức tạp kiến trúc. Hãy tính toán xem mẫu song song của bạn (bao nhiêu agent con, tiền tố chung lớn đến đâu) có thực sự tiết kiệm tiền sau khi tính đến các token context thừa hay không.

Hệ thống fork agent, về cơ bản, là một công cụ khai thác prompt cache. Nó trả lời một câu hỏi mà mọi người xây dựng hệ thống multi-agent cuối cùng đều phải đối mặt: khi cache cho bạn giảm giá 90% trên các tiền tố lặp lại, bạn sẽ cấu trúc lại kiến trúc của mình đến mức nào để nhận được khoản giảm giá đó? Câu trả lời của Claude Code là: rất nhiều.
