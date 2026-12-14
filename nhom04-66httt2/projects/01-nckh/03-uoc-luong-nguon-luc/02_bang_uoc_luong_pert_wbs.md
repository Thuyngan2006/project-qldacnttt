# 02. Bảng Ước Lượng Nguồn Lực Theo Phương Pháp Bottom-Up Và PERT 3 Điểm — [task03]

- **Học phần:** Quản lý dự án Công nghệ thông tin (QLDACNTT) — Nhiệm vụ 03
- **Nhóm thực hiện:** `nhom04-66httt2` (Lớp học phần: 66HTTT2 — GVHD: TS. Đỗ Oanh Cường)
- **Tên đề tài NCKH:** Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản
- **Công thức PERT:** $E = \frac{O + 4M + P}{6}$, $\sigma = \frac{P - O}{6}$ (với $O \le M \le P$)
- **Quy tắc làm tròn & đồng bộ GitHub Projects:**
  - Trong bảng PERT dưới đây, $E$ và $\sigma$ được giữ **2 chữ số thập phân** để tính tổng Bottom-Up chính xác (`228.83 giờ`).
  - Khi cập nhật lên trường `Estimate` (kiểu Number) trên **GitHub Projects**, giá trị $E$ được quy tròn đến **số nguyên gần nhất** theo hàm `ROUND(E, 0)` (ví dụ `4.17 -> 4`, `6.17 -> 6`, `7.33 -> 7`, `10.33 -> 10`, `11.33 -> 11`; tổng `Estimate` nguyên trên GitHub là `221 giờ`, chênh lệch quy tròn `-7.83 giờ` so với tổng PERT gốc).

---

## 1. Bảng Ước Lượng 100% Gói Công Việc WBS Cấp 3 (31 Gói — Khớp GitHub Issues)

*Ghi chú: Khớp 1–1 với **31 gói công việc WBS Cấp 3** trong `03_wbs_phan_ra_cong_viec.md` và `02_bang_anh_xa_wbs_issues.md` (từ `1.1.1` đến `1.7.4`), bao gồm đầy đủ công việc ẩn (họp nhóm, khảo sát/làm sạch dữ liệu, tích hợp, kiểm thử, sửa lỗi, viết báo cáo, làm slide); loại trừ 100% hạng mục `Out-of-Scope`. Cột **Người phụ trách (`R`)** thể hiện phân công chính **sau cân bằng tải**.*

