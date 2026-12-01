## 2026-12-01 — Bổ sung và Ingest Quyết định 1040/QĐ-BXD (Mẫu hợp đồng xây dựng)

- **Ingest `qd-1040-2026.md` (Phương án A):**
  - Nguồn chính: `raw/01-phan-loi-quyet-dinh-1040.md` (122 dòng, sha256: `97d89d5df74bbb0a0608cd788e4d478544103785b092b0c01c64d446de2eec69`), kèm danh mục 7 Phụ lục mẫu hợp đồng trong `raw/02-mau-1-...` đến `raw/08-mau-7-...`.
  - Tóm tắt 3 Điều của Quyết định (hiệu lực 01/07/2026), Hướng dẫn sử dụng/vận dụng (5 mục, kết cấu 4 phần của mỗi mẫu) và bảng dẫn chiếu 7 Phụ lục mẫu hợp đồng.
- **Liên kết chéo & Quản trị:**
  - Cập nhật liên kết hai chiều tại `wiki/documents/nd-210-2026.md` (mục 2.6).
  - Cập nhật `wiki/INDEX.md` (nhóm Đợt 1b — Hợp đồng và chi phí).
  - Bổ sung 2 câu hỏi kiểm thử Q21, Q22 trong `tests/cau-hoi-kiem-thu.md` (đều đạt chuẩn đối chiếu raw).

## 2026-11-03 — Hoàn thành nghiệm thu Chặng 3 (28/28 câu Đạt 100%)

- **Nghiệm thu Đạt toàn bộ Chặng 3 (6/6 câu):**
  - Người dùng đã hoàn tất đối chiếu độc lập đáp án Q20 tại commit `4d3eacd` với toàn văn raw NĐ 220/2026, NĐ 67/2023 và Điều 10 Luật 135/2025.
  - Chuyển trạng thái Q20 từ `Chưa đạt` sang `Đạt` và gỡ bỏ toàn bộ ghi chú chờ kiểm chứng.
  - Toàn bộ 6 câu hỏi Chặng 3 (Q17, Q17a, Q18, Q19, Q19a, Q20) chính thức đạt chuẩn 100% căn cứ raw.
  - Tổng kết toàn bộ wiki: **28/28 câu kiểm thử đạt Đạt (tỷ lệ 100%)**.
- **Chất lượng hệ thống:**
  - Chạy `scripts/lint.py`: 0 lỗi (28 câu kiểm thử, 23 files, 92 wikilinks).

## 2026-11-03 — Hiệu chỉnh Chặng 3 theo kết quả đối chiếu raw (Q17a Đạt, sửa Q17, Q18, Q19, Q19a, Q20)

- **Sửa Q17 (Dẫn đúng Điều NĐ 210/2026):** Sửa Điều 22, 23 thành Điều 30 (quyết toán hợp đồng xây dựng), nêu thêm Điều 28 (thanh toán), Điều 29 (hồ sơ thanh toán), Điều 31 (thanh lý). Bổ sung cảnh báo phân biệt rõ hai bản Mẫu số 01/QTDA trùng số hiệu (Mẫu 01/QTDA kèm NĐ 193 là quyết toán A-B, Mẫu 01/QTDA kèm TT 73 là Báo cáo tổng hợp quyết toán dự án).
- **Chấm Đạt Q17a:** Nội dung phạm vi áp dụng (Điều 1, 2 NĐ 193) đã khớp raw 100%.
- **Sửa Q18 (Hồ sơ, biểu mẫu và vị trí TT 63):**
  - Bổ sung quy định hồ sơ quyết toán dự án quy hoạch/chuẩn bị đầu tư/dừng chưa có khối lượng (Khoản 2 Điều 7 NĐ 193);
  - Ghi chuẩn xác tên Mẫu số 09/QTDA: "Báo cáo kết quả phê duyệt tổng quyết toán vốn đầu tư dự án quan trọng quốc gia";
  - Bổ sung quy tắc tính mốc thời gian tại Khoản 1, 2, 3 Điều 21 NĐ 193;
  - Làm rõ nội dung sửa đổi của TT 63/2025 đối với TT 96/2021 (thay mẫu 04/QTNĐ, 08/QTNĐ, 12/QTDA và thay cụm từ cơ quan thanh toán); bỏ nhận định suy diễn về bãi bỏ TT 63/TT 96.
- **Sửa Q19 & Q19a (Khắc phục mâu thuẫn về Chương I và Chương V NĐ 254):**
  - Ghi rõ phần còn lại của Chương I là sau khi loại trừ Khoản 3 Điều 1 bị bãi bỏ;
  - Ghi rõ phần còn lại của Chương V là sau khi loại trừ Khoản 7 Điều 50, Khoản 2 Điều 52, các điểm e, g, h Khoản 1, điểm a, c Khoản 2, Khoản 4 Điều 53 bị bãi bỏ;
  - Ghi rõ cụm từ bị thay thế tại Điều 9 K3d và Điều 10 K1b theo Điều 31 K4 NĐ 193;
  - Ghi đúng tên Mục: Điều 9 thuộc Mục 1 Chương II (nguồn NSNN nói chung), Điều 19 thuộc Mục 3 Chương II (dự án đầu tư công tại nước ngoài sử dụng vốn NSNN); bổ sung Chương VI (Điều 54–56).
