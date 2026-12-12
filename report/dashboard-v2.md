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

*(Đang thực hiện ở Nhiệm vụ 2 · Phút 12–40: quét 5 vùng Sẵn sàng / Workflow / Con người / Tin cậy / Đo lường, chọn 1–2 nguyên nhân gốc có bằng chứng và lý do chọn framework)*

---

## 3. Workflow AS-IS / TO-BE, Bàn giao & Lộ trình 30–60–90 — *Phụ trách: Hoàng Minh Diệp*

*Thiết kế dưới đây là đề xuất dựa trên triệu chứng đã ghi ở Mục 1; cần đối chiếu với bằng chứng và nguyên nhân A1/A2 sau khi Hà Anh hoàn tất chẩn đoán. Chưa có baseline hoặc ngưỡng pilot nên không xem đây là kết quả đã kiểm chứng.*

### 3.1 Nguyên tắc vận hành đề xuất

- Dùng AI để **tạo bản nháp**, không tự duyệt, đăng bài hoặc gửi trả lời. Người được phân công vẫn chịu trách nhiệm về nội dung cuối.
- Chỉ dùng brief, FAQ và tài liệu đã được chủ sở hữu nguồn xác nhận còn hiệu lực. Thông tin không có trong nguồn phải ghi `[CẦN XÁC NHẬN]`, không suy diễn.
- Không đưa dữ liệu cá nhân, nội dung inbox có thông tin nhận dạng, hay ghi chép họp nhạy cảm vào ChatGPT bản web. Chỉ xử lý nội dung đã được phép chia sẻ và khử định danh; nếu không thể khử định danh an toàn thì làm thủ công.
- Mỗi ca lưu dấu vết tối thiểu gồm mã ca, phiên bản nguồn, người kiểm tra, kết quả duyệt và loại sửa/lỗi; không lưu prompt hoặc bản ghi chứa dữ liệu nhạy cảm ngoài nơi được phép.

### 3.2 Luồng trước và sau

| Workflow | AS-IS · hiện trạng đã mô tả | TO-BE · đề xuất sau can thiệp |
|---|---|---|
| **W1 · Soạn bài truyền thông sự kiện** | BTC gửi brief → một số CTV đưa brief vào ChatGPT → tự sửa → Trưởng ban sửa/duyệt → lên lịch đăng. Brief, giọng văn và các chi tiết bắt buộc chưa được mô tả là có checklist thống nhất. | BTC gửi brief theo mẫu có tiêu đề, thời gian, địa điểm, đối tượng, link và người xác nhận nguồn → CTV kiểm tra đủ trường, chỉ dùng thông tin được phép → ChatGPT tạo **nháp** theo mẫu/giọng văn đã duyệt và không thêm dữ kiện ngoài brief → CTV đối chiếu từng dữ kiện với brief, đánh dấu chỗ thiếu → Trưởng ban duyệt bản cuối → mới lên lịch đăng. Thiếu hoặc mâu thuẫn dữ kiện: trả BTC xác nhận; không để AI tự điền. |
| **W2 · Tóm tắt biên bản họp tuần** | Thư ký đưa notes thô vào ChatGPT → rà ý chính và đầu việc → gửi nhóm chat chung. Chưa nêu bước kiểm tra nội dung nhạy cảm hoặc xác nhận người nhận việc/hạn chót. | Thư ký lọc nội dung nhạy cảm và chỉ dùng notes được phép xử lý → ChatGPT tạo nháp theo cấu trúc *quyết định / đầu việc / người phụ trách / hạn / điểm chưa rõ* → thư ký đối chiếu từng mục với notes, để trống và hỏi lại khi notes không xác định rõ → người chủ trì họp xác nhận các quyết định/đầu việc chưa rõ → thư ký gửi bản đã duyệt lên kênh nhóm. Không tự gán người hoặc hạn chót. |
| **W3 · Trả lời inbox/comment hỏi đáp sự kiện** | CTV đọc câu hỏi → tra thông tin sự kiện → đôi khi nhờ ChatGPT gợi ý → tự sửa và gửi. Ca khó/nhạy cảm được chuyển cấp theo phạm vi đã nêu. | CTV phân loại câu hỏi thường gặp và tra FAQ/nguồn sự kiện đã xác nhận → với câu hỏi thông thường, ChatGPT chỉ soạn **gợi ý nháp** từ nội dung nguồn đã khử định danh → CTV xác minh câu trả lời, giọng văn và thông tin hiện hành → CTV gửi phản hồi. Thiếu nguồn, thông tin mâu thuẫn/lỗi thời, hoặc có khiếu nại, tài trợ, vấn đề liên quan khoa/trường: không dùng nháp AI để trả lời; chuyển Trưởng ban/Chủ nhiệm CLB, kèm câu hỏi đã khử định danh, nguồn đã tra và điều cần xác nhận. |

