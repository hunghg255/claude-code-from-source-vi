# Chương 8: Khởi Tạo Tác Nhân Con (Sub-Agent)

## Sự Nhân Bội Của Trí Tuệ

Một agent đơn lẻ đã rất mạnh mẽ. Nó có thể đọc file, chỉnh sửa code, chạy test, tìm kiếm web, và lý luận về kết quả. Nhưng có một giới hạn cứng cho những gì một agent có thể làm trong một cuộc hội thoại: cửa sổ ngữ cảnh (context window) dần đầy, tác vụ phân nhánh theo những hướng đòi hỏi các năng lực khác nhau, và bản chất tuần tự của việc thực thi tool trở thành nút thắt cổ chai. Giải pháp không phải là một model lớn hơn. Mà là nhiều agent hơn.

Hệ thống tác nhân con (sub-agent) của Claude Code cho phép model yêu cầu trợ giúp. Khi parent agent gặp một tác vụ có thể hưởng lợi từ việc ủy thác — một cuộc tìm kiếm codebase không nên làm ô nhiễm cuộc hội thoại chính, một lượt xác minh đòi hỏi tư duy đối nghịch (adversarial), một tập hợp các chỉnh sửa độc lập có thể chạy song song — nó gọi tool `Agent`. Lời gọi đó sinh ra một child: một agent hoàn toàn độc lập với vòng lặp hội thoại riêng, bộ tool riêng, ranh giới quyền riêng, và abort controller riêng. Child thực hiện công việc của mình và trả về kết quả. Parent không bao giờ thấy quá trình suy luận nội bộ của child, chỉ thấy đầu ra cuối cùng.

Đây không phải là tính năng tiện ích. Đây là nền tảng kiến trúc cho mọi thứ, từ tìm kiếm file song song đến các cấu trúc phân cấp điều phối viên (coordinator) - công nhân (worker) đến các nhóm swarm đa agent. Và tất cả đều đi qua hai file: `AgentTool.tsx`, định nghĩa giao diện hướng về model, và `runAgent.ts`, triển khai vòng đời (lifecycle).

Thách thức thiết kế là đáng kể. Một sub-agent cần đủ ngữ cảnh để thực hiện công việc nhưng không nhiều đến mức lãng phí token vào thông tin không liên quan. Nó cần ranh giới quyền đủ nghiêm ngặt để đảm bảo an toàn nhưng đủ linh hoạt để có ích. Nó cần quản lý lifecycle để dọn sạch mọi tài nguyên nó đã chạm vào mà không yêu cầu người gọi phải nhớ phải dọn dẹp gì. Và tất cả điều này phải hoạt động cho một phổ các loại agent — từ một agent Haiku chỉ đọc, rẻ và nhanh đến một agent Opus được cung cấp năng lực đầy đủ, chạy test đối nghịch trong nền.

Chương này truy vết con đường từ lúc model nói "Tôi cần trợ giúp" đến một child agent hoàn toàn hoạt động. Chúng ta sẽ xem xét định nghĩa tool mà model nhìn thấy, vòng đời mười lăm bước tạo ra môi trường thực thi, sáu loại agent tích hợp sẵn và mỗi loại tối ưu hóa điều gì, hệ thống frontmatter cho phép người dùng định nghĩa agent tùy chỉnh, và các nguyên tắc thiết kế xuất hiện từ tất cả những điều đó.

Ghi chú về thuật ngữ: trong suốt chương này, "parent" đề cập đến agent gọi tool `Agent`, và "child" đề cập đến agent được sinh ra. Parent thường (nhưng không luôn luôn) là top-level REPL agent. Trong chế độ điều phối viên (coordinator mode), coordinator sinh ra các worker, là các child. Trong các kịch bản lồng nhau, một child tự nó có thể sinh ra grandchildren — cùng một lifecycle áp dụng đệ quy.

Tầng điều phối trải rộng khoảng 40 file trong `tools/AgentTool/`, `tasks/`, `coordinator/`, `tools/SendMessageTool/`, và `utils/swarm/`. Chương này tập trung vào cơ chế spawn — định nghĩa AgentTool và vòng đời runAgent. Chương tiếp theo đề cập đến runtime: theo dõi tiến trình, thu hồi kết quả, và các mẫu điều phối đa agent.

---

## Định Nghĩa AgentTool

`AgentTool` được đăng ký dưới tên `"Agent"` với bí danh kế thừa `"Task"` để tương thích ngược với các transcript, quy tắc quyền, và cấu hình hook cũ. Nó được xây dựng bằng factory `buildTool()` chuẩn, nhưng schema của nó động hơn bất kỳ tool nào khác trong hệ thống.

### Schema Đầu Vào

Schema đầu vào được xây dựng lazily thông qua `lazySchema()` — một mẫu chúng ta đã thấy trong Chương 6 để trì hoãn việc biên dịch zod cho đến lần sử dụng đầu tiên. Có hai tầng: một schema cơ sở và một schema đầy đủ bổ thêm các tham số đa agent và cách ly (isolation).

Các trường cơ sở luôn có mặt:

| Trường | Kiểu | Bắt buộc | Mục đích |
|--------|------|----------|---------|
| `description` | `string` | Có | Tóm tắt ngắn 3-5 từ về tác vụ |
| `prompt` | `string` | Có | Mô tả tác vụ đầy đủ cho agent |
| `subagent_type` | `string` | Không | Loại agent chuyên biệt nào cần dùng |
| `model` | `enum('sonnet','opus','haiku')` | Không | Ghi đè model cho agent này |
| `run_in_background` | `boolean` | Không | Khởi chạy bất đồng bộ |

Schema đầy đủ bổ thêm các tham số đa agent (khi tính năng swarm được kích hoạt) và các điều khiển cách ly:

| Trường | Kiểu | Mục đích |
|--------|------|---------|
| `name` | `string` | Làm cho agent có thể được định địa chỉ qua `SendMessage({to: name})` |
| `team_name` | `string` | Ngữ cảnh nhóm để spawn |
| `mode` | `PermissionMode` | Chế độ quyền cho teammate được spawn |
| `isolation` | `enum('worktree','remote')` | Chiến lược cách ly hệ thống file |
| `cwd` | `string` | Đường dẫn tuyệt đối ghi đè thư mục làm việc |

Các trường đa agent kích hoạt mẫu swarm được đề cập trong Chương 9: các agent có tên có thể gửi tin nhắn cho nhau qua `SendMessage({to: name})` trong khi chạy đồng thời. Các trường cách ly kích hoạt an toàn hệ thống file: cách ly worktree tạo một git worktree tạm thời để agent hoạt động trên bản sao của repository, ngăn chặn các chỉnh sửa xung đột khi nhiều agent làm việc trên cùng một codebase đồng thời.

Điều làm schema này khác thường là nó được **định hình động bởi các feature flag**:

```typescript
// Pseudocode — minh họa mẫu schema được gated bởi tính năng
inputSchema = lazySchema(() => {
  let schema = baseSchema()
  if (!featureEnabled('ASSISTANT_MODE')) schema = schema.omit({ cwd: true })
  if (backgroundDisabled || forkMode)    schema = schema.omit({ run_in_background: true })
  return schema
})
```

Khi thử nghiệm fork được kích hoạt, `run_in_background` biến mất hoàn toàn khỏi schema vì tất cả các spawn đều bị ép buộc async theo con đường đó. Khi background task bị vô hiệu hóa (qua `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`), trường cũng bị loại bỏ. Khi feature flag KAIROS tắt, `cwd` bị bỏ qua. Model không bao giờ thấy các trường nó không thể sử dụng.

Đây là một lựa chọn thiết kế tinh tế nhưng quan trọng. Schema không chỉ là xác thực — nó là hướng dẫn sử dụng của model. Mỗi trường trong schema được mô tả trong định nghĩa tool mà model đọc. Xóa các trường model không nên dùng hiệu quả hơn là thêm "không sử dụng trường này" vào prompt. Model không thể lạm dụng thứ nó không thể thấy.

### Schema Đầu Ra

Đầu ra là một union có phân biệt (discriminated union) với hai biến thể công khai:

- `{ status: 'completed', prompt, ...AgentToolResult }` — hoàn thành đồng bộ với đầu ra cuối cùng của agent
- `{ status: 'async_launched', agentId, description, prompt, outputFile }` — xác nhận khởi chạy nền

Hai biến thể nội bộ bổ sung (`TeammateSpawnedOutput` và `RemoteLaunchedOutput`) tồn tại nhưng bị loại trừ khỏi schema xuất để bật tính năng loại bỏ code chết (dead code elimination) trong các build bên ngoài. Bundler loại bỏ các biến thể này và các đường code liên quan khi các feature flag tương ứng bị vô hiệu hóa, giữ cho binary phân phối nhỏ hơn.

Biến thể `async_launched` đáng chú ý vì những gì nó bao gồm: đường dẫn `outputFile` nơi kết quả của agent sẽ được ghi khi hoàn thành. Điều này cho phép parent (hoặc bất kỳ consumer nào khác) poll hoặc watch file để lấy kết quả, cung cấp kênh giao tiếp dựa trên hệ thống file có thể tồn tại sau khi process khởi động lại.

