# Chapter 16: Điều Khiển Từ Xa và Thực Thi Trên Đám Mây

## Tác Nhân Vươn Ra Ngoài Localhost

Mọi chương trước đều giả định rằng Claude Code chạy trên cùng một máy với nơi chứa mã nguồn. Terminal là local. Hệ thống tệp là local. Phản hồi từ model stream trở về một tiến trình sở hữu cả bàn phím lẫn thư mục làm việc.

Giả định đó sụp đổ ngay khi bạn muốn điều khiển Claude Code từ trình duyệt, chạy nó trong một container trên đám mây, hoặc phơi bày nó như một dịch vụ trên mạng nội bộ. Tác nhân (agent) cần cách nhận lệnh từ trình duyệt web, ứng dụng di động, hoặc pipeline tự động -- chuyển tiếp các yêu cầu xác nhận quyền (permission prompt) đến người dùng không ngồi trực tiếp tại terminal, và định tuyến lưu lượng API qua hạ tầng có thể tiêm thêm thông tin xác thực hoặc kết thúc TLS thay mặt tác nhân.

Claude Code giải quyết điều này bằng bốn hệ thống, mỗi hệ thống xử lý một topo mạng khác nhau:

<div class="diagram-grid">

```mermaid
graph TB
    subgraph "Bridge v1: Dựa trên Poll"
        CLI1[CLI Cục Bộ] -->|Đăng ký| ENV[Environments API]
        ENV -->|Poll tìm công việc| CLI1
        CLI1 -->|"WebSocket đọc<br/>HTTP POST ghi"| WEB1[Giao Diện Web]
    end
```

```mermaid
graph TB
    subgraph "Bridge v2: Session Trực Tiếp"
        CLI2[CLI Cục Bộ] -->|Tạo session| SESSION[Session API]
        CLI2 -->|"SSE đọc<br/>CCRClient ghi"| WEB2[Giao Diện Web]
    end
```

```mermaid
graph TB
    subgraph "Direct Connect"
        CLIENT[Client Từ Xa] -->|"WebSocket (URL cc://)"| SERVER[Server CLI Cục Bộ]
    end
```

```mermaid
graph TB
    subgraph "Upstream Proxy"
        CONTAINER[CCR Container] -->|Đường hầm WebSocket| INFRA[Hạ Tầng Anthropic]
        INFRA -->|Tiêm thông tin xác thực| UPSTREAM[API Bên Thứ Ba]
    end
```

</div>

Các hệ thống này có chung một triết lý thiết kế: đọc và ghi là bất đối xứng (asymmetric), kết nối lại là tự động, và sự cố giảm nhẹ một cách duyên dáng.

---

## Bridge v1: Poll, Dispatch, Spawn

Bridge v1 là hệ thống điều khiển từ xa dựa trên môi trường (environment). Khi một lập trình viên chạy `claude remote-control`, CLI đăng ký với Environments API, poll tìm công việc, và tạo ra tiến trình con cho mỗi session.

Trước khi đăng ký, một loạt kiểm tra pre-flight được chạy: cổng tính năng runtime, xác nhận OAuth token, kiểm tra chính sách tổ chức, phát hiện token chết (backoff đa tiến trình sau ba lần thất bại liên tiếp với cùng token hết hạn), và làm mới token chủ động loại bỏ khoảng 9% lần đăng ký vốn sẽ thất bại ngay lần thử đầu tiên.

Sau khi đăng ký, bridge vào một vòng lặp long-poll. Các mục công việc đến dưới dạng session (với trường `secret` chứa session token, URL API cơ sở, cấu hình MCP, và biến môi trường) hoặc healthcheck. Bridge giới hạn thông báo log "không có công việc" xuống còn mỗi 100 poll trống.

