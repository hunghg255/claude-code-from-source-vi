# Chương 11: Memory -- Học Hỏi Qua Các Cuộc Hội Thoại

## Vấn Đề Kiến Trúc Không Trạng Thái (Stateless)

Mọi chương trước đều mô tả bộ máy tồn tại trong một phiên làm việc duy nhất. Agent loop chạy, các tool thực thi, sub-agent phối hợp với nhau, và khi tiến trình kết thúc, tất cả biến mất. Cuộc hội thoại tiếp theo bắt đầu với cùng system prompt, cùng định nghĩa tool, cùng model -- và không có chút kiến thức nào về những gì đã xảy ra trước đó.

Đây là giới hạn cơ bản của kiến trúc không trạng thái. Một lập trình viên sửa lỗi cách tiếp cận kiểm thử của model vào thứ Hai, và thứ Ba model lại mắc cùng một lỗi đó. Người dùng giải thích vai trò, ràng buộc dự án, sở thích về phong cách code của mình, và mỗi phiên mới lại bắt họ phải giải thích lại từ đầu. Model không phải là quên -- nó chưa bao giờ biết. Mỗi cuộc hội thoại là một vũ trụ độc lập.

Vấn đề này không phải lý thuyết. Nó hiện diện theo những cách cụ thể làm xói mòn lòng tin. Người dùng nói "nhớ nhé, chúng ta dùng database thật trong các bài test, không dùng mock" -- và tuần sau model tạo ra các test có mock. Người dùng giải thích họ là kỹ sư cấp cao không cần giải thích cơ bản -- và phiên tiếp theo lại mở đầu bằng một bài hướng dẫn ở mức sơ cấp. Không có memory, mọi phiên đều bắt đầu từ số không. Agent mãi mãi là nhân viên mới trong ngày đầu tiên đi làm.

Giải pháp tiêu chuẩn trong ngành là Retrieval-Augmented Generation (RAG -- Sinh Ngôn Ngữ Tăng Cường bằng Truy Xuất): nhúng (embed) tài liệu vào vector, lưu vào cơ sở dữ liệu vector, và truy xuất các đoạn văn bản liên quan tại thời điểm truy vấn. Cách này hoạt động tốt cho các kho kiến thức -- tài liệu, FAQ, tài liệu tham khảo. Nhưng nó không phù hợp về mặt kiến trúc với những gì một agent thực sự cần nhớ qua các phiên. Memory của agent không phải là kho kiến thức. Đó là tập hợp các quan sát: người dùng là ai, họ đã sửa gì, ràng buộc hiện tại của dự án là gì, tìm mọi thứ ở đâu. Các quan sát này nhỏ, thay đổi thường xuyên, và phải có thể chỉnh sửa bởi con người. Cơ sở dữ liệu vector giải quyết sai vấn đề.

Hệ thống memory của Claude Code là một cược hoàn toàn khác: file trên đĩa, định dạng Markdown, truy xuất được hỗ trợ bởi LLM, không cần cơ sở hạ tầng. Cược đặt ra là sự đơn giản trong lưu trữ, kết hợp với trí thông minh trong truy xuất, tạo ra một hệ thống tốt hơn so với sự tinh vi ở cả hai phương diện.

Triết lý thiết kế này kéo theo những hệ quả định hình toàn bộ hệ thống:

- **Dễ đọc bởi con người.** Người dùng muốn xem Claude Code nhớ gì chỉ cần mở `~/.claude/projects/<slug>/memory/MEMORY.md` bằng bất kỳ trình soạn thảo văn bản nào. Không cần công cụ đặc biệt, không cần giải mã, không cần lệnh xuất dữ liệu.
- **Có thể chỉnh sửa bởi con người.** Một memory lỗi thời có thể được sửa bằng vim. Một memory sai có thể xóa bằng `rm`. Người dùng có toàn quyền kiểm soát kiến thức của agent.
- **Có thể quản lý phiên bản.** Memory của nhóm có thể được commit vào git. Các thay đổi memory diff một cách rõ ràng vì chúng là Markdown.
- **Không cần cơ sở hạ tầng.** Hệ thống memory hoạt động ngoại tuyến, hoạt động không cần server, hoạt động trên bất kỳ hệ điều hành nào có hệ thống file. Không có con đường di chuyển dữ liệu vì không có schema.
- **Có thể gỡ lỗi.** Khi memory hoạt động không như mong đợi, con đường chẩn đoán là `ls` và `cat`, không phải query log và kiểm tra cơ sở dữ liệu.

