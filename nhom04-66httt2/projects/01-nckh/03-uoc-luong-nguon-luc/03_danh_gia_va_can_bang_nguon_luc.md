# 03. Đánh Giá Nguồn Lực, Cân Bằng Tải Và Tính Khả Thi Dự Án — [task03]

**Thông tin quản lý tài liệu:**

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Học phần** | Quản lý dự án Công nghệ thông tin (QLDACNTT) — Nhiệm vụ 03 (TH3) |
| **Mã / Nhóm thực hiện** | `nhom04-66httt2` (Lớp học phần: 66HTTT2) |
| **Tên đề tài NCKH** | Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản |
| **Giảng viên hướng dẫn** | TS. Đỗ Oanh Cường |
| **Kho lưu trữ & Nhánh** | `Thuyngan2006/project-qldacnttt` — nhánh `nhom04-66httt2` |
| **GitHub Project (Public)** | https://github.com/users/Thuyngan2006/projects/2 |


---

## 1. Đánh giá Capacity / Demand trước cân bằng

### 1.1. Công thức và ngưỡng đánh giá (theo TH3)

$$\text{Utilization (\%)} = \frac{\text{Tổng giờ ước lượng } E \text{ được giao}}{\text{Available Hours}} \times 100\%$$

Trong đó `Available Hours` được tính tại Mục 2 của [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) với khung `8` tuần thực hiện và `Focus Factor = 0.75` (sau khi đã trừ lịch học chính khóa, lịch thi và sinh hoạt cá nhân). Bảng ngưỡng đánh giá áp dụng thống nhất:

| Utilization | Trạng thái | Hành động quy định |
| :---: | :---: | :--- |
| `< 60%` | Dư tải | Phân thêm công việc hỗ trợ nếu hợp lý |
| `60% – 85%` | Tối ưu | Giữ kế hoạch |
| `> 85% – 100%` | Cận biên | Theo dõi sát; không giao công việc phát sinh |
| `> 100%` | Quá tải | Bắt buộc áp dụng `Resource Leveling` hoặc `Resource Smoothing` |

### 1.2. Bảng Demand trước cân bằng

**Quy ước tổng hợp dữ liệu đầu vào:** Toàn bộ **31 gói công việc WBS Cấp 3 (`1.1.1` – `1.7.4`)** trong [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) có tổng giá trị kỳ vọng cơ sở **`E = 228.83 giờ`** (chưa gồm dự phòng). Để đánh giá tải trước cân bằng một cách nhất quán từ bảng PERT, mỗi gói công việc được quy về **người phụ trách đầu mối** (tên đứng đầu trong cột `Người phụ trách` của [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md)):

| Thành viên | Available Hours (giờ) | Tổng E được giao (giờ) | Utilization (%) | Trạng thái |
| :--- | :---: | :---: | :---: | :--- |
| **Vi Thị Thúy Ngân** (`Thuyngan2006` — PM) | 60.00 | 41.35 | 68.92% | Tối ưu (`60% – 85%`) |
| **Nguyễn Linh Chi** (`chinl272k6-art` — BA) | 72.00 | 61.00 | 84.72% | Tối ưu (`60% – 85%`) |
| **Đỗ Hoàng Sơn** (`DoHoangSon2005` — Dev/QA) | 72.00 | 79.66 | **110.64%** | **Quá tải (`> 100%`)** |
| **Trần Đức Trung** (`DuckTrun` — Dev/QA) | 72.00 | 46.82 | 65.03% | Tối ưu (`60% – 85%`) |
| **Tổng cộng / Độ chênh lệch Max–Min** | **276.00** | **228.83** | **Chênh lệch: 45.61 điểm %** | **Có 01 thành viên quá tải; vượt ngưỡng chênh lệch `<= 20%`** |

