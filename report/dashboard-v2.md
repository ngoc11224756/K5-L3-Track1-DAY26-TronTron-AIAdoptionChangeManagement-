# Dashboard Hành Động v2 · Nhóm TronTron

**Tình huống:** Ứng dụng ChatGPT trong vận hành nội dung của Ban Truyền thông CLB sinh viên.  
<<<<<<< HEAD
**Phụ trách tổng hợp:** Phạm Thị Hồng Ngọc (Nhóm trưởng) · **Cập nhật lần đầu:** Khóa phạm vi (Nhiệm vụ 1). **Cập nhật lần cuối:** 12/12/2026.
=======
**Phụ trách tổng hợp:** Phạm Thị Hồng Ngọc (Nhóm trưởng) · **Cập nhật cuối:** 12/12/2026.
>>>>>>> 96ba0d9e8397d6465942c29ae8c387dd37ba6a54

---

## 1. Phạm vi (Scope) — *Phụ trách: Phạm Thị Hồng Ngọc*

### 1.1 Công cụ AI, nhóm người dùng và mục tiêu công việc

- **Công cụ AI:** ChatGPT (bản web, chức năng soạn nháp bài đăng, tóm tắt ghi chép họp và gợi ý câu trả lời văn bản).
- **Nhóm người dùng chính:** Thành viên / CTV **Ban Truyền thông** của CLB sinh viên (trực tiếp viết bài, ghi biên bản họp và trực Fanpage).
- **Các vai trò liên quan:**
  - **Người dùng trực tiếp:** Thành viên/CTV Ban Truyền thông.
  - **Người quyết định / duyệt đầu ra:** Trưởng ban Truyền thông.
  - **Người chịu trách nhiệm dữ liệu nguồn:** Ban Tổ chức (BTC) sự kiện / Ban Chủ nhiệm CLB.
  - **Người nhận ca chuyển cấp:** Trưởng ban Truyền thông hoặc Chủ nhiệm CLB (khi gặp câu hỏi nhạy cảm, khiếu nại, hợp tác tài trợ hoặc thông báo chính thức từ nhà trường).
- **Mục tiêu công việc:** Xuất bản bài truyền thông đúng thông tin sự kiện và đúng giọng văn CLB, phát hành biên bản họp gọn rõ người làm–hạn chót, và phản hồi inbox sinh viên chính xác, kịp thời mà không phải đính chính.

### 1.2 Các workflow trong phạm vi (`W1`–`W3`)

| Trường | `W1`: Soạn bài truyền thông sự kiện | `W2`: Tóm tắt biên bản họp tuần | `W3`: Trả lời inbox/comment hỏi đáp sự kiện |
|---|---|---|---|
| **Điểm bắt đầu** | BTC gửi yêu cầu đăng bài kèm thông tin sự kiện | Kết thúc cuộc họp tuần của Ban/CLB | Sinh viên nhắn tin hoặc bình luận hỏi trên Fanpage |
| **Đầu vào** | Brief sự kiện (thời gian, địa điểm, link đăng ký, đối tượng) từ BTC | Ghi chép thô (notes) của thư ký buổi họp | Câu hỏi của sinh viên + tài liệu thông tin sự kiện/FAQ nội bộ |
| **Các bước chính hiện tại** | Nhận brief → (một số bạn) dán vào ChatGPT viết nháp → tự chỉnh sửa → gửi Trưởng ban duyệt → sửa lại → lên lịch đăng | Nhận notes thô → đưa vào ChatGPT tóm tắt → rà lại ý chính & đầu việc → gửi lên nhóm chat chung | Đọc câu hỏi → tra thông tin sự kiện → (một số bạn) nhờ ChatGPT gợi ý câu trả lời → tự sửa lại → gửi phản hồi |
| **Đầu ra & điểm kết thúc** | Bài đăng hoàn chỉnh đúng thông tin, được Trưởng ban duyệt và lên lịch đăng | Bản tóm tắt họp có đủ quyết định + danh sách đầu việc (ai làm, hạn nào) gửi lên nhóm | Câu trả lời chính xác, đúng giọng văn đã gửi cho sinh viên (không phát sinh hỏi lại do sai thông tin) |
| **Ngoài phạm vi** | Bài xử lý khủng hoảng truyền thông, thông báo kỷ luật/tài chính chính thức từ nhà trường | Họp nội bộ mang tính nhân sự/kỷ luật nhạy cảm | Khiếu nại gay gắt, yêu cầu hợp tác tài trợ, vấn đề liên quan đến khoa/trường (chuyển cấp ngay lên Trưởng ban/Chủ nhiệm) |

*Lưu ý: `W2` là workflow đối chứng, giữ nguyên luồng hiện tại trong giai đoạn pilot (ngày 0–60) để so sánh tác động của can thiệp trên `W1` và `W3` (xem `M5` ở Mục 5.1).*

### 1.3 Triệu chứng quan sát được và đơn vị quan sát

- **Triệu chứng quan sát được:** Tại bước soạn nháp và duyệt đầu ra của `W1` (soạn bài sự kiện) và bước soạn phản hồi của `W3` (trả lời inbox), dù thành viên Ban Truyền thông có mở ChatGPT để tạo bản nháp, nội dung vẫn thường phải sửa lớn do sai giọng văn CLB, thiếu chi tiết bắt buộc hoặc tự suy diễn thông tin; hệ quả là nhiều thành viên bỏ qua AI và quay lại tự viết tay hoặc copy mẫu cũ. *"Phải sửa lớn"* được định nghĩa ở Mục 5.1. Với `W3`, lỗi được phát hiện khi Trưởng ban rà lại inbox hoặc khi sinh viên hỏi lại do thông tin chưa khớp.
- **Trạng thái dữ liệu hiện tại:** *Chưa đo định lượng chính thức* (dựa trên quan sát trực tiếp trong các đợt chạy sự kiện gần đây). Dự kiến kiểm tra bằng cách thu mẫu **10–15 ca gần nhất** (so sánh bản nháp AI với bản duyệt cuối và đếm tỷ lệ ca bỏ bước dùng AI).
- **Đơn vị quan sát:** **1 ca nội dung** = 1 bài đăng (`W1`), 1 biên bản họp (`W2`), hoặc 1 lượt hội thoại hỏi đáp hoàn chỉnh (`W3`). Với `W3`, một ca kết thúc khi đã gửi trả lời và sinh viên không hỏi lại cùng thông tin trong 48 giờ, hoặc khi ca được chuyển cấp.
- **Quy tắc đưa vào / loại ra:**
  - *Đưa vào:* Các bài truyền thông thường kỳ (`W1`), biên bản họp tuần (`W2`) và câu hỏi sự kiện chuẩn (`W3`).
  - *Loại ra / tách riêng:* Ca tạo trùng không tính 2 lần; ca phải sửa sau khi đăng do BTC đổi lịch đột xuất (không phải lỗi soạn thảo/AI) được tách riêng; ca ngoài phạm vi (chuyển cấp) không tính vào tỷ lệ xử lý bằng AI.

