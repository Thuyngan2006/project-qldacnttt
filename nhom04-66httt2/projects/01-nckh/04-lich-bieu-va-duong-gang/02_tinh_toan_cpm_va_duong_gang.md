# 01. Quan Hệ Phụ Thuộc PDM Và Quy Đổi Effort Sang Duration — [task04]

**Thông tin quản lý tài liệu:**

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Học phần** | Quản lý dự án Công nghệ thông tin (QLDACNTT) — Bài thực hành 04 (TASK 04) |
| **Nhóm thực hiện** | `nhom04-66httt2` (Lớp học phần: 66HTTT2) |
| **Tên đề tài NCKH** | Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản |
| **Giảng viên hướng dẫn** | TS. Đỗ Oanh Cường |
| **Kho lưu trữ & Nhánh** | `Thuyngan2006/project-qldacnttt` — nhánh `nhom04-66httt2` |
| **GitHub Project (Public)** | https://github.com/users/Thuyngan2006/projects/2 |
---

## 1. Quy ước lịch làm việc và công thức quy đổi Effort → Duration

### 1.1. Quy ước mốc thời gian và tuần làm việc

- **Ngày bắt đầu dự án (`t = 0`):** **`2026-12-05`** (Thứ Bảy, khớp ngày khởi tạo Issue `#1` trên GitHub Project).
- **Đơn vị thời gian thống nhất toàn mạng:** **Ngày lịch** (*calendar days*), quy ước thời điểm bắt đầu tại `t = 0` (`ES = 0` cho gói khởi đầu `1.1.1`; gói có `ES = a` và thời lượng `D` sẽ có `EF = a + D`, tương ứng khoảng ngày lịch từ `Start + a` đến hết ngày `Start + a + D - 1`).
- **Tổng số tuần thực hiện:** **`8` tuần** (`56` ngày lịch tối đa, từ `2026-12-05` đến `2027-01-29`).
- **Mốc thời hạn mục tiêu học phần (`T_mục tiêu`):** **`53` ngày lịch** (`2026-12-05` → `2027-01-26`, khớp hạn hoàn thành Milestone `1.7` trên GitHub Projects).
- **Lịch các tuần thực hiện và ảnh hưởng Tuần thi:**

| Tuần | Khoảng ngày lịch | Mốc chỉ số ngày (`t`) | Trạng thái học tập | Quỹ giờ khả dụng áp dụng |
| :---: | :---: | :---: | :--- | :--- |
| **Tuần 1** | `2026-12-05` – `2026-12-11` | `0 – 7` | Tuần học bình thường | Chuẩn (`7.50` hoặc `9.00 h/w`) |
| **Tuần 2** | `2026-12-12` – `2026-12-18` | `7 – 14` | Tuần học bình thường | Chuẩn (`7.50` hoặc `9.00 h/w`) |
| **Tuần 3** | `2026-12-19` – `2026-12-25` | `14 – 21` | Tuần học bình thường | Chuẩn (`7.50` hoặc `9.00 h/w`) |
| **Tuần 4** | `2026-12-26` – `2027-01-01` | `21 – 28` | Tuần học bình thường | Chuẩn (`7.50` hoặc `9.00 h/w`) |
| **Tuần 5** | `2027-01-02` – `2027-01-08` | `28 – 35` | Tuần học bình thường | Chuẩn (`7.50` hoặc `9.00 h/w`) |
| **Tuần 6** | **`2027-01-09` – `2027-01-15`** | **`35 – 42`** | **Tuần thi cuối kỳ dự kiến** | **Giảm còn `4.00 h/w` mỗi thành viên** |
| **Tuần 7** | `2027-01-16` – `2027-01-22` | `42 – 49` | Sau tuần thi (ôn/hoàn thiện) | Chuẩn (`7.50` hoặc `9.00 h/w`) |
| **Tuần 8** | `2027-01-23` – `2027-01-29` | `49 – 56` *(mốc `53`: `2027-01-26`)* | Tuần bảo vệ & nghiệm thu | Chuẩn (`7.50` hoặc `9.00 h/w`) |

### 1.2. Quỹ khả dụng thực tế của thành viên và công thức quy đổi

Kế thừa bảng `Available Hours` trong `01_co_cau_va_nang_luc_nguon_luc.md` (với `Focus Factor = 0.75` sau khi đã trừ lịch học chính khóa, lịch thi và sinh hoạt cá nhân):