Mỗi session tạo ra tiến trình Claude Code con giao tiếp qua NDJSON trên stdin/stdout. Các yêu cầu xác nhận quyền chạy qua bridge transport đến giao diện web, nơi người dùng chấp thuận hoặc từ chối. Toàn bộ vòng giao tiếp phải hoàn thành trong khoảng 10-14 giây.

---

## Bridge v2: Session Trực Tiếp và SSE

Bridge v2 loại bỏ hoàn toàn lớp Environments API -- không đăng ký, không poll, không xác nhận (acknowledgment), không heartbeat, không hủy đăng ký. Động lực: v1 yêu cầu server phải biết khả năng của máy trước khi phân phối công việc. V2 thu gọn vòng đời xuống còn ba bước:

1. **Tạo session**: `POST /v1/code/sessions` với thông tin xác thực OAuth.
2. **Kết nối bridge**: `POST /v1/code/sessions/{id}/bridge`. Trả về `worker_jwt`, `api_base_url`, và `worker_epoch`. Mỗi lần gọi `/bridge` tăng epoch -- đây chính là hành động đăng ký.
3. **Mở transport**: SSE cho đọc, `CCRClient` cho ghi.

Lớp trừu tượng transport (`ReplBridgeTransport`) hợp nhất v1 và v2 phía sau một interface chung, vì vậy xử lý thông điệp không cần biết mình đang giao tiếp với thế hệ nào.

Khi kết nối SSE bị ngắt do lỗi 401, transport tái cấu trúc với thông tin xác thực mới từ lần gọi `/bridge` mới trong khi giữ nguyên con trỏ số thứ tự -- không có thông điệp nào bị mất. Đường ghi sử dụng closure `getAuthToken` theo từng instance thay vì biến môi trường toàn tiến trình, ngăn chặn rò rỉ JWT giữa các session chạy song song.

### FlushGate

Một vấn đề thứ tự tinh tế: bridge cần gửi lịch sử hội thoại trong khi chấp nhận ghi trực tiếp từ giao diện web. Nếu một lần ghi trực tiếp đến trong khi đang flush lịch sử, các thông điệp có thể được gửi không đúng thứ tự. `FlushGate` xếp hàng các lần ghi trực tiếp trong quá trình POST flush và xả chúng theo thứ tự khi POST hoàn thành.

### Làm Mới Token và Quản Lý Epoch

Bridge v2 chủ động làm mới worker JWT trước khi hết hạn. Một epoch mới cho server biết đây là cùng một worker với thông tin xác thực mới. Sự không khớp epoch (phản hồi 409) được xử lý quyết đoán: cả hai kết nối đóng lại và một ngoại lệ tháo gỡ ngăn xếp gọi, ngăn chặn tình huống split-brain.

---

## Định Tuyến Thông Điệp và Loại Trùng Lặp Echo

Cả hai thế hệ bridge đều dùng `handleIngressMessage()` làm router trung tâm:

1. Parse JSON, chuẩn hóa khóa thông điệp điều khiển.
2. Định tuyến `control_response` đến permission handler, `control_request` đến request handler.
3. Kiểm tra UUID với `recentPostedUUIDs` (loại trùng lặp echo) và `recentInboundUUIDs` (loại trùng lặp tái gửi).
4. Chuyển tiếp thông điệp người dùng đã được xác thực.

### BoundedUUIDSet: Tra Cứu O(1), Bộ Nhớ O(dung lượng)

Bridge có vấn đề echo -- thông điệp có thể vọng lại trên luồng đọc hoặc được gửi hai lần trong quá trình chuyển đổi transport. `BoundedUUIDSet` là một tập hợp giới hạn FIFO được hỗ trợ bởi circular buffer:

```typescript
class BoundedUUIDSet {
  private buffer: string[]
  private set: Set<string>
  private head = 0

  add(uuid: string): void {
    if (this.set.size >= this.capacity) {
      this.set.delete(this.buffer[this.head])
    }
    this.buffer[this.head] = uuid
    this.set.add(uuid)
    this.head = (this.head + 1) % this.capacity
  }

  has(uuid: string): boolean { return this.set.has(uuid) }
}
```

