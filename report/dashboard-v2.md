# Dashboard Hành Động v2 · Nhóm TronTron

**Tình huống:** Ứng dụng ChatGPT trong vận hành nội dung của Ban Truyền thông CLB sinh viên.  
**Phụ trách tổng hợp:** Phạm Thị Hồng Ngọc (Nhóm trưởng) · **Cập nhật lần đầu:** Khóa phạm vi (Nhiệm vụ 1).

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

### 1.3 Triệu chứng quan sát được và đơn vị quan sát

- **Triệu chứng quan sát được:** Tại bước soạn nháp và duyệt đầu ra của `W1` (soạn bài sự kiện) và `W3` (trả lời inbox), dù thành viên Ban Truyền thông có mở ChatGPT để tạo bản nháp, Trưởng ban vẫn phải sửa lại phần lớn nội dung do sai giọng văn CLB, thiếu chi tiết bắt buộc hoặc tự suy diễn thông tin; hệ quả là nhiều thành viên bỏ qua AI và quay lại tự viết tay hoặc copy mẫu cũ.
- **Trạng thái dữ liệu hiện tại:** *Chưa đo định lượng chính thức* (dựa trên quan sát trực tiếp trong các đợt chạy sự kiện gần đây). Dự kiến kiểm tra bằng cách thu mẫu **10–15 ca gần nhất** (so sánh bản nháp AI với bản duyệt cuối và đếm tỷ lệ ca bỏ bước dùng AI).
- **Đơn vị quan sát:** **1 ca nội dung** = 1 bài đăng (`W1`), 1 biên bản họp (`W2`), hoặc 1 lượt hội thoại hỏi đáp hoàn chỉnh (`W3`).
- **Quy tắc đưa vào / loại ra:**
  - *Đưa vào:* Các bài truyền thông thường kỳ (`W1`), biên bản họp tuần (`W2`) và câu hỏi sự kiện chuẩn (`W3`).
  - *Loại ra / tách riêng:* Ca tạo trùng không tính 2 lần; ca phải sửa sau khi đăng do BTC đổi lịch đột xuất (không phải lỗi soạn thảo/AI) được tách riêng; ca ngoài phạm vi (chuyển cấp) không tính vào tỷ lệ xử lý bằng AI.

---

## 2. Chẩn đoán 5 vùng & Nguyên nhân gốc — *Phụ trách: Trần Thị Hà Anh*

**Quy ước trạng thái bằng chứng:** `Đã quan sát` = nhóm thấy trực tiếp trong các đợt chạy sự kiện gần đây, mới ở mức định tính · `Chưa đo` = chưa có số, đã có cách đo · `Giả thuyết` = chưa có căn cứ đủ để loại các cách giải thích khác. Mọi bằng chứng chỉ ghi vai trò, không ghi tên người; bài đăng, tin nhắn inbox và notes họp không đưa lên repo, chỉ ghi kết quả tổng hợp.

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

| Mã | Phép đo / quan sát | Phạm vi, đơn vị, mẫu số | Trạng thái | Hạn chế |
|---|---|---|---|---|
| `E1` | **So bản nháp AI với bản Trưởng ban duyệt.** Với mỗi ca, phân loại lỗi đã sửa: (a) sai/thiếu thông tin sự kiện, (b) thông tin AI tự thêm không có trong brief, (c) sai giọng văn CLB, (d) lỗi trình bày. Ghi thêm brief gốc có đủ 5 trường bắt buộc không (thời gian, địa điểm, link đăng ký, đối tượng, đầu mối liên hệ). | 10–15 ca `W1` gần nhất có dùng AI · đơn vị: ca · mẫu số: số ca có lưu bản nháp AI | **Chưa đo** | Nhiều ca không còn bản nháp AI. Nếu thiếu, thu tiếp 2 tuần tới, yêu cầu người soạn lưu nháp. |
| `E2` | **Quan sát trọn 1 ca `W1` và 1 ca `W3`** từ lúc nhận yêu cầu đến lúc xong: ghi số lần đổi công cụ, số lần nhập lại thông tin, prompt đã dùng, chỗ phải hỏi lại BTC. | 2 ca · ghi theo bước | **Đã quan sát** (định tính, trong các đợt sự kiện gần đây); **chưa ghi theo mẫu** | 2 ca chỉ minh họa luồng, không dùng để suy ra tỷ lệ. |
| `E3` | **Đếm ca phải đính chính** (sửa bài sau khi đăng, nhắn lại sinh viên vì trả lời sai), loại trừ ca BTC đổi lịch đột xuất theo quy tắc ở 1.3. | Toàn bộ ca `W1` + `W3` trong đợt sự kiện gần nhất · đơn vị: ca · mẫu số: tổng ca trong đợt | **Chưa đo** | Ca sai qua inbox có thể không được ai ghi nhận; phải rà lại lịch sử tin nhắn Fanpage. |
| `E4` | **Phỏng vấn ngắn 5 phút** (3 câu: lần gần nhất bỏ AI là vì sao; thường đưa gì vào ChatGPT; nếu có mẫu brief + hướng dẫn giọng văn thì có dùng lại không). | 4–6 người: Trưởng ban, 2–3 thành viên lâu năm, 1–2 CTV mới · chỉ ghi vai trò | **Chưa đo** | Câu trả lời tự khai, dễ lệch theo cách hỏi. Đối chiếu với `E1`, `E2`. |

### 2.3 Nguyên nhân gốc (1–2) và cách loại trừ giải thích khác