---

## 2. Chẩn đoán 5 vùng & Nguyên nhân gốc — *Phụ trách: Trần Thị Hà Anh*

**Quy ước trạng thái bằng chứng:** `Đã quan sát` = nhóm thấy trực tiếp trong các đợt chạy sự kiện gần đây, mới ở mức định tính · `Đã quan sát, chưa có bản ghi` = nhóm thấy nhưng không ghi lại lúc xảy ra, nên người ngoài chưa kiểm lại được chi tiết · `Chưa đo` = chưa có số, đã có cách đo · `Giả thuyết` = chưa có căn cứ đủ để loại các cách giải thích khác. Mọi bằng chứng chỉ ghi vai trò, không ghi tên người; bài đăng, tin nhắn inbox và notes họp không đưa lên repo, chỉ ghi kết quả tổng hợp.

### 2.1 Quét 5 vùng

| Vùng | Tín hiệu đã thấy | Điều chưa biết | Đánh dấu |
|---|---|---|---|
| **Sẵn sàng** | Mục tiêu công việc đã rõ (đúng thông tin, đúng giọng, không phải đính chính). Ban **chưa có** tài liệu chuẩn nào để đưa vào ChatGPT: không có mẫu brief bắt buộc từ BTC, không có hướng dẫn giọng văn CLB bằng văn bản, FAQ nội bộ còn rải rác trong nhóm chat. Mỗi bạn dùng tài khoản ChatGPT cá nhân và tự viết prompt riêng. | Brief BTC gửi thường thiếu bao nhiêu trường bắt buộc? Ai chịu trách nhiệm cập nhật FAQ khi sự kiện đổi thông tin? | **Có tín hiệu** |
| **Workflow** | AI nằm **ngoài** luồng: bạn nào muốn dùng thì tự copy brief sang ChatGPT rồi dán kết quả về, không có bước nào quy định đưa đầu vào gì cho AI. Điểm bàn giao duy nhất là "gửi Trưởng ban duyệt", và tại đó bản nháp bị sửa lại phần lớn (`W1`, `W3`). | Số vòng sửa trung bình/ca chưa đếm. Chưa quan sát trọn một ca `W3` từ lúc nhận câu hỏi đến lúc gửi trả lời. | **Có tín hiệu** |
| **Con người** | Một phần thành viên/CTV quay lại tự viết tay hoặc copy mẫu cũ sau khi bản nháp AI bị sửa nhiều. Biết dùng ChatGPT ở mức cơ bản không phải vấn đề chính: bạn nào cũng đã từng mở công cụ. | Bỏ AI vì *không muốn* (mất công hơn tự viết) hay vì *không biết* cách đưa ngữ cảnh vào? Chưa hỏi riêng từng vai trò (thành viên lâu năm, CTV mới, Trưởng ban). | **Chưa đủ dữ liệu** |
| **Tin cậy** | Lớp kiểm duy nhất là Trưởng ban, ở cuối luồng. Người soạn không có checklist tự kiểm trước khi gửi duyệt. Thông tin AI tự suy diễn (giờ, địa điểm, quyền lợi tham gia) chỉ bị phát hiện khi Trưởng ban đọc, hoặc tệ hơn là sau khi đã trả lời sinh viên (`W3`). Lỗi đã sửa không được ghi lại nên lần sau lặp lại. | Đã có ca nào sai thông tin lọt ra ngoài (phải đính chính bài/inbox) chưa, và bao nhiêu ca? | **Có tín hiệu** |
| **Đo lường** | Hiện không đo gì: không đếm ca dùng AI, không lưu bản nháp AI để so với bản cuối, không đếm số vòng sửa. Nhận định "sửa phần lớn" mới dựa trên cảm nhận của Trưởng ban và người soạn. | Chưa có baseline. Chưa thống nhất cách tính "sửa phần lớn". | **Chưa đủ dữ liệu** |

**Kết luận quét:** Tín hiệu mạnh nhất nằm ở **Sẵn sàng + Workflow** (AI không được đưa đủ ngữ cảnh) và **Tin cậy** (không có lớp kiểm trước Trưởng ban, lỗi không quay lại người soạn). Vùng **Con người** có triệu chứng (bỏ AI) nhưng nhóm đánh giá đây là *hệ quả* của hai vùng trên, chưa phải nguyên nhân gốc. Cần kiểm lại bằng `E4` trước khi loại hẳn. Vùng **Đo lường** là điểm yếu chung: phải dựng phép đo ngay trong 30 ngày đầu (chuyển cho Khối B).

### 2.2 Bằng chứng và cách kiểm

