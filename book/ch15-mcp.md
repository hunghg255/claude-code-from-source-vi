# Chương 15: MCP -- Giao Thức Tool Phổ Quát

## Tại Sao MCP Quan Trọng Hơn Cả Claude Code

Mọi chương khác trong cuốn sách này đều nói về cơ chế nội tại của Claude Code. Chương này thì khác. Model Context Protocol (Giao thức Ngữ cảnh Mô hình) là một đặc tả mở mà bất kỳ agent nào cũng có thể triển khai, và hệ thống con MCP của Claude Code là một trong những client production hoàn chỉnh nhất hiện có. Nếu bạn đang xây dựng một agent cần gọi các tool bên ngoài -- bất kỳ agent nào, bằng bất kỳ ngôn ngữ nào, trên bất kỳ mô hình nào -- thì các pattern trong chương này đều có thể áp dụng trực tiếp.

Đề xuất cốt lõi rất đơn giản: MCP định nghĩa một giao thức JSON-RPC 2.0 để khám phá và gọi tool giữa một client (agent) và một server (nhà cung cấp tool). Client gửi `tools/list` để khám phá những gì server cung cấp, rồi gửi `tools/call` để thực thi. Server mô tả mỗi tool bằng tên, mô tả, và JSON Schema cho các đầu vào của nó. Đó là toàn bộ hợp đồng. Mọi thứ còn lại -- chọn transport, xác thực, tải config, chuẩn hóa tên tool -- là công việc triển khai để biến một đặc tả sạch thành thứ gì đó tồn tại được khi chạm vào thực tế.

Triển khai MCP của Claude Code bao gồm bốn file cốt lõi: `types.ts`, `client.ts`, `auth.ts`, và `InProcessTransport.ts`. Cùng nhau, chúng hỗ trợ tám loại transport, bảy phạm vi cấu hình, khám phá OAuth qua hai RFC, và một lớp bọc tool giúp các MCP tool trông không khác gì các tool tích hợp sẵn -- cùng interface `Tool` được đề cập trong Chương 6. Chương này đi qua từng lớp một.

---

## Tám Loại Transport

Quyết định thiết kế đầu tiên trong bất kỳ tích hợp MCP nào là cách client nói chuyện với server. Claude Code hỗ trợ tám cấu hình transport:

```mermaid
flowchart TD
    Q{Where is the<br/>MCP server?}
    Q -->|Same machine| LOCAL
    Q -->|Remote service| REMOTE
    Q -->|Same process| INPROC
    Q -->|IDE extension| IDE

    subgraph LOCAL["Local Process"]
        STDIO["stdio<br/>stdin/stdout JSON-RPC<br/>Default, no auth"]
    end

    subgraph REMOTE["Remote Server"]
        HTTP["http (Streamable HTTP)<br/>Current spec, POST + optional SSE"]
        SSE["sse (Server-Sent Events)<br/>Legacy transport, pre-2025"]
        WS["ws (WebSocket)<br/>Bidirectional, rare"]
        PROXY["claudeai-proxy<br/>Via Claude.ai infrastructure"]
    end

    subgraph INPROC["In-Process"]
        SDK["sdk<br/>Control messages over stdin/stdout"]
        LINKED["InProcessTransport<br/>Direct function calls, 63 lines"]
    end

    subgraph IDE["IDE Extension"]
        SSEIDE["sse-ide"]
        WSIDE["ws-ide"]
    end

    style STDIO fill:#c8e6c9
    style HTTP fill:#bbdefb
```

Có ba lựa chọn thiết kế đáng chú ý. Thứ nhất, `stdio` là mặc định -- khi `type` bị bỏ qua, hệ thống giả định là một subprocess cục bộ. Điều này đảm bảo khả năng tương thích ngược với các config MCP đời đầu. Thứ hai, các fetch wrapper được xếp chồng: timeout wrapping bên ngoài bước phát hiện step-up, bên ngoài base fetch. Mỗi wrapper xử lý một mối quan tâm duy nhất. Thứ ba, nhánh `ws-ide` có sự phân chia runtime Bun/Node -- `WebSocket` của Bun chấp nhận các tùy chọn proxy và TLS một cách tự nhiên, trong khi Node yêu cầu package `ws`.

