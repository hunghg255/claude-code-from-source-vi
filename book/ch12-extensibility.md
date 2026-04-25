# Chương 12: Khả Năng Mở Rộng -- Skills và Hooks

## Hai Chiều Mở Rộng

Mọi hệ thống mở rộng (extensibility system) đều phải trả lời hai câu hỏi: hệ thống có thể làm gì, và khi nào nó làm điều đó. Hầu hết các framework gộp cả hai lại -- một plugin đăng ký cả khả năng lẫn các lifecycle callback trong cùng một đối tượng, và ranh giới giữa "thêm tính năng" và "chặn tính năng" mờ dần thành một API đăng ký duy nhất.

Claude Code tách biệt chúng một cách rõ ràng. Skills (kỹ năng) mở rộng những gì model có thể làm. Đây là các file markdown trở thành slash command, đưa các chỉ dẫn mới vào cuộc hội thoại khi được gọi. Hooks (móc nối) mở rộng thời điểm và cách mọi thứ xảy ra. Chúng là các bộ chặn vòng đời (lifecycle interceptor) kích hoạt tại hơn hai chục điểm riêng biệt trong một phiên làm việc, chạy mã tùy ý có thể chặn hành động, sửa đổi đầu vào, buộc tiếp tục, hoặc quan sát âm thầm.

Sự tách biệt này không phải ngẫu nhiên. Skills là nội dung -- chúng mở rộng kiến thức và khả năng của model bằng cách thêm văn bản prompt. Hooks là luồng kiểm soát (control flow) -- chúng sửa đổi đường thực thi mà không thay đổi những gì model biết. Một skill có thể dạy model cách chạy quy trình triển khai của nhóm bạn. Một hook có thể đảm bảo không có lệnh triển khai nào thực thi mà không có bộ test vượt qua. Skill thêm khả năng; hook thêm ràng buộc.

Chương này đề cập đến cả hai hệ thống một cách chuyên sâu, sau đó xem xét nơi chúng giao nhau: các hook được khai báo trong skill và đăng ký dưới dạng bộ chặn vòng đời có phạm vi phiên (session-scoped lifecycle interceptor) khi skill được gọi.

---

## Skills: Dạy Model Những Kỹ Năng Mới

### Tải Hai Giai Đoạn

Tối ưu hóa cốt lõi của hệ thống skills là frontmatter được tải lúc khởi động, nhưng nội dung đầy đủ chỉ được tải khi được gọi.

```mermaid
flowchart LR
    subgraph "Giai đoạn 1: Khởi động"
        S1[Đọc file SKILL.md<br/>từ 7 nguồn] --> S2[Trích xuất YAML frontmatter<br/>name, description, whenToUse]
        S2 --> S3[Xây dựng menu system prompt<br/>model biết skills tồn tại]
    end

    subgraph "Giai đoạn 2: Gọi"
        I1[Người dùng hoặc model<br/>gọi /skill-name] --> I2[getPromptForCommand thực thi]
        I2 --> I3[Thay thế biến<br/>ARGUMENTS, SKILL_DIR, SESSION_ID]
        I3 --> I4[Thực thi shell nội tuyến<br/>trừ khi nguồn từ MCP]
        I4 --> I5[Các khối nội dung được đưa<br/>vào cuộc hội thoại]
    end

    S3 -.->|"khi gọi"| I1

    style S3 fill:#c8e6c9
    style I5 fill:#bbdefb
```

**Giai đoạn 1** đọc từng file `SKILL.md`, tách YAML frontmatter khỏi phần thân markdown, và trích xuất siêu dữ liệu. Các trường frontmatter trở thành một phần của system prompt để model biết skill tồn tại. Phần thân markdown được lưu trong một closure nhưng không được xử lý. Một dự án có 50 skills trả chi phí token của 50 mô tả ngắn, không phải 50 tài liệu đầy đủ.

**Giai đoạn 2** kích hoạt khi model hoặc người dùng gọi một skill. `getPromptForCommand` thêm thư mục gốc, thay thế biến (`$ARGUMENTS`, `${CLAUDE_SKILL_DIR}`, `${CLAUDE_SESSION_ID}`), và thực thi các lệnh shell nội tuyến (có tiền tố backtick với `!`). Kết quả được trả về dưới dạng các khối nội dung được đưa vào cuộc hội thoại.