Hai instance chạy song song, mỗi instance có dung lượng 2000. Tra cứu O(1) qua Set, bộ nhớ O(dung lượng) qua loại bỏ circular buffer, không có timer hay TTL. Các kiểu con của control request không xác định sẽ nhận phản hồi lỗi, không phải im lặng -- ngăn server chờ phản hồi không bao giờ đến.

---

## Thiết Kế Bất Đối Xứng: Đọc Liên Tục, HTTP POST Ghi

Giao thức CCR sử dụng transport bất đối xứng: đọc chạy qua kết nối liên tục (WebSocket hoặc SSE), ghi đi qua HTTP POST. Điều này phản ánh sự bất đối xứng cơ bản trong mô hình giao tiếp.

Đọc có tần suất cao, độ trễ thấp, do server khởi tạo -- hàng trăm thông điệp nhỏ mỗi giây trong quá trình stream token. Kết nối liên tục là lựa chọn duy nhất hợp lý. Ghi có tần suất thấp, do client khởi tạo, và yêu cầu xác nhận -- thông điệp mỗi phút, không phải mỗi giây. HTTP POST cung cấp độ tin cậy gửi, tính idempotency qua UUID, và tích hợp tự nhiên với load balancer.

Cố gắng hợp nhất chúng trên một WebSocket duy nhất tạo ra sự kết đôi: nếu WebSocket bị ngắt trong khi ghi, bạn cần logic thử lại và phải phân biệt "chưa gửi" với "đã gửi nhưng mất xác nhận." Các kênh riêng biệt cho phép tối ưu hóa độc lập từng kênh.

---

## Quản Lý Session Từ Xa

`SessionsWebSocket` quản lý phía client của kết nối CCR WebSocket. Chiến lược kết nối lại của nó phân biệt giữa các loại thất bại:

| Thất bại | Chiến lược |
|---------|----------|
| 4003 (không được phép) | Dừng ngay, không thử lại |
| 4001 (không tìm thấy session) | Tối đa 3 lần thử lại, backoff tuyến tính (tạm thời trong quá trình compaction) |
| Tạm thời khác | Backoff theo cấp số nhân, tối đa 5 lần thử |

Type guard `isSessionsMessage()` chấp nhận bất kỳ đối tượng nào có trường `type` dạng chuỗi -- cố ý cho phép rộng rãi. Một danh sách cho phép cứng sẽ im lặng bỏ qua các kiểu thông điệp mới trước khi client được cập nhật.

---

## Direct Connect: Server Cục Bộ

Direct Connect là topo đơn giản nhất: Claude Code chạy như một server và các client kết nối qua WebSocket. Không có trung gian đám mây, không có OAuth token.

Session có năm trạng thái: `starting`, `running`, `detached`, `stopping`, `stopped`. Metadata được lưu vào `~/.claude/server-sessions.json` để tiếp tục qua các lần khởi động lại server. URL scheme `cc://` cung cấp địa chỉ rõ ràng cho các kết nối cục bộ.

---

## Upstream Proxy: Tiêm Thông Tin Xác Thực Trong Container

Upstream proxy chạy bên trong các CCR container và giải quyết một vấn đề cụ thể: tiêm thông tin xác thực của tổ chức vào lưu lượng HTTPS ra ngoài từ một container nơi tác nhân có thể thực thi các lệnh không đáng tin cậy.

Trình tự thiết lập được sắp xếp cẩn thận:

1. Đọc session token từ `/run/ccr/session_token`.
2. Đặt `prctl(PR_SET_DUMPABLE, 0)` qua Bun FFI -- chặn ptrace cùng UID vào heap tiến trình. Nếu không có điều này, một lệnh `gdb -p $PPID` được tiêm qua prompt có thể đánh cắp token từ bộ nhớ.
3. Tải xuống chứng chỉ CA upstream proxy và ghép với bundle CA hệ thống.
4. Khởi động relay CONNECT-to-WebSocket cục bộ trên một cổng ephemeral.
5. Hủy liên kết tệp token -- token giờ chỉ tồn tại trên heap.
6. Xuất biến môi trường cho tất cả tiến trình con.

