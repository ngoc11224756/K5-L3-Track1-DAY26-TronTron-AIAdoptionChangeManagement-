# Rà rubric & phản biện · Nhóm TronTron

**Người rà:** Trần Thị Hà Anh (Bằng chứng & QA) · **Bản rà:** vòng 2, sau khi Diệp đẩy Mục 3 (vòng 1: khi mới xong Mục 1–2) · **Tệp đối chiếu:** `report/dashboard-v2.md`, `TEAM.md`, `RUBRIC.md`, `RULES.md`

> Tệp nội bộ để nhóm sửa bài. Trước khi nộp, nhóm trưởng quyết định giữ (làm minh chứng quy trình QA) hay xóa.

## 1. Chấm thử theo rubric

| Tiêu chí | Điểm tối đa | Mức hiện tại | Ước tính | Lý do / việc cần làm để lên "Đủ" | Người sửa |
|---|---:|---|---:|---|---|
| P1 · Khóa phạm vi | 8 | Đủ | 8 | Đủ công cụ, nhóm người dùng, 3 workflow có điểm bắt đầu/đầu ra. Rủi ro: `W2` không có triệu chứng, nguyên nhân hay chỉ số nào (xem phản biện `Q1`). | Ngọc |
| P2 · Mô tả triệu chứng | 7 | Đủ, có rủi ro | 7 | "Sửa lại phần lớn nội dung" chưa có định nghĩa đo được (`Q2`). | Ngọc + Nhài |
| C1 · Quét năm vùng | 5 | Đủ | 5 | Có cả 5 vùng và đánh dấu "Chưa đủ dữ liệu". | — |
| C2 · Nguyên nhân & bằng chứng | 12 | Một phần → Đủ | 6–12 | Bằng chứng duy nhất đã có là `E2` (định tính), lại chưa ghi theo mẫu. Người chấm có thể cho "Một phần" (`Q5`). | Hà Anh |
| C3 · Chọn framework | 8 | Đủ | 8 | Mục 3.3 đã dùng Just Me / Delegated và kiểm soát trước–trong–sau đúng như 2.4. | — |
| T1 · Can thiệp & workflow | 10 | Một phần → Đủ | 5–10 | Có AS-IS/TO-BE cả 3 workflow, ranh giới người–AI, owner. Thiếu liên kết tường minh từ bước TO-BE tới `A1`/`A2`; cột Can thiệp ở Khối A còn trống (`R1`, `R2`). | Diệp |
| T2 · Kiểm soát & bàn giao | 8 | Một phần → Đủ | 4–8 | Có xác minh, người nhận, đường lui, dừng khi lỗi nghiêm trọng. Thiếu hạn phản hồi cụ thể ("trong ca trực" chưa định nghĩa; BTC trả lời brief trong bao lâu; sinh viên chờ tối đa bao lâu) (`R4`). | Diệp |
| T3 · Lộ trình 30–60–90 | 7 | Đủ, có rủi ro | 3.5–7 | Đủ việc, người, điều kiện, hành động nếu không qua. Điều kiện qua mốc 60/90 mới trỏ tới "ngưỡng do Nhài thiết lập"; khi Khối B xong phải thay bằng mã `M#` cụ thể (`R6`). | Diệp + Nhài |
| D1 · Hai cấp chỉ số | 5 | Chưa có | 0 | Khối B trống; cột `M#` của `A1`, `A2` trống. | Nhài |
| D2 · Khả năng đo lại | 12 | Chưa có | 0 | Khối B trống. | Nhài |
| D3 · Luật quyết định | 8 | Chưa có | 0 | Mục 5.2 trống. | Nhài |
| M1 · Lập luận trong memo | 6 | Chưa có | 0 | Chưa có `report/decision-memo.md`. | Nhài |
| M2 · Việc tiếp theo | 4 | Chưa có | 0 | Như trên. | Nhài |
| **Tổng** | **100** | | **≈ 47–65** | Còn 35 điểm ở Khối B và memo chưa có; Mục 3 sửa `R1`–`R6` là lên gần tối đa. | |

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

## 2b. Phản biện Mục 3 (Diệp) — vòng 2

**Điểm mạnh:** TO-BE có đủ 3 workflow; 3.3 tách rõ Just Me / Delegated và cấm AI quyết định sự thật, người nhận việc, hạn chót; có tuyến chuyển cấp kèm nội dung bàn giao; có quy tắc khử định danh; lộ trình mỗi mốc đều có nhánh "nếu không qua"; ghi rõ chưa có số thì là "chưa đo". Phần này gần như đủ cho T1–T3.

