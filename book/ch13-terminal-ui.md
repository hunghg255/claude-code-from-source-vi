# Chương 13: Terminal UI

## Tại Sao Phải Xây Dựng Một Renderer Tùy Chỉnh?

Terminal không phải là trình duyệt. Không có DOM, không có CSS engine, không có compositor, không có pipeline đồ họa retained-mode. Chỉ có một luồng byte gửi tới stdout và một luồng byte đến từ stdin. Mọi thứ nằm giữa hai luồng đó -- layout, styling, diffing, hit-testing, scrolling, selection -- đều phải được tạo ra từ đầu.

Claude Code cần một UI phản ứng (reactive). Nó có một prompt input, streaming markdown output, các dialog xin quyền, progress spinner, danh sách tin nhắn có thể cuộn, tìm kiếm với highlight, và một trình soạn thảo vim-mode. React là lựa chọn hiển nhiên để khai báo kiểu component tree này. Nhưng React cần một môi trường host để render vào, và terminal không cung cấp điều đó.

Ink là câu trả lời chuẩn: một React renderer dành cho terminal, xây dựng trên Yoga để bố cục flexbox. Claude Code bắt đầu với Ink, sau đó đã fork nó đến mức không còn nhận ra được nữa. Phiên bản gốc cấp phát một đối tượng JavaScript cho mỗi cell trên mỗi frame -- trên terminal 200x120, đó là 24.000 đối tượng được tạo ra và thu gom rác (garbage-collected) mỗi 16ms. Nó so sánh sự khác biệt (diff) ở cấp độ chuỗi, so sánh toàn bộ hàng văn bản được mã hóa ANSI. Nó không có khái niệm về tối ưu hóa blit, không có double buffering, không có dirty tracking ở cấp cell. Đối với một dashboard CLI đơn giản làm mới mỗi giây, điều này không sao. Nhưng đối với một LLM agent streaming token ở 60fps trong khi người dùng cuộn qua cuộc trò chuyện với hàng trăm tin nhắn, đó là điều không thể chấp nhận.

Những gì còn lại trong Claude Code là một rendering engine tùy chỉnh chia sẻ DNA khái niệm của Ink -- React reconciler, Yoga layout, ANSI output -- nhưng tái triển khai con đường quan trọng: typed array được đóng gói thay vì object-per-cell, string interning dựa trên pool thay vì string-per-frame, double-buffered rendering với cell-level diffing, và một bộ tối ưu hóa hợp nhất các lần ghi terminal liền kề thành các escape sequence tối thiểu.

Kết quả chạy ở 60fps trên terminal 200 cột trong khi streaming token từ Claude. Để hiểu cách thức, chúng ta cần xem xét bốn lớp: custom DOM mà React reconcile đối chiếu, rendering pipeline chuyển đổi DOM đó thành terminal output, quản lý bộ nhớ dựa trên pool giúp hệ thống hoạt động trong các phiên kéo dài hàng giờ mà không bị nhấn chìm bởi garbage collection, và kiến trúc component gắn kết tất cả lại với nhau.

---

## Custom DOM

React's reconciler cần thứ gì đó để đối chiếu (reconcile) với. Trong trình duyệt, đó là DOM. Trong terminal của Claude Code, đó là một cây in-memory tùy chỉnh với bảy kiểu phần tử và một kiểu text node.

Các kiểu phần tử ánh xạ trực tiếp đến các khái niệm terminal rendering:

- **`ink-root`** -- gốc tài liệu (document root), một phần tử cho mỗi Ink instance
- **`ink-box`** -- một flexbox container, tương đương terminal của `<div>`
- **`ink-text`** -- một text node với hàm đo lường Yoga để xuống dòng (word wrapping)
- **`ink-virtual-text`** -- văn bản có style lồng nhau bên trong một text node khác (tự động được thăng cấp từ `ink-text` khi nằm trong ngữ cảnh văn bản)
- **`ink-link`** -- một hyperlink, được render qua các escape sequence OSC 8
- **`ink-progress`** -- một chỉ báo tiến trình (progress indicator)
- **`ink-raw-ansi`** -- nội dung ANSI được render sẵn với các kích thước đã biết, được dùng cho các code block được syntax-highlighted

Mỗi `DOMElement` mang trạng thái mà rendering pipeline cần:

```typescript
// Minh họa — interface thực tế mở rộng điều này đáng kể
interface DOMElement {
  yogaNode: YogaNode;           // Node bố cục Flexbox
  style: Styles;                // Thuộc tính dạng CSS được ánh xạ tới Yoga
  attributes: Map<string, DOMNodeAttribute>;
  childNodes: (DOMElement | TextNode)[];
  dirty: boolean;               // Cần re-rendering
  _eventHandlers: EventHandlerMap; // Tách biệt khỏi attributes
  scrollTop: number;            // Trạng thái scroll theo lệnh
  pendingScrollDelta: number;
  stickyScroll: boolean;
  debugOwnerChain?: string;     // React component stack để debug
}
```

Việc tách `_eventHandlers` khỏi `attributes` là có chủ đích. Trong React, danh tính của handler thay đổi trên mỗi lần render (trừ khi được memoize thủ công). Nếu handler được lưu dưới dạng attributes, mỗi lần render sẽ đánh dấu node là dirty và kích hoạt một lần repaint toàn bộ. Bằng cách lưu chúng riêng biệt, `commitUpdate` của reconciler có thể cập nhật handler mà không làm dirty node.

Hàm `markDirty()` là cầu nối giữa các DOM mutation và rendering pipeline. Khi nội dung của bất kỳ node nào thay đổi, `markDirty()` đi lên qua từng tổ tiên, đặt `dirty = true` trên mỗi phần tử và gọi `yogaNode.markDirty()` trên các leaf text node. Đây là cách một thay đổi ký tự đơn trong một text node lồng sâu lên lịch re-render toàn bộ đường dẫn đến gốc -- nhưng chỉ con đường đó thôi. Các subtree anh em vẫn sạch và có thể được blit từ frame trước.

