# Chapter 17: Hiệu Suất -- Từng Mili Giây và Token Đều Quan Trọng

## Cẩm Nang Của Kỹ Sư Lành Nghề

Tối ưu hóa hiệu suất trong một hệ thống tác nhân (agentic system) không phải là một vấn đề. Đó là năm vấn đề:

1. **Độ trễ khởi động (Startup latency)** -- thời gian từ khi nhấn phím đến đầu ra hữu ích đầu tiên. Người dùng bỏ qua các công cụ cảm thấy chậm khi khởi động.
2. **Hiệu quả token** -- tỷ lệ cửa sổ ngữ cảnh (context window) được tiêu thụ bởi nội dung hữu ích so với chi phí phụ (overhead). Cửa sổ ngữ cảnh là tài nguyên bị hạn chế nhất.
3. **Chi phí API** -- số tiền mỗi lượt. Prompt caching có thể giảm điều này xuống 90%, nhưng chỉ khi hệ thống duy trì tính ổn định cache qua các lượt.
4. **Thông lượng render** -- số khung hình mỗi giây trong quá trình streaming output. Chapter 13 đã đề cập đến kiến trúc render; chương này đề cập đến các phép đo hiệu suất và tối ưu hóa giữ cho nó nhanh.
5. **Tốc độ tìm kiếm** -- thời gian để tìm một tệp trong codebase 270,000 đường dẫn trên mỗi lần nhấn phím.

Claude Code tấn công tất cả năm vấn đề với các kỹ thuật từ hiển nhiên (memoization) đến tinh tế (bitmap 26-bit để lọc trước fuzzy search). Một lưu ý về phương pháp: đây không phải là các tối ưu hóa lý thuyết. Claude Code được triển khai với hơn 50 checkpoint đo hiệu suất khởi động, lấy mẫu 100% ở người dùng nội bộ và 0,5% ở người dùng bên ngoài. Mọi tối ưu hóa dưới đây đều được thúc đẩy bởi dữ liệu từ công cụ đo lường này, không phải bởi trực giác.

---

## Tiết Kiệm Mili Giây Khi Khởi Động

### Song Song Hóa I/O Ở Cấp Module

Entry point `main.tsx` cố ý vi phạm "không có side effect ở cấp module scope":

```typescript
profileCheckpoint('main_tsx_entry');
startMdmRawRead();       // khởi chạy các tiến trình con plutil/reg-query
startKeychainPrefetch();  // khởi chạy song song cả hai lần đọc keychain macOS
```

Hai mục keychain macOS sẽ tốn ~65ms nếu spawn tuần tự đồng bộ. Bằng cách khởi chạy cả hai như promise fire-and-forget ở cấp module, chúng thực thi song song với ~135ms tải module trong khi CPU vốn sẽ nhàn rỗi.

### Kết Nối Trước API

`apiPreconnect.ts` gửi một yêu cầu `HEAD` đến Anthropic API trong quá trình khởi tạo, chồng lấp bắt tay TCP+TLS (100-200ms) với công việc thiết lập. Ở chế độ tương tác, sự chồng lấp là không giới hạn -- kết nối được làm ấm trong khi người dùng gõ phím. Yêu cầu được gửi sau `applyExtraCACertsFromConfig()` và `configureGlobalAgents()` để kết nối được làm ấm sử dụng đúng cấu hình transport.

### Đường Dẫn Nhanh Dispatch và Import Trì Hoãn

CLI entry point chứa các đường trả về sớm cho các lệnh con chuyên biệt -- `claude mcp` không bao giờ tải React REPL, `claude daemon` không bao giờ tải hệ thống tool. Các module nặng được tải qua `import()` động chỉ khi cần: OpenTelemetry (~400KB + ~700KB gRPC), ghi nhật ký sự kiện, hộp thoại lỗi, upstream proxy. `LazySchema` trì hoãn việc xây dựng Zod schema đến lần xác thực đầu tiên, đẩy chi phí qua thời điểm khởi động.

---

## Tiết Kiệm Token Trong Cửa Sổ Ngữ Cảnh

### Đặt Chỗ Slot: Mặc Định 8K, Nâng Lên 64K

Tối ưu hóa đơn lẻ có tác động lớn nhất:

Đặt chỗ slot đầu ra mặc định là 8.000 token, nâng lên 64.000 khi bị cắt ngắn. API đặt chỗ dung lượng `max_output_tokens` cho phản hồi của model. Giá trị mặc định của SDK là 32K-64K, nhưng dữ liệu thực tế cho thấy độ dài đầu ra p99 là 4.911 token. Mặc định đặt chỗ quá mức 8-16 lần, lãng phí 24.000-59.000 token mỗi lượt. Claude Code giới hạn ở 8K và thử lại ở 64K khi bị cắt ngắn hiếm gặp (<1% yêu cầu). Đối với cửa sổ 200K, đây là cải thiện 12-28% trong ngữ cảnh có thể sử dụng -- miễn phí.