| Thành viên | Tài khoản GitHub | Vai trò | Giờ rảnh/tuần | Focus Factor | Quỹ khả dụng tuần thường (`h/w`) | Quỹ khả dụng Tuần thi 6 (`h/w`) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Vi Thị Thúy Ngân | `Thuyngan2006` | PM | `10` | `0.75` | **`7.50`** | **`4.00`** |
| Nguyễn Linh Chi | `chinl272k6-art` | BA | `12` | `0.75` | **`9.00`** | **`4.00`** |
| Đỗ Hoàng Sơn | `DoHoangSon2005` | Dev / QA | `12` | `0.75` | **`9.00`** | **`4.00`** |
| Trần Đức Trung | `DuckTrun` | Dev / QA | `12` | `0.75` | **`9.00`** | **`4.00`** |

**Công thức quy đổi chuẩn từ Effort $E$ (giờ công PERT) sang Duration $D$ (ngày lịch):**

$$\text{Duration (tuần)} = \frac{E_{\text{gói}}}{\sum (\text{Giờ khả dụng/tuần của các thành viên trực tiếp tham gia gói đó})}$$

$$\text{Duration (ngày lịch)} = \left\lceil \text{Duration (tuần)} \times 7 \right\rceil$$

**Nguyên tắc áp dụng và truy vết dữ liệu:**
1. **Không chia cho `8h/ngày` toàn thời gian:** Toàn bộ 31 gói sử dụng quỹ giờ khả dụng thực tế (`7.50 h/w`, `9.00 h/w` hoặc `4.00 h/w` khi trùng Tuần thi 6).
2. **Nguồn `Effort E (h)`:** Lấy 100% từ bảng PERT 3 điểm mới nhất tại `02_bang_uoc_luong_pert_wbs.md` (v1.1, tổng `217.00h` trên 31 gói `In-Scope`).
3. **Nguồn `Mã WBS`, `Issue`, `Tên gói công việc`:** Ánh xạ 1–1 theo `03_wbs_phan_ra_cong_viec.md` và `02_bang_anh_xa_wbs_issues.md` (ghi chú: các gói `1.1.5`, `1.2.1`, `1.2.2`, `1.2.3` giữ đúng mã Issue thực tế `#6`, `#8`, `#5`, `#7` trên GitHub). Tuyệt đối không đưa hạng mục `Out-of-Scope` (`#32` `[CR-01]`) vào bảng.
4. **Thành viên trực tiếp tham gia gói (`Phụ trách (R)`):** Giữ nguyên đầu mối chịu trách nhiệm chính sau cân bằng tải `Resource Smoothing` của TH3 (`03_danh_gia_va_can_bang_nguon_luc.md`), đồng thời cộng dồn `Σ(Giờ khả dụng/tuần)` tại các gói có đồng thực hiện (`R + R` theo ma trận RACI `04_raci_va_kiem_soat_pham_vi.md`, `Pair Work` tại `1.4.5` & `1.5.4`, hoặc cả 4 thành viên cùng bảo vệ tại `1.7.4`).

---

## 2. Bảng ánh xạ Effort → Duration và quan hệ phụ thuộc PDM (100% WBS Cấp 3 In-Scope)