| Mã | Phép đo / quan sát | Phạm vi, đơn vị, mẫu số | Trạng thái | Hạn chế | Người làm & hạn |
|---|---|---|---|---|---|
<<<<<<< HEAD
| `E1` | **So bản nháp AI với bản Trưởng ban duyệt.** Với mỗi ca, phân loại lỗi đã sửa: (a) sai/thiếu thông tin sự kiện, (b) thông tin AI tự thêm không có trong brief, (c) sai giọng văn CLB, (d) lỗi trình bày. Ghi brief gốc có đủ 4 trường dữ kiện bắt buộc ở Mục 1.2 không (thời gian, địa điểm, link đăng ký, đối tượng). Khi pilot bắt đầu, mẫu brief TO-BE cũng có 2 trường quy trình bổ sung (tiêu đề và người xác nhận nguồn); hai trường này chỉ dùng để kiểm pilot, không quy vào baseline E1. Định nghĩa `phải sửa lớn` thống nhất là có ít nhất 1 lỗi (a), (b) hoặc (c). | 10–15 ca `W1` gần nhất có dùng AI · đơn vị: ca · mẫu số: số ca có lưu bản nháp AI | **Chưa đo** | Nhiều ca không còn bản nháp AI. Nếu thiếu, thu tiếp 2 tuần tới, yêu cầu người soạn lưu nháp. | Hà Anh · xong trong 2 tuần đầu của mốc 30 ngày |
| `E2` | **Quan sát trọn 1 ca `W1` và 1 ca `W3`** từ lúc nhận yêu cầu đến lúc xong: ghi số lần đổi công cụ, số lần nhập lại thông tin, prompt đã dùng, chỗ phải hỏi lại BTC. | 2 ca · ghi theo bước | **Đã quan sát** (định tính, trong các đợt sự kiện gần đây); **chưa ghi theo mẫu** | 2 ca chỉ minh họa luồng, không dùng để suy ra tỷ lệ. | Hà Anh · ghi theo mẫu trước khi nộp bài nếu kịp, chậm nhất tuần 1 |
=======
| `E1` | **So bản nháp AI với bản Trưởng ban duyệt.** Với mỗi ca, phân loại lỗi đã sửa: (a) sai/thiếu thông tin sự kiện, (b) thông tin AI tự thêm không có trong brief, (c) sai giọng văn CLB, (d) lỗi trình bày. Ghi thêm brief gốc có đủ 4 trường bắt buộc ở Mục 1.2 không (thời gian, địa điểm, link đăng ký, đối tượng). Hai trường thêm trong mẫu brief TO-BE (tiêu đề, người xác nhận nguồn) là trường quy trình, chỉ đo từ khi pilot. | 10–15 ca `W1` gần nhất có dùng AI · đơn vị: ca · mẫu số: số ca có lưu bản nháp AI | **Chưa đo** | Nhiều ca không còn bản nháp AI. Nếu thiếu, thu tiếp 2 tuần tới, yêu cầu người soạn lưu nháp. | Hà Anh · xong trong 2 tuần đầu của mốc 30 ngày |
| `E2` | **Quan sát trọn 1 ca `W1` và 1 ca `W3`** từ lúc nhận yêu cầu đến lúc xong: ghi số lần đổi công cụ, số lần nhập lại thông tin, prompt đã dùng, chỗ phải hỏi lại BTC. | 2 ca · ghi theo bước | **Đã quan sát, chưa có bản ghi.** Nhóm thấy trực tiếp cách làm này trong các đợt sự kiện gần đây nhưng không ghi lại từng ca lúc đó, nên chưa có chi tiết để kiểm | Là căn cứ định tính duy nhất hiện có, chỉ đủ để đặt giả thuyết `A1`, `A2`, chưa đủ để xác nhận. 2 ca chỉ minh họa luồng, không dùng để suy ra tỷ lệ. | Hà Anh · ghi 2 ca mới theo mẫu ở đợt sự kiện kế tiếp, tuần 1 |
>>>>>>> 96ba0d9e8397d6465942c29ae8c387dd37ba6a54
| `E3` | **Đếm ca phải đính chính** (sửa bài sau khi đăng, nhắn lại sinh viên vì trả lời sai), loại trừ ca BTC đổi lịch đột xuất theo quy tắc ở 1.3. | Toàn bộ ca `W1` + `W3` trong đợt sự kiện gần nhất · đơn vị: ca · mẫu số: tổng ca trong đợt | **Chưa đo** | Ca sai qua inbox có thể không được ai ghi nhận; phải rà lại lịch sử tin nhắn Fanpage. | Hà Anh + Trưởng ban (quyền xem Fanpage) · 2 tuần đầu |
| `E4` | **Phỏng vấn ngắn 5 phút** (3 câu: lần gần nhất bỏ AI là vì sao; thường đưa gì vào ChatGPT; nếu có mẫu brief + hướng dẫn giọng văn thì có dùng lại không). | 4–6 người: Trưởng ban, 2–3 thành viên lâu năm, 1–2 CTV mới · chỉ ghi vai trò | **Chưa đo** | Câu trả lời tự khai, dễ lệch theo cách hỏi. Đối chiếu với `E1`, `E2`. | Hà Anh · tuần 1 |

### 2.3 Nguyên nhân gốc (1–2) và cách loại trừ giải thích khác

**`A1` · AI được dùng mà không có đầu vào chuẩn** *(vùng Sẵn sàng + Workflow)* · **Giả thuyết, chờ kiểm bằng `E1`**
- **Nhận định:** Ban chưa có mẫu brief bắt buộc, hướng dẫn giọng văn và FAQ chuẩn để đưa vào ChatGPT. Mỗi người tự prompt với phần thông tin mình có. Khi brief thiếu trường, ChatGPT tự điền cho đủ câu → sai thông tin/tự suy diễn. Khi không có mẫu giọng văn, ChatGPT viết theo giọng chung chung → sai giọng CLB. Hai lỗi này giải thích trực tiếp vì sao Trưởng ban phải sửa phần lớn nội dung.
- **Bằng chứng:** `E2` (đã quan sát, chưa có bản ghi: prompt tự do, không có tài liệu nguồn chung); `E1` sẽ kiểm định lượng.
- **Xác nhận khi:** trong mẫu `E1`, hơn một nửa số ca bị sửa có lỗi loại (a)(b)(c), và các lỗi (a)(b) tập trung ở ca có brief thiếu trường. **Bác bỏ khi:** lỗi chủ yếu là (d), hoặc ca có brief đủ trường vẫn bị sửa nhiều ngang ca brief thiếu.
- **Giải thích khác đã cân nhắc:** (1) *ChatGPT không đủ năng lực viết tiếng Việt theo giọng CLB.* Kiểm bằng cách chạy lại 3–5 brief cũ có kèm mẫu giọng văn + bài mẫu; nếu vẫn sai giọng như cũ thì A1 yếu đi và phải xét lại việc dùng công cụ. (2) *Do người soạn thiếu kỹ năng viết.* Nếu `E1` cho thấy bản tự viết tay cũng bị sửa nhiều như bản AI thì nguyên nhân không nằm ở AI.