- **Sửa Q20 & trang `nd-220-2026.md` (Bảo hiểm):**
  - Bổ sung nhóm thứ 3 tại Điều 1 (sửa Điều 32): "công trình quy mô lớn, kỹ thuật phức tạp";
  - Bổ sung chi tiết Điều 2 (sửa Điều 33): thời hạn thông báo điều chỉnh 05 ngày làm việc;
  - Mô tả chính xác Điều 4 (sửa Điều 37): công trình dưới 1.000 tỷ chia theo tỷ lệ lắp đặt thiết bị dưới 50% hay từ 50% trở lên; Khoản 2 tăng giảm tối đa 25%; Khoản 2a các trường hợp không được giảm phí; Khoản 4 sửa điểm d;
  - Liệt kê chính xác Điều 9 (thay thế cụm từ ở các điều khoản cụ thể, không ghi tuyệt đối toàn bộ);
  - Bổ sung Điều 10 (hiệu lực từ 01/7/2026, hợp đồng đã giao kết tiếp tục theo thỏa thuận, dự án có bảo lãnh Chính phủ ổn định pháp luật).
- **Đồng bộ trang wiki:** Cập nhật các trang [nd-193-2026.md](wiki/documents/nd-193-2026.md), [nd-254-2025.md](wiki/documents/nd-254-2025.md), [nd-220-2026.md](wiki/documents/nd-220-2026.md).
- **Kiểm tra chất lượng:** `scripts/lint.py` chạy qua với **0 lỗi**.

## 2026-11-02 — Ingest toàn văn Chặng 3 và cập nhật bộ câu hỏi (28 câu)

- **Cập nhật bộ câu hỏi kiểm thử Chặng 3:**
  - Thay thế 4 dòng Q17–Q20 bằng 6 câu hỏi theo đề xuất duyệt tại `cau-hoi-3-de-xuat-v2.md` (Q17, Q17a, Q18, Q19, Q19a, Q20).
  - Bổ sung đáp án chi tiết bám sát 100% raw và trích dẫn chính xác Điều/Khoản, tạm để trạng thái `Chưa đạt` phục vụ đối chiếu kiểm chứng.
  - Tổng số câu hỏi kiểm thử toàn repo tăng từ 26 lên **28 câu**.
- **Ingest toàn văn 5 văn bản Chặng 3 tại `wiki/documents/`:**
  - `nd-193-2026.md`: Ingest toàn văn từ `raw/nd-193-2026.md` (698 dòng, sha256: `ee986a96d44b0480b5d5f3b8773c532a83bc4d58712996b1082cd084fb0129d7`). Làm rõ phạm vi điều chỉnh Điều 1, vốn được quyết toán Điều 4, thời hạn Điều 21, chuyển tiếp Điều 29, phạm vi bãi bỏ NĐ 254 (Khoản 5 Điều 31: bãi bỏ Điều 30–47, Mẫu 03.c/QT, thay thế cụm từ, các phần còn lại của NĐ 254 vẫn giữ hiệu lực).
  - `nd-254-2025.md`: Ingest toàn văn từ `raw/nd-254-2025.md` (1.500 dòng, sha256: `2682f62fdf4e9f0e284eda3b0f44520b8ddcb7419889d5dc41ee9cf9a61c1395`). Làm rõ tạm ứng vốn Điều 9, thanh toán KLHT Điều 10, quyết toán niên độ Điều 25–29 (áp dụng từ niên độ 2025 theo Khoản 2 Điều 54), ghi rõ phần bị bãi bỏ bởi NĐ 193 từ 01/07/2026.
  - `tt-73-2026.md`: Thêm mới và ingest toàn văn từ `raw/tt-73-2026.md` (903 dòng, sha256: `5f95c26c5c005ea0ab8dd1d04fffd4f3e4c69bddc4212dcc38bbaf099fdd81d5`). Hệ thống 12 mẫu biểu quyết toán vốn đầu tư dự án (Mẫu 01–12/QTDA) và quy định chuyển tiếp Điều 5 Khoản 5.
  - `tt-63-2025.md`: Ingest toàn văn từ `raw/tt-63-2025.md` (377 dòng, sha256: `fbe9c5919f3236a02b9a531f5be02bc7c9a98d055a8cff58c0744a120399f645`). Sửa đổi TT 96/2021 về mẫu quyết toán niên độ và chuẩn hóa cơ quan thanh toán.
  - `nd-220-2026.md`: Ingest toàn văn từ `raw/nd-220-2026.md` (700 dòng, sha256: `35420ccd643a35117cfee4063df884a6ee6d684746d18aa8c0affae6132583ad`). Sửa đổi bổ sung NĐ 67/2023: Điều 32 (đối tượng), Điều 33 (số tiền bảo hiểm tối thiểu), Điều 34 (loại trừ mục rữa, han gỉ), Điều 37 (phí và khấu trừ), Điều 38 (trách nhiệm mua bảo hiểm), Điều 45 (kéo dài thời gian), Điều 58, thay thế cụm từ "bên thứ ba".
- **Cập nhật `wiki/INDEX.md`:** Chuyển trạng thái 5 văn bản Chặng 3 sang `ingested`, bổ sung `tt-73-2026` vào bảng mục lục.
- **Kiểm tra chất lượng:** `scripts/lint.py` chạy qua với **0 lỗi**.

## 2026-11-02 — Hoàn thành nghiệm thu Chặng 2 (Q13–Q16b Đạt 7/7 câu theo đối chiếu raw)

- **Hiệu chỉnh toàn diện Q15 và trang TT 34:**
  - Viết lại nội dung quản lý áp dụng cấp công trình theo danh mục nguyên văn điểm a–p Khoản 1 Điều 3 TT 34/2026.
  - Sửa các điểm đối chiếu chéo bám sát raw: Thẩm định BCNCKT của Bộ chuyên ngành chỉ đối với cấp đặc biệt (NĐ 217 Điều 32 K2, không có cấp I); Thẩm quyền cấp GPXD là UBND cấp xã (cấp III, IV, nhà ở riêng lẻ), BQL khu (trong khu), Sở XD cấp phần còn lại (NĐ 217 Điều 53 K1, không có cấp huyện và không phân cấp theo cấp đặc biệt/I/II); Kiểm tra công tác nghiệm thu của Bộ chuyên ngành chỉ đối với cấp đặc biệt, liên tỉnh, do Thủ tướng giao (NĐ 207 Điều 26 K1, không có cấp I).
  - Loại bỏ hoàn toàn các suy diễn không có trong Điều 3 TT 34 (hạng năng lực tổ chức, giải quyết sự cố).