Kiểu phần tử `ink-raw-ansi` đáng được đề cập đặc biệt. Khi một code block đã được syntax-highlighted (tạo ra các escape sequence ANSI), việc phân tích lại các sequence đó để trích xuất ký tự và style sẽ rất lãng phí. Thay vào đó, nội dung đã được highlight trước được bọc trong một node `ink-raw-ansi` với các thuộc tính `rawWidth` và `rawHeight` cho Yoga biết kích thước chính xác. Rendering pipeline ghi nội dung ANSI thô trực tiếp vào output buffer mà không phân rã nó thành các ký tự có style riêng lẻ. Điều này làm cho các code block được syntax-highlighted về cơ bản là zero-cost sau lần highlight đầu tiên -- phần tử hình ảnh tốn kém nhất trong UI cũng là phần rẻ nhất để render.

Hàm đo lường của node `ink-text` đáng được hiểu vì nó chạy bên trong lần pass bố cục của Yoga, vốn là đồng bộ và chặn. Hàm nhận chiều rộng có sẵn và phải trả về kích thước của văn bản. Nó thực hiện word wrapping (tôn trọng thuộc tính style `wrap`: `wrap`, `truncate`, `truncate-start`, `truncate-middle`), tính đến ranh giới grapheme cluster (để không tách một emoji nhiều codepoint qua các dòng), đo các ký tự CJK có chiều rộng gấp đôi một cách chính xác (mỗi ký tự đếm là 2 cột), và loại bỏ các escape code ANSI khỏi tính toán chiều rộng (escape sequence có chiều rộng hiển thị bằng không). Tất cả điều này phải hoàn thành trong vài microsecond mỗi node, bởi vì một cuộc trò chuyện với 50 text node hiển thị có nghĩa là 50 lần gọi hàm đo lường mỗi lần pass bố cục.

---

## React Fiber Container

Cầu nối reconciler sử dụng `react-reconciler` để tạo một host config tùy chỉnh. Đây là API giống như React DOM và React Native sử dụng. Điểm khác biệt chính: Claude Code chạy ở chế độ `ConcurrentRoot`.

```typescript
createContainer(rootNode, ConcurrentRoot, ...)
```

ConcurrentRoot kích hoạt các tính năng concurrent của React -- Suspense để lazy-load syntax highlighting, transitions cho các state update không chặn trong khi streaming. Thay thế, `LegacyRoot`, sẽ buộc rendering đồng bộ và chặn event loop trong quá trình phân tích lại markdown nặng.

Các phương thức host config ánh xạ các hoạt động React vào custom DOM:

- **`createInstance(type, props)`** tạo một `DOMElement` qua `createNode()`, áp dụng các style và attribute ban đầu, gắn event handler, và ghi lại chuỗi owner React component để gán nhãn debug. Chuỗi owner được lưu dưới dạng `debugOwnerChain` và được sử dụng bởi chế độ `CLAUDE_CODE_DEBUG_REPAINTS` để gán các lần full-screen reset cho các component cụ thể
- **`createTextInstance(text)`** tạo một `TextNode` -- nhưng chỉ khi chúng ta đang ở trong ngữ cảnh văn bản. Reconciler buộc các chuỗi thô phải được bọc trong `<Text>`. Cố gắng tạo một text node bên ngoài ngữ cảnh văn bản sẽ gây ra lỗi, bắt một loại lỗi tại thời điểm reconciliation thay vì thời điểm render
- **`commitUpdate(node, type, oldProps, newProps)`** so sánh props cũ và mới qua shallow comparison, sau đó chỉ áp dụng những gì đã thay đổi. Style, attribute và event handler đều có con đường cập nhật riêng. Hàm diff trả về `undefined` nếu không có gì thay đổi, hoàn toàn tránh các DOM mutation không cần thiết
- **`removeChild(parent, child)`** xóa node khỏi cây, đệ quy giải phóng các Yoga node (gọi `unsetMeasureFunc()` trước `free()` để tránh truy cập bộ nhớ WASM đã được giải phóng), và thông báo cho focus manager
- **`hideInstance(node)` / `unhideInstance(node)`** chuyển đổi `isHidden` và chuyển đổi Yoga node giữa `Display.None` và `Display.Flex`. Đây là cơ chế của React cho các chuyển đổi Suspense fallback
- **`resetAfterCommit(container)`** là hook quan trọng: nó gọi `rootNode.onComputeLayout()` để chạy Yoga, rồi `rootNode.onRender()` để lên lịch sơn (paint) terminal

Reconciler theo dõi hai bộ đếm hiệu suất cho mỗi chu kỳ commit: thời gian bố cục Yoga (`lastYogaMs`) và tổng thời gian commit (`lastCommitMs`). Chúng chảy vào `FrameEvent` mà lớp Ink báo cáo, cho phép giám sát hiệu suất trong môi trường production.

Hệ thống sự kiện phản chiếu mô hình capture/bubble của trình duyệt. Một lớp `Dispatcher` triển khai lan truyền sự kiện đầy đủ với ba giai đoạn: capture (từ root đến target), at-target, và bubble (từ target đến root). Các kiểu sự kiện ánh xạ đến các mức ưu tiên lên lịch của React -- discrete cho keyboard và click (ưu tiên cao nhất, được xử lý ngay lập tức), continuous cho scroll và resize (có thể bị trì hoãn). Dispatcher bọc tất cả xử lý sự kiện trong `reconciler.discreteUpdates()` để batching React đúng cách.

Khi bạn nhấn một phím trong terminal, `KeyboardEvent` kết quả được dispatch qua cây custom DOM, nổi bọt (bubbling) từ phần tử được focus lên root giống như cách một keyboard event nổi bọt qua các phần tử DOM trình duyệt. Bất kỳ handler nào trên đường dẫn đều có thể gọi `stopPropagation()` hoặc `preventDefault()`, và ngữ nghĩa hoàn toàn giống với đặc tả trình duyệt.

---

## Rendering Pipeline

Mỗi frame đi qua bảy giai đoạn, mỗi giai đoạn được tính thời gian riêng:

```mermaid
flowchart LR
    A[React Commit] --> B[Yoga Layout]
    B --> C[DOM-to-Screen]
    C --> D[Selection/Search<br/>Overlay]
    D --> E[Diff]
    E --> F[Optimize]
    F --> G["Write to stdout<br/>(BSU/ESU atomic)"]

    C -.->|"blit fast path<br/>bỏ qua subtree không thay đổi"| E

    style A fill:#e3f2fd
    style G fill:#e8f5e9
```

