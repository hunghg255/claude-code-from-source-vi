# Chương 14: Input và Tương Tác

## Từ Byte Thô Đến Hành Động Có Nghĩa

Khi bạn nhấn Ctrl+X rồi Ctrl+K trong Claude Code, terminal gửi hai chuỗi byte cách nhau khoảng 200 mili giây. Chuỗi đầu tiên là `0x18` (ASCII CAN). Chuỗi thứ hai là `0x0B` (ASCII VT). Không byte nào mang nghĩa gì ngoài "ký tự điều khiển." Hệ thống input phải nhận ra rằng hai byte này, đến liên tiếp trong một khoảng thời gian chờ, tạo thành tổ hợp phím (chord) `ctrl+x ctrl+k`, ánh xạ đến hành động `chat:killAgents`, tức là kết thúc toàn bộ sub-agent đang chạy.

Giữa các byte thô và các agent bị kết thúc, sáu hệ thống được kích hoạt: một bộ tokenizer chia tách các escape sequence, một bộ parser phân loại chúng theo năm giao thức terminal, một bộ giải quyết keybinding (keybinding resolver) khớp chuỗi với các binding theo ngữ cảnh, một máy trạng thái chord (chord state machine) quản lý chuỗi nhiều phím, một handler thực thi hành động, và React gom tất cả cập nhật trạng thái từ một lần render.

Khó khăn không nằm ở bất kỳ hệ thống nào trong số này. Mà nằm ở sự bùng nổ tổ hợp của sự đa dạng terminal. iTerm2 gửi các chuỗi theo giao thức Kitty keyboard. macOS Terminal gửi các chuỗi VT220 cũ. Ghostty qua SSH gửi xterm modifyOtherKeys. tmux có thể nuốt, biến đổi, hoặc truyền thẳng bất kỳ chuỗi nào trong số này tùy theo cấu hình. Windows Terminal có những đặc điểm riêng với chế độ VT. Hệ thống input phải tạo ra các đối tượng `ParsedKey` chính xác từ tất cả chúng, vì người dùng không nên cần biết terminal của họ sử dụng giao thức keyboard nào.

Chương này theo dõi con đường từ byte thô đến hành động có nghĩa qua bức tranh đó.

Triết lý thiết kế là cải tiến dần dần với suy giảm duyên dáng (progressive enhancement with graceful degradation). Trên terminal hiện đại hỗ trợ giao thức Kitty keyboard, Claude Code nhận được phát hiện modifier đầy đủ (Ctrl+Shift+A khác với Ctrl+A), báo cáo phím super (phím tắt Cmd), và nhận dạng phím không mơ hồ. Trên terminal cũ qua SSH, nó rơi về giao thức tốt nhất có thể, mất một số phân biệt modifier nhưng giữ chức năng cốt lõi. Người dùng không bao giờ thấy thông báo lỗi về việc terminal không được hỗ trợ. Họ có thể không dùng được `ctrl+shift+f` để tìm kiếm toàn cục, nhưng `ctrl+r` để tìm kiếm lịch sử hoạt động ở mọi nơi.

---

## Pipeline Phân Tích Phím

Input đến dưới dạng các khối byte trên stdin. Pipeline xử lý chúng theo từng giai đoạn:

```mermaid
flowchart TD
    STDIN["stdin (raw bytes)"] --> READ["App.handleReadable()"]
    READ --> PROC["processInput(chunk)"]
    PROC --> PARSE["parseMultipleKeypresses(state, input)"]
    PARSE --> TOK["termio tokenizer<br/>chia escape sequences, timeout 50ms"]

    TOK --> CLS{Phân loại token}
    CLS -->|Phản hồi terminal| TQ[TerminalQuerier<br/>DA1, XTVERSION, cursor pos]
    CLS -->|Sự kiện chuột| SEL[Selection/click handlers]
    CLS -->|Nhấn phím| KBD[handleInput + DOM dispatch]

    KBD --> BATCH["reconciler.discreteUpdates()<br/>gom tất cả phím từ một lần read()"]
    SEL --> BATCH

    style STDIN fill:#fff3e0
    style BATCH fill:#e8f5e9
```

Tokenizer là nền tảng. Input terminal là một luồng byte trộn lẫn ký tự in được, mã điều khiển, và escape sequence nhiều byte mà không có khung rõ ràng. Một lần `read()` từ stdin có thể trả về `\x1b[1;5A` (Ctrl+mũi tên lên), hoặc có thể trả về `\x1b` ở một lần đọc và `[1;5A` ở lần tiếp theo, tùy thuộc vào tốc độ byte đến từ PTY. Tokenizer duy trì một máy trạng thái đệm các escape sequence chưa hoàn chỉnh và phát ra các token hoàn chỉnh.

Vấn đề chuỗi chưa hoàn chỉnh là căn bản. Khi tokenizer thấy một `\x1b` đơn lẻ, nó không thể biết đây là phím Escape hay phần đầu của một chuỗi CSI. Nó đệm byte và bắt đầu đếm ngược 50ms. Nếu không có dữ liệu tiếp theo đến, bộ đệm được xả và `\x1b` trở thành thao tác nhấn phím Escape. Nhưng trước khi xả, tokenizer kiểm tra `stdin.readableLength` -- nếu có byte đang chờ trong bộ đệm kernel, bộ đếm thời gian được khởi động lại thay vì xả. Điều này xử lý trường hợp event loop bị chặn quá 50ms và các byte tiếp theo đã được đệm nhưng chưa được đọc.

Với các thao tác dán, thời gian chờ kéo dài đến 500ms. Văn bản dán có thể lớn và đến trong nhiều khối.

Tất cả các phím đã phân tích từ một lần `read()` được xử lý trong một lần gọi `reconciler.discreteUpdates()`. Điều này gom các cập nhật trạng thái React lại để dán 100 ký tự tạo ra một lần re-render, không phải 100. Việc gom là thiết yếu: nếu không có nó, mỗi ký tự trong một thao tác dán sẽ kích hoạt một chu kỳ reconciliation đầy đủ -- cập nhật trạng thái, reconciliation, commit, Yoga layout, render, diff, write. Với 5ms mỗi chu kỳ, thao tác dán 100 ký tự sẽ mất 500ms để xử lý. Với việc gom, cùng thao tác dán đó mất một chu kỳ 5ms.

### Quản Lý stdin

Component `App` quản lý raw mode qua bộ đếm tham chiếu (reference counting). Khi bất kỳ component nào cần raw input (prompt, dialog, vim mode), nó gọi `setRawMode(true)`, tăng bộ đếm. Khi không còn cần raw input, nó gọi `setRawMode(false)`, giảm bộ đếm. Raw mode chỉ bị tắt khi bộ đếm về không. Điều này ngăn một lỗi phổ biến trong các ứng dụng terminal: component A bật raw mode, component B bật raw mode, component A tắt raw mode, và đột nhiên input của component B bị hỏng vì raw mode bị tắt toàn cục.

Khi raw mode được bật lần đầu, App:

1. Dừng capture input sớm (cơ chế giai đoạn bootstrap thu thập phím trước khi React mount)
2. Đặt stdin vào raw mode (không đệm dòng, không echo, không xử lý tín hiệu)
3. Gắn listener `readable` để xử lý input bất đồng bộ
4. Bật bracketed paste (để văn bản dán có thể nhận dạng được)
5. Bật báo cáo focus (để ứng dụng biết khi cửa sổ terminal được/mất focus)
6. Bật báo cáo phím mở rộng (giao thức Kitty keyboard + xterm modifyOtherKeys)