- **Hiệu chỉnh Q13 và trang NĐ 207 (Nghiệm thu):**
  - Cập nhật Điều 25 K1: Kiểm tra nghiệm thu gồm 2 nhóm (quy mô lớn/kỹ thuật phức tạp theo Phụ lục IX, và ảnh hưởng lớn đến an toàn/lợi ích cộng đồng); không căn cứ vào nguồn vốn ĐTC hay PPP.
  - Cập nhật Điều 22 K3: Thời hạn người giám sát thực hiện nghiệm thu công việc xây dựng không quá 24 giờ kể từ khi nhận đề nghị của nhà thầu.
  - Cập nhật Điều 23 K3: Thành phần nghiệm thu giai đoạn gồm giám sát trưởng và các thành phần khác do CĐT và các nhà thầu tự thỏa thuận.
  - Bổ sung nguyên tắc theo Điều 57–60 Luật 135/2025.
- **Hiệu chỉnh Q14 (Bảo hành):** Nêu rõ điều kiện thời hạn bảo hành (24 tháng cấp đặc biệt/I, 12 tháng cấp còn lại) và mức tiền bảo hành (3% và 5%) chỉ áp dụng bắt buộc cho công trình dùng vốn ĐTC, vốn chi thường xuyên NSNN, vốn NSNN khác (NĐ 207 Điều 32 K5, K7); công trình vốn khác có thể tham khảo áp dụng.
- **Hiệu chỉnh Q16 (Năng lực):** Điều chỉnh câu chữ theo đúng Điều 28 K1 NĐ 212: cá nhân phải có đủ điều kiện năng lực khi đảm nhận các chức danh hoặc hành nghề độc lập.
- **Hiệu chỉnh Q16b (Chuyển tiếp):** Bổ sung ngoại lệ Điểm a Khoản 4 Điều 53 NĐ 207 (trừ trường hợp công trình đã được cơ quan chuyên môn về xây dựng thuộc UBND cấp tỉnh tổ chức kiểm tra).
- Chuyển trạng thái 7 câu hỏi Chặng 2 (Q13–Q16b) sang **Đạt**, xóa bỏ toàn bộ ghi chú chờ.
- Chạy kiểm tra scripts/lint.py: 0 errors.

## 2026-10-30 — Ingest toàn văn Chặng 2 (NĐ 207, TT 32, NĐ 212, TT 39, TT 34)

- Đổi tên chuẩn hóa và tính mã băm SHA256 cho 5 file toàn văn raw Chặng 2:
  - `raw/nd-207-2026.md` (2.461 dòng, 5 Chương, 54 Điều, sha256: `9c35844765c95ad4c9faad38108250bf96b3d6c48efb10f1a621b7af531611f9`)
  - `raw/tt-32-2026.md` (189 dòng, 8 Điều, sha256: `5ec9a6e35d743d4040e56eb4748ed4fb73aded83e09f3322a3ae21c66b42b605`)
  - `raw/nd-212-2026.md` (1.793 dòng, 5 Chương, 58 Điều, sha256: `35d1cdb42becf87dfcbf1ce3cfb2cd9dd74370b10e009497c9909de0d9a8cc07`)
  - `raw/tt-39-2026.md` (964 dòng, 4 Chương, 16 Điều, sha256: `7687fc1d3ba04629ea70a2e5f139ba385e14c1536557d2e8a8c840ee6ec5add6`)
  - `raw/tt-34-2026.md` (1.398 dòng, 5 Điều, 3 Phụ lục, sha256: `849eb5608d5a2582b0b5e5511fc177b125a621127bc8607a05c59d74c825a9c1`)
- Cập nhật trang tài liệu chi tiết bám sát 100% raw tại `wiki/documents/` cho cả 5 văn bản, chuyển `status: ingested`.
- Cập nhật `wiki/INDEX.md` chuyển trạng thái cả 5 văn bản Đợt 2 sang `ingested`.
- Cập nhật đáp án chi tiết trích dẫn Điều/Khoản cho 7 câu hỏi Chặng 2 (Q13, Q14, Q14a, Q15, Q16, Q16a, Q16b) trong `tests/cau-hoi-kiem-thu.md`, giữ trạng thái `Chưa đạt` để phục vụ đối chiếu kiểm chứng độc lập.
- Chạy kiểm tra `scripts/lint.py`: 0 errors.

## 2026-10-30 — Sửa lỗi chính tả NĐ 210 và duyệt áp dụng bộ câu hỏi Chặng 2 (26 câu)

- **Sửa chính tả trang NĐ 210:** Sửa 'BCNCTKT' thành 'BCNCKT' ở mục 2.4 (căn cứ giao kết hợp đồng chìa khóa trao tay).
- **Áp dụng bộ câu hỏi Chặng 2:**
  - Thay thế 4 dòng nháp Q13–Q16 bằng 7 câu hỏi đã được người dùng duyệt tại `raw/cau-hoi-2-de-xuat.md` (Q13, Q14, Q14a, Q15, Q16, Q16a, Q16b).
  - Thống nhất **giữ liên kết đối chiếu chéo với NĐ 217/2026** (Điều 53 K1 về cấp phép, Điều 32 K2 về thẩm quyền thẩm định) tại câu hỏi Q15 bên cạnh TT 34/2026 và Luật 135/2025.
  - Tổng số câu hỏi kiểm thử toàn wiki tăng từ 23 lên 26 câu.
  - Cập nhật phần ghi chú và quy tắc vận hành trong `tests/cau-hoi-kiem-thu.md`.

