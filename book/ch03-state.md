# Chương 3: State — Kiến trúc Hai Tầng

Chương 2 truy vết pipeline bootstrap từ khi process bắt đầu đến lần render đầu tiên. Cuối cùng, hệ thống có một môi trường được cấu hình đầy đủ. Nhưng được cấu hình với *gì*? Session ID ở đâu? Model hiện tại? Lịch sử tin nhắn? Bộ theo dõi chi phí? Chế độ quyền hạn? State ở đâu, và tại sao nó ở đó?

Mọi ứng dụng chạy lâu dài cuối cùng đều đối mặt với câu hỏi này. Đối với một công cụ CLI đơn giản, câu trả lời là tầm thường — vài biến trong `main()`. Nhưng Claude Code không phải là một công cụ CLI đơn giản. Nó là một ứng dụng React được render qua Ink, với vòng đời process kéo dài nhiều giờ, một hệ thống plugin tải tại các thời điểm tùy ý, một tầng API phải xây dựng prompt từ ngữ cảnh được cache, một bộ theo dõi chi phí tồn tại qua các lần khởi động lại process, và hàng chục module cơ sở hạ tầng cần đọc và ghi dữ liệu chia sẻ mà không import lẫn nhau.

Cách tiếp cận ngây thơ — một global store duy nhất — thất bại ngay lập tức. Nếu bộ theo dõi chi phí cập nhật cùng một store điều khiển React re-render, mỗi lời gọi API sẽ kích hoạt toàn bộ điều phối cây component. Các module cơ sở hạ tầng (bootstrap, xây dựng ngữ cảnh, theo dõi chi phí, telemetry) không thể import React. Chúng chạy trước khi React mount. Chúng chạy sau khi React unmount. Chúng chạy trong các ngữ cảnh nơi không có cây component nào tồn tại. Đặt mọi thứ vào một store biết về React sẽ tạo ra các phụ thuộc vòng tròn trên toàn bộ đồ thị import.

Claude Code giải quyết điều này với kiến trúc hai tầng: một singleton process có thể thay đổi cho state cơ sở hạ tầng, và một reactive store tối giản cho state UI. Chương này giải thích cả hai tầng, hệ thống side effect kết nối chúng, và các subsystem hỗ trợ phụ thuộc vào nền tảng này. Mọi chương tiếp theo đều giả định bạn hiểu state ở đâu và tại sao nó ở đó.

---

## 3.1 Bootstrap State — Singleton Process

### Tại sao lại là Mutable Singleton

Module state bootstrap (`bootstrap/state.ts`) là một đối tượng có thể thay đổi duy nhất được tạo một lần khi process bắt đầu:

```typescript
const STATE: State = getInitialState()
```

Chú thích phía trên dòng này có nội dung: `VÀ ĐẶC BIỆT LÀ Ở ĐÂY`. Hai dòng phía trên định nghĩa kiểu: `ĐỪNG THÊM NHIỀU STATE VÀO ĐÂY — HÃY CÂN NHẮC VỀ STATE TOÀN CỤC`. Những chú thích này mang giọng điệu của các kỹ sư đã học được cái giá của một đối tượng toàn cục không được quản lý theo cách khó khăn.

Một mutable singleton là lựa chọn đúng đắn ở đây vì ba lý do. Thứ nhất, state bootstrap phải có sẵn trước khi bất kỳ framework nào khởi tạo — trước khi React mount, trước khi store được tạo, trước khi các plugin tải. Khởi tạo phạm vi module là cơ chế duy nhất đảm bảo tính sẵn sàng tại thời điểm import. Thứ hai, dữ liệu vốn có phạm vi process: session ID, bộ đếm telemetry, bộ tích lũy chi phí, đường dẫn được cache. Không có "state trước đó" có ý nghĩa để diff, không có subscriber cần thông báo, không có lịch sử hoàn tác. Thứ ba, module phải là một lá trong đồ thị phụ thuộc import. Nếu nó import React, hoặc store, hoặc bất kỳ module service nào, nó sẽ tạo ra các chu kỳ phá vỡ trình tự bootstrap được mô tả trong Chương 2. Bằng cách không phụ thuộc vào gì ngoài các kiểu utility và `node:crypto`, nó vẫn có thể import từ bất cứ đâu.