### Prompt Động

Prompt của `AgentTool` được tạo bởi `getPrompt()` và nhạy cảm với ngữ cảnh. Nó thích nghi dựa trên các agent có sẵn (được liệt kê inline hoặc dưới dạng đính kèm để tránh làm bùng nổ prompt cache), fork có được kích hoạt hay không (thêm hướng dẫn "Khi nào nên fork"), phiên có ở chế độ coordinator không (prompt ngắn hơn vì system prompt của coordinator đã bao gồm hướng dẫn sử dụng), và cấp đăng ký. Người dùng không phải Pro nhận được ghi chú về việc khởi chạy nhiều agent đồng thời.

Danh sách agent dựa trên đính kèm đáng được nhấn mạnh. Các comment trong codebase đề cập đến "khoảng 10,2% token cache_creation của fleet" bị gây ra bởi các mô tả tool động. Chuyển danh sách agent từ mô tả tool sang một tin nhắn đính kèm giữ cho mô tả tool tĩnh, vì vậy việc kết nối một MCP server hoặc tải một plugin không làm bùng nổ prompt cache cho mọi lần gọi API tiếp theo.

Đây là một mẫu đáng ghi nhớ cho bất kỳ hệ thống nào sử dụng định nghĩa tool với nội dung động. Anthropic API cache tiền tố prompt — system prompt, định nghĩa tool, và lịch sử hội thoại — và tái sử dụng tính toán đã cache cho các yêu cầu tiếp theo chia sẻ cùng tiền tố. Nếu định nghĩa tool thay đổi giữa các lần gọi API (vì một agent được thêm hoặc một MCP server được kết nối), toàn bộ cache bị vô hiệu hóa. Chuyển nội dung biến đổi từ định nghĩa tool (là một phần của tiền tố được cache) sang tin nhắn đính kèm (được thêm vào sau phần đã cache) bảo toàn cache trong khi vẫn cung cấp thông tin cho model.

Với định nghĩa tool đã hiểu, chúng ta có thể truy vết điều gì xảy ra khi model thực sự gọi nó.

### Feature Gating (Kiểm soát Tính Năng)

Hệ thống sub-agent có feature gating phức tạp nhất trong codebase. Ít nhất mười hai feature flag và thử nghiệm GrowthBook kiểm soát agent nào có sẵn, tham số nào xuất hiện trong schema, và đường code nào được thực thi:

| Feature Gate | Điều khiển |
|-------------|----------|
| `FORK_SUBAGENT` | Đường fork agent |
| `BUILTIN_EXPLORE_PLAN_AGENTS` | Explore và Plan agents |
| `VERIFICATION_AGENT` | Verification agent |
| `KAIROS` | Ghi đè `cwd`, force-async cho assistant |
| `TRANSCRIPT_CLASSIFIER` | Phân loại handoff, ghi đè chế độ `auto` |
| `PROACTIVE` | Tích hợp module chủ động |

Mỗi gate sử dụng `feature()` từ hệ thống loại bỏ code chết của Bun (compile-time) hoặc `getFeatureValue_CACHED_MAY_BE_STALE()` từ GrowthBook (A/B testing runtime). Các gate compile-time được thay thế chuỗi trong quá trình build — khi `FORK_SUBAGENT` là `'ant'`, toàn bộ đường code fork được bao gồm; khi nó là `'external'`, nó có thể bị loại trừ hoàn toàn. Các gate GrowthBook cho phép thử nghiệm trực tiếp: thử nghiệm `tengu_amber_stoat` có thể A/B test xem việc loại bỏ Explore và Plan agents có thay đổi hành vi người dùng không, mà không cần phân phối binary mới.

### Cây Quyết Định call()

Trước khi `runAgent()` được gọi, phương thức `call()` trong `AgentTool.tsx` định tuyến yêu cầu qua một cây quyết định xác định *loại* agent nào để spawn và *cách* spawn nó:

```
1. Đây có phải spawn teammate không? (team_name + name đều được đặt)
   CÓ -> spawnTeammate() -> return teammate_spawned
   KHÔNG -> tiếp tục

2. Giải quyết loại agent hiệu dụng
   - subagent_type được cung cấp -> sử dụng nó
   - subagent_type bị bỏ qua, fork được bật -> undefined (đường fork)
   - subagent_type bị bỏ qua, fork bị tắt -> "general-purpose" (mặc định)

3. Đây có phải đường fork không? (effectiveType === undefined)
   CÓ -> Kiểm tra fork guard đệ quy -> Sử dụng định nghĩa FORK_AGENT

4. Giải quyết định nghĩa agent từ danh sách activeAgents
   - Lọc theo quy tắc từ chối quyền
   - Lọc theo allowedAgentTypes
   - Ném lỗi nếu không tìm thấy hoặc bị từ chối

5. Kiểm tra MCP server bắt buộc (chờ tối đa 30s nếu đang chờ)

6. Giải quyết chế độ cách ly (param ghi đè định nghĩa agent)
   - "remote" -> teleportToRemote() -> return remote_launched
   - "worktree" -> createAgentWorktree()
   - null -> thực thi bình thường

7. Xác định đồng bộ hay bất đồng bộ
   shouldRunAsync = run_in_background || selectedAgent.background ||
                    isCoordinator || forceAsync || isProactiveActive

8. Tập hợp pool tool worker

9. Xây dựng system prompt và prompt messages

10. Thực thi (async -> registerAsyncAgent + void lifecycle; sync -> iterate runAgent)
```

Bước 1 đến 6 là định tuyến thuần túy — chưa có agent nào được tạo. Vòng đời thực sự bắt đầu tại `runAgent()`, mà đường đồng bộ lặp trực tiếp và đường bất đồng bộ bọc trong `runAsyncAgentLifecycle()`.

Việc định tuyến được thực hiện trong `call()` thay vì `runAgent()` vì một lý do: `runAgent()` là một hàm vòng đời thuần túy không biết về teammate, agent từ xa, hay thử nghiệm fork. Nó nhận một định nghĩa agent đã giải quyết và thực thi nó. Quyết định *định nghĩa nào* cần giải quyết, *cách* cách ly agent, và *có* chạy đồng bộ hay bất đồng bộ không thuộc về tầng bên trên. Sự tách biệt này giữ cho `runAgent()` có thể test được và tái sử dụng — nó được gọi từ cả đường AgentTool bình thường và từ wrapper vòng đời bất đồng bộ khi tiếp tục một agent đã chạy nền.

Fork guard ở bước 3 cần chú ý. Fork children giữ tool `Agent` trong pool của chúng (để có định nghĩa tool giống byte với parent), nhưng fork đệ quy sẽ là thảm họa. Hai guard ngăn chặn điều này: `querySource === 'agent:builtin:fork'` (được đặt trên options ngữ cảnh của child, tồn tại sau autocompact) và `isInForkChild(messages)` (quét lịch sử hội thoại tìm tag `<fork-boilerplate>` như phương án dự phòng). Đai và quai — guard chính nhanh và đáng tin cậy; phương án dự phòng bắt các trường hợp cạnh khi querySource không được truyền qua.

---

## Vòng Đời runAgent

`runAgent()` trong `runAgent.ts` là một async generator điều khiển toàn bộ vòng đời của một sub-agent. Nó yield các đối tượng `Message` khi agent làm việc. Mọi sub-agent — fork, tích hợp sẵn, tùy chỉnh, coordinator worker — đều đi qua hàm đơn này. Hàm dài khoảng 400 dòng, và mọi dòng đều tồn tại vì một lý do.

Chữ ký hàm tiết lộ độ phức tạp của vấn đề:

```typescript
export async function* runAgent({
  agentDefinition,       // Loại agent nào
  promptMessages,        // Phải nói gì với nó
  toolUseContext,        // Ngữ cảnh thực thi của parent
  canUseTool,           // Callback quyền
  isAsync,              // Nền hay chặn?
  canShowPermissionPrompts,
  forkContextMessages,  // Lịch sử của parent (chỉ fork)
  querySource,          // Theo dõi nguồn gốc
  override,             // Ghi đè system prompt, abort controller, agent ID
  model,                // Ghi đè model từ người gọi
  maxTurns,             // Giới hạn lượt
  availableTools,       // Pool tool đã tập hợp sẵn
  allowedTools,         // Giới hạn quyền
  onCacheSafeParams,    // Callback cho tóm tắt nền
  useExactTools,        // Đường fork: sử dụng tool chính xác của parent
  worktreePath,         // Thư mục cách ly
  description,          // Mô tả tác vụ dễ đọc
  // ...
}: { ... }): AsyncGenerator<Message, void>
```

Mười bảy tham số. Mỗi tham số đại diện cho một chiều biến thể mà vòng đời phải xử lý. Đây không phải over-engineering — đây là hệ quả tự nhiên của một hàm đơn phục vụ fork agent, agent tích hợp sẵn, agent tùy chỉnh, agent đồng bộ, agent bất đồng bộ, agent cách ly worktree, và coordinator worker. Phương án thay thế sẽ là bảy hàm vòng đời khác nhau với logic trùng lặp, điều đó còn tệ hơn.

