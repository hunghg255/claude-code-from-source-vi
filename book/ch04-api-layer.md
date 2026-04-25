# Chapter 4: Giao tiếp với Claude -- Tầng API

Chapter 3 đã thiết lập nơi state được lưu trữ và cách hai tầng giao tiếp với nhau. Bây giờ chúng ta theo dõi điều gì xảy ra khi state đó được đưa vào sử dụng: hệ thống cần nói chuyện với một mô hình ngôn ngữ. Mọi thứ trong Claude Code -- trình tự khởi động (bootstrap), hệ thống state, khung phân quyền -- đều tồn tại để phục vụ thời điểm này.

Tầng này xử lý nhiều tình huống lỗi hơn bất kỳ phần nào khác trong hệ thống. Nó phải định tuyến qua bốn nhà cung cấp đám mây thông qua một giao diện trong suốt duy nhất. Nó phải xây dựng system prompt với nhận thức ở cấp độ byte về cách prompt cache của server hoạt động, bởi vì chỉ một section bị đặt sai vị trí có thể phá vỡ một cache trị giá hơn 50.000 token. Nó phải stream các phản hồi với tính năng phát hiện lỗi chủ động, vì các kết nối TCP có thể chết một cách im lặng. Và nó phải duy trì các bất biến ổn định theo session để các thay đổi giữa chừng đối với feature flag không gây ra các ngưỡng hiệu năng vô hình.

Hãy theo dõi một API call duy nhất từ đầu đến cuối.

```mermaid
sequenceDiagram
    participant QL as Query Loop
    participant CF as Client Factory
    participant SP as System Prompt Builder
    participant BH as Beta Headers
    participant MN as Message Normalizer
    participant API as Claude API
    participant WD as Watchdog
    participant RP as Response Processor

    QL->>CF: getAnthropicClient()
    CF->>CF: Provider dispatch + auth
    CF-->>QL: Authenticated client

    QL->>SP: Build system prompt
    SP->>SP: Static sections + BOUNDARY + dynamic sections
    SP-->>QL: Prompt blocks with cache_control

    QL->>BH: Assemble beta headers
    BH->>BH: Evaluate sticky latches
    BH-->>QL: Session-stable header set

    QL->>MN: Normalize messages
    MN->>MN: Pair tool_use/result, strip excess media
    MN-->>QL: Clean message array

    QL->>API: Stream request
    API-->>WD: Start idle timer (90s)
    API-->>RP: SSE events stream back
    WD-->>WD: Reset timer on each chunk
    RP-->>QL: StreamEvents + AssistantMessage
```

---

## Client Factory Đa Nhà Cung Cấp

Hàm `getAnthropicClient()` là factory duy nhất cho tất cả giao tiếp với mô hình. Nó trả về một Anthropic SDK client được cấu hình cho bất kỳ nhà cung cấp nào mà deployment hướng đến:

```mermaid
graph LR
    F["getAnthropicClient()"] --> D["Direct API<br/>API key or OAuth"]
    F --> B["AWS Bedrock<br/>AWS credentials"]
    F --> V["Google Vertex AI<br/>Google Auth"]
    F --> A["Azure Foundry<br/>Azure credentials"]
    D & B & V & A --> SDK["Anthropic SDK Client"]
    SDK --> CL["callModel()"]
```

Việc phân phối hoàn toàn được điều khiển bởi biến môi trường, được đánh giá theo thứ tự ưu tiên cố định. Cả bốn class SDK dành riêng cho từng nhà cung cấp đều được ép kiểu sang `Anthropic` thông qua `as unknown as Anthropic`. Bình luận trong mã nguồn thẳng thắn một cách thú vị: "we have always been lying about the return type." Việc xóa kiểu có chủ ý này có nghĩa là mọi người dùng đều thấy một giao diện thống nhất. Phần còn lại của codebase không bao giờ phân nhánh theo nhà cung cấp.

Mỗi SDK nhà cung cấp được import động -- `AnthropicBedrock`, `AnthropicFoundry`, `AnthropicVertex` là các module nặng với cây phụ thuộc riêng của chúng. Import động đảm bảo các nhà cung cấp không được sử dụng sẽ không bao giờ được tải.

Việc lựa chọn nhà cung cấp được xác định khi khởi động và lưu trữ trong bootstrap `STATE`. Query loop không bao giờ kiểm tra nhà cung cấp nào đang hoạt động. Chuyển từ Direct API sang Bedrock là thay đổi cấu hình, không phải thay đổi mã.

### Wrapper buildFetch

