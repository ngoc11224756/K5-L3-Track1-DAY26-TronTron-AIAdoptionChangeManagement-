# Rà rubric & phản biện · Nhóm TronTron

**Người rà:** Trần Thị Hà Anh (Bằng chứng & QA) · **Bản rà:** vòng 3 (cuối), sau khi đủ Mục 1–5, memo và `TEAM.md` · **Đối chiếu:** `RUBRIC.md`, `RULES.md`, `SUBMISSION.md` · Vòng 1–2 xem lịch sử commit của tệp này.

> Tệp nội bộ để nhóm sửa bài. Trước khi nộp, nhóm trưởng quyết định giữ (làm minh chứng quy trình QA) hay xóa. Nếu xóa, sửa trước mục `F5` để dashboard không còn nhắc tới mã `Q1`.

## 1. Chấm thử theo rubric

| Tiêu chí | Điểm | Mức | Ước tính | Căn cứ / chỗ còn hở |
|---|---:|---|---:|---|
| P1 · Khóa phạm vi | 8 | Đủ | 8 | 1 công cụ, 1 nhóm người dùng, 3 workflow rõ điểm bắt đầu/đầu ra/ngoài phạm vi. |
| P2 · Mô tả triệu chứng | 7 | Đủ, có rủi ro | 3.5–7 | Có ai, bước nào, đơn vị quan sát. Rủi ro: "sửa lại phần lớn" ở 1.3 chưa dẫn tới định nghĩa "ca phải sửa lớn" ở 5.1; `W3` không có bước Trưởng ban duyệt nhưng triệu chứng nói Trưởng ban sửa (`F4`). |
| C1 · Quét năm vùng | 5 | Đủ | 5 | Đủ 5 vùng, có đánh dấu "Chưa đủ dữ liệu". |
| C2 · Nguyên nhân & bằng chứng | 12 | Một phần | 6 | 2 nguyên nhân, có giải thích khác, tiêu chí xác nhận/bác bỏ. Đã chọn trung thực (`F6`): `E2` ghi "chưa có bản ghi", `A1`/`A2` là giả thuyết. Người chấm nhiều khả năng cho "Một phần"; muốn lên "Đủ" thì phải có dữ liệu thật từ `E1`/`E3`. |
| C3 · Chọn framework | 8 | Đủ | 8 | Mollick và chuỗi kiểm soát tin cậy đều hiện ra thành bước cụ thể trong TO-BE (3.2, 3.3). |
| T1 · Can thiệp & workflow | 10 | Đủ | 10 | AS-IS/TO-BE 3 workflow, gắn nhãn `(A1)`/`(A2)`, ranh giới người–AI, owner. Lệch nhỏ với `W2` đối chứng (`F3`). |
| T2 · Kiểm soát & bàn giao | 8 | Đủ | 8 | Đã có SLA 24 giờ / 12 giờ, người nhận, đường lui, dừng khi lỗi nghiêm trọng. |
| T3 · Lộ trình 30–60–90 | 7 | Một phần → Đủ | 3.5–7 | Đủ việc, người, nhánh "không qua". Điều kiện qua mốc 60/90 vẫn ghi "ngưỡng do Nhài thiết lập" thay vì mã `M#`; câu cuối Mục 3 nói "sẽ nối sau khi Nhài hoàn tất", trong khi Khối B đã xong (`F2`). |
| D1 · Hai cấp chỉ số | 5 | Đủ | 5 | `M1` sản phẩm; `M2`–`M5` workflow; `A1`, `A2` đều nối `M#`. |
| D2 · Khả năng đo lại | 12 | Đủ | 12 | Mỗi dòng có công thức, đơn vị, baseline "chưa đo" kèm nguồn `E#`, target, dữ liệu, owner, hành động. |
| D3 · Luật quyết định | 8 | Đủ | 8 | Có thứ tự ưu tiên khi trái chiều, kỳ đo, cỡ mẫu tối thiểu, điều kiện dừng ngay, bảng 3 nhánh cho 3 mốc. |
| M1 · Lập luận memo | 6 | Đủ, có rủi ro | 3–6 | Quyết định "Sửa" khớp 5.2. Memo nói `W2` giữ nguyên luồng, nhưng dashboard 3.2 lại đổi luồng `W2` (`F3`). |
| M2 · Việc tiếp theo | 4 | Đủ | 4 | 5 việc, mỗi việc có người, hạn, cách kiểm. |
| **Tổng** | **100** | | **≈ 82–94** | Sửa `F2`–`F5` (mỗi việc dưới 10 phút) thì gần như chắc ở mức trên. |