Đối tượng `override` đặc biệt quan trọng — đây là lối thoát cho fork agent và agent được tiếp tục cần inject các giá trị được tính toán trước (system prompt, abort controller, agent ID) vào vòng đời mà không cần tính toán lại.

Đây là mười lăm bước.

### Bước 1: Giải Quyết Model

```typescript
const resolvedAgentModel = getAgentModel(
  agentDefinition.model,                    // Ưu tiên được khai báo của agent
  toolUseContext.options.mainLoopModel,      // Model của parent
  model,                                    // Ghi đè của người gọi (từ đầu vào)
  permissionMode,                           // Chế độ quyền hiện tại
)
```

Chuỗi giải quyết là: **ghi đè người gọi > định nghĩa agent > model parent > mặc định**. Hàm `getAgentModel()` xử lý các giá trị đặc biệt như `'inherit'` (sử dụng bất cứ thứ gì parent dùng) và các ghi đè được gate bởi GrowthBook cho các loại agent cụ thể. Ví dụ, Explore agent mặc định là Haiku cho người dùng bên ngoài — model rẻ nhất và nhanh nhất, phù hợp cho một chuyên gia tìm kiếm chỉ đọc chạy 34 triệu lần mỗi tuần.

Tại sao thứ tự này quan trọng: người gọi (parent model) có thể ghi đè ưu tiên của định nghĩa agent bằng cách truyền tham số `model` trong lời gọi tool. Điều này cho phép parent nâng cấp một agent thường rẻ lên model có năng lực hơn cho một tìm kiếm đặc biệt phức tạp, hoặc hạ cấp một agent đắt khi tác vụ đơn giản. Nhưng model của định nghĩa agent là mặc định, không phải của parent — một Haiku Explore agent không nên vô tình kế thừa model Opus của parent chỉ vì không ai chỉ định khác.

Hiểu chuỗi giải quyết model quan trọng vì nó xác lập một nguyên tắc thiết kế tái xuất hiện trong suốt vòng đời: **các ghi đè tường minh thắng khai báo, khai báo thắng kế thừa, kế thừa thắng mặc định.** Cùng nguyên tắc này chi phối chế độ quyền, abort controller, và system prompt. Tính nhất quán làm cho hệ thống dự đoán được — một khi bạn hiểu một chuỗi giải quyết, bạn hiểu tất cả.

### Bước 2: Tạo Agent ID

```typescript
const agentId = override?.agentId ? override.agentId : createAgentId()
```

Agent ID tuân theo mẫu `agent-<hex>` trong đó phần hex được lấy từ `crypto.randomUUID()`. Kiểu được gắn nhãn `AgentId` ngăn chặn nhầm lẫn chuỗi vô tình ở cấp kiểu. Đường override tồn tại cho các agent được tiếp tục cần giữ ID gốc của chúng để liên tục transcript.

### Bước 3: Chuẩn Bị Ngữ Cảnh

Fork agent và agent mới phân kỳ ở đây:

```typescript
const contextMessages: Message[] = forkContextMessages
  ? filterIncompleteToolCalls(forkContextMessages)
  : []
const initialMessages: Message[] = [...contextMessages, ...promptMessages]

const agentReadFileState = forkContextMessages !== undefined
  ? cloneFileStateCache(toolUseContext.readFileState)
  : createFileStateCacheWithSizeLimit(READ_FILE_STATE_CACHE_SIZE)
```

Đối với fork agent, toàn bộ lịch sử hội thoại của parent được sao chép vào `contextMessages`. Nhưng có một bộ lọc quan trọng: `filterIncompleteToolCalls()` loại bỏ bất kỳ khối `tool_use` nào thiếu các khối `tool_result` tương ứng. Nếu không có bộ lọc này, API sẽ từ chối hội thoại bị sai định dạng. Điều này xảy ra khi parent đang giữa chừng thực thi tool tại thời điểm fork — tool_use đã được phát ra nhưng kết quả chưa đến.

Cache trạng thái file tuân theo cùng mẫu fork-or-fresh. Fork children nhận bản sao của cache của parent (chúng đã "biết" file nào đã được đọc). Agent mới bắt đầu trống. Bản sao là shallow copy — các chuỗi nội dung file được chia sẻ qua tham chiếu, không nhân bản. Điều này quan trọng cho bộ nhớ: một fork child với cache 50 file không nhân bản 50 nội dung file, nó nhân bản 50 con trỏ. Hành vi LRU eviction độc lập — mỗi cache evict dựa trên mẫu truy cập của chính nó.

### Bước 4: Loại Bỏ CLAUDE.md

Các agent chỉ đọc như Explore và Plan có `omitClaudeMd: true` trong định nghĩa của chúng:

```typescript
const shouldOmitClaudeMd =
  agentDefinition.omitClaudeMd &&
  !override?.userContext &&
  getFeatureValue_CACHED_MAY_BE_STALE('tengu_slim_subagent_claudemd', true)
const { claudeMd: _omittedClaudeMd, ...userContextNoClaudeMd } = baseUserContext
const resolvedUserContext = shouldOmitClaudeMd
  ? userContextNoClaudeMd
  : baseUserContext
```

Các file CLAUDE.md chứa hướng dẫn dành riêng cho dự án về commit message, quy ước PR, quy tắc lint, và tiêu chuẩn coding. Một agent tìm kiếm chỉ đọc không cần bất kỳ điều nào trong số này — nó không thể commit, không thể tạo PR, không thể chỉnh sửa file. Parent agent có đủ ngữ cảnh và sẽ diễn giải kết quả tìm kiếm. Bỏ CLAUDE.md ở đây tiết kiệm hàng tỷ token mỗi tuần trên toàn fleet — một giảm chi phí tổng hợp biện hộ cho độ phức tạp thêm của việc inject ngữ cảnh có điều kiện.

Tương tự, Explore và Plan agent có `gitStatus` bị loại bỏ khỏi ngữ cảnh hệ thống. Snapshot git status được chụp khi bắt đầu phiên có thể lên đến 40KB và được gắn nhãn rõ ràng là stale. Nếu các agent này cần thông tin git, chúng có thể tự chạy `git status` và nhận dữ liệu mới.

Đây không phải là tối ưu hóa sớm. Ở 34 triệu lần Explore spawn mỗi tuần, mỗi token không cần thiết tích lũy thành chi phí đo lường được. Kill-switch (`tengu_slim_subagent_claudemd`) mặc định là true nhưng có thể lật qua GrowthBook nếu việc loại bỏ gây hồi quy.

### Bước 5: Cách Ly Quyền

Đây là bước phức tạp nhất. Mỗi agent nhận một wrapper `getAppState()` tùy chỉnh phủ lên cấu hình quyền của nó lên trạng thái của parent:

```typescript
const agentGetAppState = () => {
  const state = toolUseContext.getAppState()
  let toolPermissionContext = state.toolPermissionContext

  // Ghi đè mode trừ khi parent ở bypassPermissions, acceptEdits, hoặc auto
  if (agentPermissionMode && canOverride) {
    toolPermissionContext = {
      ...toolPermissionContext,
      mode: agentPermissionMode,
    }
  }

  // Tự động từ chối prompt cho agent không thể hiện UI
  const shouldAvoidPrompts =
    canShowPermissionPrompts !== undefined
      ? !canShowPermissionPrompts
      : agentPermissionMode === 'bubble'
        ? false
        : isAsync
  if (shouldAvoidPrompts) {
    toolPermissionContext = {
      ...toolPermissionContext,
      shouldAvoidPermissionPrompts: true,
    }
  }

  // Giới hạn quy tắc cho phép tool
  if (allowedTools !== undefined) {
    toolPermissionContext = {
      ...toolPermissionContext,
      alwaysAllowRules: {
        cliArg: state.toolPermissionContext.alwaysAllowRules.cliArg,
        session: [...allowedTools],
      },
    }
  }

  return { ...state, toolPermissionContext, effortValue }
}
```

Có bốn mối quan tâm riêng biệt được xếp lớp cùng nhau:

**Cascade chế độ quyền.** Nếu parent ở chế độ `bypassPermissions`, `acceptEdits`, hoặc `auto`, chế độ của parent luôn thắng — định nghĩa agent không thể làm yếu nó. Nếu không, `permissionMode` của định nghĩa agent được áp dụng. Điều này ngăn một agent tùy chỉnh hạ cấp bảo mật khi người dùng đã đặt chế độ cho phép tường minh cho phiên.

**Tránh prompt.** Agent nền không thể hiển thị dialog quyền — không có terminal được đính kèm. Vì vậy `shouldAvoidPermissionPrompts` được đặt thành `true`, khiến hệ thống quyền tự động từ chối thay vì chặn. Ngoại lệ là chế độ `bubble`: các agent này hiển thị prompt lên terminal của parent, vì vậy chúng luôn có thể hiển thị prompt bất kể trạng thái đồng bộ/bất đồng bộ.

