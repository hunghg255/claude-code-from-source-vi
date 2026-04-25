# Chapter 18: Những Gì Chúng Ta Học Được

## Năm Canh Bạc Kiến Trúc

Claude Code không phải là hệ thống tác nhân (agentic system) duy nhất. Nó không phải là hệ thống đầu tiên. Nhưng nó đã thực hiện năm canh bạc kiến trúc phân biệt nó với toàn cảnh các framework tác nhân, và sau gần hai nghìn tệp và mười bảy chương, những canh bạc đó xứng đáng được xem xét.

### Canh Bạc 1: Vòng Lặp Generator Thay Vì Callback

Hầu hết các framework tác nhân đều cho bạn một pipeline: định nghĩa tool, đăng ký handler, để framework điều phối. Lập trình viên viết callback. Framework quyết định khi nào gọi chúng.

Claude Code làm ngược lại. Hàm `query()` là một async generator -- lập trình viên sở hữu vòng lặp. Model stream một phản hồi, generator xuất (yield) các lời gọi tool, người gọi thực thi chúng, thêm kết quả, và generator lặp lại. Có một hàm, một luồng dữ liệu, một nơi mọi tương tác đi qua. 10 trạng thái kết thúc (terminal state) và 7 trạng thái tiếp tục (continuation state) của kiểu trả về generator mã hóa mọi kết quả có thể. Vòng lặp là hệ thống.

Canh bạc là một hàm generator duy nhất, dù có thể phát triển đến 1.700 dòng, sẽ dễ hiểu hơn một đồ thị callback phân tán. Sau khi nghiên cứu mã nguồn, canh bạc đã trả giá. Khi bạn muốn hiểu tại sao một session kết thúc, bạn nhìn vào một hàm. Khi bạn muốn thêm một trạng thái kết thúc mới, bạn thêm một biến thể vào một discriminated union. Hệ thống kiểu (type system) thực thi xử lý toàn diện (exhaustive handling). Một kiến trúc callback sẽ phân tán logic này qua hàng chục tệp, và các tương tác giữa các callback sẽ là ngầm định thay vì hiển thị trong luồng điều khiển.

### Canh Bạc 2: Bộ Nhớ Dựa Trên Tệp Thay Vì Cơ Sở Dữ Liệu

Chapter 11 đã trình bày chi tiết, nhưng tầm quan trọng kiến trúc vượt ra ngoài bộ nhớ. Quyết định sử dụng các tệp Markdown thuần thay vì SQLite, vector database, hay dịch vụ đám mây là canh bạc về tính minh bạch thay vì khả năng. Cơ sở dữ liệu sẽ hỗ trợ các truy vấn phong phú hơn, tra cứu nhanh hơn, và đảm bảo giao dịch. Tệp không cung cấp điều đó. Những gì tệp cung cấp là sự tin tưởng.

Người dùng mở `~/.claude/projects/myapp/memory/MEMORY.md` trong vim và thấy chính xác những gì tác nhân nhớ về họ có mối quan hệ về cơ bản khác với hệ thống so với người dùng phải hỏi tác nhân "bạn nhớ gì?" và hy vọng câu trả lời đầy đủ. Thiết kế dựa trên tệp làm cho trạng thái kiến thức của tác nhân có thể quan sát từ bên ngoài, không chỉ tự báo cáo. Điều này quan trọng hơn hiệu suất truy vấn. Hệ thống recall (gợi nhớ) được cung cấp bởi LLM bù đắp cho sự đơn giản về lưu trữ với trí thông minh truy xuất -- một truy vấn phụ Sonnet chọn năm ký ức liên quan từ một bản kê chính xác hơn độ tương đồng embedding và không yêu cầu cơ sở hạ tầng.

### Canh Bạc 3: Tool Tự Mô Tả Thay Vì Bộ Điều Phối Trung Tâm

