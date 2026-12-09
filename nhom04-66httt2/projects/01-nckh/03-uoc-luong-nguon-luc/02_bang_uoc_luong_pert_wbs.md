# 02. Bảng Ước Lượng Nguồn Lực Theo Phương Pháp Bottom-Up Và PERT 3 Điểm

- **Học phần:** Quản lý dự án Công nghệ thông tin (QLDACNTT) — Nhiệm vụ 03
- **Tên đề tài NCKH:** Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản
- **Công thức PERT:** $E = \frac{O + 4M + P}{6}$, $\sigma = \frac{P - O}{6}$ (với $O \le M \le P$)

---

## 1. Bảng Ước Lượng 100% Gói Công Việc WBS Cấp 3 (29 Gói — Khớp GitHub Issues)

*Ghi chú: Khớp 1-1 với 29 gói công việc WBS Cấp 3 trong `03_wbs_phan_ra_cong_viec.md` (từ `1.1.1` đến `1.7.4`), bao gồm đầy đủ công việc ẩn (họp nhóm, khảo sát/làm sạch dữ liệu, tích hợp, kiểm thử, sửa lỗi, viết báo cáo, làm slide); loại trừ 100% hạng mục `Out-of-Scope`.*

| Mã WBS | Issue | Tên gói công việc WBS Cấp 3 | Giai đoạn (Cấp 2) | SP | Người phụ trách | O (h) | M (h) | P (h) | E (h) | $\sigma$ (h) | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :--- | :---: | :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `1.1.1` | `#1` | Thống nhất đề tài, cập nhật danh sách nhóm và chuẩn hóa kho lưu trữ Git | `1.1` Khởi tạo & phạm vi | `SP-01` | Ngân, Sơn | 3 | 4 | 6 | **4.17** | 0.50 | Thấp | Cập nhật `danhsachnhom.md` & cấu trúc thư mục nhánh `nhom04-66httt2` |
| `1.1.2` | `#2` | Xác định tổng quan dự án, mục tiêu SMART và các bên liên quan | `1.1` Khởi tạo & phạm vi | `SP-01` | Ngân | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | Biên soạn `01_tong_quan_va_muc_tieu.md` (4 mục tiêu SMART & 6 nhóm stakeholder) |
| `1.1.3` | `#3` | Xây dựng Tuyên bố phạm vi dự án và chốt các tham số kỹ thuật còn chờ xác nhận | `1.1` Khởi tạo & phạm vi | `SP-01` | Chi, Ngân | 5 | 7 | 11 | **7.33** | 1.00 | Thấp | Lập `02_tuyen_bo_pham_vi.md` & họp chốt tham số `[NHÓM CẦN XÁC NHẬN]` |
| `1.1.4` | `#4` | Xây dựng Cấu trúc phân rã công việc (WBS) 3 cấp và Từ điển WBS | `1.1` Khởi tạo & phạm vi | `SP-01` | Sơn | 5 | 7 | 10 | **7.17** | 0.83 | Thấp | Cây WBS 3 cấp (7 giai đoạn, 29 gói) & từ điển mô tả đầu ra từng gói |
| `1.1.5` | `#5` | Lập ma trận trách nhiệm RACI và quy trình kiểm soát thay đổi phạm vi | `1.1` Khởi tạo & phạm vi | `SP-01` | Trung, Ngân | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | Lập `04_raci_va_kiem_soat_pham_vi.md` & đồng bộ commit `[task01]` |
| `1.2.1` | `#6` | Khảo sát đặc điểm thu – chi sinh viên và chuẩn hóa bộ danh mục mặc định | `1.2` Khảo sát & phân tích | `SP-02` | Chi | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | Khảo sát chu kỳ thu/chi sinh viên & chốt danh mục chuẩn |
| `1.2.2` | `#7` | Đặc tả yêu cầu chức năng quản lý thu/chi, ngân sách, cảnh báo và báo cáo | `1.2` Khảo sát & phân tích | `SP-02` | Chi | 6 | 8 | 12 | **8.33** | 1.00 | Thấp | Đặc tả luồng thu/chi, công thức ngân sách, ngưỡng cảnh báo & báo cáo |
| `1.2.3` | `#8` | Đặc tả yêu cầu phi chức năng và các ràng buộc công nghệ/bảo mật cơ bản | `1.2` Khảo sát & phân tích | `SP-02` | Chi, Trung | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | Đặc tả hiệu năng, tính dễ dùng, đơn vị `VND` & ràng buộc công cụ miễn phí |
| `1.2.4` | `#9` | Xác định yêu cầu bài toán dự báo, cấu trúc dữ liệu đầu vào và bộ chỉ số sai số | `1.2` Khảo sát & phân tích | `SP-02` | Trung, Chi | 5 | 7 | 11 | **7.33** | 1.00 | Thấp | Chốt phương pháp dự báo đơn giản, chuỗi đầu vào & thước đo sai số |
| `1.2.5` | `#10` | Rà soát và phê duyệt nội bộ tài liệu đặc tả yêu cầu | `1.2` Khảo sát & phân tích | `SP-02` | Ngân, Chi | 2 | 3 | 5 | **3.17** | 0.50 | Thấp | Họp đối chiếu SRS với `In-Scope`/`Out-of-Scope` & phê duyệt của `PM` |
| `1.3.1` | `#11` | Lựa chọn nền tảng triển khai, công nghệ phát triển và công cụ thực nghiệm dự báo | `1.3` Thiết kế hệ thống | `SP-02` | Sơn, Trung | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | Chốt tech stack miễn phí phù hợp cấu hình máy 4 thành viên |
| `1.3.2` | `#12` | Thiết kế kiến trúc hệ thống và luồng kết nối dữ liệu với mô-đun dự báo | `1.3` Thiết kế hệ thống | `SP-02` | Sơn | 5 | 8 | 12 | **8.17** | 1.17 | Trung bình | Sơ đồ kiến trúc & luồng truyền dữ liệu từ App sang mô-đun dự báo |
| `1.3.3` | `#13` | Thiết kế mô hình dữ liệu và lược đồ cơ sở dữ liệu | `1.3` Thiết kế hệ thống | `SP-02` | Sơn | 5 | 7 | 11 | **7.33** | 1.00 | Thấp | ERD & bảng thuộc tính (giao dịch, danh mục, ngân sách, cảnh báo, dự báo) |
| `1.3.4` | `#14` | Thiết kế giao diện người dùng (UI/UX) cho ứng dụng và màn hình dự báo | `1.3` Thiết kế hệ thống | `SP-02` | Chi, Sơn | 5 | 8 | 12 | **8.17** | 1.17 | Trung bình | Wireframe/mockup các màn hình chính, cảnh báo vượt mức & kết quả dự báo |
| `1.4.1` | `#15` | Khởi tạo khung ứng dụng, cấu hình CSDL và quản lý tài khoản/phiên sử dụng cơ bản | `1.4` Phát triển ứng dụng | `SP-03` | Sơn | 5 | 7 | 11 | **7.33** | 1.00 | Thấp | Khởi tạo dự án, bảng CSDL, dữ liệu danh mục mẫu & phiên làm việc cơ bản |
| `1.4.2` | `#16` | Phát triển chức năng quản lý giao dịch thu/chi và phân loại danh mục | `1.4` Phát triển ứng dụng | `SP-03` | Sơn | 7 | 10 | 15 | **10.33** | 1.33 | Trung bình | CRUD thu/chi, lọc/tìm kiếm, validate dữ liệu & danh mục sinh viên |
| `1.4.3` | `#17` | Phát triển chức năng thiết lập, theo dõi hạn mức ngân sách theo chu kỳ | `1.4` Phát triển ứng dụng | `SP-03` | Sơn | 6 | 9 | 14 | **9.33** | 1.33 | Trung bình | Tính tự động tổng chi, số dư còn lại & % ngân sách đã dùng |
| `1.4.4` | `#18` | Phát triển chức năng cảnh báo tiệm cận và vượt ngưỡng ngân sách | `1.4` Phát triển ứng dụng | `SP-03` | Sơn | 5 | 8 | 12 | **8.17** | 1.17 | Trung bình | Cảnh báo sớm & vượt 100% hạn mức + danh sách trạng thái |
| `1.4.5` | `#19` | Phát triển chức năng thống kê, báo cáo trực quan và hiển thị kết quả dự báo | `1.4` Phát triển ứng dụng | `SP-03` | Chi, Sơn | 6 | 9 | 14 | **9.33** | 1.33 | Trung bình | Biểu đồ thu/chi, cơ cấu danh mục & kết quả dự báo trên UI |
| `1.5.1` | `#20` | Chuẩn bị bộ dữ liệu chi tiêu sinh viên phục vụ thử nghiệm dự báo | `1.5` Dữ liệu & dự báo | `SP-04` | Chi, Trung | 6 | 9 | 14 | **9.33** | 1.33 | Trung bình | Thu thập ẩn danh/khảo sát + chuẩn bị chuỗi dữ liệu mẫu |
| `1.5.2` | `#21` | Tiền xử lý dữ liệu, chuẩn hóa chuỗi thời gian và phân chia tập kiểm chứng | `1.5` Dữ liệu & dự báo | `SP-04` | Trung | 5 | 8 | 13 | **8.33** | 1.33 | Trung bình | Làm sạch, xử lý ngoại lai/ngày thiếu & chia *train/test* |
| `1.5.3` | `#22` | Cài đặt các phương pháp dự báo chi tiêu đơn giản đã thống nhất | `1.5` Dữ liệu & dự báo | `SP-04` | Trung | 7 | 11 | 17 | **11.33** | 1.67 | **Cao** | Cài đặt các phương pháp dự báo đơn giản độc lập, tái lập được |
| `1.5.4` | `#23` | Vận hành kịch bản thực nghiệm tái lập được và xuất kết quả dự báo | `1.5` Dữ liệu & dự báo | `SP-04` | Trung | 4 | 6 | 10 | **6.33** | 1.00 | Thấp | Chạy kịch bản thống nhất, cố định tham số & xuất bảng kết quả |
| `1.6.1` | `#24` | Tính toán các chỉ số đánh giá sai số và đối chiếu độ chính xác giữa các phương pháp | `1.6` Đánh giá & kiểm thử | `SP-05` | Trung, Ngân | 5 | 7 | 11 | **7.33** | 1.00 | Thấp | Tính các chỉ số sai số, lập bảng/biểu đồ so sánh & nhận xét |
| `1.6.2` | `#25` | Thiết kế bộ kịch bản kiểm thử (*Test Cases*) chức năng và tình huống biên | `1.6` Đánh giá & kiểm thử | `SP-06` | Chi | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | Kịch bản chức năng + ca biên (chi = 0, chạm ngưỡng, vượt 100%, thiếu dữ liệu) |
| `1.6.3` | `#26` | Thực thi kiểm thử ứng dụng, kiểm chứng công thức ngân sách – cảnh báo – dự báo | `1.6` Đánh giá & kiểm thử | `SP-06` | Sơn, Chi | 5 | 8 | 13 | **8.33** | 1.33 | Trung bình | Chạy test, kiểm tra công thức tính toán & ghi nhận *Bug Log* |
| `1.6.4` | `#27` | Khắc phục lỗi phát sinh và kiểm thử hồi quy hoàn thiện hệ thống | `1.6` Đánh giá & kiểm thử | `SP-06` | Sơn, Trung | 4 | 7 | 12 | **7.33** | 1.33 | Trung bình | Công việc ẩn: fix bug & test hồi quy đạt ngưỡng nghiệm thu |
| `1.7.1` | `#28` | Biên soạn Báo cáo đánh giá độ chính xác các phương pháp dự báo chi tiêu đơn giản | `1.7` Báo cáo & nghiệm thu | `SP-05` | Ngân, Trung | 6 | 9 | 14 | **9.33** | 1.33 | Trung bình | Cơ sở lý thuyết, bảng/biểu đồ sai số, ưu/nhược điểm & đề xuất |
| `1.7.2` | `#29` | Biên soạn Báo cáo tổng kết đề tài NCKH và hướng dẫn cài đặt/vận hành demo | `1.7` Báo cáo & nghiệm thu | `SP-05` | Ngân | 5 | 8 | 12 | **8.17** | 1.17 | Trung bình | Báo cáo tổng kết đề tài + hướng dẫn cài đặt chạy demo lại được |
| `1.7.3` | `#30` | Hoàn thiện hồ sơ kiểm thử, biên bản nghiệm thu nội bộ và tài liệu trình bày | `1.7` Báo cáo & nghiệm thu | `SP-06` | Ngân, Chi | 4 | 6 | 9 | **6.17** | 0.83 | Thấp | Hồ sơ test, biên bản nghiệm thu nội bộ (PM xác nhận) & slide |
| `1.7.4` | `#31` | Trình bày demo, bảo vệ và nghiệm thu dự án với Giảng viên hướng dẫn | `1.7` Báo cáo & nghiệm thu | `SP-06` | Ngân, Chi, Sơn, Trung | 3 | 4 | 6 | **4.17** | 0.50 | Thấp | Demo trực tiếp, bảo vệ & nghiệm thu với TS. Đỗ Oanh Cường |