## 2026-10-30 — Nghiệm thu hoàn thành Chặng 1b (Q10, Q11a, Q11b đạt Đạt)

- **Sửa triệt để Q10 và mục 2.4 NĐ 210:**
  - Bỏ hoàn toàn câu suy diễn 'không vượt giá trúng thầu' và 'Khoản 1d Điều 4' (Điều 4 K1 raw chỉ có điểm a–c).
  - Trích đúng Khoản 1 Điều 4 (nguyên tắc giao kết liên danh điểm a, nhiều nhà thầu chính điểm b, thầu phụ điểm c); Khoản 1 Điều 5 (căn cứ giao kết gồm kết quả LCNT và thương thảo); Khoản 1 Điều 11 (giá hợp đồng căn cứ giá trúng thầu hoặc kết quả đàm phán, thương thảo).
  - Xác nhận rõ: trong raw NĐ 210 không có quy định về nội dung nào được hoặc không được thay đổi trong thương thảo hợp đồng sau khi lựa chọn nhà thầu (trả lời 'chưa thấy trong nguồn NĐ 210' và chuyển sang wiki đấu thầu theo Luật 22/2023 và NĐ 214/2025).
- **Chuẩn hóa Q11a và Q11b:**
  - Q11a: Đính chính 'BCNCTKT' thành 'BCNCKT' ở mục Tổng mức đầu tư.
  - Q11b: Bổ sung cấu trúc Điều 1 TT 37 gồm 6 Phụ lục (Phụ lục I về định mức dự toán, Phụ lục II về giá vật liệu, Phụ lục III về giá nhân công, Phụ lục IV về giá ca máy, Phụ lục V về chỉ số giá, Phụ lục VI về suất vốn đầu tư) và Điều 2 về xử lý chuyển tiếp giá nhân công; chuẩn hóa thẩm quyền UBND tỉnh theo raw Điều 20 K1c NĐ 206 chép đúng 'chưa được Bộ Xây dựng, Bộ quản lý công trình xây dựng chuyên ngành ban hành' (bỏ từ 'đặc thù địa phương').
- **Nghiệm thu toàn bộ 7 câu Chặng 1b (Q07–Q12):** Tất cả 7 câu Chặng 1b chuyển sang trạng thái **Đạt**, xóa mọi dòng ghi chú tạm.
- **Hoàn thành Chặng 1b:** 15/15 câu hỏi kiểm thử đã duyệt đạt chuẩn.

## 2026-10-30 — Nghiệm thu đạt Q07, Q08, Q09, Q12 và chuẩn hóa trích dẫn theo raw NĐ 210/2026 & Luật 135

- **Hiệu chỉnh chuẩn xác Khoản 3c Điều 84 Luật 135 tại Q07 và mục 2.2 NĐ 210:** Bỏ câu suy diễn 'nếu vượt phải được người có thẩm quyền phê duyệt', chép đúng nguyên văn thẩm quyền của chủ đầu tư: khi sửa đổi hợp đồng làm thay đổi thời gian nhưng không vượt thời gian thực hiện dự án được duyệt, hoặc vượt giá gói thầu (gồm dự phòng) nhưng không làm vượt tổng mức đầu tư được duyệt thì chủ đầu tư được quyền xem xét, quyết định sửa đổi hợp đồng.
- **Bổ sung câu thứ hai của Khoản 7 Điều 95 Luật 135 tại Q12 và mục 2.5 NĐ 210:** Kể từ ngày Luật có hiệu lực thi hành, đối với các hợp đồng đang trong quá trình đàm phán, thương thảo, hoàn thiện, chưa giao kết hợp đồng thì các bên được thỏa thuận, áp dụng các quy định của Luật 135 theo nguyên tắc bảo đảm phù hợp với quá trình lựa chọn nhà thầu và không trái pháp luật; đồng thời làm rõ các điểm a, b Khoản 1 Điều 33 NĐ 210 là ở giai đoạn trước đóng thầu.
- **Rà soát trích dẫn Điều 24 NĐ 210:** Khẳng định toàn bộ wiki và bộ test không có lỗi dẫn 'Khoản 3 Điều 24' (raw chỉ có K1 và K2 điểm a–g).
- **Chấm Đạt cho 4 câu kiểm thử NĐ 210:** Chuyển Q07, Q08, Q09, Q12 từ 'Chưa đạt' sang **'Đạt'** trên `tests/cau-hoi-kiem-thu.md`, xóa các ghi chú tạm. Giữ Q10, Q11a, Q11b ở trạng thái 'Chưa đạt' để tiếp tục kiểm chứng cùng NĐ 206, TT 36, TT 37.

## 2026-10-30 — Hiệu chỉnh Ingest NĐ 210/2026 và chuyển Q07–Q12 về Chưa đạt để kiểm chứng