**`A2` · Không có lớp kiểm và vòng phản hồi trước điểm duyệt** *(vùng Tin cậy)* · **Giả thuyết, chờ kiểm bằng `E1`, `E3`**
- **Nhận định:** Trưởng ban là người duy nhất chặn lỗi, ở cuối luồng. Người soạn không có checklist đối chiếu với brief/FAQ trước khi gửi, và lỗi đã sửa không quay về người soạn hay vào bộ prompt/mẫu. Vì vậy lỗi giống nhau lặp lại, Trưởng ban mất tin vào bản nháp AI, người soạn thấy dùng AI tốn công hơn → quay lại viết tay. Với `W3`, không có Trưởng ban duyệt từng tin, nên lỗi đi thẳng tới sinh viên.
- **Bằng chứng:** `E2` (đã quan sát, chưa có bản ghi: không có bước tự kiểm, không có nơi ghi lỗi); `E3` sẽ cho biết lỗi đã lọt ra ngoài bao nhiêu; `E1` cho biết cùng loại lỗi có lặp lại giữa các ca không.
- **Xác nhận khi:** `E1` thấy cùng một loại lỗi (a)/(b)/(c) lặp lại ở nhiều ca khác người soạn, **hoặc** `E3` có ít nhất 1 ca phải đính chính không do BTC đổi lịch. **Bác bỏ khi:** lỗi không lặp và `E3` không có ca đính chính nào.
- **Giải thích khác đã cân nhắc:** *Trưởng ban kỹ tính, sửa cả những chỗ không sai.* Kiểm bằng `E1`: tách lỗi thật (a)(b)(c) khỏi chỉnh sửa theo sở thích (d). Nếu phần lớn là (d) thì cần thống nhất tiêu chí "đạt" chứ không phải thêm lớp kiểm.

**Vì sao không chọn "Con người" làm nguyên nhân gốc:** việc bỏ AI xuất hiện *sau* khi bản nháp bị sửa nhiều, nên nhóm xếp nó là hệ quả của `A1`/`A2`. Đây vẫn là **giả thuyết**: nếu `E4` cho thấy nhiều người bỏ AI vì lý do khác (không thấy cần, không được hướng dẫn, ngại bị đánh giá) thì nhóm sẽ thêm `A3` và dùng ADKAR.

### 2.4 Framework đã chọn và tác động tới thiết kế

| Framework | Dùng cho | Kết quả làm thay đổi thiết kế |
|---|---|---|
| **Mollick** (Just Me / Delegated / Automated) | `A1`: tách bước nào giao AI, bước nào người phải giữ | Thông tin sự kiện (giờ, địa điểm, link, quyền lợi) là **Just Me**: người lấy từ brief/FAQ đã chuẩn hóa, AI không được tự thêm. Viết nháp theo giọng CLB là **Delegated**: AI viết, người soạn kiểm. Không bước nào **Automated** ở giai đoạn này, nhất là `W3`, vì sai thông tin đi thẳng tới sinh viên. → TO-BE phải có bước "điền mẫu brief trước khi mở ChatGPT". |
| **Chuỗi kiểm soát tin cậy** (trước / trong / sau khi AI tạo đầu ra) | `A2`: tìm lớp kiểm đang thiếu | *Trước:* brief thiếu trường thì trả về BTC, không đưa vào AI. *Trong:* prompt chuẩn yêu cầu AI đánh dấu `[CẦN XÁC NHẬN]` thay vì tự điền. *Sau:* người soạn tự kiểm theo checklist rồi mới gửi Trưởng ban; lỗi Trưởng ban sửa được ghi vào nhật ký lỗi và cập nhật vào mẫu. → Thêm 2 điểm kiểm và 1 vòng phản hồi vào TO-BE (Mục 3). |
| **ADKAR** | Không dùng ở vòng này | Chưa có dữ liệu để chấm từng bậc (`E4` chưa làm). Nhóm **chưa chấm**, không đoán điểm; sẽ dùng nếu `E4` xác nhận có vấn đề Desire/Ability độc lập với `A1`/`A2`. |

---

## 3. Workflow AS-IS / TO-BE, Bàn giao & Lộ trình 30–60–90 — *Phụ trách: Hoàng Minh Diệp*

*Các thay đổi trong TO-BE nối trực tiếp với chẩn đoán: mẫu brief, nguồn đã xác nhận và cách đánh dấu phần thiếu xử lý `A1`; checklist tự kiểm, nhật ký lỗi và vòng phản hồi xử lý `A2`. Đây là thiết kế đề xuất, chưa phải kết quả pilot. Chưa có baseline hoặc ngưỡng đo nên không xem là kết quả đã kiểm chứng.*

### 3.1 Nguyên tắc vận hành đề xuất

- Dùng AI để **tạo bản nháp**, không tự duyệt, đăng bài hoặc gửi trả lời. Người được phân công vẫn chịu trách nhiệm về nội dung cuối.
- Chỉ dùng brief, FAQ và tài liệu đã được chủ sở hữu nguồn xác nhận còn hiệu lực. Thông tin không có trong nguồn phải ghi `[CẦN XÁC NHẬN]`, không suy diễn.
- Không đưa dữ liệu cá nhân, nội dung inbox có thông tin nhận dạng, hay ghi chép họp nhạy cảm vào ChatGPT bản web. Chỉ xử lý nội dung đã được phép chia sẻ và khử định danh; nếu không thể khử định danh an toàn thì làm thủ công.
- Mỗi ca lưu dấu vết tối thiểu trong **1 bảng tính chung của Ban**: mã ca, phiên bản nguồn, người kiểm tra, kết quả duyệt, loại sửa/lỗi (a–d), thời gian nhận–hoàn tất và có đi đúng luồng TO-BE hay không; không lưu nội dung inbox, prompt, bản ghi nhạy cảm hoặc dữ liệu nhận dạng. **Hà Anh giữ bảng**, Diệp hỗ trợ thiết kế cột và quy trình ghi; khi ca không có dữ liệu đủ thì ghi `Chưa đo`, không ước lượng hoặc điền số.

### 3.2 Luồng trước và sau

