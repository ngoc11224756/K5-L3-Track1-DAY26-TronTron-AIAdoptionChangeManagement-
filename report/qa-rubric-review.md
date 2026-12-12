# Rà rubric & phản biện · Nhóm TronTron

**Người rà:** Trần Thị Hà Anh (Bằng chứng & QA) · **Bản rà:** vòng 1, khi mới xong Mục 1–2 và hai dòng `A1`/`A2` · **Tệp đối chiếu:** `report/dashboard-v2.md`, `TEAM.md`, `RUBRIC.md`, `RULES.md`

> Tệp nội bộ để nhóm sửa bài. Trước khi nộp, nhóm trưởng quyết định giữ (làm minh chứng quy trình QA) hay xóa.

## 1. Chấm thử theo rubric

| Tiêu chí | Điểm tối đa | Mức hiện tại | Ước tính | Lý do / việc cần làm để lên "Đủ" | Người sửa |
|---|---:|---|---:|---|---|
| P1 · Khóa phạm vi | 8 | Đủ | 8 | Đủ công cụ, nhóm người dùng, 3 workflow có điểm bắt đầu/đầu ra. Rủi ro: `W2` không có triệu chứng, nguyên nhân hay chỉ số nào (xem phản biện `Q1`). | Ngọc |
| P2 · Mô tả triệu chứng | 7 | Đủ, có rủi ro | 7 | "Sửa lại phần lớn nội dung" chưa có định nghĩa đo được (`Q2`). | Ngọc + Nhài |
| C1 · Quét năm vùng | 5 | Đủ | 5 | Có cả 5 vùng và đánh dấu "Chưa đủ dữ liệu". | — |
| C2 · Nguyên nhân & bằng chứng | 12 | Một phần → Đủ | 6–12 | Bằng chứng duy nhất đã có là `E2` (định tính), lại chưa ghi theo mẫu. Người chấm có thể cho "Một phần" (`Q5`). | Hà Anh |
| C3 · Chọn framework | 8 | Đủ | 8 | Mollick và Chuỗi kiểm soát tin cậy đều chỉ ra thay đổi cụ thể trong TO-BE. Cần Mục 3 *thực sự* có các bước đó, nếu không sẽ bị hạ. | Diệp |
| T1 · Can thiệp & workflow | 10 | Chưa có | 0 | Mục 3 trống. | Diệp |
| T2 · Kiểm soát & bàn giao | 8 | Chưa có | 0 | Mục 3 trống. | Diệp |
| T3 · Lộ trình 30–60–90 | 7 | Chưa có | 0 | Mục 3 trống. | Diệp |
| D1 · Hai cấp chỉ số | 5 | Chưa có | 0 | Khối B trống; cột `M#` của `A1`, `A2` trống. | Nhài |
| D2 · Khả năng đo lại | 12 | Chưa có | 0 | Khối B trống. | Nhài |
| D3 · Luật quyết định | 8 | Chưa có | 0 | Mục 5.2 trống. | Nhài |
| M1 · Lập luận trong memo | 6 | Chưa có | 0 | Chưa có `report/decision-memo.md`. | Nhài |
| M2 · Việc tiếp theo | 4 | Chưa có | 0 | Như trên. | Nhài |
| **Tổng** | **100** | | **≈ 34–40** | Phần còn thiếu chiếm 60 điểm, nằm ở Mục 3, Khối B và memo. | |

**Hồ sơ nộp (không tính điểm nhưng bắt buộc):**
- [ ] `README.md` của fork vẫn là README đề bài, **chưa có link** tới `report/dashboard-v2.md` và `report/decision-memo.md` (SUBMISSION mục 2). — *Ngọc*
- [ ] `TEAM.md`: mục INDIVIDUAL của Ngọc, Diệp, Nhài còn "Đang cập nhật". — *từng người*
- [ ] Dòng "Cập nhật lần đầu" ở đầu dashboard chưa có ngày; khi xong nên đổi thành ngày cập nhật cuối. — *Ngọc*
- [ ] Memo phải có **ghi chú dùng AI** ở cuối (RULES: dùng vào việc gì, giữ/sửa gì, kiểm lại thế nào). Nhóm đã dùng AI để soạn nháp Mục 2, nên mục này bắt buộc. — *Nhài, Hà Anh cung cấp nội dung cho phần Mục 2*