Model vừa đọc vừa ghi memory bằng `FileWriteTool` và `FileEditTool` -- cùng các tool nó dùng để chỉnh sửa mã nguồn (được giới thiệu ở Chương 6). Không có memory API đặc biệt nào tồn tại. System prompt dạy model một giao thức ghi hai bước (tạo file, cập nhật index), và model thực thi nó với các khả năng hiện có của mình theo hướng dẫn mới. Đây là tái sử dụng tool như một nguyên tắc kiến trúc -- hệ thống memory không phải là một hệ thống con gắn vào agent, mà là hành vi nổi sinh (emergent behavior) của agent sử dụng các khả năng hiện có của nó.

Có một lý do sâu xa hơn khiến lựa chọn dựa trên file hoạt động ở đây. Memory, đối với một AI agent, về cơ bản khác với memory trong một ứng dụng truyền thống. Cơ sở dữ liệu của ứng dụng truyền thống chứa trạng thái ủy quyền -- nguồn thực sự của dữ liệu hệ thống. Memory của agent chứa *các quan sát* -- những điều đúng tại một thời điểm và có thể hoặc không còn đúng nữa. File truyền đạt trạng thái nhận thức luận (epistemological status) này một cách tự nhiên. Chúng có thời gian sửa đổi cho biết khi nào quan sát được ghi lại. Chúng có thể được đọc, chỉnh sửa và xóa bởi những người biết quan sát đó sai. Cơ sở dữ liệu gợi lên tính vĩnh cửu và uy quyền; một file Markdown gợi lên một ghi chú mà ai đó đã viết ra và có thể cần cập nhật. Phương tiện lưu trữ truyền đạt bản chất của dữ liệu -- đây là ghi chú làm việc, không phải kinh thánh.

### Phạm Vi Theo Dự Án (Per-Project Scoping)

Memory được phân vùng theo thư mục gốc của git repository, không phải thư mục làm việc. Nếu người dùng mở terminal trong `src/components/` và một cái khác trong `tests/`, cả hai phiên chia sẻ cùng một thư mục memory. Logic phân giải tìm thư mục gốc git chuẩn tắc trước, dự phòng về thư mục gốc dự án:

Logic phân giải đường dẫn cơ sở tìm thư mục gốc git chuẩn tắc trước, dự phòng về thư mục gốc dự án. Điều này đảm bảo tất cả git worktree của cùng một repository chia sẻ một thư mục memory duy nhất.

Lệnh gọi `findCanonicalGitRoot` đảm bảo rằng tất cả git worktree của cùng một repository chia sẻ một thư mục memory duy nhất. Thư mục gốc git được làm sạch (dấu gạch chéo trở thành dấu gạch ngang, thông qua `sanitizePath()`) để tạo ra một tên thư mục phẳng:

```
~/.claude/projects/-Users-alex-code-myapp/memory/
```

Một thư mục memory được điền đầy đủ cho thấy cấu trúc của hệ thống:

```mermaid
graph LR
    subgraph "~/.claude/projects/slug/memory/"
        MEMORY["MEMORY.md<br/><i>luôn được tải</i>"]
        UR["user_role.md"]
        FT["feedback_testing.md"]
        PM["project_merge_freeze.md"]
        RR["reference_linear.md"]
        CL[".consolidate-lock<br/><i>mtime = lastConsolidatedAt</i>"]
        subgraph "team/"
            TM["MEMORY.md"]
            TF["feedback_db_testing.md"]
        end
        subgraph "logs/ (KAIROS)"
            DL["2026/03/2026-03-31.md"]
        end
    end

    MEMORY -->|"theo yêu cầu qua<br/>Sonnet selector"| UR
    MEMORY -->|"theo yêu cầu"| FT
    MEMORY -->|"theo yêu cầu"| PM
    MEMORY -->|"theo yêu cầu"| RR
```

Quy ước đặt tên có ý nghĩa ngữ nghĩa: `<loại>_<chủ đề>.md`. Tiền tố loại không được thực thi bởi code mà là một phần trong hướng dẫn của prompt, giúp dễ dàng quét thư mục bằng mắt và hiểu được toàn cảnh memory.

---

## Phân Loại Bốn Kiểu Memory

Không phải mọi thứ đều đáng nhớ. Hệ thống memory giới hạn tất cả memory xuống đúng bốn kiểu:

Bốn kiểu là: **user** (người dùng), **feedback** (phản hồi), **project** (dự án), và **reference** (tham chiếu).

Phân loại được thiết kế xung quanh một tiêu chí duy nhất: **kiến thức này có thể suy ra từ trạng thái dự án hiện tại không?** Các pattern code, kiến trúc, cấu trúc file, lịch sử git -- tất cả những thứ này có thể được suy ra lại bằng cách đọc codebase. Chúng bị loại trừ. Bốn kiểu nắm bắt những gì không thể suy ra lại.