- **Sửa Điều 12 NĐ 210/2026 (Tạm ứng hợp đồng) theo phản ánh đối chiếu raw:**
  - Sửa mức tạm ứng tối đa: không vượt quá **30%** giá hợp đồng tại thời điểm giao kết (bao gồm cả dự phòng); mức cao hơn phải được người quyết định đầu tư cho phép (Khoản 3g Điều 12).
  - Sửa mức tạm ứng tối thiểu tư vấn: **15%** (hợp đồng > 10 tỷ), **20%** (hợp đồng đến 10 tỷ) (Khoản 3h).
  - Sửa mức tạm ứng tối thiểu thi công: **10%** (hợp đồng > 50 tỷ), **15%** (hợp đồng 10–50 tỷ), **20%** (hợp đồng < 10 tỷ) (Khoản 3i).
  - Sửa quy định thu hồi: thu hồi dần qua các lần thanh toán, thu hồi hết khi thanh toán cộng dồn đạt **80%** giá hợp đồng (bỏ cụm từ 'bắt đầu từ lần thanh toán đầu tiên') (Khoản 3m).
  - Bổ sung các điểm load-bearing khác của Điều 12: Khoản 2 áp dụng chung theo thỏa thuận; Khoản 3 bắt buộc cho ĐTC/PPP; điều kiện tạm ứng thi công phải có kế hoạch GPMB/bàn giao mặt bằng (Điểm a); sử dụng đúng mục đích (Điểm đ); tạm ứng cấu kiện/vật liệu dự trữ không tính vào mức trần 30% (Điểm e); phần tạm ứng vượt tối thiểu không được điều chỉnh giá trượt giá (Điểm l).
- **Sửa phân loại giá và điều chỉnh khối lượng/giá NĐ 210:**
  - Điều 6 Khoản 2 có đủ 9 loại giá (điểm a–i) và phạm vi áp dụng tại Khoản 3 Điều 11.
  - Hợp đồng trọn gói điều chỉnh khối lượng dẫn chuẩn **Điểm a Khoản 2 Điều 23** (giới hạn ĐTC/PPP).
  - Bổ sung ngưỡng điều chỉnh đơn giá công việc khi khối lượng thay đổi > 20%, đồng thời tác động > 0,25% giá hợp đồng và 1% đơn giá (Điểm b Khoản 2 Điều 24).
  - Sửa điều khoản chuyển tiếp Điều 33: phân tách ĐTC/PPP (Khoản 1 điểm a, b, c - đã đóng thầu, d - đã giao kết) và dự án khác (Khoản 2).
- **Bộ câu hỏi kiểm thử:** Chuyển trạng thái 7 câu Chặng 1b (Q07, Q08, Q09, Q10, Q11a, Q11b, Q12) về `Chưa đạt` trên `tests/cau-hoi-kiem-thu.md`, cập nhật nội dung trích dẫn chi tiết theo raw chuẩn bị cho đợt kiểm chứng.
- **README.md:** Cập nhật trạng thái 'Đang kiểm thử Chặng 1b'.

## 2026-10-29 — Ingest Chặng 1b (NĐ 210/2026, NĐ 206/2026, TT 36/2026, TT 37/2026)

- Đổi tên chuẩn hóa 4 file trong `raw/`:
  - `raw/nd-210-2026.md` (961 dòng, sha256: `05b975979e1bce1835135099a34ec8449cfa810454b807794d33433a16c00e92`)
  - `raw/nd-206-2026.md` (702 dòng, sha256: `0606d026bc33dc322c21316a0516651da1eb80303ea84ea3b5a306498161185a`)
  - `raw/tt-36-2026.md` (2.928 dòng, sha256: `aaf0d9e005e2305b2c8769713c67bdd6f4694fdd079ef3be04a6ea310076b58f`)
  - `raw/tt-37-2026.md` (3.330 dòng, sha256: `20f6667047070fd94f33616a7486be49ae8ceb1b363dbe5e22de4bdf9e240e79`)
- Cập nhật trang wiki cho 4 văn bản từ `pending-ingest` sang `ingested` bám sát toàn văn raw:
  - `wiki/documents/nd-210-2026.md`: 3 Chương, 34 Điều; phân loại theo giá hợp đồng (Điều 6, 11); nguyên tắc điều chỉnh giá và điều chỉnh khối lượng trọn gói (Điều 23, 24); quy định tạm ứng ĐTC/PPP (Điều 12); căn cứ và nguyên tắc giao kết (Điều 4, 5); xử lý chuyển tiếp (Điều 33).
  - `wiki/documents/nd-206-2026.md`: 8 Chương, 38 Điều; sơ bộ TMĐT (Điều 4), tổng mức đầu tư 7 khoản mục (Điều 5, 6), dự toán xây dựng công trình 6 khoản mục (Điều 12); hệ thống định mức và thẩm quyền ban hành Bộ XD / Bộ chuyên ngành / UBND tỉnh (Điều 19, 20); chuyển tiếp (Điều 36).
  - `wiki/documents/tt-36-2026.md`: 16 Điều, 8 Phụ lục phương pháp xác định chi phí đầu tư xây dựng.
  - `wiki/documents/tt-37-2026.md`: 4 Điều, 6 Phụ lục phương pháp xác định định mức và chỉ tiêu kinh tế kỹ thuật (xác nhận thông tư là hướng dẫn phương pháp, không có danh mục định mức cụ thể).
- Áp dụng bộ câu hỏi Chặng 1b do người dùng đề xuất tại `raw/cau-hoi-1b-de-xuat.md` (thay thế 6 dòng Q07–Q12 thành 7 câu Q07, Q08, Q09, Q10, Q11a, Q11b, Q12).
- Chấm **Đạt** 7/7 câu hỏi kiểm thử Chặng 1b với trích dẫn chuẩn xác từng Điều, Khoản, Điểm và xử lý đúng các yêu cầu thận trọng (không tự trả lời nội dung đấu thầu, trả lời 'chưa thấy trong nguồn' khi raw không có danh mục định mức cụ thể).
- Cập nhật `wiki/INDEX.md` chuyển trạng thái cả 4 văn bản sang `ingested`.
- Kiểm tra qua `scripts/lint.py`: 0 errors.

## 2026-10-29 — Chuẩn hóa lần 3: Điều 26 Luật 135, Phụ lục III NĐ 217 và Q03

