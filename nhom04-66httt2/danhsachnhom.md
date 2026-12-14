# Danh Sách Nhóm Và Phân Công Nhiệm Vụ

## 1. Thông Tin Chung

- **Tên nhóm:** nhom04-66httt2
- **Tên lớp học phần:** 66HTTT2
- **Tên đề tài / dự án:** Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản
- **Giảng viên hướng dẫn:** TS.Đỗ Oanh Cường

---

## 2. Danh Sách Thành Viên

| STT | Họ và Tên        | Mã Sinh Viên | Lớp Sinh Hoạt | Vai Trò Trong Dự Án | Nhiệm Vụ Phân Công                         | Tỷ Lệ Đóng Góp (%) | Email                      |
| :-: | :--------------- | :----------: | :-----------: | :------------------ | :----------------------------------------- | :----------------: | :------------------------- |
|  1  | Vi Thị Thúy Ngân |  2451160815  |    66HTTT2    | Nhóm trưởng (PM)    | Tổng quan & Mục tiêu dự án                 |        100%        | vyngan2702203@gmail.com    |
|  2  | Nguyễn Linh Chi  |  2451160750  |    66HTTT2    | Thành viên (BA)     | Tuyên bố phạm vi dự án                     |        100%        | chinl272k6@gmail.com       |
|  3  | Đỗ Hoàng Sơn     |  2451160820  |    66HTTT2    | Thành viên (Dev/QA) | Cấu trúc phân rã công việc                 |        100%        | nndncm@gmail.com           |
|  4  | Trần Đức Trung   |  2251162191  |    64HTTT1    | Thành viên (Dev/QA) | Phân công trách nhiệm và kiểm soát phạm vi |        100%        | trungductran2004@gmail.com |

---

## 3. Cấu Trúc Thư Mục Và Danh Mục Bàn Giao (Deliverables)

Toàn bộ hồ sơ quản lý dự án và mã nguồn (nếu có) phải được đặt trong thư mục nhóm theo cấu trúc khuyến nghị:

```text
nhom04-66httt2/
├── danhsachnhom.md              # Tệp tin thông tin nhóm này
├── README.md                    # (Tùy chọn) Tổng quan dự án và hướng dẫn xem tài liệu/chạy demo
├── docs/                        # Hồ sơ quản lý dự án và báo cáo đồ án
│   ├── 01_project_charter/      # Tôn chỉ dự án, tuyên bố phạm vi
│   ├── 02_ke_hoach/             # WBS, biểu đồ Gantt (.mpp/.xlsx), kế hoạch chi phí và nhân lực
│   ├── 03_giam_sat_rui_ro/      # Sổ đăng ký rủi ro, biên bản họp, báo cáo tiến độ
│   └── baocao_doan.pdf          # Báo cáo tổng kết đồ án
└── src/                         # (Nếu có) Mã nguồn sản phẩm / prototype minh họa
    ├── backend/
    ├── frontend/
    └── database/
```

---

## 4. Hướng Dẫn Mở Tài Liệu Và Thực Thi Mã Nguồn (Nếu Có)

### 4.1. Công cụ và môi trường yêu cầu

- Công cụ quản lý dự án: GitHub Issues, GitHub Projects, Visual Studio Code, draw.io
- Hệ điều hành (nếu có mã nguồn): Windows 11 / Linux (Ubuntu)
- Nền tảng thực thi (nếu có mã nguồn): Node.js / PHP / Python (tùy cấu trúc `src/` hiện có của nhóm)
- Cơ sở dữ liệu (nếu có mã nguồn): MySQL / SQLite / JSON (tùy cấu hình trong thư mục `database/`)

### 4.2. Các bước xem hồ sơ dự án và khởi chạy (khi bổ sung mã nguồn)

1. Bước 1: Chuyển sang nhánh làm việc của nhóm (`git checkout nhom04-66httt2` và `git pull origin nhom04-66httt2`).
2. Bước 2: Xem bộ hồ sơ quản lý dự án NCKH tại `nhom04-66httt2/projects/01-nckh/` (`01-pham-vi-du-an/`, `02-github-projects/`, `03-uoc-luong-nguon-luc/`) và theo dõi tiến độ trực tuyến tại GitHub Project (`https://github.com/users/Thuyngan2006/projects/2`).
3. Bước 3: Khi triển khai mã nguồn ở giai đoạn phát triển (`src/`), cài đặt gói phụ thuộc theo hướng dẫn cài đặt và khởi chạy bản demo cục bộ để kiểm thử và nghiệm thu.