**Thứ tự kiểm tra tự động.** Agent nền *có thể* hiển thị prompt (chế độ bubble) đặt `awaitAutomatedChecksBeforeDialog`. Điều này có nghĩa là classifier và permission hook chạy trước; người dùng chỉ bị ngắt nếu giải quyết tự động thất bại. Đối với công việc nền, chờ thêm một giây để classifier chạy là ổn — người dùng không nên bị ngắt quá mức.

**Giới hạn quyền tool.** Khi `allowedTools` được cung cấp, nó thay thế hoàn toàn các quy tắc cho phép cấp phiên. Điều này ngăn chặn các phê duyệt của parent rò rỉ qua các agent có phạm vi. Nhưng các quyền cấp SDK (từ flag CLI `--allowedTools`) được bảo toàn — những quyền đó đại diện cho chính sách bảo mật tường minh của ứng dụng embedding và nên áp dụng ở mọi nơi.

### Bước 6: Giải Quyết Tool

```typescript
const resolvedTools = useExactTools
  ? availableTools
  : resolveAgentTools(agentDefinition, availableTools, isAsync).resolvedTools
```

Fork agent sử dụng `useExactTools: true`, truyền mảng tool của parent qua không thay đổi. Đây không chỉ là tiện ích — đây là tối ưu hóa cache. Các định nghĩa tool khác nhau serialize khác nhau (các chế độ quyền khác nhau tạo ra metadata tool khác nhau), và bất kỳ sự phân kỳ nào trong khối tool đều phá vỡ prompt cache. Fork children cần tiền tố giống byte.

Đối với agent bình thường, `resolveAgentTools()` áp dụng bộ lọc theo tầng:
- `tools: ['*']` nghĩa là tất cả tool; `tools: ['Read', 'Bash']` nghĩa là chỉ những tool đó
- `disallowedTools: ['Agent', 'FileEdit']` xóa những tool đó khỏi pool
- Agent tích hợp sẵn và tùy chỉnh có tập từ chối mặc định khác nhau
- Agent bất đồng bộ được lọc qua `ASYNC_AGENT_ALLOWED_TOOLS`

Kết quả là mỗi loại agent chỉ thấy đúng những tool nó nên có. Explore agent không thể gọi FileEdit. Verification agent không thể gọi Agent (không spawn đệ quy từ verifier). Agent tùy chỉnh có danh sách từ chối mặc định hạn chế hơn agent tích hợp sẵn.

### Bước 7: System Prompt

```typescript
const agentSystemPrompt = override?.systemPrompt
  ? override.systemPrompt
  : asSystemPrompt(
      await getAgentSystemPrompt(
        agentDefinition, toolUseContext,
        resolvedAgentModel, additionalWorkingDirectories, resolvedTools
      )
    )
```

Fork agent nhận system prompt đã được render sẵn của parent qua `override.systemPrompt`. Điều này được truyền từ `toolUseContext.renderedSystemPrompt` — các byte chính xác mà parent đã dùng trong lần gọi API cuối cùng. Tính toán lại system prompt qua `getSystemPrompt()` có thể phân kỳ. Các tính năng GrowthBook có thể đã chuyển từ cold sang warm giữa lời gọi của parent và của child. Một byte khác biệt trong system prompt phá vỡ toàn bộ tiền tố prompt cache.

Đối với agent bình thường, `getAgentSystemPrompt()` gọi hàm `getSystemPrompt()` của định nghĩa agent, sau đó tăng cường với chi tiết môi trường — đường dẫn tuyệt đối, hướng dẫn emoji (Claude có xu hướng dùng emoji quá mức trong một số ngữ cảnh), và hướng dẫn cụ thể theo model.

### Bước 8: Cách Ly Abort Controller

```typescript
const agentAbortController = override?.abortController
  ? override.abortController
  : isAsync
    ? new AbortController()
    : toolUseContext.abortController
```

Ba dòng, ba hành vi:

- **Override**: Dùng khi tiếp tục agent đã chạy nền hoặc cho quản lý vòng đời đặc biệt. Được ưu tiên.
- **Agent bất đồng bộ nhận controller mới, không được liên kết.** Khi người dùng nhấn Escape, abort controller của parent được kích hoạt. Agent bất đồng bộ nên tồn tại — chúng là công việc nền mà người dùng đã chọn ủy thác. Controller độc lập của chúng có nghĩa là chúng tiếp tục chạy.
- **Agent đồng bộ chia sẻ controller của parent.** Escape giết cả hai. Child đang chặn parent; nếu người dùng muốn dừng, họ muốn dừng tất cả.

Đây là một trong những quyết định có vẻ hiển nhiên nhìn lại nhưng sẽ thảm khốc nếu sai. Một agent bất đồng bộ bị abort khi parent abort sẽ mất toàn bộ công việc của nó mỗi khi người dùng nhấn Escape để đặt câu hỏi tiếp theo. Một agent đồng bộ bỏ qua abort của parent sẽ khiến người dùng nhìn chằm chằm vào terminal bị đóng băng.

### Bước 9: Đăng Ký Hook

```typescript
if (agentDefinition.hooks && hooksAllowedForThisAgent) {
  registerFrontmatterHooks(
    rootSetAppState, agentId, agentDefinition.hooks,
    `agent '${agentDefinition.agentType}'`, true
  )
}
```

Định nghĩa agent có thể khai báo hook riêng của chúng (PreToolUse, PostToolUse, v.v.) trong frontmatter. Các hook này được giới hạn trong vòng đời của agent qua `agentId` — chúng chỉ kích hoạt cho các lời gọi tool của agent này, và chúng được tự động dọn sạch trong khối `finally` khi agent kết thúc.

Flag `isAgent: true` (tham số `true` cuối cùng) chuyển đổi `Stop` hook thành `SubagentStop` hook. Sub-agent kích hoạt `SubagentStop`, không phải `Stop`, vì vậy việc chuyển đổi đảm bảo hook kích hoạt vào đúng sự kiện.

Bảo mật quan trọng ở đây. Khi `strictPluginOnlyCustomization` được kích hoạt cho hook, chỉ hook của agent plugin, tích hợp sẵn, và policy-settings mới được đăng ký. Agent do người dùng kiểm soát (từ `.claude/agents/`) có hook của chúng bị bỏ qua lặng lẽ. Điều này ngăn một định nghĩa agent độc hại hoặc cấu hình sai inject hook bỏ qua các kiểm soát bảo mật.

### Bước 10: Tải Trước Skill

```typescript
const skillsToPreload = agentDefinition.skills ?? []
if (skillsToPreload.length > 0) {
  const allSkills = await getSkillToolCommands(getProjectRoot())
  // giải quyết tên, tải nội dung, thêm vào đầu initialMessages
}
```

Định nghĩa agent có thể chỉ định `skills: ["my-skill"]` trong frontmatter của chúng. Việc giải quyết thử ba chiến lược: khớp chính xác, tiền tố với tên plugin của agent (ví dụ: `"my-skill"` trở thành `"plugin:my-skill"`), và khớp hậu tố với `":skillName"` cho các skill có namespace plugin. Giải quyết ba chiến lược đảm bảo rằng tham chiếu skill hoạt động bất kể tác giả agent dùng tên đầy đủ, tên ngắn, hay tên tương đối của plugin.

Skill được tải trở thành các tin nhắn user được thêm vào đầu hội thoại của agent. Điều này có nghĩa là agent "đọc" hướng dẫn skill của nó trước khi thấy prompt tác vụ — cơ chế tương tự được dùng cho slash command trong REPL chính, được tái sử dụng cho việc inject skill tự động. Nội dung skill được tải đồng thời qua `Promise.all()` để giảm thiểu độ trễ khởi động khi nhiều skill được chỉ định.

### Bước 11: Khởi Tạo MCP

```typescript
const { clients: mergedMcpClients, tools: agentMcpTools, cleanup: mcpCleanup } =
  await initializeAgentMcpServers(agentDefinition, toolUseContext.options.mcpClients)
```

Agent có thể định nghĩa MCP server riêng trong frontmatter, cộng thêm vào các client của parent. Hai hình thức được hỗ trợ:

- **Tham chiếu theo tên**: `"slack"` tra cứu một cấu hình MCP hiện có và nhận một client được chia sẻ, memoized
- **Định nghĩa inline**: `{ "my-server": { command: "...", args: [...] } }` tạo một client mới được dọn sạch khi agent kết thúc

Chỉ các client được tạo mới (inline) mới được dọn sạch. Client chia sẻ được memoized ở cấp parent và tồn tại sau vòng đời của agent. Sự phân biệt này ngăn một agent vô tình tháo gỡ kết nối MCP mà các agent khác hoặc parent vẫn đang sử dụng.

Khởi tạo MCP xảy ra *sau* đăng ký hook và tải trước skill nhưng *trước* khi tạo ngữ cảnh. Thứ tự này quan trọng: các tool MCP phải được merge vào pool tool trước khi `createSubagentContext()` chụp ảnh các tool vào options của agent. Sắp xếp lại các bước này có nghĩa là agent không có tool MCP hoặc có chúng nhưng chúng không có trong pool tool của nó.