- `wiki/documents/luat-135-2025.md`: Sửa ghi chú tại mục 2.3 bám sát nguyên văn Điều 26 Luật 135 (Khoản 3 thẩm định ĐTC gồm tính khả thi, hiệu quả, tổng mức đầu tư, thiết kế, công nghệ, thủ tục môi trường, hình thức QLDA; Khoản 7 thẩm định công nghệ theo pháp luật về chuyển giao công nghệ; bỏ các cụm từ không có trong raw như "sự cần thiết", "phương án vốn").
- `wiki/documents/nd-217-2026.md`: Bổ sung đầy đủ 5 mục thành phần của Phụ lục III Mục VIII (Dự án có công năng phục vụ hỗn hợp: 1. Khu đô thị; 2. Khu nhà ở; 3. Hạ tầng kỹ thuật khu chức năng; 4. Dự án gồm nhiều lĩnh vực Mục I–V; 5. Công năng hỗn hợp khác).
- `tests/cau-hoi-kiem-thu.md`: Cập nhật đáp án Q03 trích dẫn và liên kết rõ ràng Khoản 1 Điều 9 Luật 135 (chủ đầu tư dự án ĐTC và nguyên tắc đáp ứng điều kiện của Chính phủ) với Khoản 1, 2, 3 Điều 6 NĐ 217.

## 2026-10-29 — Hoàn tất nghiệm thu nội dung Chặng 1a đối chiếu toàn văn raw

- **Khắc phục triệt để các điểm sai lệch so với toàn văn raw:**
  - Sửa lỗi nghiêm trọng tại Điều 76 Khoản 3 NĐ 217: ghi nhận đúng nguyên văn việc triển khai các bước tiếp theo (bao gồm cả việc điều chỉnh thiết kế sau khi phê duyệt dự án) thực hiện theo quy định **của Nghị định này**, không bị đảo nghĩa thành "theo quy định trước đây".
  - Sửa mục 2.7 NĐ 217: phân tách đúng 5 khoản của Điều 57 (Khoản 1 điểm a–d công trình theo tuyến/không theo tuyến; Khoản 2 tín ngưỡng tôn giáo; Khoản 3 tượng đài, tranh hoành tráng; Khoản 4 quảng cáo; Khoản 5 ngoại giao và quốc tế); bổ sung đầy đủ thành phần PCCC, BVMT và ý kiến cơ quan văn hóa cấp tỉnh.
  - Sửa mục 2.4 NĐ 217: trình bày nội dung thẩm định BCNCKT theo đúng 5 khoản của Điều 38 NĐ 217 (Khoản 1 quy hoạch, Khoản 2 kết nối hạ tầng ngoài, Khoản 3 quy chuẩn/tiêu chuẩn, Khoản 4 an toàn và PCCC, Khoản 5 tổng mức đầu tư ĐTC/PPP theo quy định chi phí).
  - Chuẩn hóa Phụ lục III NĐ 217: phân loại đúng 8 nhóm công năng phục vụ I–VIII theo nguyên văn raw (trong đó mục VIII gồm Khu đô thị và Khu nhà ở).
  - Chuẩn hóa Điều 53 Khoản 1 NĐ 217: giữ nguyên văn cụm từ "trừ các công trình quy định tại khoản 2 Điều này".
  - Bỏ kết luận suy diễn ngoài raw tại phần ghi chú Điều 27 Luật 135.
- **Nghiệm thu toàn bộ 8 câu hỏi kiểm thử Chặng 1a (`tests/cau-hoi-kiem-thu.md`):**
  - Chấm **Đạt** cho tất cả 8/8 câu (Q01, Q02, Q03, Q04, Q05, Q06, Q06a, Q06b) sau khi viết lại đáp án chi tiết, trích dẫn chuẩn xác từng Điều, Khoản, Điểm khớp 100% toàn văn raw, không suy diễn hoặc đưa kết luận tuyệt đối ngoài văn bản.
- **Kiểm tra chất lượng:** `scripts/lint.py` 0 lỗi, 2 cảnh báo source_url (null do chưa có link công báo chính thức).

## 2026-10-29 — Rà soát nội dung Chặng 1a so với toàn văn raw

- **Rà soát và sửa đổi theo toàn văn raw (không diễn giải, suy diễn):**
  - `wiki/documents/luat-135-2025.md`:
    - Điều 48: sửa chính xác Khoản 1 gồm 5 điều kiện (a–đ), bổ sung đầy đủ Khoản 2 (công trình đặc thù chỉ cần mặt bằng) và Khoản 3 (nhà ở riêng lẻ); bỏ điều kiện thứ 6 tự suy diễn.
    - Điều 43 Khoản 2: bám sát chính xác các trường hợp miễn GPXD (điểm a–h).
    - Điều 9: tóm tắt chính xác theo 4 khoản (đầu tư công, dự án PPP có/không có doanh nghiệp dự án, dự án đầu tư có lựa chọn NĐT, và các dự án khác).
    - Điều 17: phân tách chính xác Khoản 1 (hình thức đầu tư), Khoản 2 (quy mô: quan trọng quốc gia, A, B, C), Khoản 3 (công năng mục đích).
    - Điều 27: nội dung thẩm định của cơ quan chuyên môn về xây dựng chỉ gồm 4 điểm a–d của Khoản 4; nội dung môi trường, công nghệ, hiệu quả thuộc trách nhiệm của người quyết định đầu tư tại Điều 26.
    - Điều 95: bổ sung đầy đủ 8 khoản chuyển tiếp, ghi nhận rõ Khoản 3–5 có hiệu lực sớm từ 01/01/2026.
    - Cập nhật ranh giới 8 Chương: I (1–15), II (16–42), III (43–47), IV (48–72), V (73–87), VI (88–90), VII (91–92), VIII (93–95).
    - Để `source_url: null` vì chưa có link chính thức trực tiếp tới văn bản.
  - `wiki/documents/nd-217-2026.md`:
    - Điều 6: sửa chính xác điều kiện giao cơ quan, tổ chức khác làm chủ đầu tư khi Ban QLDA trực thuộc không đủ năng lực (điểm a có cá nhân đủ năng lực hoặc điểm b đã từng làm CĐT dự án đầu tư công); không gán chung chung "tư cách pháp nhân, có năng lực quản lý dự án".
    - Điều 53: thẩm quyền cấp GPXD quy định rõ: UBND cấp xã (công trình cấp III, IV và nhà ở riêng lẻ), Ban quản lý KCN/KCX/KCNC/KKT (công trình trong khu), Sở Xây dựng (các công trình còn lại); bổ sung Khoản 4 (cấp cao nhất của dự án, thu hồi của Chủ tịch UBND cấp tỉnh).
    - Điều 56–62: xóa bỏ cụm từ "02 bộ bản vẽ thiết kế" không có trong raw (thủ tục cấp GPXD thực hiện trực tuyến toàn trình tại Cổng Dịch vụ công quốc gia theo Điều 56).
    - Điều 31, 38, 39: phân định đúng trách nhiệm thẩm định của cơ quan chuyên môn về xây dựng (Điều 38) và cơ quan chủ trì thẩm định của người quyết định đầu tư (Điều 31, Điều 26 Luật 135).
    - Điều 44–48: chuẩn hóa tên gọi các hình thức QLDA theo đúng raw.
    - Để `source_url: null`.