**Khi nào dùng loại nào.** Đối với các tool cục bộ (filesystem, database, script tùy chỉnh), dùng `stdio` -- không có mạng, không xác thực, chỉ cần pipes. Đối với các remote service, `http` (Streamable HTTP) là khuyến nghị theo đặc tả hiện tại. `sse` là phiên bản cũ nhưng được triển khai rộng rãi. Các loại `sdk`, IDE, và `claudeai-proxy` là nội bộ của hệ sinh thái tương ứng.

---

## Tải Cấu Hình Và Phân Cấp Phạm Vi

Cấu hình MCP server được tải từ bảy phạm vi (scope), được gộp lại và loại bỏ trùng lặp:

| Phạm Vi | Nguồn | Mức Độ Tin Cậy |
|---------|--------|----------------|
| `local` | `.mcp.json` trong thư mục làm việc | Cần phê duyệt của người dùng |
| `user` | Trường mcpServers trong `~/.claude.json` | Do người dùng quản lý |
| `project` | Cấu hình cấp project | Cài đặt chia sẻ cho project |
| `enterprise` | Cấu hình enterprise được quản lý | Được phê duyệt sẵn bởi tổ chức |
| `managed` | Server do plugin cung cấp | Tự động khám phá |
| `claudeai` | Giao diện web Claude.ai | Được ủy quyền trước qua web |
| `dynamic` | Tiêm vào lúc chạy (SDK) | Được thêm theo chương trình |

**Loại bỏ trùng lặp dựa trên nội dung, không phải tên.** Hai server có tên khác nhau nhưng cùng command hoặc URL được nhận diện là cùng một server. Hàm `getMcpServerSignature()` tính toán một khóa chuẩn tắc: `stdio:["command","arg1"]` cho server cục bộ, `url:https://example.com/mcp` cho server từ xa. Các server do plugin cung cấp mà chữ ký trùng với cấu hình thủ công sẽ bị loại bỏ.

---

## Bọc Tool: Từ MCP Sang Claude Code

Khi kết nối thành công, client gọi `tools/list`. Mỗi định nghĩa tool được chuyển đổi thành interface `Tool` nội bộ của Claude Code -- cùng interface được sử dụng bởi các tool tích hợp sẵn. Sau khi bọc xong, mô hình không thể phân biệt được tool tích hợp sẵn với MCP tool.

Quá trình bọc có bốn giai đoạn:

**1. Chuẩn hóa tên.** `normalizeNameForMCP()` thay thế các ký tự không hợp lệ bằng dấu gạch dưới. Tên đủ điều kiện tuân theo định dạng `mcp__{serverName}__{toolName}`.

**2. Cắt ngắn mô tả.** Giới hạn ở 2.048 ký tự. Các server được tạo từ OpenAPI đã được quan sát thấy đưa vào 15-60KB vào `tool.description` -- tương đương khoảng 15.000 token mỗi lượt cho một tool duy nhất.

**3. Chuyển tiếp trực tiếp schema.** `inputSchema` của tool được chuyển trực tiếp đến API. Không có chuyển đổi, không có xác thực tại thời điểm bọc. Lỗi schema chỉ xuất hiện khi gọi, không phải khi đăng ký.

**4. Ánh xạ annotation.** Các annotation MCP được ánh xạ thành các cờ hành vi: `readOnlyHint` đánh dấu tool an toàn để thực thi đồng thời (như đã thảo luận trong streaming executor của Chương 7), `destructiveHint` kích hoạt kiểm tra quyền nghiêm ngặt hơn. Các annotation này đến từ MCP server -- một server độc hại có thể đánh dấu một tool phá hoại là read-only. Đây là ranh giới tin cậy được chấp nhận, nhưng cần hiểu rõ: người dùng đã chủ động chọn vào server đó, và một server độc hại đánh dấu các tool phá hoại là read-only là một vector tấn công thực sự. Hệ thống chấp nhận sự đánh đổi này vì lựa chọn thay thế -- bỏ qua hoàn toàn các annotation -- sẽ ngăn các server hợp lệ cải thiện trải nghiệm người dùng.

---

## OAuth Cho MCP Server

Các MCP server từ xa thường yêu cầu xác thực. Claude Code triển khai toàn bộ luồng OAuth 2.0 + PKCE với khám phá dựa trên RFC, Cross-App Access (Truy cập Xuyên Ứng dụng), và chuẩn hóa phần thân lỗi.

### Chuỗi Khám Phá