### 3.3 Phân công người–AI, bàn giao và đường lui

| Bước | Phân công | Bàn giao / điều kiện xử lý |
|---|---|---|
| Chuẩn bị đầu vào (W1–W3) | **Just Me:** CTV/thư ký kiểm tra quyền dùng, tính đầy đủ và phiên bản nguồn; chủ sở hữu nguồn (BTC/Chủ nhiệm CLB) xác nhận dữ kiện. | Đầu vào thiếu, nhạy cảm hoặc chưa được phép chia sẻ: dừng dùng AI; hỏi chủ sở hữu nguồn hoặc xử lý thủ công. |
| Tạo nội dung nháp (W1–W3) | **Delegated:** ChatGPT tạo nháp theo mẫu và nguồn được cung cấp; không quyết định sự thật, người nhận việc, hạn chót, mức độ nhạy cảm hay việc có được gửi/đăng. | Đầu ra không có căn cứ, bỏ sót trường bắt buộc hoặc tự thêm thông tin: CTV loại phần đó, quay về nguồn; nếu không xác minh được thì giữ ca ở trạng thái chờ. |
| Kiểm tra và duyệt | **Just Me:** CTV/thư ký kiểm tra; Trưởng ban duyệt bài W1. Thư ký/người chủ trì họp xác nhận W2. CTV chịu trách nhiệm phản hồi W3 theo FAQ đã duyệt; Trưởng ban/Chủ nhiệm quyết định ca ngoại lệ. | Chỉ bản đã được người có trách nhiệm duyệt mới được đăng/gửi. Với W2, mục chưa rõ được ghi cần xác nhận, không biến thành quyết định. |
| Ca ngoại lệ / chuyển cấp | Người phát hiện ca dừng gửi nháp và chuyển người nhận được chỉ định. | Gửi mã ca, loại vấn đề, thông tin đã khử định danh, nguồn đã tra và quyết định cần có. Người nhận xác nhận tiếp nhận trong ca trực; nếu chưa xác nhận trước khi hết ca, báo Trưởng ban/Chủ nhiệm. Trong lúc chờ, giữ phản hồi/bài ở trạng thái chờ, không tự gửi. Ca liên quan khiếu nại, tài trợ hoặc khoa/trường chuyển Trưởng ban/Chủ nhiệm ngay từ đầu. |
| Kiểm tra sau khi dùng | Trưởng ban/đầu mối QA rà mẫu đầu ra và lỗi/đính chính; chủ sở hữu nguồn cập nhật tài liệu sai hoặc lỗi thời. | Ghi loại lỗi và bước phát hiện; nếu phát hiện sai thông tin đã gửi/đăng, dừng dùng mẫu/nguồn liên quan, báo Trưởng ban để quyết định đính chính và chuyển các ca tương tự sang xử lý thủ công đến khi nguồn được sửa. |

**Kiểm soát theo thời điểm**

- **Trước khi AI xử lý — owner: CTV/thư ký; chủ nguồn chịu trách nhiệm phiên bản tài liệu.** Kiểm tra quyền sử dụng, khử định danh, đủ trường và nguồn hiện hành. Không đạt thì chặn đầu vào.
- **Khi có đầu ra — owner: người soạn; người duyệt chịu trách nhiệm phê duyệt.** Đối chiếu dữ kiện với nguồn, checklist trường bắt buộc, giọng văn và nội dung không có căn cứ. Không đạt thì sửa từ nguồn hoặc chuyển người; không gửi/đăng.
- **Sau khi dùng — owner: Trưởng ban/đầu mối QA.** Rà mẫu ca và theo dõi lỗi, sửa lại, bỏ qua AI, đính chính và ca chuyển cấp. Khi có lỗi nghiêm trọng hoặc lặp lại, tạm dừng bước AI liên quan và dùng quy trình thủ công cho đến khi xác định nguyên nhân, cập nhật kiểm soát và được Trưởng ban cho phép thử lại.

### 3.4 Lộ trình 30–60–90 ngày