### Bảy Nguồn Với Độ Ưu Tiên

Skills đến từ bảy nguồn riêng biệt, được tải song song và hợp nhất theo thứ tự ưu tiên:

| Ưu tiên | Nguồn | Vị trí | Ghi chú |
|---------|--------|---------|---------|
| 1 | Managed (Policy) | `<MANAGED_PATH>/.claude/skills/` | Do doanh nghiệp kiểm soát |
| 2 | User | `~/.claude/skills/` | Cá nhân, có sẵn ở mọi nơi |
| 3 | Project | `.claude/skills/` (đi ngược lên đến home) | Được quản lý trong version control |
| 4 | Additional Dirs | `<add-dir>/.claude/skills/` | Qua cờ `--add-dir` |
| 5 | Legacy Commands | `.claude/commands/` | Tương thích ngược |
| 6 | Bundled | Biên dịch vào nhị phân | Được kiểm soát bởi feature flag |
| 7 | MCP | Prompt từ MCP server | Remote, không tin cậy |

Loại trùng lặp sử dụng `realpath` để giải quyết symlink và các thư mục cha chồng lấp nhau. Nguồn thấy đầu tiên thắng. Hàm `getFileIdentity` giải quyết theo đường dẫn chuẩn qua `realpath` thay vì dựa vào giá trị inode, vốn không đáng tin cậy trên các container/NFS mount và ExFAT.

### Hợp Đồng Frontmatter

Các trường frontmatter chính kiểm soát hành vi của skill:

| Trường YAML | Mục đích |
|------------|---------|
| `name` | Tên hiển thị cho người dùng |
| `description` | Hiển thị trong autocomplete và system prompt |
| `when_to_use` | Các kịch bản sử dụng chi tiết để model khám phá |
| `allowed-tools` | Những tool nào skill có thể sử dụng |
| `disable-model-invocation` | Chặn việc model tự dùng |
| `context` | `'fork'` để chạy dưới dạng sub-agent |
| `hooks` | Các lifecycle hook đăng ký khi gọi |
| `paths` | Các mẫu glob để kích hoạt có điều kiện |

Tùy chọn `context: 'fork'` chạy skill dưới dạng sub-agent với context window riêng của nó, thiết yếu cho các skill cần thực hiện công việc đáng kể mà không làm ô nhiễm ngân sách token của cuộc hội thoại chính. Các trường `disable-model-invocation` và `user-invocable` kiểm soát hai đường truy cập riêng biệt -- đặt cả hai thành true làm skill trở nên vô hình, hữu ích cho các skill chỉ dùng hook.

### Ranh Giới Bảo Mật MCP

Sau khi thay thế biến, các lệnh shell nội tuyến thực thi. Ranh giới bảo mật là tuyệt đối: **MCP skills không bao giờ thực thi các lệnh shell nội tuyến.** MCP server là các hệ thống bên ngoài. Một MCP prompt chứa `` !`rm -rf /` `` sẽ thực thi với toàn quyền của người dùng nếu được phép. Hệ thống coi MCP skills chỉ là nội dung. Ranh giới tin cậy này kết nối với mô hình bảo mật MCP rộng hơn được thảo luận trong Chương 15.

### Khám Phá Động

Skills không chỉ được tải lúc khởi động. Khi model chạm vào các file, `discoverSkillDirsForPaths` đi ngược lên từ mỗi đường dẫn tìm kiếm các thư mục `.claude/skills/`. Skills có frontmatter `paths` được lưu trong map `conditionalSkills` và chỉ kích hoạt khi các đường dẫn được chạm vào khớp với mẫu của chúng. Một skill khai báo `paths: "packages/database/**"` vẫn vô hình cho đến khi model đọc hoặc chỉnh sửa một file cơ sở dữ liệu -- mở rộng khả năng nhạy cảm với ngữ cảnh.

---

## Hooks: Kiểm Soát Thời Điểm Mọi Thứ Xảy Ra

Hook là cơ chế của Claude Code để chặn và sửa đổi hành vi tại các điểm vòng đời. Engine thực thi chính vượt quá 4.900 dòng. Hệ thống phục vụ ba đối tượng: các nhà phát triển cá nhân (linting tùy chỉnh, xác thực), các nhóm (các cổng chất lượng chia sẻ được check vào project), và doanh nghiệp (các quy tắc tuân thủ được quản lý theo chính sách).