**Memory người dùng (User memories)** ghi lại thông tin về người dùng: vai trò, mục tiêu, trách nhiệm, trình độ chuyên môn. Một kỹ sư Go cấp cao mới tiếp cận React nhận giải thích khác với một lập trình viên lần đầu.

**Memory phản hồi (Feedback memories)** ghi lại hướng dẫn về cách tiếp cận công việc -- cả sửa chữa lẫn xác nhận. Hệ thống chỉ định rõ ràng cho model phải ghi lại cả hai: "nếu bạn chỉ lưu các sửa chữa, bạn sẽ đi lệch khỏi những cách tiếp cận mà người dùng đã xác nhận." Mỗi memory phản hồi có cấu trúc cụ thể: bản thân quy tắc, sau đó là dòng `**Tại sao:**` với lý do (thường là sự cố trong quá khứ), rồi đến dòng `**Cách áp dụng:**` với các điều kiện kích hoạt.

**Memory dự án (Project memories)** ghi lại bối cảnh công việc đang diễn ra -- ai đang làm gì, tại sao, đến khi nào. Prompt nhấn mạnh việc chuyển đổi ngày tương đối sang tuyệt đối: "Thứ Năm" trở thành "2026-03-05" để memory vẫn có thể hiểu được nhiều tuần sau.

**Memory tham chiếu (Reference memories)** là bookmark -- con trỏ đến nơi thông tin tồn tại trong các hệ thống bên ngoài. URL dự án Linear, Grafana dashboard, kênh Slack. Chúng cho model biết nơi cần tìm, không phải những gì cần tìm.

### Phân Loại Như Bộ Lọc

Bốn kiểu không chỉ là danh mục -- chúng là bộ lọc. Bằng cách định nghĩa chính xác những gì tính là memory, hệ thống ngầm định nghĩa những gì không phải. Không có phân loại, một model nhiệt tình sẽ lưu mọi thứ: các pattern code, sơ đồ kiến trúc, thông báo lỗi. Tất cả đều có thể suy ra từ codebase. Lưu chúng tạo ra một bản sao song song, có khả năng lỗi thời của thông tin tốt hơn nên lấy từ nguồn gốc của nó.

Phân loại cũng ngăn chặn một thất bại tinh tế hơn: memory như nạng chống. Nếu model lưu các quyết định kiến trúc như memory, nó ngừng đọc codebase để hiểu kiến trúc. Bằng cách loại trừ thông tin có thể suy ra, hệ thống buộc model phải bám sát trạng thái hiện tại của code.

Danh sách loại trừ là rõ ràng: các pattern code, lịch sử git, giải pháp gỡ lỗi, bất cứ thứ gì trong CLAUDE.md, chi tiết nhiệm vụ tạm thời. Các loại trừ này áp dụng ngay cả khi người dùng yêu cầu rõ ràng để lưu. Nếu người dùng nói "nhớ danh sách PR này," model được hướng dẫn phản đối -- "điều gì *đáng ngạc nhiên* hoặc *không rõ ràng* về nó?" Phần đáng ngạc nhiên đó đáng lưu lại. Danh sách thô thì không. Hướng dẫn này được xác nhận thông qua các đánh giá (eval), đi từ 0/2 lên 3/3 khi thêm hướng dẫn ghi đè loại trừ.

### Frontmatter Như Một Hợp Đồng

Mỗi file memory sử dụng YAML frontmatter với ba trường bắt buộc:

```markdown
---
name: {{tên memory}}
description: {{mô tả một dòng -- dùng để quyết định mức độ liên quan}}
type: {{user, feedback, project, reference}}
---
```

Trường `description` là trường quan trọng nhất. Đây là thứ mà bộ chọn mức độ liên quan (một truy vấn phụ Sonnet, được thảo luận bên dưới) dùng để quyết định có đưa memory này lên không. Một mô tả mơ hồ như "stuff về kiểm thử" sẽ khớp quá rộng hoặc hoàn toàn không khớp. Một mô tả cụ thể như "Các test tích hợp phải truy cập DB thật, không dùng mock -- bị thiệt hại vì divergence mock Q4" khớp chính xác với các cuộc hội thoại mà nó quan trọng. Mô tả là chỉ mục tìm kiếm của memory -- không được tiêu thụ bởi một công cụ tìm kiếm mà bởi một mô hình ngôn ngữ có thể hiểu sắc thái, ngữ cảnh và ý định.

Frontmatter cũng là phần duy nhất của file mà hệ thống quét đọc trong quá trình recall (truy hồi). `scanMemoryFiles()` chỉ đọc mỗi file tối đa 30 dòng đầu tiên để trích xuất header. Phần thân là riêng tư cho đến khi file được chọn và tải rõ ràng.

---