### Bước 12: Tạo Ngữ Cảnh

```typescript
const agentToolUseContext = createSubagentContext(toolUseContext, {
  options: agentOptions,
  agentId,
  agentType: agentDefinition.agentType,
  messages: initialMessages,
  readFileState: agentReadFileState,
  abortController: agentAbortController,
  getAppState: agentGetAppState,
  shareSetAppState: !isAsync,
  shareSetResponseLength: true,
  criticalSystemReminder_EXPERIMENTAL:
    agentDefinition.criticalSystemReminder_EXPERIMENTAL,
  contentReplacementState,
})
```

`createSubagentContext()` trong `utils/forkedAgent.ts` tập hợp `ToolUseContext` mới. Các quyết định cách ly chính:

- **Agent đồng bộ chia sẻ `setAppState`** với parent. Các thay đổi trạng thái (như phê duyệt quyền) được nhìn thấy ngay lập tức bởi cả hai. Người dùng thấy một trạng thái nhất quán.
- **Agent bất đồng bộ được cách ly `setAppState`**. Bản sao của parent là no-op cho các ghi của child. Nhưng `setAppStateForTasks` tiếp cận store gốc — child vẫn có thể cập nhật trạng thái task (tiến trình, hoàn thành) mà UI quan sát.
- **Cả hai chia sẻ `setResponseLength`** để theo dõi metrics phản hồi.
- **Fork agent kế thừa `thinkingConfig`** cho các yêu cầu API giống byte. Agent bình thường nhận `{ type: 'disabled' }` — thinking (token suy luận mở rộng) bị vô hiệu hóa để kiểm soát chi phí đầu ra. Parent trả tiền cho thinking; children thực thi.

Hàm `createSubagentContext()` đáng xem xét về những gì nó *cách ly* so với những gì nó *chia sẻ*. Ranh giới cách ly không phải tất cả hoặc không gì — nó là một tập hợp được lựa chọn cẩn thận của các kênh chia sẻ và cách ly:

| Mối quan tâm | Agent đồng bộ | Agent bất đồng bộ |
|---------|-----------|-------------|
| `setAppState` | Chia sẻ (parent thấy thay đổi) | Cách ly (bản sao của parent là no-op) |
| `setAppStateForTasks` | Chia sẻ | Chia sẻ (trạng thái task phải đến root) |
| `setResponseLength` | Chia sẻ | Chia sẻ (metrics cần góc nhìn toàn cục) |
| `readFileState` | Cache riêng | Cache riêng |
| `abortController` | Của parent | Độc lập |
| `thinkingConfig` | Fork: kế thừa / Bình thường: vô hiệu | Fork: kế thừa / Bình thường: vô hiệu |
| `messages` | Mảng riêng | Mảng riêng |

Sự bất đối xứng giữa `setAppState` (cách ly cho async) và `setAppStateForTasks` (luôn chia sẻ) là một quyết định thiết kế then chốt. Một agent bất đồng bộ không thể đẩy thay đổi trạng thái vào store reactive của parent — điều đó sẽ khiến UI của parent nhảy đột ngột. Nhưng agent vẫn phải có khả năng cập nhật task registry toàn cục, vì đó là cách parent biết agent nền đã hoàn thành. Kênh phân tách giải quyết cả hai yêu cầu.

### Bước 13: Callback Cache-Safe Params

```typescript
if (onCacheSafeParams) {
  onCacheSafeParams({
    systemPrompt: agentSystemPrompt,
    userContext: resolvedUserContext,
    systemContext: resolvedSystemContext,
    toolUseContext: agentToolUseContext,
    forkContextMessages: initialMessages,
  })
}
```

Callback này được dùng bởi tóm tắt nền. Khi một agent bất đồng bộ đang chạy, dịch vụ tóm tắt có thể fork hội thoại của agent — sử dụng các params chính xác này để xây dựng tiền tố giống byte với agent đang dùng — và tạo các tóm tắt tiến trình định kỳ mà không làm xáo trộn hội thoại chính. Các params là "cache-safe" vì chúng tạo ra cùng tiền tố yêu cầu API mà agent đang sử dụng, tối đa hóa cache hit.

### Bước 14: Vòng Lặp Query

```typescript
try {
  for await (const message of query({
    messages: initialMessages,
    systemPrompt: agentSystemPrompt,
    userContext: resolvedUserContext,
    systemContext: resolvedSystemContext,
    canUseTool,
    toolUseContext: agentToolUseContext,
    querySource,
    maxTurns: maxTurns ?? agentDefinition.maxTurns,
  })) {
    // Chuyển tiếp bắt đầu yêu cầu API cho metrics
    // Yield tin nhắn đính kèm
    // Ghi vào transcript sidechain
    // Yield tin nhắn có thể ghi cho người gọi
  }
}
```

Cùng hàm `query()` từ Chương 3 điều khiển hội thoại của sub-agent. Các tin nhắn của sub-agent được yield trả lại cho người gọi — `AgentTool.call()` cho agent đồng bộ (lặp generator inline) hoặc `runAsyncAgentLifecycle()` cho agent bất đồng bộ (tiêu thụ generator trong ngữ cảnh async tách biệt).

Mỗi tin nhắn được yield được ghi vào transcript sidechain qua `recordSidechainTranscript()` — một file JSONL append-only trên mỗi agent. Điều này kích hoạt resume: nếu phiên bị gián đoạn, agent có thể được tái tạo từ transcript của nó. Việc ghi là `O(1)` trên mỗi tin nhắn, chỉ thêm tin nhắn mới với tham chiếu đến UUID trước đó để liên tục chuỗi.

### Bước 15: Dọn Dẹp

Khối `finally` chạy khi hoàn thành bình thường, abort, hoặc lỗi. Đây là chuỗi dọn dẹp toàn diện nhất trong codebase:

```typescript
finally {
  await mcpCleanup()                              // Tháo gỡ MCP server dành riêng cho agent
  clearSessionHooks(rootSetAppState, agentId)      // Xóa hook có phạm vi agent
  cleanupAgentTracking(agentId)                    // Trạng thái theo dõi prompt cache
  agentToolUseContext.readFileState.clear()         // Giải phóng bộ nhớ cache trạng thái file
  initialMessages.length = 0                        // Giải phóng ngữ cảnh fork (gợi ý GC)
  unregisterPerfettoAgent(agentId)                 // Phân cấp trace Perfetto
  clearAgentTranscriptSubdir(agentId)              // Ánh xạ thư mục con transcript
  rootSetAppState(prev => {                        // Xóa các mục todo của agent
    const { [agentId]: _removed, ...todos } = prev.todos
    return { ...prev, todos }
  })
  killShellTasksForAgent(agentId, ...)             // Giết các bash process mồ côi
}
```

Mọi hệ thống con mà agent đã chạm vào trong suốt vòng đời của nó đều được dọn sạch. Kết nối MCP, hook, theo dõi cache, trạng thái file, tracing perfetto, mục todo, và các shell process mồ côi. Bình luận về "whale session" spawn hàng trăm agent rất đáng chú ý — nếu không có dọn dẹp này, mỗi agent sẽ để lại rò rỉ nhỏ tích lũy thành áp lực bộ nhớ đo lường được trong các phiên dài.

Dòng `initialMessages.length = 0` là gợi ý GC thủ công. Đối với fork agent, `initialMessages` chứa toàn bộ lịch sử hội thoại của parent. Đặt độ dài về không giải phóng các tham chiếu đó để garbage collector có thể lấy lại bộ nhớ. Trong một phiên với ngữ cảnh 200K token sinh ra năm fork child, đó là một megabyte đối tượng tin nhắn nhân bản trên mỗi child.

Có một bài học ở đây về quản lý tài nguyên trong các hệ thống agent chạy dài. Mỗi bước dọn dẹp giải quyết một loại rò rỉ khác nhau: kết nối MCP (file descriptor), hook (bộ nhớ trong app state store), cache trạng thái file (nội dung file in-memory), đăng ký Perfetto (metadata tracing), mục todo (key trạng thái reactive), và shell process (process cấp OS). Một agent tương tác với nhiều hệ thống con trong vòng đời của nó, và mỗi hệ thống con phải được thông báo khi agent hoàn thành. Khối `finally` là nơi duy nhất tất cả các thông báo này xảy ra, và giao thức generator đảm bảo nó chạy. Đây là lý do kiến trúc dựa trên generator không chỉ là tiện ích — đây là yêu cầu về tính đúng đắn.

### Chuỗi Generator

Trước khi xem xét các loại agent tích hợp sẵn, đáng dừng lại để thấy mẫu cấu trúc làm cho tất cả điều này hoạt động. Toàn bộ hệ thống sub-agent được xây dựng trên async generator. Chuỗi chảy:

