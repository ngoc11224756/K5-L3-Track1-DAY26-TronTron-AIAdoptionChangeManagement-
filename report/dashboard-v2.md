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

*(Đang thực hiện ở Nhiệm vụ 3 · Phút 40–65: vẽ luồng AS-IS / TO-BE, phân công Người–AI, điểm bàn giao, kiểm soát tin cậy và lộ trình 30–60–90 ngày)*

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