## Đường Dẫn Ghi (The Write Path)

Ghi một memory là một quy trình hai bước được thực hiện với các tool file tiêu chuẩn.

**Bước 1: Ghi file memory.** Model tạo một file `.md` trong thư mục memory với YAML frontmatter:

```markdown
---
name: Testing Policy
description: Các test tích hợp phải truy cập DB thật, không dùng mock
type: feedback
---

Đừng mock database trong các test tích hợp.

**Tại sao:** Chúng ta bị thiệt hại vào quý trước khi các test có mock pass nhưng các
query production lại gặp edge case mà mock không bao gồm.

**Cách áp dụng:** Bất kỳ file test nào trong `__tests__/` chạm vào các
thao tác database nên sử dụng PGlite instance thật từ test-utils.
```

**Bước 2: Cập nhật index.** Model thêm một con trỏ một dòng vào `MEMORY.md`:

```markdown
- [Testing Policy](feedback_testing.md) -- các test tích hợp phải truy cập DB thật
```

Mỗi mục phải giữ dưới khoảng 150 ký tự. Index là mục lục, không phải kho kiến thức.

Khi model học thông tin mới sửa đổi một memory hiện có, nó sử dụng `FileEditTool` để cập nhật file hiện có thay vì tạo bản sao. Hệ thống không phiên bản (version) memory nội bộ -- file nằm trên hệ thống file cục bộ, và người dùng có `git` nếu họ muốn quản lý phiên bản. Trước khi xây dựng prompt, `ensureMemoryDirExists()` tạo thư mục memory, và prompt cho model biết thư mục đã tồn tại, tránh lãng phí lượt trên `ls` và `mkdir -p`.

---

## Đường Dẫn Truy Hồi (The Recall Path)

Ghi memory là cần thiết nhưng chưa đủ. Vấn đề khó hơn là truy xuất: khi nhận truy vấn của người dùng, những file memory nào trong số hàng trăm file tiềm năng nên được tải vào context của model? Tải tất cả chúng sẽ cạn kiệt ngân sách token. Không tải cái nào sẽ vô nghĩa. Tải sai cái sẽ lãng phí token vào thông tin không liên quan trong khi bỏ lỡ kiến thức đáng ra đã thay đổi hành vi của model.

Hệ thống truy hồi hoạt động theo hai tầng. Index `MEMORY.md` luôn được tải vào context khi bắt đầu phiên, cung cấp sự định hướng. Các file memory riêng lẻ được đưa ra theo yêu cầu thông qua một truy vấn mức độ liên quan được hỗ trợ bởi LLM, chọn tối đa năm memory mỗi lượt.

### Toàn Bộ Pipeline Truy Hồi

```mermaid
flowchart TD
    A[Người dùng gửi truy vấn] --> B[startRelevantMemoryPrefetch<br/>kích hoạt bất đồng bộ, song song với model chính]
    B --> C[scanMemoryFiles đọc tất cả file .md<br/>phân tích frontmatter, tối đa 30 dòng mỗi file]
    C --> D[Lọc các đường dẫn đã đưa ra trước đó]
    D --> E[formatMemoryManifest<br/>một dòng mỗi file: loại, tên, ngày, mô tả]
    E --> F[Truy vấn phụ Sonnet nhận manifest +<br/>truy vấn người dùng + các tool gần đây đã dùng]
    F --> G[Sonnet trả về tối đa 5 tên file<br/>qua structured JSON output]
    G --> H[Xác thực tên file với tập đã biết<br/>bắt các tên bịa đặt]
    H --> I[Đọc toàn bộ các file đã chọn<br/>đính kèm như relevant_memories với cảnh báo lỗi thời]
    I --> J[Thu gọn các nhóm trong UI<br/>hấp thụ các đính kèm để hiển thị]

    style B fill:#e1f5fe
    style F fill:#fff3e0
```

Prefetch bất đồng bộ (async prefetch) ở bước 2 là quyết định hiệu suất then chốt. Vào thời điểm model chính đến điểm mà context được truy hồi sẽ hữu ích, truy vấn phụ thường đã hoàn thành. Người dùng không trải nghiệm độ trễ thêm.

### Truy Vấn Phụ Sonnet

Manifest được gửi đến model Sonnet dưới dạng truy vấn phụ. System prompt cho bộ chọn này rất chính xác:

System prompt cho bộ chọn hướng dẫn nó phải thận trọng: chỉ bao gồm những memory sẽ hữu ích cho truy vấn hiện tại, bỏ qua memory nếu không chắc, và tránh chọn tài liệu API/sử dụng cho các tool đang được sử dụng tích cực (vì model đã có những tool đó được tải) -- nhưng vẫn đưa ra các cảnh báo, vấn đề đã biết về những tool đó.