Mỗi giai đoạn được tính thời gian riêng và báo cáo trong `FrameEvent.phases`. Công cụ đo lường theo từng giai đoạn này rất cần thiết để chẩn đoán các vấn đề hiệu suất: khi một frame mất 30ms, bạn cần biết liệu điểm nghẽn cổ chai (bottleneck) là Yoga đang đo lại văn bản (giai đoạn 2), renderer đang duyệt một subtree dirty lớn (giai đoạn 3), hay áp suất ngược stdout từ một terminal chậm (giai đoạn 7). Câu trả lời quyết định cách khắc phục.

**Giai đoạn 1: React commit và Yoga layout.** Reconciler xử lý các state update và gọi `resetAfterCommit`. Điều này đặt chiều rộng của root node thành `terminalColumns` và chạy `yogaNode.calculateLayout()`. Yoga tính toán toàn bộ cây flexbox trong một lần pass, theo đặc tả CSS flexbox: nó giải quyết flex-grow, flex-shrink, padding, margin, gap, alignment và wrapping trên tất cả các node. Kết quả -- `getComputedWidth()`, `getComputedHeight()`, `getComputedLeft()`, `getComputedTop()` -- được cache theo từng node. Đối với các node `ink-text`, Yoga gọi hàm đo lường tùy chỉnh (`measureTextNode`) trong quá trình bố cục, tính toán kích thước văn bản qua word wrapping và grapheme measurement. Đây là thao tác tốn kém nhất per-node: nó phải xử lý Unicode grapheme cluster, ký tự CJK có chiều rộng gấp đôi, chuỗi emoji và các escape code ANSI được nhúng trong nội dung văn bản.

**Giai đoạn 2: DOM-to-screen.** Renderer duyệt cây DOM theo chiều sâu (depth-first), ghi ký tự và style vào buffer `Screen`. Mỗi ký tự trở thành một cell được đóng gói. Đầu ra là một frame hoàn chỉnh: mỗi cell trên terminal có một ký tự, style và chiều rộng được xác định.

**Giai đoạn 3: Overlay.** Text selection và search highlighting sửa đổi screen buffer trực tiếp (in-place), lật style ID trên các cell phù hợp. Selection áp dụng inverse video để tạo ra giao diện "văn bản được highlight" quen thuộc. Search highlighting áp dụng xử lý hình ảnh mạnh hơn: inverse + vàng foreground + đậm + gạch chân cho match hiện tại, chỉ inverse cho các match khác. Điều này làm nhiễm buffer -- được theo dõi bởi flag `prevFrameContaminated` để frame tiếp theo biết bỏ qua blit fast-path. Sự nhiễm này là một đánh đổi có chủ đích: sửa đổi buffer trực tiếp tránh cấp phát một overlay buffer riêng biệt (tiết kiệm 48KB trên terminal 200x120), với chi phí là một frame full-damage sau khi overlay được xóa.

**Giai đoạn 4: Diff.** Screen mới được so sánh cell-by-cell với screen của front frame. Chỉ các cell đã thay đổi mới tạo ra đầu ra. So sánh là hai phép so sánh số nguyên mỗi cell (hai word `Int32` được đóng gói), và diff duyệt vùng tổn thương (damage rectangle) thay vì toàn màn hình. Trên một frame steady-state (chỉ có spinner tích tắc), điều này có thể tạo ra các patch cho 3 cell trong số 24.000. Mỗi patch là một đối tượng `{ type: 'stdout', content: string }` chứa sequence di chuyển con trỏ và nội dung cell được mã hóa ANSI.

**Giai đoạn 5: Optimize.** Các patch liền kề trên cùng một hàng được hợp nhất thành một lần ghi duy nhất. Các di chuyển con trỏ dư thừa được loại bỏ -- nếu patch N kết thúc ở cột 10 và patch N+1 bắt đầu ở cột 11, con trỏ đã ở đúng vị trí và không cần sequence di chuyển nào. Các chuyển đổi style được serialize sẵn qua cache `StylePool.transition()`, vì vậy chuyển từ "đậm đỏ" sang "mờ xanh" là một lần tra cứu chuỗi được cache thay vì thao tác diff-and-serialize. Bộ tối ưu hóa thường giảm số byte đi 30-50% so với đầu ra per-cell ngây thơ.

**Giai đoạn 6: Write.** Các patch được tối ưu hóa được serialize thành các escape sequence ANSI và ghi vào stdout trong một lần gọi `write()` duy nhất, được bọc trong các marker cập nhật đồng bộ (BSU/ESU) trên các terminal hỗ trợ chúng. BSU (Begin Synchronized Update, `ESC [ ? 2026 h`) bảo terminal buffer tất cả đầu ra tiếp theo, và ESU (`ESC [ ? 2026 l`) bảo nó flush. Điều này loại bỏ hiện tượng tearing hiển thị trên các terminal hỗ trợ giao thức -- toàn bộ frame xuất hiện một cách nguyên tử.

Mỗi frame báo cáo thông tin thời gian của nó qua một đối tượng `FrameEvent`:

```typescript
interface FrameEvent {
  durationMs: number;
  phases: {
    renderer: number;    // DOM-to-screen
    diff: number;        // So sánh Screen
    optimize: number;    // Hợp nhất Patch
    write: number;       // Ghi stdout
    yoga: number;        // Tính toán Layout
  };
  yogaVisited: number;   // Các node đã duyệt
  yogaMeasured: number;  // Các node đã chạy measure()
  yogaCacheHits: number; // Các node có layout được cache
  flickers: FlickerEvent[];  // Gán nhãn cho full-reset
}
```

Khi `CLAUDE_CODE_DEBUG_REPAINTS` được bật, các lần full-screen reset được gán cho component React nguồn của chúng qua `findOwnerChainAtRow()`. Đây là tương đương terminal của "Highlight Updates" trong React DevTools -- nó cho bạn thấy component nào đã gây ra toàn bộ màn hình repaint, đây là điều tốn kém nhất có thể xảy ra trong rendering pipeline.

Tối ưu hóa blit xứng đáng được chú ý đặc biệt. Khi một node không dirty và vị trí của nó không thay đổi kể từ frame trước (kiểm tra qua node cache), renderer sao chép cell trực tiếp từ `prevScreen` sang màn hình hiện tại thay vì re-render subtree. Điều này làm cho các frame steady-state cực kỳ rẻ -- trên một frame điển hình chỉ có spinner tích tắc, blit bao phủ 99% màn hình và chỉ 3-4 cell của spinner được re-render từ đầu.