| Mã WBS | Issue | Tên gói công việc WBS Cấp 3 | Giai đoạn (Cấp 2) | SP | Người phụ trách (`R`) | O (h) | M (h) | P (h) | E (h) | $\sigma$ (h) | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :--- | :---: | :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `1.1.1` | `#1` | Thống nhất đề tài, cập nhật danh sách nhóm và chuẩn hóa kho lưu trữ Git | `1.1` Khởi tạo & phạm vi | `SP-01` | `Thuyngan2006` | 3 | 4 | 6 | **4.17** | 0.50 | Thấp | Cập nhật `danhsachnhom.md` & cấu trúc thư mục nhánh `nhom04-66httt2` |
| `1.1.2` | `#2` | Xác định tổng quan dự án, mục tiêu SMART và các bên liên quan | `1.1` Khởi tạo & phạm vi | `SP-01` | `Thuyngan2006` | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | Biên soạn `01_tong_quan_va_muc_tieu.md` (4 mục tiêu SMART & 6 nhóm stakeholder) |
| `1.1.3` | `#3` | Xây dựng Tuyên bố phạm vi dự án và chốt các tham số kỹ thuật còn chờ xác nhận | `1.1` Khởi tạo & phạm vi | `SP-01` | `chinl272k6-art` | 5 | 7 | 11 | **7.33** | 1.00 | Thấp | Lập `02_tuyen_bo_pham_vi.md` & họp nhóm chốt tham số `[NHÓM CẦN XÁC NHẬN]` |
| `1.1.4` | `#4` | Xây dựng Cấu trúc phân rã công việc (WBS) 3 cấp và Từ điển WBS | `1.1` Khởi tạo & phạm vi | `SP-01` | `DoHoangSon2005` | 5 | 7 | 10 | **7.17** | 0.83 | Thấp | Cây WBS 3 cấp (7 giai đoạn, 31 gói) & từ điển mô tả đầu ra từng gói |
| `1.1.5` | `#6` | Lập ma trận trách nhiệm RACI và quy trình kiểm soát thay đổi phạm vi | `1.1` Khởi tạo & phạm vi | `SP-01` | `DuckTrun` | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | Lập `04_raci_va_kiem_soat_pham_vi.md` (31 dòng RACI + quy trình CR) |
| `1.2.1` | `#8` | Khảo sát đặc điểm thu – chi sinh viên và chuẩn hóa bộ danh mục mặc định | `1.2` Khảo sát & phân tích | `SP-02` | `chinl272k6-art` | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | Thiết kế phiếu khảo sát thu/chi sinh viên & chốt bộ 8–10 danh mục chuẩn |
| `1.2.2` | `#5` | Đặc tả yêu cầu chức năng quản lý thu/chi, ngân sách, cảnh báo và báo cáo | `1.2` Khảo sát & phân tích | `SP-02` | `chinl272k6-art` | 6 | 8 | 12 | **8.33** | 1.00 | Thấp | Đặc tả ~12 trang SRS: luồng thu/chi, công thức ngân sách, ngưỡng cảnh báo & báo cáo |
| `1.2.3` | `#7` | Đặc tả yêu cầu phi chức năng và các ràng buộc công nghệ/bảo mật cơ bản | `1.2` Khảo sát & phân tích | `SP-02` | `chinl272k6-art` | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | Đặc tả hiệu năng, tính dễ dùng, đơn vị `VND` & ràng buộc công cụ miễn phí |
| `1.2.4` | `#9` | Xác định yêu cầu bài toán dự báo, cấu trúc dữ liệu đầu vào và bộ chỉ số sai số | `1.2` Khảo sát & phân tích | `SP-02` | `DuckTrun` | 5 | 7 | 11 | **7.33** | 1.00 | Thấp | Chốt 3–4 phương pháp dự báo đơn giản, chuỗi đầu vào & bộ đo MAE, RMSE, MAPE |
| `1.2.5` | `#10` | Rà soát và phê duyệt nội bộ tài liệu đặc tả yêu cầu | `1.2` Khảo sát & phân tích | `SP-02` | `Thuyngan2006` | 2 | 3 | 5 | **3.17** | 0.50 | Thấp | Họp đối chiếu SRS với `In-Scope`/`Out-of-Scope` & phê duyệt của `PM` |
| `1.3.1` | `#11` | Lựa chọn nền tảng triển khai, công nghệ phát triển và công cụ thực nghiệm dự báo | `1.3` Thiết kế hệ thống | `SP-02` | `DoHoangSon2005` | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | Đánh giá & chốt tech stack miễn phí phù hợp cấu hình laptop 4 thành viên |
| `1.3.2` | `#12` | Thiết kế kiến trúc hệ thống và luồng kết nối dữ liệu với mô-đun dự báo | `1.3` Thiết kế hệ thống | `SP-02` | `DoHoangSon2005` | 5 | 8 | 12 | **8.17** | 1.17 | Trung bình | Sơ đồ kiến trúc tổng thể & luồng truyền dữ liệu từ App sang mô-đun dự báo |
| `1.3.3` | `#13` | Thiết kế mô hình dữ liệu và lược đồ cơ sở dữ liệu | `1.3` Thiết kế hệ thống | `SP-02` | `DoHoangSon2005` | 5 | 7 | 11 | **7.33** | 1.00 | Thấp | ERD & đặc tả 5–6 bảng dữ liệu (giao dịch, danh mục, ngân sách, cảnh báo, dự báo) |
| `1.3.4` | `#14` | Thiết kế giao diện người dùng (UI/UX) cho ứng dụng và màn hình dự báo | `1.3` Thiết kế hệ thống | `SP-02` | `chinl272k6-art` | 5 | 8 | 12 | **8.17** | 1.17 | Trung bình | Wireframe/mockup 6–7 màn hình chính, cảnh báo vượt mức & kết quả dự báo |
| `1.4.1` | `#15` | Khởi tạo khung ứng dụng, cấu hình CSDL và quản lý tài khoản/phiên sử dụng cơ bản | `1.4` Phát triển ứng dụng | `SP-03` | `DoHoangSon2005` | 5 | 7 | 11 | **7.33** | 1.00 | Thấp | Khởi tạo project, schema CSDL, seed data danh mục mẫu & phiên làm việc |
| `1.4.2` | `#16` | Phát triển chức năng quản lý giao dịch thu/chi và phân loại danh mục | `1.4` Phát triển ứng dụng | `SP-03` | `DoHoangSon2005` | 7 | 10 | 15 | **10.33** | 1.33 | Trung bình | CRUD thu/chi, lọc/tìm kiếm theo thời gian/danh mục, validate dữ liệu đầu vào |
| `1.4.3` | `#17` | Phát triển chức năng thiết lập, theo dõi hạn mức ngân sách theo chu kỳ | `1.4` Phát triển ứng dụng | `SP-03` | `DuckTrun` | 6 | 9 | 14 | **9.33** | 1.33 | Trung bình | Cài đặt hạn mức theo tháng/danh mục; tính tự động tổng chi, số dư & % sử dụng |
| `1.4.4` | `#18` | Phát triển chức năng cảnh báo tiệm cận và vượt ngưỡng ngân sách | `1.4` Phát triển ứng dụng | `SP-03` | `DuckTrun` | 5 | 8 | 12 | **8.17** | 1.17 | Trung bình | Logic cảnh báo sớm (80%) & vượt 100% hạn mức + danh sách trạng thái trực quan |
| `1.4.5` | `#19` | Phát triển chức năng thống kê, báo cáo trực quan và hiển thị kết quả dự báo | `1.4` Phát triển ứng dụng | `SP-03` | `DoHoangSon2005` | 6 | 9 | 14 | **9.33** | 1.33 | Trung bình | Biểu đồ cơ cấu thu/chi theo danh mục, xu hướng theo kỳ & kết quả dự báo trên UI |
| `1.5.1` | `#20` | Chuẩn bị bộ dữ liệu chi tiêu sinh viên phục vụ thử nghiệm dự báo | `1.5` Dữ liệu & dự báo | `SP-04` | `chinl272k6-art` | 6 | 9 | 14 | **9.33** | 1.33 | Trung bình | Thu thập ~50–150 chuỗi khảo sát ẩn danh + chuẩn bị tập dữ liệu mô phỏng đối chứng |
| `1.5.2` | `#21` | Tiền xử lý dữ liệu, chuẩn hóa chuỗi thời gian và phân chia tập kiểm chứng | `1.5` Dữ liệu & dự báo | `SP-04` | `DuckTrun` | 5 | 8 | 13 | **8.33** | 1.33 | Trung bình | Làm sạch bản ghi trùng/thiếu, xử lý ngoại lai (học phí, lễ Tết) & chia *train/test* |
| `1.5.3` | `#22` | Cài đặt các phương pháp dự báo chi tiêu đơn giản đã thống nhất | `1.5` Dữ liệu & dự báo | `SP-04` | `DuckTrun` | 7 | 11 | 17 | **11.33** | **1.67** | **Cao** | Cài đặt 3–4 mô hình dự báo đơn giản (SMA, WMA, SES, Hồi quy tuyến tính) + thời gian tinh chỉnh |
| `1.5.4` | `#23` | Vận hành kịch bản thực nghiệm tái lập được và xuất kết quả dự báo | `1.5` Dữ liệu & dự báo | `SP-04` | `Thuyngan2006` | 4 | 6 | 10 | **6.33** | 1.00 | Thấp | Chạy kịch bản thống nhất, cố định hạt giống/tham số & xuất bảng kết quả dự báo |
| `1.6.1` | `#24` | Tính toán các chỉ số đánh giá sai số và đối chiếu độ chính xác giữa các phương pháp | `1.6` Đánh giá & kiểm thử | `SP-05` | `DuckTrun` | 5 | 7 | 11 | **7.33** | 1.00 | Thấp | Tính `MAE`, `RMSE`, `MAPE`; lập bảng số liệu và biểu đồ đối chiếu dự báo vs. thực tế |
| `1.6.2` | `#25` | Thiết kế bộ kịch bản kiểm thử (*Test Cases*) chức năng và tình huống biên | `1.6` Đánh giá & kiểm thử | `SP-06` | `chinl272k6-art` | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | ~25–30 ca kiểm thử (CRUD, chi = 0, chạm ngưỡng 80%, vượt 100%, thiếu dữ liệu dự báo) |
| `1.6.3` | `#26` | Thực thi kiểm thử ứng dụng, kiểm chứng công thức ngân sách – cảnh báo – dự báo | `1.6` Đánh giá & kiểm thử | `SP-06` | `chinl272k6-art` | 5 | 8 | 13 | **8.33** | 1.33 | Trung bình | Chạy test trên bộ ca đã thiết kế, đối chiếu công thức tính & ghi nhận *Bug Log* |
| `1.6.4` | `#27` | Khắc phục lỗi phát sinh và kiểm thử hồi quy hoàn thiện hệ thống | `1.6` Đánh giá & kiểm thử | `SP-06` | `DoHoangSon2005` | 4 | 7 | 12 | **7.33** | 1.33 | Trung bình | Công việc ẩn: fix bug từ *Bug Log* & test hồi quy đạt ngưỡng nghiệm thu |
| `1.7.1` | `#28` | Biên soạn Báo cáo đánh giá độ chính xác các phương pháp dự báo chi tiêu đơn giản | `1.7` Báo cáo & nghiệm thu | `SP-05` | `Thuyngan2006` | 6 | 9 | 14 | **9.33** | 1.33 | Trung bình | Tổng hợp lý thuyết, bảng/biểu đồ sai số, ưu/nhược điểm & đề xuất mô hình tối ưu |
| `1.7.2` | `#29` | Biên soạn Báo cáo tổng kết đề tài NCKH và hướng dẫn cài đặt/vận hành demo | `1.7` Báo cáo & nghiệm thu | `SP-05` | `Thuyngan2006` | 5 | 8 | 12 | **8.17** | 1.17 | Trung bình | Báo cáo tổng kết đề tài NCKH + tài liệu hướng dẫn cài đặt & chạy demo từng bước |
| `1.7.3` | `#30` | Hoàn thiện hồ sơ kiểm thử, biên bản nghiệm thu nội bộ và tài liệu trình bày | `1.7` Báo cáo & nghiệm thu | `SP-06` | `Thuyngan2006` | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | Tổng hợp hồ sơ kiểm thử, biên bản nghiệm thu nội bộ (PM ký) & slide thuyết trình |
| `1.7.4` | `#31` | Trình bày demo, bảo vệ và nghiệm thu dự án với Giảng viên hướng dẫn | `1.7` Báo cáo & nghiệm thu | `SP-06` | `Thuyngan2006` | 3 | 4 | 6 | **4.17** | 0.50 | Thấp | Họp chốt, demo trực tiếp, bảo vệ & nghiệm thu với TS. Đỗ Oanh Cường |