Các framework tác nhân thường cung cấp một registry tool: bạn mô tả tool của mình trong cấu hình trung tâm, và framework trình bày chúng cho model. Các tool của Claude Code tự mô tả chính mình. Mỗi đối tượng `Tool` mang tên, mô tả, input schema, đóng góp prompt, cờ an toàn đồng thời, và logic thực thi của riêng nó. Nhiệm vụ của hệ thống tool không phải là mô tả tool cho model -- mà là để các tool tự mô tả chính mình.

Canh bạc này có giá trị trong khả năng mở rộng. Các MCP tool (Chapter 15) trở thành công dân hạng nhất bằng cách triển khai cùng interface. Một tool từ MCP server và một built-in tool không thể phân biệt với model. Hệ thống không cần một lớp "MCP tool adapter" riêng biệt -- việc gói tạo ra một đối tượng `Tool` tiêu chuẩn, và từ điểm đó, pipeline tool hiện có xử lý nó: kiểm tra quyền, thực thi đồng thời, ngân sách kết quả, chặn hook.

### Canh Bạc 4: Fork Agent Để Chia Sẻ Cache

Chapter 9 đã đề cập đến cơ chế fork: một sub-agent bắt đầu với toàn bộ hội thoại của parent trong cửa sổ ngữ cảnh, chia sẻ prompt cache của parent. Đây không phải là tối ưu hóa tiện lợi -- đây là canh bạc kiến trúc rằng mô hình chia sẻ cache đáng với sự phức tạp của quản lý vòng đời fork.

Phương án thay thế -- tạo ra một agent mới với bản tóm tắt hội thoại -- đơn giản hơn nhưng tốn kém hơn. Mỗi agent mới phải trả toàn bộ chi phí xử lý ngữ cảnh từ đầu. Một agent được fork nhận tiền tố được cache của parent miễn phí (giảm giá 90% trên input token), làm cho nó kinh tế để tạo ra agent cho các nhiệm vụ nhỏ: trích xuất bộ nhớ, code review, các lượt xác minh. Agent trích xuất bộ nhớ nền (Chapter 11) chạy sau mỗi lượt vòng lặp query, và chi phí của nó là nhỏ chính xác vì nó chia sẻ cache của parent. Không có chia sẻ cache dựa trên fork, agent đó sẽ quá tốn kém.

### Canh Bạc 5: Hook Thay Vì Plugin

Hầu hết các hệ thống mở rộng sử dụng plugin -- code đăng ký khả năng và chạy trong tiến trình host. Claude Code sử dụng hook -- các tiến trình bên ngoài chạy ở các điểm vòng đời và giao tiếp thông qua exit code và JSON trên stdin/stdout.

Canh bạc là cô lập tiến trình đáng với overhead. Một plugin có thể làm sập host. Một hook làm sập tiến trình của chính nó. Một plugin có thể rò rỉ bộ nhớ vào heap của host. Bộ nhớ của hook chết cùng với tiến trình của nó. Một plugin yêu cầu một bề mặt API phải được phiên bản hóa và bảo trì. Một hook yêu cầu stdin, stdout, và một exit code -- một giao thức đã ổn định từ năm 1971.

Overhead là có thực: tạo ra một tiến trình trên mỗi lần gọi hook tốn mili giây mà một callback trong-tiến trình sẽ không tốn. Đường dẫn nhanh -70% cho internal callback (Chapter 12) cho thấy hệ thống biết chi phí này quan trọng. Nhưng đối với external hook -- script người dùng, linter nhóm, server chính sách doanh nghiệp -- đảm bảo cô lập làm cho hệ thống an toàn hơn để mở rộng. Một doanh nghiệp có thể triển khai thực thi chính sách dựa trên hook mà không lo rằng một hook script bị sai lệch sẽ làm sập session của các lập trình viên.

---

## Những Gì Có Thể Áp Dụng, Những Gì Không

Không phải mọi pattern trong Claude Code đều có thể tổng quát hóa. Một số là hậu quả của quy mô, tài nguyên, hoặc các ràng buộc cụ thể mà các nhà xây dựng tác nhân khác có thể không chia sẻ.