**`A1` · AI được dùng mà không có đầu vào chuẩn** *(vùng Sẵn sàng + Workflow)*
- **Nhận định:** Ban chưa có mẫu brief bắt buộc, hướng dẫn giọng văn và FAQ chuẩn để đưa vào ChatGPT. Mỗi người tự prompt với phần thông tin mình có. Khi brief thiếu trường, ChatGPT tự điền cho đủ câu → sai thông tin/tự suy diễn. Khi không có mẫu giọng văn, ChatGPT viết theo giọng chung chung → sai giọng CLB. Hai lỗi này giải thích trực tiếp vì sao Trưởng ban phải sửa phần lớn nội dung.
- **Bằng chứng:** `E2` (đã quan sát: prompt tự do, không có tài liệu nguồn chung); `E1` sẽ kiểm định lượng. **Nếu đúng**, phần lớn lỗi thuộc loại (a)(b)(c) và tập trung ở các ca có brief thiếu trường.
- **Giải thích khác đã cân nhắc:** (1) *ChatGPT không đủ năng lực viết tiếng Việt theo giọng CLB.* Kiểm bằng cách chạy lại 3–5 brief cũ có kèm mẫu giọng văn + bài mẫu; nếu vẫn sai giọng như cũ thì A1 yếu đi và phải xét lại việc dùng công cụ. (2) *Do người soạn thiếu kỹ năng viết.* Nếu `E1` cho thấy bản tự viết tay cũng bị sửa nhiều như bản AI thì nguyên nhân không nằm ở AI.

**`A2` · Không có lớp kiểm và vòng phản hồi trước điểm duyệt** *(vùng Tin cậy)*
- **Nhận định:** Trưởng ban là người duy nhất chặn lỗi, ở cuối luồng. Người soạn không có checklist đối chiếu với brief/FAQ trước khi gửi, và lỗi đã sửa không quay về người soạn hay vào bộ prompt/mẫu. Vì vậy lỗi giống nhau lặp lại, Trưởng ban mất tin vào bản nháp AI, người soạn thấy dùng AI tốn công hơn → quay lại viết tay. Với `W3`, không có Trưởng ban duyệt từng tin, nên lỗi đi thẳng tới sinh viên.
- **Bằng chứng:** `E2` (đã quan sát: không có bước tự kiểm, không có nơi ghi lỗi); `E3` sẽ cho biết lỗi đã lọt ra ngoài bao nhiêu; `E1` cho biết cùng loại lỗi có lặp lại giữa các ca không.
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

*(Đang thực hiện ở Nhiệm vụ 3 · Phút 40–65: vẽ luồng AS-IS / TO-BE, phân công Người–AI, điểm bàn giao, kiểm soát tin cậy và lộ trình 30–60–90 ngày)*

---

## 4. Khối A · Chẩn đoán và Can thiệp — *Phụ trách: Trần Thị Hà Anh & Hoàng Minh Diệp*

| Mã | Triệu chứng, vùng, workflow (`W#`) | Bằng chứng và nguyên nhân gốc | Framework và can thiệp (người phụ trách, dấu hiệu xong) | Chỉ số liên kết (`M#`) |
|---|---|---|---|---|
| `A1` | Trưởng ban sửa phần lớn bản nháp AI vì sai thông tin / tự suy diễn / sai giọng · vùng **Sẵn sàng + Workflow** · `W1`, `W3` | **Nguyên nhân:** AI được dùng không có đầu vào chuẩn (không có mẫu brief bắt buộc, hướng dẫn giọng văn, FAQ chuẩn); ChatGPT tự điền phần brief thiếu. **Bằng chứng:** `E2` đã quan sát (prompt tự do, không có tài liệu nguồn chung); `E1` chưa đo: so 10–15 bản nháp AI với bản duyệt, phân loại lỗi. | **Framework:** Mollick (thông tin sự kiện = Just Me; viết nháp = Delegated). **Can thiệp:** *(Hoàng Minh Diệp bổ sung)* | *(Phùng Thị Nhài bổ sung)* |
| `A2` | Lỗi lặp lại giữa các ca, có ca sai thông tin tới sinh viên; người soạn bỏ AI · vùng **Tin cậy** · `W1`, `W3` | **Nguyên nhân:** Trưởng ban là lớp kiểm duy nhất, ở cuối luồng; không có checklist tự kiểm, lỗi không quay lại người soạn/mẫu. **Bằng chứng:** `E2` đã quan sát (không có bước tự kiểm, không có nơi ghi lỗi); `E3` chưa đo: đếm ca phải đính chính trong đợt gần nhất; `E1` kiểm lỗi lặp. | **Framework:** Chuỗi kiểm soát tin cậy (thiếu lớp *trước* và *sau*). **Can thiệp:** *(Hoàng Minh Diệp bổ sung)* | *(Phùng Thị Nhài bổ sung)* |

---

## 5. Khối B · Đo lường và Quy tắc Quyết định — *Phụ trách: Phùng Thị Nhài*

### 5.1 Bảng chỉ số (tối thiểu 1 cấp sản phẩm + 1 cấp workflow)

| Mã | Cấp & định nghĩa | Công thức & đơn vị | Baseline | Target & ngưỡng | Dữ liệu đo | Owner & hành động nếu xấu |
|---|---|---|---|---|---|---|
| `M1` | *(Đang cập nhật)* | *(Đang cập nhật)* | *(Đang cập nhật)* | *(Đang cập nhật)* | *(Đang cập nhật)* | *(Đang cập nhật)* |

### 5.2 Mốc và quy tắc quyết định (Tiếp tục / Sửa / Dừng)

*(Đang thực hiện ở Nhiệm vụ 4 · Phút 65–100)*