## 2. Phản biện nội dung đã có

| Mã | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| `Q1` | 1.2 · `W2` | `W2` (tóm tắt biên bản họp) nằm trong phạm vi nhưng triệu chứng chỉ nói `W1`, `W3`, Khối A cũng không có dòng nào cho `W2`. Người chấm sẽ hỏi: `W2` vào phạm vi để làm gì? | **Chọn một:** (a) ghi rõ `W2` là *workflow đối chứng*, hiện không thấy triệu chứng và chỉ dùng để so sánh mức sửa; hoặc (b) chuyển `W2` sang "ngoài phạm vi vòng này". Nhóm nên chọn (a) nếu thực tế `W2` ổn, vì như vậy củng cố `A1`: notes họp là đầu vào đủ, nên AI ít sai. |
| `Q2` | 1.3 · triệu chứng | "Sửa lại phần lớn nội dung" chưa đo được. Nếu Khối B dùng một định nghĩa khác, triệu chứng và chỉ số sẽ lệch nhau. | Thống nhất một định nghĩa dùng chung cho 1.3, `E1` và chỉ số của Nhài, ví dụ: *ca "phải sửa lớn" = bản duyệt có ≥ 1 lỗi loại (a), (b) hoặc (c) theo phân loại `E1`*. Không cần đếm câu hay %. |
| `Q3` | 1.3 · đơn vị quan sát | "1 lượt hội thoại hỏi đáp hoàn chỉnh" (`W3`) chưa nói khi nào thì coi là hoàn chỉnh. | Thêm: *kết thúc khi đã gửi câu trả lời và sinh viên không hỏi lại về cùng thông tin trong 48 giờ, hoặc ca được chuyển cấp*. Mốc này cũng là điểm đo "phải đính chính" cho `E3`. |
| `Q4` | 1.2 · `W3` | `W3` không có bước Trưởng ban duyệt từng tin, nhưng triệu chứng lại nói "Trưởng ban phải sửa lại" cho cả `W1` và `W3`. | Viết lại cho `W3`: *lỗi ở `W3` được phát hiện khi Trưởng ban rà lại inbox hoặc khi sinh viên hỏi lại*. Câu này khớp với `A2` (lỗi đi thẳng tới sinh viên). |
| `Q5` | 2.2 · `E2` | `E2` là bằng chứng duy nhất được ghi "Đã quan sát", nhưng chưa có bản ghi nào để người chấm kiểm. Hai nguyên nhân đều dựa vào nó. | Trước khi nộp, ghi **1 ca `W1` + 1 ca `W3`** thành vài dòng tóm tắt đã ẩn danh ngay dưới bảng 2.2 (bước, công cụ, prompt đưa vào gì, chỗ bị sửa). Nếu không kịp, giữ "Đã quan sát" nhưng ghi rõ "chưa có bản ghi" để không bị coi là khẳng định quá mức. |
| `Q6` | 2.3 · `A1` vs `A2` | Hai nguyên nhân có phần chồng nhau: nếu `A1` được sửa (có đầu vào chuẩn) thì lỗi giảm, và `A2` có thể không còn quan trọng. | Giữ cả hai nhưng nói rõ ranh giới: `A1` giảm *số lỗi sinh ra*, `A2` đảm bảo *lỗi còn lại bị chặn trước khi tới sinh viên và không lặp lại*. Mỗi cái phải có chỉ số riêng (xem 3.2). |
| `Q7` | Toàn bài | Cả bài chưa có một con số đo nào. Điều này đúng quy định (không bịa số), nhưng quyết định cuối sẽ chỉ là **có điều kiện**. | Memo nên kết luận **"Sửa"** (pilot có điều kiện), không kết luận "Tiếp tục": chưa có baseline thì không thể nói AI đang tạo giá trị. Ghi rõ mốc đo lại. |

## 3. Yêu cầu cho phần còn lại (để đạt "Đủ")

### 3.1 Mục 3 · Diệp (T1, T2, T3 — 25 điểm)