### Các Pattern Áp Dụng Cho Bất Kỳ Tác Nhân Nào

**Pattern vòng lặp generator.** Bất kỳ tác nhân nào cần stream phản hồi, xử lý lời gọi tool, và quản lý nhiều trạng thái kết thúc đều được lợi từ việc làm cho vòng lặp rõ ràng thay vì ẩn nó sau callback. Kiểu trả về discriminated union -- mã hóa chính xác lý do tại sao vòng lặp dừng -- là pattern loại bỏ toàn bộ lớp phiên debug "tại sao tác nhân dừng?".

**Bộ nhớ dựa trên tệp với LLM recall.** Chi tiết triển khai cụ thể là của Claude Code, nhưng nguyên tắc -- lưu trữ đơn giản kết hợp với truy xuất thông minh -- áp dụng cho bất kỳ tác nhân nào cần lưu giữ kiến thức qua các session. Phân loại bốn kiểu (người dùng, phản hồi, dự án, tham chiếu) và bài kiểm tra khả năng tái tạo ("điều này có thể được tái tạo từ trạng thái dự án hiện tại không?") là các heuristic thiết kế có thể tái sử dụng.

**Kênh đọc/ghi bất đối xứng cho thực thi từ xa.** Khi đọc là luồng tần suất cao và ghi là RPC tần suất thấp, việc tách biệt chúng là đúng bất kể giao thức transport cụ thể.

**Bộ lọc trước bitmap để tìm kiếm.** Bất kỳ tác nhân nào tìm kiếm trong chỉ mục tệp lớn đều được lợi từ bitmap chữ cái 26-bit như bộ lọc trước. Bốn byte mỗi mục, một so sánh số nguyên mỗi ứng viên -- tỷ lệ chi phí-lợi ích là đáng chú ý.

**Tính ổn định prompt cache như một mối quan tâm kiến trúc.** Nếu tác nhân của bạn sử dụng API với prompt caching, cấu trúc prompt với nội dung ổn định trước và nội dung dễ thay đổi sau không phải là tối ưu hóa -- đó là quyết định kiến trúc xác định cấu trúc chi phí của bạn.

### Các Pattern Đặc Thù Cho Quy Mô Claude Code

**Terminal renderer được fork.** Claude Code đã fork Ink và tái triển khai pipeline render với packed typed array, pool-based interning, và cell-level diffing vì nó cần 60fps streaming trong terminal. Hầu hết các tác nhân render đến giao diện web hoặc đầu ra log đơn giản. Đầu tư kỹ thuật chỉ có ý nghĩa khi render terminal là UI chính của bạn và bạn đang stream ở tần suất cao.

**Hơn 50 checkpoint đo hiệu suất khởi động.** Có ý nghĩa khi bạn có hàng trăm nghìn người dùng và lấy mẫu 0,5% tạo ra dữ liệu có ý nghĩa thống kê. Đối với một tác nhân nhỏ hơn, một hệ thống timing đơn giản hơn là đủ.

**Tám kiểu MCP transport.** Claude Code hỗ trợ stdio, SSE, HTTP, WebSocket, SDK, hai biến thể IDE, và một Claude.ai proxy vì nó phải tích hợp với mọi topo triển khai. Hầu hết các tác nhân cần stdio và HTTP.

**Mô hình bảo mật snapshot hook.** Đóng băng cấu hình hook khi khởi động và không bao giờ đọc lại ngầm là phòng thủ chống lại một mối đe dọa cụ thể: code repository độc hại sửa đổi hook sau khi người dùng chấp nhận hộp thoại tin cậy. Điều này quan trọng khi tác nhân của bạn chạy trong các repository tùy ý với cấu hình `.claude/` không đáng tin cậy. Một tác nhân chỉ chạy trong môi trường đáng tin cậy có thể sử dụng quản lý hook đơn giản hơn.

---

## Chi Phí Của Sự Phức Tạp

Gần hai nghìn tệp. Điều đó mua được gì và tốn gì?

