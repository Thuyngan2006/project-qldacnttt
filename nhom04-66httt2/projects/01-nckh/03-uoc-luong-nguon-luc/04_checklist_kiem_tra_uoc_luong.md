# 04. Checklist Tự Kiểm Tra Ước Lượng Nguồn Lực (15 Tiêu Chí) — [task03]

- **Học phần:** Quản lý dự án Công nghệ thông tin (QLDACNTT) — Nhiệm vụ 03
- **Nhóm thực hiện:** `nhom04-66httt2` (Lớp học phần: 66HTTT2 — GVHD: TS. Đỗ Oanh Cường)
- **Tên đề tài NCKH:** Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản
- **GitHub Project (Public):** https://github.com/users/Thuyngan2006/projects/2

---

## Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng

- [x] **C01.** 100% gói công việc WBS Cấp 3 (`In-Scope`) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 1 — đủ **31/31 gói WBS Cấp 3** từ `1.1.1` đến `1.7.4`, khớp 1–1 với `#1`–`#31` trong `03_wbs_phan_ra_cong_viec.md` và `02_bang_anh_xa_wbs_issues.md`).
- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (`bug fixing`), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (các gói `1.1.3` họp chốt tham số, `1.2.1` khảo sát, `1.2.5` rà soát SRS, `1.5.1`–`1.5.2` thu thập & làm sạch dữ liệu, `1.6.2`–`1.6.4` kiểm thử & sửa lỗi hồi quy, `1.7.1`–`1.7.4` viết báo cáo NCKH, làm slide & bảo vệ).
- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - *Minh chứng:* Đối chiếu `02_tuyen_bo_pham_vi.md` (Mục 5) và `04_raci_va_kiem_soat_pham_vi.md` (Mục 5.2) — không đưa Open Banking, thanh toán thực, Deep Learning/LLM, OCR hóa đơn, thông báo Zalo/SMS (`#32` `[CR-01]` đã đóng `not_planned`) vào bảng PERT.
- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (`Human`) lẫn phi nhân sự (`Hạ tầng/GPU`, `Phần mềm/API`, `Dữ liệu`, `Ngân sách`); sử dụng đơn vị đo thống nhất toàn bảng.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2 và Mục 5 đủ 4 nhóm RBS) và `02_bang_uoc_luong_pert_wbs.md` (Mục 1, Mục 3) dùng thống nhất `giờ công (person-hours)` và `VNĐ`.

---

## Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu

- [x] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 1 và Mục 2 — đầy đủ cột `O`, `M`, `P`, `E`, `sigma` cho tất cả 31 gói, tổng $E = 228.83\text{ giờ}$, tổng $\sigma_{\text{nhóm}} = 5.98\text{ giờ}$ theo công thức RSS).
- [x] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (cột `Cảnh báo rủi ro` đánh dấu **Cao** cho gói `1.5.3` với $\sigma = 1.67\text{h}$, `P - O = 10h`; đánh dấu **Trung bình** cho các gói $\sigma \in [1.17, 1.33]$).
- [x] **C07.** Có cột hoặc mục giải trình **Cơ sở ước lượng (`Basis of Estimates`)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ).
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (cột `Cơ sở ước lượng (Basis of Estimates)` nêu rõ số lượng màn hình, số bảng CSDL, quy mô chuỗi dữ liệu, số ca kiểm thử và đầu ra từng gói).
- [x] **C08.** Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` `0.70–0.80`), không giả định năng suất 100%; khoản **dự phòng rủi ro (`10%–20%`)** được tách thành dòng riêng, không giấu đệm tùy tiện.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2, `Focus Factor = 0.75`) và `02_bang_uoc_luong_pert_wbs.md` (Mục 2 tách riêng dòng `Contingency Reserve 15% = 34.32 giờ`, tổng kế hoạch `263.15 giờ`).

---

## Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực

- [x] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2 — bảng `Available Hours` của 4 thành viên trong 8 tuần: `60.00h`, `72.00h`, `72.00h`, `72.00h`; tổng `276.00 giờ`).
- [x] **C10.** Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).
  - *Minh chứng:* `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 1.1 & 1.2 — xử lý quá tải `115.05%` ở `DuckTrun` bằng `Resource Smoothing`; sau cân bằng `Utilization %` từ `79.44%` đến `87.73%`, chênh lệch max–min là `8.29 điểm % <= 20%`, 0 thành viên `> 100%`).
- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 4 — Skill Matrix thang 1–5, Skill Gap + `10–12h` học bổ sung, 3 SPOF) và `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 2.2 — bảng `SPOF`, `Pair Work` và người `Backup`).
- [x] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 5) và `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 3 — trả lời đầy đủ 5 câu hỏi đánh giá tính khả thi dữ liệu, CPU/RAM laptop, ngân sách 0 VNĐ phần mềm & phương án dự phòng Colab/dữ liệu mô phỏng).

---

## Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git

- [ ] **C13.** Trường `Estimate` và `Start Date`/`Target Date` (cùng `Assignee` điều chuyển) trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - *Minh chứng & việc cần hoàn tất trên giao diện web:* Tài liệu bảng ánh xạ `02_bang_anh_xa_wbs_issues.md` đã được đồng bộ khớp với kết quả PERT sau cân bằng tải (`ROUND(E, 0)`). Trên giao diện web **GitHub Project #2** (`https://github.com/users/Thuyngan2006/projects/2`), nhóm cần cập nhật lại trường `Estimate` và chuyển `Assignee` của 7 Issue điều chỉnh (`#10`, `#12`, `#23`, `#26`, `#27`, `#28`, `#30`) kèm bình luận ghi chú điều chỉnh rồi đánh dấu `[x]` vào mục này.
- [x] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - *Minh chứng:* Lịch sử Git trên nhánh `nhom04-66httt2` đã ghi nhận commit mang mã `[task03]` từ cả 4 tài khoản GitHub cá nhân: `Thuyngan2006` (`bf858dc`, `3ea0abc`), `chinl272k6-art` (`904dcc0`), `DoHoangSon2005` (`d08b6cf`) và `DuckTrun` (`7558e49`, `8cb0495`).
- [x] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - *Minh chứng:* Kiểm tra `git status` và `git log` trên nhánh `nhom04-66httt2` chỉ chứa các tệp hợp lệ của nhóm trong `nhom04-66httt2/`.