Khi tắt, tất cả những điều này được đảo ngược theo thứ tự ngược lại. Trình tự cẩn thận ngăn rò rỉ escape sequence -- tắt báo cáo phím mở rộng trước khi tắt raw mode đảm bảo terminal không tiếp tục gửi các chuỗi mã hóa Kitty sau khi ứng dụng đã dừng phân tích chúng.

Handler tín hiệu `onExit` (qua package `signal-exit`) đảm bảo dọn dẹp xảy ra ngay cả khi kết thúc bất ngờ. Nếu process nhận SIGTERM hoặc SIGINT, handler tắt raw mode, khôi phục trạng thái terminal, thoát alternate screen nếu đang hoạt động, và hiển thị lại cursor trước khi process thoát. Không có sự dọn dẹp này, một phiên Claude Code bị crash sẽ để terminal trong raw mode không có cursor và không có echo -- người dùng phải gõ mù `reset` để khôi phục terminal của họ.

---

## Hỗ Trợ Đa Giao Thức

Các terminal không đồng ý về cách mã hóa keyboard input. Một terminal emulator hiện đại như Kitty gửi các chuỗi có cấu trúc với thông tin modifier đầy đủ. Một terminal cũ qua SSH gửi các chuỗi byte mơ hồ đòi hỏi ngữ cảnh để giải thích. Parser của Claude Code xử lý năm giao thức riêng biệt đồng thời, vì terminal của người dùng có thể là bất kỳ giao thức nào trong số đó.

**CSI u (giao thức Kitty keyboard)** là tiêu chuẩn hiện đại. Định dạng: `ESC [ codepoint [; modifier] u`. Ví dụ: `ESC[13;2u` là Shift+Enter, `ESC[27u` là Escape không có modifier. Codepoint xác định phím một cách không mơ hồ -- không có sự mơ hồ giữa Escape-là-phím và Escape-là-tiền-tố-chuỗi. Từ modifier mã hóa shift, alt, ctrl, và super (Cmd) như các bit riêng lẻ. Claude Code bật giao thức này trên các terminal hỗ trợ nó qua escape sequence `ENABLE_KITTY_KEYBOARD` khi khởi động, và tắt nó khi thoát qua `DISABLE_KITTY_KEYBOARD`. Giao thức được phát hiện qua một cơ chế bắt tay query/response: ứng dụng gửi `CSI ? u` và terminal phản hồi bằng `CSI ? flags u`, trong đó `flags` chỉ ra cấp độ giao thức được hỗ trợ.

**xterm modifyOtherKeys** là phương án dự phòng cho các terminal như Ghostty qua SSH, nơi giao thức Kitty không được thương lượng. Định dạng: `ESC [ 27 ; modifier ; keycode ~`. Lưu ý rằng thứ tự tham số bị đảo ngược so với CSI u -- modifier đến trước keycode, rồi keycode. Đây là nguồn lỗi parser phổ biến. Giao thức được bật qua `CSI > 4 ; 2 m` và được phát ra bởi Ghostty, tmux, và xterm khi nhận dạng TERM của terminal không được phát hiện (phổ biến qua SSH nơi `TERM_PROGRAM` không được chuyển tiếp).

**Chuỗi terminal cũ** bao gồm tất cả còn lại: function key qua chuỗi `ESC O` và `ESC [`, phím mũi tên, numpad, Home/End/Insert/Delete, và toàn bộ zoo các biến thể VT100/VT220/xterm tích lũy qua 40 năm phát triển terminal. Parser sử dụng hai regular expression để khớp những điều này: `FN_KEY_RE` cho mẫu tiền tố `ESC O/N/[/[[` (khớp function key, phím mũi tên, và các biến thể modifier của chúng), và `META_KEY_CODE_RE` cho mã meta-key (`ESC` theo sau một ký tự chữ số, mã hóa truyền thống Alt+phím).

Thách thức với các chuỗi cũ là sự mơ hồ. `ESC [ 1 ; 2 R` có thể là Shift+F3 hoặc báo cáo vị trí cursor, tùy theo ngữ cảnh. Parser giải quyết điều này với kiểm tra private-marker: báo cáo vị trí cursor sử dụng `CSI ? row ; col R` (với private marker `?`), trong khi function key với modifier sử dụng `CSI params R` (không có). Sự phân biệt này là lý do tại sao Claude Code yêu cầu DECXCPR (báo cáo vị trí cursor mở rộng) thay vì CPR tiêu chuẩn -- hình thức mở rộng không mơ hồ.

Nhận dạng terminal thêm một lớp phức tạp khác. Khi khởi động, Claude Code gửi một query `XTVERSION` (`CSI > 0 q`) để khám phá tên và phiên bản terminal. Phản hồi (`DCS > | name ST`) tồn tại qua các kết nối SSH -- không giống `TERM_PROGRAM`, là biến môi trường không lan truyền qua SSH. Biết danh tính terminal cho phép parser xử lý các quirk đặc thù của terminal. Ví dụ, xterm.js (được sử dụng bởi terminal tích hợp của VS Code) có hành vi escape sequence khác với xterm gốc, và chuỗi nhận dạng (`xterm.js(X.Y.Z)`) cho phép parser giải quyết những khác biệt này.

**Sự kiện chuột SGR** sử dụng định dạng `ESC [ < button ; col ; row M/m`, trong đó `M` là nhấn và `m` là thả. Mã button mã hóa hành động: 0/1/2 cho nhấp trái/giữa/phải, 64/65 cho cuộn lên/xuống (0x40 OR'd với một bit cuộn), 32+ cho kéo (0x20 OR'd với một bit chuyển động). Sự kiện cuộn được chuyển đổi thành đối tượng `ParsedKey` để chúng chạy qua hệ thống keybinding; sự kiện nhấp và kéo trở thành đối tượng `ParsedMouse` được định tuyến đến selection handler.

**Bracketed paste** bao bọc nội dung dán giữa các marker `ESC [200~` và `ESC [201~`. Mọi thứ giữa các marker trở thành một `ParsedKey` duy nhất với `isPasted: true`, bất kể nội dung dán có thể chứa escape sequence nào. Điều này ngăn mã dán được hiểu là lệnh -- một tính năng an toàn quan trọng khi người dùng dán một đoạn code chứa `\x03` (là Ctrl+C dưới dạng byte thô).

Các kiểu đầu ra từ parser tạo thành một discriminated union gọn gàng:

```typescript
type ParsedKey = {
  kind: 'key';
  name: string;        // 'return', 'escape', 'a', 'f1', v.v.
  ctrl: boolean; meta: boolean; shift: boolean;
  option: boolean; super: boolean;
  sequence: string;    // Escape sequence thô để debug
  isPasted: boolean;   // Bên trong bracketed paste
}

type ParsedMouse = {
  kind: 'mouse';
  button: number;      // Mã button SGR
  action: 'press' | 'release';
  col: number; row: number;  // Tọa độ terminal 1-indexed
}

type ParsedResponse = {
  kind: 'response';
  response: TerminalResponse;  // Được định tuyến đến TerminalQuerier
}
```

Discriminant `kind` đảm bảo rằng code downstream xử lý từng loại input một cách rõ ràng. Một phím không thể vô tình được xử lý như sự kiện chuột; phản hồi terminal không thể vô tình được hiểu là nhấn phím. Kiểu `ParsedKey` cũng mang chuỗi `sequence` thô để debug -- khi người dùng báo cáo "nhấn Ctrl+Shift+A không có gì xảy ra," log debug có thể hiển thị chính xác chuỗi byte nào terminal đã gửi, giúp có thể chẩn đoán liệu vấn đề nằm ở mã hóa của terminal, nhận dạng của parser, hay cấu hình của keybinding.