Mọi fetch gửi đi đều được bọc để chèn header `x-client-request-id` -- một UUID được tạo cho mỗi request. Khi một request timeout, server không bao giờ gán request ID cho phản hồi. Nếu không có client-side ID, nhóm API không thể liên kết timeout với log phía server. Header này lấp đầy khoảng trống đó. Nó chỉ được gửi đến các endpoint Anthropic first-party -- các nhà cung cấp bên thứ ba có thể từ chối các header không xác định.

---

## Xây Dựng System Prompt

System prompt là artifact nhạy cảm nhất với cache trong toàn bộ hệ thống. API của Claude cung cấp server-side prompt caching: các tiền tố prompt giống hệt nhau giữa các request có thể được cache, tiết kiệm cả độ trễ lẫn chi phí. Một cuộc hội thoại 200K token có thể có 50-70K token giống với lần trước. Phá vỡ cache đó buộc server phải xử lý lại tất cả.

### Dấu Phân Cách Động (Dynamic Boundary Marker)

Prompt được xây dựng dưới dạng một mảng các section chuỗi với một đường phân chia quan trọng:

```mermaid
flowchart TD
    subgraph Static["Nội dung tĩnh (cacheScope: global)"]
        direction TB
        S1["Định danh & giới thiệu"]
        S2["Quy tắc hành vi hệ thống"]
        S3["Hướng dẫn thực hiện nhiệm vụ"]
        S4["Hướng dẫn hành động"]
        S5["Hướng dẫn sử dụng tool"]
        S6["Giọng điệu & phong cách"]
        S7["Hiệu quả đầu ra"]
    end

    B["=== DYNAMIC BOUNDARY ==="]

    subgraph Dynamic["Nội dung động (theo session)"]
        direction TB
        D1["Hướng dẫn session"]
        D2["Memory (CLAUDE.md)"]
        D3["Thông tin môi trường"]
        D4["Tùy chọn ngôn ngữ"]
        D5["Hướng dẫn MCP (NGUY HIỂM: không được cache)"]
        D6["Phong cách đầu ra"]
    end

    Static --> B --> Dynamic

    style B fill:#f99,stroke:#333,color:#000
    style Static fill:#dfd,stroke:#333
    style Dynamic fill:#ddf,stroke:#333
```

Mọi thứ trước ranh giới đều giống hệt nhau giữa các session, người dùng và tổ chức -- nó nhận được tầng cache phía server cao nhất. Mọi thứ sau đó chứa nội dung dành riêng cho người dùng và giảm xuống caching theo session.

Quy ước đặt tên cho các section có chủ ý gây chú ý. Thêm một section mới yêu cầu lựa chọn giữa `systemPromptSection` (an toàn, được cache) và `DANGEROUS_uncachedSystemPromptSection` (phá vỡ cache, cần chuỗi lý do). Tham số `_reason` không được sử dụng trong runtime nhưng đóng vai trò như tài liệu bắt buộc -- mỗi section phá vỡ cache mang theo lý giải của nó trong mã nguồn.

### Vấn đề 2^N

Một bình luận trong `prompts.ts` giải thích tại sao các section có điều kiện phải đặt sau ranh giới:

> Each conditional here is a runtime bit that would otherwise multiply the Blake2b prefix hash variants (2^N).

Mỗi điều kiện boolean trước ranh giới nhân đôi số lượng các mục cache toàn cục duy nhất. Ba điều kiện tạo ra 8 biến thể; năm điều kiện tạo ra 32. Các section tĩnh cố tình không có điều kiện. Feature flag compile-time (được bundler giải quyết) được chấp nhận trước ranh giới. Kiểm tra runtime (đây có phải Haiku không? người dùng có chế độ tự động không?) phải đặt sau đó.

Đây là loại ràng buộc không thấy được cho đến khi bạn vi phạm nó. Một kỹ sư với ý định tốt thêm một section được kiểm soát bởi user-setting trước ranh giới có thể âm thầm phân mảnh global cache và nhân đôi chi phí xử lý prompt của toàn hệ thống.

---

## Streaming

### SSE Thô Thay Vì Các Abstraction SDK

Triển khai streaming sử dụng `Stream<BetaRawMessageStreamEvent>` thô thay vì `BetaMessageStream` cấp cao hơn của SDK. Lý do: `BetaMessageStream` gọi `partialParse()` trên mọi sự kiện `input_json_delta`. Đối với các tool call với đầu vào JSON lớn (chỉnh sửa file với hàng trăm dòng), điều này phân tích lại chuỗi JSON đang phát triển từ đầu với mỗi chunk -- hành vi O(n^2). Claude Code tự xử lý việc tích lũy đầu vào tool, vì vậy việc phân tích một phần là lãng phí thuần túy.

