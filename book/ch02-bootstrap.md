# Chương 2: Khởi động Nhanh — Pipeline Bootstrap

Nếu Chương 1 cho bạn bản đồ kiến trúc của Claude Code, chương này cho bạn con đường nó đi để đạt đến trạng thái hoạt động. Mọi thành phần từ sáu abstraction — vòng lặp query, hệ thống tool, các tầng state, hook, memory — phải được khởi tạo trước khi người dùng thấy con trỏ. Ngân sách cho tất cả: 300 mili giây.

Ba trăm mili giây là ngưỡng mà con người cảm nhận một công cụ là tức thì. Vượt qua nó, CLI sẽ cảm thấy chậm chạp. Bỏ lỡ quá nhiều, các lập trình viên ngừng dùng nó. Mọi thứ trong chương này tồn tại để ở dưới ngưỡng đó.

Bootstrap phải hoàn thành bốn việc: xác thực môi trường, thiết lập ranh giới bảo mật, cấu hình tầng giao tiếp, và render UI. Nó phải làm cả bốn trong dưới 300ms. Cái nhìn sâu sắc kiến trúc là bốn công việc này có thể được chồng lấp một phần, sắp xếp cẩn thận, và cắt giảm quyết liệt để vừa vào một ngân sách cảm thấy không thể với hệ thống phức tạp như vậy.

Một lưu ý về phương pháp: các timestamp trong chương này là xấp xỉ, được rút ra từ các checkpoint profiling của chính codebase. Chúng đại diện cho thời gian khởi động ấm (warm-start) điển hình trên phần cứng hiện đại. Khởi động lạnh (cold start) chậm hơn. Các con số tuyệt đối quan trọng ít hơn cấu trúc tương đối: thao tác nào chồng lấp, thao tác nào chặn, và thao tác nào bị trì hoãn.

---

## Hình dạng của Pipeline

Pipeline khởi động nằm trong năm file, được thực thi theo thứ tự. Mỗi file thu hẹp phạm vi những gì hệ thống cần làm tiếp theo:

```mermaid
flowchart TD
    CLI["cli.tsx<br/>Điều phối fast-path"] -->|không phải fast path| Main["main.tsx<br/>I/O cấp module (subprocess, keychain)"]
    Main --> Init["init.ts<br/>Phân tích args, ranh giới tin cậy, init()"]
    Init --> Setup["setup.ts<br/>Lệnh, agent, hook, plugin"]
    Setup --> Launch["replLauncher.ts<br/>Bảy đường khởi chạy hội tụ"]
    Launch --> REPL["REPL đang chạy"]

    style CLI fill:#f9f,stroke:#333
    style REPL fill:#9f9,stroke:#333
```

Mỗi file thực hiện lượng công việc tối thiểu cần thiết trước khi chuyển quyền kiểm soát cho file tiếp theo. `cli.tsx` cố gắng thoát trước khi import bất cứ thứ gì nặng. `main.tsx` kích hoạt các thao tác chậm như side effect trong quá trình đánh giá import. `init.ts` giải quyết cấu hình và thiết lập ranh giới tin cậy. `setup.ts` đăng ký các khả năng. `replLauncher.ts` chọn điểm vào phù hợp và khởi động UI.

Ba chiến lược song song hóa làm cho điều này nhanh:

1. **Điều phối subprocess cấp module.** Kích hoạt đọc keychain và MDM như side effect *trong quá trình đánh giá import*. Các subprocess chạy trong khi ~135ms còn lại của các static import được tải.
2. **Promise song song trong setup.** Liên kết socket, chụp ảnh hook, tải lệnh, và tải định nghĩa agent đều chạy đồng thời.
3. **Prefetch trì hoãn sau render.** Mọi thứ người dùng không cần trước khi gõ tin nhắn đầu tiên — trạng thái git, khả năng model, thông tin xác thực AWS — chạy sau khi prompt hiển thị.

