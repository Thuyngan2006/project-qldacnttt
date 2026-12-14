# Cấu Hình GitHub Project & Chuẩn Quy Trình — [task02]

**Thông tin quản lý tài liệu:**

| Thuộc tính                   | Nội dung                                                                                                                                        |
| :--------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Học phần**                 | Quản lý dự án Công nghệ thông tin (QLDACNTT)                                                                                                    |
| **Tên đề tài NCKH**          | Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản |
| **Nhóm thực hiện**           | `nhom04-66httt2` (Lớp học phần: 66HTTT2)                                                                                                        |
| **Giảng viên hướng dẫn**     | TS. Đỗ Oanh Cường                                                                                                                               |
| **Thành viên phụ trách tệp** | Vi Thị Thúy Ngân (`Thuyngan2006` – Vai trò: PM)                                                                                                 |

---

## 1. Liên kết hạ tầng GitHub & Phân quyền truy cập

- **Kho lưu trữ gốc (Upstream):** https://github.com/oanhcuongdo/project-qldacnttt
- **Kho Fork của nhóm:** https://github.com/Thuyngan2006/project-qldacnttt
- **Nhánh phát triển nhóm:** `nhom04-66httt2` (https://github.com/Thuyngan2006/project-qldacnttt/tree/nhom04-66httt2)
- **URL tab Issues của kho Fork:** https://github.com/Thuyngan2006/project-qldacnttt/issues
- **URL GitHub Project (Public):** https://github.com/users/Thuyngan2006/projects/2
- **Cấu hình quyền truy cập:**
  - Đã bật tính năng **Issues** trên kho Fork.
  - GitHub Project `[QLDACNTT] nhom04-66httt2 - Ứng dụng quản lý chi tiêu & dự báo cho sinh viên` đã liên kết với kho Fork, đặt chế độ **Public** và cấp quyền **Write** cho đầy đủ các thành viên (`Thuyngan2006`, `chinl272k6-art`, `DoHoangSon2005`, `DuckTrun`).

---

## 2. Danh sách Milestones (Ánh xạ WBS Cấp 2)

| STT | Tên Milestone (WBS Cấp 2)                                              | Sản phẩm liên quan | Ngày hoàn thành dự kiến (Due date) | Mục tiêu giai đoạn                                                                 |
| :-: | :--------------------------------------------------------------------- | :----------------: | :--------------------------------: | :--------------------------------------------------------------------------------- |
|  1  | `1.1 Khởi tạo và hoạch định phạm vi [SP-01]`                           |      `SP-01`       |            `2026-12-10`            | Hoàn thiện bộ hồ sơ phạm vi TASK 01 & chuẩn hóa kho Git                            |
|  2  | `1.2 Khảo sát nghiệp vụ và phân tích yêu cầu [SP-02]`                  |      `SP-02`       |            `2026-12-12`            | Chốt danh mục chi tiêu sinh viên, đặc tả chức năng/phi chức năng & bài toán dự báo |
|  3  | `1.3 Thiết kế kiến trúc, dữ liệu và giao diện [SP-02]`                 |      `SP-02`       |            `2026-12-19`            | Hoàn thiện tech stack, kiến trúc hệ thống, ERD và wireframe UI/UX                  |
|  4  | `1.4 Phát triển ứng dụng quản lý chi tiêu và cảnh báo [SP-03]`         |      `SP-03`       |            `2027-01-05`            | Xây dựng ứng dụng thu/chi, hạn mức ngân sách, cảnh báo & thống kê/dự báo           |
|  5  | `1.5 Xây dựng dữ liệu và thực nghiệm dự báo đơn giản [SP-04]`          |      `SP-04`       |            `2027-01-05`            | Chuẩn bị dữ liệu sinh viên, tiền xử lý, cài đặt & chạy thực nghiệm tái lập được    |
|  6  | `1.6 Đánh giá độ chính xác dự báo và kiểm thử hệ thống [SP-05, SP-06]` |  `SP-05`, `SP-06`  |            `2027-01-17`            | Tính sai số dự báo, thiết kế & thực thi Test Cases, sửa lỗi hồi quy                |
|  7  | `1.7 Hoàn thiện tài liệu, báo cáo và nghiệm thu dự án [SP-05, SP-06]`  |  `SP-05`, `SP-06`  |            `2027-01-26`            | Biên soạn báo cáo đánh giá dự báo, báo cáo tổng kết NCKH, hướng dẫn demo & bảo vệ  |

---

## 3. Bộ nhãn phân loại chuẩn (Labels)

Nhóm thiết lập các nhãn theo loại công việc, mức độ ưu tiên, kiểm soát phạm vi/trạng thái và sản phẩm bàn giao (`SP-01` – `SP-06`):

- **Loại công việc:** `type:research`, `type:docs`, `type:design`, `type:dev`, `type:test`, `type:change-request`
- **Mức độ ưu tiên:** `priority:high`, `priority:medium`, `priority:low`
- **Kiểm soát trạng thái & phạm vi:** `blocked`, `out-of-scope`
- **Sản phẩm bàn giao:** `SP-01`, `SP-02`, `SP-03`, `SP-04`, `SP-05`, `SP-06`

---

## 4. Custom Fields & 3 Khung nhìn (Views) trên GitHub Project

### 4.1. Custom Fields

- **`Status`** _(Single select)_: `Todo`, `In Progress`, `In Review`, `Done`
- **`Phase`** _(Single select)_: `1.1` đến `1.7`
- **`Priority`** _(Single select)_: `High`, `Medium`, `Low`
- **`Estimate`** _(Number)_: Ước lượng giờ công (`h`)
- **`Start Date`** _(Date)_: Ngày bắt đầu dự kiến
- **`Target Date`** _(Date)_: Ngày hoàn thành dự kiến

### 4.2. 3 Khung nhìn (Views)

1. **`Table`**: Hiển thị các cột `Title`, `Assignees`, `Status`, `Labels`, `Milestone`, `Phase`, `Priority`, `Estimate`, `Start Date`, `Target Date` và nhóm theo **Milestone**.
2. **`Board`**: Hiển thị 4 cột trạng thái `Todo`, `In Progress`, `In Review`, `Done`.
3. **`Road Map`**: Hiển thị thanh tiến độ dựa trên cặp ngày `Start Date` và `Target Date`.

---

## 5. Biểu mẫu mô tả Issue chuẩn (Issue Template)

```markdown
### (1) Mã WBS

WBS-x.y.z - <Tên gói công việc>

### (2) Mô tả công việc

<Mô tả nội dung công việc cần thực hiện theo Từ điển WBS và phạm vi đã thống nhất>

### (3) Sản phẩm đầu ra (Deliverable)

<Mã SP-0x - Tên tài liệu, báo cáo hoặc mô-đun đầu ra dự kiến>

### (4) Phụ thuộc công việc

Depends on #<id> (hoặc "Không có")

### (5) Tiêu chí nghiệm thu (Acceptance Criteria)

- [ ] Tiêu chí nghiệm thu 1 đo lường và kiểm chứng được
- [ ] Tiêu chí nghiệm thu 2 đo lường và kiểm chứng được
```

---

## 6. Ảnh chụp màn hình minh chứng 3 Views và quy trình kiểm duyệt Issue

### 6.1. Khung nhìn `Table` (Nhóm theo Milestone)
![Table View](images/table_view.png)

### 6.2. Khung nhìn `Board` (Kanban theo cột Status)
![Board View](images/board_view.png)

### 6.3. Khung nhìn `Road Map` (Tiến độ theo Start Date – Target Date)
![Roadmap View](images/roadmap_view.png)

### 6.4. Mẫu kiểm duyệt vòng đời Issue (`In Review` / `Done`)
![Issue Review Sample](images/issue_review_sample.png)