| Workflow | AS-IS · hiện trạng đã mô tả | TO-BE · đề xuất sau can thiệp |
|---|---|---|
| **W1 · Soạn bài truyền thông sự kiện** | BTC gửi brief → một số CTV đưa brief vào ChatGPT → tự sửa → Trưởng ban sửa/duyệt → lên lịch đăng. Brief, giọng văn và các chi tiết bắt buộc chưa được mô tả là có checklist thống nhất. | BTC gửi brief theo mẫu (dữ kiện sự kiện + đầu mối xác nhận) → CTV kiểm tra đủ trường, chỉ dùng thông tin được phép → ChatGPT tạo **nháp** theo mẫu và giọng văn đã duyệt, không thêm dữ kiện ngoài brief (`A1`) → CTV tự đối chiếu theo checklist trước khi gửi Trưởng ban (`A2`) → Trưởng ban duyệt bản cuối → mới lên lịch đăng. Thiếu/mâu thuẫn dữ kiện: trả BTC xác nhận trong **24 giờ**; nếu chưa nhận được thì Trưởng ban lùi lịch hoặc chỉ duyệt bản đã bỏ chi tiết chưa xác nhận khi việc bỏ đó không làm sai/lệch thông tin thiết yếu. |
| **W2 · Tóm tắt biên bản họp tuần** | Thư ký đưa notes thô vào ChatGPT → rà ý chính và đầu việc → gửi nhóm chat chung. Chưa nêu bước kiểm tra nội dung nhạy cảm hoặc xác nhận người nhận việc/hạn chót. | **W2 giữ nguyên trong pilot `W1 + W3`; chỉ áp quy tắc khử định danh và không dùng dữ liệu nhạy cảm.** Thư ký kiểm tra quyền và phạm vi sử dụng → nếu được phép, dùng luồng hiện tại để tạo nháp → đối chiếu quyết định/đầu việc với notes và để trống phần chưa rõ → người chủ trì xác nhận trước khi gửi nhóm. Luồng này là workflow đối chứng để xem AI ít sai hơn khi đầu vào notes đủ; không đổi luồng W2 để tránh mất cột mốc so sánh. |
| **W3 · Trả lời inbox/comment hỏi đáp sự kiện** | CTV đọc câu hỏi → tra thông tin sự kiện → đôi khi nhờ ChatGPT gợi ý → tự sửa và gửi. Ca khó/nhạy cảm được chuyển cấp theo phạm vi đã nêu. | CTV phân loại câu hỏi thường gặp và tra FAQ/nguồn sự kiện đã xác nhận → với câu hỏi thông thường, ChatGPT chỉ soạn **gợi ý nháp** từ nội dung nguồn đã khử định danh → CTV xác minh câu trả lời, giọng văn và thông tin hiện hành → CTV tự kiểm theo checklist (`A2`) rồi gửi. Thiếu nguồn, thông tin mâu thuẫn/lỗi thời, hoặc có khiếu nại, tài trợ, vấn đề liên quan khoa/trường: không dùng nháp AI để trả lời; chuyển Trưởng ban/Chủ nhiệm CLB, kèm câu hỏi đã khử định danh, nguồn đã tra và điều cần xác nhận. CTV gửi xác nhận đang kiểm tra và thời hạn phản hồi **24 giờ**; không tự đoán câu trả lời. |

### 3.3 Phân công người–AI, bàn giao và đường lui

| Bước | Phân công | Bàn giao / điều kiện xử lý |
|---|---|---|
| Chuẩn bị đầu vào (W1–W3) | **Just Me:** CTV/thư ký kiểm tra quyền dùng, tính đầy đủ và phiên bản nguồn; chủ sở hữu nguồn (BTC/Chủ nhiệm CLB) xác nhận dữ kiện. | Đầu vào thiếu, nhạy cảm hoặc chưa được phép chia sẻ: dừng dùng AI; hỏi chủ sở hữu nguồn hoặc xử lý thủ công. |
| Tạo nội dung nháp (W1–W3) | **Delegated:** ChatGPT tạo nháp theo mẫu và nguồn được cung cấp; không quyết định sự thật, người nhận việc, hạn chót, mức độ nhạy cảm hay việc có được gửi/đăng. | Đầu ra không có căn cứ, bỏ sót trường bắt buộc hoặc tự thêm thông tin: CTV loại phần đó, quay về nguồn; nếu không xác minh được thì giữ ca ở trạng thái chờ. |
| Kiểm tra và duyệt | **Just Me:** CTV/thư ký kiểm tra; Trưởng ban duyệt bài W1. Thư ký/người chủ trì họp xác nhận W2. CTV chịu trách nhiệm phản hồi W3 theo FAQ đã duyệt; Trưởng ban/Chủ nhiệm quyết định ca ngoại lệ. | Chỉ bản đã được người có trách nhiệm duyệt mới được đăng/gửi. Với W2, mục chưa rõ được ghi cần xác nhận, không biến thành quyết định. |
| Ca ngoại lệ / chuyển cấp | Người phát hiện ca dừng gửi nháp và chuyển người nhận được chỉ định. | Gửi mã ca, loại vấn đề, thông tin đã khử định danh, nguồn đã tra và quyết định cần có. Người nhận xác nhận tiếp nhận trong **12 giờ**; nếu quá hạn, CTV nhắc và báo Chủ nhiệm CLB. Với inbox, CTV gửi ngay xác nhận đang kiểm tra và hẹn phản hồi trong **24 giờ**; nếu chưa thể giải quyết đúng hạn, cập nhật cho sinh viên trước khi hết hạn và nêu thời điểm cập nhật tiếp theo. Trong lúc chờ, không tự gửi nội dung chưa xác minh. |
| Kiểm tra sau khi dùng | Trưởng ban/đầu mối QA rà mẫu đầu ra và lỗi/đính chính; chủ sở hữu nguồn cập nhật tài liệu sai hoặc lỗi thời. | Ghi loại lỗi và bước phát hiện; sau mỗi đợt sự kiện, Trưởng ban và đầu mối QA tổng hợp nhật ký, cập nhật mẫu prompt/hướng dẫn giọng văn và gửi lại nhóm soạn để hạn chế lỗi lặp. Nếu có sai thông tin đã gửi/đăng, dừng dùng mẫu/nguồn liên quan, báo Trưởng ban quyết định đính chính và chuyển ca tương tự sang thủ công đến khi nguồn được sửa. |

**Kiểm soát theo thời điểm**

- **Trước khi AI xử lý — owner: CTV/thư ký; chủ nguồn chịu trách nhiệm phiên bản tài liệu.** Kiểm tra quyền sử dụng, khử định danh, đủ trường và nguồn hiện hành. Không đạt thì chặn đầu vào.
- **Khi có đầu ra — owner: người soạn; người duyệt chịu trách nhiệm phê duyệt.** Đối chiếu dữ kiện với nguồn, checklist trường bắt buộc, giọng văn và nội dung không có căn cứ. Không đạt thì sửa từ nguồn hoặc chuyển người; không gửi/đăng.
- **Sau khi dùng — owner: Trưởng ban/đầu mối QA.** Rà mẫu ca và theo dõi lỗi, sửa lại, bỏ qua AI, đính chính và ca chuyển cấp; sau mỗi đợt sự kiện, cập nhật mẫu prompt/hướng dẫn giọng văn từ nhật ký lỗi và gửi lại nhóm soạn. Khi có lỗi nghiêm trọng hoặc lặp lại, tạm dừng bước AI liên quan và dùng quy trình thủ công cho đến khi xác định nguyên nhân, cập nhật kiểm soát và được Trưởng ban cho phép thử lại.