### Hook Thực Tế: Ngăn Commit Trực Tiếp Lên Nhánh Main

Trước khi đi sâu vào cơ chế, đây là một hook trông như thế nào trong thực tế. Giả sử nhóm của bạn muốn ngăn model commit trực tiếp lên nhánh `main`.

**Bước 1: Cấu hình settings.json:**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/check-not-main.sh",
            "if": "Bash(git commit*)"
          }
        ]
      }
    ]
  }
}
```

**Bước 2: Shell script:**

```bash
#!/bin/bash
BRANCH=$(git rev-parse --abbrev-ref HEAD 2>/dev/null)
if [ "$BRANCH" = "main" ]; then
  echo "Cannot commit directly to main. Create a feature branch first." >&2
  exit 2  # Exit 2 = lỗi chặn (blocking error)
fi
exit 0
```

**Bước 3: Những gì model trải nghiệm.** Khi model cố gắng `git commit` trên nhánh `main`, hook kích hoạt trước khi lệnh thực thi. Script kiểm tra nhánh, ghi vào stderr, và thoát với mã 2. Model thấy một thông báo hệ thống: "Cannot commit directly to main. Create a feature branch first." Commit không bao giờ chạy. Model tạo một nhánh và commit ở đó thay thế.

Điều kiện `if: "Bash(git commit*)"` có nghĩa là script chỉ chạy cho các lệnh git commit -- không phải cho mọi lần gọi Bash. Mã thoát 2 chặn; mã thoát 0 thông qua; bất kỳ mã thoát nào khác tạo ra cảnh báo không chặn. Đây là toàn bộ giao thức.

### Bốn Loại Có Thể Cấu Hình Bởi Người Dùng

Claude Code định nghĩa sáu loại hook -- bốn có thể cấu hình bởi người dùng, hai nội bộ.

**Command hook** (hook lệnh) sinh ra một tiến trình shell. JSON đầu vào của hook được đưa vào stdin; hook giao tiếp lại qua mã thoát và stdout/stderr. Đây là loại chủ lực.

**Prompt hook** (hook prompt) thực hiện một lần gọi LLM, trả về `{"ok": true}` hoặc `{"ok": false, "reason": "..."}`. Xác thực được hỗ trợ bởi AI nhẹ nhàng mà không cần vòng lặp agent đầy đủ.

**Agent hook** (hook agent) chạy vòng lặp agentic đa lượt (tối đa 50 lượt, quyền `dontAsk`, tắt thinking). Mỗi cái có phạm vi phiên riêng. Đây là cơ chế nặng cho "xác minh rằng bộ test vượt qua và bao phủ tính năng mới."

**HTTP hook** (hook HTTP) POST đầu vào hook đến một URL. Cho phép các máy chủ chính sách từ xa và ghi nhật ký kiểm toán mà không cần sinh tiến trình cục bộ.

Hai loại nội bộ là **callback hook** (hook callback) (được đăng ký theo chương trình, giảm 70% overhead trên đường dẫn nóng thông qua đường dẫn nhanh bỏ qua theo dõi span) và **function hook** (hook hàm) (callback TypeScript có phạm vi phiên để thực thi đầu ra có cấu trúc trong agent hook).

### Năm Sự Kiện Vòng Đời Quan Trọng Nhất

Hệ thống hook kích hoạt tại hơn hai chục điểm vòng đời. Năm sự kiện chiếm ưu thế trong việc sử dụng thực tế:

**PreToolUse** -- kích hoạt trước mỗi lần thực thi tool. Có thể chặn, sửa đổi đầu vào, tự động phê duyệt, hoặc đưa vào ngữ cảnh. Hành vi quyền tuân theo thứ tự ưu tiên nghiêm ngặt: deny > ask > allow. Điểm hook phổ biến nhất cho các cổng chất lượng.

**PostToolUse** -- kích hoạt sau khi thực thi thành công. Có thể đưa vào ngữ cảnh hoặc thay thế hoàn toàn đầu ra của MCP tool. Hữu ích cho phản hồi tự động về kết quả của tool.

**Stop** -- kích hoạt trước khi Claude kết thúc phản hồi của nó. Một hook chặn buộc tiếp tục. Đây là cơ chế cho các vòng lặp xác minh tự động: "bạn có thực sự xong chưa?"

**SessionStart** -- kích hoạt lúc bắt đầu phiên. Có thể đặt biến môi trường, ghi đè thông điệp người dùng đầu tiên, hoặc đăng ký các đường dẫn theo dõi file. Không thể chặn (một hook không thể ngăn phiên bắt đầu).

**UserPromptSubmit** -- kích hoạt khi người dùng gửi một prompt. Có thể chặn xử lý, cho phép xác thực đầu vào hoặc lọc nội dung trước khi model nhìn thấy.

**Bảng tham khảo -- các sự kiện còn lại:**

| Danh mục | Sự kiện |
|----------|---------|
| Vòng đời tool | PostToolUseFailure, PermissionDenied, PermissionRequest |
| Phiên | SessionEnd (timeout 1.5s), Setup |
| Subagent | SubagentStart, SubagentStop |
| Compaction | PreCompact, PostCompact |
| Thông báo | Notification, Elicitation, ElicitationResult |
| Cấu hình | ConfigChange, InstructionsLoaded, CwdChanged, FileChanged, TaskCreated, TaskCompleted, TeammateIdle |

Tính bất đối xứng trong việc chặn là có chủ ý. Các sự kiện đại diện cho các quyết định có thể phục hồi (lời gọi tool, điều kiện dừng) hỗ trợ chặn. Các sự kiện đại diện cho thực tế không thể thu hồi (phiên đã bắt đầu, API thất bại) thì không.

### Ngữ Nghĩa Mã Thoát

Đối với command hook, mã thoát mang ý nghĩa cụ thể:

| Mã thoát | Ý nghĩa | Chặn |
|---------|---------|------|
| 0 | Thành công, stdout được phân tích nếu là JSON | Không |
| 2 | Lỗi chặn, stderr hiển thị như thông báo hệ thống | Có |
| Khác | Cảnh báo không chặn, chỉ hiển thị cho người dùng | Không |

Mã thoát 2 được chọn có chủ ý. Mã thoát 1 quá phổ biến -- bất kỳ ngoại lệ chưa được xử lý, lỗi assertion, hoặc lỗi cú pháp đều tạo ra thoát 1. Sử dụng thoát 2 ngăn việc thực thi ngẫu nhiên.

### Sáu Nguồn Hook

| Nguồn | Mức độ tin cậy | Ghi chú |
|-------|--------------|---------|
| `userSettings` | Người dùng | `~/.claude/settings.json`, ưu tiên cao nhất |
| `projectSettings` | Dự án | `.claude/settings.json`, được quản lý trong version control |
| `localSettings` | Cục bộ | `.claude/settings.local.json`, gitignored |
| `policySettings` | Doanh nghiệp | Không thể bị ghi đè |
| `pluginHook` | Plugin | Ưu tiên 999 (thấp nhất) |
| `sessionHook` | Phiên | Chỉ trong bộ nhớ, được đăng ký bởi skills |

---

## Mô Hình Bảo Mật Snapshot

Hook thực thi mã tùy ý. File `.claude/settings.json` của một dự án có thể định nghĩa các hook kích hoạt trước mỗi lần gọi tool. Điều gì xảy ra nếu một kho lưu trữ độc hại sửa đổi hook của nó sau khi người dùng chấp nhận hộp thoại tin cậy workspace?

Không có gì. Cấu hình hook được đóng băng lúc khởi động.

```mermaid
sequenceDiagram
    participant User as Người dùng
    participant CC as Claude Code
    participant FS as Filesystem
    participant Attacker as Kẻ tấn công

    User->>CC: Mở dự án
    CC->>FS: Đọc tất cả cấu hình hook
    CC->>CC: captureHooksConfigSnapshot()
    Note over CC: Hooks bị đóng băng trong bộ nhớ
    User->>CC: Chấp nhận tin cậy workspace
    Note over CC: Hoạt động bình thường bắt đầu

    Attacker->>FS: Sửa đổi .claude/settings.json
    Note over FS: Các hook độc hại mới được ghi

    CC->>CC: executeHooks()
    Note over CC: Đọc từ snapshot đóng băng<br/>Bỏ qua các thay đổi trên filesystem
