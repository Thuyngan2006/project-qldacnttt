# 04. Checklist Tự Kiểm Tra Ước Lượng Nguồn Lực (15 Tiêu Chí)

- **Học phần:** Quản lý dự án Công nghệ thông tin (QLDACNTT) — Nhiệm vụ 03
- **Nhóm thực hiện:** `nhom04-66httt2` (Lớp học phần: 66HTTT2 — GVHD: TS. Đỗ Oanh Cường)
- **Tên đề tài NCKH:** Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản

---

## Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng
- [x] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 1 — 29/29 gói WBS Cấp 3 từ `1.1.1` đến `1.7.4` khớp `03_wbs_phan_ra_cong_viec.md`).
- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (các gói `1.1.3`, `1.2.1`, `1.5.1`–`1.5.2`, `1.6.2`–`1.6.4`, `1.7.1`–`1.7.3`).
- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - *Minh chứng:* Đối chiếu `02_tuyen_bo_pham_vi.md` (Mục 5) và `04_raci_va_kiem_soat_pham_vi.md` (Mục 5.2) — không có Open Banking, thanh toán thực, Deep Learning/LLM, OCR hay triển khai thương mại.
- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 1, 3, 4) và `02_bang_uoc_luong_pert_wbs.md` (Mục 2, 3) dùng thống nhất `giờ công (person-hours)` và `VNĐ`.

## Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu
- [x] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 1 — đầy đủ cột `O`, `M`, `P`, `E`, `sigma` cho tất cả 29 gói).
- [x] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (cột `Cảnh báo rủi ro` gắn **Cao** cho gói `1.5.3` có $\sigma = 1.67$).
- [x] **C07.** Có cột hoặc mục giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ).
- *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (cột `Cơ sở ước lượng` nêu rõ đầu ra và khối lượng công việc từng gói).
- [x] **C08.** Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3, `Focus Factor = 0.75`) và `02_bang_uoc_luong_pert_wbs.md` (Mục 2 tách riêng `Contingency Reserve 15% = 32.45 giờ`).

## Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực
- [x] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3 — bảng `Available Hours` của 4 thành viên).
- [x] **C10.** Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).
  - *Minh chứng:* `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 1.1 — sau cân bằng, `Utilization %` từ `75.9%` đến `94.8%`, chênh lệch `18.9% <= 20%`).
- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2) và `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 2 — chỉ rõ `SPOF`, `Skill Gap`, người `Backup` và vai trò RACI).
- [x] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - *Minh chứng:* `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 3 — phương án dữ liệu khảo sát/mô phỏng, chạy CPU local và công cụ miễn phí).

## Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git
- [x] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - *Minh chứng:* Bảng GitHub Projects của `nhom04-66httt2` đã cập nhật đồng bộ `Estimate` và mốc ngày theo bảng ước lượng.
- [x] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - *Minh chứng:* Lịch sử commit trên nhánh `nhom04-66httt2` có commit gắn `[task03]` từ cả 4 thành viên (`Ngân`, `Chi`, `Sơn`, `Trung`).
  - [x] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - *Minh chứng:* Kiểm tra `git status` và `git log` trên nhánh `nhom04-66httt2` chỉ chứa 4 tệp trong `nhom04-66httt2/projects/01-nckh/03-uoc-luong-nguon-luc/`.