Phản hồi sử dụng structured output -- `{ selected_memories: string[] }` -- và tên file được xác thực với tập đã biết.

Cách tiếp cận này đánh đổi độ trễ lấy độ chính xác, và phân tích đánh đổi này rất đáng xem xét. **Khớp từ khóa (Keyword matching)** sẽ nhanh nhưng không có sự hiểu ngữ cảnh -- nó không thể diễn đạt "đừng chọn memory cho các tool đang được sử dụng tích cực." **Độ tương đồng embedding (Embedding similarity)** xử lý khớp ngữ nghĩa nhưng giới thiệu cơ sở hạ tầng (mô hình embedding, vector store, pipeline cập nhật) và gặp khó khăn với phủ định -- embedding của "KHÔNG SỬ DỤNG database mock" rất gần với "sử dụng database mock." **Truy vấn phụ Sonnet** hiểu mức độ liên quan ngữ nghĩa, lý luận về ngữ cảnh, xử lý phủ định, và không yêu cầu cơ sở hạ tầng. Chi phí độ trễ bị giới hạn (hàng trăm millisecond) và được ẩn sau quá trình xử lý ban đầu của model chính.

Hệ thống telemetry theo dõi tỷ lệ lựa chọn ngay cả khi không có memory nào được chọn. Tỷ lệ lựa chọn 0/150 có nghĩa khác với 0/3 -- cái đầu chỉ ra vấn đề về độ chính xác, cái sau là vấn đề về độ bao phủ.

---

## Tình Trạng Lỗi Thời (Staleness)

Hệ thống staleness giải quyết một mode thất bại xuất hiện từ thực tế sử dụng. Người dùng báo cáo rằng các memory cũ -- chứa trích dẫn file:dòng vào code đã thay đổi -- đang được model khẳng định như sự thật. Trích dẫn khiến lời khẳng định lỗi thời nghe *uy quyền hơn*, không phải ít hơn.

Giải pháp không phải là hết hạn (expiration). Các memory cũ không bị xóa -- chúng có thể chứa kiến thức tổ chức có giá trị trong nhiều năm. Thay vào đó, hệ thống đính kèm cảnh báo về tuổi tác:

Hàm staleness tính tuổi của memory theo ngày. Memory từ hôm nay hoặc hôm qua không có cảnh báo (hàm trả về chuỗi rỗng). Mọi thứ cũ hơn đều nhận được một lưu ý cảnh báo được đưa vào bên cạnh nội dung memory: một thông báo nêu tuổi theo ngày và cảnh báo rằng các lời khẳng định về hành vi code hoặc trích dẫn file:dòng có thể lỗi thời, khuyến cáo xác minh với code hiện tại.

Memory từ hôm nay hoặc hôm qua không có cảnh báo. Mọi thứ cũ hơn đều nhận được một lưu ý staleness được đưa vào bên cạnh nội dung memory. Định dạng dễ đọc -- "hôm nay," "hôm qua," "47 ngày trước" -- tồn tại vì model kém trong phép toán ngày tháng. Một dấu thời gian ISO thô không kích hoạt lý luận về staleness theo cách "47 ngày trước" làm. Đây là quan sát thực nghiệm về hành vi model, được xác nhận qua đánh giá: cách diễn đạt hành động-gợi ý (action-cue framing) "Trước khi khuyến nghị từ memory" đạt điểm 3/3 so với 0/3 cho cách diễn đạt trừu tượng hơn "Tin tưởng những gì bạn nhớ," với cùng phần thân văn bản.

Có một căng thẳng triết học đáng nêu tên. Hệ thống staleness xử lý memory như giả thuyết, không phải sự thật. Nhưng xu hướng tự nhiên của model là trình bày thông tin một cách tự tin. Cảnh báo staleness đang chống lại chính giọng điệu của model -- sử dụng khả năng tuân theo hướng dẫn của nó để ghi đè xu hướng tạo ra sự tự tin.

---

## MEMORY.md Như Index Luôn Được Tải

Mọi cuộc hội thoại đều bắt đầu với `MEMORY.md` trong context. Nó không phải là memory -- đó là index, một mục lục cho các file memory thực sự.

Index có hai giới hạn cứng:

Index có hai giới hạn cứng: 200 dòng và 25.000 byte.

Giới hạn 200 dòng bắt được sự tăng trưởng bình thường. Giới hạn byte 25KB bắt được một mode thất bại đã quan sát: người dùng nhồi các dòng dài nằm dưới 200 dòng nhưng tiêu thụ ngân sách token khổng lồ. Ở phân vị 97, một MEMORY.md chỉ có 197 dòng nặng đến 197KB. Khi một trong hai giới hạn kích hoạt, hướng dẫn có thể thực hiện được cho người dùng biết phải sửa gì: "Giữ các mục index thành một dòng dưới ~200 ký tự; di chuyển chi tiết vào các file chủ đề."