| Mã | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| `R1` | Đầu Mục 3 | Câu "cần đối chiếu với A1/A2 sau khi Hà Anh hoàn tất chẩn đoán" đã lỗi thời; trong cả Mục 3 không có chỗ nào nhắc `A1`/`A2`. T1 chấm "bước thay đổi giải quyết nguyên nhân", người chấm phải tự nối. | Xóa câu đó, thay bằng một dòng nối: *Bước mẫu brief + nguồn đã xác nhận + `[CẦN XÁC NHẬN]` xử lý `A1`; checklist tự kiểm của người soạn + rà mẫu và nhật ký lỗi xử lý `A2`.* Có thể gắn nhãn `(A1)`, `(A2)` ngay trong ô TO-BE của `W1`, `W3`. |
| `R2` | Khối A · cột Can thiệp | Hai ô "Can thiệp" vẫn trống. Rubric C2/C3/T1/D1 đều chấm ở Khối A. | Gợi ý điền (Diệp sửa theo ý mình): **`A1`:** *Mẫu brief bắt buộc + FAQ/giọng văn đã duyệt làm đầu vào duy nhất cho ChatGPT; thiếu trường thì trả BTC. Owner: Diệp + Trưởng ban. Xong khi: mẫu brief, FAQ, hướng dẫn giọng văn được Trưởng ban duyệt và dùng ở 100% ca pilot.* **`A2`:** *Checklist tự kiểm trước khi gửi duyệt; nhật ký lỗi (loại a/b/c/d) do Trưởng ban ghi, mẫu/prompt cập nhật sau mỗi đợt sự kiện. Owner: Trưởng ban + Hà Anh (QA). Xong khi: mọi ca pilot có checklist và lỗi được ghi; có ít nhất 1 lần cập nhật mẫu từ nhật ký lỗi.* |
| `R3` | 3.3 · "Kiểm tra sau khi dùng" | `A2` nói lỗi **không quay lại người soạn và mẫu**. Mục 3.3 có ghi lỗi và cập nhật *tài liệu nguồn*, nhưng chưa có bước đưa lỗi về *mẫu prompt/hướng dẫn giọng văn* và báo lại người soạn. Thiếu bước này thì lỗi giọng văn (loại c) vẫn lặp. | Thêm một câu: *Sau mỗi đợt sự kiện, Trưởng ban + đầu mối QA tổng hợp nhật ký lỗi, cập nhật mẫu prompt/hướng dẫn giọng văn và gửi lại nhóm soạn.* Lộ trình 0–30 nên thêm việc soạn **hướng dẫn giọng văn + 2–3 bài mẫu** (hiện chỉ có mẫu brief, mẫu tóm tắt, FAQ). |
| `R4` | 3.3 · ca ngoại lệ; 3.2 · `W1`, `W3` | Thiếu hạn cụ thể: "xác nhận trong ca trực" (CLB sinh viên không có ca trực rõ); BTC phải trả lời brief thiếu trong bao lâu; quá hạn mà sắp tới giờ đăng thì sao; sinh viên hỏi inbox phải chờ tối đa bao lâu. | Đặt mốc dễ làm, ví dụ: *BTC bổ sung brief trong 24 giờ, quá hạn thì Trưởng ban quyết định lùi lịch đăng hoặc đăng bản không có chi tiết chưa xác nhận; inbox cần chuyển cấp thì gửi ngay câu "CLB đang xác nhận, sẽ phản hồi trong 24 giờ", người nhận xác nhận tiếp nhận trong 12 giờ.* Con số do nhóm chốt theo thực tế, nhưng phải có số. |
| `R5` | 3.2 · `W2` | `W2` có TO-BE đầy đủ nhưng không có nguyên nhân hay chỉ số nào (trùng `Q1`). Nếu chọn `W2` làm workflow đối chứng thì *không được* đổi luồng `W2` trong pilot, vì sẽ mất mốc so sánh. | Nhóm chốt `Q1` trước. Nếu `W2` là đối chứng: ghi "`W2` giữ nguyên trong pilot, chỉ áp quy tắc khử định danh" và chuyển TO-BE `W2` sang mốc 61–90. Nếu bỏ `W2`: xóa dòng. |
| `R6` | 3.4 · điều kiện qua mốc | Mốc 60 và 90 viết "ngưỡng do Nhài thiết lập", "target đã chốt", "phạm vi pilot nhỏ". Người chấm không đối chiếu được. | Khi Khối B có `M#`: thay bằng điều kiện cụ thể (ví dụ *`M2` không tăng so với baseline và không có ca sai thông tin nghiêm trọng*). Phạm vi pilot ghi rõ: *`W1` + `W3` của 1 đợt sự kiện*. Mốc 0–30 dẫn thẳng tới `E1`, `E3` khi nói lấy baseline. |
| `R7` | 3.1 + 3.2 | TO-BE thêm khá nhiều bước kiểm cho người soạn (đối chiếu từng dữ kiện, checklist, lưu dấu vết). Rủi ro: luồng mới **chậm hơn viết tay**, người soạn lại bỏ AI (đúng triệu chứng ban đầu). | Nhài nên có một chỉ số kiểm soát cho chuyện này (thời gian hoặc số vòng sửa/ca, hoặc tỷ lệ ca bỏ luồng mới). Diệp có thể ghi nhật ký dấu vết là một dòng trong bảng tính chung, không phải biểu mẫu riêng. |
| `R8` | 3.1 · dấu vết ca | "Mỗi ca lưu dấu vết…" chưa nói lưu ở đâu và ai giữ. Đây chính là nguồn dữ liệu cho Khối B. | Ghi: *1 bảng tính chung của Ban, Hà Anh giữ, chỉ chứa mã ca và loại lỗi, không chứa nội dung inbox.* Nhài dẫn cột "Dữ liệu đo" về bảng này. |
| `R9` | 3.2 · `W1` | Mẫu brief TO-BE có 6 trường (thêm tiêu đề, người xác nhận nguồn), còn `E1` và 1.2 dùng 4 trường. | Giữ 4 trường *dữ kiện* để đo baseline từ brief cũ; 2 trường còn lại là trường *quy trình*, chỉ bắt đầu từ pilot. Hà Anh sẽ ghi chú điều này ở `E1`. |

## 3. Yêu cầu cho phần còn lại (để đạt "Đủ")

### 3.1 Mục 3 · Diệp (T1, T2, T3 — 25 điểm)

Đã có phần lớn yêu cầu vòng 1. Còn lại: `R1`–`R6` ở mục 2b. Ưu tiên `R1`, `R2`, `R4` vì ảnh hưởng điểm trực tiếp.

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
- Thêm một chỉ số chặn rủi ro "luồng mới chậm hơn viết tay" (`R7`), và dẫn cột "Dữ liệu đo" về bảng dấu vết ca (`R8`).
- Sau khi có `M#`, báo Diệp để thay điều kiện qua mốc ở 3.4 (`R6`).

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
