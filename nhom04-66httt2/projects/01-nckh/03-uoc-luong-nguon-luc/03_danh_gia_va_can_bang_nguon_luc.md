# 03. Đánh Giá Nguồn Lực, Cân Bằng Tải Và Tính Khả Thi Dự Án — [task03]

- **Học phần:** Quản lý dự án Công nghệ thông tin (QLDACNTT) — Nhiệm vụ 03
- **Nhóm thực hiện:** `nhom04-66httt2` (Lớp học phần: 66HTTT2 — GVHD: TS. Đỗ Oanh Cường)
- **Tên đề tài NCKH:** Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản
- **Căn cứ đối chiếu:** `01_co_cau_va_nang_luc_nguon_luc.md`, `02_bang_uoc_luong_pert_wbs.md`, `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md` và `02_bang_anh_xa_wbs_issues.md`

---

## 1. Đánh Giá Demand vs. Capacity Và Cân Bằng Tải (`Utilization %`)

Công thức tính mức độ sử dụng nguồn lực:

$$\text{Utilization (\%)} = \frac{\text{Tổng giờ } E \text{ được giao}}{\text{Available Hours}} \times 100\%$$

Ngưỡng đánh giá chuẩn của TH3:
- `< 60%`: **Dư tải** *(xem xét phân thêm công việc hỗ trợ)*
- `60% – 85%`: **Tối ưu** *(giữ nguyên kế hoạch)*
- `> 85% – 100%`: **Cận biên** *(theo dõi sát, không giao thêm việc phát sinh)*
- `> 100%`: **Quá tải** *(bắt buộc điều chỉnh bằng Resource Leveling hoặc Resource Smoothing)*

### 1.1. Bảng đối chiếu Demand Trước cân bằng và Sau cân bằng (31 gói — 228.83 giờ)

*(Quỹ `Available Hours` lấy đồng nhất từ `01_co_cau_va_nang_luc_nguon_luc.md`: 8 tuần × giờ rảnh/tuần × `Focus Factor 0.75`. Bảng Trước cân bằng phản ánh đúng số gói phân công ban đầu ở TH2 quy đổi theo giờ PERT `E` tại `02_bang_uoc_luong_pert_wbs.md`.)*

| Thành viên (GitHub & Vai trò) | Available Hours (h) | Số gói trước | Giờ $E$ trước (h) | Utilization trước (%) | Trạng thái trước | Số gói sau | Giờ $E$ sau (h) | Utilization sau (%) | Trạng thái sau |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| **Vi Thị Thúy Ngân** (`Thuyngan2006` – PM) | `60.00` | 4 | `22.67` | **37.78%** | **Dư tải (`<60%`)** | 8 | **`47.67`** | **79.44%** | **Tối ưu (`60–85%`)** |
| **Nguyễn Linh Chi** (`chinl272k6-art` – BA) | `72.00` | 9 | `61.00` | **84.72%** | Tối ưu (`60–85%`) | 8 | **`60.00`** | **83.33%** | **Tối ưu (`60–85%`)** |
| **Đỗ Hoàng Sơn** (`DoHoangSon2005` – Dev/QA) | `72.00` | 8 | `62.33` | **86.57%** | Cận biên (`>85%–100%`) | 8 | **`63.17`** | **87.73%** | Cận biên nhẹ (`<=100%`) |
| **Trần Đức Trung** (`DuckTrun` – Dev/QA) | `72.00` | 10 | `82.83` | **115.05%** | **Quá tải (`>100%`)** | 7 | **`58.00`** | **80.56%** | **Tối ưu (`60–85%`)** |
| **Tổng / Chênh lệch Max–Min** | **`276.00`** | **31** | **`228.83`** | **Lệch `77.27%`** | **Có 1 người quá tải (`>100%`)** | **31** | **`228.83`** | **Lệch `8.29%`** | **0 quá tải; lệch `<= 20%`** |

*(Ghi chú số học: Cộng từng dòng giá trị làm tròn `47.67 + 60.00 + 63.17 + 58.00 = 228.84h`, chênh `0.01h` do làm tròn 2 chữ số thập phân từ giá trị lẻ `.1667`/`.3333`; tổng chính xác là `228.83h`.)*

### 1.2. Chi tiết điều chỉnh bằng kỹ thuật Resource Smoothing