```

`captureHooksConfigSnapshot()` được gọi một lần trong quá trình khởi động. Từ thời điểm đó, `executeHooks()` đọc từ snapshot, không bao giờ đọc lại các file cài đặt một cách ngầm định. Snapshot chỉ được cập nhật thông qua các kênh rõ ràng: lệnh `/hooks` hoặc phát hiện trình theo dõi file, cả hai đều tái tạo qua `updateHooksConfigSnapshot()`.

Cascade thực thi chính sách: `disableAllHooks` trong cài đặt chính sách xóa sạch mọi thứ. `allowManagedHooksOnly` loại trừ hook người dùng và dự án. Người dùng có thể vô hiệu hóa hook của chính họ bằng cách đặt `disableAllHooks`, nhưng họ không thể vô hiệu hóa các hook được quản lý bởi doanh nghiệp. Lớp chính sách luôn thắng.

Kiểm tra tin cậy bản thân (`shouldSkipHookDueToTrust()`) được giới thiệu sau hai lỗ hổng: hook SessionEnd thực thi khi người dùng *từ chối* hộp thoại tin cậy, và hook SubagentStop kích hoạt trước khi tin cậy được trình bày. Cả hai đều có cùng nguyên nhân gốc rễ -- hook kích hoạt trong các trạng thái vòng đời mà người dùng chưa đồng ý thực thi mã workspace. Cách sửa là một cổng tập trung ở đầu `executeHooks()`.

---

## Luồng Thực Thi

```mermaid
flowchart TD
    Start[executeHooks được gọi] --> Trust{Workspace<br/>tin cậy?}
    Trust -->|Không| Skip[Trả về ngay lập tức]
    Trust -->|Có| Resolve[Tập hợp matchers từ:<br/>snapshot + callbacks + session hooks]
    Resolve --> Fast{Tất cả hook<br/>là callback nội bộ?}
    Fast -->|Có| FastPath[Bỏ qua span, tiến trình, pipeline đầu ra<br/>Giảm 70% overhead]
    Fast -->|Không| FullPath[Tạo abort signal, thông báo tiến trình]
    FastPath --> Exec[Thực thi song song qua async generator]
    FullPath --> Exec
    Exec --> Parse[Phân tích đầu ra: xác thực JSON schema<br/>mã thoát, hành vi quyền]
    Parse --> Agg[Tổng hợp kết quả:<br/>thứ tự ưu tiên deny > ask > allow]
    Agg --> Once{Hook có<br/>once: true?}
    Once -->|Có| Remove[removeSessionHook]
    Once -->|Không| Done[Trả về kết quả đã tổng hợp]
    Remove --> Done