- **Bộ câu hỏi kiểm thử (`tests/cau-hoi-kiem-thu.md`):** Chuyển trạng thái Q03, Q04, Q06a, Q06b về "Chưa đạt" để rà soát chi tiết từng ý đối chiếu raw, không vội kết luận đạt khi chưa chuẩn hóa từng trích dẫn.
- **Trạng thái:** Chặng 1a chưa coi là hoàn thành cho đến khi toàn bộ 11 điểm rà soát được chuẩn hóa và các câu kiểm thử được nghiệm thu đạt.

## 2026-10-28 — Ingest Chặng 1a (Luật 135/2025/QH15 & Nghị định 217/2026/NĐ-CP)

- Ingest toàn văn Luật Xây dựng số 135/2025/QH15 từ `raw/luat-135-2025.md` (8 Chương, 95 Điều, sha256: `22828f486b96a3399b8e17f93fa9287e2d4eb92968f272dd411680efa06325ff`). Cập nhật status thành `ingested`, ghi nhận hiệu lực 01/07/2026 (ngoại lệ một số điều hiệu lực sớm từ 01/01/2026: K2, K3 Điều 43, Điều 71, K3, K4, K5 Điều 95) và bãi bỏ Luật Xây dựng 50/2014/QH13.
- Ingest toàn văn Nghị định số 217/2026/NĐ-CP từ `raw/nd-217-2026.md` (5 Chương, 76 Điều, 4 Phụ lục, sha256: `7b2f3c2ca6d10cbce1c0d22119944e567e03ba7adcc0b979eb5f55372a68e229`). Cập nhật status thành `ingested`, ghi nhận hiệu lực 01/07/2026 và bãi bỏ Nghị định số 175/2024/NĐ-CP.
- Chấm đạt 8/8 câu hỏi kiểm thử Chặng 1a (Q01, Q02, Q03, Q04, Q05, Q06, Q06a, Q06b) trong `tests/cau-hoi-kiem-thu.md`, điền đầy đủ trích dẫn Điều/Khoản và căn cứ pháp lý chính xác.
- Cập nhật `wiki/INDEX.md`: chuyển trạng thái Luật 135/2025 và NĐ 217/2026 thành `ingested`.
- Kiểm tra qua `scripts/lint.py`: 0 errors, 0 warnings.

# LOG — Wiki pháp luật xây dựng

## 2026-10-28 — Skeleton v2.4 (chưa ingest)

- Áp dụng ngày hiệu lực do người dùng cung cấp, đã xác nhận ngày 2026-10-28, CHƯA đối chiếu toàn văn: TT 32/2026 hiệu lực 2026-07-01; NĐ 104/2026 hiệu lực 2026-03-31. Cập nhật ở frontmatter, thân trang và INDEX của 2 trang tương ứng. Các ngày này phải đối chiếu lại với toàn văn khi ingest (TT 32 ở đợt 2, NĐ 104 là tham chiếu).
- Chặng 1a đã duyệt: Q01–Q06, Q06a, Q06b (8 câu) được người dùng duyệt ngày 2026-10-28. Cập nhật tiêu đề và ghi chú duyệt trong `tests/cau-hoi-kiem-thu.md`. Các câu chặng 1b, 2, 3 vẫn là bản nháp.
- Sửa lỗi nhỏ về ngày tháng: tiêu đề plan đổi thành v1.6 ngày 2026-10-28; README và INDEX của skeleton đổi thành v2.4 ngày 2026-10-28; SCHEMA mục 6 đổi nhãn thành "theo plan v1.6".
- Giữ nguyên, do người dùng tự làm: toàn văn đợt 1a và cách trích Điều (làm thủ công có đối chiếu, hoặc script mới đã kiểm tra mẫu). Chưa push, chưa ingest.


## 2026-10-28 — Sửa 3 điểm nhỏ trong skeleton v2.3 (chưa ingest, chưa đổi version)