### ~80 Trường

Kiểu `State` chứa khoảng 80 trường. Một mẫu lấy ra tiết lộ chiều rộng:

**Danh tính và đường dẫn** — `originalCwd`, `projectRoot`, `cwd`, `sessionId`, `parentSessionId`. `originalCwd` được giải quyết qua `realpathSync` và chuẩn hóa NFC khi bắt đầu process. Nó không bao giờ thay đổi.

**Chi phí và số liệu** — `totalCostUSD`, `totalAPIDuration`, `totalLinesAdded`, `totalLinesRemoved`. Chúng tích lũy đơn điệu qua phiên và được lưu vào đĩa khi thoát.

**Telemetry** — `meter`, `sessionCounter`, `costCounter`, `tokenCounter`. Các handle OpenTelemetry, tất cả đều nullable (null cho đến khi telemetry khởi tạo).

**Cấu hình model** — `mainLoopModelOverride`, `initialMainLoopModel`. Override được đặt khi người dùng thay đổi model giữa phiên.

**Cờ phiên** — `isInteractive`, `kairosActive`, `sessionTrustAccepted`, `hasExitedPlanMode`. Các boolean kiểm soát hành vi trong thời gian phiên.

**Tối ưu hóa cache** — `promptCache1hAllowlist`, `promptCache1hEligible`, `systemPromptSectionCache`, `cachedClaudeMdContent`. Chúng tồn tại để ngăn chặn tính toán dư thừa và vỡ prompt cache.

### Pattern Getter/Setter

Đối tượng `STATE` không bao giờ được xuất. Tất cả truy cập đi qua khoảng 100 hàm getter và setter riêng lẻ:

```typescript
// Pseudocode — minh họa pattern
export function getProjectRoot(): string {
  return STATE.projectRoot
}

export function setProjectRoot(dir: string): void {
  STATE.projectRoot = dir.normalize('NFC')  // Chuẩn hóa NFC trên mọi path setter
}
```

Pattern này thực thi encapsulation, chuẩn hóa NFC trên mọi path setter (ngăn chặn sự không khớp Unicode trên macOS), thu hẹp kiểu, và cô lập bootstrap. Sự đánh đổi là sự dài dòng — một trăm hàm cho tám mươi trường. Nhưng trong một codebase nơi một mutation đi lạc có thể phá vỡ cache prompt 50.000 token, tính rõ ràng thắng.

### Pattern Signal

Bootstrap không thể import listener (nó là lá DAG), vì vậy nó dùng một primitive pub/sub tối giản được gọi là `createSignal`. Signal `sessionSwitched` có đúng một consumer: `concurrentSessions.ts`, giữ các file PID đồng bộ. Signal được hiển thị là `onSessionSwitch = sessionSwitched.subscribe`, cho phép các caller tự đăng ký mà bootstrap không cần biết họ là ai.

### Năm Sticky Latch

Các trường tinh tế nhất trong state bootstrap là năm boolean latch tuân theo cùng một pattern: một khi một tính năng được kích hoạt lần đầu tiên trong một phiên, một cờ tương ứng ở lại `true` cho phần còn lại của phiên. Tất cả chúng đều tồn tại vì một lý do: bảo tồn prompt cache.

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant L as Latch
    participant C as Cache

    Note over L: Ban đầu: null (chưa đánh giá)
    U->>L: Kích hoạt chế độ auto (lần đầu)
    L->>L: Đặt thành true (đã chốt)
    L->>C: Header beta được thêm vào cache key
    Note over C: Cache ấm lên với header

    U->>L: Hủy kích hoạt chế độ auto
    L->>L: Vẫn true (đã chốt!)
    L->>C: Header vẫn còn
    Note over C: Cache được bảo tồn

    U->>L: Kích hoạt lại chế độ auto
    L->>L: Vẫn true
    Note over C: Không có cache bust ở bất kỳ lần bật/tắt nào