### 3.4 Lộ trình 30–60–90 ngày

| Mốc | Việc phải xong và phụ trách | Dữ liệu / điều kiện qua mốc | Nếu không qua |
|---|---|---|---|
| **Ngày 0–30 · Chuẩn bị và pilot nhỏ** | **Diệp** cùng Trưởng ban chuẩn hóa mẫu brief W1, hướng dẫn giọng văn kèm 2–3 bài mẫu, FAQ W3, checklist kiểm tra và tuyến chuyển cấp; thống nhất SLA pilot (BTC bổ sung brief trong 24 giờ; xác nhận nhận ca chuyển cấp trong 12 giờ; inbox được cập nhật trong 24 giờ). Chủ sở hữu nguồn xác nhận tài liệu; **Hà Anh** hỗ trợ rà mẫu ca và ghi lỗi. Chọn phạm vi pilot: **W1 + W3 của 1 đợt sự kiện**, có người duyệt và phương án thủ công; W2 chỉ dùng làm đối chứng, không thay đổi luồng. | Ghi baseline trước khi đổi theo định nghĩa ca ở Mục 1; lấy mẫu các ca đủ điều kiện, ghi nguồn, lần sửa, lỗi, ca bỏ AI và thời gian vào bảng chung. Chỉ bắt đầu pilot khi có nguồn hợp lệ, quy tắc dữ liệu, người duyệt/người nhận ca, baseline và SLA được Trưởng ban xác nhận. Kỳ baseline lấy từ `E1` và `E3`; kỳ pilot theo từng đợt sự kiện/2 tuần. Chỉ viết “đạt” sau khi bảng chỉ số `M1`–`M4` ở Khối B có cỡ mẫu và ngưỡng cụ thể. | Chưa đủ quyền, nguồn, người chịu trách nhiệm, cách đo hoặc SLA được xác nhận: chưa đưa AI vào ca thật; tiếp tục quy trình thủ công và khắc phục điều kiện nền. |
| **Ngày 31–60 · Kiểm tra trong công việc** | **Trưởng ban** vận hành pilot; **Diệp** theo dõi điểm nghẽn và cập nhật workflow/checklist; CTV dùng luồng mới; **Hà Anh** rà mẫu và phân loại lỗi. | So sánh ca pilot với baseline trên cùng định nghĩa: `M1` tỷ lệ bản nháp không có lỗi a/b/c, `M2` tỷ lệ ca đính chính, `M3` tỷ lệ ca đi đúng luồng TO-BE, `M4` mức lặp lại lỗi giữa hai kỳ. **Qua mốc 60:** `M2` không tăng so với baseline, `M1` đạt ngưỡng Khối B, `M3` không làm tăng thời gian/vòng sửa vượt ngưỡng đã chốt, không có lỗi nghiêm trọng chưa xử lý và người nhận ca hoạt động được. | Nếu một trong các ngưỡng trên không đạt, thiếu căn cứ hoặc luồng bị bỏ qua: thu hẹp/đóng băng workflow liên quan, quay về thủ công, xác định nguyên nhân và thử lại sau khi sửa. Dừng ngay nếu có lộ dữ liệu hoặc thông tin sai nghiêm trọng được gửi/đăng; chỉ xử lý thủ công cho ca tương tự cho tới khi được Trưởng ban cho phép thử lại. |
| **Ngày 61–90 · Quyết định duy trì hay mở rộng** | **Trưởng ban/Chủ nhiệm CLB** quyết định; **Diệp** bàn giao quy trình và owner vận hành; Nhài cung cấp bảng đo, Hà Anh tổng hợp QA. | Đối chiếu `M1`–`M4` của ít nhất một kỳ pilot hoàn chỉnh; xác nhận có người duy trì nguồn, QA, xử lý lỗi và chuyển cấp. **Tiếp tục mở rộng:** chỉ khi `M1` và `M2` đạt ngưỡng Khối B; `M3` ở mức được chấp nhận và không làm tăng tải quá ngưỡng; `M4` không ghi lặp lại lỗi cùng loại; không còn rủi ro chưa kiểm soát. **Sửa:** nếu chất lượng/mức làm lại xấu nhưng chưa có sự cố dừng → sửa quy trình/checklist/nguồn rồi đo lại trong 2 tuần tiếp theo hoặc đợt sự kiện kế tiếp. | Nếu chưa đạt hoặc dữ liệu chưa đủ: giữ pilot giới hạn và đo/sửa thêm, không tuyên bố thành công hay mở rộng. Nếu rủi ro không thể kiểm soát, `M2` tăng với sai thông tin nghiêm trọng hoặc có lộ dữ liệu: dừng bước AI tương ứng, duy trì quy trình thủ công và ghi người/việc bàn giao. |

*Các ngưỡng định lượng, kỳ đo và tiêu chí Tiếp tục/Sửa/Dừng sẽ được nối với mã `M#` sau khi Nhài hoàn tất Khối B. Chưa có số liệu thì trạng thái là “chưa đo”, không phải đạt.*

---

## 4. Khối A · Chẩn đoán và Can thiệp — *Phụ trách: Trần Thị Hà Anh & Hoàng Minh Diệp*