- **Nguyên nhân quá tải trước cân bằng:** Ở phân công sơ bộ của TH2, khối kỹ thuật/thuật toán và báo cáo dự báo dồn vào `DuckTrun` (`10` gói, tổng `82.83h` = `115.05%` `Available Hours`), trong khi `Thuyngan2006` mới nhận `4` gói (`22.67h` = `37.78%`), tạo độ lệch tải lên tới `77.27 điểm %`.
- **Kỹ thuật áp dụng:** Sử dụng **`Resource Smoothing`** (giữ nguyên mốc tổng thể 8 tuần và các ngày kết thúc giai đoạn trọng yếu, không cắt giảm tiêu chí nghiệm thu hay phạm vi `In-Scope`, điều chuyển người chịu trách nhiệm chính `R` giữa các thành viên theo năng lực thực tế, ngày hiệu lực điều chỉnh: **`2026-12-14`**):

| Mã WBS | Issue | Tên gói công việc | Giờ $E$ (h) | Trước điều chỉnh | Sau điều chỉnh | Lý do & tính hợp lý chuyên môn |
| :--- | :---: | :--- | :---: | :--- | :--- | :--- |
| `1.2.5` | `#10` | Rà soát và phê duyệt nội bộ tài liệu đặc tả yêu cầu | `3.17` | `chinl272k6-art` | **`Thuyngan2006`** | Khớp vai trò `A` của PM trong RACI; BA tập trung hoàn thiện nội dung SRS |
| `1.5.4` | `#23` | Vận hành kịch bản thực nghiệm tái lập được và xuất kết quả dự báo | `6.33` | `DoHoangSon2005` | **`Thuyngan2006`** | PM trực tiếp chạy kiểm chứng tính tái lập trên kịch bản của `DuckTrun`, xóa SPOF dự báo |
| `1.7.1` | `#28` | Biên soạn Báo cáo đánh giá độ chính xác các phương pháp dự báo | `9.33` | `DuckTrun` | **`Thuyngan2006`** | Tách phần biên soạn báo cáo khỏi `DuckTrun` (giảm quá tải); `DuckTrun` bàn giao số liệu `1.6.1` |
| `1.7.3` | `#30` | Hoàn thiện hồ sơ kiểm thử, biên bản nghiệm thu nội bộ và slide | `6.17` | `chinl272k6-art` | **`Thuyngan2006`** | PM chủ trì tổng hợp nghiệm thu nội bộ (`SP-06`) & điều phối slide bảo vệ |
| `1.3.2` | `#12` | Thiết kế kiến trúc hệ thống và luồng kết nối dữ liệu dự báo | `8.17` | `DuckTrun` | **`DoHoangSon2005`** | Khớp đúng phân công `A/R` trong `04_raci_va_kiem_soat_pham_vi.md` |
| `1.6.3` | `#26` | Thực thi kiểm thử ứng dụng, kiểm chứng công thức ngân sách – cảnh báo – dự báo | `8.33` | `DoHoangSon2005` | **`chinl272k6-art`** | BA vừa thiết kế bộ Test Cases (`1.6.2`) nên trực tiếp chạy kiểm thử độc lập với người code |
| `1.6.4` | `#27` | Khắc phục lỗi phát sinh và kiểm thử hồi quy hoàn thiện hệ thống | `7.33` | `DuckTrun` | **`DoHoangSon2005`** | Dev phụ trách khung ứng dụng & CSDL (`1.4.1`, `1.4.2`, `1.4.5`) trực tiếp sửa lỗi và test hồi quy |

- **Kết quả đạt được sau cân bằng:**
  - `DuckTrun` giảm từ `115.05%` (Quá tải) xuống **`80.56%`** (Tối ưu), tập trung sâu vào logic ngân sách/cảnh báo (`1.4.3`, `1.4.4`), tiền xử lý & cài đặt dự báo (`1.5.2`, `1.5.3`) và tính sai số (`1.6.1`).
  - `Thuyngan2006` tăng từ `37.78%` lên **`79.44%`** (Tối ưu).
  - Không còn thành viên nào có `Utilization > 100%`; chênh lệch tải giữa cao nhất (`87.73%`) và thấp nhất (`79.44%`) chỉ còn **`8.29 điểm %`** (`<= 20 điểm %`).

---

## 2. Cơ Chế Phối Hợp Theo RACI, `Skill Gap` Và `SPOF`

### 2.1. Trách nhiệm phối hợp khi điều chuyển và theo dõi nguồn lực