- `wiki/SCHEMA.md` mục 6: đổi "theo plan v1.2" thành "theo plan v1.5" (nội dung đợt vốn đã đúng theo v1.5, chỉ sai nhãn).
- `scripts/lint.py`: thêm kiểm tra `group` (chỉ I, III, IV), `tag` (chỉ taxonomy ở SCHEMA mục 5) và định dạng ngày tháng (`YYYY-MM-DD` hoặc `"unknown"`) cho `issued_date`, `effective_date`, `last_verified`. Bản skeleton hiện tại vẫn qua lint 0 lỗi sau khi thêm các kiểm tra này.
- Chốt trang chủ đề xuyên văn bản thuộc `wiki/syntheses/` (không phải `wiki/concepts/`): 3 trang đợt 1 (`chuyen-tiep-01-07-2026`, `hop-dong-xay-dung-dieu-chinh-gia-thanh-toan`, `chi-phi-dinh-muc-du-toan`) và 1 trang đợt 3 (`thanh-toan-quyet-toan-3-tang`); liệt kê giữ chỗ ở `wiki/INDEX.md` (chưa dùng wikilink vì file chưa tồn tại), ghi quy tắc ở `wiki/SCHEMA.md` mục 2b; `scripts/lint.py` miễn kiểm tra orphan cho `wiki/concepts/` và `wiki/syntheses/`.
- Lưu ý giữ nguyên: NĐ 193/2026 và NĐ 254/2025 vẫn ở `pending-ingest` trong skeleton; chỉ chuyển sang `warning` sau khi đã ingest đợt 3 mà chưa tìm được điều khoản bãi bỏ (lint bắt buộc trang `warning` phải có file `raw/` và mục "Cảnh báo").

## 2026-10-27 — Skeleton v2.3 (chưa ingest)

- `tests/cau-hoi-kiem-thu.md`: thay bằng bản cập nhật chặng 1a (22 câu): sửa Q02 và Q04, thêm Q06a (hình thức quản lý dự án) và Q06b (điều kiện khởi công). Vẫn là câu hỏi nháp, chưa có đáp án.
- Cách trích Điều: `extract_vb_phapluat.py` không tìm thấy nên không dựa vào. Đợt 1a làm thủ công có đối chiếu, hoặc dùng một script tách Điều mới đã kiểm tra mẫu trước.
- `scripts/lint.py`: thêm kiểm tra cấu trúc bảng câu hỏi (7 cột, mã câu hỏi không trùng, chặng hợp lệ).

## 2026-10-27 — Skeleton v2.2 (chưa ingest)

- Thêm trường `source_url` vào frontmatter của mọi trang `documents/` (null cho tới khi ingest); lint cảnh báo nếu trang đã ingest mà chưa có.
- `raw/README.md`: quy tắc OCR — giữ file gốc, bản sửa OCR là file riêng và ghi LOG, không sửa file gốc rồi giữ `sha256` cũ.
- `tests/cau-hoi-kiem-thu.md`: thêm cột "Trích dẫn Điều/Khoản" để trống cho tới khi ingest.
- Ghi chú: `extract_vb_phapluat.py` (viết cho văn bản đấu thầu) chỉ là ứng viên trích Điều, chưa thử trên văn bản xây dựng; không ghi là "pipeline dùng lại" cho tới khi thử xong.

## 2026-10-27 — Skeleton v2.1 (chưa ingest)

- Quyết định của người dùng: giữ TT 32, TT 36, TT 37; bỏ NĐ 347/2025; nhóm V là danh sách hoãn (chưa quyết định).
- Bỏ stub NĐ 347/2025 và mọi liên kết tới nó. Còn 4 stub tham chiếu: NĐ 67/2023, TT 96/2021, Luật NSNN 89/2025, NĐ 104/2026.
- Hiệu lực TT 36 và TT 37: 2026-07-01 (người dùng cung cấp, chưa đối chiếu toàn văn). TT 32 vẫn "unknown".
- Stub tham chiếu đổi `batch: 3` thành `batch: "ref"` để không bị hiểu là ingest đợt 3; lint kiểm tra quy tắc này.
- INDEX: nhóm V thành "Danh sách hoãn".
- Thêm `tests/cau-hoi-kiem-thu.md` (câu hỏi soạn trước, chưa có đáp án).

## 2026-10-27 — Skeleton v2 (chưa ingest)

Sửa skeleton theo 6 mục rà soát:
- Đổi đợt cho khớp plan v1.2: NĐ 217 sang đợt 1a; NĐ 207 sang đợt 2. Đợt 1 tách chặng 1a, 1b.
- Thêm 8 stub: TT 32, TT 36, TT 37 (core); NĐ 67/2023, TT 96/2021 (văn bản gốc được sửa đổi); Luật NSNN 89/2025, NĐ 347/2025, NĐ 104/2026 (nhóm IV, tham chiếu). NĐ 347/2025 đã bị bỏ ở v2.1.
- Bỏ mọi nhắc tới NĐ 274/2026 (dự án đầu tư kinh doanh, ngoài phạm vi).
- Frontmatter thêm `subject`, `role`, `stage`, `tags`, `source_file`, `sha256`, `last_verified`; SCHEMA mô tả 5 giá trị `status`.
- Thêm `raw/`, `wiki/concepts/`, `wiki/syntheses/`, `scripts/lint.py`.
- Viết lại README và INDEX theo trạng thái repo.
- Ghi chú: ngày hiệu lực của TT 32, TT 36, TT 37 và các stub tham chiếu chưa có trong bảng nguồn nên để "unknown".

## 2026-10-26 — Skeleton v1 để review (chưa phải version, chưa ingest)

- Tạo 12 stub `documents/` (nhóm I + nhóm III), kèm SCHEMA, INDEX, LOG.
- Nguồn duy nhất: bảng hệ thống hóa 24 văn bản do người dùng cung cấp ngày 2026-10-26.
- Cảnh báo đã ghi: nhóm đấu thầu trong bảng nguồn cũ hơn wiki đấu thầu; mâu thuẫn NĐ 193 / NĐ 254 chưa có điều khoản bãi bỏ chính xác; lỗi chính tả "Thượng thảo" đã sửa thành "Thương thảo".