- **AS-IS:** dùng đúng các bước ở 1.2, đánh dấu bước bị vướng (soạn nháp → duyệt).
- **TO-BE phải có các bước suy ra từ Mục 2.4**, nếu không C3 cũng bị hạ:
  - Điền mẫu brief 4 trường. Brief thiếu trường thì **trả về BTC**: ai trả, qua kênh nào, BTC phản hồi trong bao lâu, quá hạn thì làm gì.
  - Prompt chuẩn kèm hướng dẫn giọng văn và bài mẫu. AI đánh dấu `[CẦN XÁC NHẬN]` thay vì tự điền.
  - Người soạn tự kiểm theo checklist **trước** khi gửi Trưởng ban.
  - Nhật ký lỗi: Trưởng ban ghi loại lỗi (a/b/c/d), mẫu và prompt được cập nhật định kỳ (ai, bao lâu một lần).
- **Ranh giới người–AI:** mỗi bước gắn Just Me / Delegated, như ở 2.4.
- **T2 — đường lui khi AI sai hoặc không đủ căn cứ:** với `W3`, câu hỏi không có trong FAQ thì không hỏi ChatGPT mà chuyển cho ai, và sinh viên chờ tối đa bao lâu. Ghi cả trường hợp ChatGPT không dùng được (quay về mẫu cũ).
- **T3:** mỗi mốc 30/60/90 ghi đủ **việc phải xong + người phụ trách + điều kiện qua + làm gì nếu không qua**. Mốc 30 phải gồm việc đo baseline (`E1`, `E3`).

### 3.2 Khối B · Nhài (D1, D2, D3 — 25 điểm)

Gợi ý khung chỉ số. Mọi baseline đều để **"Chưa đo — lấy từ `E#`"**, không điền số:

| Gợi ý | Cấp | Nối với | Ý chính | Baseline lấy từ |
|---|---|---|---|---|
| `M1` | Sản phẩm | `A1` | Tỷ lệ bản nháp AI **không** có lỗi (a)(b)(c) khi tới Trưởng ban | `E1` |
| `M2` | Workflow | `A2` | Tỷ lệ ca `W1` + `W3` phải đính chính sau khi đăng/gửi | `E3` |
| `M3` | Workflow | `A1`, `A2` | Tỷ lệ ca trong phạm vi đi đúng luồng TO-BE (có mẫu brief + tự kiểm) — đo *adoption*, không phải số lần mở ChatGPT | Bắt đầu đo từ mốc 30 |
| `M4` (tùy chọn) | Workflow | `A2` | Số lỗi cùng loại lặp lại giữa hai kỳ đo, lấy từ nhật ký lỗi | Nhật ký lỗi |

- **D3 — quy tắc ưu tiên khi chỉ số trái chiều:** `M2` (sai thông tin tới sinh viên) **ưu tiên hơn** `M3` (mức dùng). Ví dụ: nhiều người dùng luồng mới nhưng ca đính chính tăng → **Sửa/Dừng**, không phải Tiếp tục. Ghi rõ một sự cố đủ để dừng ngay (ví dụ: sai thông tin sự kiện chính thức tới sinh viên do AI tự thêm).
- **Kỳ đo:** theo từng đợt sự kiện hoặc 2 tuần. Ghi cỡ mẫu tối thiểu trước khi được kết luận.

### 3.3 Memo · Nhài (M1, M2 — 10 điểm)

- Quyết định khớp với `Q7` và với ngưỡng trong 5.2.
- Bước tiếp theo: mỗi việc có **người, hạn, cách kiểm lại**. Có thể lấy luôn cột "Người làm & hạn" của bảng 2.2.
- Cuối memo có **ghi chú dùng AI**.

## 4. Kiểm tra liên kết cuối cùng (làm lại trước khi nộp)

- [ ] Lần được chuỗi: triệu chứng (1.3) → `E#` → `A#` → bước TO-BE → `M#` → ngưỡng 5.2 → quyết định trong memo, không đứt đoạn.
- [ ] Mỗi dòng `A#` có ít nhất 1 `M#`; có ≥ 1 chỉ số cấp sản phẩm và ≥ 1 cấp workflow.
- [ ] Không còn ô "Đang cập nhật" / "bổ sung" nào trong dashboard, memo, `TEAM.md`.
- [ ] Không có tên người, tên sinh viên, ảnh chụp inbox hay link nội bộ trong repo (fork là Public).
- [ ] Mã `W#`, `A#`, `E#`, `M#` và định nghĩa "phải sửa lớn" giống nhau ở mọi chỗ.