---

## 2. Tổng Hợp Nỗ Lực Bottom-Up & Dự Phòng Rủi Ro

| Hạng mục tổng hợp | Giá trị (giờ công) | Ghi chú tính toán |
| :--- | :---: | :--- |
| **Tổng nỗ lực kỳ vọng cơ sở ($\sum E$)** | **216.33** | Cộng dồn từ dưới lên đủ 29 gói công việc WBS Cấp 3 (`1.1.1`–`1.7.4`) |
| **Quỹ dự phòng rủi ro (`Contingency Reserve` — 15%)** | **32.45** | Tách dòng riêng theo chuẩn (`15% × 216.33h`), nằm trong khoảng `10%–20%` |
| **TỔNG NỖ LỰC DỰ KIẾN TOÀN DỰ ÁN** | **248.78** | Thấp hơn tổng quỹ giờ khả dụng thực tế của nhóm (`252.00 giờ`) |

---

## 3. Dự Toán Tài Nguyên Phi Nhân Sự & Chi Phí Quy Đổi

| Hạng mục chi phí / tài nguyên | Đơn vị / Số lượng | Đơn giá tham chiếu | Thành tiền (VNĐ) | Ghi chú |
| :--- | :---: | :---: | :---: | :--- |
| Hạ tầng máy tính cá nhân & môi trường chạy thử | 04 máy / 6 tuần | 0 VNĐ | **0 VNĐ** | Tận dụng thiết bị sẵn có & công cụ miễn phí |
| Khảo sát dữ liệu chi tiêu sinh viên & in ấn hồ sơ nộp (nếu yêu cầu) | 1 bộ hồ sơ | 150.000 VNĐ | **150.000 VNĐ** | Khảo sát ẩn danh miễn phí + in bản cứng phục vụ nghiệm thu |
| Chi phí nhân công quy đổi giả định (thực hành lập dự toán CNTT) | 216.33 giờ công | 50.000 VNĐ/giờ | **10.816.500 VNĐ** | Mức quy đổi tham chiếu phục vụ thực hành dự toán học phần |
| **Dự phòng rủi ro ngân sách (`Contingency Reserve` 15%)** | 15% tổng dự toán | — | **1.644.975 VNĐ** | `15% × (150.000 + 10.816.500)` |
| **TỔNG DỰ TOÁN QUY ĐỔI DỰ ÁN** | | | **12.611.475 VNĐ** | **Chi phí tiền mặt thực tế sinh viên phải chi: ~150.000 VNĐ** |