Flag `isPasted` trên `ParsedKey` rất quan trọng cho bảo mật. Khi bracketed paste được bật, terminal bao bọc nội dung dán trong các chuỗi marker. Parser đặt `isPasted: true` trên key event kết quả, và keybinding resolver bỏ qua khớp keybinding cho các phím được dán. Không có điều này, dán văn bản chứa `\x03` (Ctrl+C dưới dạng byte thô) hoặc escape sequence sẽ kích hoạt lệnh ứng dụng. Với nó, nội dung dán được coi là text input theo nghĩa đen bất kể nội dung byte của nó là gì.

Parser cũng nhận ra các phản hồi terminal -- các chuỗi do chính terminal gửi để trả lời các query. Chúng bao gồm device attribute (DA1, DA2), báo cáo vị trí cursor, phản hồi flag Kitty keyboard, XTVERSION (nhận dạng terminal), và DECRPM (trạng thái chế độ). Chúng được định tuyến đến một `TerminalQuerier` thay vì input handler:

```typescript
type TerminalResponse =
  | { type: 'decrpm'; mode: number; status: number }
  | { type: 'da1'; params: number[] }
  | { type: 'da2'; params: number[] }
  | { type: 'kittyKeyboard'; flags: number }
  | { type: 'cursorPosition'; row: number; col: number }
  | { type: 'osc'; code: number; data: string }
  | { type: 'xtversion'; version: string }
```

**Giải mã modifier** tuân theo quy ước XTerm: từ modifier là `1 + (shift ? 1 : 0) + (alt ? 2 : 0) + (ctrl ? 4 : 0) + (super ? 8 : 0)`. Trường `meta` trong `ParsedKey` ánh xạ đến Alt/Option (bit 2). Trường `super` là riêng biệt (bit 8, Cmd trên macOS). Sự phân biệt này quan trọng vì các phím tắt Cmd được dành cho OS và không thể bị ứng dụng terminal capture -- trừ khi terminal sử dụng giao thức Kitty, báo cáo các phím super-modified mà các giao thức khác nuốt lặng lẽ.

Bộ phát hiện stdin-gap kích hoạt việc khẳng định lại chế độ terminal khi không có input nào đến trong 5 giây sau một khoảng trống. Điều này xử lý các kịch bản tái gắn tmux và thức dậy từ ngủ của laptop, nơi chế độ keyboard của terminal có thể đã được đặt lại bởi multiplexer hoặc OS. Khi tái khẳng định kích hoạt, nó gửi lại các chuỗi `ENABLE_KITTY_KEYBOARD`, `ENABLE_MODIFY_OTHER_KEYS`, bracketed paste, và báo cáo focus. Không có điều này, tách khỏi một phiên tmux và gắn lại sẽ lặng lẽ hạ cấp giao thức keyboard về chế độ cũ, phá vỡ phát hiện modifier cho phần còn lại của phiên.

### Lớp Terminal I/O

Bên dưới parser là một hệ thống con terminal I/O có cấu trúc trong `ink/termio/`:

- **csi.ts** -- Chuỗi CSI (Control Sequence Introducer): di chuyển cursor, xóa, vùng cuộn, bật/tắt bracketed paste, bật/tắt focus event, bật/tắt giao thức Kitty keyboard
- **dec.ts** -- Chuỗi DEC private mode: bộ đệm alternate screen (1049), chế độ theo dõi chuột (1000/1002/1003), hiển thị cursor, bracketed paste (2004), focus event (1004)
- **osc.ts** -- Operating System Command: truy cập clipboard (OSC 52), trạng thái tab, chỉ báo tiến trình iTerm2, bao bọc multiplexer tmux/screen (DCS passthrough cho các chuỗi cần đi qua ranh giới multiplexer)
- **sgr.ts** -- Select Graphic Rendition: hệ thống mã style ANSI (màu sắc, đậm, nghiêng, gạch dưới, đảo ngược)
- **tokenize.ts** -- Tokenizer có trạng thái để phát hiện ranh giới escape sequence

Bao bọc multiplexer xứng đáng được ghi chú. Khi Claude Code chạy bên trong tmux, một số escape sequence (như thương lượng giao thức Kitty keyboard) phải đi qua terminal bên ngoài. tmux sử dụng DCS passthrough (`ESC P ... ST`) để chuyển tiếp các chuỗi nó không hiểu. Hàm `wrapForMultiplexer` trong `osc.ts` phát hiện môi trường multiplexer và bao bọc các chuỗi phù hợp. Không có điều này, chế độ Kitty keyboard sẽ thất bại lặng lẽ bên trong tmux, và người dùng sẽ không bao giờ biết tại sao binding Ctrl+Shift của họ ngừng hoạt động.

### Hệ Thống Event

Thư mục `ink/events/` triển khai một hệ thống event tương thích trình duyệt với bảy kiểu event: `KeyboardEvent`, `ClickEvent`, `FocusEvent`, `InputEvent`, `TerminalFocusEvent`, và `TerminalEvent` cơ sở. Mỗi loại mang `target`, `currentTarget`, `eventPhase`, và hỗ trợ `stopPropagation()`, `stopImmediatePropagation()`, và `preventDefault()`.

`InputEvent` bao bọc `ParsedKey` tồn tại để tương thích ngược với đường dẫn `EventEmitter` cũ, mà các component cũ hơn vẫn có thể sử dụng. Các component mới sử dụng dispatch event keyboard kiểu DOM với các giai đoạn capture/bubble. Cả hai đường dẫn đều kích hoạt từ cùng một phím đã phân tích, vì vậy chúng luôn nhất quán -- một phím đến trên stdin tạo ra chính xác một `ParsedKey`, sinh ra cả một `InputEvent` (cho listener cũ) và một `KeyboardEvent` (cho dispatch kiểu DOM). Thiết kế hai đường dẫn này cho phép di chuyển dần dần từ mẫu EventEmitter sang mẫu DOM event mà không phá vỡ các component hiện có.

---

## Hệ Thống Keybinding

Hệ thống keybinding tách biệt ba mối quan tâm thường bị rối với nhau: phím nào kích hoạt hành động nào (binding), điều gì xảy ra khi hành động kích hoạt (handler), và binding nào đang hoạt động bây giờ (context).

### Binding: Cấu Hình Khai Báo

Các binding mặc định được định nghĩa trong `defaultBindings.ts` như một mảng các đối tượng `KeybindingBlock`, mỗi đối tượng được giới hạn đến một context:

```typescript
export const DEFAULT_BINDINGS: KeybindingBlock[] = [
  {
    context: 'Global',
    bindings: {
      'ctrl+c': 'app:interrupt',
      'ctrl+d': 'app:exit',
      'ctrl+l': 'app:redraw',
      'ctrl+r': 'history:search',
    },
  },
  {
    context: 'Chat',
    bindings: {
      'escape': 'chat:cancel',
      'ctrl+x ctrl+k': 'chat:killAgents',
      'enter': 'chat:submit',
      'up': 'history:previous',
      'ctrl+x ctrl+e': 'chat:externalEditor',
    },
  },
  // ... 14 context khác
]
```

