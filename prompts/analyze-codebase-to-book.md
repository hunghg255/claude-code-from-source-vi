# Prompt: Biến Bất kỳ Codebase Nào Thành Một Cuốn Sách Kỹ thuật

Một hệ thống có thể tái sử dụng để phân tích codebase và tạo ra một cuốn sách kỹ thuật chất lượng xuất bản sử dụng các AI agent song song. Được thiết kế để tạo ra đầu ra tương đương với một cuốn sách kỹ thuật O'Reilly.

---

## Prompt

```
Tôi muốn bạn phân tích mã nguồn tại [đường dẫn] và tạo ra một cuốn sách kỹ thuật
toàn diện về kiến trúc, pattern, và nội bộ của nó.

Cuốn sách nên đọc như một ấn phẩm kỹ thuật chuyên nghiệp — loại sách mà một kỹ
sư cấp cao sẽ mua để hiểu sâu về hệ thống. Không phải tài liệu. Không phải
hướng dẫn. Một cuốn sách dạy cách hệ thống hoạt động, tại sao mỗi quyết định được
đưa ra, và những pattern nào người đọc có thể áp dụng cho dự án của họ.

---

## Giai đoạn 1: Khám phá

Khởi chạy các agent song song (một agent cho mỗi subsystem chính) để đọc mọi file
trong codebase một cách toàn diện. Mỗi agent cần ghi lại:

- Kiến trúc và ranh giới module
- Các abstraction chính (kiểu, interface, lớp cốt lõi)
- Luồng dữ liệu (thông tin di chuyển qua hệ thống như thế nào)
- Các design pattern (pattern nào được sử dụng và tại sao)
- Các điểm tích hợp (module này kết nối với các module khác như thế nào)
- Các quyết định bất ngờ (bất cứ điều gì không hiển nhiên hoặc khéo léo)

Tạo ra một tài liệu phân tích thô cho mỗi subsystem. Đây là các ghi chú nghiên
cứu, không phải cuốn sách cuối cùng.

## Giai đoạn 2: Đối tượng và Định vị

Trước khi cấu trúc cuốn sách, hãy xác định:

**Đối tượng chính**: Cuốn sách này dành cho ai? Họ đã biết gì? Họ muốn học gì?
Cuốn sách nên phục vụ hai loại độc giả đồng thời:
- Technical leader muốn kiến trúc và lý do thiết kế (có thể bỏ qua các khối code
  và phần deep-dive)
- Kỹ sư cấp cao muốn hiểu ở cấp độ triển khai (đọc mọi thứ, bao gồm cả deep dive)

**Luận điểm cốt lõi**: Một CÁI NHÌN SÂU SẮC lớn về hệ thống này là gì? Mọi chương
nên kết nối trở lại với luận điểm này. Đối với một codebase, đây thường là: "Đây
là cược kiến trúc mà hệ thống này đặt cược, và đây là cách mỗi subsystem phục vụ
cược đó."

**Điều gì khiến nó xứng đáng có một cuốn sách**: Tại sao ai đó không thể chỉ đọc
mã nguồn? Giá trị của cuốn sách là: tường thuật (mã nguồn không có tường thuật),
các pattern xuyên suốt (rải rác qua các file trong mã nguồn), lý do thiết kế
(không có trong code), và bài học có thể chuyển dùng (yêu cầu tổng hợp mà mã nguồn
không thể cung cấp).

## Giai đoạn 3: Cấu trúc

Tổ chức cuốn sách như thể người đọc đang xây dựng hệ thống từ đầu. Mỗi chương nên
giải quyết một vấn đề rõ ràng mà chương tiếp theo phụ thuộc vào. Người đọc không
bao giờ nên gặp một khái niệm đòi hỏi một chương sau để hiểu.

**Các phần**: Nhóm các chương thành 5-7 phần theo chủ đề. Mỗi phần có một câu
epigraph một dòng tạo khung cho phần đó. Các phần tạo ra các điểm dừng đọc tự
nhiên và làm cho mục lục có thể quét.

**Nguyên tắc sắp xếp chương**:
- Nền tảng trước (khởi động, state, giao tiếp với dịch vụ bên ngoài)
- Vòng lặp cốt lõi tiếp theo (chu kỳ thực thi chính — đây thường là chương quan
  trọng nhất)
- Các khả năng được xây dựng trên cốt lõi (tool, plugin, extension)
- Các pattern nâng cao (đa agent, orchestration, điều phối)
- Cơ sở hạ tầng hỗ trợ (UI, mạng, persistence)
- Hiệu năng và tối ưu hóa cuối cùng (bạn không thể tối ưu hóa những gì bạn không
  hiểu)
- Lời kết: tổng hợp, bài học có thể chuyển dùng, triển vọng tương lai

**Kích thước chương**: Mục tiêu 300-800 dòng mỗi chương. Nếu một chương vượt quá
800 dòng, nó đang cố gắng bao gồm quá nhiều — hãy chia nhỏ. Nếu dưới 200 dòng,
có thể không đủ để là một chương độc lập — hãy gộp lại.

Trình bày toàn bộ đề cương với tên phần, tiêu đề chương, và 2-3 bullet point mỗi
chương mô tả những gì nó bao gồm. Nhận phê duyệt trước khi viết.

## Giai đoạn 4: Viết

Viết mỗi chương TỪ ĐẦU sử dụng phân tích Giai đoạn 1 như ghi chú nghiên cứu.
Đừng tái cấu trúc phân tích — viết lại như văn xuôi tường thuật.

### Mẫu Chương

Mỗi chương tuân theo cấu trúc này:

1. **Mở đầu** (2-3 đoạn)
   - Tầng/subsystem này giải quyết vấn đề gì?
   - Tại sao nó tồn tại? Điều gì sẽ phá vỡ nếu không có nó?
   - Nó kết nối với những gì người đọc đã biết như thế nào? (tham chiếu ngược rõ
     ràng đến chương trước)
   - Người đọc sẽ hiểu gì vào cuối chương?

2. **Nội dung** (nội dung cốt lõi)
   - Kết hợp giữa văn xuôi, diagram, đoạn code, và bảng
   - Văn xuôi cho tường thuật và lý do ("tại sao")
   - Diagram cho kiến trúc, luồng dữ liệu, và state machine
   - Code cho các pattern chính (chỉ pseudocode — xem quy tắc bên dưới)
   - Bảng cho tài liệu tham khảo (danh sách trường, tùy chọn cấu hình)

3. **Phần Deep Dive** (tùy chọn, inline)
   - Các phần callout cho chi tiết triển khai mà technical leader có thể bỏ qua
   - Chứa nội dung "làm thế nào điều này thực sự hoạt động ở cấp độ byte"
   - Nên có thể đọc độc lập mà không làm mất tường thuật của chương

4. **Áp dụng Điều này** (phần kết)
   - Chính xác 5 pattern có thể chuyển dùng được rút ra từ chương
   - Mỗi pattern: tên → vấn đề nó giải quyết → cách thích nghi → cạm bẫy cần
     chú ý
   - Đủ cụ thể để hành động, đủ trừu tượng để chuyển sang hệ thống khác
   - Biến đổi định dạng một chút giữa các chương để tránh sự đơn điệu

### Giọng văn và Phong cách

- **Đồng nghiệp chuyên gia**: Như một kỹ sư cấp cao đang thực hiện review kỹ thuật
  sâu cho đồng nghiệp. Không hàn lâm, không hướng dẫn, không tiếp thị.
- **Trực tiếp và có chính kiến**: "Điều này thông minh vì..." / "Đây là abstraction
  sai cho..." / "Lý do điều này tồn tại là..."
- **Không có câu thừa**: Mỗi câu dạy điều gì đó hoặc đặt tiền đề cho điều tiếp
  theo dạy điều gì đó. Nếu một câu không xứng đáng có mặt, hãy cắt nó.
- **Cho thấy sự đánh đổi**: Đừng chỉ mô tả những gì được xây dựng. Giải thích
  những gì KHÔNG được xây dựng và tại sao. Con đường không đi thường mang tính
  dạy học hơn.

### Khối Code

- **Chỉ pseudocode**: Không bao giờ sao chép mã nguồn chính xác. Chỉ PATTERN,
  không phải triển khai.
- **Tối đa 3-5 khối mỗi chương**: Mỗi khối nên có 5-15 dòng.
- **Tên biến khác nhau**: Dùng tên chung minh họa khái niệm, không phải định danh
  chính xác từ mã nguồn.
- **Ghi nhãn là minh họa**: Thêm chú thích như `// Pseudocode — minh họa pattern`
  hoặc `// Đơn giản hóa để rõ ràng`.