### Watchdog Nhàn Rỗi (Idle Watchdog)

Các kết nối TCP có thể chết mà không có thông báo. Server có thể gặp sự cố, load balancer có thể âm thầm hủy kết nối, hoặc proxy doanh nghiệp có thể timeout. Timeout request của SDK chỉ bao gồm fetch ban đầu -- một khi HTTP 200 đến, timeout được thỏa mãn. Nếu streaming body dừng lại, không có gì bắt được nó.

Watchdog: một `setTimeout` được reset trên mỗi chunk nhận được. Nếu không có chunk nào đến trong 90 giây, stream bị hủy và hệ thống chuyển sang thử lại không streaming. Một cảnh báo được kích hoạt ở mốc 45 giây. Khi watchdog kích hoạt, nó ghi lại sự kiện với client request ID để tương quan.

### Dự Phòng Không Streaming

Khi streaming thất bại giữa chừng (lỗi mạng, trì hoãn, cắt ngắn), hệ thống chuyển sang cuộc gọi `messages.create()` đồng bộ. Điều này xử lý các lỗi proxy nơi proxy trả về HTTP 200 với nội dung không phải SSE, hoặc cắt ngắn SSE stream giữa chừng.

Dự phòng có thể bị vô hiệu hóa khi streaming tool execution đang hoạt động, vì dự phòng sẽ thực thi lại toàn bộ request và có khả năng chạy tool hai lần.

---

## Hệ Thống Prompt Cache

### Ba Tầng

Prompt caching hoạt động ở ba cấp độ:

**Ephemeral cache** (mặc định): Caching theo session với TTL do server xác định (~5 phút). Tất cả người dùng đều nhận được điều này.

**TTL 1 giờ**: Người dùng đủ điều kiện nhận caching mở rộng. Điều kiện được xác định theo trạng thái đăng ký và được chốt trong bootstrap state -- sticky latch `promptCache1hEligible` từ Chapter 3 đảm bảo việc vượt hạn mức giữa session không thay đổi TTL.

**Phạm vi toàn cục (Global scope)**: Các mục cache của system prompt được chia sẻ qua session và tổ chức. Các phần tĩnh của prompt giống hệt nhau cho tất cả người dùng Claude Code, vì vậy một bản sao được cache duy nhất phục vụ tất cả. Global scope bị vô hiệu hóa khi có MCP tool, vì định nghĩa MCP tool dành riêng cho người dùng và sẽ phân mảnh cache thành hàng triệu tiền tố duy nhất.

### Sticky Latch Trong Thực Tiễn

Năm sticky latch từ Chapter 3 được đánh giá ở đây, trong quá trình xây dựng request. Mỗi latch bắt đầu là `null` và, một khi được đặt thành `true`, vẫn là `true` trong suốt session. Bình luận phía trên khối latch rất chính xác: "Sticky-on latches for dynamic beta headers. Each header, once first sent, keeps being sent for the rest of the session so mid-session toggles don't change the server-side cache key and bust ~50-70K tokens."

Xem Chapter 3, Section 3.1 để biết giải thích đầy đủ về mẫu latch, năm latch cụ thể, và lý do tại sao việc luôn gửi tất cả header không phải là giải pháp đúng.

---

## Generator queryModel

Hàm `queryModel()` là một async generator (~700 dòng) điều phối toàn bộ vòng đời API call. Nó yield các đối tượng `StreamEvent`, `AssistantMessage` và `SystemAPIErrorMessage`.

Quá trình lắp ráp request tuân theo một trình tự được sắp xếp cẩn thận:

1. **Kiểm tra kill switch** -- van an toàn cho tầng mô hình đắt nhất
2. **Lắp ráp beta header** -- dành riêng cho mô hình, với sticky latch được áp dụng
3. **Xây dựng tool schema** -- song song qua `Promise.all()`, các tool bị trì hoãn được loại trừ cho đến khi được phát hiện
4. **Chuẩn hóa message** -- sửa lỗi ghép cặp tool_use/tool_result mồ côi, loại bỏ media thừa, xóa các block cũ
5. **Xây dựng khối system prompt** -- phân chia tại ranh giới động, gán phạm vi cache
6. **Streaming được bọc retry** -- xử lý 529 (quá tải), model fallback, hạ cấp thinking, làm mới OAuth

### Giới Hạn Token Đầu Ra