Một chiến lược thứ tư ít được nhìn thấy nhưng quan trọng không kém: **dynamic import để trì hoãn đánh giá module**. Codebase dùng `await import('./module.js')` ở ít nhất một chục nơi để tránh tải code cho đến khi cần thiết. OpenTelemetry (400KB + 700KB gRPC) chỉ tải khi telemetry khởi tạo. Các React component chỉ tải khi render. Mỗi dynamic import đánh đổi độ trễ cold-path (lần dùng đầu tiên kích hoạt đánh giá module) lấy tốc độ hot-path (khởi động không trả giá cho các module có thể không bao giờ dùng).

---

## Giai đoạn 0: Điều phối Fast-Path (cli.tsx)

File đầu tiên mà process vào, `cli.tsx`, có một công việc: xác định liệu pipeline bootstrap đầy đủ có cần thiết không. Nhiều lời gọi — `claude --version`, `claude --help`, `claude mcp list` — cần một câu trả lời cụ thể và không có gì khác. Tải React, khởi tạo telemetry, đọc keychain, và thiết lập hệ thống tool sẽ là lãng phí thuần túy.

Pattern là: kiểm tra `argv`, dynamic import chỉ handler bạn cần, và thoát trước khi phần còn lại của hệ thống tải.

```typescript
// Pseudocode cho pattern fast-path
if (args.length === 1 && args[0] === '--version') {
  const { printVersion } = await import('./commands/version.js')
  await printVersion()
  process.exit(0)
}
```

Có khoảng một chục fast path bao gồm phiên bản, help, cấu hình, quản lý MCP server, và kiểm tra cập nhật. Các chi tiết cụ thể không quan trọng — pattern mới quan trọng. Mỗi path dynamic import chính xác một module, gọi một hàm, và thoát. Phần còn lại của codebase không bao giờ tải.

Đây là trường hợp đầu tiên của một nguyên tắc lặp lại suốt bootstrap: **làm ít hơn bằng cách biết nhiều hơn về ý định**. Mảng argv tiết lộ ý định của người dùng. Nếu ý định hẹp, con đường thực thi cũng nên hẹp.

Nếu không có fast path nào khớp, `cli.tsx` chuyển sang import đầy đủ `main.tsx`, và khởi động thực sự bắt đầu.

---

## Giai đoạn 1: I/O Cấp Module (main.tsx)

Khi `main.tsx` được import, các side effect cấp module của nó kích hoạt trong quá trình đánh giá — trước khi bất kỳ hàm nào trong file được gọi. Đây là kỹ thuật quan trọng nhất về hiệu năng trong toàn bộ bootstrap:

```typescript
// Những thứ này chạy lúc import, không phải lúc gọi
const mdmPromise = startMDMSubprocess()
const keychainPromise = readKeychainCredentials()
```

Trong khi JavaScript engine đánh giá phần còn lại của `main.tsx` và các import bắc cầu của nó (~138ms đánh giá module), hai promise này đã đang chạy. Subprocess MDM (Mobile Device Management) kiểm tra các chính sách bảo mật tổ chức. Đọc keychain lấy thông tin xác thực được lưu trữ. Cả hai đều là các thao tác I/O-bound mà nếu không sẽ tuần tự hóa trên critical path.

Cái nhìn sâu sắc: đánh giá module không phải là thời gian nhàn rỗi — đó là thời gian bạn có thể chồng lấp với I/O. Đến khi các hàm được xuất của `main.tsx` được gọi lần đầu, những promise này thường đã được giải quyết.

Kỹ thuật này yêu cầu tắt các quy tắc ESLint top-level-await và side-effect-in-module-scope trong các file liên quan. Codebase có một quy tắc ESLint tùy chỉnh dành riêng cho các pattern truy cập `process.env` cho phép side effect có kiểm soát ở phạm vi module trong khi ngăn chặn các side effect không kiểm soát ở nơi khác.

---

## Giai đoạn 2: Phân tích và Tin cậy (init.ts)

Hàm `init()` được memoize — gọi nó nhiều lần là an toàn và trả về cùng một kết quả. Điều này quan trọng vì nhiều điểm vào (REPL, chế độ print, chế độ SDK) mỗi cái có thể gọi `init()`, và memoization đảm bảo nó chạy chính xác một lần.

Hàm giải quyết đối số dòng lệnh qua Commander, tải cấu hình từ nhiều nguồn (cài đặt toàn cục, cài đặt dự án, biến môi trường), và sau đó đến ranh giới quan trọng nhất trong pipeline.