| Mã | Triệu chứng, vùng, workflow (`W#`) | Bằng chứng và nguyên nhân gốc | Framework và can thiệp (người phụ trách, dấu hiệu xong) | Chỉ số liên kết (`M#`) |
|---|---|---|---|---|
| `A1` | Trưởng ban sửa phần lớn bản nháp AI vì sai thông tin / tự suy diễn / sai giọng · vùng **Sẵn sàng + Workflow** · `W1`, `W3` | **Nguyên nhân (giả thuyết):** AI được dùng không có đầu vào chuẩn (không có mẫu brief bắt buộc, hướng dẫn giọng văn, FAQ chuẩn); ChatGPT tự điền phần brief thiếu. **Bằng chứng:** `E2` đã quan sát, chưa có bản ghi (prompt tự do, không có tài liệu nguồn chung); `E1` chưa đo: so 10–15 bản nháp AI với bản duyệt, phân loại lỗi. | **Framework:** Mollick (thông tin sự kiện = Just Me; viết nháp = Delegated). **Can thiệp:** Mẫu brief bắt buộc và chỉ dẫn giọng văn/FAQ đã duyệt làm nguồn đầu vào cho nháp AI; thiếu trường thì trả BTC, không yêu cầu AI tự điền. **Owner:** Diệp + Trưởng ban. **Xong khi:** Trưởng ban duyệt mẫu brief, FAQ và hướng dẫn giọng văn; 100% ca pilot W1/W3 có nguồn được xác nhận trước khi soạn. | `M1` (sản phẩm), `M3`; đối chứng `M5` |
| `A2` | Lỗi lặp lại giữa các ca, có ca sai thông tin tới sinh viên; người soạn bỏ AI · vùng **Tin cậy** · `W1`, `W3` | **Nguyên nhân (giả thuyết):** Trưởng ban là lớp kiểm duy nhất, ở cuối luồng; không có checklist tự kiểm, lỗi không quay lại người soạn/mẫu. **Bằng chứng:** `E2` đã quan sát, chưa có bản ghi (không có bước tự kiểm, không có nơi ghi lỗi); `E3` chưa đo: đếm ca phải đính chính trong đợt gần nhất; `E1` kiểm lỗi lặp. | **Framework:** Chuỗi kiểm soát tin cậy (thiếu lớp *trước* và *sau*). **Can thiệp:** Checklist tự kiểm trước khi gửi duyệt và nhật ký lỗi theo nhóm (a)–(d); sau mỗi đợt sự kiện, Trưởng ban + Hà Anh rà lỗi, cập nhật mẫu prompt/hướng dẫn giọng văn và báo lại nhóm soạn. **Owner:** Trưởng ban + Hà Anh (QA), Diệp cập nhật mẫu. **Xong khi:** mọi ca pilot W1/W3 có checklist và nhật ký lỗi; sau đợt sự kiện có ít nhất một lần rà và cập nhật/ghi rõ không cần đổi vì không có lỗi lặp. | `M2` (rủi ro, ưu tiên cao nhất), `M4`, `M3` |

---

## 5. Khối B · Đo lường và Quy tắc Quyết định — *Phụ trách: Phùng Thị Nhài*

### 5.1 Bảng chỉ số (tối thiểu 1 cấp sản phẩm + 1 cấp workflow)

**Quy ước chung:**
- **Ca "phải sửa lớn"** = bản duyệt cuối có ít nhất 1 lỗi loại (a) sai/thiếu thông tin sự kiện, (b) thông tin AI tự thêm không có trong brief, hoặc (c) sai giọng văn CLB, theo phân loại ở `E1`. Lỗi loại (d) trình bày không tính.
- **Ca sai nghiêm trọng** = thông tin sai về thời gian, địa điểm, link đăng ký, đối tượng hoặc quyền lợi tham gia đã tới sinh viên (bài đã đăng hoặc tin đã gửi).
- **Kỳ đo:** mỗi đợt sự kiện hoặc 2 tuần, lấy mốc nào đến trước. Cần **≥ 10 ca** (`W1` + `W3`) mới kết luận cho một kỳ; ít hơn thì gộp sang kỳ sau.
- **Nguồn dữ liệu chung:** bảng dấu vết ca của Ban (mã ca, workflow, có dùng AI không, brief đủ trường không, checklist đã điền không, loại lỗi, số vòng sửa, có đính chính không). Hà Anh giữ bảng. Bảng không chứa nội dung inbox hay tên người.
- **Baseline** đều **chưa đo**. Target dưới đây là **ngưỡng tạm**: nhóm chốt lại ở mốc ngày 30, khi đã có baseline thật từ `E1`, `E3`. Nếu baseline cho thấy target quá dễ hoặc không khả thi thì sửa target, ghi lại lý do.

| Mã | Cấp & định nghĩa | Công thức & đơn vị | Baseline | Target & ngưỡng | Dữ liệu đo | Owner & hành động nếu xấu |
|---|---|---|---|---|---|---|
| `M1` | **Sản phẩm** · Chất lượng bản nháp AI khi tới người duyệt (`A1`) | Số ca có nháp AI **không** phải sửa lớn ÷ số ca có nháp AI được duyệt/rà trong kỳ (`W1`: Trưởng ban duyệt; `W3`: QA rà mẫu 5 ca/kỳ) · % | **Chưa đo.** Lấy từ `E1` (10–15 ca `W1` gần nhất) | Ngày 60: **≥ 60%**. Ngày 90: **≥ 70%**, giữ 2 kỳ liên tiếp. Đỏ: **không cao hơn baseline** sau 2 kỳ pilot | Bảng dấu vết ca: cột loại lỗi | **Diệp + Trưởng ban.** Xem lỗi nào chiếm nhiều nhất: (a)/(b) thì sửa mẫu brief và prompt `[CẦN XÁC NHẬN]`; (c) thì bổ sung hướng dẫn giọng văn và bài mẫu. Đỏ sau 2 vòng sửa mẫu thì xét **Dừng** bước AI ở workflow đó |
| `M2` | **Workflow** · Ca phải đính chính sau khi đăng/gửi (`A2`) — **chỉ số rủi ro, ưu tiên cao nhất** | Số ca `W1` + `W3` phải đính chính ÷ tổng ca `W1` + `W3` trong kỳ (loại ca BTC đổi lịch đột xuất, theo 1.3) · %. Đếm riêng số **ca sai nghiêm trọng** | **Chưa đo.** Lấy từ `E3` (đợt sự kiện gần nhất) | **≤ baseline** ở mọi kỳ và **0 ca sai nghiêm trọng do AI tự thêm**. Đỏ: cao hơn baseline 1 kỳ, hoặc có ≥ 1 ca nghiêm trọng | Bảng dấu vết ca + rà lịch sử bài đăng/inbox Fanpage | **Trưởng ban + Hà Anh (QA).** 1 ca nghiêm trọng: tạm dừng bước AI ở workflow đó, truy lỗi lọt qua lớp kiểm nào, sửa checklist. Cao hơn baseline 2 kỳ liên tiếp hoặc 2 ca nghiêm trọng trong 1 kỳ: **Dừng** (xem 5.2) |
| `M3` | **Workflow** · Ca đi đúng luồng TO-BE — đo *adoption*, không đếm lượt mở ChatGPT (`A1`, `A2`) | Số ca có brief đủ trường **và** checklist tự kiểm đã điền ÷ số ca trong phạm vi pilot · % | Không áp dụng: luồng mới chưa có trước pilot. Đo từ kỳ đầu tiên của pilot | Ngày 60: **≥ 70%**. Ngày 90: **≥ 80%**. Đỏ: **< 50%** ở bất kỳ kỳ nào | Bảng dấu vết ca: cột brief đủ trường, checklist | **Diệp.** Hỏi nhanh người bỏ luồng (dùng câu hỏi của `E4`). Thiếu brief thì làm việc lại với BTC; checklist quá dài thì rút gọn. Chỉ thêm hướng dẫn khi lý do là *không biết cách* |
| `M4` | **Workflow** · Công sửa mỗi ca `W1` — chặn rủi ro luồng mới chậm hơn viết tay (`R7`) | Tổng số vòng gửi lại giữa người soạn và Trưởng ban ÷ số ca `W1` trong kỳ · vòng/ca | **Chưa đo.** Lấy từ `E1` (đếm lại vòng sửa trong tin nhắn duyệt bài) | **≤ baseline** từ ngày 60. Đỏ: cao hơn baseline 2 kỳ liên tiếp | Bảng dấu vết ca: cột số vòng sửa | **Diệp.** Xem bước nào gây vòng sửa: brief thiếu, checklist chưa bắt được lỗi, hay Trưởng ban sửa theo sở thích (lỗi d). Bỏ bớt bước kiểm không bắt được lỗi nào |
| `M5` | **Workflow · đối chứng** · Ca `W2` phải sửa lớn (`W2` giữ nguyên luồng hiện tại trong suốt pilot để làm mốc so sánh) | Số biên bản `W2` phải sửa lớn ÷ số biên bản `W2` trong kỳ · % | **Chưa đo.** Rà 4–6 biên bản gần nhất | Không đặt target. Dùng để so: `M1` tăng mà `M5` đứng yên thì cải thiện nhiều khả năng đến từ can thiệp, không phải do mọi người quen tay hơn | Bảng dấu vết ca: dòng `W2` | **Nhài.** Nếu `M5` cũng tăng mạnh như `M1` thì không kết luận can thiệp có hiệu quả; ghi vào memo kỳ đó |