## 2. Phải sửa trước khi nộp

### Hồ sơ nộp: thiếu là không hợp lệ

| Mã | Việc | Người | Trạng thái |
|---|---|---|---|
| `F1a` | `README.md` của fork vẫn là README đề bài. Thêm link tới `report/dashboard-v2.md` và `report/decision-memo.md` ở đầu tệp (SUBMISSION mục 2). | Ngọc | ☑ |
| `F1b` | `TEAM.md`: "Điều đã học" của **Ngọc** và **Diệp** còn "Đang cập nhật". "Công việc đã làm" của Ngọc còn câu "Sẽ bổ sung chi tiết". Mục của Diệp còn ghi "chờ đối chiếu với bằng chứng chẩn đoán và ngưỡng đo", trong khi việc này đã làm xong (sửa `R1`, `R2`, `R4`). | Ngọc (☑), Diệp (☐) | Đang dở (chờ Diệp) |
| `F1c` | Dòng đầu dashboard "Cập nhật lần đầu: Khóa phạm vi (Nhiệm vụ 1)" → đổi thành ngày cập nhật cuối, ví dụ *Cập nhật cuối: 12/12/2026*. | Ngọc | ☑ |

### Nội dung: ảnh hưởng điểm

| Mã | Vị trí | Vấn đề | Cách sửa | Người |
|---|---|---|---|---|
| `F2` | 3.4 + câu in nghiêng cuối Mục 3 | Điều kiện qua mốc 60/90 chưa trỏ tới `M#`; câu "sẽ được nối với `M#` sau khi Nhài hoàn tất Khối B" đã lỗi thời. | Mốc 60: *đạt nhánh "Tiếp tục" ngày 60 ở bảng 5.2 (`M2` ≤ baseline, 0 ca nghiêm trọng, `M1` ≥ 60%, `M3` ≥ 70%, `M4` ≤ baseline)*. Mốc 90: *đạt nhánh "Tiếp tục" ngày 90 ở 5.2*. "Phạm vi pilot nhỏ" → *`W1` + `W3` của 1 đợt sự kiện*. Thay câu in nghiêng bằng: *Ngưỡng và quy tắc quyết định: xem 5.1–5.2.* | Diệp |
| `F3` | 3.2 · dòng `W2` | Nhóm đã chọn `W2` làm đối chứng (`M5`, memo), nhưng 3.2 vẫn thiết kế TO-BE mới cho `W2`. Đổi luồng `W2` trong pilot thì mất mốc so sánh, và memo không khớp dashboard. | Thêm vào đầu ô TO-BE `W2`: *Trong pilot (ngày 0–60) `W2` giữ nguyên luồng hiện tại để làm đối chứng (`M5`), chỉ áp quy tắc khử định danh. Luồng dưới đây chỉ áp dụng từ ngày 61–90 nếu quyết định duy trì.* | Diệp |
| `F4` | 1.3 · triệu chứng | (1) "phần lớn nội dung" chưa nối với định nghĩa đo; (2) `W3` không có Trưởng ban duyệt từng tin. | Thêm cuối câu triệu chứng: *"Phải sửa lớn" được định nghĩa ở 5.1. Với `W3`, lỗi được phát hiện khi Trưởng ban rà lại inbox hoặc khi sinh viên hỏi lại.* Thêm vào 1.2 một dòng: *`W2` là workflow đối chứng, giữ nguyên luồng trong pilot.* | Ngọc · **Đã sửa** (kèm `Q3` mốc 48 giờ kết thúc ca `W3`) |
| `F5` | 5.1 · `M5` | Ghi "theo `Q1`": mã này chỉ có trong tệp rà soát, xóa tệp rà soát thì người chấm không hiểu. | Đổi "(`W2` giữ nguyên luồng trong pilot, theo `Q1`)" thành "(`W2` giữ nguyên luồng trong pilot, xem 1.2)". | Nhài · **Đã sửa:** bỏ mã `Q1`, câu ở `M5` tự giải thích, không phụ thuộc tệp rà soát. |
| `F6` | 2.2 · `E2` | Hai nguyên nhân cùng dựa vào `E2` "đã quan sát" nhưng không có bản ghi. Đây là chỗ dễ mất 6 điểm nhất. | Thêm ngay dưới bảng 2.2 hai ghi chép ngắn đã ẩn danh, 3–4 dòng mỗi ca, theo **ca thật** nhóm đã thấy: *Ca `W1`: brief thiếu …; prompt đưa vào …; Trưởng ban sửa … (loại a/b/c).* *Ca `W3`: …* **Không được dựng ca giả.** Không nhớ đủ chi tiết thì đổi trạng thái `E2` thành "Đã quan sát, chưa có bản ghi" và giữ `A1`/`A2` ở mức giả thuyết có kế hoạch kiểm. | Hà Anh · **Đã sửa (cách 2):** `E2` = "Đã quan sát, chưa có bản ghi"; `A1`, `A2` ghi là giả thuyết, có tiêu chí xác nhận/bác bỏ (2.3); mốc ngày 30 thêm điều kiện `E1`/`E3` không bác bỏ; memo cập nhật theo. |