### Ranh giới Tin cậy

Trước ranh giới tin cậy, hệ thống hoạt động ở chế độ hạn chế. Sau đó, đầy đủ khả năng có sẵn. Ranh giới tồn tại vì Claude Code đọc các biến môi trường — và biến môi trường có thể bị đầu độc.

```mermaid
sequenceDiagram
    participant S as Hệ thống
    participant T as Hộp thoại Tin cậy
    participant U as Người dùng

    Note over S: Trước Tin cậy (Chỉ An toàn)
    S->>S: Chứng chỉ TLS/CA
    S->>S: Tùy chọn giao diện
    S->>S: Từ chối telemetry
    S->>S: Xác thực cấu hình

    S->>T: Hiển thị prompt tin cậy
    T->>U: "Bạn có tin tưởng thư mục này?"
    U->>T: Chấp nhận

    Note over S: Sau Tin cậy (Toàn quyền)
    S->>S: Đọc PATH, LD_PRELOAD, NODE_OPTIONS
    S->>S: Thực thi lệnh git
    S->>S: Tải biến môi trường đầy đủ
    S->>S: Đặt lại feature flag
```

Ranh giới tin cậy không phải về người dùng tin tưởng Claude Code. Đó là Claude Code tin tưởng *môi trường*. Một `.bashrc` độc hại có thể đặt `LD_PRELOAD` để inject code vào mọi subprocess. Hộp thoại tin cậy đảm bảo người dùng đồng ý rõ ràng với việc vận hành trong một thư mục có thể đã được cấu hình bởi người khác.

Hệ thống có mười thao tác nhạy cảm với tin cậy riêng biệt. Trước khi người dùng chấp nhận hộp thoại tin cậy, chỉ các thao tác an toàn chạy: cấu hình chứng chỉ TLS, tùy chọn giao diện, từ chối telemetry. Sau tin cậy, hệ thống đọc các biến môi trường có thể nguy hiểm (PATH, LD_PRELOAD, NODE_OPTIONS), thực thi các lệnh git, và áp dụng cấu hình môi trường đầy đủ.

### Hook preAction

Hook `preAction` của Commander là chốt kiến trúc. Commander phân tích cấu trúc lệnh (cờ, lệnh con, đối số vị trí) *mà không* thực thi bất cứ thứ gì. Hook `preAction` kích hoạt sau khi phân tích nhưng trước khi handler lệnh khớp chạy:

```typescript
program.hook('preAction', async (thisCommand) => {
  await init(thisCommand)
})
```

Sự tách biệt này có nghĩa là các lệnh fast-path (được xử lý trong `cli.tsx` trước khi Commander tải) không bao giờ trả giá `init()`. Chỉ các lệnh cần môi trường đầy đủ mới kích hoạt khởi tạo.

---

## Giai đoạn 3: Setup (setup.ts)

Sau khi `init()` hoàn thành, `setup()` đăng ký tất cả các khả năng mà hệ thống cần:

```mermaid
gantt
    title Giai đoạn 3: Setup Song song
    dateFormat X
    axisFormat %Lms

    section Tuần tự
    Đăng ký lệnh   :0, 5
    section Song song
    Định nghĩa agent      :5, 15
    Đăng ký hook      :5, 12
    Khởi tạo plugin  :5, 20
    Kết nối MCP server :5, 25
```

Lệnh, agent, hook, và plugin đều đăng ký song song khi có thể. Giai đoạn setup là nơi hệ thống chuyển từ "Tôi biết cấu hình của mình" sang "Tôi có tất cả khả năng của mình." Sau setup, mọi tool đã được đăng ký, mọi hook đã được nối dây, và hệ thống sẵn sàng xử lý đầu vào người dùng.

Setup cũng xử lý chụp ảnh bảo mật hook. Cấu hình hook được đọc từ đĩa một lần, đóng băng thành một snapshot bất biến, và được dùng cho phần còn lại của phiên. Các sửa đổi sau này đối với file cấu hình hook trên đĩa bị bỏ qua. Điều này ngăn kẻ tấn công sửa đổi quy tắc hook sau khi phiên bắt đầu — snapshot đóng băng là nguồn sự thật duy nhất cho các quyết định quyền hạn.