### Ngân Sách Kết Quả Tool

| Giới hạn | Giá trị | Mục đích |
|-------|-------|---------|
| Ký tự mỗi tool | 50.000 | Kết quả được lưu vào đĩa khi vượt quá |
| Token mỗi tool | 100.000 | Giới hạn trên ~400KB văn bản |
| Tổng hợp mỗi thông điệp | 200.000 ký tự | Ngăn N tool song song làm vỡ ngân sách trong một lượt |

Tổng hợp mỗi thông điệp là điểm mấu chốt. Nếu không có nó, "đọc tất cả tệp trong src/" có thể tạo ra 10 lần đọc song song, mỗi lần trả về 40K ký tự.

### Kích Thước Cửa Sổ Ngữ Cảnh

Cửa sổ 200K-token mặc định có thể mở rộng lên 1M qua hậu tố `[1m]` trên tên model hoặc xử lý thử nghiệm. Khi mức sử dụng tiếp cận giới hạn, một hệ thống compaction 4 lớp dần dần tóm tắt nội dung cũ hơn. Đếm token được neo trên trường `usage` thực tế của API, không phải ước tính phía client -- tính đến tín dụng prompt caching, thinking token, và các biến đổi phía server.

---

## Tiết Kiệm Chi Phí Cho Lời Gọi API

### Kiến Trúc Prompt Cache

```mermaid
graph LR
    subgraph "Cấu Trúc Prompt (ổn định trước, dễ thay đổi sau)"
        A["Danh tính CLI, hướng dẫn tool,<br/>quy tắc phong cách code<br/><b>Có thể cache toàn cầu</b>"]
        B["__DYNAMIC_BOUNDARY__"]
        C["Ngày, tệp bộ nhớ,<br/>CLAUDE.md, tùy chọn đầu ra<br/><b>Mỗi session</b>"]
        D["Lịch sử hội thoại<br/><b>Tăng mỗi lượt</b>"]
        E["Kết quả tool<br/><b>Dễ thay đổi</b>"]
    end

    A --> B --> C --> D --> E

    HIT["Cache trúng<br/>Giảm giá 90%"] -.->|"bao phủ tiền tố ổn định"| A
    MISS["Cache trượt<br/>Giá đầy đủ"] -.->|"mọi thứ sau thay đổi"| E

    style A fill:#c8e6c9
    style B fill:#fff9c4
    style E fill:#ffcdd2
```

Prompt cache của Anthropic hoạt động dựa trên khớp tiền tố chính xác. Nếu một token thay đổi giữa tiền tố, mọi thứ phía sau là cache miss. Claude Code cấu trúc toàn bộ prompt sao cho phần ổn định đến trước và phần dễ thay đổi đến sau.

Khi `shouldUseGlobalCacheScope()` trả về true, các mục system prompt trước ranh giới động nhận `scope: 'global'` -- hai người dùng chạy cùng phiên bản Claude Code chia sẻ cache tiền tố. Global scope bị vô hiệu hóa khi có MCP tool vì schema MCP theo từng người dùng.

### Trường Sticky Latch

Năm trường boolean sử dụng pattern "sticky-on" -- một khi đã true, chúng giữ nguyên true trong suốt session:

| Trường Latch | Điều Nó Ngăn Chặn |
|-------------|-----------------|
| `promptCache1hEligible` | Lật overage giữa session thay đổi TTL cache |
| `afkModeHeaderLatched` | Shift+Tab toggle phá vỡ cache |
| `fastModeHeaderLatched` | Cooldown vào/ra double-bust cache |
| `cacheEditingHeaderLatched` | Toggle cấu hình giữa session phá vỡ cache |
| `thinkingClearLatched` | Lật chế độ thinking sau khi đã xác nhận cache miss |

Mỗi latch tương ứng với một header hoặc tham số mà, nếu thay đổi giữa session, sẽ phá vỡ ~50.000-70.000 token của prompt được cache. Các latch hy sinh khả năng toggle giữa session để bảo toàn cache.

### Memoize Ngày Session

```typescript
const getSessionStartDate = memoize(getLocalISODate)
```

Nếu không có điều này, ngày sẽ thay đổi vào lúc nửa đêm, phá vỡ toàn bộ tiền tố được cache. Một ngày cũ là mang tính thẩm mỹ; phá vỡ cache xử lý lại toàn bộ hội thoại.