```

API của Claude hỗ trợ prompt caching phía server. Khi các request liên tiếp chia sẻ cùng một tiền tố system prompt, server tái sử dụng các tính toán được cache. Nhưng cache key bao gồm HTTP header và các trường request body. Nếu một beta header xuất hiện trong request N nhưng không xuất hiện trong request N+1, cache bị phá vỡ — ngay cả khi nội dung prompt giống nhau. Đối với một system prompt vượt quá 50.000 token, một cache miss rất tốn kém.

Năm latch:

| Latch | Nó Ngăn Chặn Gì |
|-------|-----------------|
| `afkModeHeaderLatched` | Bật/tắt chế độ auto qua Shift+Tab làm lật header beta AFK |
| `fastModeHeaderLatched` | Vào/thoát cooldown chế độ nhanh làm lật header chế độ nhanh |
| `cacheEditingHeaderLatched` | Thay đổi remote feature flag phá vỡ cache của mọi người dùng đang hoạt động |
| `thinkingClearLatched` | Được kích hoạt khi xác nhận cache miss (>1h nhàn rỗi). Ngăn kích hoạt lại thinking block khỏi phá vỡ cache mới được làm ấm |
| `pendingPostCompaction` | Cờ consume-once cho telemetry: phân biệt cache miss do compaction với cache miss do hết TTL |

Tất cả năm dùng kiểu ba trạng thái: `boolean | null`. Giá trị ban đầu `null` nghĩa là "chưa đánh giá." `true` nghĩa là "đã chốt bật." Chúng không bao giờ trở về `null` hoặc `false` một khi được đặt thành `true`. Đây là tính chất định nghĩa của một latch.

Pattern triển khai:

```typescript
function shouldSendBetaHeader(featureCurrentlyActive: boolean): boolean {
  const latched = getAfkModeHeaderLatched()
  if (latched === true) return true       // Đã chốt — luôn gửi
  if (featureCurrentlyActive) {
    setAfkModeHeaderLatched(true)          // Kích hoạt lần đầu — chốt nó
    return true
  }
  return false                             // Chưa bao giờ kích hoạt — không gửi
}
```

Tại sao không luôn gửi tất cả beta header? Vì header là một phần của cache key. Gửi một header không được nhận dạng tạo ra một không gian tên cache khác. Latch đảm bảo bạn chỉ vào một không gian tên cache khi bạn thực sự cần nó, sau đó ở lại đó.

---

## 3.2 AppState — Reactive Store

### Triển khai 34 Dòng

UI state store nằm trong `state/store.ts`:

Triển khai store khoảng 30 dòng: một closure trên biến `state`, kiểm tra bình đẳng `Object.is` để ngăn chặn các cập nhật giả, thông báo listener đồng bộ, và một callback `onChange` cho side effect. Skeleton trông như:

```typescript
// Pseudocode — minh họa pattern
function makeStore(initial, onTransition) {
  let current = initial
  const subs = new Set()
  return {
    read:      () => current,
    update:    (fn) => { /* Guard Object.is, sau đó thông báo */ },
    subscribe: (cb) => { subs.add(cb); return () => subs.delete(cb) },
  }
}
```

Ba mươi bốn dòng. Không middleware, không devtools, không time-travel debugging, không action type. Chỉ là một closure trên một biến có thể thay đổi, một Set listener, và một kiểm tra bình đẳng `Object.is`. Đây là Zustand không có thư viện.

Các quyết định thiết kế đáng xem xét:

**Pattern hàm updater.** Không có `setState(newValue)` — chỉ có `setState((prev) => next)`. Mọi mutation nhận state hiện tại và phải tạo ra state tiếp theo, loại bỏ các lỗi stale-state từ mutation đồng thời.

**Kiểm tra bình đẳng `Object.is`.** Nếu updater trả về cùng một tham chiếu, mutation là no-op. Không có listener nào kích hoạt. Không có side effect nào chạy. Quan trọng cho hiệu năng — các component spread-and-set mà không thay đổi giá trị không tạo ra re-render.

**`onChange` kích hoạt trước listener.** Callback `onChange` tùy chọn nhận cả state cũ và mới và kích hoạt đồng bộ trước khi bất kỳ subscriber nào được thông báo. Điều này được dùng cho side effect (Mục 3.4) phải hoàn thành trước khi UI re-render.

**Không middleware, không devtools.** Đây không phải là sự bỏ sót. Khi store của bạn cần chính xác ba thao tác (get, set, subscribe), kiểm tra bình đẳng `Object.is`, và hook `onChange` đồng bộ, 34 dòng code bạn sở hữu tốt hơn một dependency. Bạn kiểm soát ngữ nghĩa chính xác. Bạn có thể đọc toàn bộ triển khai trong ba mươi giây.

### Kiểu AppState

Kiểu `AppState` (~452 dòng) là hình dạng của mọi thứ UI cần để render. Nó được bao bởi `DeepImmutable<>` cho hầu hết các trường, với các ngoại lệ rõ ràng cho các trường chứa kiểu hàm:

```typescript
export type AppState = DeepImmutable<{
  settings: SettingsJson
  verbose: boolean
  // ... ~150 trường nữa
}> & {
  tasks: { [taskId: string]: TaskState }  // Chứa abort controller
  agentNameRegistry: Map<string, AgentId>
}
```

Kiểu giao nhau cho phép hầu hết các trường bất biến sâu trong khi miễn trừ các trường giữ hàm, Map, và mutable ref. Tính bất biến đầy đủ là mặc định, với các lối thoát phẫu thuật nơi hệ thống kiểu sẽ chiến đấu với ngữ nghĩa runtime.

### Tích hợp React

Store tích hợp với React qua `useSyncExternalStore`:

```typescript
// Pattern React chuẩn — useSyncExternalStore với selector
export function useAppState<T>(selector: (state: AppState) => T): T {
  const store = useContext(AppStoreContext)
  return useSyncExternalStore(
    store.subscribe,
    () => selector(store.getState()),
  )
}
```

Selector phải trả về một tham chiếu sub-object hiện có (không phải một đối tượng mới được xây dựng) để so sánh `Object.is` ngăn chặn re-render không cần thiết. Nếu bạn viết `useAppState(s => ({ a: s.a, b: s.b }))`, mỗi lần render tạo ra một tham chiếu đối tượng mới, và component re-render trên mỗi thay đổi state. Đây là ràng buộc tương tự mà người dùng Zustand phải đối mặt — so sánh rẻ hơn, nhưng tác giả selector phải hiểu tính đồng nhất tham chiếu.

---

## 3.3 Cách Hai Tầng Liên quan

Hai tầng giao tiếp qua các interface rõ ràng, hẹp.

```mermaid
graph TD
    RC["React Component"] -->|subscribe qua useSyncExternalStore| AS["AppState Store<br/>(reactive, snapshot bất biến)"]
    AS -->|onChange ghi vào| BS["Bootstrap STATE<br/>(singleton có thể thay đổi, không phụ thuộc)"]
    BS -->|đọc trong init| AS
    BS -->|đọc imperatively bởi| API["API Client"]
    BS -->|đọc imperatively bởi| CT["Cost Tracker"]
    BS -->|đọc imperatively bởi| CB["Context Builder"]

    style BS fill:#ffd,stroke:#333
    style AS fill:#dfd,stroke:#333
    style RC fill:#ddf,stroke:#333