- **Đi trước với ngữ cảnh**: Một câu trước khối giải thích NÓ HIỂN THỊ GÌ. Một
  đoạn sau giải thích TẠI SAO pattern này quan trọng.

### Diagram

- **Định dạng Mermaid**: Dùng các khối code mermaid có rào. Chúng render tự nhiên
  trên GitHub và trong hầu hết các framework web.
- **Mọi khái niệm kiến trúc đều có diagram**: Luồng dữ liệu, state machine, cây
  quyết định, timeline, mối quan hệ component.
- **Các loại diagram cần dùng**:
  - `graph TD` / `graph LR` cho kiến trúc và luồng dữ liệu
  - `sequenceDiagram` cho luồng request/response và lifecycle
  - `stateDiagram-v2` cho state machine
  - `flowchart TD` cho cây quyết định và pipeline
  - `gantt` cho timeline và thực thi song song
- **2-4 diagram mỗi chương**: Nhiều hơn cho các chương phức tạp (vòng lặp cốt lõi,
  tool), ít hơn cho các chương tập trung.

### Tham chiếu Chéo

- Mọi chương bắt đầu với tham chiếu ngược rõ ràng đến chương trước
- Tham chiếu chuyển tiếp khi một khái niệm sẽ được mở rộng sau: "Chương N đề cập
  điều này chuyên sâu"