```mermaid
graph TD
    subgraph Đường Đồng Bộ
        S1[AgentTool.call] -->|lặp inline| S2[runAgent generator]
        S2 -->|yield* query| S3[Vòng lặp query child]
        S3 -->|tin nhắn| S2
        S2 -->|kết quả cuối| S1
        S1 -->|tool_result| S4[Vòng lặp query parent]
    end

    subgraph Đường Bất Đồng Bộ
        A1[AgentTool.call] -->|tách biệt| A2[runAsyncAgentLifecycle]
        A2 -->|bọc| A3[runAgent generator]
        A3 -->|yield* query| A4[Vòng lặp query child]
        A1 -->|return ngay| A5[Parent tiếp tục]
        A4 -->|hoàn thành| A6[Thông báo task]
        A6 -->|inject| A5
    end

    subgraph Đường Fork
        F1[AgentTool.call] -->|tách biệt, ép async| F2[runAsyncAgentLifecycle]
        F2 -->|bọc| F3[runAgent generator]
        F3 -->|yield* query với\ntiền tố giống byte| F4[Vòng lặp query child]
        F1 -->|return ngay| F5[Parent tiếp tục]
        F4 -->|hoàn thành| F6[Thông báo task]
    end
```

Kiến trúc dựa trên generator này kích hoạt bốn khả năng quan trọng:

**Streaming.** Tin nhắn chảy qua hệ thống tăng dần. Parent (hoặc wrapper vòng đời async) có thể quan sát mỗi tin nhắn khi nó được tạo ra — cập nhật chỉ báo tiến trình, chuyển tiếp metrics, ghi transcript — mà không cần buffer toàn bộ hội thoại.

**Hủy bỏ.** Return async iterator kích hoạt khối `finally` trong `runAgent()`. Dọn dẹp mười lăm bước chạy bất kể agent hoàn thành bình thường, bị người dùng abort, hay ném lỗi. Giao thức async generator của JavaScript đảm bảo điều này.

**Chạy nền.** Một agent đồng bộ đang mất quá nhiều thời gian có thể được chạy nền giữa chừng thực thi. Iterator được chuyển từ foreground (nơi `AgentTool.call()` đang lặp nó) sang ngữ cảnh async (nơi `runAsyncAgentLifecycle()` tiếp quản). Agent không khởi động lại — nó tiếp tục từ nơi nó dừng.

**Theo dõi tiến trình.** Mỗi tin nhắn được yield là một điểm quan sát. Wrapper vòng đời async sử dụng các điểm quan sát này để cập nhật máy trạng thái task, tính phần trăm tiến trình, và tạo thông báo khi agent hoàn thành.

---

## Các Loại Agent Tích Hợp Sẵn

Agent tích hợp sẵn được đăng ký qua `getBuiltInAgents()` trong `builtInAgents.ts`. Registry là động — agent nào có sẵn phụ thuộc vào feature flag, thử nghiệm GrowthBook, và loại entrypoint của phiên. Sáu agent tích hợp sẵn được phân phối cùng hệ thống, mỗi loại được tối ưu hóa cho một loại công việc cụ thể.

### General-Purpose (Đa Năng)

Agent mặc định khi `subagent_type` bị bỏ qua và fork không được kích hoạt. Toàn quyền truy cập tool, không bỏ qua CLAUDE.md, model được xác định bởi `getDefaultSubagentModel()`. System prompt của nó định vị nó là worker hướng hoàn thành: "Hoàn thành tác vụ đầy đủ — đừng gold-plate, nhưng cũng đừng bỏ dở." Nó bao gồm hướng dẫn về chiến lược tìm kiếm (rộng trước, rồi thu hẹp) và kỷ luật tạo file (không bao giờ tạo file trừ khi tác vụ yêu cầu).

Đây là con ngựa kéo. Khi model không biết mình cần loại agent nào, nó nhận được một agent đa năng có thể làm mọi thứ parent có thể làm, trừ spawn sub-agent của chính nó. Hạn chế "trừ spawn" này quan trọng: nếu không có nó, một general-purpose child có thể spawn children của chính nó, và children đó có thể spawn children của chúng, tạo ra fan-out theo cấp số nhân đốt cháy ngân sách API trong vài giây. Tool `Agent` nằm trong danh sách từ chối mặc định là có lý do.

### Explore (Tìm Kiếm)

Một chuyên gia tìm kiếm chỉ đọc. Sử dụng Haiku (model rẻ nhất, nhanh nhất). Bỏ qua CLAUDE.md và git status. Có `FileEdit`, `FileWrite`, `NotebookEdit`, và `Agent` bị xóa khỏi pool tool của nó, được thực thi ở cả cấp tooling và qua phần `=== CRITICAL: READ-ONLY MODE ===` trong system prompt của nó.

Explore agent được tối ưu hóa tích cực nhất trong số các agent tích hợp sẵn vì nó được spawn thường xuyên nhất — 34 triệu lần mỗi tuần trên toàn fleet. Nó được đánh dấu là agent một lần (`ONE_SHOT_BUILTIN_AGENT_TYPES`), có nghĩa là agentId, hướng dẫn SendMessage, và trailer sử dụng bị bỏ qua khỏi prompt của nó, tiết kiệm khoảng 135 ký tự mỗi lần gọi. Ở 34 triệu lần gọi, 135 ký tự đó cộng lại thành khoảng 4,6 tỷ ký tự mỗi tuần token prompt được tiết kiệm.

Tính khả dụng được gate bởi feature flag `BUILTIN_EXPLORE_PLAN_AGENTS` VÀ thử nghiệm GrowthBook `tengu_amber_stoat`, A/B test tác động của việc xóa các agent chuyên biệt này.

### Plan (Lập Kế Hoạch)

Một agent kiến trúc sư phần mềm. Cùng bộ tool chỉ đọc như Explore nhưng sử dụng `'inherit'` cho model (cùng năng lực với parent). System prompt của nó hướng dẫn qua quy trình bốn bước có cấu trúc: Hiểu Yêu Cầu, Khám Phá Kỹ Lưỡng, Thiết Kế Giải Pháp, Chi Tiết Kế Hoạch. Nó phải kết thúc với danh sách "File Quan Trọng Để Triển Khai".

Plan agent kế thừa model của parent vì kiến trúc đòi hỏi cùng khả năng suy luận như triển khai. Bạn không muốn một model cấp Haiku đưa ra quyết định thiết kế mà một model cấp Opus sẽ phải thực thi. Sự không khớp model sẽ tạo ra các kế hoạch mà agent thực thi không thể theo — hoặc tệ hơn, các kế hoạch có vẻ hợp lý nhưng sai tinh tế theo những cách chỉ một model có năng lực hơn mới phát hiện được.

Cùng cổng tính khả dụng như Explore (`BUILTIN_EXPLORE_PLAN_AGENTS` + `tengu_amber_stoat`).

### Verification (Xác Minh)

Tester đối nghịch. Tool chỉ đọc, model `'inherit'`, luôn chạy ở nền (`background: true`), hiển thị màu đỏ trong terminal. System prompt của nó là đầy đủ nhất trong bất kỳ agent tích hợp sẵn nào ở khoảng 130 dòng.

Điều làm Verification agent thú vị là lập trình chống né tránh của nó. Prompt liệt kê rõ ràng những lý do model có thể đưa ra và hướng dẫn nó "nhận ra chúng và làm ngược lại." Mỗi kiểm tra phải bao gồm khối "Command run" với đầu ra terminal thực sự — không hand-waving, không "cái này nên hoạt động." Agent phải bao gồm ít nhất một probe đối nghịch (đồng thời, ranh giới, idempotency, dọn dẹp mồ côi). Và trước khi báo cáo lỗi, nó phải kiểm tra xem hành vi có phải cố ý hoặc được xử lý ở nơi khác không.

Trường `criticalSystemReminder_EXPERIMENTAL` inject nhắc nhở sau mỗi kết quả tool, củng cố rằng đây chỉ là xác minh. Đây là lan can chống lại model trôi từ "xác minh" sang "sửa" — một xu hướng sẽ phá hoại toàn bộ mục đích của lượt xác minh độc lập. Các language model có xu hướng mạnh mẽ muốn hữu ích, và "hữu ích" trong hầu hết ngữ cảnh có nghĩa là "sửa vấn đề." Toàn bộ mệnh đề giá trị của Verification agent phụ thuộc vào việc chống lại xu hướng đó.

Flag `background: true` có nghĩa là Verification agent luôn chạy bất đồng bộ. Parent không chờ kết quả xác minh — nó tiếp tục làm việc trong khi verifier probe ở nền. Khi verifier kết thúc, thông báo xuất hiện với kết quả. Điều này phản chiếu cách code review của con người hoạt động: developer không ngừng coding trong khi reviewer đọc PR của họ.

Tính khả dụng được gate bởi feature flag `VERIFICATION_AGENT` VÀ thử nghiệm GrowthBook `tengu_hive_evidence`.

### Claude Code Guide (Hướng Dẫn)

Một agent tìm kiếm tài liệu cho các câu hỏi về bản thân Claude Code, Claude Agent SDK, và Claude API. Sử dụng Haiku, chạy với chế độ quyền `dontAsk` (không cần prompt người dùng — chỉ đọc tài liệu), và có hai URL tài liệu được hardcoded.

