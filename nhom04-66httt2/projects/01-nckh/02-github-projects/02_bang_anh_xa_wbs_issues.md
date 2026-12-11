# Bảng Ánh Xạ WBS – GitHub Issues – Tiến Độ — [task02]

**Thông tin quản lý tài liệu:**

| Thuộc tính                   | Nội dung                                                                                                                                        |
| :--------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Học phần**                 | Quản lý dự án Công nghệ thông tin (QLDACNTT)                                                                                                    |
| **Tên đề tài NCKH**          | Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản |
| **Nhóm thực hiện**           | `nhom04-66httt2` (Lớp học phần: 66HTTT2)                                                                                                        |
| **Giảng viên hướng dẫn**     | TS. Đỗ Oanh Cường                                                                                                                               |
| **Thành viên phụ trách tệp** | Đỗ Hoàng Sơn (`DoHoangSon2005` – Vai trò: Dev/QA)                                                                                                |

---

- **Kho Fork:** https://github.com/Thuyngan2006/project-qldacnttt
- **GitHub Project:** https://github.com/users/Thuyngan2006/projects/2
- **Trang Issues:** https://github.com/Thuyngan2006/project-qldacnttt/issues
- **Căn cứ:** Cây WBS 3 cấp và Từ điển WBS trong `../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`, bảng PERT trong `../../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md`.

> **Quy ước:** Cột `Người thực hiện (R)` lấy GitHub username của thành viên giữ vai trò Responsible chính/phối hợp từ hồ sơ phân công và PERT. Cột `Estimate` lấy giá trị PERT $E$ theo giờ. Ngày `Start Date`/`Target Date` là lịch kế hoạch đã thống nhất để cấu hình trên GitHub Project. Trạng thái ưu tiên lấy từ trạng thái đóng/mở công khai hiện tại của Issue; trạng thái nội bộ chi tiết `Todo / In Progress / In Review / Done` phải được cập nhật đồng bộ trên trường `Status` của Project.

