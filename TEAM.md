# TEAM — Danh sách thành viên nhóm

**Bắt buộc:** giữ tệp `TEAM.md` ở thư mục gốc của fork nộp bài. Liệt kê đầy đủ mọi thành viên, **bao gồm nhóm trưởng**. Thêm hoặc bớt dòng cho đúng số người thực tế; không để dòng điền mẫu trong bản nộp.

- **Tên nhóm:** TronTron
- **Nhóm trưởng:** Phạm Thị Hồng Ngọc (2A202603602)

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Phạm Thị Hồng Ngọc | 2A202603602 | Nhóm trưởng & Điều phối | Giữ phạm vi và tiến độ 120 phút; chốt tình huống, đơn vị quan sát; quản lý repo fork, tổng hợp `TEAM.md` và nộp bài trên LMS. |
| 2 | Trần Thị Hà Anh | 2A202603887 | Bằng chứng & QA | Quét 5 vùng, tách triệu chứng khỏi 1–2 nguyên nhân gốc; thu thập và kiểm chứng bằng chứng (ẩn danh, đánh dấu đã đo/chưa đo); rà rubric và phản biện. |
| 3 | Hoàng Minh Diệp | 2A202603764 | Workflow & Can thiệp | Dựng workflow AS-IS/TO-BE, phân công người–AI, điểm bàn giao và kiểm soát tin cậy; xây dựng lộ trình 30–60–90 ngày (Khối A trong `report/dashboard-v2.md`). |
| 4 | Phùng Thị Nhài | 2A202603725 | Đo lường & Quyết định | Thiết kế hệ chỉ số Khối B (cấp sản phẩm và cấp workflow, baseline/target, ngưỡng hành động Tiếp tục/Sửa/Dừng); soạn `report/decision-memo.md` khớp dashboard. |

## INDIVIDUAL — Đóng góp của từng thành viên

Thêm một mục cho mỗi người trong bảng, kể cả nhóm trưởng. Ghi việc thực tế đã làm, không chỉ chép lại phân công ban đầu. Không cần tạo tệp riêng cho từng người.

### PhamThiHongNgoc-2A202603602

- **Công việc đã làm:** Khởi tạo phân công nhóm, cập nhật `TEAM.md` và điều phối tiến độ nhóm. *(Sẽ bổ sung chi tiết sau khi hoàn thành sản phẩm)*
- **Minh chứng:** `TEAM.md`
- **Điều đã học:** *(Đang cập nhật)*

### TranThiHaAnh-2A202603887

- **Công việc đã làm:** Quét 5 vùng (Sẵn sàng, Workflow, Con người, Tin cậy, Đo lường), đánh dấu từng vùng là có tín hiệu hay chưa đủ dữ liệu. Thiết kế 4 phép kiểm bằng chứng `E1`–`E4` (phạm vi, mẫu số, trạng thái đã/chưa đo, hạn chế). Chốt 2 nguyên nhân gốc `A1`, `A2`, mỗi cái kèm giải thích khác và cách loại trừ. Chọn Mollick + Chuỗi kiểm soát tin cậy, ghi rõ vì sao chưa dùng ADKAR. Điền cột chẩn đoán của Khối A.
- **Minh chứng:** `report/dashboard-v2.md`, Mục 2 (2.1–2.4) và cột triệu chứng/bằng chứng của `A1`, `A2` trong Khối A.
- **Điều đã học:**
  - Lúc đầu mình định ghi "thành viên ngại dùng AI" là nguyên nhân. Khi xếp lại theo thứ tự thời gian thì việc bỏ AI xảy ra *sau* khi bản nháp bị sửa nhiều, nên nó là hệ quả. Nếu chọn sai chỗ này, nhóm sẽ đi tổ chức đào tạo trong khi vấn đề thật là AI không được đưa đủ thông tin.
  - Phần lớn nhận định ban đầu của nhóm chỉ dựa trên cảm nhận. Mình học cách ghi rõ cái gì đã quan sát, cái gì chưa đo, rồi thiết kế phép đo đủ nhỏ để làm được, thay vì điền một con số cho đẹp bảng.
  - Mỗi nguyên nhân nên đi kèm ít nhất một cách giải thích khác và cách kiểm để loại nó. Làm vậy giúp nhóm không biến một vài ca quen thuộc thành kết luận cho cả Ban.
  - Framework chỉ có ích khi nó làm thay đổi thiết kế. Mollick giúp nhóm chốt được rằng thông tin sự kiện phải do người giữ, còn ADKAR thì mình chưa dùng vì chưa có dữ liệu để chấm.

### HoangMinhDiep-2A202603764

- **Công việc đã làm:** Thiết kế đề xuất AS-IS/TO-BE cho W1–W3, phân công rõ việc Just Me/Delegated, kiểm soát trước–trong–sau, tuyến chuyển cấp và đường lui. Hoàn thiện lộ trình 30–60–90 ngày, phạm vi pilot W1 + W3, quy tắc SLA 24/12 giờ và điều kiện tiếp tục/sửa/dừng theo mã M1–M4. Cập nhật Khối A để nối can thiệp với nguyên nhân A1/A2.
- **Minh chứng:** `report/dashboard-v2.md` (Mục 3)
- **Điều đã học:**
  - Thiết kế can thiệp chỉ có ích khi chỉ ra thay đổi tại bước nào, ai làm và điều kiện hoàn thành; nếu không nối với nguyên nhân thì đó là việc bổ sung, không phải giải pháp.
  - Cách AI hỗ trợ phải tách khỏi người duyệt đầu ra cuối. Với nội dung liên quan sinh viên, việc AI tạo nháp không được thay người nhận quyết định, người xác minh hoặc quyền chuyển cấp.
  - Lộ trình cần quy định rõ dữ liệu, người phụ trách, điều kiện qua mốc và cách quay về thủ công; deadline nộp bài không phải deadline triển khai pilot.

### PhungThiNhai-2A202603725

- **Công việc đã làm:** *(Đang cập nhật)*
- **Minh chứng:** *(Đang cập nhật)*
- **Điều đã học:** *(Đang cập nhật)*