**Chi tiết danh sách gói WBS đầu mối trước cân bằng (khớp 31/31 dòng tại Mục 2 của `02_bang_uoc_luong_pert_wbs.md`):**
- `Vi Thị Thúy Ngân` (**7 gói** — `41.35 giờ`): `1.1.1` (`4.17`), `1.1.2` (`6.17`), `1.2.5` (`3.17`), `1.7.1` (`9.33`), `1.7.2` (`8.17`), `1.7.3` (`6.17`), `1.7.4` (`4.17`).
- `Nguyễn Linh Chi` (**8 gói** — `61.00 giờ`): `1.1.3` (`7.33`), `1.2.1` (`6.17`), `1.2.2` (`8.33`), `1.2.3` (`6.17`), `1.3.4` (`8.17`), `1.4.5` (`9.33`), `1.5.1` (`9.33`), `1.6.2` (`6.17`).
- `Đỗ Hoàng Sơn` (**10 gói** — `79.66 giờ`): `1.1.4` (`7.17`), `1.3.1` (`6.17`), `1.3.2` (`8.17`), `1.3.3` (`7.33`), `1.4.1` (`7.33`), `1.4.2` (`10.33`), `1.4.3` (`9.33`), `1.4.4` (`8.17`), `1.6.3` (`8.33`), `1.6.4` (`7.33`).
- `Trần Đức Trung` (**6 gói** — `46.82 giờ`): `1.1.5` (`6.17`), `1.2.4` (`7.33`), `1.5.2` (`8.33`), `1.5.3` (`11.33`), `1.5.4` (`6.33`), `1.6.1` (`7.33`).

**Nhận xét trước cân bằng:**
- `Đỗ Hoàng Sơn` đang ở mức **`110.64%`** (`79.66 giờ / 72.00 giờ`), vượt trần khả dụng `7.66 giờ` và vượt ngưỡng tối ưu `85%` (`61.20 giờ`) tới `18.46 giờ`.
- Chênh lệch `Utilization` giữa thành viên cao nhất (`110.64%`) và thấp nhất (`65.03%`) là **`45.61 điểm phần trăm`**, vượt mức khuyến nghị `<= 20 điểm phần trăm`.

---

## 2. Tiêu chí bắt buộc và phương án xử lý quá tải

### 2.1. Bốn tiêu chí bắt buộc sau cân bằng (theo TH3)

1. **Không còn thành viên nào có `Utilization > 100%`.**
2. **Chênh lệch tải tối đa khuyến nghị không quá `20 điểm phần trăm`** giữa thành viên cao nhất và thấp nhất.
3. **Mọi trường hợp quá tải đều phải ghi rõ:** nguyên nhân, kỹ thuật xử lý (`Resource Smoothing` / `Resource Leveling`), người nhận việc mới và ngày thay đổi.
4. **Không thay đổi `Acceptance Criteria` hoặc `Out-of-Scope` chỉ để giảm tải:** giữ nguyên toàn bộ tiêu chí nghiệm thu của 31 gói WBS Cấp 3 (`#1`–`#31`) và giữ nguyên quyết định từ chối phạm vi mở rộng tại Change Request `CR-01` (Issue `#32` đóng trạng thái `not_planned`).

### 2.2. Hồ sơ xử lý quá tải cho `Đỗ Hoàng Sơn` và điều tiết toàn nhóm