---

## 2. Tổng Hợp Bottom-Up Theo WBS Cấp 2 (7 Milestones) & Dự Phòng Rủi Ro

- **Công thức hợp nhất độ lệch chuẩn nhóm:** Giả định các gói công việc độc lập tương đối về mặt rủi ro kỹ thuật, độ lệch chuẩn tổng hợp của từng giai đoạn và toàn dự án tính theo căn bậc hai tổng bình phương (RSS):

$$\sigma_{\text{nhóm}} = \sqrt{\sum_{i} \sigma_i^2}$$

| WBS Cấp 2 / Milestone | Số gói Cấp 3 | Tổng $E$ (giờ) | $\sigma_{\text{nhóm}}$ (giờ) | Nhận xét rủi ro tiến độ & bất định |
| :--- | :---: | :---: | :---: | :--- |
| `1.1` Khởi tạo và hoạch định phạm vi `[SP-01]` | 5 | **31.00** | 1.83 | Rủi ro thấp; đã hoàn tất phần lớn hồ sơ phạm vi ở TH1–TH2 |
| `1.2` Khảo sát nghiệp vụ và phân tích yêu cầu `[SP-02]` | 5 | **31.17** | 1.91 | Rủi ro thấp; cần chốt sớm danh mục chuẩn (`1.2.1`) và bài toán dự báo (`1.2.4`) |
| `1.3` Thiết kế kiến trúc, dữ liệu và giao diện `[SP-02]` | 4 | **29.83** | 2.10 | Rủi ro trung bình ở điểm nối kiến trúc dữ liệu (`1.3.2`) và UI dự báo (`1.3.4`) |
| `1.4` Phát triển ứng dụng quản lý chi tiêu & cảnh báo `[SP-03]` | 5 | **44.50** | 2.77 | Khối lượng lớn nhất (`44.50h`); rủi ro trung bình ở tích hợp biểu đồ (`1.4.5`) và logic cảnh báo (`1.4.4`) |
| `1.5` Xây dựng dữ liệu và thực nghiệm dự báo đơn giản `[SP-04]` | 4 | **35.33** | 2.71 | Chứa gói bất định **Cao** nhất dự án (`1.5.3`, $\sigma = 1.67\text{h}$) do độ biến động dữ liệu chi tiêu |
| `1.6` Đánh giá độ chính xác dự báo & kiểm thử hệ thống `[SP-05, SP-06]` | 4 | **29.17** | 2.29 | Rủi ro trung bình ở kiểm thử biên và sửa lỗi hồi quy (`1.6.3`, `1.6.4`) |
| `1.7` Hoàn thiện tài liệu, báo cáo & nghiệm thu `[SP-05, SP-06]` | 4 | **27.83** | 2.02 | Rủi ro trung bình ở tổng hợp phân tích khoa học (`1.7.1`, `1.7.2`) sát hạn nộp |
| **Tổng trước dự phòng ($\sum E$, 31 gói)** | **31** | **228.83** | **5.98** | Cộng dồn chính xác từ 31 gói WBS Cấp 3 (`1.1.1`–`1.7.4`) |
| **Contingency Reserve (15%)** | — | **34.32** | — | Tách dòng riêng (`15% × 228.83h`, nằm trong chuẩn `10%–20%`) cho rủi ro kỹ thuật/dữ liệu |
| **TỔNG NỖ LỰC KẾ HOẠCH TOÀN DỰ ÁN** | **31** | **263.15** | — | **Khả thi:** Thấp hơn tổng quỹ giờ khả dụng thực tế của nhóm (`276.00 giờ`, còn dư `12.85 giờ`) |