Số lượng tệp là một chỉ số phức tạp gây hiểu nhầm. Phần lớn là cơ sở hạ tầng kiểm thử, định nghĩa kiểu, schema cấu hình, và Ink renderer được fork. Sự phức tạp hành vi thực sự tập trung trong một số ít tệp mật độ cao: `query.ts` (1.700 dòng, vòng lặp tác nhân), `hooks.ts` (4.900 dòng, hệ thống chặn vòng đời), `REPL.tsx` (5.000 dòng, bộ điều phối tương tác), và các hàm xây dựng prompt của hệ thống bộ nhớ.

Sự phức tạp đến từ ba nguồn, mỗi nguồn có tính chất khác nhau:

**Sự đa dạng giao thức.** Hỗ trợ năm giao thức bàn phím terminal, tám kiểu MCP transport, bốn topo thực thi từ xa, và bảy phạm vi cấu hình là phức tạp vốn có. Mỗi giao thức bổ sung là một bổ sung tuyến tính vào codebase, không phải số mũ -- nhưng tổng thì lớn. Sự phức tạp này là ngẫu nhiên theo nghĩa Brooksian: nó đến từ môi trường (phân mảnh terminal, tiến hóa MCP transport, topo triển khai từ xa), không phải từ vấn đề đang được giải quyết.

**Tối ưu hóa hiệu suất.** Pool-based rendering, bộ lọc trước bitmap search, sticky cache latch, và thực thi tool đầu cơ đều thêm phức tạp để đổi lấy lợi ích hiệu suất có thể đo lường. Sự phức tạp này được biện minh bởi phép đo -- mỗi tối ưu hóa đều được đi trước bởi dữ liệu profiling xác định điểm nghẽn. Rủi ro là các tối ưu hóa tích lũy và tương tác theo cách làm cho các đường dẫn nóng (hot path) khó sửa đổi hơn.

**Điều chỉnh hành vi.** Hướng dẫn prompt của hệ thống bộ nhớ, cảnh báo staleness, giao thức xác minh, hướng dẫn chống pattern "bỏ qua bộ nhớ" -- đây không phải là phức tạp code. Chúng là phức tạp prompt, và chúng mang một gánh nặng bảo trì khác. Khi hành vi model thay đổi giữa các phiên bản, các hướng dẫn prompt được tinh chỉnh cẩn thận qua eval có thể cần tinh chỉnh lại. Cơ sở hạ tầng eval (được tham chiếu trong toàn codebase dưới dạng số trường hợp và điểm eval) là phòng thủ chống lại regression, nhưng nó yêu cầu đầu tư liên tục.

Gánh nặng bảo trì của hệ thống này là đáng kể. Một kỹ sư mới đọc codebase phải hiểu không chỉ các đường dẫn code mà còn các kết quả eval đã thúc đẩy các cụm từ prompt cụ thể, các sự cố production đã thúc đẩy các kiểm tra bảo mật cụ thể, và các hồ sơ hiệu suất đã thúc đẩy các tối ưu hóa cụ thể. Các comment code rất kỹ lưỡng -- nhiều comment bao gồm số trường hợp eval và các phép đo trước/sau -- nhưng comment kỹ lưỡng trong gần hai nghìn tệp tự nó là một gánh nặng đọc.

---

## Hướng Đi Của Các Hệ Thống Tác Nhân

Bốn xu hướng được nhìn thấy từ các pattern trong Claude Code, và chúng chỉ ra nơi lĩnh vực đang hướng đến.

### MCP Như Giao Thức Phổ Quát

Chapter 15 mô tả Claude Code là một trong những MCP client hoàn chỉnh nhất. Tầm quan trọng không phải là triển khai của Claude Code -- mà là MCP tồn tại. Một giao thức chuẩn hóa cho khám phá và gọi tool có nghĩa là các tool được xây dựng cho một tác nhân sẽ hoạt động với bất kỳ tác nhân nào. Các hiệu ứng hệ sinh thái là rõ ràng: một MCP server cho Postgres, một khi được xây dựng, phục vụ mọi tác nhân nói MCP. Đầu tư của lập trình viên vào tích hợp tool là có thể di chuyển.