| Hạng mục kiểm soát | Nội dung chi tiết |
| :--- | :--- |
| **Thành viên quá tải** | **Đỗ Hoàng Sơn** (`DoHoangSon2005`) — Trước cân bằng: `79.66 giờ / 72.00 giờ = 110.64%`. |
| **Nguyên nhân quá tải** | Trong bảng ước lượng ban đầu (`02_bang_uoc_luong_pert_wbs.md`), `Đỗ Hoàng Sơn` đứng đầu mối đồng thời 10 gói trải dài từ thiết kế kiến trúc/CSDL (`1.3.1`–`1.3.3`), toàn bộ lõi lập trình ứng dụng (`1.4.1`–`1.4.4`) đến thực thi kiểm thử và sửa lỗi (`1.6.3`–`1.6.4`), khiến tổng giờ kỳ vọng vượt quỹ `72.00 giờ` khả dụng thực tế (sau khi trừ lịch học/thi với `Focus Factor = 0.75`). |
| **Kỹ thuật xử lý áp dụng** | **1) Resource Smoothing (chủ đạo):** Điều chuyển đầu mối thực hiện giữa các thành viên để giữ nguyên các mốc nghiệm thu chính (`SP-01` – `SP-06`):<br>• Chuyển 3 gói `1.3.2` (`8.17h`), `1.4.3` (`9.33h`), `1.4.4` (`8.17h`) — tổng `25.67h` — từ `Đỗ Hoàng Sơn` sang `Trần Đức Trung` (phù hợp vai trò thiết kế kiến trúc luồng dự báo, ngân sách và cảnh báo tại Mục 3 của `01_co_cau_va_nang_luc_nguon_luc.md` và `02_bang_anh_xa_wbs_issues.md`).<br>• Chuyển gói `1.5.4` (`6.33h` — vận hành kịch bản thực nghiệm tái lập) từ `Trần Đức Trung` sang `Đỗ Hoàng Sơn` nhằm kiểm chứng chéo độc lập với người cài đặt thuật toán (`1.5.3` — Trung) và khớp phân công tại `01` Mục 3 & `02_bang_anh_xa`.<br>• Chuyển gói `1.1.5` (`6.17h` — lập ma trận RACI & quy trình kiểm soát thay đổi phạm vi) từ `Trần Đức Trung` sang `Vi Thị Thúy Ngân` (`PM` vốn giữ vai trò `A` ở `1.1.5` theo `04_raci_va_kiem_soat_pham_vi.md`, có mức kỹ năng BA/Tài liệu `4/5` trong Skill Matrix).<br>**2) Resource Leveling (bổ trợ theo lịch tuần):** Giãn nhẹ `Start Date` / `Target Date` trên GitHub Projects đối với các gói có độ bất định cao hoặc nối tiếp nhau (`1.5.3` có $\sigma = 1.67$, `1.6.3`, `1.6.4`) để không trùng cao điểm tuần giữa luồng phát triển ứng dụng (`1.4.x`) và thực nghiệm dự báo (`1.5.x`). |
| **Người nhận việc mới** | • **Trần Đức Trung** (`DuckTrun`) nhận đầu mối: `1.3.2`, `1.4.3`, `1.4.4`.<br>• **Đỗ Hoàng Sơn** (`DoHoangSon2005`) nhận đầu mối: `1.5.4`.<br>• **Vi Thị Thúy Ngân** (`Thuyngan2006`) nhận đầu mối: `1.1.5`. |
| **Ngày thay đổi** | **`2026-12-14`** (ngày chốt phương án cân bằng tải Task 03 và làm căn cứ cập nhật GitHub Projects). |
| **Kiểm soát phạm vi & chất lượng** | Không cắt giảm tính năng `In-Scope`, không hạ tiêu chí nghiệm thu của bất kỳ Issue nào; các thành viên chuyển giao vẫn giữ vai trò phối hợp/rà soát (`C`) theo RACI. |

---

## 3. Bảng trước / sau cân bằng và phân công sau điều chỉnh

### 3.1. Bảng so sánh trước / sau cân bằng (theo mẫu Mục 10.3 TH3)

| Thành viên | Utilization trước | Utilization sau | Giờ điều chuyển | Cách xử lý |
| :--- | :---: | :---: | :---: | :--- |
| **Vi Thị Thúy Ngân** (`Thuyngan2006`) | 68.92% | **79.20%** | `+6.17 giờ` (`41.35h → 47.52h`) | **Resource Smoothing:** tiếp nhận đầu mối `1.1.5` (`+6.17h`) từ `Trần Đức Trung`; đạt ngưỡng Tối ưu (`<= 51.00h` ở mức `85%`) |
| **Nguyễn Linh Chi** (`chinl272k6-art`) | 84.72% | **84.72%** | `0.00 giờ` (`61.00h → 61.00h`) | Giữ nguyên 8 gói đầu mối hiện tại (`<= 61.20h` ở mức `85%`, trạng thái Tối ưu); phối hợp `C` rà soát dữ liệu và test case |
| **Đỗ Hoàng Sơn** (`DoHoangSon2005`) | **110.64%** | **83.78%** | `-19.34 giờ` (`79.66h → 60.32h`) | **Resource Smoothing + Leveling:** chuyển `1.3.2` (`8.17h`), `1.4.3` (`9.33h`), `1.4.4` (`8.17h`) sang `Trần Đức Trung` (`-25.67h`); nhận `1.5.4` (`+6.33h`) từ `Trần Đức Trung`; giãn mốc tuần cho `1.6.3–1.6.4` |
| **Trần Đức Trung** (`DuckTrun`) | 65.03% | **83.32%** | `+13.17 giờ` (`46.82h → 59.99h`) | **Resource Smoothing + Leveling:** nhận `1.3.2`, `1.4.3`, `1.4.4` (`+25.67h`) từ `Đỗ Hoàng Sơn`; chuyển `1.5.4` (`-6.33h`) sang `Đỗ Hoàng Sơn` và `1.1.5` (`-6.17h`) sang `Vi Thị Thúy Ngân`; giãn mốc cho `1.5.3` ($\sigma = 1.67$) |
| **Tổng / Chênh lệch Max–Min** | **45.61 điểm %** | **5.52 điểm %** | **Cân bằng `0.00 giờ`** (`228.83h → 228.83h`) | **4/4 thành viên đạt vùng Tối ưu (`60% – 85%`); 0 người quá tải; chênh lệch `5.52% <= 20%`** |

