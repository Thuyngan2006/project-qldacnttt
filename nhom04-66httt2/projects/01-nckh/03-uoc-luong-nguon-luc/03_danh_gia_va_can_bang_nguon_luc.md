# 03. Đánh Giá Nguồn Lực, Cân Bằng Tải Và Kiểm Soát Phạm Vi Liên Quan

- **Học phần:** Quản lý dự án Công nghệ thông tin (QLDACNTT) — Nhiệm vụ 03
- **Tên đề tài NCKH:** Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản
- **Nhóm thực hiện:** `nhom04-66httt2` (Lớp học phần: 66HTTT2 — GVHD: TS. Đỗ Oanh Cường)
- **Căn cứ đối chiếu:** `01_co_cau_va_nang_luc_nguon_luc.md`, `02_bang_uoc_luong_pert_wbs.md`, `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md` và `04_raci_va_kiem_soat_pham_vi.md`

---

## 1. Đánh Giá Cân Bằng Tải & `Utilization (%)` (Demand vs. Capacity)

Công thức tính mức độ sử dụng nguồn lực:

$$\text{Utilization (\%)} = \frac{\text{Tổng giờ ước lượng } E \text{ được giao}}{\text{Available Hours}} \times 100\%$$

### 1.1. Bảng so sánh Trước điều chỉnh và Sau điều chỉnh

_(Tổng giờ $E$ cơ sở của 29 gói WBS Cấp 3 là `216.33 giờ`; trong các gói phối hợp nhiều người, giờ $E$ được chia theo tỷ trọng vai trò chính/hỗ trợ và cân đối lại ở cột Sau cân bằng)._

| Thành viên (Vai trò)                                       |        Available Hours (h)        |  Giờ $E$ trước cân bằng (h)   |                                                       Utilization trước (%)                                                        | Phân loại trước       | Giờ $E$ sau cân bằng (h) | Utilization sau (%) | Phân loại sau        | Điều chỉnh thực hiện & căn cứ phối hợp                                                                                     |
| :--------------------------------------------------------- | :-------------------------------: | :---------------------------: | :--------------------------------------------------------------------------------------------------------------------------------: | :-------------------- | :----------------------: | :-----------------: | :------------------- | :------------------------------------------------------------------------------------------------------------------------- |
| **Vi Thị Thúy Ngân** (`PM`)                                |               63.00               |             38.33             |                                                             **60.8%**                                                              | Tối ưu (`60–85%`)     |        **47.83**         |      **75.9%**      | Tối ưu (`60–85%`)    | Nhận thêm phần biên soạn báo cáo kết quả dự báo (`1.7.1`) và rà soát nghiệm thu (`1.7.3`)                                  |
| **Nguyễn Linh Chi** (`BA`)                                 |               58.50               |             44.00             |                                                             **75.2%**                                                              | Tối ưu (`60–85%`)     |        **45.50**         |      **77.8%**      | Tối ưu (`60–85%`)    | Tăng hỗ trợ trực quan hóa biểu đồ thống kê (`1.4.5`) và soạn thảo kịch bản kiểm thử biên (`1.6.2`)                         |
| **Đỗ Hoàng Sơn** (`Dev/QA`)                                |               67.50               |             73.00             |                                                             **108.1%**                                                             | **Quá tải (`>100%`)** |        **64.00**         |      **94.8%**      | Cận biên (`86–100%`) | Chuyển bớt phần giao diện/biểu đồ (`1.3.4`, `1.4.5`) cho `Chi` và giãn mốc kiểm thử/fix bug (`1.6.3`, `1.6.4`)             |
| **Trần Đức Trung** (`Dev/QA`)                              |               63.00               |             61.00             |                                                             **96.8%**                                                              | Cận biên (`86–100%`)  |        **59.00**         |      **93.7%**      | Cận biên (`86–100%`) | Chuyển bớt phần viết lời văn báo cáo (`1.7.1`) cho `Ngân`, tập trung tiền xử lý dữ liệu & mô-đun dự báo (`1.5.x`, `1.6.1`) |
| **Skill Gap — Trình bày báo cáo khoa học & kiểm thử biên** | `1.6.2`, `1.6.3`, `1.7.1`–`1.7.3` | `Ngân`, `Chi`, `Sơn`, `Trung` | Phân công đúng thế mạnh viết/tổng hợp của `Ngân` & `Chi`, kết hợp `Sơn` & `Trung` kiểm chứng công thức tính toán và kịch bản biên. |

---

## 3. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

1. **Khả thi về dữ liệu NCKH:**
   - Khảo sát chi tiêu sinh viên thực hiện ẩn danh, chuẩn hóa theo bộ danh mục sinh viên và chuỗi thời gian phù hợp với các phương pháp dự báo đơn giản.
   - _Dự phòng:_ Nếu số lượng mẫu khảo sát thực tế thu về ít hoặc thiếu chu kỳ liên tục, dùng dữ liệu mô phỏng có kiểm soát dựa trên đặc điểm chi tiêu sinh viên để bảo đảm đánh giá được độ chính xác các phương pháp dự báo.
2. **Khả thi về hạ tầng & phần mềm:**
   - Các phương pháp dự báo đơn giản chạy nhẹ trên CPU laptop cá nhân của 4 thành viên (`RAM 8–16 GB`, `SSD`), sử dụng công cụ và thư viện miễn phí/mã nguồn mở (`VS Code`, `Git/GitHub`, `draw.io`, thư viện phân tích/dự báo), không phụ thuộc GPU trả phí hay Open Banking API.