Blit bị vô hiệu hóa trong ba điều kiện:

1. **`prevFrameContaminated` là true** -- selection overlay hoặc search highlight đã sửa đổi buffer màn hình của front frame trực tiếp, vì vậy các cell đó không thể được tin tưởng là trạng thái "chính xác" trước đó
2. **Một node được định vị tuyệt đối đã bị xóa** -- định vị tuyệt đối có nghĩa là node có thể đã sơn lên các cell không phải anh em, và các cell đó cần được re-render từ các phần tử thực sự sở hữu chúng
3. **Layout đã thay đổi** -- vị trí cache của bất kỳ node nào khác với vị trí được tính toán hiện tại của nó, nghĩa là blit sẽ sao chép cell đến tọa độ sai

Vùng tổn thương (`screen.damage`) theo dõi hộp giới hạn của tất cả các cell được ghi trong quá trình rendering. Diff chỉ kiểm tra các hàng trong hình chữ nhật này, bỏ qua hoàn toàn các vùng không thay đổi. Trên terminal 120 hàng, nơi một tin nhắn streaming chiếm các hàng 80-100, diff kiểm tra 20 hàng thay vì 120 -- giảm 6 lần lượng công việc so sánh.

---

## Double-Buffer Rendering và Frame Scheduling

Lớp Ink duy trì hai frame buffer:

```typescript
private frontFrame: Frame;  // Hiện đang hiển thị trên terminal
private backFrame: Frame;   // Đang được render vào
```

Mỗi `Frame` chứa:

- `screen: Screen` -- cell buffer (packed `Int32Array`)
- `viewport: Size` -- kích thước terminal tại thời điểm render
- `cursor: { x, y, visible }` -- nơi đậu con trỏ terminal
- `scrollHint` -- gợi ý tối ưu hóa DECSTBM (vùng cuộn) cho chế độ alt-screen
- `scrollDrainPending` -- liệu ScrollBox có delta cuộn còn lại để xử lý hay không

Sau mỗi lần render, các frame hoán đổi: `backFrame = frontFrame; frontFrame = newFrame`. Front frame cũ trở thành back frame tiếp theo, cung cấp `prevScreen` để tối ưu hóa blit và baseline cho cell-level diffing.

Thiết kế double-buffer này loại bỏ việc cấp phát. Thay vì tạo một `Screen` mới mỗi frame, renderer tái sử dụng buffer của back frame. Hoán đổi là một phép gán con trỏ. Pattern này được mượn từ lập trình đồ họa, nơi double buffering ngăn tearing bằng cách đảm bảo màn hình đọc từ một frame hoàn chỉnh trong khi renderer ghi vào frame kia. Trong bối cảnh terminal, tearing không phải là mối lo ngại (giao thức BSU/ESU xử lý điều đó); mối lo ngại là áp lực GC từ việc cấp phát và loại bỏ các đối tượng `Screen` chứa 48KB+ typed array mỗi 16ms.

Lên lịch render sử dụng lodash `throttle` ở 16ms (xấp xỉ 60fps), với leading và trailing edge được bật:

```typescript
const deferredRender = () => queueMicrotask(this.onRender);
this.scheduleRender = throttle(deferredRender, FRAME_INTERVAL_MS, {
  leading: true,
  trailing: true,
});
```

Việc trì hoãn microtask không phải là ngẫu nhiên. `resetAfterCommit` chạy trước giai đoạn layout effect của React. Nếu renderer chạy đồng bộ ở đây, nó sẽ bỏ lỡ các khai báo con trỏ được đặt trong `useLayoutEffect`. Microtask chạy sau layout effect nhưng trong cùng một event-loop tick -- terminal thấy một frame duy nhất, nhất quán.

Đối với các thao tác cuộn, một `setTimeout` riêng biệt ở 4ms (FRAME_INTERVAL_MS >> 2) cung cấp các frame cuộn nhanh hơn mà không ảnh hưởng đến throttle. Các scroll mutation bỏ qua React hoàn toàn: `ScrollBox.scrollBy()` mutate thuộc tính DOM node trực tiếp, gọi `markDirty()`, và lên lịch render qua microtask. Không có React state update, không có reconciliation overhead, không có re-rendering toàn bộ danh sách tin nhắn cho một sự kiện wheel đơn.

**Xử lý Resize** là đồng bộ, không bị debounce. Khi terminal resize, `handleResize` cập nhật kích thước ngay lập tức để giữ layout nhất quán. Đối với chế độ alt-screen, nó reset các frame buffer và trì hoãn `ERASE_SCREEN` vào khối paint BSU/ESU nguyên tử tiếp theo thay vì ghi nó ngay lập tức. Ghi lệnh xóa đồng bộ sẽ để lại màn hình trống trong ~80ms render mất; trì hoãn nó vào khối nguyên tử có nghĩa là nội dung cũ vẫn hiển thị cho đến khi frame mới sẵn sàng hoàn toàn.

**Quản lý Alt-screen** thêm một lớp khác. Component `AlternateScreen` nhập vào DEC 1049 alternate screen buffer khi mount, giới hạn chiều cao ở số hàng terminal. Nó sử dụng `useInsertionEffect` -- không phải `useLayoutEffect` -- để đảm bảo escape sequence `ENTER_ALT_SCREEN` đến terminal trước frame render đầu tiên. Sử dụng `useLayoutEffect` sẽ quá muộn: frame đầu tiên sẽ render vào main screen buffer, tạo ra một flash hiển thị trước khi chuyển đổi. `useInsertionEffect` chạy trước layout effect và trước khi trình duyệt (hoặc terminal) sẽ paint, làm cho quá trình chuyển đổi liền mạch.

---

## Bộ Nhớ Dựa Trên Pool: Tại Sao Interning Quan Trọng