### Memoize Section

Các section system prompt sử dụng cache hai tầng. Hầu hết nội dung sử dụng `systemPromptSection(name, compute)`, được cache cho đến `/clear` hoặc `/compact`. Lựa chọn cực đoan `DANGEROUS_uncachedSystemPromptSection(name, compute, reason)` tính toán lại mỗi lượt -- quy ước đặt tên buộc các lập trình viên phải ghi lại TẠI SAO việc phá cache là cần thiết.

---

## Tiết Kiệm CPU Khi Render

Chapter 13 đã đề cập đến kiến trúc render chi tiết -- các typed array dạng gói, pool-based interning, double buffering, và cell-level diffing. Ở đây chúng ta tập trung vào các phép đo hiệu suất và hành vi thích nghi giữ cho nó nhanh.

Terminal renderer giới hạn ở 60fps qua `throttle(deferredRender, FRAME_INTERVAL_MS)`. Khi terminal bị mờ (blurred), khoảng cách tăng lên 30fps. Các khung drain cuộn chạy ở một phần tư khoảng cách để đạt tốc độ cuộn tối đa. Throttling thích nghi này đảm bảo render không bao giờ tiêu thụ nhiều CPU hơn mức cần thiết.

React Compiler (`react/compiler-runtime`) tự động memoize render component trong toàn bộ codebase. `useMemo` và `useCallback` thủ công dễ xảy ra lỗi; compiler làm đúng theo cấu trúc. Các đối tượng đã đóng băng được cấp phát trước (`Object.freeze()`) loại bỏ các cấp phát cho các giá trị đường render phổ biến -- một cấp phát được tiết kiệm mỗi khung trong chế độ alt-screen cộng lại qua hàng nghìn khung.

Để biết chi tiết đầy đủ về pipeline render -- hệ thống interning `CharPool`/`StylePool`/`HyperlinkPool`, tối ưu blit, theo dõi hình chữ nhật tổn hại, component OffscreenFreeze -- xem Chapter 13.

---

## Tiết Kiệm Bộ Nhớ và Thời Gian Trong Tìm Kiếm

Fuzzy file search chạy trên mỗi lần nhấn phím, tìm kiếm trong 270.000+ đường dẫn. Ba lớp tối ưu hóa giữ nó dưới vài mili giây.

### Bộ Lọc Trước Bitmap

Mỗi đường dẫn được đánh chỉ mục nhận một bitmap 26-bit của các chữ thường mà nó chứa:

```typescript
// Pseudocode -- minh họa khái niệm bitmap 26-bit
function buildCharBitmap(filepath: string): number {
  let mask = 0
  for (const ch of filepath.toLowerCase()) {
    const code = ch.charCodeAt(0)
    if (code >= 97 && code <= 122) mask |= 1 << (code - 97)
  }
  return mask  // Mỗi bit đại diện cho sự có mặt của a-z
}
```

Tại thời điểm tìm kiếm: `if ((charBits[i] & needleBitmap) !== needleBitmap) continue`. Bất kỳ đường dẫn nào thiếu một chữ cái của truy vấn sẽ thất bại ngay lập tức -- một so sánh số nguyên, không có thao tác chuỗi. Tỷ lệ từ chối: ~10% cho truy vấn rộng như "test," 90%+ cho truy vấn với chữ cái hiếm. Chi phí: 4 byte mỗi đường dẫn, ~1MB cho 270.000 đường dẫn.

### Từ Chối Giới Hạn Điểm và Quét indexOf Kết Hợp

Các đường dẫn vượt qua bitmap phải đối mặt với kiểm tra giới hạn điểm trước khi tính điểm boundary/camelCase đắt tiền. Nếu điểm tốt nhất có thể không vượt được ngưỡng top-K hiện tại, đường dẫn bị bỏ qua.

Việc khớp thực tế kết hợp tìm vị trí với tính toán gap/consecutive bonus sử dụng `String.indexOf()`, được SIMD-accelerated trong cả JSC (Bun) và V8 (Node). Tìm kiếm được tối ưu hóa của engine nhanh hơn đáng kể so với vòng lặp ký tự thủ công.

### Đánh Chỉ Mục Async với Khả Năng Truy Vấn Một Phần

Đối với các codebase lớn, `loadFromFileListAsync()` nhường cho event loop mỗi ~4ms công việc (dựa trên thời gian, không phải số lần đếm -- thích nghi với tốc độ máy). Nó trả về hai promise: `queryable` (giải quyết ở chunk đầu tiên, cho phép kết quả một phần ngay lập tức) và `done` (chỉ mục đầy đủ hoàn chỉnh). Người dùng có thể bắt đầu tìm kiếm trong vòng 5-10ms kể từ khi danh sách tệp trở nên khả dụng.

