# Checklist Kiểm Tra Và Nghiệm Thu Nguồn Lực, Ước Lượng & Cân Bằng Tải — [task03]

**Thông tin quản lý tài liệu:**

| Thuộc tính               | Nội dung                                                                                                                                        |
| :----------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Học phần**             | Quản lý dự án Công nghệ thông tin (QLDACNTT)                                                                                                    |
| **Nhóm thực hiện**       | `nhom04-66httt2` (Lớp học phần: 66HTTT2)                                                                                                        |
| **Tên đề tài NCKH**      | Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản |
| **Giảng viên hướng dẫn** | TS. Đỗ Oanh Cường                                                                                                                               |
| **Nhánh làm việc**       | `nhom04-66httt2`                                                                                                                                |

---

## 1. Kiểm tra tính đầy đủ của phạm vi WBS và ánh xạ GitHub Issues

- [x] Đầy đủ **31/31** gói công việc WBS Cấp 3 (`1.1.1` – `1.7.4`) thuộc phạm vi `In-Scope` được liệt kê và ánh xạ 1–1 sang GitHub Issues.
- [x] Không tạo Issue thực thi cho các hạng mục nằm ngoài phạm vi (`Out-of-Scope`) đã loại trừ trong Tuyên bố phạm vi.
- [x] Mọi gói WBS Cấp 3 đều có đầy đủ các thông tin: mã/tên WBS, Issue liên kết, Milestone (WBS Cấp 2), người thực hiện chính (`R`), `Estimate` (giờ), `Start Date`, `Target Date`, quan hệ phụ thuộc (`Depends on`) và trạng thái.
- [x] Các Issue có tiêu chí nghiệm thu (`Acceptance Criteria`) rõ ràng, kiểm chứng được và được cập nhật trạng thái đồng bộ trên GitHub Project.

---

## 2. Kiểm tra cơ cấu nhân sự, ước lượng nỗ lực và cân bằng tải

- [x] Xác định rõ vai trò chính và phạm vi trách nhiệm của **4/4 thành viên** (`Thuyngan2006` – PM, `chinl272k6-art` – BA, `DoHoangSon2005` – Dev/QA, `DuckTrun` – Dev/QA).
- [x] Tổng giờ ước lượng toàn dự án là **216 giờ**, cộng khớp giữa các gói WBS Cấp 3, bảng ánh xạ và bảng thống kê nguồn lực.
- [x] Tải công việc của từng thành viên (`44h` / `58h` / `57h` / `57h`) đã được rà soát, cân đối theo năng lực chuyên môn và lịch trình từng giai đoạn, tránh dồn quá tải cục bộ.
- [x] Các mối quan hệ phụ thuộc `Depends on` và luồng thực hiện song song (`1.4.x` và `1.5.x`) được sắp xếp hợp lý, không tạo vòng phụ thuộc hoặc xung đột mốc thời gian.
- [x] Đã liệt kê đầy đủ các rủi ro nguồn lực trọng yếu (`RR-01` đến `RR-05`) cùng dấu hiệu nhận biết và biện pháp ứng phó/điều tiết cụ thể.

---

## 3. Kiểm tra quy trình Git, cấu trúc thư mục và sẵn sàng nghiệm thu

- [x] Tất cả tệp tài liệu của Task 03 nằm đúng đường dẫn `nhom04-66httt2/projects/01-nckh/03-uoc-luong-nguon-luc/`.
- [x] Không chỉnh sửa tệp mẫu gốc (`_template_nhom`, `README.md`) và không đẩy tệp tạm/tệp rác lên kho lưu trữ.
- [x] Mỗi thành viên tự thực hiện commit và push trực tiếp bằng tài khoản GitHub cá nhân của mình lên nhánh `nhom04-66httt2`.
- [x] Đã rà soát toàn bộ nội dung trước khi đẩy lên nhánh và cập nhật vào Pull Request để phục vụ đánh giá, thuyết trình và nghiệm thu.