| Mã WBS | Issue | Tên gói công việc | Phụ trách (R) | Effort E (h) | Quỹ khả dụng/tuần (h/w) | Duration D (ngày) | Predecessors & Loại (FS/SS/FF, Lag) | Lý do phụ thuộc kỹ thuật |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| `1.1.1` | `#1` | Thống nhất đề tài, cập nhật danh sách nhóm và chuẩn hóa kho lưu trữ Git | `Thuyngan2006` (chính), `DoHoangSon2005`, `DuckTrun` | `6.33` | `25.50` *(7.50+9.00+9.00)* | **2** | — | Khởi đầu dự án: họp thống nhất đề tài, điền `danhsachnhom.md` và chuẩn hóa nhánh Git nhóm |
| `1.1.2` | `#2` | Xác định tổng quan dự án, mục tiêu SMART và các bên liên quan | `Thuyngan2006` | `6.00` | `7.50` | **6** | `1.1.1 (FS)` | Cần thống nhất tên đề tài, GVHD và cấu trúc kho Git trước khi viết tài liệu tổng quan và mục tiêu SMART |
| `1.1.3` | `#3` | Xây dựng Tuyên bố phạm vi dự án và chốt các tham số kỹ thuật | `chinl272k6-art` (chính), `DuckTrun` | `6.33` | `18.00` *(9.00+9.00)* | **3** | `1.1.1 (FS)` | Triển khai song song sau khi chốt đề tài (`1.1.1`) để phân định `In-Scope` / `Out-of-Scope` và các tham số cần chốt |
| `1.1.4` | `#4` | Xây dựng Cấu trúc phân rã công việc (WBS) 3 cấp và Từ điển WBS | `DoHoangSon2005` | `4.33` | `9.00` | **4** | `1.1.3 (FS)` | Phải có danh mục sản phẩm bàn giao (`SP-01`–`SP-06`) và ranh giới phạm vi từ `1.1.3` mới phân rã được WBS 3 cấp |
| `1.1.5` | `#6` | Lập ma trận trách nhiệm RACI và quy trình kiểm soát thay đổi phạm vi | `DuckTrun` | `4.33` | `9.00` | **4** | `1.1.4 (SS + 1d)` | Ngay sau khi hình thành cây WBS cấp 3 (sau 1 ngày khởi tạo `1.1.4`), tiến hành ánh xạ RACI và viết quy trình Change Request |
| `1.2.1` | `#8` | Khảo sát đặc điểm thu – chi sinh viên và chuẩn hóa bộ danh mục mặc định | `chinl272k6-art` (chính), `DuckTrun` | `6.33` | `18.00` *(9.00+9.00)* | **3** | `1.1.2 (FS)`, `1.1.3 (FS)` | Cần chốt mục tiêu SMART (`1.1.2`) và ranh giới phạm vi (`1.1.3`) để thiết kế phiếu khảo sát đúng đối tượng sinh viên |
| `1.2.2` | `#5` | Đặc tả yêu cầu chức năng quản lý thu/chi, ngân sách, cảnh báo và báo cáo | `chinl272k6-art` (chính), `DoHoangSon2005` | `9.33` | `18.00` *(9.00+9.00)* | **4** | `1.2.1 (FS)` | Cần bộ danh mục thu/chi chuẩn và nhu cầu nghiệp vụ từ `1.2.1` để đặc tả chi tiết 12 use case và công thức cảnh báo |
| `1.2.3` | `#7` | Đặc tả yêu cầu phi chức năng và các ràng buộc công nghệ/bảo mật cơ bản | `chinl272k6-art` | `6.17` | `9.00` | **5** | `1.2.1 (FS)` | Cần kết quả khảo sát thói quen sử dụng của sinh viên (`1.2.1`) để xác định tiêu chí hiệu năng, khả dụng và bảo mật cơ bản |
| `1.2.4` | `#9` | Xác định yêu cầu bài toán dự báo, cấu trúc dữ liệu đầu vào và bộ chỉ số sai số | `DuckTrun` | `5.33` | `9.00` | **5** | `1.2.1 (FS)` | Phải dựa trên bộ danh mục và chu kỳ chi tiêu chuẩn hóa từ `1.2.1` để chốt cấu trúc chuỗi thời gian và `MAE, RMSE, MAPE` |
| `1.2.5` | `#10` | Rà soát và phê duyệt nội bộ tài liệu đặc tả yêu cầu | `Thuyngan2006` (chính), `chinl272k6-art` | `5.17` | `16.50` *(7.50+9.00)* | **3** | `1.1.5 (FS)`, `1.2.2 (FS)`, `1.2.3 (FS)`, `1.2.4 (FS)` | Chỉ phê duyệt SRS khi đã có quy trình kiểm soát phạm vi (`1.1.5`) và đủ cả đặc tả chức năng, phi chức năng, bài toán dự báo |
| `1.3.1` | `#11` | Lựa chọn nền tảng triển khai, công nghệ phát triển và công cụ thực nghiệm dự báo | `DoHoangSon2005` (chính), `DuckTrun` | `6.17` | `18.00` *(9.00+9.00)* | **3** | `1.2.5 (SS + 1d)` | Khi SRS bước vào rà soát nội bộ (sau 1 ngày bắt đầu `1.2.5`), kỹ thuật bắt đầu đánh giá và thử nghiệm đối chiếu Tech Stack |
| `1.3.2` | `#12` | Thiết kế kiến trúc hệ thống và luồng kết nối dữ liệu với mô-đun dự báo | `DoHoangSon2005` (chính), `DuckTrun` | `6.33` | `18.00` *(9.00+9.00)* | **3** | `1.3.1 (FS)` | Phải chốt xong ngăn xếp công nghệ (`HTML/CSS/JS + Node.js + SQLite + Python`) ở `1.3.1` mới vẽ kiến trúc và luồng tích hợp |
| `1.3.3` | `#13` | Thiết kế mô hình dữ liệu và lược đồ cơ sở dữ liệu | `DoHoangSon2005` (chính), `DuckTrun` | `6.17` | `18.00` *(9.00+9.00)* | **3** | `1.3.2 (SS + 1d)` | Ngay khi định hình kiến trúc phân tầng sau 1 ngày ở `1.3.2`, tiến hành thiết kế chi tiết ERD 6 bảng trên SQLite |
| `1.3.4` | `#14` | Thiết kế giao diện người dùng (UI/UX) cho ứng dụng và màn hình dự báo | `chinl272k6-art` (chính), `DoHoangSon2005` | `8.17` | `18.00` *(9.00+9.00)* | **4** | `1.3.2 (SS + 1d)` | Thiết kế wireframe 7 màn hình song song với lược đồ dữ liệu sau khi khung luồng dữ liệu tại `1.3.2` đã định hình |
| `1.4.1` | `#15` | Khởi tạo khung ứng dụng, cấu hình CSDL và quản lý tài khoản/phiên sử dụng cơ bản | `DoHoangSon2005` (chính), `DuckTrun` | `8.17` | `18.00` *(9.00+9.00)* | **4** | `1.3.3 (FS)` | Cần hoàn thiện lược đồ 6 bảng ERD (`1.3.3`) để khởi tạo script CSDL SQLite, seed dữ liệu và khung dự án Node.js |
| `1.4.2` | `#16` | Phát triển chức năng quản lý giao dịch thu/chi và phân loại danh mục | `DoHoangSon2005` | `9.33` | `9.00` | **8** | `1.3.4 (FS)`, `1.4.1 (SS + 2d)` | Cần wireframe UI (`1.3.4`) và khung CSDL/API cơ bản đang hoàn thiện sau 2 ngày ở `1.4.1` để code CRUD thu/chi |
| `1.4.3` | `#17` | Phát triển chức năng thiết lập, theo dõi hạn mức ngân sách theo chu kỳ | `DuckTrun` | `6.17` | `9.00` | **5** | `1.4.1 (SS + 2d)` | Sau 2 ngày khởi tạo khung ứng dụng và bảng `Budgets` (`1.4.1`), triển khai logic và giao diện thiết lập hạn mức song song `1.4.2` |
| `1.4.4` | `#18` | Phát triển chức năng cảnh báo tiệm cận và vượt ngưỡng ngân sách | `DuckTrun` | `6.33` | `9.00` | **5** | `1.4.3 (SS + 2d)` | Khi hàm tính tổng chi/tỷ lệ sử dụng ngân sách hình thành sau 2 ngày ở `1.4.3`, bắt đầu cài đặt rule cảnh báo 80% và 100% |
| `1.4.5` | `#19` | Phát triển chức năng thống kê, báo cáo trực quan và hiển thị kết quả dự báo | `DoHoangSon2005` (chính), `DuckTrun` | `9.33` | `8.00` *(Tuần thi 6: 4.00+4.00)* | **9** | `1.4.2 (FS - 2d)`, `1.4.4 (FS)` | Cần dữ liệu giao dịch (`1.4.2`, có thể nối biểu đồ trước khi `1.4.2` hoàn tất kiểm tra biên 2 ngày) và cảnh báo (`1.4.4`); thực thi rơi vào **Tuần thi 6** (`ngày 33–42`) |
| `1.5.1` | `#20` | Chuẩn bị bộ dữ liệu chi tiêu sinh viên phục vụ thử nghiệm dự báo | `chinl272k6-art` | `8.33` | `9.00` | **7** | `1.2.4 (FS)` | Phải chốt xong cấu trúc đầu vào chuỗi thời gian (`1.2.4`) mới thu thập khảo sát ẩn danh và chuẩn hóa bộ dữ liệu 50–150 chuỗi |
| `1.5.2` | `#21` | Tiền xử lý dữ liệu, chuẩn hóa chuỗi thời gian và phân chia tập kiểm chứng | `DuckTrun` | `6.33` | `9.00` | **5** | `1.5.1 (FS)` | Cần có tập dữ liệu thô CSV/JSON từ `1.5.1` mới làm sạch, xử lý giá trị thiếu/ngoại lai và chia tập train/test theo thời gian |
| `1.5.3` | `#22` | Cài đặt các phương pháp dự báo chi tiêu đơn giản đã thống nhất | `DuckTrun` | `9.50` | `9.00` | **8** | `1.5.2 (FS)` | Cần chuỗi thời gian đã chuẩn hóa từ `1.5.2` để cài đặt và kiểm thử đơn vị 4 phương pháp (SMA, WMA, SES, Hồi quy tuyến tính) |
| `1.5.4` | `#23` | Vận hành kịch bản thực nghiệm tái lập được và xuất kết quả dự báo | `Thuyngan2006` (chính), `DuckTrun` | `7.33` | `8.00` *(Tuần thi 6: 4.00+4.00)* | **7** | `1.5.3 (FS)` | Cài đặt xong các mô hình ở `1.5.3` mới chạy thực nghiệm tái lập và xuất kết quả; gói `Pair Work` này chạy trọn trong **Tuần thi 6** (`ngày 36–43`) |
| `1.6.1` | `#24` | Tính toán các chỉ số đánh giá sai số và đối chiếu độ chính xác giữa các phương pháp | `DuckTrun` | `5.33` | `9.00` | **5** | `1.5.4 (FS)` | Phải có tập kết quả dự báo thực nghiệm xuất ra từ `1.5.4` mới tính được `MAE`, `RMSE`, `MAPE` và vẽ biểu đồ đối chiếu |
| `1.6.2` | `#25` | Thiết kế bộ kịch bản kiểm thử (Test Cases) chức năng và tình huống biên | `chinl272k6-art` | `7.33` | `9.00` | **6** | `1.2.5 (FS)`, `1.3.4 (FS)` | Áp dụng mô hình V-model: ngay khi có SRS duyệt (`1.2.5`) và UI/UX (`1.3.4`), BA viết sẵn 35–40 Test Cases song song giai đoạn code |
| `1.6.3` | `#26` | Thực thi kiểm thử ứng dụng, kiểm chứng công thức ngân sách – cảnh báo – dự báo | `chinl272k6-art` | `6.17` | `9.00` | **5** | `1.4.5 (FS)`, `1.5.4 (FS)`, `1.6.2 (FS)` | Cần hoàn thành toàn bộ ứng dụng (`1.4.5`), đầu ra mô-đun dự báo (`1.5.4`) và bộ Test Cases (`1.6.2`) mới chạy kiểm thử tích hợp |
| `1.6.4` | `#27` | Khắc phục lỗi phát sinh và kiểm thử hồi quy hoàn thiện hệ thống | `DoHoangSon2005` | `6.33` | `9.00` | **5** | `1.6.3 (FS)` | Cần danh sách Bug Log từ quá trình chạy kiểm thử (`1.6.3`) để sửa lỗi và kiểm thử hồi quy toàn hệ thống |
| `1.7.1` | `#28` | Biên soạn Báo cáo đánh giá độ chính xác các phương pháp dự báo chi tiêu đơn giản | `Thuyngan2006` | `5.33` | `7.50` | **5** | `1.6.1 (FS)` | Cần bảng số liệu sai số và biểu đồ đối chiếu từ `1.6.1` làm cơ sở phân tích khoa học và kết luận phương pháp tối ưu |
| `1.7.2` | `#29` | Biên soạn Báo cáo tổng kết đề tài NCKH và hướng dẫn cài đặt/vận hành demo | `Thuyngan2006` (chính), `chinl272k6-art` | `11.50` | `16.50` *(7.50+9.00)* | **5** | `1.6.4 (FS)`, `1.7.1 (FS)` | Cần bản ứng dụng đã sửa lỗi ổn định (`1.6.4`) và chuyên đề đánh giá dự báo (`1.7.1`) để tổng hợp báo cáo NCKH và hướng dẫn demo |
| `1.7.3` | `#30` | Hoàn thiện hồ sơ kiểm thử, biên bản nghiệm thu nội bộ và tài liệu trình bày | `Thuyngan2006` | `6.17` | `7.50` | **6** | `1.6.4 (FS)` | Cần kết quả kiểm thử hồi quy đạt chuẩn (`1.6.4`) để chốt biên bản nghiệm thu nội bộ (`SP-06`) và thiết kế slide bảo vệ |
| `1.7.4` | `#31` | Trình bày demo, bảo vệ và nghiệm thu dự án với Giảng viên hướng dẫn | `Thuyngan2006` (chính), `chinl272k6-art`, `DoHoangSon2005`, `DuckTrun` | `11.50` | `34.50` *(7.50+9.00+9.00+9.00)* | **3** | `1.7.2 (FS)`, `1.7.3 (FS)` | Gói kết thúc dự án: cả 4 thành viên diễn tập demo, phản biện và bảo vệ khi báo cáo tổng kết (`1.7.2`) và hồ sơ nghiệm thu/slide (`1.7.3`) hoàn tất |

