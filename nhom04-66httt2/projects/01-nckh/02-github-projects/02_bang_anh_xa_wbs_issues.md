# Bảng Ma Trận Ánh Xạ WBS Cấp 3 Sang GitHub Issues — [task02]

**Thông tin quản lý tài liệu:**

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Học phần** | Quản lý dự án Công nghệ thông tin (QLDACNTT) |
| **Tên đề tài NCKH** | Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản |
| **Nhóm thực hiện** | `nhom04-66httt2` |
| **Kho lưu trữ Issues** | https://github.com/Thuyngan2006/project-qldacnttt/issues |
| **GitHub Project (Public)** | https://github.com/users/Thuyngan2006/projects/2 |

---
## Khởi tạo khung: Đỗ Hoàng Sơn — `DoHoangSon2005`; các thành viên tự cập nhật dòng gói việc của mình

## 1. Quy tắc ánh xạ phạm vi
- **100% gói công việc WBS Cấp 3 (`1.1.1` – `1.7.4`, tổng 31 gói)** thuộc phạm vi `In-Scope` được ánh xạ 1–1 sang GitHub Issues.
- **0% hạng mục `Out-of-Scope`** (Open Banking/API ngân hàng, thanh toán thực, đầu tư tài chính, Deep Learning, OCR hóa đơn, thông báo Zalo/SMS ngoài ứng dụng, đa nền tảng thương mại) được tạo Issue thực thi nhằm ngăn ngừa *Scope Creep*.
- **Đồng bộ Task 03 (`2026-12-14`):** Cột `Estimate (giờ)` được cập nhật theo quy tắc `ROUND(E, 0)` từ bảng PERT (`02_bang_uoc_luong_pert_wbs.md`, tổng `221h` quy tròn nguyên từ `228.83h` giá trị kỳ vọng gốc) và cập nhật `Người thực hiện (R)` sau cân bằng tải `Resource Smoothing` (`03_danh_gia_va_can_bang_nguon_luc.md`).

---

## 2. Bảng ma trận truy vết WBS Cấp 3 → GitHub Issues