### 3.2. Kiểm tra đối chiếu với Contingency Reserve (`15%`)

- **Tổng nỗ lực kỳ vọng sau cân bằng:** `47.52 + 61.00 + 60.32 + 59.99 = 228.83 giờ` (khớp 100% tổng `E` của 31 dòng trong `02_bang_uoc_luong_pert_wbs.md`).
- **Dự phòng rủi ro tách riêng (`Contingency Reserve 15%`):** `34.32 giờ` (tổng kế hoạch tạm tính = **`263.15 giờ`**).
- **Khả năng hấp thụ dự phòng của toàn nhóm:** Tổng `Available Hours = 276.00 giờ`. Nếu toàn bộ phần dự phòng `34.32 giờ` được sử dụng cho các rủi ro/sai lệch phát sinh, mức sử dụng tổng quỹ giờ toàn nhóm là `263.15 / 276.00 = 95.34% <= 100%`, vẫn còn biên an toàn **`12.85 giờ`**.

### 3.3. Danh mục gói WBS đầu mối sau cân bằng

| Thành viên (GitHub) | Vai trò | Số gói | Danh sách mã WBS Cấp 3 sau cân bằng | Tổng E (giờ) | Available Hours | Utilization sau | Trạng thái |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| `Thuyngan2006` | PM | 8 | `1.1.1`, `1.1.2`, **`1.1.5`**, `1.2.5`, `1.7.1`, `1.7.2`, `1.7.3`, `1.7.4` | 47.52 | 60.00 | 79.20% | Tối ưu |
| `chinl272k6-art` | BA | 8 | `1.1.3`, `1.2.1`, `1.2.2`, `1.2.3`, `1.3.4`, `1.4.5`, `1.5.1`, `1.6.2` | 61.00 | 72.00 | 84.72% | Tối ưu |
| `DoHoangSon2005` | Dev/QA | 8 | `1.1.4`, `1.3.1`, `1.3.3`, `1.4.1`, `1.4.2`, **`1.5.4`**, `1.6.3`, `1.6.4` | 60.32 | 72.00 | 83.78% | Tối ưu |
| `DuckTrun` | Dev/QA | 7 | `1.2.4`, **`1.3.2`**, **`1.4.3`**, **`1.4.4`**, `1.5.2`, `1.5.3`, `1.6.1` | 59.99 | 72.00 | 83.32% | Tối ưu |
| **Tổng cộng** | — | **31** | **31/31 gói WBS Cấp 3 (`In-Scope`)** | **228.83** | **276.00** | **82.91% TB** | **Đạt chuẩn TH3** |

---

## 4. Xử lý Skill Gap, SPOF và phối hợp theo RACI

Dựa trên bảng `Skill Matrix` và phân tích `Skill Gap` / `SPOF` tại Mục 4 của [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) cùng ma trận RACI tại [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md), phương án phối hợp sau cân bằng được chốt như sau:

| Điểm rủi ro / Skill Gap | Gói WBS tác động | Đầu mối (`R`) sau cân bằng | Người dự phòng (`Backup` / `C`) | Biện pháp kiểm soát thực thi |
| :--- | :--- | :--- | :--- | :--- |
| **SPOF 1 — Chuỗi thời gian, cài đặt dự báo & sai số** | `1.2.4`, `1.5.2`, `1.5.3` ($\sigma = 1.67$), `1.6.1` | `Trần Đức Trung` | `Đỗ Hoàng Sơn` | Giữ phạm vi chỉ gồm 3 phương pháp đơn giản (`SMA`, `WMA`, `SES`); tách riêng người chạy kiểm chứng tái lập (`1.5.4` — Sơn) để `Backup` nắm sẵn quy trình chạy và định dạng dữ liệu. |
| **SPOF 2 — CSDL, lõi ứng dụng & kiểm thử hồi quy** | `1.3.3`, `1.4.1`, `1.4.2`, `1.6.3`, `1.6.4` | `Đỗ Hoàng Sơn` | `Trần Đức Trung` | Chốt sớm ERD (`1.3.3`) và kiến trúc kết nối (`1.3.2`); đồng bộ mã nguồn thường xuyên trên nhánh `nhom04-66httt2`; ghép cặp `Pair Work` ở các gói tích hợp và sửa lỗi (`1.6.4`). |
| **SPOF 3 — Đặc tả nghiệp vụ, dữ liệu đầu vào & test case** | `1.2.1`–`1.2.3`, `1.5.1`, `1.6.2` | `Nguyễn Linh Chi` | `Vi Thị Thúy Ngân` | Dùng khung đặc tả chuẩn (`01_dac_ta_bai_toan_du_bao_chi_tieu.md`) và danh mục mặc định từ sớm; `PM` rà soát tiến độ ở từng Milestone. |
| **Skill Gap — Đồng bộ giữa UI/biểu đồ với mô-đun dự báo & ngân sách** | `1.3.2`, `1.3.4`, `1.4.3`–`1.4.5`, `1.5.1` | `Trung`, `Chi`, `Sơn` | Rà soát chéo 3 bên | `10–12 giờ` tự học/làm quen đã được tính sẵn trong `M` và `P` của PERT (`01` Mục 4.1); thực hiện họp ngắn chốt schema dữ liệu (`period`, `total_expense`, `budget`) ngay ở giai đoạn `1.3`. |

---

## 5. Đánh giá tính khả thi (5 câu hỏi bắt buộc — Mục 10.4 TH3)

### Câu 1: Dataset có nguồn tải hợp pháp, giấy phép phù hợp không?
- **Kết luận:** **Có — Khả thi và hợp pháp.**
- **Minh chứng cụ thể:**
  - Theo [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) (Mục 5 — bảng RBS nhóm `Phần mềm, API & dữ liệu`) và [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) (gói `1.5.1` — Issue `#20`), dữ liệu thử nghiệm đến từ **khảo sát chi tiêu sinh viên ẩn danh/tình nguyện** do nhóm thu thập trực tiếp hoặc **bộ dữ liệu mô phỏng có kiểm soát / nguồn công khai có giấy phép sử dụng rõ ràng** (không thu thập thông tin định danh nhạy cảm và không kết nối trái phép API ngân hàng/ví điện tử — đã loại trừ tại Mục 5 của [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md)).
  - Quy tắc kiểm soát dữ liệu và ghi rõ nguồn gốc, quyền sử dụng được yêu cầu trực tiếp trong cột `Cảnh báo và kiểm soát ước lượng` tại [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) (Mục 6 — dòng `Rủi ro dữ liệu`).