Kiến trúc hai tầng này -- index luôn bật nhẹ nhàng cộng với nội dung nặng theo yêu cầu -- là thiết kế cho phép memory mở rộng. Một dự án với 150 memory có một index 150 dòng tiêu thụ khoảng 3.000 token, không phải 150 file đầy đủ tiêu thụ 100.000.

---

Quá trình chuyển đổi từ memory cá nhân sang kiến thức được chia sẻ là tự nhiên. Một chính sách kiểm thử, một quy ước triển khai, một vấn đề đã biết trong hệ thống build -- những thứ này cần được chia sẻ trong một nhóm.

## Memory Nhóm (Team Memory)

Memory nhóm là một thư mục con của thư mục auto-memory tại `<autoMemPath>/team/`, được kiểm soát bởi feature flag và yêu cầu auto-memory phải được bật. Việc lồng ghép kiến trúc là có chủ đích: tắt auto-memory sẽ tắt transitively memory nhóm.

### Phòng Thủ Theo Chiều Sâu (Defense in Depth)

Memory nhóm giới thiệu một bề mặt tấn công mà memory cá nhân không có. Các file được đồng bộ nhóm đến từ người dùng khác, và một đồng nghiệp độc hại có thể cố gắng path traversal (duyệt thư mục). Mô hình bảo mật sử dụng ba lớp phòng thủ.

**Lớp 1: Làm sạch đầu vào (Input sanitization).** Hàm `sanitizePathKey()` kiểm tra các byte null, URL-encoded traversal (`%2e%2e%2f`), các cuộc tấn công chuẩn hóa Unicode (các ký tự fullwidth chuẩn hóa thành `../`), dấu gạch chéo ngược, và các đường dẫn tuyệt đối.

**Lớp 2: Xác thực đường dẫn ở cấp chuỗi (String-level path validation).** Sau khi làm sạch, `path.resolve()` chuẩn hóa các đoạn `..` còn lại, và đường dẫn đã giải quyết được kiểm tra với tiền tố thư mục nhóm (bao gồm dấu phân cách ở cuối để ngăn `team-evil/` khớp với `team/`).

**Lớp 3: Giải quyết symlink (Symlink resolution).** `realpathDeepestExisting()` giải quyết các symlink trên ancestor (tổ tiên) tồn tại sâu nhất, bắt các cuộc tấn công mà xác thực cấp chuỗi không thể phát hiện. Nếu `team/evil` là symlink trỏ đến `/etc/`, xác thực chuỗi thấy tiền tố hợp lệ, nhưng `realpath` tiết lộ mục tiêu thật sự.

Tất cả các lỗi xác thực tạo ra `PathTraversalError`. Không có thành công một phần, không có dự phòng. Thất bại đóng (Fail closed).

### Hướng Dẫn Phạm Vi (Scope Guidance)

Prompt dạy model về memory riêng tư so với chia sẻ. Memory người dùng luôn là riêng tư. Memory tham chiếu thường là nhóm. Memory phản hồi mặc định là riêng tư trừ khi chúng đại diện cho các quy ước toàn dự án. Hướng dẫn kiểm tra chéo -- "Trước khi lưu memory phản hồi riêng tư, kiểm tra xem nó có mâu thuẫn với memory phản hồi nhóm không" -- ngăn hướng dẫn xung đột xuất hiện không thể đoán trước tùy thuộc vào memory nào được truy hồi trước.

---

## Chế Độ KAIROS: Nhật Ký Chỉ Thêm Mỗi Ngày (Append-Only Daily Logs)

Memory tiêu chuẩn giả định các phiên rời rạc. Chế độ KAIROS (chế độ trợ lý của Claude Code) phá vỡ giả định này -- các phiên tồn tại lâu dài, có thể chạy nhiều ngày. Pattern ghi hai bước không mở rộng được với hoạt động liên tục.

Giải pháp là tách biệt kiến trúc giữa chụp (capture) và hợp nhất (consolidation):

```mermaid
graph LR
    subgraph "Đường Dẫn Ghi Tiêu Chuẩn"
        A1[Model quan sát] --> A2[Tạo file memory] --> A3[Cập nhật MEMORY.md index]
    end

    subgraph "Chế Độ KAIROS"
        B1[Model quan sát] --> B2[Thêm bullet có timestamp<br/>vào file nhật ký hàng ngày]
        B3[/dream consolidation/] --> B4[Đọc nhật ký gần đây] --> B5[Gộp vào memory có cấu trúc] --> B6[Cập nhật MEMORY.md index]
    end

    style A2 fill:#c8e6c9
    style A3 fill:#c8e6c9
    style B2 fill:#bbdefb
    style B3 fill:#fff9c4
```