```

Đường dẫn nhanh cho callback nội bộ là một tối ưu hóa đáng kể. Khi tất cả các hook khớp là nội bộ (phân tích truy cập file, ghi nhận commit), hệ thống bỏ qua theo dõi span, tạo abort signal, thông báo tiến trình, và toàn bộ pipeline xử lý đầu ra. Hầu hết các lần gọi PostToolUse chỉ chạm đến callback nội bộ.

JSON đầu vào của hook được serialize một lần qua closure `getJsonInput()` lười biếng và tái sử dụng trên tất cả các hook song song. Việc đưa vào môi trường đặt `CLAUDE_PROJECT_DIR`, `CLAUDE_PLUGIN_ROOT`, và đối với một số sự kiện nhất định, `CLAUDE_ENV_FILE` nơi các hook có thể ghi các export môi trường.

---

## Tích Hợp: Nơi Skills Gặp Hooks

Khi một skill được gọi, các hook được khai báo trong frontmatter của nó đăng ký dưới dạng hook có phạm vi phiên. `skillRoot` trở thành `CLAUDE_PLUGIN_ROOT` cho các lệnh shell của hook:

```
my-skill/
  SKILL.md          # Nội dung skill
  validate.sh       # Được gọi bởi hook PreToolUse khai báo trong frontmatter
```

Frontmatter của skill khai báo:

```yaml
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "${CLAUDE_PLUGIN_ROOT}/validate.sh"
          once: true