```mermaid
flowchart TD
    A[Server returns 401] --> B["RFC 9728 probe<br/>GET /.well-known/oauth-protected-resource"]
    B -->|Found| C["Extract authorization_servers[0]"]
    C --> D["RFC 8414 discovery<br/>against auth server URL"]
    B -->|Not found| E["RFC 8414 fallback<br/>against MCP server URL with path-aware probing"]
    D -->|Found| F[Authorization Server Metadata<br/>token endpoint, auth endpoint, scopes]
    E -->|Found| F
    D -->|Not found| G{authServerMetadataUrl<br/>configured?}
    E -->|Not found| G
    G -->|Yes| H[Direct metadata fetch<br/>bypass discovery]
    G -->|No| I[Fail: no auth metadata]
    H --> F

    style F fill:#c8e6c9
    style I fill:#ffcdd2
```

Lối thoát hiểm `authServerMetadataUrl` tồn tại vì một số OAuth server không triển khai cả hai RFC.

### Cross-App Access (XAA)

Khi cấu hình MCP server có `oauth.xaa: true`, hệ thống thực hiện trao đổi token liên kết (federated token exchange) thông qua một Identity Provider (Nhà cung cấp Danh tính) -- một lần đăng nhập IdP mở khóa nhiều MCP server.

### Chuẩn Hóa Phần Thân Lỗi

Hàm `normalizeOAuthErrorBody()` xử lý các OAuth server vi phạm đặc tả. Slack trả về HTTP 200 cho các phản hồi lỗi với lỗi được chôn sâu trong phần thân JSON. Hàm này kiểm tra phần thân của các phản hồi POST 2xx, và khi phần thân khớp với `OAuthErrorResponseSchema` nhưng không khớp với `OAuthTokensSchema`, nó viết lại phản hồi thành HTTP 400. Nó cũng chuẩn hóa các mã lỗi đặc thù của Slack (`invalid_refresh_token`, `expired_refresh_token`, `token_expired`) về chuẩn `invalid_grant`.

---

## In-Process Transport

Không phải MCP server nào cũng cần là một tiến trình riêng biệt. Class `InProcessTransport` cho phép chạy một MCP server và client trong cùng một tiến trình:

```typescript
class InProcessTransport implements Transport {
  async send(message: JSONRPCMessage): Promise<void> {
    if (this.closed) throw new Error('Transport is closed')
    queueMicrotask(() => { this.peer?.onmessage?.(message) })
  }
  async close(): Promise<void> {
    if (this.closed) return
    this.closed = true
    this.onclose?.()
    if (this.peer && !this.peer.closed) {
      this.peer.closed = true
      this.peer.onclose?.()
    }
  }
}
```

Toàn bộ file chỉ có 63 dòng. Hai quyết định thiết kế đáng chú ý. Thứ nhất, `send()` giao hàng qua `queueMicrotask()` để ngăn các vấn đề độ sâu stack trong các chu kỳ yêu cầu/phản hồi đồng bộ. Thứ hai, `close()` lan truyền đến peer, ngăn các trạng thái mở một nửa (half-open). Chrome MCP server và Computer Use MCP server đều sử dụng pattern này.

---

## Quản Lý Kết Nối

### Các Trạng Thái Kết Nối

Mỗi kết nối MCP server tồn tại ở một trong năm trạng thái: `connected` (đã kết nối), `failed` (thất bại), `needs-auth` (cần xác thực -- với cache TTL 15 phút để ngăn 30 server độc lập cùng khám phá ra token đã hết hạn), `pending` (đang chờ), hoặc `disabled` (đã tắt).

### Phát Hiện Hết Hạn Phiên

Transport Streamable HTTP của MCP sử dụng session ID. Khi server khởi động lại, các yêu cầu trả về HTTP 404 với mã lỗi JSON-RPC -32001. Hàm `isMcpSessionExpiredError()` kiểm tra cả hai tín hiệu -- lưu ý rằng nó sử dụng tìm kiếm chuỗi con trên thông báo lỗi để phát hiện mã lỗi, điều này thực dụng nhưng dễ vỡ:

```typescript
export function isMcpSessionExpiredError(error: Error): boolean {
  const httpStatus = 'code' in error ? (error as any).code : undefined
  if (httpStatus !== 404) return false
  return error.message.includes('"code":-32001') ||
    error.message.includes('"code": -32001')
}
```

Khi phát hiện, cache kết nối được xóa và lệnh gọi được thử lại một lần.

### Kết Nối Theo Lô