| Mã WBS | Tên gói công việc | Mã & Link Issue | Milestone (WBS Cấp 2) | Người thực hiện (R - GitHub Username) | Estimate (giờ) | Start Date | Target Date | Phụ thuộc (Depends on) | Trạng thái |
| :---: | :--- | :---: | :--- | :--- | ---: | :---: | :---: | :--- | :--- |
| 1.1.1 | Thống nhất đề tài, cập nhật danh sách nhóm và chuẩn hóa kho lưu trữ Git | [#1](https://github.com/Thuyngan2006/project-qldacnttt/issues/1) | 1.1 Khởi tạo & phạm vi | `Thuyngan2006`, `DoHoangSon2005` | 4.17 | 2026-12-01 | 2026-12-03 | Không có | Done (Closed) |
| 1.1.2 | Xác định tổng quan dự án, mục tiêu SMART và các bên liên quan | [#2](https://github.com/Thuyngan2006/project-qldacnttt/issues/2) | 1.1 Khởi tạo & phạm vi | `Thuyngan2006` | 6.17 | 2026-12-03 | 2026-12-05 | Depends on #1 | Done (Closed) |
| 1.1.3 | Xây dựng Tuyên bố phạm vi dự án và chốt các tham số kỹ thuật còn chờ xác nhận | [#3](https://github.com/Thuyngan2006/project-qldacnttt/issues/3) | 1.1 Khởi tạo & phạm vi | `chinl272k6-art`, `Thuyngan2006` | 7.33 | 2026-12-04 | 2026-12-07 | Depends on #1, #2 | Open |
| 1.1.4 | Xây dựng Cấu trúc phân rã công việc (WBS) 3 cấp và Từ điển WBS | [#4](https://github.com/Thuyngan2006/project-qldacnttt/issues/4) | 1.1 Khởi tạo & phạm vi | `DoHoangSon2005` | 7.17 | 2026-12-06 | 2026-12-08 | Depends on #3 | Open |
| 1.1.5 | Lập ma trận trách nhiệm RACI và quy trình kiểm soát thay đổi phạm vi | [#6](https://github.com/Thuyngan2006/project-qldacnttt/issues/6) | 1.1 Khởi tạo & phạm vi | `DuckTrun`, `Thuyngan2006` | 6.17 | 2026-12-07 | 2026-12-10 | Depends on #3, #4 | Open |
| 1.2.1 | Khảo sát đặc điểm thu – chi sinh viên và chuẩn hóa bộ danh mục mặc định | [#8](https://github.com/Thuyngan2006/project-qldacnttt/issues/8) | 1.2 Khảo sát & phân tích | `chinl272k6-art` | 6.17 | 2026-12-08 | 2026-12-10 | Depends on #3 | Open |
| 1.2.2 | Đặc tả yêu cầu chức năng quản lý thu/chi, ngân sách, cảnh báo và báo cáo | [#5](https://github.com/Thuyngan2006/project-qldacnttt/issues/5) | 1.2 Khảo sát & phân tích | `chinl272k6-art` | 8.33 | 2026-12-08 | 2026-12-11 | Depends on #8 | Open |
| 1.2.3 | Đặc tả yêu cầu phi chức năng và các ràng buộc công nghệ/bảo mật cơ bản | [#7](https://github.com/Thuyngan2006/project-qldacnttt/issues/7) | 1.2 Khảo sát & phân tích | `chinl272k6-art`, `DuckTrun` | 6.17 | 2026-12-09 | 2026-12-11 | Depends on #8 | Open |
| 1.2.4 | Xác định yêu cầu bài toán dự báo, cấu trúc dữ liệu đầu vào và bộ chỉ số sai số | [#9](https://github.com/Thuyngan2006/project-qldacnttt/issues/9) | 1.2 Khảo sát & phân tích | `DuckTrun`, `chinl272k6-art` | 7.33 | 2026-12-09 | 2026-12-12 | Depends on #8 | Open |
| 1.2.5 | Rà soát và phê duyệt nội bộ tài liệu đặc tả yêu cầu | [#10](https://github.com/Thuyngan2006/project-qldacnttt/issues/10) | 1.2 Khảo sát & phân tích | `Thuyngan2006`, `chinl272k6-art` | 3.17 | 2026-12-11 | 2026-12-12 | Depends on #5, #7, #9 | Open |
| 1.3.1 | Lựa chọn nền tảng triển khai, công nghệ phát triển và công cụ thực nghiệm dự báo | [#11](https://github.com/Thuyngan2006/project-qldacnttt/issues/11) | 1.3 Thiết kế hệ thống | `DoHoangSon2005`, `DuckTrun` | 6.17 | 2026-12-13 | 2026-12-15 | Depends on #10 | Open |
| 1.3.2 | Thiết kế kiến trúc hệ thống và luồng kết nối dữ liệu với mô-đun dự báo | [#12](https://github.com/Thuyngan2006/project-qldacnttt/issues/12) | 1.3 Thiết kế hệ thống | `DoHoangSon2005` | 8.17 | 2026-12-14 | 2026-12-17 | Depends on #11 | Open |
| 1.3.3 | Thiết kế mô hình dữ liệu và lược đồ cơ sở dữ liệu | [#13](https://github.com/Thuyngan2006/project-qldacnttt/issues/13) | 1.3 Thiết kế hệ thống | `DoHoangSon2005` | 7.33 | 2026-12-14 | 2026-12-17 | Depends on #11 | Open |
| 1.3.4 | Thiết kế giao diện người dùng (UI/UX) cho ứng dụng và màn hình dự báo | [#14](https://github.com/Thuyngan2006/project-qldacnttt/issues/14) | 1.3 Thiết kế hệ thống | `chinl272k6-art`, `DoHoangSon2005` | 8.17 | 2026-12-16 | 2026-12-19 | Depends on #11 | Open |
| 1.4.1 | Khởi tạo khung ứng dụng, cấu hình CSDL và quản lý tài khoản/phiên sử dụng cơ bản | [#15](https://github.com/Thuyngan2006/project-qldacnttt/issues/15) | 1.4 Phát triển ứng dụng | `DoHoangSon2005` | 7.33 | 2026-12-20 | 2026-12-22 | Depends on #12, #13 | Open |
| 1.4.2 | Phát triển chức năng quản lý giao dịch thu/chi và phân loại danh mục | [#16](https://github.com/Thuyngan2006/project-qldacnttt/issues/16) | 1.4 Phát triển ứng dụng | `DoHoangSon2005` | 10.33 | 2026-12-21 | 2026-12-25 | Depends on #15 | Open |
| 1.4.3 | Phát triển chức năng thiết lập, theo dõi hạn mức ngân sách theo chu kỳ | [#17](https://github.com/Thuyngan2006/project-qldacnttt/issues/17) | 1.4 Phát triển ứng dụng | `DoHoangSon2005` | 9.33 | 2026-12-23 | 2026-12-27 | Depends on #15 | Open |
| 1.4.4 | Phát triển chức năng cảnh báo tiệm cận và vượt ngưỡng ngân sách | [#18](https://github.com/Thuyngan2006/project-qldacnttt/issues/18) | 1.4 Phát triển ứng dụng | `DoHoangSon2005` | 8.17 | 2026-12-26 | 2026-12-30 | Depends on #17 | Open |
| 1.4.5 | Phát triển chức năng thống kê, báo cáo trực quan và hiển thị kết quả dự báo | [#19](https://github.com/Thuyngan2006/project-qldacnttt/issues/19) | 1.4 Phát triển ứng dụng | `chinl272k6-art`, `DoHoangSon2005` | 9.33 | 2026-12-28 | 2027-01-05 | Depends on #16, #18 | Open |
| 1.5.1 | Chuẩn bị bộ dữ liệu chi tiêu sinh viên phục vụ thử nghiệm dự báo | [#20](https://github.com/Thuyngan2006/project-qldacnttt/issues/20) | 1.5 Dữ liệu & dự báo | `chinl272k6-art`, `DuckTrun` | 9.33 | 2026-12-26 | 2027-01-01 | Depends on #10 | Open |
| 1.5.2 | Tiền xử lý dữ liệu, chuẩn hóa chuỗi thời gian và phân chia tập kiểm chứng | [#21](https://github.com/Thuyngan2006/project-qldacnttt/issues/21) | 1.5 Dữ liệu & dự báo | `DuckTrun` | 8.33 | 2026-12-31 | 2027-01-03 | Depends on #20 | Open |
| 1.5.3 | Cài đặt các phương pháp dự báo chi tiêu đơn giản đã thống nhất | [#22](https://github.com/Thuyngan2006/project-qldacnttt/issues/22) | 1.5 Dữ liệu & dự báo | `DuckTrun` | 11.33 | 2027-01-01 | 2027-01-04 | Depends on #21 | Open |
| 1.5.4 | Vận hành kịch bản thực nghiệm tái lập được và xuất kết quả dự báo | [#23](https://github.com/Thuyngan2006/project-qldacnttt/issues/23) | 1.5 Dữ liệu & dự báo | `DuckTrun` | 6.33 | 2027-01-03 | 2027-01-05 | Depends on #22 | Open |
| 1.6.1 | Tính toán các chỉ số đánh giá sai số và đối chiếu độ chính xác giữa các phương pháp | [#24](https://github.com/Thuyngan2006/project-qldacnttt/issues/24) | 1.6 Đánh giá & kiểm thử | `DuckTrun`, `Thuyngan2006` | 7.33 | 2027-01-05 | 2027-01-09 | Depends on #23 | Open |
| 1.6.2 | Thiết kế bộ kịch bản kiểm thử (Test Cases) chức năng và tình huống biên | [#25](https://github.com/Thuyngan2006/project-qldacnttt/issues/25) | 1.6 Đánh giá & kiểm thử | `chinl272k6-art` | 6.17 | 2027-01-06 | 2027-01-11 | Depends on #19 | Open |
| 1.6.3 | Thực thi kiểm thử ứng dụng, kiểm chứng công thức ngân sách – cảnh báo – dự báo | [#26](https://github.com/Thuyngan2006/project-qldacnttt/issues/26) | 1.6 Đánh giá & kiểm thử | `DoHoangSon2005`, `chinl272k6-art` | 8.33 | 2027-01-10 | 2027-01-15 | Depends on #24, #25 | Open |
| 1.6.4 | Khắc phục lỗi phát sinh và kiểm thử hồi quy hoàn thiện hệ thống | [#27](https://github.com/Thuyngan2006/project-qldacnttt/issues/27) | 1.6 Đánh giá & kiểm thử | `DoHoangSon2005`, `DuckTrun` | 7.33 | 2027-01-13 | 2027-01-17 | Depends on #26 | Open |
| 1.7.1 | Biên soạn Báo cáo đánh giá độ chính xác các phương pháp dự báo chi tiêu đơn giản | [#28](https://github.com/Thuyngan2006/project-qldacnttt/issues/28) | 1.7 Báo cáo & nghiệm thu | `Thuyngan2006`, `DuckTrun` | 9.33 | 2027-01-18 | 2027-01-22 | Depends on #24 | Open |
| 1.7.2 | Biên soạn Báo cáo tổng kết đề tài NCKH và hướng dẫn cài đặt/vận hành demo | [#29](https://github.com/Thuyngan2006/project-qldacnttt/issues/29) | 1.7 Báo cáo & nghiệm thu | `Thuyngan2006` | 8.17 | 2027-01-18 | 2027-01-24 | Depends on #27, #28 | Open |
| 1.7.3 | Hoàn thiện hồ sơ kiểm thử, biên bản nghiệm thu nội bộ và tài liệu trình bày | [#30](https://github.com/Thuyngan2006/project-qldacnttt/issues/30) | 1.7 Báo cáo & nghiệm thu | `Thuyngan2006`, `chinl272k6-art` | 6.17 | 2027-01-20 | 2027-01-25 | Depends on #26, #27 | Open |
| 1.7.4 | Trình bày demo, bảo vệ và nghiệm thu dự án với Giảng viên hướng dẫn | [#31](https://github.com/Thuyngan2006/project-qldacnttt/issues/31) | 1.7 Báo cáo & nghiệm thu | `Thuyngan2006`, `chinl272k6-art`, `DoHoangSon2005`, `DuckTrun` | 4.17 | 2027-01-24 | 2027-01-26 | Depends on #29, #30 | Open |

## Tổng hợp ánh xạ

- Tổng số gói WBS Cấp 3 trong phạm vi: **29** gói.
- Tổng số Issue thực thi ánh xạ: **29** Issue (`#1–#31`, bỏ trống do thứ tự Issue không liên tục ở giai đoạn 1.1/1.2).
- Không tạo Issue thực thi cho hạng mục `Out-of-Scope`.
- Milestone Due date đối chiếu với cấu hình nhóm:
  - `1.1`: 2026-12-10
  - `1.2`: 2026-12-12
  - `1.3`: 2026-12-19
  - `1.4`: 2027-01-05
  - `1.5`: 2027-01-05
  - `1.6`: 2027-01-17
  - `1.7`: 2027-01-26