Trong chế độ KAIROS, model thêm vào các file nhật ký được đặt tên theo ngày (`<autoMemPath>/logs/YYYY/MM/YYYY-MM-DD.md`). Mỗi mục là một bullet ngắn có timestamp. Model được hướng dẫn: "Đừng viết lại hoặc tổ chức lại nhật ký" -- tái cấu trúc trong quá trình chụp làm mất tín hiệu thứ tự thời gian mà quá trình hợp nhất cần.

Đường dẫn trong prompt được mô tả là một *pattern* thay vì ngày literal hôm nay. Đây là tối ưu hóa caching: prompt memory được cache và không bị vô hiệu hóa khi ngày thay đổi vào nửa đêm. Model suy ra ngày hiện tại từ một đính kèm `date_change` riêng biệt.

### Quá Trình Hợp Nhất /dream

Quá trình hợp nhất chạy trong bốn giai đoạn: **Định hướng (Orient)** (liệt kê thư mục, đọc index, xem lướt các file hiện có), **Thu thập (Gather)** (tìm kiếm nhật ký, kiểm tra các memory đã trôi dạt), **Hợp nhất (Consolidate)** (ghi hoặc cập nhật file, gộp thay vì sao chép), **Cắt tỉa (Prune)** (cập nhật index dưới 200 dòng, xóa các con trỏ lỗi thời). Việc nhấn mạnh vào gộp vào các file hiện có thay vì tạo mới là quan trọng -- nếu không, thư mục memory sẽ tăng trưởng tuyến tính theo mức độ sử dụng.

### Khóa Hợp Nhất (The Consolidation Lock)

File khóa `.consolidate-lock` phục vụ mục đích kép: nội dung của nó là PID của người giữ (loại trừ lẫn nhau), mtime của nó *là* `lastConsolidatedAt` (trạng thái lập lịch). Auto-dream kích hoạt khi ba cổng thông qua, được đánh giá theo thứ tự rẻ nhất trước: giờ kể từ lần hợp nhất cuối vượt quá 24, phiên được sửa đổi kể từ đó vượt quá 5, và không có tiến trình nào khác giữ khóa. Phục hồi sau sự cố phát hiện PID chết qua `process.kill(pid, 0)`, với thời gian chờ staleness một giờ làm phòng thủ chống tái sử dụng PID.

---

## Trích Xuất Nền (Background Extraction)

Agent chính có đầy đủ hướng dẫn để ghi memory chủ động. Nhưng các agent không hoàn hảo -- và sự không hoàn hảo này có thể đoán trước được. Khi người dùng nói "nhớ luôn sử dụng test tích hợp" rồi ngay lập tức hỏi "bây giờ sửa lỗi đăng nhập," sự chú ý của model chuyển hoàn toàn sang lỗi. Hướng dẫn lưu memory đã được xử lý nhưng có thể không thực thi.

Vào cuối mỗi vòng lặp truy vấn hoàn chỉnh, một forked agent -- chia sẻ cache prompt của cha -- phân tích các tin nhắn gần đây và ghi bất kỳ memory nào mà agent chính đã bỏ lỡ. Khi agent chính đã ghi memory trong phạm vi lượt hiện tại, agent trích xuất bỏ qua phạm vi đó. Agent trích xuất có ngân sách tool bị giới hạn: các tool chỉ đọc cộng với quyền ghi chỉ vào các đường dẫn thư mục memory. Prompt của nó hướng dẫn chiến lược hai lượt: lượt 1 đọc song song, lượt 2 ghi song song.

Sự tương tác là hợp tác, không phải cạnh tranh. Prompt của agent chính luôn chứa đầy đủ hướng dẫn lưu. Khi agent chính lưu, agent nền trì hoãn. Khi nó không làm vậy, agent nền bù đắp khoảng trống. Pattern này -- đường dẫn chính với mạng lưới an toàn nền -- làm cho việc chụp memory đáng tin cậy hơn mà không gánh nặng tương tác chính. Cả hai một mình đều không đủ.

---

## Phân Giải Đường Dẫn và Bảo Mật

Đường dẫn auto-memory được giải quyết thông qua một chuỗi ưu tiên:

1. **`CLAUDE_COWORK_MEMORY_PATH_OVERRIDE`** -- Ghi đè đường dẫn đầy đủ cho Cowork.
2. **`autoMemoryDirectory` trong settings.json** -- Chỉ các nguồn cài đặt đáng tin cậy. Cài đặt dự án bị loại trừ có chủ đích.
3. **Đường dẫn mặc định được tính toán** -- `~/.claude/projects/<sanitized-git-root>/memory/`.