- **Vi Thị Thúy Ngân (`Thuyngan2006` – PM):** Chốt phương án cân bằng tải, duyệt điều chỉnh mốc/phân công khi có sai lệch, trực tiếp kiểm chứng thực nghiệm (`1.5.4`) và chủ trì viết/tổng hợp báo cáo nghiệm thu (`1.7.1`–`1.7.4`).
- **Nguyễn Linh Chi (`chinl272k6-art` – BA):** Đánh giá tác động khi điều chuyển có chạm tới yêu cầu nghiệp vụ thu/chi, ngân sách, cảnh báo hoặc ranh giới `In-Scope` / `Out-of-Scope`; chủ trì khảo sát/dữ liệu (`1.5.1`) và kiểm thử chức năng (`1.6.2`, `1.6.3`).
- **Đỗ Hoàng Sơn (`DoHoangSon2005` – Dev/QA):** Bảo đảm nhất quán từ kiến trúc/ERD (`1.3.1`–`1.3.3`) đến code ứng dụng (`1.4.1`, `1.4.2`, `1.4.5`) và sửa lỗi hồi quy (`1.6.4`).
- **Trần Đức Trung (`DuckTrun` – Dev/QA):** Theo dõi trạng thái thực tế so với WBS, duy trì Nhật ký Change Request (`CR-01`), chịu trách nhiệm kỹ thuật mũi nhọn cho mô-đun ngân sách/cảnh báo (`1.4.3`, `1.4.4`) và thuật toán/sai số dự báo (`1.5.2`, `1.5.3`, `1.6.1`).

### 2.2. Bảng xử lý `Skill Gap` và `Single Point of Failure (SPOF)`

| Nhóm rủi ro / điểm nghẽn | Gói WBS liên quan | Phụ trách chính (`R`) | Phương án khắc phục & người dự phòng (`Backup`) |
| :--- | :--- | :---: | :--- |
| **SPOF #1 — Thuật toán dự báo & chỉ số sai số** | `1.2.4`, `1.5.2`, `1.5.3`, `1.6.1` | `DuckTrun` | Bố trí `DoHoangSon2005` làm **Backup**; `Thuyngan2006` chạy kiểm chứng lại kịch bản thực nghiệm ở `1.5.4` (`Pair Work`); chuẩn hóa sớm cấu trúc chuỗi thời gian và công thức `MAE`, `RMSE`, `MAPE`. |
| **SPOF #2 — Kiến trúc/CSDL & khung ứng dụng** | `1.3.2`–`1.3.3`, `1.4.1`, `1.4.2`, `1.4.5`, `1.6.4` | `DoHoangSon2005` | Bố trí `DuckTrun` làm **Backup**; lưu sơ đồ kiến trúc, ERD và mã nguồn thường xuyên trên nhánh `nhom04-66httt2`; tách kiểm thử độc lập (`1.6.3`) sang `chinl272k6-art`. |
| **SPOF #3 — Đặc tả nghiệp vụ, dữ liệu & Test Cases** | `1.2.1`–`1.2.3`, `1.5.1`, `1.6.2`, `1.6.3` | `chinl272k6-art` | Chuyển `1.2.5` (duyệt SRS) và `1.7.3` (nghiệm thu) sang `Thuyngan2006`; dùng biểu mẫu danh mục thu/chi chuẩn hóa sớm. |
| **Skill Gap — Độ bất định cao ở cài đặt dự báo & tích hợp** | `1.5.3` ($\sigma=1.67$), `1.4.2`–`1.4.5`, `1.6.3`–`1.6.4` | `DuckTrun`, `DoHoangSon2005`, `chinl272k6-art` | Đã cộng sẵn `10–12h` học/thử nghiệm vào giá trị `M` và `P` của PERT; dùng bộ dữ liệu mô phỏng chuẩn hóa kiểm thử song song trong khi thu thập khảo sát thật. |

---

## 3. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách (5 Câu Hỏi Mục 10.4 TH3)

1. **Dataset có nguồn tải hợp pháp, giấy phép phù hợp không?**
   - **Khả thi có điều kiện kiểm soát:** Dữ liệu thử nghiệm ở gói `1.5.1` (`Issue #20`) sử dụng dữ liệu khảo sát thu – chi sinh viên tự nguyện, ẩn danh hoàn toàn thông tin định danh cá nhân (không thu thập tên, số tài khoản ngân hàng thật), kết hợp bộ dữ liệu mô phỏng nội bộ do nhóm tự sinh theo quy luật chi tiêu sinh viên nên không vi phạm bản quyền hay quyền riêng tư.