```

State bootstrap chảy vào AppState trong quá trình khởi tạo: `getDefaultAppState()` đọc cài đặt từ đĩa (mà bootstrap đã giúp định vị), kiểm tra feature flag (mà bootstrap đã đánh giá), và đặt model ban đầu (mà bootstrap đã giải quyết từ CLI args và cài đặt).

AppState chảy trở lại state bootstrap qua side effect: khi người dùng thay đổi model, `onChangeAppState` gọi `setMainLoopModelOverride()` trong bootstrap. Khi cài đặt thay đổi, các cache thông tin xác thực trong bootstrap được xóa.

Nhưng hai tầng không bao giờ chia sẻ tham chiếu. Một module import state bootstrap không cần biết về React. Một component đọc AppState không cần biết về singleton process.

Một ví dụ cụ thể làm rõ luồng dữ liệu. Khi người dùng gõ `/model claude-sonnet-4`:

1. Command handler gọi `store.setState(prev => ({ ...prev, mainLoopModel: 'claude-sonnet-4' }))`
2. Kiểm tra `Object.is` của store phát hiện thay đổi
3. `onChangeAppState` kích hoạt, phát hiện model đã thay đổi, gọi `setMainLoopModelOverride()` (cập nhật bootstrap) và `updateSettingsForSource()` (lưu vào đĩa)
4. Tất cả subscriber của store kích hoạt — các React component re-render để hiển thị tên model mới
5. Lời gọi API tiếp theo đọc model từ `getMainLoopModelOverride()` trong state bootstrap

Bước 1-4 là đồng bộ. API client trong bước 5 có thể chạy vài giây sau. Nhưng nó đọc từ state bootstrap (được cập nhật trong bước 3), không phải từ AppState. Đây là sự chuyển giao hai tầng: UI store là nguồn sự thật về những gì người dùng đã chọn, nhưng state bootstrap là nguồn sự thật về những gì API client dùng.

Thuộc tính DAG — bootstrap không phụ thuộc vào gì, AppState phụ thuộc vào bootstrap để init, React phụ thuộc vào AppState — được thực thi bởi một quy tắc ESLint ngăn `bootstrap/state.ts` import các module ngoài bộ được cho phép.

---

## 3.4 Side Effect: onChangeAppState

Callback `onChange` là nơi hai tầng đồng bộ. Mỗi lời gọi `setState` kích hoạt `onChangeAppState`, nhận cả state trước và mới và quyết định những hiệu ứng bên ngoài nào cần kích hoạt.

**Đồng bộ chế độ quyền hạn** là trường hợp sử dụng chính. Trước handler tập trung này, chế độ quyền hạn được đồng bộ với phiên remote (CCR) chỉ bởi 2 trong 8+ đường mutation. Sáu đường kia — chu kỳ Shift+Tab, tùy chọn hộp thoại, lệnh slash, rewind, callback bridge — tất cả đều thay đổi AppState mà không báo cho CCR. Metadata bên ngoài bị trôi khỏi đồng bộ.

Cách sửa: ngừng rải rác thông báo qua các mutation site và thay vào đó hook diff ở một nơi. Chú thích trong source code liệt kê mọi đường mutation bị hỏng và lưu ý rằng "các callsite rải rác phía trên không cần thay đổi gì." Đây là lợi ích kiến trúc của side effect tập trung — phạm vi bao phủ là cấu trúc, không phải thủ công.

**Thay đổi model** giữ state bootstrap đồng bộ với những gì UI render. **Thay đổi cài đặt** xóa cache thông tin xác thực và áp dụng lại biến môi trường. **Bật/tắt verbose** và **chế độ xem mở rộng** được lưu vào cấu hình toàn cục.

Pattern — side effect tập trung trên một chuyển tiếp state có thể diff — về cơ bản là pattern Observer được áp dụng ở granularity của state diff thay vì các sự kiện riêng lẻ. Nó mở rộng tốt hơn các event emission rải rác vì số lượng side effect tăng chậm hơn nhiều so với số lượng mutation site.

---

## 3.5 Xây dựng Ngữ cảnh

Ba hàm async được memoize trong `context.ts` xây dựng ngữ cảnh system prompt được thêm vào trước mọi cuộc trò chuyện. Mỗi hàm được tính một lần mỗi phiên, không phải mỗi lượt.

`getGitStatus` chạy năm lệnh git song song (`Promise.all`), tạo ra một khối với nhánh hiện tại, nhánh mặc định, các commit gần đây, và trạng thái working tree. Cờ `--no-optional-locks` ngăn git lấy write lock có thể can thiệp vào các thao tác git đồng thời trong terminal khác.

`getUserContext` tải nội dung CLAUDE.md và cache nó trong state bootstrap qua `setCachedClaudeMdContent`. Cache này phá vỡ một phụ thuộc vòng tròn: bộ phân loại auto-mode cần nội dung CLAUDE.md, nhưng tải CLAUDE.md đi qua hệ thống file, qua quyền hạn, qua bộ phân loại. Bằng cách cache trong state bootstrap (lá DAG), chu kỳ bị phá vỡ.

Tất cả ba hàm ngữ cảnh dùng `memoize` của Lodash (tính một lần, cache mãi mãi) thay vì caching dựa trên TTL. Lý luận: nếu trạng thái git được tính lại mỗi 5 phút, thay đổi sẽ phá vỡ server-side prompt cache. System prompt thậm chí nói với model: "Đây là trạng thái git khi bắt đầu cuộc trò chuyện. Lưu ý rằng trạng thái này là một snapshot trong thời gian."

---

## 3.6 Theo dõi Chi phí

Mọi phản hồi API chạy qua `addToTotalSessionCost`, tích lũy sử dụng theo model, cập nhật state bootstrap, báo cáo cho OpenTelemetry, và đệ quy xử lý sử dụng advisor tool (các lời gọi model lồng nhau trong một phản hồi).

State chi phí tồn tại qua các lần khởi động lại process qua lưu-và-khôi phục vào file cấu hình dự án. Session ID được dùng như một guard — chi phí chỉ được khôi phục nếu session ID được lưu trữ khớp với phiên đang được tiếp tục.

Histogram dùng reservoir sampling (Thuật toán R) để duy trì bộ nhớ bị ràng buộc trong khi biểu diễn chính xác các phân phối. Reservoir 1.024 mục tạo ra các phân vị p50, p95, và p99. Tại sao không phải một trung bình chạy đơn giản? Vì trung bình ẩn hình dạng phân phối. Một phiên nơi 95% lời gọi API mất 200ms và 5% mất 10 giây có cùng trung bình như một phiên nơi tất cả các lời gọi mất 690ms, nhưng trải nghiệm người dùng hoàn toàn khác.

---

## 3.7 Những gì Chúng ta Học được

Codebase đã phát triển từ một CLI đơn giản thành một hệ thống với ~450 dòng định nghĩa kiểu state, ~80 trường state process, một hệ thống side effect, nhiều ranh giới persistence, và các latch tối ưu hóa cache. Không có thứ gì trong số này được thiết kế sẵn. Các sticky latch được thêm khi phá vỡ cache trở thành một vấn đề chi phí có thể đo lường. Handler `onChange` được tập trung khi 6 trong 8 đường đồng bộ quyền hạn được phát hiện là bị hỏng. Cache CLAUDE.md được thêm khi một phụ thuộc vòng tròn xuất hiện.

Đây là pattern tăng trưởng tự nhiên của state trong một ứng dụng phức tạp. Kiến trúc hai tầng cung cấp đủ cấu trúc để chứa sự tăng trưởng — các trường bootstrap mới không ảnh hưởng đến React rendering, các trường AppState mới không tạo ra chu kỳ import — trong khi vẫn đủ linh hoạt để phù hợp với các pattern không được dự đoán trong thiết kế ban đầu.

---

## 3.8 Tóm tắt Kiến trúc State

| Thuộc tính | Bootstrap State | AppState |
|---|---|---|
| **Vị trí** | Singleton phạm vi module | React context |
| **Khả năng thay đổi** | Có thể thay đổi qua setter | Snapshot bất biến qua updater |
| **Subscriber** | Signal (pub/sub) cho sự kiện cụ thể | `useSyncExternalStore` cho React |
| **Tính sẵn sàng** | Thời điểm import (trước React) | Sau khi provider mount |
| **Persistence** | Process exit handler | Qua onChange ra đĩa |
| **Bình đẳng** | N/A (đọc imperative) | Kiểm tra tham chiếu `Object.is` |
| **Phụ thuộc** | Lá DAG (không import gì) | Import kiểu từ khắp codebase |
| **Reset kiểm thử** | `resetStateForTests()` | Tạo instance store mới |
| **Consumer chính** | API client, cost tracker, context builder | React component, side effect |

---

## Áp dụng Điều này

**Tách state theo pattern truy cập, không theo domain.** Session ID thuộc về singleton không phải vì nó là "cơ sở hạ tầng" theo nghĩa trừu tượng, mà vì nó phải có thể đọc trước khi React mount và có thể ghi mà không thông báo subscriber. Chế độ quyền hạn thuộc về reactive store vì thay đổi nó phải kích hoạt re-render và side effect. Hãy để pattern truy cập quyết định tầng, và kiến trúc theo sau tự nhiên.

**Pattern sticky latch.** Bất kỳ hệ thống nào tương tác với cache (prompt cache, CDN, query cache) đều phải đối mặt với cùng vấn đề: bật/tắt tính năng thay đổi cache key giữa phiên gây ra invalidation. Một khi một tính năng được kích hoạt, đóng góp cache key của nó ở lại hoạt động cho phiên. Kiểu ba trạng thái (`boolean | null`, nghĩa là "chưa đánh giá / bật / không bao giờ tắt") làm cho ý định tự mô tả. Đặc biệt có giá trị khi cache không nằm trong tầm kiểm soát của bạn.

**Tập trung side effect trên state diff.** Khi nhiều code path có thể thay đổi cùng một state, đừng rải rác thông báo qua các mutation site. Hook callback `onChange` của store và phát hiện trường nào đã thay đổi. Phạm vi bao phủ trở thành cấu trúc (bất kỳ mutation nào kích hoạt hiệu ứng) thay vì thủ công (mỗi mutation site phải nhớ thông báo).

**Ưu tiên 34 dòng bạn sở hữu hơn thư viện bạn không sở hữu.** Khi yêu cầu của bạn chính xác là get, set, subscribe, và một change callback, một triển khai tối giản cho bạn toàn quyền kiểm soát ngữ nghĩa. Trong một hệ thống nơi các lỗi quản lý state có thể tốn tiền thực, sự minh bạch đó có giá trị. Điểm mấu chốt là nhận ra khi bạn *không* cần thư viện.

**Dùng process exit như ranh giới persistence có chủ ý.** Nhiều subsystem lưu state khi process thoát. Sự đánh đổi là rõ ràng: kết thúc không duyên dáng (SIGKILL, OOM) mất dữ liệu tích lũy. Điều này có thể chấp nhận được vì dữ liệu là chẩn đoán, không phải giao dịch, và viết vào đĩa trên mỗi thay đổi state sẽ quá tốn kém cho các bộ đếm tăng hàng trăm lần mỗi phiên.

---

Kiến trúc hai tầng được thiết lập trong chương này — singleton bootstrap cho cơ sở hạ tầng, reactive store cho UI, side effect bắc cầu chúng — là nền tảng mà mọi chương tiếp theo xây dựng trên. Vòng lặp hội thoại (Chương 4) đọc ngữ cảnh từ các builder được memoize. Hệ thống tool (Chương 5) kiểm tra quyền hạn từ AppState. Hệ thống agent (Chương 8) tạo các mục task trong AppState trong khi theo dõi chi phí trong state bootstrap. Hiểu state ở đâu, và tại sao, là điều kiện tiên quyết để hiểu cách bất kỳ hệ thống nào trong số này hoạt động.

Một số trường nằm ở ranh giới. Model vòng lặp chính tồn tại ở cả hai tầng: `mainLoopModel` trong AppState (để render UI) và `mainLoopModelOverride` trong state bootstrap (để API client tiêu thụ). Handler `onChangeAppState` giữ chúng đồng bộ. Sự trùng lặp này là cái giá của sự tách tầng hai. Nhưng sự thay thế — API client import React store, hay React component đọc từ singleton process — sẽ vi phạm hướng phụ thuộc giữ cho kiến trúc vững chắc. Một lượng nhỏ sự trùng lặp có kiểm soát, được bắc cầu bởi một điểm đồng bộ tập trung, tốt hơn một đồ thị phụ thuộc rối rắm.