Một terminal 200 cột x 120 hàng có 24.000 cell. Nếu mỗi cell là một đối tượng JavaScript với một chuỗi `char`, một chuỗi `style`, và một chuỗi `hyperlink`, đó là 72.000 cấp phát chuỗi mỗi frame -- cộng với 24.000 cấp phát đối tượng cho chính các cell. Ở 60fps, đó là 5,76 triệu cấp phát mỗi giây. Garbage collector của V8 có thể xử lý điều này, nhưng không phải không có các pause xuất hiện dưới dạng dropped frame. Các GC pause thường là 1-5ms, nhưng chúng không thể đoán trước: chúng có thể xảy ra trong quá trình cập nhật token streaming, gây ra giật hình hiển thị đúng lúc người dùng đang xem đầu ra.

Claude Code loại bỏ hoàn toàn điều này với typed array được đóng gói và ba pool interning. Kết quả: không có cấp phát đối tượng per-frame cho cell buffer. Các cấp phát duy nhất là trong chính các pool (được phân bổ, vì hầu hết ký tự và style được intern ở frame đầu tiên và tái sử dụng sau đó) và trong các chuỗi patch được tạo ra bởi diff (không thể tránh, vì stdout.write yêu cầu đối số string hoặc Buffer).

**Bố cục cell** sử dụng hai word `Int32` mỗi cell, được lưu trữ trong một `Int32Array` liên tiếp:

```
word0: charId        (32 bit, chỉ mục vào CharPool)
word1: styleId[31:17] | hyperlinkId[16:2] | width[1:0]
```

Một view `BigInt64Array` song song trên cùng buffer cho phép các thao tác hàng loạt -- xóa một hàng là một lần gọi `fill()` trên các word 64-bit thay vì zeroing các trường riêng lẻ.

**CharPool** intern các chuỗi ký tự thành các ID số nguyên. Nó có fast path cho ASCII: một `Int32Array` 128 phần tử ánh xạ các mã ký tự trực tiếp đến các chỉ mục pool, hoàn toàn tránh tra cứu `Map`. Các ký tự nhiều byte (emoji, chữ tượng hình CJK) rơi xuống một `Map<string, number>`. Chỉ mục 0 luôn là space, chỉ mục 1 luôn là chuỗi rỗng.

```typescript
export class CharPool {
  private strings: string[] = [' ', '']
  private ascii: Int32Array = initCharAscii()

  intern(char: string): number {
    if (char.length === 1) {
      const code = char.charCodeAt(0)
      if (code < 128) {
        const cached = this.ascii[code]!
        if (cached !== -1) return cached
        const index = this.strings.length
        this.strings.push(char)
        this.ascii[code] = index
        return index
      }
    }
    // Map fallback cho ký tự nhiều byte
    ...
  }
}
```

**StylePool** intern các mảng mã style ANSI thành các ID số nguyên. Điểm thông minh: bit 0 của mỗi ID mã hóa liệu style có hiệu ứng hiển thị trên các ký tự space hay không (màu nền, inverse, underline). Các style chỉ foreground nhận ID chẵn; các style hiển thị trên space nhận ID lẻ. Điều này cho phép renderer bỏ qua các space vô hình với một lần kiểm tra bitmask đơn -- `if (!(styleId & 1) && charId === 0) continue` -- mà không cần tra cứu định nghĩa style. Pool cũng cache các chuỗi chuyển đổi ANSI được serialize sẵn giữa bất kỳ hai style ID nào, vì vậy chuyển từ "đậm đỏ" sang "mờ xanh" là một lần tra cứu chuỗi được cache, không phải thao tác diff-and-serialize.

**HyperlinkPool** intern các URI hyperlink OSC 8. Chỉ mục 0 có nghĩa là không có hyperlink.

Cả ba pool đều được chia sẻ qua front và back frame. Đây là một quyết định thiết kế quan trọng. Bởi vì các pool được chia sẻ, các ID đã intern là hợp lệ qua các frame: tối ưu hóa blit có thể sao chép các word cell được đóng gói trực tiếp từ `prevScreen` sang màn hình hiện tại mà không cần re-intern. Diff có thể so sánh ID dưới dạng số nguyên mà không cần tra cứu chuỗi. Nếu mỗi frame có pool riêng, blit sẽ cần re-intern mỗi cell được sao chép (tra cứu chuỗi theo ID cũ, sau đó intern nó vào pool mới), điều này sẽ phủ nhận phần lớn lợi ích hiệu suất của blit.

Các pool được reset định kỳ (mỗi 5 phút) để ngăn tăng trưởng không giới hạn trong các phiên dài. Một lần pass migration re-intern các cell sống của front frame vào các pool mới.

**CellWidth** xử lý các ký tự double-wide với phân loại 2-bit:

| Giá trị | Ý nghĩa |
|---------|---------|
| 0 (Narrow) | Ký tự tiêu chuẩn một cột |
| 1 (Wide) | Cell đầu CJK/emoji, chiếm hai cột |
| 2 (SpacerTail) | Cột thứ hai của ký tự wide |
| 3 (SpacerHead) | Dấu nối tiếp soft-wrap |

Điều này được lưu trữ trong 2 bit thấp của `word1`, làm cho các kiểm tra chiều rộng trên cell được đóng gói là miễn phí -- không cần trích xuất trường cho trường hợp thông thường.

Metadata per-cell bổ sung nằm trong các mảng song song thay vì các cell được đóng gói:

- **`noSelect: Uint8Array`** -- flag per-cell loại trừ nội dung khỏi text selection. Được sử dụng cho UI chrome (đường viền, chỉ báo) không nên xuất hiện trong văn bản được sao chép
- **`softWrap: Int32Array`** -- dấu per-row chỉ ra sự tiếp nối word-wrap. Khi người dùng chọn văn bản qua một dòng soft-wrapped, logic selection biết không chèn dấu xuống dòng tại điểm wrap
- **`damage: Rectangle`** -- hộp giới hạn của tất cả các cell được ghi trong frame hiện tại. Diff chỉ kiểm tra các hàng trong hình chữ nhật này, bỏ qua các vùng không thay đổi

Các mảng song song này tránh mở rộng định dạng cell được đóng gói (điều này sẽ tăng áp lực cache trong vòng lặp bên trong diff) trong khi cung cấp metadata mà selection, copy và optimization cần.

`Screen` cũng expose một factory `createScreen()` nhận kích thước và tham chiếu pool. Tạo một screen zeroes `Int32Array` qua `fill(0n)` trên view `BigInt64Array` -- một lần gọi native duy nhất xóa toàn bộ buffer trong vài microsecond. Điều này được sử dụng trong quá trình resize (khi cần frame buffer mới) và trong quá trình pool migration (khi các cell của màn hình cũ được re-intern vào các pool mới).