---

## 3. Kiểm chứng cấu trúc DAG, tác động Tuần thi và nhận xét tiền đề cho CPM

### 3.1. Kiểm tra nguyên tắc đồ thị DAG và tính hợp lệ phụ thuộc

- **Độ bao phủ (`S01`):** Đủ **31/31 gói WBS Cấp 3** (`1.1.1` – `1.7.4`) thuộc phạm vi `In-Scope`, không chứa bất kỳ gói `Out-of-Scope` nào.
- **Không có nút mồ côi (`S04`):**
  - Duy nhất `1.1.1` là nút khởi đầu (0 Predecessor) và duy nhất `1.7.4` là nút kết thúc (0 Successor).
  - Toàn bộ 29 nút trung gian đều có tối thiểu 1 Predecessor và tối thiểu 1 Successor.
- **Không có vòng lặp (DAG):** Mọi cung phụ thuộc đều đi theo thứ tự logic tiến từ giai đoạn trước sang giai đoạn sau hoặc giữa các nhánh song song hội tụ tại `1.2.5`, `1.4.2`, `1.4.5`, `1.6.3`, `1.7.2`, `1.7.4`.
- **Đa dạng loại quan hệ PDM có giải trình:** Kết hợp hợp lý `FS` (Finish-to-Start), `SS + Lag` (`1.1.4→1.1.5`, `1.2.5→1.3.1`, `1.3.2→1.3.3`, `1.3.2→1.3.4`, `1.4.1→1.4.2`, `1.4.1→1.4.3`, `1.4.3→1.4.4`) và `FS - Lead` (`1.4.2 → 1.4.5` với Lead `-2d`) phản ánh đúng thực tế phát triển phần mềm kết hợp nghiên cứu khoa học.