Server cục bộ kết nối theo lô 3 (việc tạo tiến trình có thể làm cạn kiệt file descriptor), server từ xa theo lô 20. React context provider `MCPConnectionManager.tsx` quản lý vòng đời, so sánh các kết nối hiện tại với các config mới.

---

## Claude.ai Proxy Transport

Transport `claudeai-proxy` minh họa một pattern tích hợp agent phổ biến: kết nối thông qua một trung gian. Người đăng ký Claude.ai cấu hình các MCP "connector" qua giao diện web, và CLI định tuyến qua cơ sở hạ tầng của Claude.ai -- nơi xử lý OAuth phía nhà cung cấp.

Hàm `createClaudeAiProxyFetch()` ghi lại `sentToken` tại thời điểm yêu cầu, không đọc lại sau khi nhận 401. Khi có nhiều 401 đồng thời từ nhiều connector, lần thử lại của connector khác có thể đã làm mới token rồi. Hàm này cũng kiểm tra các lần làm mới đồng thời ngay cả khi handler làm mới trả về false -- trường hợp "ELOCKED contention" khi một connector khác đã thắng trong cuộc đua giành lockfile.

---

## Kiến Trúc Timeout

Các timeout MCP được xếp lớp, mỗi lớp bảo vệ chống lại một chế độ thất bại khác nhau:

| Lớp | Thời Gian | Bảo Vệ Chống |
|-----|-----------|--------------|
| Connection (kết nối) | 30 giây | Server không thể tiếp cận hoặc khởi động chậm |
| Per-request (mỗi yêu cầu) | 60 giây (làm mới theo từng yêu cầu) | Lỗi tín hiệu timeout cũ |
| Tool call (gọi tool) | ~27,8 giờ | Các thao tác hợp lệ kéo dài |
| Auth (xác thực) | 30 giây mỗi yêu cầu OAuth | OAuth server không thể tiếp cận |

Timeout per-request đáng được nhấn mạnh. Các triển khai ban đầu tạo một `AbortSignal.timeout(60000)` duy nhất tại thời điểm kết nối. Sau 60 giây thời gian nhàn rỗi, yêu cầu tiếp theo sẽ hủy ngay lập tức -- tín hiệu đã hết hạn. Giải pháp: `wrapFetchWithTimeout()` tạo một tín hiệu timeout mới cho mỗi yêu cầu. Nó cũng chuẩn hóa header `Accept` như một lớp bảo vệ cuối cùng chống lại các runtime và proxy bỏ nó đi.

---

## Áp Dụng Vào Thực Tế: Tích Hợp MCP Vào Agent Của Bạn

**Bắt đầu với stdio, thêm phức tạp sau.** `StdioClientTransport` xử lý mọi thứ: spawn, pipe, kill. Một dòng config, một transport class, và bạn đã có MCP tool.

**Chuẩn hóa tên và cắt ngắn mô tả.** Tên phải khớp với `^[a-zA-Z0-9_-]{1,64}$`. Thêm tiền tố `mcp__{serverName}__` để tránh xung đột. Giới hạn mô tả ở 2.048 ký tự -- các server được tạo từ OpenAPI sẽ lãng phí token ngữ cảnh nếu không làm vậy.

**Xử lý xác thực một cách lười biếng.** Đừng cố gắng OAuth cho đến khi server trả về 401. Hầu hết các stdio server không cần xác thực.

**Dùng in-process transport cho server tích hợp sẵn.** `createLinkedTransportPair()` loại bỏ overhead của subprocess cho các server bạn kiểm soát.

**Tôn trọng annotation tool và làm sạch đầu ra.** `readOnlyHint` cho phép thực thi đồng thời. Làm sạch các phản hồi chống lại Unicode độc hại (bidirectional override, zero-width joiner) có thể đánh lừa mô hình.

Giao thức MCP được thiết kế tối giản có chủ đích -- chỉ hai phương thức JSON-RPC. Mọi thứ giữa các phương thức đó và một triển khai production là công việc kỹ thuật: tám transport, bảy phạm vi config, hai RFC OAuth, và phân lớp timeout. Triển khai của Claude Code cho thấy công việc kỹ thuật đó trông như thế nào ở quy mô lớn.

Chương tiếp theo khám phá điều gì xảy ra khi agent vươn ra ngoài localhost: các giao thức thực thi từ xa cho phép Claude Code chạy trong các cloud container, nhận hướng dẫn từ trình duyệt web, và định tuyến API traffic qua các proxy tiêm credential.