### Câu 2: Số bản ghi đã gán nhãn có phù hợp thời gian không?
- **Kết luận:** **Có — Phù hợp với khung thời gian và phương pháp nghiên cứu.**
- **Minh chứng cụ thể:**
  - Theo [01_dac_ta_bai_toan_du_bao_chi_tieu.md](../04-phan-tich-yeu-cau/01_dac_ta_bai_toan_du_bao_chi_tieu.md) (Mục 1.2 và Mục 2.1), bài toán dự báo chỉ sử dụng **3 phương pháp chuỗi thời gian đơn giản** (`SMA`, `WMA`, `SES`) trên chuỗi dữ liệu tổng hợp theo tháng (`period`, `total_expense`, `transaction_count`, `budget`), không phải bài toán Deep Learning cần hàng trăm nghìn mẫu gán nhãn thủ công (đã loại trừ ở Mục 5 của [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md)).
  - Quỹ nỗ lực dành riêng cho khâu chuẩn bị, làm sạch và chuẩn hóa chuỗi thời gian tại [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) là **`17.66 giờ`** cho 2 gói `1.5.1` (`Issue #20`, `E = 9.33h`) và `1.5.2` (`Issue #21`, `E = 8.33h`), đủ để thu thập/tổng hợp, kiểm tra khuyết thiếu và chia tập `train/test` hoặc `rolling window` trong khung thời gian dự án.

### Câu 3: GPU/VRAM/RAM có đủ cho huấn luyện thử nghiệm không?
- **Kết luận:** **Hoàn toàn đủ.**
- **Minh chứng cụ thể:**
  - Theo [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) (Mục 5 — dòng `Hạ tầng & thiết bị`) và [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) (Mục 5.1 — dòng `Compute`), nhóm có sẵn **04 laptop cá nhân** của 4 thành viên.
  - Vì phạm vi dự báo chỉ gồm `SMA`, `WMA`, `SES` (`01_dac_ta_bai_toan_du_bao_chi_tieu.md`, Mục 1.2 & Mục 3) và ứng dụng web/cơ sở dữ liệu cục bộ quy mô NCKH (`1.3.1` — Issue `#11`), toàn bộ quá trình phát triển và chạy thực nghiệm chỉ cần **CPU và RAM phổ thông** của máy cá nhân, **không yêu cầu GPU/VRAM chuyên dụng**.

### Câu 4: API/Hosting có nằm trong ngân sách không?
- **Kết luận:** **Có — Nằm hoàn toàn trong ngân sách dự kiến (`0 VNĐ` phần mềm/API/Hosting).**
- **Minh chứng cụ thể:**
  - Theo [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) (Mục 5 — bảng RBS) và [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) (Mục 5.1 & 5.2), toàn bộ công cụ phát triển, lưu trữ mã nguồn và chạy thử nghiệm (`VS Code`, `Git/GitHub`, `GitHub Projects`, thư viện Python/biểu đồ mã nguồn mở) đều sử dụng **gói miễn phí / mã nguồn mở (`0 VNĐ`)**; demo vận hành trên môi trường cục bộ, không thuê Hosting/API trả phí.
  - Các yêu cầu tích hợp API ngoài như Open Banking, OCR hay gửi cảnh báo qua Zalo/SMS đã bị loại trừ ở `Out-of-Scope` (`02_tuyen_bo_pham_vi.md`, Mục 5) và từ chối chính thức tại `CR-01` (Issue `#32` đóng `not_planned`, [03_phan_cong_va_can_bang_tai.md](../02-github-projects/03_phan_cong_va_can_bang_tai.md) Mục c). Chi phí tiền mặt dự kiến duy nhất trong dự toán là `150.000 VNĐ` cho khảo sát/in ấn hồ sơ nếu cần (`02_bang_uoc_luong_pert_wbs.md`, Mục 5.2), hoàn toàn trong khả năng chi trả của nhóm (chi phí nhân công quy đổi `11.441.500 VNĐ` chỉ mang tính giả định thực hành lập dự toán).

### Câu 5: Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?
- **Kết luận:** **Có đầy đủ phương án dự phòng không phát sinh chi phí.**
- **Minh chứng cụ thể:**
  - Theo [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) (Mục 5) và [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) (Mục 5.1 — cột `Phương án thay thế`):
    1. *Về môi trường chạy thử nghiệm (`Compute`):* Nếu sử dụng Google Colab/Kaggle bị giới hạn quota phiên chạy miễn phí, chuyển ngay về chạy trực tiếp trên CPU laptop cá nhân của 4 thành viên (các thuật toán `SMA`, `WMA`, `SES` chạy cục bộ trong vài giây).
    2. *Về lưu trữ & triển khai demo (`Tooling / Hosting`):* Chạy demo trực tiếp trên môi trường cục bộ (`localhost`) hoặc dùng `GitHub Pages` cho giao diện tĩnh; sao lưu cục bộ kết hợp kho `Thuyngan2006/project-qldacnttt`.
    3. *Về dữ liệu thử nghiệm (`Data`):* Nếu dữ liệu khảo sát sinh viên thực tế bị thiếu chu kỳ liên tục hoặc không đủ độ dài chuỗi thời gian, chuyển sang bổ sung bộ dữ liệu mô phỏng có kiểm soát dựa trên đặc điểm chi tiêu sinh viên đã chuẩn hóa (`03_wbs_phan_ra_cong_viec.md`, gói `1.5.1`).