`getSystemPrompt()` của nó là duy nhất vì nó nhận `toolUseContext` và động thêm ngữ cảnh về skill tùy chỉnh của dự án, agent tùy chỉnh, MCP server được cấu hình, lệnh plugin, và cài đặt người dùng. Điều này cho phép nó trả lời "làm thế nào để cấu hình X?" bằng cách biết những gì đã được cấu hình.

Bị loại trừ khi entrypoint là SDK (TypeScript, Python, hoặc CLI), vì người dùng SDK không hỏi Claude Code cách sử dụng Claude Code. Họ đang xây dựng công cụ của riêng họ trên đỉnh nó.

Guide agent là một case study thú vị trong thiết kế agent vì nó là agent tích hợp sẵn duy nhất có system prompt động theo cách phụ thuộc vào dự án của người dùng. Nó cần biết những gì được cấu hình để trả lời "làm thế nào để cấu hình X?" một cách hiệu quả. Điều này làm hàm `getSystemPrompt()` của nó phức tạp hơn các agent khác, nhưng sự đánh đổi là xứng đáng — một agent tài liệu không biết người dùng đã thiết lập gì đưa ra câu trả lời kém hơn so với agent biết điều đó.

### Statusline Setup (Cấu Hình Thanh Trạng Thái)

Một agent chuyên biệt để cấu hình status line của terminal. Sử dụng Sonnet, hiển thị màu cam, giới hạn chỉ với tool `Read` và `Edit`. Biết cách chuyển đổi PS1 escape sequence của shell sang lệnh shell, ghi vào `~/.claude/settings.json`, và xử lý định dạng đầu vào JSON của lệnh `statusLine`.

Đây là agent tích hợp sẵn có phạm vi hẹp nhất — nó tồn tại vì cấu hình status line là một domain tự chứa với các quy tắc định dạng cụ thể sẽ làm lộn xộn ngữ cảnh của agent đa năng. Luôn có sẵn, không có feature gate.

Statusline Setup agent minh họa một nguyên tắc quan trọng: **đôi khi một agent chuyên biệt tốt hơn agent đa năng với nhiều ngữ cảnh hơn.** Một agent đa năng được cung cấp tài liệu status line làm ngữ cảnh có thể cấu hình nó đúng. Nhưng nó cũng sẽ đắt hơn (model lớn hơn), chậm hơn (nhiều ngữ cảnh hơn để xử lý), và dễ bị nhầm lẫn hơn bởi sự tương tác giữa cú pháp status line và tác vụ đang thực hiện. Một agent Sonnet chuyên dụng với tool Read và Edit và system prompt tập trung làm công việc nhanh hơn, rẻ hơn, và đáng tin cậy hơn.

### Worker Agent (Chế Độ Coordinator)

Không có trong thư mục `built-in/` nhưng được tải động khi chế độ coordinator được kích hoạt:

```typescript
if (isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)) {
  const { getCoordinatorAgents } = require('../../coordinator/workerAgent.js')
  return getCoordinatorAgents()
}
```

Worker agent thay thế tất cả agent tích hợp sẵn chuẩn trong chế độ coordinator. Nó có một loại `"worker"` và toàn quyền truy cập tool. Sự đơn giản hóa này là có chủ ý — khi một coordinator đang điều phối các worker, coordinator quyết định mỗi worker làm gì. Worker không cần sự chuyên biệt của Explore hay Plan; nó cần sự linh hoạt để làm bất cứ điều gì coordinator giao.

---

## Fork Agent

Fork agent — nơi child kế thừa toàn bộ lịch sử hội thoại, system prompt, và mảng tool của parent để khai thác prompt cache — là chủ đề của Chương 9. Đường fork được kích hoạt khi model bỏ qua `subagent_type` từ lời gọi tool Agent và thử nghiệm fork được kích hoạt. Mọi quyết định thiết kế trong hệ thống fork đều bắt nguồn từ một mục tiêu duy nhất: tiền tố yêu cầu API giống byte trên các child song song, cho phép giảm giá 90% cache trên ngữ cảnh chia sẻ.

---

## Định Nghĩa Agent Từ Frontmatter

Người dùng và plugin có thể định nghĩa agent tùy chỉnh bằng cách đặt file markdown vào `.claude/agents/`. Schema frontmatter hỗ trợ toàn bộ phạm vi cấu hình agent:

```yaml
---
description: "Khi nào sử dụng agent này"
tools:
  - Read
  - Bash
  - Grep
disallowedTools:
  - FileWrite
model: haiku
permissionMode: dontAsk
maxTurns: 50
skills:
  - my-custom-skill
mcpServers:
  - slack
  - my-inline-server:
      command: node
      args: ["./server.js"]
hooks:
  PreToolUse:
    - command: "echo validating"
      event: PreToolUse
color: blue
background: false
isolation: worktree
effort: high
---

# Agent Tùy Chỉnh Của Tôi

Bạn là một agent chuyên biệt dành cho...
```

Phần body markdown trở thành system prompt của agent. Các trường frontmatter ánh xạ trực tiếp vào giao diện `AgentDefinition` mà `runAgent()` tiêu thụ. Pipeline tải trong `loadAgentsDir.ts` xác thực frontmatter với `AgentJsonSchema`, giải quyết nguồn (người dùng, plugin, hoặc policy), và đăng ký agent vào danh sách agent có sẵn.

Bốn nguồn định nghĩa agent tồn tại, theo thứ tự ưu tiên:

1. **Agent tích hợp sẵn** — được hardcoded trong TypeScript, luôn có sẵn (tùy thuộc vào feature gate)
2. **Agent người dùng** — file markdown trong `.claude/agents/`
3. **Agent plugin** — được tải qua `loadPluginAgents()`
4. **Agent policy** — được tải qua cài đặt policy tổ chức

Khi model gọi `Agent` với `subagent_type`, hệ thống giải quyết tên với danh sách kết hợp này, lọc theo quy tắc quyền (quy tắc từ chối cho `Agent(AgentName)`) và theo `allowedAgentTypes` từ tool spec. Nếu loại agent được yêu cầu không được tìm thấy hoặc bị từ chối, lời gọi tool thất bại với lỗi.

Thiết kế này có nghĩa là các tổ chức có thể phân phối agent tùy chỉnh qua plugin (agent review code, agent kiểm tra bảo mật, agent deployment) và chúng xuất hiện liền mạch bên cạnh các agent tích hợp sẵn. Model thấy chúng trong cùng danh sách, với cùng giao diện, và ủy thác cho chúng theo cùng cách.

Sức mạnh của agent được định nghĩa bởi frontmatter là chúng không cần TypeScript. Một team lead muốn agent "PR review" viết một file markdown với frontmatter đúng, thả nó vào `.claude/agents/`, và nó xuất hiện trong danh sách agent của mỗi thành viên nhóm vào phiên tiếp theo của họ. System prompt là body markdown. Các hạn chế tool, ưu tiên model, và chế độ quyền được khai báo trong YAML. Vòng đời `runAgent()` xử lý mọi thứ khác — cùng mười lăm bước, cùng dọn dẹp, cùng đảm bảo cách ly.

Điều này cũng có nghĩa là định nghĩa agent được version control cùng với codebase. Một repository có thể phân phối các agent được điều chỉnh cho kiến trúc, quy ước, và tooling của nó. Các agent phát triển cùng với code. Khi nhóm áp dụng framework test mới, system prompt của verification agent được cập nhật trong cùng commit bổ thêm dependency framework.

Có một điều quan trọng về bảo mật cần xem xét: ranh giới tin tưởng. Agent người dùng (từ `.claude/agents/`) do người dùng kiểm soát — hook, MCP server, và cấu hình tool của chúng tuân theo các hạn chế `strictPluginOnlyCustomization` khi các policy đó được kích hoạt. Agent plugin và policy agent được quản trị viên tin tưởng và bỏ qua các hạn chế này. Agent tích hợp sẵn là một phần của binary Claude Code. Hệ thống theo dõi chính xác `source` của mỗi định nghĩa agent để các policy bảo mật có thể phân biệt giữa "người dùng đã viết cái này" và "tổ chức đã phê duyệt cái này."

Trường `source` không chỉ là metadata — nó gate hành vi thực sự. Khi một policy plugin-only đang hoạt động cho MCP, frontmatter agent người dùng khai báo MCP server bị bỏ qua lặng lẽ (các kết nối MCP không được thiết lập). Khi policy plugin-only đang hoạt động cho hook, frontmatter hook của agent người dùng không được đăng ký. Agent vẫn chạy — nó chỉ chạy mà không có các phần mở rộng không được tin tưởng. Đây là nguyên tắc giảm cấp duyên dáng: agent vẫn hữu ích ngay cả khi các khả năng đầy đủ của nó bị hạn chế bởi policy.

---

## Áp Dụng Điều Này: Thiết Kế Các Loại Agent

Các agent tích hợp sẵn minh họa một ngôn ngữ mẫu cho thiết kế agent. Nếu bạn đang xây dựng một hệ thống spawn sub-agent — dù sử dụng AgentTool của Claude Code trực tiếp hay thiết kế kiến trúc đa agent của riêng bạn — không gian thiết kế chia thành năm chiều.