### 5.2 Mốc và quy tắc quyết định (Tiếp tục / Sửa / Dừng)

**Thứ tự ưu tiên khi chỉ số trái chiều:** `M2` (rủi ro tới sinh viên) > `M1` (chất lượng) > `M4` (công sửa) > `M3` (mức dùng luồng mới).
- `M3` cao nhưng `M2` xấu → **không được Tiếp tục**. Mọi người dùng nhiều mà sai nhiều hơn thì luồng mới đang hại.
- `M1` tăng nhưng `M4` xấu 2 kỳ → **Sửa**. Bản nháp tốt hơn nhưng tốn công hơn thì người soạn sẽ lại bỏ AI.
- `M1` không tăng nhưng `M2` tốt → **Sửa**, không Dừng. Lớp kiểm đang chặn được lỗi, nhưng đầu vào (`A1`) chưa được xử lý đúng chỗ.

**Dừng ngay, không chờ mốc:**
- Có dữ liệu cá nhân của sinh viên/thành viên bị đưa vào ChatGPT hoặc lên repo.
- **2 ca sai nghiêm trọng trong cùng 1 kỳ** do nội dung AI tự thêm.

Khi đó dừng bước AI ở workflow liên quan và quay về làm thủ công. Trưởng ban/Chủ nhiệm quyết định có thử lại không, sau khi đã sửa lớp kiểm.

| Mốc | Tiếp tục | Sửa | Dừng |
|---|---|---|---|
| **Ngày 30** · đủ điều kiện bắt đầu pilot chưa | Có baseline `M1`, `M2`, `M4` (từ `E1`, `E3`, mỗi cái ≥ 10 ca); mẫu brief, FAQ, hướng dẫn giọng văn, checklist đã được Trưởng ban duyệt; có bảng dấu vết ca; **`E1`, `E3` không bác bỏ `A1`, `A2`** (theo tiêu chí ở 2.3) → **bắt đầu pilot** `W1` + `W3` của 1 đợt sự kiện | Thiếu một trong các điều kiện trên → chưa pilot, lùi tối đa 2 tuần để bổ sung. `E1`/`E3` bác bỏ một nguyên nhân → quay lại Mục 2 chẩn đoán lại, sửa can thiệp tương ứng trước khi pilot | Sau 2 tuần lùi vẫn không có người duyệt hoặc không có nguồn hợp lệ → dừng ý định pilot ở học kỳ này, giữ quy trình thủ công |
| **Ngày 60** · pilot có chạy được trong ca thật | `M2` ≤ baseline, 0 ca nghiêm trọng **và** `M1` ≥ 60% **và** `M3` ≥ 70% **và** `M4` ≤ baseline | `M2` đạt nhưng một trong `M1`, `M3`, `M4` chưa đạt → sửa đúng phần theo cột "hành động nếu xấu", chạy thêm 1 kỳ | `M2` cao hơn baseline 2 kỳ liên tiếp, hoặc rơi vào điều kiện dừng ngay |
| **Ngày 90** · duy trì hay mở rộng | `M1` ≥ 70% và `M3` ≥ 80% giữ **2 kỳ liên tiếp**, `M2` ≤ baseline, `M4` ≤ baseline, có owner vận hành bảng dấu vết và nhật ký lỗi → **duy trì** `W1`, `W3`; cân nhắc đưa `W2` vào luồng mới | Đạt `M2` nhưng `M1`/`M3` chưa đạt đủ 2 kỳ → giữ pilot giới hạn thêm 30 ngày, không mở rộng | `M1` **không cao hơn baseline** sau 2 vòng sửa mẫu, trong khi `M3` ≥ 70% (mọi người đã làm đúng luồng mà nháp vẫn không tốt hơn) → bước AI không tạo giá trị cho Ban; **Dừng**, quay về thủ công + mẫu cũ |

**Quyết định hiện tại (ngày 12/12/2026): Sửa.** Chưa có baseline nên chưa thể nói AI đang tạo giá trị hay không. Ban chưa mở rộng; trước hết dựng đầu vào chuẩn (`A1`) và lớp kiểm (`A2`), đo baseline, rồi pilot có điều kiện theo các mốc trên. Chi tiết ở `report/decision-memo.md`.