Việc loại trừ cài đặt dự án là một quyết định bảo mật. Một repository độc hại có thể commit `.claude/settings.json` với `autoMemoryDirectory: "~/.ssh"`, và phân quyền dành riêng cho các file memory sẽ cấp quyền ghi tự động cho model vào các khóa SSH. Bằng cách giới hạn ghi đè vào chính sách, flag, cài đặt cục bộ và người dùng -- không cái nào có thể commit vào repository -- vector tấn công này được đóng lại.

Hàm `isAutoMemPath()` chuẩn hóa các đường dẫn trước khi kiểm tra tiền tố để ngăn traversal, và quy ước dấu phân cách ở cuối đảm bảo khớp tiền tố yêu cầu ranh giới thư mục.

### Chuỗi Bật/Tắt (The Enable/Disable Chain)

Việc auto-memory có đang hoạt động hay không được xác định bởi `isAutoMemoryEnabled()`, triển khai chuỗi ưu tiên riêng của nó: biến môi trường, chế độ bare, CCR không có persistent storage, cài đặt, mặc định được bật. Khi bị tắt, cả phần prompt bị loại bỏ (để model không nhận hướng dẫn memory) và các tiến trình nền dừng lại (extract-memories, auto-dream, team sync). Cả hai cổng phải căn chỉnh -- chỉ xóa prompt sẽ không dừng agent trích xuất, vốn có prompt riêng của nó.

---

## Áp Dụng Điều Này: Thiết Kế Memory Cho Agent

Độ phức tạp của hệ thống memory nằm ở lớp hành vi -- hướng dẫn prompt, truy hồi được hỗ trợ bởi LLM, quản lý staleness, trích xuất nền -- không phải trong cơ sở hạ tầng lưu trữ. Sự phân phối phức tạp này tự nó là một nguyên tắc thiết kế.

**File thắng cơ sở dữ liệu cho memory agent.** File có thể kiểm tra, chỉnh sửa và quản lý phiên bản. Tính minh bạch xây dựng lòng tin. Khi lựa chọn thay thế là một cơ sở dữ liệu người dùng không thể dễ dàng đọc, file thắng chỉ dựa trên lòng tin.

**Ràng buộc những gì được lưu, không chỉ cách lưu.** Kiểm tra khả năng suy ra -- kiến thức này có thể được suy ra lại từ trạng thái dự án hiện tại không? -- loại bỏ phần lớn các memory tiềm năng trong khi giữ lại những cái thực sự quan trọng.

**Dùng LLM cho truy hồi, không phải từ khóa hay embedding.** Truy vấn phụ LLM hiểu ngữ cảnh, lý luận về những gì đã có trong hội thoại, xử lý phủ định, và không yêu cầu bảo trì index. Chi phí độ trễ là thực nhưng bị giới hạn và ẩn sau quá trình xử lý của model chính.

**Cảnh báo về staleness, đừng hết hạn.** Kiến thức tổ chức có thể vẫn có giá trị trong nhiều năm. Đính kèm cảnh báo tuổi tác để model xử lý memory cũ như giả thuyết thay vì sự thật. Định dạng tuổi dễ đọc kích hoạt lý luận đúng theo cách mà timestamp thô không làm được.

**Xây dựng mạng lưới an toàn cho việc chụp.** Agent chính sẽ bỏ lỡ memory. Một agent trích xuất nền xem xét cuộc hội thoại gần đây làm cho hệ thống đáng tin cậy hơn mà không gánh nặng tương tác chính. Khi agent chính lưu, agent nền trì hoãn.

---

Agent giờ đây có thể học qua các phiên -- tích lũy kiến thức về người dùng, sở thích của họ, trạng thái dự án của họ, và những sửa chữa họ đã thực hiện. Hệ thống memory đưa ra một cam kết triết học: rằng mối quan hệ của agent với người dùng nên sâu sắc hơn theo thời gian, không phải đặt lại ở mỗi tương tác. Việc triển khai dựa trên file làm cho cam kết đó trở nên hữu hình -- hiện diện trên đĩa, có thể chỉnh sửa bởi con người, được quản lý phiên bản cùng với code. Memory của agent không phải là hộp đen. Đó là một tập hợp ghi chú trong một thư mục, được viết bằng ngôn ngữ mà cả model lẫn con người đều có thể đọc.

Chương tiếp theo xem xét cách Claude Code mở rộng khả năng của mình vượt ra ngoài phần lõi: hệ thống skills dạy model các hành vi mới, và hệ thống hooks cho phép code bên ngoài ràng buộc và sửa đổi các hành vi đó tại hơn hai mươi điểm vòng đời.