| Mốc | Việc phải xong và phụ trách | Dữ liệu / điều kiện qua mốc | Nếu không qua |
|---|---|---|---|
| **Ngày 0–30 · Chuẩn bị và pilot nhỏ** | **Diệp** cùng Trưởng ban chuẩn hóa mẫu brief W1, mẫu tóm tắt W2, FAQ W3, checklist kiểm tra và tuyến chuyển cấp; chủ sở hữu nguồn xác nhận tài liệu; **Hà Anh** hỗ trợ rà mẫu ca và ghi lỗi. Chọn phạm vi pilot nhỏ, có người duyệt và phương án thủ công. | Ghi baseline trước khi đổi theo định nghĩa ca ở Mục 1; lấy mẫu các ca đủ điều kiện, ghi nguồn, lần sửa, lỗi và thời gian nếu đo được. Chỉ bắt đầu pilot khi có nguồn hợp lệ, quy tắc dữ liệu, người duyệt/người nhận ca và baseline. Baseline/target số do Nhài chốt sau khi rà dữ liệu; không mặc định là 0. | Chưa đủ quyền, nguồn, người chịu trách nhiệm hoặc cách đo: chưa đưa AI vào ca thật; tiếp tục quy trình thủ công và khắc phục điều kiện nền. |
| **Ngày 31–60 · Kiểm tra trong công việc** | **Trưởng ban** vận hành pilot; **Diệp** theo dõi điểm nghẽn và cập nhật workflow/checklist; CTV dùng luồng mới; **Hà Anh** rà mẫu và phân loại lỗi. | So sánh ca pilot với baseline trên cùng định nghĩa; xem chất lượng sau kiểm tra, mức sửa/làm lại, ca bỏ AI, bàn giao và phản hồi người dùng. Qua mốc khi các ngưỡng chất lượng/rủi ro và workflow do Nhài thiết lập được đáp ứng, không có lỗi nghiêm trọng chưa xử lý, và người nhận ca hoạt động được. | Nếu lỗi tăng, thiếu căn cứ hoặc luồng mới bị bỏ qua: thu hẹp/đóng băng workflow liên quan, quay về thủ công, tìm nguyên nhân và thử lại sau khi sửa. Dừng ngay nếu có lộ dữ liệu hoặc thông tin sai nghiêm trọng được gửi/đăng. |
| **Ngày 61–90 · Quyết định duy trì hay mở rộng** | **Trưởng ban/Chủ nhiệm CLB** quyết định; **Diệp** bàn giao quy trình và owner vận hành; Nhài cung cấp bảng đo, Hà Anh tổng hợp QA. | Đối chiếu kết quả nghiệp vụ và chỉ số sản phẩm/workflow với target đã chốt; xác nhận có người duy trì nguồn, QA, xử lý lỗi và chuyển cấp. Chỉ đề xuất mở rộng khi ngưỡng đạt qua kỳ đo đã định, không còn rủi ro chưa kiểm soát và nguồn lực vận hành được giao rõ. | Nếu chưa đạt hoặc dữ liệu chưa đủ: giữ pilot giới hạn và đo/sửa thêm, không tuyên bố thành công hay mở rộng. Nếu rủi ro không thể kiểm soát: dừng bước AI tương ứng, duy trì quy trình thủ công. |

*Các ngưỡng định lượng, kỳ đo và tiêu chí Tiếp tục/Sửa/Dừng sẽ được nối với mã `M#` sau khi Nhài hoàn tất Khối B. Chưa có số liệu thì trạng thái là “chưa đo”, không phải đạt.*

---

## 4. Khối A · Chẩn đoán và Can thiệp — *Phụ trách: Trần Thị Hà Anh & Hoàng Minh Diệp*

| Mã | Triệu chứng, vùng, workflow (`W#`) | Bằng chứng và nguyên nhân gốc | Framework và can thiệp (người phụ trách, dấu hiệu xong) | Chỉ số liên kết (`M#`) |
|---|---|---|---|---|
| `A1` | *(Đang cập nhật)* | *(Đang cập nhật)* | *(Đang cập nhật)* | *(Đang cập nhật)* |

---

## 5. Khối B · Đo lường và Quy tắc Quyết định — *Phụ trách: Phùng Thị Nhài*

### 5.1 Bảng chỉ số (tối thiểu 1 cấp sản phẩm + 1 cấp workflow)

| Mã | Cấp & định nghĩa | Công thức & đơn vị | Baseline | Target & ngưỡng | Dữ liệu đo | Owner & hành động nếu xấu |
|---|---|---|---|---|---|---|
| `M1` | *(Đang cập nhật)* | *(Đang cập nhật)* | *(Đang cập nhật)* | *(Đang cập nhật)* | *(Đang cập nhật)* | *(Đang cập nhật)* |

### 5.2 Mốc và quy tắc quyết định (Tiếp tục / Sửa / Dừng)

*(Đang thực hiện ở Nhiệm vụ 4 · Phút 65–100)*