Hàm ý cho các nhà xây dựng tác nhân: nếu bạn đang định nghĩa một giao thức tool tùy chỉnh, bạn có thể đang mắc sai lầm. MCP đủ tốt, nó đang được cải thiện, và các lợi thế hệ sinh thái của một giao thức chuẩn tích lũy theo thời gian. Xây dựng một MCP client, đóng góp vào spec, và để giao thức phát triển qua phản hồi cộng đồng.

### Điều Phối Đa Tác Nhân

Hệ thống sub-agent của Claude Code (Chapter 8), điều phối nhiệm vụ (Chapter 10), và cơ chế fork (Chapter 9) là những triển khai sớm của các pattern đa tác nhân. Chúng giải quyết các vấn đề cụ thể -- chia sẻ cache, khám phá song song, xác minh có cấu trúc -- nhưng chúng cũng tiết lộ thách thức cơ bản: overhead điều phối.

Mỗi thông điệp giữa các tác nhân tiêu thụ token. Mỗi lần fork chia sẻ cache nhưng thêm một nhánh hội thoại mà parent cuối cùng phải đối chiếu. State machine của hệ thống Task (queued, running, completed, failed, cancelled) là máy móc điều phối thêm phức tạp mà không thêm khả năng. Khi các tác nhân trở nên có khả năng hơn, áp lực sẽ chuyển từ "làm thế nào để điều phối nhiều tác nhân?" sang "làm thế nào để làm cho một tác nhân đủ có khả năng để điều phối là không cần thiết?"

Bằng chứng hiện tại gợi ý cả hai cách tiếp cận sẽ cùng tồn tại. Các nhiệm vụ đơn giản sẽ sử dụng tác nhân đơn. Các nhiệm vụ phức tạp sẽ sử dụng các hệ thống đa tác nhân được điều phối. Thách thức kỹ thuật là làm cho overhead điều phối đủ thấp để điểm giao thoa ưu tiên đa tác nhân cho công việc thực sự song song, không chỉ cho các nhiệm vụ phức tạp.

### Bộ Nhớ Liên Tục

Hệ thống bộ nhớ của Claude Code là phiên bản 1 của bộ nhớ tác nhân liên tục. Thiết kế dựa trên tệp, phân loại bốn kiểu, LLM-powered recall, hệ thống staleness, và chế độ KAIROS cho các session dài hạn đều là các giải pháp thế hệ đầu tiên cho một vấn đề sẽ phát triển đáng kể.

Các hệ thống bộ nhớ tương lai có thể sẽ thêm truy xuất có cấu trúc (hệ thống hiện tại truy xuất toàn bộ tệp; các hệ thống tương lai có thể truy xuất các sự kiện cụ thể), học chuyển giao liên dự án (tùy chọn người dùng áp dụng ở mọi nơi, quy ước dự án thì không), và bộ nhớ hợp tác (bộ nhớ nhóm của Chapter 11 là bước đầu tiên, nhưng đồng bộ hóa, giải quyết xung đột, và kiểm soát truy cập là tối thiểu).

Câu hỏi mở là liệu cách tiếp cận dựa trên tệp có mở rộng được không. Ở 200 ký ức mỗi dự án, nó hoạt động. Ở 2.000 ký ức mỗi dự án, bản kê của truy vấn phụ Sonnet trở nên quá lớn, hợp nhất (consolidation) trở nên quá tốn kém, và chỉ mục vượt quá giới hạn của nó. Canh bạc kiến trúc về tệp-thay-vì-cơ-sở-dữ-liệu sẽ đối mặt với bài kiểm tra khó nhất khi mức sử dụng tăng.

### Hoạt Động Tự Chủ

