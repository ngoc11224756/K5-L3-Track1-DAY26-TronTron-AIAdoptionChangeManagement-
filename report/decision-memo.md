# Memo quyết định · Nhóm TronTron

**Gửi:** Trưởng ban Truyền thông, Ban Chủ nhiệm CLB · **Người soạn:** Phùng Thị Nhài · **Ngày:** 12/12/2026 · **Đối chiếu:** `report/dashboard-v2.md`

## Quyết định: **Sửa** — chưa mở rộng; dựng lại đầu vào và lớp kiểm, đo baseline, rồi pilot có điều kiện

Ban Truyền thông đã có ChatGPT và một số bạn đã dùng, nhưng cách làm chưa đổi. Trưởng ban vẫn phải sửa phần lớn bản nháp AI ở `W1` (soạn bài sự kiện) và `W3` (trả lời inbox), nên nhiều bạn quay lại viết tay. Nhóm chưa có số đo nào, nên không thể kết luận "Tiếp tục". Cũng chưa có bằng chứng nào cho thấy công cụ là vấn đề, nên không chọn "Dừng".

## Nguyên nhân và bằng chứng

| Mã | Nguyên nhân gốc | Bằng chứng hiện có | Trạng thái |
|---|---|---|---|
| `A1` | ChatGPT được dùng mà không có đầu vào chuẩn (mẫu brief, FAQ, hướng dẫn giọng văn). Brief thiếu trường thì AI tự điền. | `E2`: quan sát luồng làm việc, thấy prompt tự do, không có tài liệu nguồn chung | **Giả thuyết.** Đã quan sát, chưa có bản ghi; kiểm bằng `E1`, `E3` trước 26/12/2026 |
| `A2` | Trưởng ban là lớp kiểm duy nhất, ở cuối luồng. Lỗi không quay lại người soạn hay vào mẫu, nên lặp lại. `W3` không có bước duyệt nên lỗi đi thẳng tới sinh viên. | `E2`: không có bước tự kiểm, không có nơi ghi lỗi | **Giả thuyết.** Đã quan sát, chưa có bản ghi; kiểm bằng `E1`, `E3` trước 26/12/2026 |

Hai phép đo định lượng còn thiếu: `E1` (so bản nháp AI với bản duyệt, phân loại lỗi) và `E3` (đếm ca phải đính chính). Nhóm chưa có con số nào và **không dùng số ước lượng thay cho số đo**. `E2` là quan sát trực tiếp nhưng không được ghi lại lúc xảy ra, nên `A1`, `A2` mới là **giả thuyết có căn cứ định tính**. Tiêu chí xác nhận/bác bỏ ghi ở Mục 2.3 dashboard. Nếu `E1`, `E3` bác bỏ một nguyên nhân, nhóm chẩn đoán lại trước khi pilot.

Khung phân tích: **Mollick** để tách việc người giữ (dữ kiện sự kiện) với việc giao AI (viết nháp), và **chuỗi kiểm soát tin cậy** để thêm lớp kiểm trước và sau khi AI tạo đầu ra. ADKAR chưa dùng vì chưa có dữ liệu để chấm.

## Can thiệp chính (chi tiết ở Mục 3 dashboard)

1. **Cho `A1`:** BTC gửi brief theo mẫu bắt buộc. ChatGPT chỉ nhận brief, FAQ và hướng dẫn giọng văn đã duyệt. Thông tin không có trong nguồn thì AI ghi `[CẦN XÁC NHẬN]`, không tự điền.
2. **Cho `A2`:** người soạn tự kiểm theo checklist trước khi gửi duyệt. Câu hỏi `W3` ngoài FAQ thì chuyển Trưởng ban, không dùng nháp AI. Lỗi được ghi vào nhật ký, và sau mỗi đợt sự kiện mẫu/prompt được cập nhật.
3. `W2` (biên bản họp) giữ nguyên luồng trong pilot để làm đối chứng (`M5`).

## Chỉ số và điều kiện đổi quyết định

| Chỉ số | Ý nghĩa | Ngưỡng tạm (chốt lại ở ngày 30) |
|---|---|---|
| `M1` · sản phẩm | % nháp AI không phải sửa lớn | Ngày 60 ≥ 60%; ngày 90 ≥ 70% trong 2 kỳ |
| `M2` · workflow, **ưu tiên cao nhất** | % ca phải đính chính; số ca sai nghiêm trọng | ≤ baseline; 0 ca nghiêm trọng do AI tự thêm |
| `M3` · workflow | % ca đi đúng luồng mới | Ngày 60 ≥ 70%; ngày 90 ≥ 80% |
| `M4` · workflow | Số vòng sửa mỗi ca `W1` | ≤ baseline |

- **Chuyển sang Tiếp tục** khi đạt các ngưỡng ngày 90 trong 2 kỳ liên tiếp và có người vận hành.
- **Chuyển sang Dừng** khi:
  - có 2 ca sai nghiêm trọng trong 1 kỳ, hoặc lộ dữ liệu cá nhân, hoặc
  - `M2` cao hơn baseline 2 kỳ liên tiếp, hoặc
  - `M1` không cao hơn baseline dù mọi người đã làm đúng luồng mới.
- **Khi chỉ số trái chiều,** `M2` luôn được ưu tiên hơn mức dùng (`M3`).

## Việc tiếp theo

| Việc | Người làm | Hạn | Cách kiểm lại |
|---|---|---|---|
| Đo `E1` (10–15 ca `W1`) và `E3` (đợt sự kiện gần nhất), ghi vào bảng dấu vết ca | Trần Thị Hà Anh (+ Trưởng ban cấp quyền xem Fanpage) | 26/12/2026 | Bảng có ≥ 10 ca, có baseline `M1`, `M2`, `M4` |
| Soạn mẫu brief, FAQ `W3`, hướng dẫn giọng văn + 2–3 bài mẫu, checklist tự kiểm | Hoàng Minh Diệp + Trưởng ban | 26/12/2026 | Trưởng ban duyệt cả 4 tài liệu |
| Chốt lại target `M1`–`M4` theo baseline thật; cập nhật Khối B và điều kiện qua mốc ở Mục 3.4 | Phùng Thị Nhài | 11/01/2027 (mốc ngày 30) | Không còn ngưỡng "tạm"; mỗi mốc trỏ tới mã `M#` |
| Quyết định bắt đầu pilot `W1` + `W3` của 1 đợt sự kiện theo điều kiện ngày 30 | Phạm Thị Hồng Ngọc điều phối, Trưởng ban quyết | 11/01/2027 | Biên bản họp ghi quyết định và lý do |
| Rà chỉ số giữa pilot, quyết định Tiếp tục/Sửa/Dừng theo bảng 5.2 | Nhài (số liệu), Trưởng ban (quyết định) | 10/02/2027 (ngày 60) | Memo kỳ 2 nêu giá trị `M1`–`M5` và nhánh đã chọn |

## Ghi chú sử dụng AI

Nhóm dùng Claude (Claude Code) để soạn nháp các phần sau:
- chẩn đoán năm vùng (Mục 2),
- bản rà rubric,
- Khối B,
- memo này.

Người phụ trách từng phần đã đọc lại, đối chiếu với tình huống thật của CLB và sửa những chỗ không đúng. AI không được dùng để tạo số liệu, phỏng vấn hay kết quả đo: mọi chỉ số đều đang ghi "chưa đo", và các ngưỡng đều là ngưỡng tạm do nhóm đặt.