- Mỗi khái niệm có MỘT nơi chuẩn — các chương khác tham chiếu, không giải thích lại

### Kiểm tra Nhất quán

- Không lặp lại các cụm từ tu từ qua các chương
- Định dạng "Áp dụng Điều này" chuẩn hóa (5 pattern mỗi chương)
- Không có số lượng file chính xác hoặc số phiên bản (chúng trở nên lỗi thời)
- Thuật ngữ nhất quán trong suốt

## Giai đoạn 5: Đánh giá Biên tập

Khởi chạy 2-3 agent đánh giá, mỗi agent bao gồm một phần của cuốn sách. Mỗi
người đánh giá đánh giá:

1. **Chất lượng mở đầu**: Nó có móc không? Nó có kết nối đến chương trước không?
2. **Luồng**: Các phần kéo dài, lặp lại, hay liệt kê sự thật mà không xây dựng
   hướng đến một cái nhìn sâu sắc?
3. **Cắt nội dung**: Nội dung nào là nội dung sổ tay tham khảo không phục vụ tường
   thuật? Khối code nào quá dài?
4. **Nội dung thiếu**: Khoảng trống nơi người đọc sẽ bị nhầm lẫn? Thiếu chuyển
   tiếp?
5. **Diagram cần thiết**: Các vị trí cụ thể nơi diagram sẽ thay thế bức tường văn
   bản. Mô tả chi tiết từng diagram.
6. **Nhất quán xuyên chương**: Giọng văn, định dạng, thuật ngữ, mâu thuẫn.
7. **Sửa chữa cụ thể**: 5-10 câu/đoạn cần viết lại, kèm lý do.

Tổng hợp tất cả phản hồi đánh giá thành một kế hoạch hành động ưu tiên duy nhất.

## Giai đoạn 6: Sửa đổi

Áp dụng tất cả phản hồi đánh giá trong một lần:

- **Thay đổi cấu trúc**: Chia/gộp chương, sửa tham chiếu bị hỏng, thêm chương kết
  thúc nếu cần
- **Loại bỏ trùng lặp**: Mỗi khái niệm được giải thích một lần, được tham chiếu
  ở nơi khác
- **Cắt nội dung**: Loại bỏ liệt kê (giữ pattern), cắt bớt các phần phình to, nén
  nội dung tài liệu tham khảo thành bảng
- **Bổ sung nội dung**: Ví dụ cụ thể, ví dụ hook thực tế, diagram tại các vị trí
  đã xác định
- **Nhất quán**: Chuẩn hóa các phần Áp dụng Điều này, sửa các cụm từ lặp lại, xác
  minh tham chiếu chéo

## Giai đoạn 7: Kiểm toán Mã nguồn

Trước khi xuất bản, kiểm toán mọi khối code so với mã nguồn gốc:

- **THAY THẾ** bất kỳ khối nào là bản sao trực tiếp hoặc gần trực tiếp bằng
  pseudocode sử dụng tên biến khác nhau
- **CHÚ THÍCH** các chữ ký kiểu với chú thích "// Minh họa"
- **XÁC MINH** không còn lại văn bản prompt độc quyền, hằng số nội bộ, hay triển
  khai hàm chính xác nào

Cuốn sách dạy pattern và kiến trúc. Nó không nên cho phép tái tạo mã nguồn chính xác.
```

---

## Cách Nó Được Sử dụng

Prompt này đã tạo ra **"Claude Code from Source"** — 18 chương phân tích kiến trúc của AI coding agent của Anthropic, được reverse-engineer từ các source map bị rò rỉ qua npm.

**Theo số liệu:**
- 36 AI agent qua 7 giai đoạn
- ~6 giờ tổng thời gian sản xuất
- Giai đoạn 1: 6 agent khám phá đọc 1.884 file nguồn
- Giai đoạn 2-3: Cấu trúc thành 7 phần, 18 chương
- Giai đoạn 4: 15 agent viết tạo ra 10.320 dòng
- Giai đoạn 5: 3 agent đánh giá tạo ra 900 dòng phản hồi
- Giai đoạn 6: 3 agent sửa đổi cắt 38% (-3.934 dòng), thêm 25+ diagram Mermaid
- Giai đoạn 7: 1 agent kiểm toán xác định 35 bản sao chính xác, 1 agent khử trùng thay thế tất cả bằng pseudocode
- Đầu ra cuối cùng: 6.271 dòng / ~400 trang tương đương