Mọi bước đều thất bại mở (fail open): lỗi vô hiệu hóa proxy thay vì hủy session. Đây là sự đánh đổi đúng đắn -- proxy thất bại có nghĩa là một số tích hợp sẽ không hoạt động, nhưng chức năng cốt lõi vẫn khả dụng.

### Mã Hóa Protobuf Thủ Công

Các byte qua đường hầm được gói trong các thông điệp protobuf `UpstreamProxyChunk`. Schema rất đơn giản -- `message UpstreamProxyChunk { bytes data = 1; }` -- và Claude Code mã hóa nó bằng tay trong mười dòng thay vì kéo vào một runtime protobuf:

```typescript
export function encodeChunk(data: Uint8Array): Uint8Array {
  const varint: number[] = []
  let n = data.length
  while (n > 0x7f) { varint.push((n & 0x7f) | 0x80); n >>>= 7 }
  varint.push(n)
  const out = new Uint8Array(1 + varint.length + data.length)
  out[0] = 0x0a  // field 1, wire type 2
  out.set(varint, 1)
  out.set(data, 1 + varint.length)
  return out
}
```

Mười dòng thay thế toàn bộ một protobuf runtime. Một thông điệp một trường không đủ để biện minh cho một dependency -- gánh nặng bảo trì của phép thao tác bit thấp hơn nhiều so với rủi ro chuỗi cung ứng.

---

## Áp Dụng Điều Này: Thiết Kế Thực Thi Tác Nhân Từ Xa

**Tách biệt kênh đọc và ghi.** Khi đọc là luồng tần suất cao và ghi là RPC tần suất thấp, hợp nhất chúng tạo ra sự kết đôi không cần thiết. Để mỗi kênh thất bại và phục hồi độc lập.

**Giới hạn bộ nhớ loại trùng lặp.** Pattern BoundedUUIDSet cung cấp loại trùng lặp bộ nhớ cố định. Bất kỳ hệ thống gửi ít nhất một lần (at-least-once) nào cũng cần một buffer loại trùng lặp có giới hạn, không phải Set không giới hạn.

**Làm cho chiến lược kết nối lại tương xứng với tín hiệu thất bại.** Thất bại vĩnh viễn không nên thử lại. Thất bại tạm thời nên thử lại với backoff. Thất bại không rõ ràng nên thử lại với giới hạn thấp.

**Giữ bí mật chỉ trên heap trong môi trường đối kháng.** Đọc token từ tệp, vô hiệu hóa ptrace, và hủy liên kết tệp loại bỏ cả vectơ tấn công hệ thống tệp lẫn kiểm tra bộ nhớ.

**Thất bại mở cho các hệ thống phụ trợ.** Upstream proxy thất bại mở vì nó cung cấp chức năng nâng cao (tiêm thông tin xác thực), không phải chức năng cốt lõi (suy luận model).

Các hệ thống thực thi từ xa mã hóa một nguyên tắc sâu hơn: vòng lặp cốt lõi của tác nhân (Chapter 5) nên không phụ thuộc vào nơi lệnh đến và nơi kết quả đi. Bridge, Direct Connect, và upstream proxy là các lớp transport. Xử lý thông điệp, thực thi tool, và luồng xác nhận quyền phía trên chúng là giống nhau bất kể người dùng đang ngồi tại terminal hay ở phía bên kia của một WebSocket.

Chương tiếp theo xem xét mối quan tâm vận hành còn lại: hiệu suất -- cách Claude Code tận dụng từng mili giây và token trên toàn bộ quá trình khởi động, render, tìm kiếm, và chi phí API.