Kiểm tra nhường sử dụng `(i & 0xff) === 0xff` -- modulo-256 không nhánh để phân bổ chi phí của `performance.now()`.

---

## Truy Vấn Phụ Liên Quan Bộ Nhớ

Một tối ưu hóa nằm ở giao điểm của hiệu quả token và chi phí API. Như được mô tả trong Chapter 11, hệ thống bộ nhớ (memory system) sử dụng một lời gọi model Sonnet nhẹ -- không phải model Opus chính -- để chọn các tệp bộ nhớ nào cần đưa vào. Chi phí (256 token đầu ra tối đa trên model nhanh) là không đáng kể so với các token được tiết kiệm bằng cách không đưa vào các tệp bộ nhớ không liên quan. Một bộ nhớ 2.000-token không liên quan tốn nhiều hơn trong ngữ cảnh bị lãng phí so với chi phí truy vấn phụ trong lời gọi API.

---

## Thực Thi Tool Đầu Cơ

`StreamingToolExecutor` bắt đầu thực thi tool khi chúng stream vào, trước khi phản hồi đầy đủ hoàn tất. Các tool chỉ đọc (Glob, Grep, Read) có thể thực thi song song; các tool ghi yêu cầu truy cập độc quyền. Hàm `partitionToolCalls()` nhóm các tool an toàn liên tiếp thành các batch: [Read, Read, Grep, Edit, Read, Read] trở thành ba batch -- [Read, Read, Grep] song song, [Edit] tuần tự, [Read, Read] song song.

Kết quả luôn được xuất theo thứ tự tool gốc để lý luận model mang tính xác định. Một sibling abort controller hủy các tiến trình con song song khi một Bash tool gặp lỗi, ngăn lãng phí tài nguyên.

---

## Streaming và Raw API

Claude Code sử dụng streaming API thuần thay vì helper `BetaMessageStream` của SDK. Helper gọi `partialParse()` trên mỗi `input_json_delta` -- O(n^2) theo độ dài đầu vào tool. Claude Code tích lũy chuỗi thô và parse một lần khi block hoàn tất.

Một streaming watchdog (`CLAUDE_STREAM_IDLE_TIMEOUT_MS`, mặc định 90 giây) hủy bỏ và thử lại nếu không có chunk nào đến, với dự phòng sang `messages.create()` không streaming khi proxy thất bại.

---

## Áp Dụng Điều Này: Hiệu Suất Cho Hệ Thống Tác Nhân

**Kiểm tra ngân sách cửa sổ ngữ cảnh của bạn.** Khoảng cách giữa đặt chỗ `max_output_tokens` và độ dài đầu ra p99 thực tế của bạn là ngữ cảnh bị lãng phí. Đặt mặc định chặt chẽ và nâng cấp khi bị cắt ngắn.

**Thiết kế cho tính ổn định cache.** Mọi trường trong prompt của bạn đều ổn định hoặc dễ thay đổi. Đặt ổn định trước, dễ thay đổi sau. Coi bất kỳ thay đổi nào giữa cuộc hội thoại đối với tiền tố ổn định là một lỗi có chi phí bằng tiền.

**Song song hóa I/O khởi động.** Tải module là CPU-bound. Đọc keychain và bắt tay mạng là I/O-bound. Khởi chạy I/O trước khi import.

**Sử dụng bộ lọc trước bitmap để tìm kiếm.** Một bộ lọc trước rẻ từ chối 10-90% ứng viên trước khi tính điểm đắt tiền là một lợi ích đáng kể với 4 byte mỗi mục.

**Đo lường ở nơi quan trọng.** Claude Code có hơn 50 checkpoint khởi động, lấy mẫu 100% nội bộ và 0,5% bên ngoài. Công việc hiệu suất không có phép đo là đoán mò.

---

Một nhận xét cuối cùng: hầu hết những tối ưu hóa này không phức tạp về mặt thuật toán. Bộ lọc trước bitmap, circular buffer, memoization, interning -- đây là những kiến thức cơ bản của khoa học máy tính. Sự tinh tế nằm ở chỗ biết nơi áp dụng chúng. Profiler khởi động cho bạn biết nơi các mili giây đang ở. Trường usage API cho bạn biết nơi các token đang ở. Tỷ lệ cache trúng cho bạn biết nơi tiền đang ở. Đo lường trước, tối ưu hóa sau, luôn luôn.