---

## 6. Kế hoạch đồng bộ lên GitHub Projects & Kiểm soát phạm vi (Bước 5 TH3)

Sau khi thống nhất phương án cân bằng tải tại tài liệu này, nhóm thực hiện đồng bộ ngược lên GitHub Projects (https://github.com/users/Thuyngan2006/projects/2) theo đúng quy định tại Mục 11 của đề bài TH3 và Mục 7 của [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md):

1. **Cập nhật `Estimate` cho 100% các Issue WBS Cấp 3 (`#1` – `#31`):**
   - Dùng giá trị `E` từ `02_bang_uoc_luong_pert_wbs.md` (bảng PERT giữ `2` chữ số thập phân; nếu trường `Estimate` trên GitHub Project dùng số nguyên giờ, áp dụng quy tắc làm tròn thống nhất của nhóm và giữ nguyên giá trị gốc trong bảng PERT).
2. **Cập nhật `Assignee` và bình luận ghi nhận cho các gói điều chuyển đầu mối (`2026-12-14`):**
   - `WBS 1.1.5` *(lưu ý rà soát lại số Issue giữa `#5` ở `02_bang_uoc_luong_pert_wbs.md` và `#6` ở `02_bang_anh_xa_wbs_issues.md` để đồng bộ đúng Issue)*: `DuckTrun` → `Thuyngan2006` (`E = 6.17h`).
   - `WBS 1.3.2` (`Issue #12`): `DoHoangSon2005` → `DuckTrun` (`E = 8.17h`).
   - `WBS 1.4.3` (`Issue #17`): `DoHoangSon2005` → `DuckTrun` (`E = 9.33h`).
   - `WBS 1.4.4` (`Issue #18`): `DoHoangSon2005` → `DuckTrun` (`E = 8.17h`).
   - `WBS 1.5.4` (`Issue #23`): `DuckTrun` → `DoHoangSon2005` (`E = 6.33h`).
   - Trên mỗi Issue có thay đổi phân công hoặc lịch trình, ghi bình luận ngắn gồm đủ 4 thông tin: **(i) lý do điều chỉnh (cân bằng tải TH3), (ii) `E` trước/sau (hoặc mốc ngày trước/sau), (iii) người phụ trách mới, (iv) ngày cập nhật `2026-12-14`**.
3. **Cập nhật `Start Date` / `Target Date` theo `Resource Leveling`:**
   - Rà soát lại mốc ngày các gói `1.5.3` (`Issue #22`), `1.6.3` (`Issue #26`), `1.6.4` (`Issue #27`) để phản ánh vùng đệm rủi ro ($\sigma = 1.33\text{–}1.67$) mà không làm trễ mốc nghiệm thu cuối (`1.7.4` — `Issue #31`).
4. **Hạng mục cần đồng bộ tiếp trong bộ hồ sơ TH3 (lưu ý nội bộ):**
   - Cập nhật lại [04_checklist_kiem_tra_uoc_luong.md](./04_checklist_kiem_tra_uoc_luong.md) (xử lý phần chưa đồng bộ với số liệu mới của `01`, `02`, `03` gồm `31` gói, `228.83h`, `Available Hours = 276.00h`, dự phòng `34.32h`).
   - Đồng bộ cột `Người phụ trách` trong [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) và `Assignee` / `Estimate` trong [02_bang_anh_xa_wbs_issues.md](../02-github-projects/02_bang_anh_xa_wbs_issues.md) sau khi nhóm hoàn tất cập nhật trên GitHub Projects.