2. **Số bản ghi đã gán nhãn/chuẩn hóa có phù hợp với quỹ thời gian không?**
   - **Khả thi:** Bài toán của đề tài dự báo trên chuỗi thời gian tổng chi tiêu theo kỳ (ngày/tuần/tháng) với quy mô `~50–150` chuỗi/bản ghi khảo sát theo danh mục chuẩn (không phải bài toán gán nhãn hàng chục nghìn ảnh hay văn bản cho Deep Learning). Quỹ giờ `9.33h` ở `1.5.1` (`Issue #20`) và `8.33h` ở `1.5.2` (`Issue #21`) đủ để thu thập, làm sạch và chuẩn hóa chuỗi đầu vào.
3. **GPU/VRAM/RAM có đủ cho chạy thử nghiệm và phát triển ứng dụng không?**
   - **Hoàn toàn đủ:** Các phương pháp dự báo đơn giản (SMA, WMA, SES, Hồi quy tuyến tính đơn giản) chỉ tính toán số học/thống kê nhẹ trên CPU, **không yêu cầu GPU/VRAM chuyên dụng**. Cả 04 laptop cá nhân của nhóm (`Core i5+/Ryzen 5+`, `RAM 8–16 GB`, ghi tại Mục 5 `01_co_cau_va_nang_luc_nguon_luc.md`) đáp ứng tốt việc chạy ứng dụng web cục bộ và thực nghiệm Python.
4. **Chi phí API/Hosting có nằm trong ngân sách của nhóm sinh viên không?**
   - **Khả thi (chi phí 0 VNĐ cho phần mềm/hạ tầng):** Nhóm **không sử dụng API trả phí** (Open Banking, LLM API trả phí đều nằm trong `Out-of-Scope` theo `02_tuyen_bo_pham_vi.md`). Công cụ lập trình, CSDL (`SQLite`/`MySQL` cục bộ) và GitHub Projects đều miễn phí; chi phí tiền mặt tối đa chỉ là `~150.000 VNĐ` (in ấn hồ sơ nếu cần), nằm trong khả năng tự chi trả của 4 sinh viên.
5. **Nếu hết hạn mức miễn phí hoặc thiếu mẫu thực tế, phương án thay thế nào đang sẵn sàng?**
   - **Đã chuẩn bị sẵn 2 phương án dự phòng:**
     - *Dự phòng dữ liệu:* Nếu số mẫu khảo sát thực tế thiếu chu kỳ liên tục hoặc bị nhiễu nặng, chuyển sang bộ dữ liệu mô phỏng có kiểm soát gắn tham số thực tế sinh viên đã phân tích ở `1.5.1`–`1.5.2`.
     - *Dự phòng hạ tầng:* Nếu một máy cá nhân gặp sự cố phần cứng hoặc cần chạy tập thử nghiệm lớn hơn, chuyển sang chạy trên máy thành viên còn lại hoặc môi trường Google Colab / Kaggle miễn phí (đồng bộ qua nhánh `nhom04-66httt2`).

---

## 4. Nguyên Tắc Kiểm Soát Sai Lệch & Đồng Bộ GitHub Projects

- **Kiểm soát phạm vi & sai lệch:** Tuyệt đối không đưa hạng mục `Out-of-Scope` (như Issue `#32` `[CR-01]` đã đóng `not_planned`) vào phạm vi thực hiện hoặc cắt giảm tiêu chí nghiệm thu để giảm tải. Mọi đề xuất thay đổi phạm vi/tiến độ/nguồn lực đều đi qua Nhật ký Change Request (`04_raci_va_kiem_soat_pham_vi.md`).
- **Đồng bộ ngược lên GitHub Projects (`https://github.com/users/Thuyngan2006/projects/2`):**
  - Cập nhật lại trường `Estimate` trên 31 Issue theo quy tắc `ROUND(E, 0)` (đã ghi rõ tại `02_bang_uoc_luong_pert_wbs.md`).
  - Cập nhật lại `Assignee` trên giao diện GitHub Issue/Project đối với 7 gói được điều chuyển ở Mục 1.2 (`#10`, `#12`, `#23`, `#26`, `#27`, `#28`, `#30`) và ghi bình luận nêu rõ lý do điều chỉnh, `E` trước/sau, người nhận mới và ngày cập nhật `2026-12-14`.
  - Đồng bộ lại bảng ánh xạ `02_bang_anh_xa_wbs_issues.md` để 100% tài liệu TH2 và TH3 khớp nhau tuyệt đối.