| Mã WBS | Tên gói công việc (In-Scope) | Mã & Link Issue | Milestone (WBS Cấp 2) | Người thực hiện (R - GitHub) | Estimate (giờ) | Start Date | Target Date | Phụ thuộc (Depends on) | Trạng thái |
| :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `1.1.1` | Thống nhất đề tài, cập nhật danh sách nhóm và chuẩn hóa kho lưu trữ Git | [#1](https://github.com/Thuyngan2006/project-qldacnttt/issues/1) | `1.1 Khởi tạo và hoạch định phạm vi [SP-01]` | `Thuyngan2006` | `4` | `2026-12-05` | `2026-12-06` | — | Done |
| `1.1.2` | Xác định tổng quan dự án, mục tiêu SMART và các bên liên quan | [#2](https://github.com/Thuyngan2006/project-qldacnttt/issues/2) | `1.1 Khởi tạo và hoạch định phạm vi [SP-01]` | `Thuyngan2006` | `6` | `2026-12-06` | `2026-12-07` | `Depends on #1` | Done |
| `1.1.3` | Xây dựng Tuyên bố phạm vi dự án và chốt các tham số kỹ thuật | [#3](https://github.com/Thuyngan2006/project-qldacnttt/issues/3) | `1.1 Khởi tạo và hoạch định phạm vi [SP-01]` | `chinl272k6-art` | `7` | `2026-12-07` | `2026-12-08` | `Depends on #2` | Todo |
| `1.1.4` | Xây dựng Cấu trúc phân rã công việc (WBS) 3 cấp và Từ điển WBS | [#4](https://github.com/Thuyngan2006/project-qldacnttt/issues/4) | `1.1 Khởi tạo và hoạch định phạm vi [SP-01]` | `DoHoangSon2005` | `7` | `2026-12-08` | `2026-12-09` | `Depends on #3` | Todo |
| `1.1.5` | Lập ma trận trách nhiệm RACI và quy trình kiểm soát thay đổi phạm vi | [#6](https://github.com/Thuyngan2006/project-qldacnttt/issues/6) | `1.1 Khởi tạo và hoạch định phạm vi [SP-01]` | `DuckTrun` | `6` | `2026-12-09` | `2026-12-10` | `Depends on #4` | Todo |
| `1.2.1` | Khảo sát đặc điểm thu – chi sinh viên và chuẩn hóa bộ danh mục mặc định | [#8](https://github.com/Thuyngan2006/project-qldacnttt/issues/8) | `1.2 Khảo sát nghiệp vụ và phân tích yêu cầu [SP-02]` | `chinl272k6-art` | `6` | `2026-12-08` | `2026-12-09` | `Depends on #3` | Todo |
| `1.2.2` | Đặc tả yêu cầu chức năng quản lý thu/chi, ngân sách, cảnh báo và báo cáo | [#5](https://github.com/Thuyngan2006/project-qldacnttt/issues/5) | `1.2 Khảo sát nghiệp vụ và phân tích yêu cầu [SP-02]` | `chinl272k6-art` | `8` | `2026-12-09` | `2026-12-11` | `Depends on #8` | Todo |
| `1.2.3` | Đặc tả yêu cầu phi chức năng và các ràng buộc công nghệ/bảo mật cơ bản | [#7](https://github.com/Thuyngan2006/project-qldacnttt/issues/7) | `1.2 Khảo sát nghiệp vụ và phân tích yêu cầu [SP-02]` | `chinl272k6-art` | `6` | `2026-12-09` | `2026-12-11` | `Depends on #8` | Todo |
| `1.2.4` | Xác định yêu cầu bài toán dự báo, cấu trúc dữ liệu đầu vào và bộ chỉ số sai số | [#9](https://github.com/Thuyngan2006/project-qldacnttt/issues/9) | `1.2 Khảo sát nghiệp vụ và phân tích yêu cầu [SP-02]` | `DuckTrun` | `7` | `2026-12-09` | `2026-12-11` | `Depends on #8` | Todo |
| `1.2.5` | Rà soát và phê duyệt nội bộ tài liệu đặc tả yêu cầu | [#10](https://github.com/Thuyngan2006/project-qldacnttt/issues/10) | `1.2 Khảo sát nghiệp vụ và phân tích yêu cầu [SP-02]` | `Thuyngan2006` | `3` | `2026-12-11` | `2026-12-12` | `Depends on #5, #7, #9` | Todo |
| `1.3.1` | Lựa chọn nền tảng triển khai, công nghệ phát triển và công cụ thực nghiệm dự báo | [#11](https://github.com/Thuyngan2006/project-qldacnttt/issues/11) | `1.3 Thiết kế kiến trúc, dữ liệu và giao diện [SP-02]` | `DoHoangSon2005` | `6` | `2026-12-12` | `2026-12-13` | `Depends on #10` | Todo |
| `1.3.2` | Thiết kế kiến trúc hệ thống và luồng kết nối dữ liệu với mô-đun dự báo | [#12](https://github.com/Thuyngan2006/project-qldacnttt/issues/12) | `1.3 Thiết kế kiến trúc, dữ liệu và giao diện [SP-02]` | `DoHoangSon2005` | `8` | `2026-12-13` | `2026-12-15` | `Depends on #11` | Todo |
| `1.3.3` | Thiết kế mô hình dữ liệu và lược đồ cơ sở dữ liệu | [#13](https://github.com/Thuyngan2006/project-qldacnttt/issues/13) | `1.3 Thiết kế kiến trúc, dữ liệu và giao diện [SP-02]` | `DoHoangSon2005` | `7` | `2026-12-15` | `2026-12-17` | `Depends on #12` | Todo |
| `1.3.4` | Thiết kế giao diện người dùng (UI/UX) cho ứng dụng và màn hình dự báo | [#14](https://github.com/Thuyngan2006/project-qldacnttt/issues/14) | `1.3 Thiết kế kiến trúc, dữ liệu và giao diện [SP-02]` | `chinl272k6-art` | `8` | `2026-12-15` | `2026-12-19` | `Depends on #12` | Todo |
| `1.4.1` | Khởi tạo khung ứng dụng, cấu hình CSDL và quản lý tài khoản/phiên sử dụng cơ bản | [#15](https://github.com/Thuyngan2006/project-qldacnttt/issues/15) | `1.4 Phát triển ứng dụng quản lý chi tiêu và cảnh báo [SP-03]` | `DoHoangSon2005` | `7` | `2026-12-17` | `2026-12-20` | `Depends on #13` | Todo |
| `1.4.2` | Phát triển chức năng quản lý giao dịch thu/chi và phân loại danh mục | [#16](https://github.com/Thuyngan2006/project-qldacnttt/issues/16) | `1.4 Phát triển ứng dụng quản lý chi tiêu và cảnh báo [SP-03]` | `DoHoangSon2005` | `10` | `2026-12-20` | `2026-12-25` | `Depends on #14, #15` | Todo |
| `1.4.3` | Phát triển chức năng thiết lập, theo dõi hạn mức ngân sách theo chu kỳ | [#17](https://github.com/Thuyngan2006/project-qldacnttt/issues/17) | `1.4 Phát triển ứng dụng quản lý chi tiêu và cảnh báo [SP-03]` | `DuckTrun` | `9` | `2026-12-20` | `2026-12-24` | `Depends on #15` | Todo |
| `1.4.4` | Phát triển chức năng cảnh báo tiệm cận và vượt ngưỡng ngân sách | [#18](https://github.com/Thuyngan2006/project-qldacnttt/issues/18) | `1.4 Phát triển ứng dụng quản lý chi tiêu và cảnh báo [SP-03]` | `DuckTrun` | `8` | `2026-12-24` | `2026-12-29` | `Depends on #17` | Todo |
| `1.4.5` | Phát triển chức năng thống kê, báo cáo trực quan và hiển thị kết quả dự báo | [#19](https://github.com/Thuyngan2006/project-qldacnttt/issues/19) | `1.4 Phát triển ứng dụng quản lý chi tiêu và cảnh báo [SP-03]` | `DoHoangSon2005` | `9` | `2026-12-29` | `2027-01-05` | `Depends on #16, #18` | Todo |
| `1.5.1` | Chuẩn bị bộ dữ liệu chi tiêu sinh viên phục vụ thử nghiệm dự báo | [#20](https://github.com/Thuyngan2006/project-qldacnttt/issues/20) | `1.5 Xây dựng dữ liệu và thực nghiệm dự báo đơn giản [SP-04]` | `chinl272k6-art` | `9` | `2026-12-12` | `2026-12-18` | `Depends on #9` | Todo |
| `1.5.2` | Tiền xử lý dữ liệu, chuẩn hóa chuỗi thời gian và phân chia tập kiểm chứng | [#21](https://github.com/Thuyngan2006/project-qldacnttt/issues/21) | `1.5 Xây dựng dữ liệu và thực nghiệm dự báo đơn giản [SP-04]` | `DuckTrun` | `8` | `2026-12-18` | `2026-12-23` | `Depends on #20` | Todo |
| `1.5.3` | Cài đặt các phương pháp dự báo chi tiêu đơn giản đã thống nhất | [#22](https://github.com/Thuyngan2006/project-qldacnttt/issues/22) | `1.5 Xây dựng dữ liệu và thực nghiệm dự báo đơn giản [SP-04]` | `DuckTrun` | `11` | `2026-12-23` | `2026-12-31` | `Depends on #21` | Todo |
| `1.5.4` | Vận hành kịch bản thực nghiệm tái lập được và xuất kết quả dự báo | [#23](https://github.com/Thuyngan2006/project-qldacnttt/issues/23) | `1.5 Xây dựng dữ liệu và thực nghiệm dự báo đơn giản [SP-04]` | `Thuyngan2006` | `6` | `2026-12-31` | `2027-01-05` | `Depends on #22` | Todo |
| `1.6.1` | Tính toán các chỉ số đánh giá sai số và đối chiếu độ chính xác giữa các phương pháp | [#24](https://github.com/Thuyngan2006/project-qldacnttt/issues/24) | `1.6 Đánh giá độ chính xác dự báo và kiểm thử hệ thống [SP-05, SP-06]` | `DuckTrun` | `7` | `2027-01-05` | `2027-01-09` | `Depends on #23` | Todo |
| `1.6.2` | Thiết kế bộ kịch bản kiểm thử (Test Cases) chức năng và tình huống biên | [#25](https://github.com/Thuyngan2006/project-qldacnttt/issues/25) | `1.6 Đánh giá độ chính xác dự báo và kiểm thử hệ thống [SP-05, SP-06]` | `chinl272k6-art` | `6` | `2027-01-05` | `2027-01-09` | `Depends on #19, #23` | Todo |
| `1.6.3` | Thực thi kiểm thử ứng dụng, kiểm chứng công thức ngân sách – cảnh báo – dự báo | [#26](https://github.com/Thuyngan2006/project-qldacnttt/issues/26) | `1.6 Đánh giá độ chính xác dự báo và kiểm thử hệ thống [SP-05, SP-06]` | `chinl272k6-art` | `8` | `2027-01-09` | `2027-01-13` | `Depends on #25` | Todo |
| `1.6.4` | Khắc phục lỗi phát sinh và kiểm thử hồi quy hoàn thiện hệ thống | [#27](https://github.com/Thuyngan2006/project-qldacnttt/issues/27) | `1.6 Đánh giá độ chính xác dự báo và kiểm thử hệ thống [SP-05, SP-06]` | `DoHoangSon2005` | `7` | `2027-01-13` | `2027-01-17` | `Depends on #26` | Todo |
| `1.7.1` | Biên soạn Báo cáo đánh giá độ chính xác các phương pháp dự báo chi tiêu đơn giản | [#28](https://github.com/Thuyngan2006/project-qldacnttt/issues/28) | `1.7 Hoàn thiện tài liệu, báo cáo và nghiệm thu dự án [SP-05, SP-06]` | `Thuyngan2006` | `9` | `2027-01-09` | `2027-01-15` | `Depends on #24` | Todo |
| `1.7.2` | Biên soạn Báo cáo tổng kết đề tài NCKH và hướng dẫn cài đặt/vận hành demo | [#29](https://github.com/Thuyngan2006/project-qldacnttt/issues/29) | `1.7 Hoàn thiện tài liệu, báo cáo và nghiệm thu dự án [SP-05, SP-06]` | `Thuyngan2006` | `8` | `2027-01-17` | `2027-01-23` | `Depends on #27, #28` | Todo |
| `1.7.3` | Hoàn thiện hồ sơ kiểm thử, biên bản nghiệm thu nội bộ và tài liệu trình bày | [#30](https://github.com/Thuyngan2006/project-qldacnttt/issues/30) | `1.7 Hoàn thiện tài liệu, báo cáo và nghiệm thu dự án [SP-05, SP-06]` | `Thuyngan2006` | `6` | `2027-01-17` | `2027-01-23` | `Depends on #27, #29` | Todo |
| `1.7.4` | Trình bày demo, bảo vệ và nghiệm thu dự án với Giảng viên hướng dẫn | [#31](https://github.com/Thuyngan2006/project-qldacnttt/issues/31) | `1.7 Hoàn thiện tài liệu, báo cáo và nghiệm thu dự án [SP-05, SP-06]` | `Thuyngan2006` | `4` | `2027-01-24` | `2027-01-26` | `Depends on #29, #30` | Todo |