Chế độ KAIROS, agent trích xuất bộ nhớ nền, auto-dream consolidation, thực thi tool đầu cơ -- đây đều là các bước hướng đến hoạt động tự chủ. Tác nhân thực hiện công việc hữu ích mà không cần được yêu cầu: nó nhớ những gì bạn quên nói nó nhớ, nó hợp nhất kiến thức của chính mình trong khi bạn ngủ, nó bắt đầu thực thi tool tiếp theo trước khi phản hồi hiện tại hoàn tất.

Quỹ đạo rõ ràng. Các tác nhân tương lai sẽ ít phản ứng hơn và chủ động hơn. Chúng sẽ nhận thấy các pattern mà người dùng chưa mô tả, đề xuất sửa chữa mà người dùng chưa yêu cầu, và duy trì kiến thức của chính mình mà không có lệnh `/remember` rõ ràng. Hệ thống bộ nhớ của Claude Code, với lưới an toàn trích xuất nền và các heuristic "cần lưu gì" được kỹ thuật prompt, là nguyên mẫu cho tương lai này.

Ràng buộc là sự tin tưởng. Hoạt động tự chủ đòi hỏi người dùng phải tin tưởng rằng tác nhân sẽ làm đúng khi không có người giám sát. Bộ nhớ dựa trên tệp, hệ thống hook có thể quan sát, cảnh báo staleness, hộp thoại xác nhận quyền -- tất cả những thứ này tồn tại vì sự tin tưởng phải được kiếm được, không phải giả định. Con đường đến các tác nhân tự chủ hơn đi qua các tác nhân minh bạch hơn.

---

## Lời Kết

Mười bảy chương. Sáu trừu tượng cốt lõi. Một vòng lặp generator ở trung tâm, các tool mở rộng ra ngoài, bộ nhớ vươn ngược qua thời gian, hook canh giữ vành đai, một công cụ render dịch tất cả thành các ký tự trên màn hình, và MCP kết nối nó với thế giới bên ngoài codebase.

Pattern sâu sắc nhất trong Claude Code không phải là bất kỳ kỹ thuật đơn lẻ nào. Đó là quyết định lặp đi lặp lại để đẩy sự phức tạp ra các ranh giới. Hệ thống render đẩy sự phức tạp đến các pool và diff -- bên trong pipeline, mọi thứ đều là so sánh số nguyên. Hệ thống input đẩy sự phức tạp đến tokenizer và keybinding resolver -- bên trong các handler, mọi thứ đều là typed action. Hệ thống bộ nhớ đẩy sự phức tạp đến giao thức ghi và bộ chọn recall -- bên trong hội thoại, mọi thứ đều là ngữ cảnh. Vòng lặp tác nhân đẩy sự phức tạp đến các trạng thái kết thúc và hệ thống tool -- bên trong vòng lặp, đó chỉ là: stream, thu thập, thực thi, thêm vào, lặp lại.

Mỗi ranh giới hấp thụ hỗn loạn và xuất ra trật tự. Byte thô trở thành `ParsedKey`. Tệp Markdown trở thành ký ức được gợi nhớ. MCP JSON-RPC trở thành đối tượng `Tool`. Exit code hook trở thành quyết định xác nhận quyền. Ở một phía của mỗi ranh giới, thế giới lộn xộn -- năm giao thức bàn phím, các OAuth server dễ hỏng, bộ nhớ cũ, hook repository không đáng tin cậy. Ở phía kia, thế giới được gõ, giới hạn, và được xử lý toàn diện.

Nếu bạn đang xây dựng một hệ thống tác nhân, đây là bài học có thể chuyển giao. Không phải các kỹ thuật cụ thể -- bạn có thể không cần pool-based rendering hay chế độ KAIROS hay tám MCP transport. Nhưng nguyên tắc: xác định các ranh giới của bạn, hấp thụ sự phức tạp ở đó, và giữ cho mọi thứ giữa chúng sạch sẽ. Các ranh giới là nơi kỹ thuật phức tạp. Nội thất là nơi kỹ thuật thú vị. Thiết kế cho nội thất thú vị, và đầu tư ngân sách phức tạp của bạn ở các cạnh.

Mã nguồn là mở. Con cua có bản đồ trong càng. Hãy đọc nó.