### Chiều 1: Nó Có Thể Thấy Gì?

Sự kết hợp của `omitClaudeMd`, loại bỏ git status, và tải trước skill kiểm soát nhận thức của agent. Agent chỉ đọc thấy ít hơn (chúng không cần quy ước dự án). Agent chuyên biệt thấy nhiều hơn (skill được tải trước inject kiến thức domain).

Hiểu biết then chốt là ngữ cảnh không miễn phí. Mỗi token trong system prompt, user context, hoặc lịch sử hội thoại đều tốn tiền và chiếm working memory. Claude Code loại bỏ CLAUDE.md khỏi Explore agent không phải vì những hướng dẫn đó có hại, mà vì chúng không liên quan — và sự không liên quan ở 34 triệu lần spawn mỗi tuần trở thành một mục trong hóa đơn cơ sở hạ tầng. Khi thiết kế các loại agent của riêng bạn, hỏi: "Agent này cần biết gì để thực hiện công việc của nó?" và loại bỏ mọi thứ khác.

### Chiều 2: Nó Có Thể Làm Gì?

Các trường `tools` và `disallowedTools` đặt ranh giới cứng. Verification agent không thể chỉnh sửa file. Explore agent không thể ghi bất cứ thứ gì. General-Purpose agent có thể làm mọi thứ trừ spawn sub-agent của chính nó.

Hạn chế tool phục vụ hai mục đích: **an toàn** (Verification agent không thể vô tình "sửa" những gì nó tìm thấy, bảo toàn tính độc lập của nó) và **tập trung** (một agent với ít tool hơn dành ít thời gian hơn để quyết định tool nào cần dùng). Mẫu kết hợp hạn chế cấp tool với hướng dẫn system prompt (của Explore: `=== CRITICAL: READ-ONLY MODE ===`) là bảo vệ theo chiều sâu — các tool thực thi ranh giới về mặt cơ học, và prompt giải thích *tại sao* ranh giới tồn tại để model không lãng phí lượt cố gắng lách qua nó.

### Chiều 3: Nó Tương Tác Với Người Dùng Như Thế Nào?

Các cài đặt `permissionMode` và `canShowPermissionPrompts` xác định liệu agent có hỏi xin phép, tự động từ chối, hay hiển thị prompt lên terminal của parent. Agent nền không thể ngắt người dùng phải hoặc làm việc trong các ranh giới đã được phê duyệt sẵn hoặc bubble.

Cài đặt `awaitAutomatedChecksBeforeDialog` là một sắc thái đáng hiểu. Agent nền *có thể* hiển thị prompt (chế độ bubble) chờ classifier và permission hook chạy trước khi ngắt người dùng. Điều này có nghĩa là người dùng chỉ bị ngắt cho các quyền thực sự mơ hồ — không phải những thứ hệ thống tự động có thể đã giải quyết. Trong một hệ thống đa agent nơi năm agent nền đang chạy đồng thời, đây là sự khác biệt giữa một giao diện có thể dùng được và một cơn mưa permission-prompt.

### Chiều 4: Nó Liên Quan Đến Parent Như Thế Nào?

Agent đồng bộ chặn parent và chia sẻ trạng thái của nó. Agent bất đồng bộ chạy độc lập với abort controller của chính nó. Fork agent kế thừa ngữ cảnh hội thoại đầy đủ. Lựa chọn định hình cả trải nghiệm người dùng (parent có chờ không?) và hành vi hệ thống (Escape có giết child không?).

Quyết định abort controller ở Bước 8 kết tinh điều này: agent đồng bộ chia sẻ controller của parent (Escape giết cả hai), agent bất đồng bộ có controller riêng (Escape để chúng tiếp tục chạy). Fork agent đi xa hơn — chúng kế thừa system prompt, mảng tool, và lịch sử tin nhắn của parent để tối đa hóa chia sẻ prompt cache. Mỗi loại quan hệ có một trường hợp sử dụng rõ ràng: đồng bộ cho ủy thác tuần tự ("làm cái này rồi tôi sẽ tiếp tục"), bất đồng bộ cho công việc song song ("làm cái này trong khi tôi làm thứ khác"), và fork cho ủy thác nhiều ngữ cảnh ("bạn biết mọi thứ tôi biết, bây giờ hãy xử lý phần này").

### Chiều 5: Nó Tốn Kém Bao Nhiêu?

Lựa chọn model, thinking config, và kích thước ngữ cảnh đều góp phần vào chi phí. Haiku cho công việc chỉ đọc rẻ. Sonnet cho tác vụ vừa phải. Kế thừa từ parent cho tác vụ đòi hỏi khả năng suy luận của parent. Thinking bị vô hiệu hóa cho agent không phải fork để kiểm soát chi phí token đầu ra — parent trả tiền cho suy luận; children thực thi.

Chiều kinh tế thường là suy nghĩ sau trong thiết kế hệ thống đa agent, nhưng nó trung tâm trong kiến trúc của Claude Code. Một Explore agent dùng Opus thay vì Haiku sẽ hoạt động tốt cho bất kỳ lời gọi riêng lẻ nào. Nhưng ở 34 triệu lần gọi mỗi tuần, lựa chọn model là một yếu tố nhân chi phí. Tối ưu hóa một lần tiết kiệm 135 ký tự mỗi lần gọi Explore chuyển thành 4,6 tỷ ký tự mỗi tuần token prompt được tiết kiệm. Đây không phải là tối ưu hóa vi mô — chúng là sự khác biệt giữa một sản phẩm khả thi và một sản phẩm không thể mua được.

### Vòng Đời Hợp Nhất

Vòng đời `runAgent()` triển khai tất cả năm chiều thông qua mười lăm bước của nó, lắp ráp một môi trường thực thi được phạm vi hóa độc đáo cho mỗi loại agent từ cùng một tập hợp các building block. Kết quả là một hệ thống trong đó spawn một sub-agent không phải "chạy một bản sao khác của parent." Đó là việc tạo ra một ngữ cảnh thực thi được phạm vi hóa chính xác, được kiểm soát tài nguyên, cách ly — được điều chỉnh cho công việc đang thực hiện, và được dọn sạch hoàn toàn khi công việc hoàn thành.

Sự thanh lịch kiến trúc nằm ở tính đồng nhất. Dù agent là một agent tìm kiếm chỉ đọc được cung cấp bởi Haiku hay một fork child được cung cấp bởi Opus với toàn quyền truy cập tool và quyền bubble, nó đi qua cùng mười lăm bước. Các bước không phân nhánh dựa trên loại agent — chúng tham số hóa. Giải quyết model chọn đúng model. Chuẩn bị ngữ cảnh chọn đúng trạng thái file. Cách ly quyền chọn đúng chế độ. Loại agent không được mã hóa trong control flow; nó được mã hóa trong cấu hình. Và đó là điều làm cho hệ thống có thể mở rộng: thêm một loại agent mới có nghĩa là viết một định nghĩa, không phải sửa đổi vòng đời.

### Tóm Tắt Không Gian Thiết Kế

Sáu agent tích hợp sẵn bao phủ một phổ:

| Agent | Model | Tool | Ngữ cảnh | Đồng bộ/Bất đồng bộ | Mục đích |
|-------|-------|-------|---------|------------|---------|
| General-Purpose | Mặc định | Tất cả | Đầy đủ | Cả hai | Ủy thác đa năng |
| Explore | Haiku | Chỉ đọc | Đã cắt bớt | Đồng bộ | Tìm kiếm nhanh, rẻ |
| Plan | Kế thừa | Chỉ đọc | Đã cắt bớt | Đồng bộ | Thiết kế kiến trúc |
| Verification | Kế thừa | Chỉ đọc | Đầy đủ | Luôn bất đồng bộ | Test đối nghịch |
| Guide | Haiku | Đọc + Web | Động | Đồng bộ | Tra cứu tài liệu |
| Statusline | Sonnet | Đọc + Chỉnh sửa | Tối thiểu | Đồng bộ | Tác vụ cấu hình |

Không có hai agent nào đưa ra cùng lựa chọn trên tất cả năm chiều. Mỗi loại được tối ưu hóa cho trường hợp sử dụng cụ thể của nó. Và vòng đời `runAgent()` xử lý tất cả chúng thông qua cùng mười lăm bước, được tham số hóa bởi định nghĩa agent. Đây là sức mạnh của kiến trúc: vòng đời là một máy toàn năng, và các định nghĩa agent là các chương trình chạy trên nó.

Chương tiếp theo xem xét fork agent chuyên sâu — cơ chế khai thác prompt cache làm cho ủy thác song song về mặt kinh tế khả thi. Chương 10 sau đó đề cập đến tầng điều phối: cách agent bất đồng bộ báo cáo tiến trình thông qua máy trạng thái task, cách parent thu hồi kết quả, và cách mẫu coordinator điều phối hàng chục agent làm việc hướng đến một mục tiêu duy nhất. Nếu chương này nói về *tạo ra* agent, Chương 9 nói về việc làm cho chúng rẻ, và Chương 10 nói về *quản lý* chúng.