---

## Component REPL

REPL (`REPL.tsx`) có khoảng 5.000 dòng. Đây là component đơn lẻ lớn nhất trong codebase, và có lý do chính đáng: nó là trình điều phối (orchestrator) của toàn bộ trải nghiệm tương tác. Mọi thứ đều chảy qua nó.

Component được tổ chức thành khoảng chín phần:

1. **Imports** (~100 dòng) -- kéo vào bootstrap state, commands, history, hook, component, keybinding, cost tracking, notification, hỗ trợ swarm/team, tích hợp voice
2. **Feature-flagged imports** -- tải có điều kiện tích hợp voice, proactive mode, brief tool và coordinator agent qua các guard `feature()` với `require()`
3. **Quản lý State** -- các lời gọi `useState` rộng rãi bao gồm tin nhắn, chế độ input, quyền đang chờ xử lý, dialog, ngưỡng chi phí, trạng thái phiên, trạng thái tool và trạng thái agent
4. **QueryGuard** -- quản lý vòng đời lời gọi API đang hoạt động, ngăn các yêu cầu đồng thời can thiệp lẫn nhau
5. **Xử lý Message** -- xử lý các tin nhắn đến từ query loop, chuẩn hóa thứ tự, quản lý trạng thái streaming
6. **Luồng quyền Tool** -- phối hợp các yêu cầu quyền giữa các tool use block và dialog PermissionRequest
7. **Quản lý Session** -- resume, switch, export conversation
8. **Thiết lập Keybinding** -- kết nối các keybinding provider: `KeybindingSetup`, `GlobalKeybindingHandlers`, `CommandKeybindingHandlers`
9. **Render tree** -- ghép UI cuối cùng từ tất cả những thứ trên

Render tree của nó tạo ra giao diện đầy đủ trong chế độ fullscreen:

```mermaid
graph TD
    KS[KeybindingSetup] --> GKH[GlobalKeybindingHandlers]
    KS --> CKH[CommandKeybindingHandlers]
    KS --> CRH[CancelRequestHandler]
    KS --> MSG[Messages / VirtualMessageList]
    KS --> PI[PromptInput<br/>vim mode, autocomplete]
    KS --> PR[PermissionRequest<br/>modal dialog]
    KS --> SL[StatusLine]

    MSG --> LH[LogoHeader]
    MSG --> MR["MessageRow (mỗi tin nhắn)"]
    MSG --> OF[OffscreenFreeze<br/>bọc nội dung không hiển thị]

    MR --> M[Message]
    MR --> SM[StreamingMarkdown]
    MR --> TUB[ToolUseBlock]
```

`OffscreenFreeze` là một tối ưu hóa hiệu suất đặc thù cho terminal rendering. Khi một tin nhắn cuộn lên trên viewport, React element của nó được cache và subtree của nó bị đóng băng. Điều này ngăn các cập nhật dựa trên timer (spinner, bộ đếm thời gian đã trôi qua) trong các tin nhắn off-screen kích hoạt terminal reset. Nếu không có điều này, một spinner trong tin nhắn 3 sẽ gây ra full repaint ngay cả khi người dùng đang xem tin nhắn 47.

Component được biên dịch bởi React Compiler xuyên suốt. Thay vì `useMemo` và `useCallback` thủ công, compiler chèn memoization per-expression sử dụng slot array:

```typescript
const $ = _c(14);  // 14 slot memoization
let t0;
if ($[0] !== dep1 || $[1] !== dep2) {
  t0 = expensiveComputation(dep1, dep2);
  $[0] = dep1; $[1] = dep2; $[2] = t0;
} else {
  t0 = $[2];
}
```

Pattern này xuất hiện trong mọi component trong codebase. Nó cung cấp độ chi tiết tốt hơn `useMemo` (memoize ở cấp hook) -- các biểu thức riêng lẻ trong một hàm render có tracking dependency và caching riêng. Đối với một component 5.000 dòng như REPL, điều này loại bỏ hàng trăm lần recomputation không cần thiết tiềm năng mỗi lần render.

---

## Selection và Search Highlighting

Text selection và search highlighting hoạt động như các overlay screen-buffer, được áp dụng sau lần render chính nhưng trước diff.

**Text selection** chỉ dành cho alt-screen. Ink instance giữ một `SelectionState` theo dõi anchor và focus point, chế độ drag (character/word/line), và các hàng đã được chụp cuộn ra ngoài màn hình. Khi người dùng nhấp và kéo, selection handler cập nhật các tọa độ này. Trong `onRender`, `applySelectionOverlay` duyệt các hàng bị ảnh hưởng và sửa đổi style ID cell trực tiếp bằng cách sử dụng `StylePool.withSelectionBg()`, trả về một style ID mới với inverse video được thêm vào. Mutation trực tiếp này của screen buffer là lý do tại sao flag `prevFrameContaminated` tồn tại -- buffer của front frame đã bị sửa đổi bởi overlay, vì vậy frame tiếp theo không thể tin tưởng nó để tối ưu hóa blit và phải thực hiện full-damage diff.

Mouse tracking sử dụng chế độ SGR 1003, báo cáo click, drag và motion với tọa độ cột/hàng. Component `App` triển khai phát hiện multi-click: double-click chọn một từ, triple-click chọn một dòng. Phát hiện sử dụng timeout 500ms và dung sai vị trí 1 cell (chuột có thể di chuyển một cell giữa các click mà không reset bộ đếm multi-click). Hyperlink click được cố tình trì hoãn bởi timeout này -- double-clicking một link chọn từ thay vì mở trình duyệt, phù hợp với hành vi mà người dùng mong đợi từ trình soạn thảo văn bản.

Một cơ chế khôi phục lost-release xử lý trường hợp người dùng bắt đầu drag bên trong terminal, di chuyển chuột ra ngoài cửa sổ và thả. Terminal báo cáo lần nhấn và drag, nhưng không báo cáo lần thả (xảy ra bên ngoài cửa sổ). Nếu không có khôi phục, selection sẽ bị kẹt ở chế độ drag vĩnh viễn. Khôi phục hoạt động bằng cách phát hiện các sự kiện motion chuột không có nút nào được nhấn -- nếu chúng ta đang ở trạng thái drag và nhận sự kiện motion không có nút, chúng ta suy ra rằng nút đã được thả bên ngoài cửa sổ và hoàn thiện selection.