Giới hạn đầu ra mặc định là 8.000 token, không phải 32K hay 64K thông thường. Dữ liệu sản xuất cho thấy p99 đầu ra là 4.911 token -- giới hạn tiêu chuẩn dự trữ quá mức từ 8-16 lần. Khi một phản hồi chạm giới hạn (<1% request), nó nhận một lần thử lại sạch ở 64K. Điều này tiết kiệm chi phí đáng kể ở quy mô fleet.

### Xử Lý Lỗi và Retry

Hàm `withRetry()` tự nó là một async generator yield các sự kiện `SystemAPIErrorMessage` để UI có thể hiển thị trạng thái retry. Các chiến lược retry:

- **529 (quá tải)**: Chờ và thử lại, tùy chọn hạ cấp fast mode
- **Model fallback**: Mô hình chính thất bại, thử fallback (ví dụ: Opus sang Sonnet)
- **Hạ cấp thinking**: Tràn context window kích hoạt giảm thinking budget
- **OAuth 401**: Làm mới token và thử lại một lần

Mẫu generator có nghĩa là tiến trình retry ("Server overloaded, retrying in 5s...") xuất hiện như một phần tự nhiên của event stream, không phải là thông báo side-channel.

---

## Áp Dụng Thực Tiễn

**Coi prompt caching là ràng buộc kiến trúc, không phải tính năng có thể bật/tắt.** Hầu hết các ứng dụng LLM "bật" caching. Claude Code coi nó là một ràng buộc thiết kế định hình thứ tự prompt, memoization section, header latching và quản lý cấu hình. Sự khác biệt giữa một prompt được cấu trúc tốt (cache hit trên 50K token) và một prompt được cấu trúc kém (xử lý lại toàn bộ mỗi lần) là đòn bẩy chi phí lớn nhất trong hệ thống.

**Sử dụng quy ước đặt tên DANGEROUS cho các lối thoát tốn kém.** Khi một codebase có một bất biến dễ vi phạm vô tình, việc đặt tên lối thoát với tiền tố nổi bật làm được ba điều: làm cho các vi phạm hiển thị trong code review, buộc phải có tài liệu (tham số lý do bắt buộc), và tạo ra ma sát tâm lý hướng về giá trị mặc định an toàn. Điều này tổng quát hóa ngoài caching sang bất kỳ thao tác nào có chi phí vô hình.

**Xây dựng streaming với watchdog, không chỉ timeout.** Timeout request của SDK được thỏa mãn khi HTTP 200, nhưng response body có thể ngừng đến bất cứ lúc nào. Một `setTimeout` được reset trên mỗi chunk bắt được điều này. Dự phòng không streaming xử lý các chế độ lỗi proxy (HTTP 200 với nội dung không phải SSE, cắt ngắn giữa stream) phổ biến hơn bạn mong đợi trong môi trường doanh nghiệp.

**Làm cho các chiến lược retry dựa trên yield, không phải exception.** Bằng cách làm cho wrapper retry là một async generator yield các sự kiện trạng thái, caller hiển thị tiến trình retry như một phần tự nhiên của event stream. Mẫu model fallback (Opus thất bại, thử Sonnet) đặc biệt hữu ích cho khả năng phục hồi sản xuất.

**Tách biệt fast path khỏi full pipeline.** Không phải mọi API call đều cần tìm kiếm tool, tích hợp advisor, thinking budget, và cơ sở hạ tầng streaming. Hàm `queryHaiku()` của Claude Code cung cấp một đường dẫn đơn giản hóa cho các thao tác nội bộ (nén, phân loại) bỏ qua tất cả các mối quan tâm agentic. Một hàm riêng biệt với giao diện đơn giản hóa ngăn chặn sự rò rỉ độ phức tạp vô tình.

---

## Nhìn Về Phía Trước

Tầng API nằm ở nền tảng của mọi thứ tiếp theo. Chapter 5 sẽ cho thấy cách query loop sử dụng streaming response để điều khiển việc thực thi tool -- bao gồm cả cách các tool bắt đầu thực thi trước khi mô hình hoàn thành phản hồi của nó. Chapter 6 sẽ giải thích cách hệ thống nén (compaction) bảo toàn hiệu quả cache khi các cuộc hội thoại tiếp cận giới hạn context. Chapter 7 sẽ cho thấy cách mỗi luồng agent nhận được mảng message và chuỗi request riêng của mình.

Tất cả các hệ thống đó kế thừa các ràng buộc được thiết lập ở đây: tính ổn định cache như một bất biến kiến trúc, tính trong suốt của nhà cung cấp thông qua client factory, và cấu hình ổn định theo session thông qua hệ thống latch. Tầng API không chỉ gửi request -- nó định nghĩa các quy tắc mà mọi hệ thống khác hoạt động theo.