Các binding đặc thù theo nền tảng được xử lý tại thời điểm định nghĩa. Dán hình ảnh là `ctrl+v` trên macOS/Linux nhưng `alt+v` trên Windows (nơi `ctrl+v` là dán hệ thống). Chuyển đổi chế độ là `shift+tab` trên terminal có hỗ trợ VT mode nhưng `meta+m` trên Windows Terminal không có nó. Các binding được đánh dấu tính năng (quick search, voice mode, terminal panel) được bao gồm có điều kiện.

Người dùng có thể ghi đè bất kỳ binding nào qua `~/.claude/keybindings.json`. Parser chấp nhận các bí danh modifier (`ctrl`/`control`, `alt`/`opt`/`option`, `cmd`/`command`/`super`/`win`), bí danh phím (`esc` -> `escape`, `return` -> `enter`), ký hiệu chord (các bước cách nhau bằng dấu cách như `ctrl+k ctrl+s`), và hành động null để bỏ ràng buộc phím mặc định. Hành động null không giống với không định nghĩa binding -- nó chặn rõ ràng binding mặc định không được kích hoạt, điều quan trọng cho người dùng muốn lấy lại một phím để terminal sử dụng.

### Context: 16 Phạm Vi Hoạt Động

Mỗi context đại diện cho một chế độ tương tác nơi một tập hợp binding cụ thể áp dụng:

| Context | Khi Nào Hoạt Động |
|---------|------------|
| Global | Luôn luôn |
| Chat | Input prompt đang được focus |
| Autocomplete | Menu hoàn thành đang hiển thị |
| Confirmation | Dialog phân quyền đang hiển thị |
| Scroll | Alt-screen với nội dung có thể cuộn |
| Transcript | Trình xem transcript chỉ đọc |
| HistorySearch | Tìm kiếm lịch sử ngược (ctrl+r) |
| Task | Một tác vụ nền đang chạy |
| Help | Overlay trợ giúp đang hiển thị |
| MessageSelector | Dialog rewind |
| MessageActions | Điều hướng cursor tin nhắn |
| DiffDialog | Trình xem diff |
| Select | Danh sách lựa chọn tổng quát |
| Settings | Panel cấu hình |
| Tabs | Điều hướng tab |
| Footer | Chỉ báo footer |

Khi một phím đến, resolver xây dựng danh sách context từ các context hiện đang hoạt động (được xác định bởi trạng thái React component), loại bỏ trùng lặp với thứ tự ưu tiên được bảo toàn, và tìm kiếm một binding phù hợp. Binding cuối cùng phù hợp thắng -- đây là cách ghi đè của người dùng được ưu tiên so với mặc định. Danh sách context được xây dựng lại trên mỗi lần nhấn phím (nó rẻ: nối mảng và loại bỏ trùng lặp của nhiều nhất 16 chuỗi), vì vậy thay đổi context có hiệu lực ngay lập tức mà không cần bất kỳ cơ chế subscription hay listener nào.

Thiết kế context xử lý một mẫu tương tác khó: modal lồng nhau. Khi một dialog phân quyền xuất hiện trong khi một tác vụ đang chạy, cả context `Confirmation` và `Task` có thể đang hoạt động. Context `Confirmation` được ưu tiên (nó được đăng ký sau trong cây component), vì vậy `y` kích hoạt "phê duyệt" thay vì bất kỳ binding cấp task nào. Khi dialog đóng, context `Confirmation` ngừng hoạt động và binding `Task` tiếp tục. Hành vi xếp chồng này nổi lên tự nhiên từ thứ tự ưu tiên của danh sách context -- không cần code xử lý modal đặc biệt nào.

### Phím Tắt Dành Riêng

Không phải mọi thứ đều có thể được ràng buộc lại. Hệ thống thực thi ba cấp độ dành riêng:

**Không thể ràng buộc lại** (hành vi hardcoded): `ctrl+c` (ngắt/thoát), `ctrl+d` (thoát), `ctrl+m` (giống với Enter trong tất cả terminal -- ràng buộc lại nó sẽ phá vỡ Enter).

**Dành cho terminal** (cảnh báo): `ctrl+z` (SIGTSTP), `ctrl+\` (SIGQUIT). Về mặt kỹ thuật có thể được ràng buộc, nhưng terminal sẽ chặn chúng trước khi ứng dụng thấy chúng trong hầu hết cấu hình.

**Dành cho macOS** (lỗi): `cmd+c`, `cmd+v`, `cmd+x`, `cmd+q`, `cmd+w`, `cmd+tab`, `cmd+space`. OS chặn chúng trước khi chúng đến terminal. Việc ràng buộc chúng sẽ tạo ra một phím tắt không bao giờ kích hoạt.

### Luồng Giải Quyết

Khi một phím đến, đường dẫn giải quyết là:

1. Xây dựng danh sách context: các context đang hoạt động đã đăng ký của component cộng với Global, được loại bỏ trùng lặp với ưu tiên được bảo toàn
2. Gọi `resolveKeyWithChordState(input, key, contexts)` với bảng binding đã hợp nhất
3. Với `match`: xóa bất kỳ chord đang chờ, gọi handler, `stopImmediatePropagation()` trên event
4. Với `chord_started`: lưu các phím đang chờ, dừng propagation, bắt đầu chord timeout
5. Với `chord_cancelled`: xóa chord đang chờ, để event đi qua
6. Với `unbound`: xóa chord -- đây là unbinding rõ ràng (người dùng đặt hành động thành `null`), vì vậy propagation bị dừng nhưng không có handler nào chạy
7. Với `none`: đi qua các handler khác

Chiến lược giải quyết "cuối cùng thắng" có nghĩa là nếu cả binding mặc định và binding người dùng đều định nghĩa `ctrl+k` trong context `Chat`, binding của người dùng được ưu tiên. Điều này được đánh giá tại thời điểm khớp bằng cách lặp qua các binding theo thứ tự định nghĩa và giữ kết quả khớp cuối cùng, thay vì xây dựng bản đồ ghi đè khi tải. Lợi thế: ghi đè đặc thù context được kết hợp tự nhiên. Người dùng có thể ghi đè `enter` trong `Chat` mà không ảnh hưởng đến `enter` trong `Confirmation`.

---

## Hỗ Trợ Chord

Binding `ctrl+x ctrl+k` là một chord: hai phím cùng nhau tạo thành một hành động duy nhất. Resolver quản lý điều này với một máy trạng thái.

Khi một phím đến:

1. Resolver thêm nó vào bất kỳ tiền tố chord đang chờ nào
2. Nó kiểm tra xem chord của binding nào bắt đầu với tiền tố này. Nếu có, nó trả về `chord_started` và lưu các phím đang chờ
3. Nếu chord đầy đủ khớp chính xác với một binding, nó trả về `match` và xóa trạng thái đang chờ
4. Nếu tiền tố chord không khớp với gì, nó trả về `chord_cancelled`

Một component `ChordInterceptor` chặn tất cả input trong trạng thái chờ chord. Nó có timeout 1000ms -- nếu phím thứ hai không đến trong vòng một giây, chord bị hủy và phím đầu tiên bị loại bỏ. `KeybindingContext` cung cấp `pendingChordRef` để truy cập đồng bộ vào trạng thái đang chờ, tránh độ trễ cập nhật trạng thái React có thể khiến phím thứ hai được xử lý trước khi cập nhật trạng thái của phím đầu tiên hoàn thành.

Thiết kế chord tránh che khuất các phím chỉnh sửa readline. Không có chord, keybinding cho "kill agents" có thể là `ctrl+k` -- nhưng đó là "kill to end of line" của readline, mà người dùng mong đợi trong một terminal text input. Bằng cách sử dụng `ctrl+x` làm tiền tố (phù hợp với quy ước tiền tố chord của readline), hệ thống có được một không gian tên của các binding không xung đột với các phím tắt chỉnh sửa một phím.

Triển khai xử lý một trường hợp biên mà hầu hết các hệ thống chord bỏ lỡ: điều gì xảy ra khi người dùng nhấn `ctrl+x` nhưng sau đó gõ một ký tự không thuộc bất kỳ chord nào? Không có xử lý cẩn thận, ký tự đó sẽ bị nuốt -- chord interceptor đã tiêu thụ input, chord bị hủy, và ký tự biến mất. `ChordInterceptor` của Claude Code trả về `chord_cancelled` trong trường hợp này, khiến input đang chờ bị loại bỏ nhưng cho phép ký tự không khớp đi qua xử lý input bình thường. Ký tự không bị mất; chỉ tiền tố chord bị loại bỏ. Điều này phù hợp với hành vi người dùng mong đợi từ tiền tố chord kiểu Emacs.

---

## Vim Mode

### Máy Trạng Thái

Triển khai vim là một máy trạng thái thuần túy với kiểm tra kiểu toàn diện. Các kiểu là tài liệu:

```typescript
export type VimState =
  | { mode: 'INSERT'; insertedText: string }
  | { mode: 'NORMAL'; command: CommandState }