3. **Khả thi về ngân sách:**
   - Chi phí phần mềm/hạ tầng vận hành thực tế là `0 VNĐ`; chi phí phát sinh (nếu có khảo sát/in ấn hồ sơ) ở mức thấp, nằm trong khả năng chi trả của nhóm; khoản **Contingency Reserve (`15%` = `32.45 giờ` / quy đổi tương ứng)** được tách riêng để xử lý rủi ro.

---

## 4. Nguyên Tắc Kiểm Soát Sai Lệch & Đồng Bộ GitHub Projects

- **Kiểm soát phạm vi & sai lệch:** Khi cân bằng tải hoặc xử lý sai lệch tiến độ/nguồn lực, tuyệt đối không tự ý đưa hạng mục `Out-of-Scope` vào làm hoặc cắt giảm tiêu chí nghiệm thu. Nếu có đề xuất làm thay đổi phạm vi/tiến độ/nguồn lực đáng kể, ghi nhận vào **Nhật ký yêu cầu thay đổi phạm vi** (`CR-xxx`), đánh giá tác động và xin ý kiến `PM` / GVHD (`TS. Đỗ Oanh Cường`) trước khi cập nhật đường cơ sở.
- **Đồng bộ GitHub Projects (Task 02):** Cập nhật lại trường `Estimate` (khớp giá trị kỳ vọng `E` sau cân bằng tải) và `Start Date` / `Target Date` trên các `#Issue` tương ứng của `nhom04-66httt2` để đồng nhất giữa tài liệu Task 03 và bảng theo dõi trên GitHub.
- **Ghi chú cập nhật:** Hoàn thiện đánh giá cân bằng tải nguồn lực, phương án xử lý Skill Gap/SPOF và cơ chế kiểm soát phạm vi cho Nhiệm vụ 03.
  | **TỔNG / ĐỘ CHÊNH LỆCH** | **252.00** | **216.33** | **Chênh lệch: 47.3%** | Có người quá tải | **216.33** | **Chênh lệch: 18.9%** | **Đạt chuẩn (`<=100%`, `<=20%`)** | **0 thành viên `> 100%`; chênh lệch max–min giảm từ `47.3%` xuống `18.9%`** |

---

## 2. Cơ Chế Phối Hợp Theo RACI, `Skill Gap` Và `Single Point of Failure (SPOF)`

### 2.1. Trách nhiệm phối hợp khi điều chuyển và theo dõi nguồn lực

- **Vi Thị Thúy Ngân (`PM`):** Chốt phương án cân bằng tải, duyệt điều chỉnh mốc/phân công khi có sai lệch tiến độ hoặc nguồn lực, chủ trì xem xét đề xuất thay đổi phạm vi (`CR-xxx`) và kiểm tra tính nhất quán cuối cùng trước khi bàn giao GVHD (`TS. Đỗ Oanh Cường`).
- **Nguyễn Linh Chi (`BA`):** Đánh giá tác động khi điều chuyển công việc có chạm tới yêu cầu nghiệp vụ thu/chi, thiết lập ngân sách, ngưỡng cảnh báo hoặc ranh giới `In-Scope` / `Out-of-Scope`.
- **Đỗ Hoàng Sơn (`Dev/QA`):** Đối chiếu điều chuyển với cây WBS, đầu ra kỹ thuật, thiết kế hệ thống/ERD/UI và kiểm thử (`SP-02`, `SP-03`, `SP-06`).
- **Trần Đức Trung (`Dev/QA`):** Theo dõi trạng thái thực tế so với WBS, ghi nhận sai lệch/đề xuất thay đổi vào Nhật ký yêu cầu thay đổi phạm vi (`CR-001`...), cập nhật ma trận trách nhiệm sau khi được duyệt và giữ đồng bộ phiên bản giữa các tài liệu.

### 2.2. Bảng xử lý `Skill Gap` và `SPOF`

| Nhóm rủi ro / điểm nghẽn                                    | Gói WBS liên quan                                       | Phụ trách chính       | Phương án khắc phục & người dự phòng (`Backup`)                                                                                                      |
| :---------------------------------------------------------- | :------------------------------------------------------ | :-------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SPOF #1 — Thuật toán dự báo & chỉ số sai số**             | `1.2.4`, `1.5.2`–`1.5.4`, `1.6.1`                       | `Trần Đức Trung`      | Gán `Đỗ Hoàng Sơn` làm **Backup**; chuẩn hóa cấu trúc đầu vào/đầu ra chuỗi thời gian và thước đo sai số từ sớm để có thể chạy chéo khi cần.          |
| **SPOF #2 — Kiến trúc/CSDL & logic cảnh báo ngân sách**     | `1.3.2`–`1.3.3`, `1.4.1`–`1.4.4`                        | `Đỗ Hoàng Sơn`        | Gán `Trần Đức Trung` làm **Backup**; lưu đầy đủ sơ đồ thiết kế, lược đồ CSDL và mã nguồn trên nhánh `nhom04-66httt2`.                                |
| **Skill Gap — Độ bất định cao ở cài đặt dự báo & tích hợp** | `1.5.3`, `1.6.3`, `1.6.4` ($\sigma = 1.33\text{–}1.67$) | `Trung`, `Chi`, `Sơn` | Dùng bộ dữ liệu chuẩn hóa kiểm thử song song trong lúc hoàn thiện dữ liệu thực tế; thực hiện `Pair Work` khi ghép mô-đun dự báo và kiểm thử hồi quy. |
