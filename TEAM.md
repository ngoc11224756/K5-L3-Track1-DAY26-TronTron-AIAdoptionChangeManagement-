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

- **Công việc đã làm:** Fork repo và thiết lập cấu trúc làm việc chung; phân công 4 vai trò và điều phối tiến độ nhóm theo mốc 120 phút; chủ trì khóa phạm vi (chọn 1 công cụ AI, 1 nhóm người dùng, 3 workflow `W1`–`W3`, triệu chứng, đơn vị quan sát và quy tắc loại trừ) và khởi tạo khung `report/dashboard-v2.md`; rà soát lại phần Phạm vi theo phản biện QA (`F4`, `Q3`) để nối khớp với Mục 5.1 và vai trò đối chứng của `W2`; cập nhật liên kết sản phẩm ở `README.md` và kiểm tra hồ sơ trước khi nộp.
- **Minh chứng:** `TEAM.md`, `README.md`, `report/dashboard-v2.md` (Mục 1.1–1.3), lịch sử commit trên nhánh `main` (`ecc7917`, `4d68851` và commit hoàn thiện hồ sơ).
- **Điều đã học:**
  - Khóa phạm vi hẹp ngay từ đầu (1 công cụ, 1 nhóm người dùng, 3 workflow có điểm bắt đầu/kết thúc riêng) quyết định chất lượng toàn bài; nếu để phạm vi quá rộng, các bước chẩn đoán và đo lường phía sau sẽ bị loãng và không thể đo lại.
  - Mô tả triệu chứng không chỉ dừng ở lời kể cảm tính ("sửa phần lớn") mà phải gắn với đơn vị quan sát, điều kiện kết thúc ca (như mốc 48 giờ với `W3`) và khớp chặt với định nghĩa chỉ số ở Khối B.
  - Phản biện chéo giữa các vai trò (Điều phối – QA – Workflow – Đo lường) giúp phát hiện sớm các điểm lệch giữa các phần (như vai trò đối chứng của `W2` hay bước duyệt ở `W3`) trước khi chốt quyết định.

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

- **Công việc đã làm:** Thiết kế Khối B gồm 5 chỉ số: `M1` cấp sản phẩm; `M2`–`M4` cấp workflow, trong đó `M2` là chỉ số rủi ro ưu tiên cao nhất và `M4` chặn trường hợp luồng mới chậm hơn viết tay; `M5` là đối chứng `W2`. Mỗi chỉ số có công thức, baseline (chưa đo, lấy từ `E#`), ngưỡng tạm, owner và hành động khi xấu. Viết quy tắc Tiếp tục/Sửa/Dừng cho mốc 30–60–90, thứ tự ưu tiên khi chỉ số trái chiều và điều kiện dừng ngay. Nối cột `M#` cho `A1`, `A2`. Soạn `report/decision-memo.md` khớp với dashboard.
- **Minh chứng:** `report/dashboard-v2.md` (Mục 5.1, 5.2, cột chỉ số ở Khối A), `report/decision-memo.md`
- **Điều đã học:**
  - Đếm số lần mở ChatGPT không nói lên được việc Ban đã đổi cách làm hay chưa. Vì vậy `M3` đo số ca đi đúng luồng mới, và `M1`, `M2` đo chất lượng đầu ra.
  - Khi các chỉ số trái chiều, phải quyết định trước chỉ số nào thắng. Mình đặt rủi ro sai thông tin tới sinh viên (`M2`) lên trên mức dùng. Nếu không đặt trước, rất dễ thấy "nhiều người dùng" rồi kết luận Tiếp tục.
  - Chưa có baseline thì không được bịa số. Có thể đặt ngưỡng tạm, nhưng phải ghi rõ khi nào chốt lại và lấy dữ liệu ở đâu. Cũng vì vậy mà quyết định hợp lý lúc này là "Sửa", chưa phải "Tiếp tục".
  - Thêm bước kiểm có thể làm luồng mới chậm hơn viết tay, và người dùng sẽ lại bỏ AI. Vì thế mình thêm `M4` và một workflow đối chứng (`M5`), để biết cải thiện đến từ can thiệp chứ không phải do mọi người quen tay hơn.