export type CommandState =
  | { type: 'idle' }
  | { type: 'count'; digits: string }
  | { type: 'operator'; op: Operator; count: number }
  | { type: 'operatorCount'; op: Operator; count: number; digits: string }
  | { type: 'operatorFind'; op: Operator; count: number; find: FindType }
  | { type: 'operatorTextObj'; op: Operator; count: number; scope: TextObjScope }
  | { type: 'find'; find: FindType; count: number }
  | { type: 'g'; count: number }
  | { type: 'operatorG'; op: Operator; count: number }
  | { type: 'replace'; count: number }
  | { type: 'indent'; dir: '>' | '<'; count: number }
```

Đây là một discriminated union với 12 biến thể. Kiểm tra toàn diện của TypeScript đảm bảo rằng mọi câu lệnh `switch` trên `CommandState.type` xử lý tất cả 12 trường hợp. Thêm một trạng thái mới vào union khiến mỗi switch không đầy đủ tạo ra lỗi biên dịch. Máy trạng thái không thể có các trạng thái chết hoặc chuyển tiếp bị thiếu -- hệ thống kiểu cấm điều đó.

Lưu ý cách mỗi trạng thái mang chính xác dữ liệu cần thiết cho chuyển tiếp tiếp theo. Trạng thái `operator` biết operator nào (`op`) và count trước đó. Trạng thái `operatorCount` thêm bộ tích lũy chữ số (`digits`). Trạng thái `operatorTextObj` thêm scope (`inner` hoặc `around`). Không trạng thái nào mang dữ liệu không cần. Đây không chỉ là sở thích tốt -- nó ngăn một lớp toàn bộ lỗi nơi handler đọc dữ liệu cũ từ lệnh trước. Nếu bạn đang ở trạng thái `find`, bạn có một `FindType` và một `count`. Bạn không có operator, vì không có operator nào đang chờ. Kiểu làm cho trạng thái không thể trở nên không thể biểu diễn.

Sơ đồ trạng thái kể câu chuyện:

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> count: 1-9
    idle --> operator: d/c/y
    idle --> find: f/F/t/T
    idle --> g_prefix: g
    idle --> replace: r
    idle --> indent: > / <

    count --> operator: d/c/y
    count --> find: f/F/t/T
    count --> idle: motion thực thi

    operator --> idle: motion thực thi (dw, d$)
    operator --> idle: tự lặp lại (dd)
    operator --> operatorCount: 2-9
    operator --> operatorTextObj: i/a
    operator --> operatorFind: f/F/t/T

    operatorCount --> idle: motion thực thi (d2w)
    operatorTextObj --> idle: object thực thi (di")
    operatorFind --> idle: ký tự thực thi (dfa)

    find --> idle: ký tự tìm thấy/không tìm thấy
    g_prefix --> idle: gg, gj, gk
    replace --> idle: ký tự thay thế
    indent --> idle: lặp lại (>>, <<)
```

Từ `idle`, nhấn `d` vào trạng thái `operator`. Từ `operator`, nhấn `w` thực thi `delete` với motion `w`. Nhấn `d` lần nữa (`dd`) kích hoạt xóa dòng. Nhấn `2` vào `operatorCount`, vì vậy `d2w` trở thành "xóa 2 từ tiếp theo." Nhấn `i` vào `operatorTextObj`, vì vậy `di"` trở thành "xóa bên trong dấu nháy kép." Mọi trạng thái trung gian mang chính xác ngữ cảnh cần thiết cho chuyển tiếp tiếp theo -- không hơn, không kém.

### Chuyển Tiếp Như Hàm Thuần Túy

Hàm `transition()` dispatch trên kiểu trạng thái hiện tại đến một trong 10 hàm handler. Mỗi hàm trả về một `TransitionResult`:

```typescript
type TransitionResult = {
  next?: CommandState;    // Trạng thái mới (bỏ qua = ở trạng thái hiện tại)
  execute?: () => void;   // Side effect (bỏ qua = chưa có hành động)
}
```

Side effect được trả về, không được thực thi. Hàm transition là thuần túy -- với một trạng thái và một phím, nó trả về trạng thái tiếp theo và tùy chọn một closure thực hiện hành động. Người gọi quyết định khi nào chạy effect. Điều này làm cho máy trạng thái có thể kiểm tra tầm thường: cung cấp cho nó các trạng thái và phím, khẳng định trên các trạng thái được trả về, bỏ qua các closure. Nó cũng có nghĩa là hàm transition không có phụ thuộc vào trạng thái editor, vị trí cursor, hay nội dung bộ đệm. Những chi tiết đó được capture bởi closure tại thời điểm tạo, không được tiêu thụ bởi máy trạng thái tại thời điểm chuyển tiếp.

Handler `fromIdle` là điểm vào và bao gồm toàn bộ từ vựng vim:

- **Tiền tố Count**: `1-9` vào trạng thái `count`, tích lũy chữ số. `0` là đặc biệt -- đó là motion "đầu dòng", không phải chữ số count, trừ khi đã tích lũy chữ số
- **Operator**: `d`, `c`, `y` vào trạng thái `operator`, chờ một motion hoặc text object để định nghĩa phạm vi
- **Find**: `f`, `F`, `t`, `T` vào trạng thái `find`, chờ một ký tự để tìm kiếm
- **G-prefix**: `g` vào trạng thái `g` cho các lệnh composite (`gg`, `gj`, `gk`)
- **Replace**: `r` vào trạng thái `replace`, chờ ký tự thay thế
- **Indent**: `>`, `<` vào trạng thái `indent` (cho `>>` và `<<`)
- **Motion đơn giản**: `h/j/k/l/w/b/e/W/B/E/0/^/$` thực thi ngay lập tức, di chuyển cursor
- **Lệnh tức thì**: `x` (xóa ký tự), `~` (chuyển đổi chữ hoa/thường), `J` (nối dòng), `p/P` (dán), `D/C/Y` (phím tắt operator), `G` (đến cuối), `.` (dot-repeat), `;/,` (lặp lại find), `u` (undo), `i/I/a/A/o/O` (vào insert mode)