### 3.2. Tác động của Tuần thi 6 (`2027-01-09` – `2027-01-15`, ngày `35–42`)

Theo quy ước ở Mục 1.1, hai gói công việc có thời gian thực hiện rơi trọng tâm vào **Tuần thi 6 (`t = 35..42`)** là:
1. **`1.4.5` (`#19` — Thống kê trực quan & hiển thị dự báo):** Thời gian thực hiện dự kiến `t = 33..42`. Quỹ giờ cặp `DoHoangSon2005 + DuckTrun` giảm từ `18.00 h/w` xuống **`8.00 h/w`** (`4.00 + 4.00`), làm thời lượng giãn từ `4` ngày lên **`9` ngày**.
2. **`1.5.4` (`#23` — Vận hành kịch bản thực nghiệm tái lập):** Thời gian thực hiện dự kiến `t = 36..43`. Quỹ giờ cặp `Thuyngan2006 + DuckTrun` giảm từ `16.50 h/w` xuống **`8.00 h/w`** (`4.00 + 4.00`), làm thời lượng giãn từ `4` ngày lên **`7` ngày**.

### 3.3. Tổng hợp sơ bộ trước khi lập mạng CPM (Bước 2)

- **Tổng Effort kỳ vọng:** **`217.00` giờ công** (`216.97` giờ khi cộng 31 dòng đã làm tròn 2 chữ số thập phân từ `02_bang_uoc_luong_pert_wbs.md`).
- **Tổng Duration cộng dồn tuyến tính:** `150` ngày lịch; nhờ triển khai song song 2 mũi nhọn (`1.4.x` ứng dụng và `1.5.x` dữ liệu/dự báo) cùng các quan hệ `SS`/`FS - Lead`, chiều dài đường đi dài nhất sơ bộ qua mạng PDM là **`62` ngày lịch** (vượt mốc mục tiêu `T_mục tiêu = 53` ngày lịch tương ứng `2027-01-26` là **`9` ngày**).
- Các tính toán đầy đủ duyệt xuôi (`ES, EF`), duyệt ngược (`LS, LF`), dự trữ (`TF, FF`), xác định đường găng và tính xác suất hoàn thành `Z-score` sẽ được thực hiện chi tiết tại tệp `02_mang_cong_viec_va_duong_gang_cpm.md`.