---

## Giai đoạn 4: Khởi chạy (replLauncher.ts)

Bảy code path khác nhau hội tụ trên `replLauncher.ts`: REPL tương tác, chế độ print (`--print`), chế độ SDK, tiếp tục (`--resume`), tiếp diễn (`--continue`), chế độ pipe, và headless. Launcher kiểm tra cấu hình được tạo bởi `init()` và điều phối đến điểm vào đúng.

Hai ví dụ minh họa phạm vi:

**REPL tương tác** — trường hợp tiêu chuẩn. Launcher mount cây component React/Ink, khởi động renderer terminal, và vào event loop. Người dùng thấy một prompt và có thể bắt đầu gõ.

**Chế độ Print** (`--print`) — một prompt đơn từ argv. Launcher tạo một vòng lặp query headless không có cây React, chạy nó đến hoàn thành, stream đầu ra ra stdout, và thoát. Cùng một vòng lặp agent, trình bày khác.

Chi tiết quan trọng: tất cả bảy path cuối cùng đều gọi `query()` — cùng một vòng lặp agent từ Chương 1. Con đường khởi chạy xác định *cách* vòng lặp được trình bày (terminal tương tác, một lần, giao thức SDK), không phải *nó làm gì*. Sự hội tụ này là điều làm cho kiến trúc có thể kiểm thử và dự đoán được: bất kể người dùng gọi Claude Code như thế nào, hành vi cốt lõi là giống nhau.

---

## Timeline Khởi động

Đây là pipeline đầy đủ trông như thế nào theo thời gian:

```mermaid
gantt
    title Timeline Bootstrap (~240ms)
    dateFormat X
    axisFormat %Lms

    section Giai đoạn 0
    Kiểm tra fast-path          :0, 5

    section Giai đoạn 1
    Đánh giá module        :5, 143
    MDM subprocess (song song) :8, 60
    Đọc keychain (song song)  :8, 50

    section Giai đoạn 2
    Phân tích Commander          :143, 146
    init()                   :146, 160
    Ranh giới tin cậy           :160, 175

    section Giai đoạn 3
    setup() + đăng ký song song :175, 210

    section Giai đoạn 4
    Chọn đường khởi chạy    :210, 215
    Render đầu tiên             :215, 240
```

Critical path chạy qua đánh giá module (giai đoạn dài nhất duy nhất ở ~138ms), rồi phân tích Commander, init, và setup. Các thao tác I/O song song (MDM, keychain) chồng lấp với đánh giá module và thường được giải quyết trước khi chúng cần thiết.

### Ngân sách Hiệu năng

| Giai đoạn | Thời gian | Những gì xảy ra |
|-----------|-----------|----------------|
| Kiểm tra fast-path | ~5ms | Kiểm tra argv, thoát sớm nếu có thể |
| Đánh giá module | ~138ms | Cây import, kích hoạt I/O song song |
| Phân tích Commander | ~3ms | Phân tích cờ và lệnh con |
| init() | ~14ms | Giải quyết cấu hình, ranh giới tin cậy |
| setup() | ~35ms | Lệnh, agent, hook, plugin |
| Khởi chạy + render đầu tiên | ~25ms | Chọn path, mount React, vẽ đầu tiên |
| **Tổng** | **~240ms** | Dưới ngân sách 300ms |

Tổng cộng khoảng 240ms trên máy hiện đại — 60ms dự phòng dưới ngân sách 300ms. Khởi động lạnh (lần chạy đầu tiên sau khởi động lại, cache OS trống) có thể đẩy đánh giá module lên 200ms+, đưa tổng gần hơn đến giới hạn.

---

## Hệ thống Migration

Một lưu ý ngắn về một subsystem chạy trong init: migration schema. Claude Code lưu trữ cấu hình và dữ liệu phiên trong các file và thư mục local. Khi định dạng thay đổi giữa các phiên bản, migration chạy tự động khi khởi động.