### Motion, Operator, và Text Object

**Motion** là các hàm thuần túy ánh xạ một phím đến một vị trí cursor. `resolveMotion(key, cursor, count)` áp dụng motion `count` lần, dừng sớm nếu cursor ngừng di chuyển (bạn không thể di chuyển trái qua cột 0). Dừng sớm này quan trọng cho `3w` ở cuối dòng -- nó dừng ở từ cuối cùng thay vì bao quanh hoặc báo lỗi.

Motion được phân loại theo cách chúng tương tác với operator:

- **Exclusive** (mặc định) -- ký tự tại đích KHÔNG được bao gồm trong phạm vi. `dw` xóa đến nhưng không bao gồm ký tự đầu tiên của từ tiếp theo
- **Inclusive** (`e`, `E`, `$`) -- ký tự tại đích ĐƯỢC bao gồm. `de` xóa qua ký tự cuối cùng của từ hiện tại
- **Linewise** (`j`, `k`, `G`, `gg`, `gj`, `gk`) -- khi được sử dụng với operator, phạm vi mở rộng để bao gồm các dòng đầy đủ. `dj` xóa dòng hiện tại và dòng dưới, không chỉ các ký tự giữa hai vị trí cursor

**Operator** áp dụng cho một phạm vi. `delete` xóa văn bản và lưu vào register. `change` xóa văn bản và vào insert mode. `yank` sao chép vào register mà không sửa đổi. Trường hợp đặc biệt `cw`/`cW` tuân theo quy ước vim: change-word đến cuối từ hiện tại, không phải đầu từ tiếp theo (không giống `dw`).

Một trường hợp biên thú vị: snap chip `[Image #N]`. Khi một word motion đến bên trong một chip tham chiếu hình ảnh (được hiển thị như một đơn vị trực quan duy nhất trong terminal), phạm vi mở rộng để bao gồm toàn bộ chip. Điều này ngăn các lần xóa một phần của những gì người dùng nhận thức là một phần tử nguyên tử -- bạn không thể xóa một nửa `[Image #3]` vì hệ thống motion coi toàn bộ chip như một từ duy nhất.

Các lệnh bổ sung bao gồm toàn bộ từ vựng vim mong đợi: `x` (xóa ký tự), `r` (thay thế ký tự), `~` (chuyển đổi chữ hoa/thường), `J` (nối dòng), `p`/`P` (dán với nhận thức linewise/characterwise), `>>` / `<<` (thụt lề/bỏ thụt lề với điểm dừng 2-space), `o`/`O` (mở dòng dưới/trên và vào insert mode).

**Text object** tìm ranh giới xung quanh cursor. Chúng trả lời câu hỏi: "'thứ' cursor đang ở trong là gì?"

Các word object (`iw`, `aw`, `iW`, `aW`) phân đoạn văn bản thành grapheme, phân loại mỗi ký tự là word-character, khoảng trắng, hoặc dấu câu, và mở rộng lựa chọn đến ranh giới từ. Biến thể `i` (inner) chỉ chọn từ. Biến thể `a` (around) bao gồm khoảng trắng xung quanh -- khoảng trắng theo sau được ưu tiên, dự phòng sang khoảng trắng trước nếu ở cuối dòng. Các biến thể chữ hoa (`W`, `aW`) coi bất kỳ chuỗi không có khoảng trắng nào là một từ, bỏ qua ranh giới dấu câu.

Các quote object (`i"`, `a"`, `i'`, `a'`, `` i` ``, `` a` ``) tìm các dấu nháy ghép đôi trên dòng hiện tại. Các cặp được khớp theo thứ tự (dấu nháy đầu tiên và thứ hai tạo thành một cặp, dấu nháy thứ ba và thứ tư tạo thành cặp tiếp theo, v.v.). Nếu cursor nằm giữa dấu nháy đầu tiên và thứ hai, đó là kết quả khớp. Biến thể `a` bao gồm các ký tự dấu nháy; biến thể `i` loại trừ chúng.

Các bracket object (`ib`/`i(`, `ab`/`a(`, `i[`/`a[`, `iB`/`i{`/`aB`/`a{`, `i<`/`a<`) thực hiện tìm kiếm theo dõi độ sâu cho các dấu phân cách phù hợp. Chúng tìm kiếm ra ngoài từ cursor, duy trì số lượng lồng nhau, cho đến khi tìm thấy cặp phù hợp ở độ sâu không. Điều này xử lý đúng dấu ngoặc lồng nhau -- `d i (` bên trong `foo((bar))` xóa `bar`, không phải `(bar)`.

### Trạng Thái Bền Vững và Dot-Repeat

Vim mode duy trì một `PersistentState` tồn tại qua các lệnh -- "bộ nhớ" làm cho vim cảm thấy như vim:

```typescript
interface PersistentState {
  lastChange: RecordedChange;   // Cho dot-repeat
  lastFind: { type: FindType; char: string };  // Cho ; và ,
  register: string;             // Bộ đệm yank
  registerIsLinewise: boolean;  // Flag hành vi dán
}
```

Mọi lệnh đột biến tự ghi lại như một `RecordedChange` -- một discriminated union bao gồm insert, operator+motion, operator+textObj, operator+find, replace, delete-char, toggle-case, indent, open-line, và join. Lệnh `.` phát lại `lastChange` từ trạng thái bền vững, sử dụng count, operator, và motion đã ghi lại để tái tạo chính xác cùng chỉnh sửa tại vị trí cursor hiện tại.

Find-repeat (`;` và `,`) sử dụng `lastFind`. Lệnh `;` lặp lại find cuối cùng theo cùng hướng. Lệnh `,` đảo ngược hướng: `f` trở thành `F`, `t` trở thành `T`, và ngược lại. Điều này có nghĩa là sau `fa` (tìm 'a' tiếp theo), `;` tìm 'a' tiếp theo về phía trước và `,` tìm 'a' tiếp theo về phía sau -- mà người dùng không cần nhớ hướng họ đang tìm kiếm.

Register theo dõi văn bản đã yank và xóa. Khi nội dung register kết thúc bằng `\n`, nó được đánh dấu là linewise, thay đổi hành vi dán: `p` chèn bên dưới dòng hiện tại (không phải sau cursor), và `P` chèn bên trên. Sự phân biệt này vô hình với người dùng nhưng quan trọng cho luồng làm việc "xóa một dòng, dán nó ở nơi khác" mà người dùng vim phụ thuộc vào liên tục.

---

## Cuộn Ảo

Các phiên Claude Code dài tạo ra các cuộc hội thoại dài. Một phiên debug nặng có thể tạo ra 200+ tin nhắn, mỗi tin nhắn chứa markdown, code block, kết quả sử dụng công cụ, và bản ghi phân quyền. Không có ảo hóa, React sẽ duy trì 200+ cây con component trong bộ nhớ, mỗi cây với trạng thái, effect, và bộ nhớ cache memoization của riêng nó. Cây DOM sẽ chứa hàng nghìn node. Yoga layout sẽ truy cập tất cả chúng trên mỗi frame. Terminal sẽ không thể sử dụng được.

Component `VirtualMessageList` giải quyết điều này bằng cách chỉ render các tin nhắn hiển thị trong viewport cộng với một bộ đệm nhỏ ở trên và dưới. Trong một cuộc hội thoại với hàng trăm tin nhắn, đây là sự khác biệt giữa mount 500 cây con React (mỗi cây với phân tích markdown, highlight cú pháp, và block sử dụng công cụ) và mount 15.