**Search highlighting** có hai cơ chế chạy song song. Con đường dựa trên scan (`applySearchHighlight`) duyệt các cell hiển thị tìm kiếm chuỗi truy vấn và áp dụng SGR inverse styling. Con đường dựa trên vị trí sử dụng `MatchPosition[]` được tính toán trước từ `scanElementSubtree()`, được lưu trữ theo tin nhắn tương đối, và áp dụng chúng tại các offset đã biết với highlight match "hiện tại" màu vàng sử dụng các mã ANSI xếp chồng (inverse + vàng foreground + đậm + gạch chân). Vàng foreground kết hợp với inverse trở thành nền vàng -- terminal hoán đổi fg/bg khi inverse đang hoạt động. Gạch chân là dấu hiệu hiển thị dự phòng cho các theme nơi màu vàng xung đột với màu nền hiện có.

**Khai báo con trỏ** giải quyết một vấn đề tinh tế. Các trình giả lập terminal render văn bản preedit IME (Input Method Editor) tại vị trí con trỏ vật lý. Người dùng CJK đang soạn ký tự cần con trỏ ở caret của text input, không ở cuối màn hình nơi terminal sẽ tự nhiên đặt nó. Hook `useDeclaredCursor` cho phép một component khai báo con trỏ nên ở đâu sau mỗi frame. Lớp Ink đọc vị trí của node được khai báo từ `nodeCache`, dịch nó thành tọa độ màn hình, và phát ra các sequence di chuyển con trỏ sau diff. Trình đọc màn hình và kính lúp cũng theo dõi con trỏ vật lý, vì vậy cơ chế này cũng có lợi cho khả năng tiếp cận (accessibility) cũng như đầu vào CJK.

Trong chế độ main-screen, vị trí con trỏ được khai báo được theo dõi riêng với `frame.cursor` (phải ở dưới cùng nội dung cho các bất biến di chuyển tương đối của log-update). Trong chế độ alt-screen, vấn đề đơn giản hơn: mỗi frame bắt đầu bằng `CSI H` (cursor home), vì vậy con trỏ được khai báo chỉ là một vị trí tuyệt đối được phát ra ở cuối frame.

---

## Streaming Markdown

Rendering đầu ra LLM là nhiệm vụ đòi hỏi nhất mà terminal UI phải đối mặt. Token đến từng cái một, 10-50 mỗi giây, và mỗi cái thay đổi nội dung của một tin nhắn có thể chứa code block, list, văn bản đậm và code inline. Cách tiếp cận ngây thơ -- phân tích lại toàn bộ tin nhắn mỗi token -- sẽ thảm khốc ở quy mô lớn.

Claude Code sử dụng ba tối ưu hóa:

**Token caching.** Một LRU cache cấp module (500 mục) lưu trữ kết quả `marked.lexer()` được key bởi content hash. Cache tồn tại qua các chu kỳ React unmount/remount trong quá trình virtual scrolling. Khi người dùng cuộn lại một tin nhắn đã hiển thị trước đó, markdown token được phục vụ từ cache thay vì được phân tích lại.

**Phát hiện fast-path.** `hasMarkdownSyntax()` kiểm tra 500 ký tự đầu tiên để tìm các dấu markdown qua một regex duy nhất. Nếu không tìm thấy cú pháp, nó xây dựng một token đoạn văn đơn trực tiếp, bỏ qua trình phân tích GFM đầy đủ. Điều này tiết kiệm khoảng 3ms mỗi lần render cho các tin nhắn plain-text -- điều quan trọng khi bạn đang render 60 frame mỗi giây.

**Lazy syntax highlighting.** Syntax highlighting cho code block được tải qua React `Suspense`. Component `MarkdownBody` render ngay lập tức với `highlight={null}` như một fallback, sau đó resolve không đồng bộ với instance cli-highlight. Người dùng thấy code ngay lập tức (không có style), sau đó nó xuất hiện màu sắc một hoặc hai frame sau.

Trường hợp streaming thêm một nếp gấp. Khi token đến từ model, nội dung markdown tăng dần. Phân tích lại toàn bộ nội dung trên mỗi token sẽ là O(n^2) trong suốt quá trình của một tin nhắn. Phát hiện fast-path giúp ích -- hầu hết nội dung streaming là đoạn văn plain-text, bỏ qua trình phân tích hoàn toàn -- nhưng đối với các tin nhắn có code block và list, LRU cache cung cấp tối ưu hóa thực sự. Key cache là content hash, vì vậy khi 10 token đến và chỉ đoạn văn cuối thay đổi, kết quả phân tích đã cache cho tiền tố không thay đổi được tái sử dụng. Markdown renderer chỉ phân tích lại phần đuôi đã thay đổi.