---

## 3. Dự Toán Tài Nguyên Phi Nhân Sự & Chi Phí Quy Đổi

| Nhóm RBS | Hạng mục chi phí / tài nguyên | Số lượng | Đơn vị | Đơn giá tham chiếu | Thành tiền (VNĐ) | Phương án thay thế & Ghi chú |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Compute** | Laptop cá nhân (`CPU Core i5+/Ryzen 5+`, `RAM 8–16GB`) | 04 máy / 8 tuần | Máy | `0 VNĐ` | **0 VNĐ** | Tận dụng thiết bị sẵn có; nếu thiếu tài nguyên dùng Google Colab/Kaggle free |
| **Tooling** | VS Code, Git/GitHub, GitHub Projects, draw.io, SQLite/Web free-tier | 01 bộ công cụ | Gói | `0 VNĐ` | **0 VNĐ** | 100% mã nguồn mở/miễn phí; triển khai demo cục bộ hoặc GitHub Pages |
| **Data & Survey** | Khảo sát dữ liệu chi tiêu sinh viên & in ấn hồ sơ nộp (nếu yêu cầu) | 01 bộ hồ sơ | Bộ | `150.000 VNĐ` | **150.000 VNĐ** | Khảo sát ẩn danh qua biểu mẫu miễn phí; dùng dữ liệu mô phỏng thay thế nếu thiếu mẫu |
| **Human (Quy đổi)** | Chi phí nhân công quy đổi giả định (thực hành lập dự toán CNTT) | `228.83` | Giờ công | `50.000 VNĐ/giờ` | **11.441.500 VNĐ** | Mức quy đổi giả định phục vụ thực hành dự toán học phần |
| **Contingency Reserve** | Dự phòng rủi ro ngân sách (`15%` tổng dự toán) | `15%` | Tỷ lệ | — | **1.738.725 VNĐ** | `15% × (150.000 + 11.441.500)` |
| **TỔNG DỰ TOÁN** | **Tổng dự toán quy đổi toàn dự án** | | | | **13.330.225 VNĐ** | **Chi phí tiền mặt thực tế sinh viên phải chi: tối đa ~150.000 VNĐ** |