Component duy trì:

- **Bộ nhớ cache chiều cao** cho mỗi tin nhắn, bị vô hiệu hóa khi số cột terminal thay đổi
- **Jump handle** để điều hướng tìm kiếm transcript (nhảy đến chỉ mục, kết quả khớp tiếp theo/trước)
- **Trích xuất văn bản tìm kiếm** với hỗ trợ warm-cache (làm chữ thường tất cả tin nhắn trước khi người dùng nhập `/`)
- **Theo dõi sticky prompt** -- khi người dùng cuộn ra khỏi input, văn bản prompt cuối cùng của họ xuất hiện ở trên như ngữ cảnh
- **Điều hướng message action** -- điều hướng lựa chọn tin nhắn dựa trên cursor cho tính năng rewind

Hook `useVirtualScroll` tính toán tin nhắn nào cần mount dựa trên `scrollTop`, `viewportHeight`, và chiều cao tin nhắn tích lũy. Nó duy trì giới hạn clamp cuộn trên `ScrollBox` để ngăn màn hình trống khi các lần gọi `scrollTo` nhanh vượt qua re-render bất đồng bộ của React -- một vấn đề cổ điển với danh sách ảo hóa nơi vị trí cuộn có thể vượt qua cập nhật DOM.

Sự tương tác giữa cuộn ảo và bộ nhớ cache token markdown đáng chú ý. Khi một tin nhắn cuộn ra khỏi viewport, cây con React của nó bị unmount. Khi người dùng cuộn lại, cây con remount. Không có caching, điều này sẽ có nghĩa là phân tích lại markdown cho mỗi tin nhắn mà người dùng cuộn qua. Bộ nhớ cache LRU cấp module (500 mục nhập, được khóa bởi hash nội dung) đảm bảo rằng lần gọi `marked.lexer()` tốn kém xảy ra nhiều nhất một lần cho mỗi nội dung tin nhắn duy nhất, bất kể component mount và unmount bao nhiêu lần.

Component `ScrollBox` cung cấp một API imperative qua `useImperativeHandle`:

- `scrollTo(y)` -- cuộn tuyệt đối, phá vỡ chế độ sticky-scroll
- `scrollBy(dy)` -- tích lũy vào `pendingScrollDelta`, được drain bởi renderer ở tốc độ có giới hạn
- `scrollToElement(el, offset)` -- trì hoãn đọc vị trí đến thời điểm render qua `scrollAnchor`
- `scrollToBottom()` -- bật lại chế độ sticky-scroll
- `setClampBounds(min, max)` -- ràng buộc cửa sổ cuộn ảo

Tất cả đột biến cuộn đi trực tiếp đến thuộc tính node DOM và lên lịch render qua microtask, bỏ qua reconciler của React. Lần gọi `markScrollActivity()` báo hiệu cho các interval nền (spinner, timer) bỏ qua tick tiếp theo của chúng, giảm tranh chấp event-loop trong khi cuộn đang hoạt động. Đây là một mẫu lên lịch hợp tác: đường dẫn cuộn thông báo cho công việc nền "Tôi đang trong một hoạt động nhạy cảm với độ trễ, hãy nhường đường." Các interval nền kiểm tra flag này trước khi lên lịch tick tiếp theo và trì hoãn một frame nếu đang cuộn. Kết quả là cuộn mượt mà nhất quán ngay cả khi nhiều spinner và timer đang chạy nền.

---

## Áp Dụng Điều Này: Xây Dựng Hệ Thống Keybinding Nhận Biết Ngữ Cảnh

Kiến trúc keybinding của Claude Code cung cấp một mẫu cho bất kỳ ứng dụng nào có input modal -- editor, IDE, công cụ vẽ, terminal multiplexer. Những hiểu biết chính:

**Tách binding khỏi handler.** Binding là dữ liệu (phím nào ánh xạ đến tên hành động nào). Handler là code (điều gì xảy ra khi hành động kích hoạt). Giữ chúng tách biệt có nghĩa là binding có thể được serialize thành JSON để người dùng tùy chỉnh, trong khi handler ở lại trong các component sở hữu trạng thái liên quan. Người dùng có thể ràng buộc lại `ctrl+k` sang `chat:submit` mà không cần chạm vào bất kỳ code component nào.

**Context như một khái niệm first-class.** Thay vì một keymap phẳng, định nghĩa các context kích hoạt và ngừng hoạt động dựa trên trạng thái ứng dụng. Khi một dialog mở ra, context `Confirmation` kích hoạt và các binding của nó được ưu tiên so với binding `Chat`. Khi dialog đóng, binding `Chat` tiếp tục. Điều này loại bỏ canh soup điều kiện của `if (dialogOpen && key === 'y')` rải rác qua các event handler.

**Trạng thái chord như một máy tường minh.** Chuỗi nhiều phím (chord) không phải là trường hợp đặc biệt của binding một phím -- chúng là một loại binding khác đòi hỏi một máy trạng thái với ngữ nghĩa timeout và hủy bỏ. Làm cho điều này tường minh (với một component `ChordInterceptor` chuyên dụng và `pendingChordRef`) ngăn các lỗi tinh vi nơi phím thứ hai của chord được tiêu thụ bởi một handler khác vì cập nhật trạng thái của React chưa lan truyền.

**Dành riêng sớm, cảnh báo rõ ràng.** Xác định các phím không thể ràng buộc lại (phím tắt hệ thống, ký tự điều khiển terminal) tại thời điểm định nghĩa, không phải tại thời điểm giải quyết. Khi người dùng cố gắng ràng buộc `ctrl+c`, hiển thị lỗi trong khi tải cấu hình thay vì chấp nhận lặng lẽ một binding sẽ không bao giờ kích hoạt. Đây là sự khác biệt giữa một hệ thống keybinding hoạt động và một hệ thống tạo ra các báo cáo lỗi bí ẩn.

**Thiết kế cho sự đa dạng terminal.** Hệ thống keybinding của Claude Code định nghĩa các lựa chọn thay thế đặc thù nền tảng ở cấp độ binding, không phải cấp độ handler. Dán hình ảnh là `ctrl+v` hoặc `alt+v` tùy thuộc vào OS. Chuyển đổi chế độ là `shift+tab` hoặc `meta+m` tùy thuộc vào hỗ trợ VT mode. Handler cho mỗi hành động giống nhau bất kể phím nào kích hoạt nó. Điều này có nghĩa là kiểm tra bao gồm một đường dẫn code cho mỗi hành động, không phải một đường dẫn cho mỗi tổ hợp nền tảng-phím. Và khi một quirk terminal mới xuất hiện (Windows Terminal thiếu VT mode trước Node 24.2.0, chẳng hạn), sửa chữa là một điều kiện duy nhất trong định nghĩa binding, không phải một tập hợp rải rác các kiểm tra `if (platform === 'windows')` trong code handler.

**Cung cấp lối thoát.** Cơ chế unbinding hành động null nhỏ nhưng quan trọng. Người dùng chạy Claude Code bên trong terminal multiplexer có thể thấy rằng `ctrl+t` (chuyển đổi todo) xung đột với phím tắt chuyển tab của multiplexer. Bằng cách thêm `{ "ctrl+t": null }` vào keybindings.json của họ, họ tắt hoàn toàn binding. Nhấn phím đi qua multiplexer. Không có null unbinding, lựa chọn duy nhất của người dùng sẽ là ràng buộc lại `ctrl+t` sang một số hành động khác họ không muốn, hoặc tái cấu hình multiplexer -- không cái nào là trải nghiệm tốt.