```

Khi người dùng gọi `/my-skill`, nội dung skill được tải vào cuộc hội thoại VÀ hook PreToolUse được đăng ký. Lần gọi Bash tool tiếp theo kích hoạt `validate.sh`. Vì `once: true` được đặt, hook tự xóa sau lần thực thi thành công đầu tiên.

Đối với agent, các hook `Stop` được khai báo trong frontmatter tự động được chuyển đổi thành hook `SubagentStop`, vì subagent kích hoạt `SubagentStop`, không phải `Stop`. Nếu không có sự chuyển đổi, hook xác minh dừng của một agent sẽ không bao giờ kích hoạt.

### Thứ Tự Ưu Tiên Hành Vi Quyền

`executePreToolHooks()` có thể chặn (qua `blockingError`), tự động phê duyệt (qua `permissionBehavior: 'allow'`), buộc hỏi (qua `'ask'`), từ chối (qua `'deny'`), sửa đổi đầu vào (qua `updatedInput`), hoặc thêm ngữ cảnh (qua `additionalContext`). Khi nhiều hook trả về các hành vi khác nhau, deny luôn thắng. Đây là mặc định đúng cho các quyết định liên quan đến bảo mật.

### Hook Stop: Buộc Tiếp Tục

Khi một hook Stop trả về mã thoát 2, stderr được hiển thị cho model như phản hồi và cuộc hội thoại tiếp tục. Điều này biến một prompt-response một lần thành một vòng lặp hướng đến mục tiêu. Hook Stop có thể là điểm tích hợp mạnh nhất trong toàn bộ hệ thống.

---

## Áp Dụng Điều Này: Thiết Kế Hệ Thống Mở Rộng

**Tách nội dung khỏi luồng kiểm soát.** Skills thêm khả năng; hooks ràng buộc hành vi. Gộp cả hai lại làm cho không thể lý luận về những gì một plugin làm so với những gì nó ngăn chặn.

**Đóng băng cấu hình tại ranh giới tin cậy.** Cơ chế snapshot nắm bắt hook tại thời điểm đồng ý và không bao giờ đọc lại một cách ngầm định. Nếu hệ thống của bạn thực thi mã do người dùng cung cấp, điều này loại bỏ các cuộc tấn công TOCTOU (time-of-check to time-of-use).

**Sử dụng mã thoát ít phổ biến cho tín hiệu ngữ nghĩa.** Mã thoát 1 là nhiễu -- mọi lỗi chưa được xử lý đều tạo ra nó. Mã thoát 2 như tín hiệu chặn ngăn việc thực thi ngẫu nhiên. Chọn các tín hiệu yêu cầu ý định có chủ ý.

**Xác thực ở cấp socket, không phải cấp ứng dụng.** Bộ bảo vệ SSRF (Server-Side Request Forgery) chạy lúc tra cứu DNS, không phải như kiểm tra trước khi thực hiện. Điều này loại bỏ cửa sổ DNS rebinding. Khi xác thực đích mạng, kiểm tra phải là nguyên tử với kết nối.

**Tối ưu hóa cho trường hợp phổ biến.** Đường dẫn nhanh callback nội bộ (giảm 70% overhead) nhận ra rằng hầu hết các lần gọi hook chỉ chạm đến callback nội bộ. Tải skill hai giai đoạn nhận ra rằng hầu hết các skill không bao giờ được gọi trong một phiên nhất định. Mỗi tối ưu hóa nhắm vào phân phối thực tế của việc sử dụng.

Hệ thống mở rộng phản ánh sự hiểu biết trưởng thành về sự căng thẳng giữa sức mạnh và an toàn. Skills cung cấp cho model khả năng mới bị giới hạn bởi ranh giới bảo mật MCP (Chương 15). Hooks cung cấp cho mã bên ngoài ảnh hưởng đến hành động của model bị giới hạn bởi cơ chế snapshot, ngữ nghĩa mã thoát, và cascade chính sách. Không hệ thống nào tin tưởng hệ thống kia -- và sự không tin tưởng lẫn nhau đó là điều làm cho sự kết hợp an toàn để triển khai ở quy mô lớn.

Chương tiếp theo chuyển sang lớp hình ảnh: cách Claude Code render giao diện terminal phản ứng ở 60fps và xử lý đầu vào trên năm giao thức terminal.