## 3. Trạng thái các điểm phản biện vòng 1–2

| Mã | Nội dung | Trạng thái |
|---|---|---|
| `Q1` | Vai trò `W2` | Đã chốt (đối chứng, `M5`). Đã cập nhật 1.2 (`F4`); còn lệch ở 3.2 → `F3` (Diệp) |
| `Q2` | Định nghĩa "phải sửa lớn" | Đã sửa (`F4` nối 1.3 sang 5.1) |
| `Q3` | Khi nào ca `W3` hoàn tất | Đã sửa (thêm mốc 48 giờ / chuyển cấp vào 1.3) |
| `Q4` | `W3` không có bước Trưởng ban duyệt | Đã sửa (`F4`) |
| `Q5` | `E2` chưa có bản ghi | Đã xử lý theo cách 2 (`F6`) |
| `Q6` | Ranh giới `A1` / `A2` | Đã xử lý: `A1` → `M1`, `A2` → `M2`, `M4` |
| `Q7` | Quyết định nên là "Sửa" | Đã xử lý (5.2, memo) |
| `R1`, `R2`, `R4` | Nối `A#`, ô Can thiệp, SLA | Đã sửa (Diệp) |
| `R3` | Vòng phản hồi lỗi về mẫu prompt | Đã sửa (3.3, lộ trình có hướng dẫn giọng văn + bài mẫu) |
| `R5` | `W2` trong pilot | Chưa sửa → `F3` |
| `R6` | Điều kiện qua mốc dùng `M#` | Chưa sửa → `F2` |
| `R7` | Luồng mới chậm hơn viết tay | Đã xử lý (`M4`) |
| `R8` | Nơi lưu dấu vết ca | Đã xử lý (5.1: bảng dấu vết ca, Hà Anh giữ) |
| `R9` | 4 vs 6 trường brief | Đã xử lý (ghi chú ở `E1`) |

## 4. Kiểm tra liên kết cuối (đã chạy ở vòng này)

- [x] Lần được chuỗi triệu chứng (1.3) → `E1`–`E4` → `A1`/`A2` → bước TO-BE gắn `(A1)`/`(A2)` → `M1`–`M5` → bảng 5.2 → quyết định "Sửa" trong memo.
- [x] Có chỉ số cấp sản phẩm (`M1`) và cấp workflow (`M2`–`M5`); mỗi `A#` nối ≥ 1 `M#`.
- [x] Không có số liệu nào được trình bày như đã đo; mọi baseline ghi "chưa đo" + nguồn.
- [x] Memo có ghi chú sử dụng AI (RULES).
- [x] Không có tên sinh viên, ảnh chụp inbox, link nội bộ trong repo.
- [ ] Không còn ô "Đang cập nhật" → Ngọc đã xong; còn Diệp ở `TEAM.md` (`F1b`).
- [ ] Mã `W2` và quyết định đối chứng nhất quán ở 1.2, 3.2, 5.1, memo → 1.2 đã xong (`F4`); còn 3.2 (`F3`, Diệp).
- [x] README có link tới dashboard và memo (`F1a`).
- [ ] Nhóm trưởng mở fork trên GitHub, bấm thử 2 link, rồi nộp **một** link fork lên LMS trước 23:59 (UTC+7).