Triển khai vim mode thêm một bài học nữa: **làm cho hệ thống kiểu thực thi máy trạng thái của bạn**. Union `CommandState` 12 biến thể làm cho không thể quên một trạng thái trong câu lệnh switch. Kiểu `TransitionResult` tách biệt thay đổi trạng thái khỏi side effect, làm cho máy có thể kiểm tra như một hàm thuần túy. Nếu ứng dụng của bạn có input modal, biểu diễn các chế độ như một discriminated union và để compiler kiểm tra tính toàn diện. Thời gian dành để định nghĩa các kiểu hoàn trả chính nó trong các lỗi runtime đã loại bỏ.

Hãy xem xét lựa chọn thay thế: một triển khai vim sử dụng trạng thái có thể đột biến và điều kiện imperative. Handler `fromOperator` sẽ là một tổ của các kiểm tra `if (mode === 'operator' && pendingCount !== null && isDigit(key))`, với mỗi nhánh đột biến các biến dùng chung. Thêm một trạng thái mới (giả sử chế độ ghi macro) sẽ đòi hỏi kiểm tra từng nhánh để đảm bảo trạng thái mới được xử lý. Với discriminated union, compiler thực hiện kiểm tra -- PR thêm biến thể mới sẽ không build cho đến khi mỗi câu lệnh switch xử lý nó.

Đây là bài học sâu sắc hơn của hệ thống input Claude Code: ở mỗi lớp -- tokenizer, parser, keybinding resolver, máy trạng thái vim -- kiến trúc chuyển đổi input không có cấu trúc thành các cấu trúc được đánh kiểu, được xử lý toàn diện càng sớm càng tốt. Byte thô trở thành `ParsedKey` tại ranh giới parser. `ParsedKey` trở thành tên hành động tại ranh giới keybinding. Tên hành động trở thành một typed handler tại ranh giới component. Mỗi chuyển đổi thu hẹp không gian trạng thái có thể, và mỗi thu hẹp được thực thi bởi hệ thống kiểu của TypeScript. Vào thời điểm một phím nhấn đến logic ứng dụng, sự mơ hồ đã biến mất. Không có "nếu phím là undefined thì sao?" Không có "nếu tổ hợp modifier là không thể thì sao?" Các kiểu đã cấm những trạng thái đó tồn tại.

Hai chương cùng nhau kể một câu chuyện. Chương 13 cho thấy cách hệ thống rendering loại bỏ công việc không cần thiết -- blitting các vùng không thay đổi, interning các giá trị lặp lại, diffing ở cấp độ cell, theo dõi damage bound. Chương 14 cho thấy cách hệ thống input loại bỏ sự mơ hồ -- phân tích năm giao thức thành một kiểu, giải quyết phím với các binding theo ngữ cảnh, biểu diễn trạng thái modal như union toàn diện. Hệ thống rendering trả lời "làm thế nào để vẽ 24.000 cell 60 lần mỗi giây?" Hệ thống input trả lời "làm thế nào để biến một luồng byte thành hành động có nghĩa qua một hệ sinh thái phân mảnh?" Cả hai câu trả lời đều tuân theo cùng một nguyên tắc: đẩy độ phức tạp đến các ranh giới, nơi nó có thể được xử lý một lần và chính xác, để mọi thứ downstream hoạt động trên dữ liệu sạch, được đánh kiểu, được giới hạn tốt. Terminal là hỗn loạn. Ứng dụng là trật tự. Code ranh giới thực hiện công việc khó khăn chuyển đổi một thứ thành thứ kia.

---

## Tóm Tắt: Hai Hệ Thống, Một Triết Lý Thiết Kế

Chương 13 và 14 bao gồm hai nửa của giao diện terminal: output và input. Mặc dù có những mối quan tâm khác nhau, cả hai hệ thống đều tuân theo các nguyên tắc kiến trúc giống nhau.

**Interning và indirection.** Hệ thống rendering intern các ký tự, style, và hyperlink vào các pool, thay thế so sánh chuỗi bằng so sánh số nguyên qua toàn bộ đường dẫn hot path. Hệ thống input intern các escape sequence thành các đối tượng `ParsedKey` có cấu trúc tại ranh giới parser, thay thế khớp mẫu cấp byte bằng truy cập trường được đánh kiểu qua toàn bộ đường dẫn handler.

**Loại bỏ công việc theo lớp.** Hệ thống rendering xếp chồng năm tối ưu hóa (dirty flag, blit, damage rectangle, diff cấp cell, tối ưu hóa patch) mỗi cái loại bỏ một loại tính toán không cần thiết. Hệ thống input xếp chồng ba (tokenizer, parser giao thức, keybinding resolver) mỗi cái loại bỏ một loại mơ hồ.

**Hàm thuần túy và máy trạng thái được đánh kiểu.** Vim mode là một máy trạng thái thuần túy với các chuyển tiếp được đánh kiểu. Keybinding resolver là một hàm thuần túy từ (key, contexts, chord-state) đến kết quả giải quyết. Pipeline rendering là một hàm thuần túy từ (cây DOM, màn hình trước) đến (màn hình mới, patch). Side effect xảy ra ở các ranh giới -- ghi vào stdout, dispatch đến React -- không phải trong logic cốt lõi.

**Suy giảm duyên dáng qua các môi trường.** Hệ thống rendering thích nghi với kích thước terminal, hỗ trợ alt-screen, và tính khả dụng của giao thức synchronized-update. Hệ thống input thích nghi với giao thức Kitty keyboard, xterm modifyOtherKeys, chuỗi VT cũ, và các yêu cầu multiplexer passthrough. Không hệ thống nào yêu cầu một terminal cụ thể để hoạt động; cả hai đều tốt hơn trên các terminal có khả năng hơn.

Các nguyên tắc này không đặc thù cho ứng dụng terminal. Chúng áp dụng cho bất kỳ hệ thống nào phải xử lý input tần số cao và tạo ra output độ trễ thấp qua một tập hợp môi trường runtime đa dạng. Terminal chỉ là một môi trường nơi các ràng buộc đủ sắc nét để vi phạm các nguyên tắc này tạo ra suy giảm có thể thấy ngay lập tức -- một frame bị bỏ, một phím nhấn bị nuốt, một nhấp nháy. Sự sắc nét đó làm cho nó trở thành một giáo viên xuất sắc.

Chương tiếp theo chuyển từ lớp UI sang lớp giao thức: cách Claude Code triển khai MCP -- giao thức công cụ phổ quát cho phép bất kỳ dịch vụ bên ngoài nào trở thành một công cụ first-class. Giao diện terminal UI xử lý cột mốc cuối của trải nghiệm người dùng -- chuyển đổi cấu trúc dữ liệu thành pixel trên màn hình và phím nhấn thành hành động ứng dụng. MCP xử lý cột mốc đầu của khả năng mở rộng -- khám phá, kết nối, và thực thi các công cụ sống bên ngoài codebase của agent. Giữa chúng, hệ thống bộ nhớ (Chương 11) và hệ thống skill/hook (Chương 12) định nghĩa các lớp thông minh và điều khiển. Trần chất lượng của toàn bộ hệ thống phụ thuộc vào cả bốn: không có lượng thông minh mô hình nào bù đắp được cho một UI chậm, và không có lượng hiệu suất rendering nào bù đắp được cho một mô hình không thể tiếp cận các công cụ nó cần.