Component `StreamingMarkdown` khác với component `Markdown` tĩnh. Nó xử lý trường hợp nội dung vẫn đang được tạo ra: code fence chưa hoàn chỉnh (một ` ``` ` không có fence đóng), dấu đậm một phần, và list item bị cắt ngắn. Biến thể streaming tha thứ hơn trong cách phân tích của nó -- nó không báo lỗi về cú pháp chưa đóng vì cú pháp đóng chưa đến. Khi tin nhắn kết thúc streaming, component chuyển sang renderer `Markdown` tĩnh, áp dụng phân tích GFM đầy đủ với kiểm tra cú pháp nghiêm ngặt.

Syntax highlighting cho code block là thao tác per-element tốn kém nhất trong rendering pipeline. Một code block 100 dòng có thể mất 50-100ms để highlight với cli-highlight. Tải chính thư viện highlighting mất 200-300ms (nó bunddle các định nghĩa ngữ pháp cho hàng chục ngôn ngữ). Cả hai chi phí đều được che giấu sau React `Suspense`: code block render ngay lập tức dưới dạng plain text, thư viện highlighting tải không đồng bộ, và khi nó resolve, code block re-render với màu sắc. Người dùng thấy code ngay lập tức và màu sắc một lúc sau -- trải nghiệm tốt hơn nhiều so với một frame trống 300ms trong khi thư viện tải.

---

## Áp Dụng Điều Này: Render Streaming Output Một Cách Hiệu Quả

Terminal rendering pipeline là một case study về loại bỏ công việc. Ba nguyên tắc thúc đẩy thiết kế:

**Intern mọi thứ.** Nếu bạn có một giá trị xuất hiện trong hàng nghìn cell -- một style, một ký tự, một URL -- hãy lưu nó một lần và tham chiếu nó bằng ID số nguyên. So sánh số nguyên là một lệnh CPU. So sánh chuỗi là một vòng lặp. Khi vòng lặp bên trong của bạn chạy 24.000 lần mỗi frame ở 60fps, sự khác biệt giữa `===` trên số nguyên và `===` trên chuỗi là sự khác biệt giữa cuộn mượt mà và độ trễ hiển thị.

**Diff ở cấp độ phù hợp.** Cell-level diffing nghe có vẻ đắt -- 24.000 phép so sánh mỗi frame. Nhưng đó là hai phép so sánh số nguyên mỗi cell (các word được đóng gói), và trên một frame steady-state, diff thoát ra khỏi hầu hết các hàng sau khi kiểm tra cell đầu tiên. Thay thế -- re-render toàn bộ màn hình và ghi nó vào stdout -- sẽ tạo ra 100KB+ escape sequence ANSI mỗi frame. Diff thường tạo ra dưới 1KB.

**Tách hot path khỏi React.** Sự kiện cuộn đến ở tần suất mouse-input (có thể hàng trăm mỗi giây). Routing mỗi sự kiện qua reconciler của React -- state update, reconciliation, commit, layout, render -- thêm 5-10ms độ trễ mỗi sự kiện. Bằng cách mutate DOM node trực tiếp và lên lịch render qua microtask, con đường cuộn ở dưới 1ms. React chỉ tham gia trong lần paint cuối cùng, nơi nó sẽ chạy dù sao.

Những nguyên tắc này áp dụng cho bất kỳ hệ thống streaming output nào, không chỉ terminal. Nếu bạn đang xây dựng một ứng dụng web render dữ liệu real-time -- trình xem log, ứng dụng chat, dashboard giám sát -- các đánh đổi tương tự áp dụng. Intern các giá trị lặp lại. Diff với frame trước. Giữ hot path ra khỏi reactive framework của bạn.

Một nguyên tắc thứ tư, đặc thù cho các phiên dài: **dọn dẹp định kỳ.** Các pool của Claude Code tăng trưởng đơn điệu khi các ký tự và style mới được intern. Qua một phiên nhiều giờ, các pool có thể tích lũy hàng nghìn mục không còn được tham chiếu bởi bất kỳ cell sống nào. Chu kỳ reset 5 phút giới hạn tăng trưởng này: mỗi 5 phút, các pool mới được tạo, các cell của front frame được migrate (re-intern vào các pool mới), và các pool cũ trở thành rác. Đây là chiến lược thu thập theo thế hệ, được áp dụng ở cấp ứng dụng vì JavaScript GC không có tầm nhìn về tính sống của ngữ nghĩa của các mục pool.

Quyết định sử dụng `Int32Array` thay vì object thuần có lợi ích tinh tế hơn ngoài áp lực GC: cục bộ bộ nhớ (memory locality). Khi diff so sánh 24.000 cell, nó duyệt một typed array liên tiếp. CPU hiện đại prefetch các lần truy cập bộ nhớ tuần tự, vì vậy toàn bộ so sánh màn hình chạy trong cache L1/L2. Bố cục object-per-cell sẽ phân tán các cell qua heap, biến mỗi phép so sánh thành một cache miss. Sự khác biệt hiệu suất có thể đo được: trên màn hình 200x120, diff typed-array hoàn thành trong dưới 0,5ms, trong khi diff tương đương dựa trên object mất 3-5ms -- đủ để vượt quá ngân sách frame 16ms khi kết hợp với các giai đoạn pipeline khác.

Một nguyên tắc thứ năm áp dụng cho bất kỳ hệ thống nào render vào lưới kích thước cố định: **theo dõi ranh giới tổn thương.** Hình chữ nhật `damage` trên mỗi màn hình ghi lại hộp giới hạn của các cell được ghi trong quá trình rendering. Diff tham khảo hình chữ nhật này và bỏ qua hoàn toàn các hàng bên ngoài nó. Khi một tin nhắn streaming chiếm 20 hàng cuối của terminal 120 hàng, diff kiểm tra 20 hàng, không phải 120. Kết hợp với tối ưu hóa blit (điền vào hình chữ nhật tổn thương chỉ cho các vùng re-rendered, không phải các vùng blitted), điều này có nghĩa là trường hợp thông thường -- một tin nhắn streaming trong khi phần còn lại của cuộc trò chuyện là tĩnh -- chỉ chạm đến một phần nhỏ của screen buffer.

Bài học rộng hơn: hiệu suất trong một hệ thống rendering không phải là làm cho bất kỳ thao tác đơn lẻ nào nhanh. Đó là loại bỏ các thao tác hoàn toàn. Blit loại bỏ re-rendering. Hình chữ nhật tổn thương loại bỏ diffing. Chia sẻ pool loại bỏ re-interning. Các cell được đóng gói loại bỏ cấp phát. Mỗi tối ưu hóa loại bỏ toàn bộ một loại công việc, và chúng xếp chồng nhân. 

Để đưa ra con số: một frame tệ nhất (mọi thứ dirty, không blit, full-screen damage) trên terminal 200x120 mất khoảng 12ms. Một frame tốt nhất (một node dirty, blit mọi thứ khác, hình chữ nhật tổn thương 3 hàng) mất dưới 1ms. Hệ thống dành hầu hết thời gian trong trường hợp tốt nhất. Token streaming đến kích hoạt một text node dirty, làm dirty các tổ tiên của nó đến message container, thường là 10-30 hàng của màn hình. Blit xử lý 90-110 hàng còn lại. Hình chữ nhật tổn thương giới hạn diff vào vùng dirty. Các tra cứu pool là các thao tác số nguyên. Chi phí steady-state của streaming một token bị thống trị bởi Yoga layout (re-đo text node dirty và các tổ tiên của nó) và markdown re-parse -- không phải bởi chính rendering pipeline.


---