Mỗi migration là một hàm với số phiên bản. Hệ thống kiểm tra phiên bản schema hiện tại so với phiên bản migration cao nhất, chạy các migration đang chờ theo thứ tự, và cập nhật phiên bản. Migration là idempotent và nhanh (hoạt động trên các file local nhỏ, không phải cơ sở dữ liệu). Toàn bộ lượt migration thường hoàn thành trong dưới 5ms. Nếu một migration thất bại, nó ghi log lỗi và tiếp tục — tính sẵn sàng thắng tính nhất quán chặt chẽ đối với cấu hình local.

---

## Khởi động dạy gì về Thiết kế Hệ thống

Pipeline bootstrap là một nghiên cứu về thu hẹp phạm vi. Mỗi giai đoạn giảm không gian khả năng:

- Giai đoạn 0 thu hẹp từ "bất kỳ lời gọi CLI nào" xuống "cần bootstrap đầy đủ"
- Giai đoạn 1 thu hẹp từ "mọi thứ phải tải" xuống "tải song song với I/O"
- Giai đoạn 2 thu hẹp từ "môi trường không xác định" xuống "môi trường đáng tin cậy, đã cấu hình"
- Giai đoạn 3 thu hẹp từ "không có khả năng" xuống "đã đăng ký đầy đủ"
- Giai đoạn 4 thu hẹp từ "bảy chế độ có thể" xuống "một con đường khởi chạy cụ thể"

Đến khi REPL render, mọi quyết định đã được đưa ra. Vòng lặp query nhận một môi trường được cấu hình đầy đủ không có sự mơ hồ về chế độ nào nó đang ở, tool nào có sẵn, hoặc quyền hạn nào áp dụng. Ngân sách 300ms không chỉ là mục tiêu hiệu năng — đó là một forcing function ngăn bootstrap trở thành hệ thống khởi tạo lười biếng nơi các quyết định bị trì hoãn và rải rác khắp codebase.

---

## Áp dụng Điều này

**Chồng lấp I/O với khởi tạo.** Kích hoạt các thao tác chậm (spawn subprocess, đọc thông tin xác thực, kiểm tra mạng) tại thời điểm đánh giá module, trước khi chúng cần thiết. JavaScript engine đang làm việc đồng bộ — hãy dùng thời gian đó cho I/O song song. Pattern: `const promise = startSlowThing()` ở đầu file, `await promise` tại điểm sử dụng.

**Thu hẹp phạm vi càng sớm càng tốt.** Năm file của pipeline bootstrap tạo thành một phễu: mỗi giai đoạn loại bỏ công việc mà các giai đoạn tiếp theo không cần làm. Điều phối fast-path là ví dụ ấn tượng nhất, nhưng nguyên tắc áp dụng ở khắp nơi. Nếu bạn có thể xác định tại thời điểm phân tích rằng một code path là không cần thiết, hãy bỏ qua nó.

**Thiết lập ranh giới tin cậy rõ ràng.** Nếu ứng dụng của bạn đọc từ môi trường mà nó không kiểm soát (biến môi trường, file cấu hình, cài đặt shell), vẽ một đường rõ ràng giữa "an toàn để đọc trước khi người dùng đồng ý" và "chỉ đọc sau khi đồng ý." Ranh giới tin cậy ngăn chặn một lớp tấn công nơi môi trường độc hại đầu độc ứng dụng trước khi người dùng có cơ hội đánh giá nó.

**Memoize hàm init của bạn.** Làm cho khởi tạo idempotent — gọi nó hai lần tạo ra cùng một kết quả. Điều này loại bỏ các lỗi thứ tự khi nhiều điểm vào có thể mỗi cái kích hoạt khởi tạo. Pattern memoization là tầm thường nhưng loại bỏ toàn bộ lớp lỗi khởi tạo kép.

**Nắm bắt đầu vào sớm trước khi yield.** Trong hệ thống hướng sự kiện, đầu vào người dùng đến trong quá trình khởi tạo có thể bị mất. Claude Code nắm bắt prompt ban đầu từ argv trước khi bất kỳ công việc async nào bắt đầu, đảm bảo rằng `claude "sửa lỗi"` không làm mất prompt nếu quá trình khởi tạo mất lâu hơn dự kiến.
