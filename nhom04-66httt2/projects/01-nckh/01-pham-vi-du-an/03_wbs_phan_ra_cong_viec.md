# CẤU TRÚC PHÂN RÃ CÔNG VIỆC (WBS) VÀ TỪ ĐIỂN WBS

**Thông tin quản lý tài liệu:**

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Học phần** | Quản lý dự án Công nghệ thông tin (QLDACNTT) |
| **Tên đề tài NCKH** | Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản |
| **Nhóm thực hiện** | `nhom04-66httt2` (Lớp học phần: 66HTTT2) |
| **Giảng viên hướng dẫn** | TS. Đỗ Oanh Cường |
| **Thành viên phụ trách tài liệu** | Đỗ Hoàng Sơn (MSV: 2451160820 – Vai trò: Dev/QA) |
| **Tài liệu căn cứ** | `02_tuyen_bo_pham_vi.md`, `danhsachnhom.md` |
| **Trạng thái tài liệu** | Bản dự thảo v1.0 – Đồng bộ với Tuyên bố phạm vi dự án |

---

## 1. MỤC TIÊU VÀ NGUYÊN TẮC XÂY DỰNG WBS

### 1.1. Mục đích
Tài liệu Cấu trúc phân rã công việc (*Work Breakdown Structure – WBS*) phân rã toàn bộ phạm vi công việc của đề tài NCKH thành các hạng mục và gói công việc cụ thể, làm cơ sở trực tiếp để:
- Lập ma trận phân công trách nhiệm **RACI** và kiểm soát thay đổi phạm vi (`04_raci_va_kiem_soat_pham_vi.md`).
- Ước lượng khối lượng công việc, lập lịch trình thực hiện và theo dõi tiến độ của 04 thành viên nhóm `nhom04-66httt2`.
- Đảm bảo mọi sản phẩm bàn giao (`SP-01` đến `SP-06`) trong `02_tuyen_bo_pham_vi.md` đều có công việc tương ứng thực hiện và kiểm chứng.

### 1.2. Cấu trúc phân cấp và quy tắc 100%
- **Cấu trúc 3 cấp:**
  - **Cấp 1 (`1`):** Dự án tổng thể.
  - **Cấp 2 (`1.1` – `1.7`):** 07 Giai đoạn / Hạng mục công việc chính, tương ứng trực tiếp với 07 nhóm công việc tại Mục 3 của `02_tuyen_bo_pham_vi.md`.
  - **Cấp 3 (`1.x.y`):** 29 Gói công việc (*Work Packages*) độc lập ở mức đủ chi tiết để giao việc, định nghĩa đầu ra dự kiến và kiểm soát nghiệm thu.
- **Tuân thủ nguyên tắc 100% (*100% Rule*):** WBS bao phủ toàn bộ công việc thuộc phạm vi `In-Scope` (ứng dụng quản lý chi tiêu, cảnh báo vượt ngân sách, nghiên cứu/thử nghiệm/đánh giá các phương pháp dự báo đơn giản và hồ sơ quản lý dự án) và loại trừ hoàn toàn các hạng mục `Out-of-Scope` (Open Banking, thanh toán thực, đầu tư tài chính, Deep Learning, OCR, đa nền tảng thương mại...).

---

## 2. SƠ ĐỒ CÂY PHÂN RÃ CÔNG VIỆC (WBS TREE)

```text
1. Dự án: Ứng dụng quản lý chi tiêu, cảnh báo vượt ngân sách cho sinh viên & đánh giá phương pháp dự báo đơn giản
├── 1.1. Khởi tạo và hoạch định phạm vi dự án [SP-01]
│   ├── 1.1.1. Thống nhất đề tài, cập nhật danh sách nhóm và chuẩn hóa kho lưu trữ Git
│   ├── 1.1.2. Xác định tổng quan dự án, mục tiêu SMART và các bên liên quan
│   ├── 1.1.3. Xây dựng Tuyên bố phạm vi dự án và chốt các tham số kỹ thuật còn chờ xác nhận
│   ├── 1.1.4. Xây dựng Cấu trúc phân rã công việc (WBS) 3 cấp và Từ điển WBS
│   └── 1.1.5. Lập ma trận trách nhiệm RACI và quy trình kiểm soát thay đổi phạm vi
│
├── 1.2. Khảo sát nghiệp vụ và phân tích yêu cầu [SP-02]
│   ├── 1.2.1. Khảo sát đặc điểm thu – chi sinh viên và chuẩn hóa bộ danh mục mặc định
│   ├── 1.2.2. Đặc tả yêu cầu chức năng quản lý thu/chi, ngân sách, cảnh báo và báo cáo
│   ├── 1.2.3. Đặc tả yêu cầu phi chức năng và các ràng buộc công nghệ/bảo mật cơ bản
│   ├── 1.2.4. Xác định yêu cầu bài toán dự báo, cấu trúc dữ liệu đầu vào và bộ chỉ số sai số
│   └── 1.2.5. Rà soát và phê duyệt nội bộ tài liệu đặc tả yêu cầu
│
├── 1.3. Thiết kế kiến trúc, dữ liệu và giao diện [SP-02]
│   ├── 1.3.1. Lựa chọn nền tảng triển khai, công nghệ phát triển và công cụ thực nghiệm dự báo
│   ├── 1.3.2. Thiết kế kiến trúc hệ thống và luồng kết nối dữ liệu với mô-đun dự báo
│   ├── 1.3.3. Thiết kế mô hình dữ liệu và lược đồ cơ sở dữ liệu
│   └── 1.3.4. Thiết kế giao diện người dùng (UI/UX) cho ứng dụng và màn hình dự báo
│
├── 1.4. Phát triển ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách [SP-03]
│   ├── 1.4.1. Khởi tạo khung ứng dụng, cấu hình CSDL và quản lý tài khoản/phiên sử dụng cơ bản
│   ├── 1.4.2. Phát triển chức năng quản lý giao dịch thu/chi và phân loại danh mục
│   ├── 1.4.3. Phát triển chức năng thiết lập, theo dõi hạn mức ngân sách theo chu kỳ
│   ├── 1.4.4. Phát triển chức năng cảnh báo tiệm cận và vượt ngưỡng ngân sách
│   └── 1.4.5. Phát triển chức năng thống kê, báo cáo trực quan và hiển thị kết quả dự báo
│
├── 1.5. Xây dựng dữ liệu và thực nghiệm các phương pháp dự báo chi tiêu đơn giản [SP-04]
│   ├── 1.5.1. Chuẩn bị bộ dữ liệu chi tiêu sinh viên phục vụ thử nghiệm dự báo
│   ├── 1.5.2. Tiền xử lý dữ liệu, chuẩn hóa chuỗi thời gian và phân chia tập kiểm chứng
│   ├── 1.5.3. Cài đặt các phương pháp dự báo chi tiêu đơn giản đã thống nhất
│   └── 1.5.4. Vận hành kịch bản thực nghiệm tái lập được và xuất kết quả dự báo
│
├── 1.6. Đánh giá độ chính xác dự báo và kiểm thử hệ thống [SP-05, SP-06]
│   ├── 1.6.1. Tính toán các chỉ số đánh giá sai số và đối chiếu độ chính xác giữa các phương pháp
│   ├── 1.6.2. Thiết kế bộ kịch bản kiểm thử (Test Cases) chức năng và tình huống biên
│   ├── 1.6.3. Thực thi kiểm thử ứng dụng, kiểm chứng công thức ngân sách – cảnh báo – dự báo
│   └── 1.6.4. Khắc phục lỗi phát sinh và kiểm thử hồi quy hoàn thiện hệ thống
│
└── 1.7. Hoàn thiện tài liệu, báo cáo và nghiệm thu dự án [SP-05, SP-06]
    ├── 1.7.1. Biên soạn Báo cáo đánh giá độ chính xác các phương pháp dự báo chi tiêu đơn giản
    ├── 1.7.2. Biên soạn Báo cáo tổng kết đề tài NCKH và hướng dẫn cài đặt/vận hành demo
    ├── 1.7.3. Hoàn thiện hồ sơ kiểm thử, biên bản nghiệm thu nội bộ và tài liệu trình bày
    └── 1.7.4. Trình bày demo, bảo vệ và nghiệm thu dự án với Giảng viên hướng dẫn
```

---

## 3. TỪ ĐIỂN WBS (WBS DICTIONARY)

Bảng từ điển dưới đây mô tả chi tiết phạm vi công việc và đầu ra dự kiến cho từng gói công việc ở **Cấp 3**:

### 3.1. Giai đoạn 1.1 – Khởi tạo và hoạch định phạm vi dự án

| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến |
| :---: | :--- | :--- | :--- |
| **1.1.1** | Thống nhất đề tài, cập nhật danh sách nhóm và chuẩn hóa kho lưu trữ Git | Thống nhất tên đề tài NCKH, giảng viên hướng dẫn; điền đầy đủ thông tin thật của 04 thành viên vào `danhsachnhom.md`; thiết lập đúng cấu trúc thư mục `nhom04-66httt2/projects/01-nckh/01-pham-vi-du-an/` và quy tắc commit gắn `[task01]` trên nhánh `nhom04-66httt2`. | - Tệp `danhsachnhom.md` hoàn chỉnh, không còn nội dung giữ chỗ.<br>- Cấu trúc thư mục chuẩn trên nhánh `nhom04-66httt2`. |
| **1.1.2** | Xác định tổng quan dự án, mục tiêu SMART và các bên liên quan | Phân tích bối cảnh, bài toán thực tế quản lý chi tiêu của sinh viên; xây dựng mục tiêu dự án theo tiêu chí SMART; xác định sản phẩm cốt lõi và danh sách các bên liên quan chính (nhóm thực hiện, GVHD, sinh viên khảo sát/sử dụng thử). | - Tệp `01_tong_quan_va_muc_tieu.md` hoàn chỉnh. |
| **1.1.3** | Xây dựng Tuyên bố phạm vi dự án và chốt các tham số kỹ thuật | Lập danh mục sản phẩm bàn giao (`SP-01` đến `SP-06`) kèm tiêu chí nghiệm thu; phân định ranh giới `In-Scope` và `Out-of-Scope`; xác định giả định, ràng buộc; tổ chức họp nhóm để thống nhất các tham số còn đánh dấu `[NHÓM CẦN XÁC NHẬN]` (nền tảng, phương pháp dự báo, bộ chỉ số, dữ liệu, ngưỡng cảnh báo, mốc thời gian). | - Tệp `02_tuyen_bo_pham_vi.md` đã chốt đầy đủ tham số, không còn mục chờ xác nhận.<br>- Biên bản thống nhất tham số phạm vi nội bộ. |
| **1.1.4** | Xây dựng Cấu trúc phân rã công việc (WBS) 3 cấp và Từ điển WBS | Phân rã toàn bộ phạm vi công việc từ Tuyên bố phạm vi thành cây WBS tối thiểu 3 cấp và lập bảng Từ điển WBS mô tả chi tiết từng gói công việc và đầu ra dự kiến, bảo đảm ánh xạ 100% với các sản phẩm bàn giao. | - Tệp `03_wbs_phan_ra_cong_viec.md` hoàn chỉnh và đồng bộ với `02_tuyen_bo_pham_vi.md`. |
| **1.1.5** | Lập ma trận trách nhiệm RACI và quy trình kiểm soát thay đổi phạm vi | Ánh xạ 04 thành viên nhóm với toàn bộ các gói công việc WBS theo vai trò `R, A, C, I`; xây dựng quy trình tiếp nhận, đánh giá tác động và phê duyệt Yêu cầu thay đổi phạm vi (*Change Request*) nhằm chống phình phạm vi (*scope creep*). | - Tệp `04_raci_va_kiem_soat_pham_vi.md` hoàn chỉnh.<br>- Toàn bộ thành viên hoàn tất commit `[task01]` hợp lệ cho bộ hồ sơ **SP-01**. |

### 3.2. Giai đoạn 1.2 – Khảo sát nghiệp vụ và phân tích yêu cầu

| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến |
| :---: | :--- | :--- | :--- |
| **1.2.1** | Khảo sát đặc điểm thu – chi sinh viên và chuẩn hóa bộ danh mục mặc định | Thu thập thông tin về thói quen ghi chép, chu kỳ thu nhập (trợ cấp, làm thêm) và các khoản chi phổ biến của sinh viên; xác định bộ danh mục thu/chi mặc định và quy tắc cho phép/giới hạn tùy chỉnh danh mục để phục vụ thống nhất dữ liệu dự báo. | - Bảng tổng hợp nhu cầu nghiệp vụ sinh viên.<br>- Danh mục thu/chi chuẩn và quy tắc phân loại giao dịch. |
| **1.2.2** | Đặc tả yêu cầu chức năng quản lý thu/chi, ngân sách, cảnh báo và báo cáo | Mô tả chi tiết ca sử dụng, luồng nghiệp vụ, quy tắc kiểm tra dữ liệu đầu vào cho các nhóm chức năng: quản lý giao dịch thu/chi, phân loại danh mục, thiết lập ngân sách theo chu kỳ, công thức tính số dư/tỷ lệ sử dụng, quy tắc kích hoạt cảnh báo sớm và vượt 100% hạn mức, cùng thống kê báo cáo. | - Phần đặc tả yêu cầu chức năng (*Functional Requirements*) và quy tắc nghiệp vụ (*Business Rules*) trong tài liệu đặc tả (**SP-02**). |
| **1.2.3** | Đặc tả yêu cầu phi chức năng và các ràng buộc công nghệ/bảo mật cơ bản | Xác định yêu cầu về tính dễ sử dụng trên đối tượng sinh viên, tốc độ phản hồi giao dịch/biểu đồ, tính toàn vẹn số liệu tính toán, mô hình sử dụng (đơn người dùng hay đa người dùng đăng nhập cơ bản), đơn vị tiền tệ mặc định (`VND`) và ràng buộc công nghệ miễn phí. | - Phần đặc tả yêu cầu phi chức năng (*Non-Functional Requirements*) trong tài liệu đặc tả (**SP-02**). |
| **1.2.4** | Xác định yêu cầu bài toán dự báo, cấu trúc dữ liệu đầu vào và bộ chỉ số sai số | Xác định đầu vào/đầu ra của bài toán dự báo chi tiêu kỳ tiếp theo (theo tổng chi tiêu hoặc nhóm danh mục chính); chốt danh sách các phương pháp dự báo đơn giản đưa vào so sánh và bộ chỉ số đánh giá độ chính xác (ví dụ: `MAE`, `RMSE`, `MAPE`... theo chốt của nhóm). | - Tài liệu đặc tả bài toán dự báo, yêu cầu dữ liệu tối thiểu và bộ tiêu chí đánh giá mô hình (**SP-02**). |
| **1.2.5** | Rà soát và phê duyệt nội bộ tài liệu đặc tả yêu cầu | Toàn bộ nhóm rà soát chéo tài liệu đặc tả so với danh sách `In-Scope` / `Out-of-Scope` tại `02_tuyen_bo_pham_vi.md`, xử lý sai lệch và trình nhóm trưởng (`PM`) phê duyệt trước khi chuyển sang giai đoạn thiết kế chi tiết. | - Tài liệu Đặc tả yêu cầu (SRS) phiên bản đã được `PM` phê duyệt (**SP-02** phần Yêu cầu). |

### 3.3. Giai đoạn 1.3 – Thiết kế kiến trúc, dữ liệu và giao diện

| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến |
| :---: | :--- | :--- | :--- |
| **1.3.1** | Lựa chọn nền tảng triển khai, công nghệ phát triển và công cụ thực nghiệm dự báo | Đánh giá năng lực nhóm, cấu hình máy cá nhân và tiêu chí chi phí 0 đồng để chốt nền tảng ứng dụng mục tiêu (Web hoặc Mobile), ngôn ngữ lập trình, framework, hệ quản trị CSDL và thư viện chạy thuật toán dự báo mã nguồn mở. | - Bảng quyết định lựa chọn ngăn xếp công nghệ (*Tech Stack*) và danh mục công cụ/thư viện cài đặt. |
| **1.3.2** | Thiết kế kiến trúc hệ thống và luồng kết nối dữ liệu với mô-đun dự báo | Thiết kế kiến trúc tổng thể giữa giao diện người dùng, tầng xử lý nghiệp vụ (thu/chi, ngân sách, cảnh báo), tầng lưu trữ dữ liệu và cơ chế truyền/trích xuất dữ liệu lịch sử chi tiêu sang mô-đun dự báo để hiển thị kết quả tham khảo. | - Sơ đồ kiến trúc hệ thống và sơ đồ luồng dữ liệu (*Data Flow*) tích hợp mô-đun dự báo (**SP-02** phần Thiết kế). |
| **1.3.3** | Thiết kế mô hình dữ liệu và lược đồ cơ sở dữ liệu | Thiết kế mô hình thực thể – kết hợp (ERD) và bảng dữ liệu chi tiết gồm: giao dịch thu/chi, danh mục, hạn mức ngân sách theo chu kỳ, lịch sử/trạng thái cảnh báo, dữ liệu/kết quả dự báo và tài khoản/phiên sử dụng (nếu áp dụng). | - Sơ đồ ERD và đặc tả bảng/trường cơ sở dữ liệu (**SP-02** phần Thiết kế). |
| **1.3.4** | Thiết kế giao diện người dùng (UI/UX) cho ứng dụng và màn hình dự báo | Phác thảo bố cục (*wireframe/mockup*) cho các màn hình cốt lõi: tổng quan tài chính, nhập/quản lý giao dịch thu/chi, danh mục, thiết lập ngân sách & cảnh báo vượt mức, biểu đồ thống kê và màn hình xem kết quả dự báo chi tiêu. | - Bộ thiết kế giao diện (*Wireframe/Mockup*) các màn hình chính và luồng thao tác (**SP-02** hoàn chỉnh). |

### 3.4. Giai đoạn 1.4 – Phát triển ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách

| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến |
| :---: | :--- | :--- | :--- |
| **1.4.1** | Khởi tạo khung ứng dụng, cấu hình CSDL và quản lý tài khoản/phiên sử dụng cơ bản | Thiết lập dự án mã nguồn theo ngăn xếp công nghệ đã chọn; khởi tạo lược đồ CSDL, dữ liệu khởi tạo (*seed data*) cho bộ danh mục chuẩn và cài đặt cơ chế xác thực/phiên sử dụng cơ bản theo mô hình đã chốt. | - Khung mã nguồn ứng dụng chạy được trên môi trường cục bộ.<br>- CSDL khởi tạo thành công kèm mô-đun tài khoản/phiên sử dụng. |
| **1.4.2** | Phát triển chức năng quản lý giao dịch thu/chi và phân loại danh mục | Cài đặt các chức năng thêm mới, xem danh sách, tìm kiếm/lọc theo thời gian hoặc danh mục, chỉnh sửa, xóa khoản thu/chi; xác thực dữ liệu đầu vào (số tiền, ngày, danh mục) và chức năng quản lý danh mục thu/chi ở mức đã chốt. | - Mô-đun quản lý giao dịch thu/chi và danh mục hoạt động đầy đủ luồng CRUD và lọc/tìm kiếm. |
| **1.4.3** | Phát triển chức năng thiết lập, theo dõi hạn mức ngân sách theo chu kỳ | Cài đặt chức năng tạo, điều chỉnh hạn mức ngân sách theo chu kỳ (tháng/tuần theo lựa chọn đã chốt) cho tổng chi hoặc từng danh mục; tự động tính lại tổng đã chi, số dư còn lại và tỷ lệ % sử dụng mỗi khi phát sinh/sửa/xóa giao dịch chi. | - Mô-đun quản lý ngân sách cập nhật số dư và tiến độ sử dụng theo thời gian thực khi thay đổi giao dịch. |
| **1.4.4** | Phát triển chức năng cảnh báo tiệm cận và vượt ngưỡng ngân sách | Cài đặt logic kiểm tra ngưỡng cảnh báo sớm và ngưỡng vượt 100% hạn mức ngay khi chi tiêu biến động; hiển thị thông báo cảnh báo trực quan trên giao diện và danh sách trạng thái các hạng mục đang ở mức cảnh báo hoặc đã vượt hạn mức. | - Mô-đun cảnh báo vượt ngân sách hiển thị chính xác trạng thái và cảnh báo trực quan trên ứng dụng. |
| **1.4.5** | Phát triển chức năng thống kê, báo cáo trực quan và hiển thị kết quả dự báo | Cài đặt tính toán tổng thu, tổng chi, chênh lệch thu – chi theo khoảng thời gian; vẽ biểu đồ cơ cấu chi tiêu theo danh mục và biến động theo thời gian; tích hợp hiển thị kết quả dự báo chi tiêu tham khảo lên giao diện ứng dụng. | - Mô-đun báo cáo thống kê trực quan và giao diện xem kết quả dự báo, hoàn thiện ứng dụng **SP-03**. |

### 3.5. Giai đoạn 1.5 – Xây dựng dữ liệu và thực nghiệm các phương pháp dự báo chi tiêu đơn giản

| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến |
| :---: | :--- | :--- | :--- |
| **1.5.1** | Chuẩn bị bộ dữ liệu chi tiêu sinh viên phục vụ thử nghiệm dự báo | Thu thập dữ liệu chi tiêu sinh viên (qua khảo sát ẩn danh/tình nguyện) và/hoặc xây dựng bộ dữ liệu mô phỏng có cơ sở theo quyết định đã chốt của nhóm; đảm bảo đủ kích thước mẫu và độ dài chuỗi thời gian tối thiểu để dự báo. | - Bộ dữ liệu chi tiêu thô kèm tài liệu mô tả nguồn gốc, kích thước mẫu và cấu trúc trường dữ liệu (**SP-04** phần Dữ liệu). |
| **1.5.2** | Tiền xử lý dữ liệu, chuẩn hóa chuỗi thời gian và phân chia tập kiểm chứng | Làm sạch bản ghi lỗi/trùng lặp, chuẩn hóa đơn vị và danh mục, xử lý giá trị thiếu hoặc điểm ngoại lai đặc thù của sinh viên (học phí, lễ Tết), tổng hợp chuỗi thời gian theo kỳ và thiết lập cách chia tập *train/test* hoặc cửa sổ trượt (*rolling window*). | - Kịch bản/mã nguồn tiền xử lý dữ liệu và bộ dữ liệu sạch sẵn sàng cho thực nghiệm (**SP-04**). |
| **1.5.3** | Cài đặt các phương pháp dự báo chi tiêu đơn giản đã thống nhất | Lập trình các phương pháp dự báo chi tiêu đơn giản đã lựa chọn (ví dụ nhóm phương pháp cơ sở, trung bình trượt, làm mịn mũ hoặc hồi quy đơn giản theo danh sách chốt của nhóm) dưới dạng mô-đun có tham số rõ ràng. | - Mã nguồn cài đặt các phương pháp dự báo chi tiêu đơn giản (**SP-04** phần Mô-đun). |
| **1.5.4** | Vận hành kịch bản thực nghiệm tái lập được và xuất kết quả dự báo | Chạy thực nghiệm đồng nhất tất cả các phương pháp trên cùng một bộ dữ liệu và kịch bản phân chia; cố định cấu hình/hạt giống ngẫu nhiên (nếu có) để đảm bảo khả năng tái lập và lưu xuất kết quả dự báo từng kỳ. | - Tập kết quả dự báo thô của từng phương pháp và nhật ký chạy thực nghiệm tái lập được (**SP-04** hoàn chỉnh). |

### 3.6. Giai đoạn 1.6 – Đánh giá độ chính xác dự báo và kiểm thử hệ thống

| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến |
| :---: | :--- | :--- | :--- |
| **1.6.1** | Tính toán các chỉ số đánh giá sai số và đối chiếu độ chính xác giữa các phương pháp | Áp dụng bộ chỉ số sai số đã chốt để đo lường hiệu năng từng phương pháp trên tập kiểm chứng; lập bảng so sánh định lượng, biểu đồ đối chiếu giá trị dự báo với thực tế và phân tích nguyên nhân sai lệch. | - Bảng số liệu sai số, biểu đồ so sánh và ghi nhận phân tích khoa học phục vụ **SP-05**. |
| **1.6.2** | Thiết kế bộ kịch bản kiểm thử (*Test Cases*) chức năng và tình huống biên | Soạn thảo bộ ca kiểm thử bao phủ 100% chức năng `In-Scope` của ứng dụng và các tình huống biên: chi tiêu bằng 0, sửa/xóa giao dịch làm đổi trạng thái cảnh báo, chạm ngưỡng sớm, vượt 100% ngân sách, và dữ liệu dự báo bị thiếu/ngắn chuỗi. | - Tài liệu bộ kịch bản kiểm thử (*Test Cases*) chuẩn hóa (**SP-06** phần Kế hoạch/Kịch bản). |
| **1.6.3** | Thực thi kiểm thử ứng dụng, kiểm chứng công thức ngân sách – cảnh báo – dự báo | Chạy kiểm thử theo bộ *Test Cases*, kiểm tra tính đúng đắn của công thức tính tổng thu/chi, số dư ngân sách, kích hoạt cảnh báo và đối chiếu kết quả mô-đun dự báo; ghi nhận danh sách lỗi (*Bug Log*) theo mức độ nghiêm trọng. | - Báo cáo kết quả thực thi kiểm thử và danh sách lỗi phát sinh (**SP-06**). |
| **1.6.4** | Khắc phục lỗi phát sinh và kiểm thử hồi quy hoàn thiện hệ thống | Sửa toàn bộ lỗi nghiêm trọng (*Critical/Blocker*) và các lỗi chức năng ảnh hưởng luồng chính; chạy kiểm thử lại (*Regression Testing*) để đảm bảo ứng dụng vận hành ổn định, đạt ngưỡng nghiệm thu đã thống nhất. | - Bản ứng dụng và mô-đun dự báo đã sửa lỗi ổn định.<br>- Kết quả kiểm thử hồi quy đạt chuẩn nghiệm thu (**SP-06**). |

### 3.7. Giai đoạn 1.7 – Hoàn thiện tài liệu, báo cáo và nghiệm thu dự án

| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến |
| :---: | :--- | :--- | :--- |
| **1.7.1** | Biên soạn Báo cáo đánh giá độ chính xác các phương pháp dự báo chi tiêu đơn giản | Tổng hợp cơ sở lý thuyết các phương pháp dự báo đơn giản, mô tả bộ dữ liệu, quy trình tiền xử lý, kết quả thực nghiệm định lượng, phân tích ưu/nhược điểm và đề xuất phương pháp phù hợp nhất cho bài toán chi tiêu sinh viên. | - Báo cáo chuyên đề đánh giá độ chính xác dự báo (**SP-05** phần Nghiên cứu). |
| **1.7.2** | Biên soạn Báo cáo tổng kết đề tài NCKH và hướng dẫn cài đặt/vận hành demo | Hoàn thiện báo cáo tổng kết toàn bộ đề tài NCKH theo quy chuẩn; viết tài liệu hướng dẫn cài đặt môi trường, khởi tạo dữ liệu và vận hành bản demo từng bước để giảng viên/người đánh giá chạy lại được. | - Báo cáo tổng kết đề tài NCKH và tài liệu Hướng dẫn cài đặt/sử dụng (**SP-05** hoàn chỉnh). |
| **1.7.3** | Hoàn thiện hồ sơ kiểm thử, biên bản nghiệm thu nội bộ và tài liệu trình bày | Tổng hợp kết quả kiểm thử cuối cùng, rà soát lại toàn bộ 06 sản phẩm bàn giao (`SP-01` đến `SP-06`) theo tiêu chí chấp nhận phạm vi; lập Biên bản nghiệm thu nội bộ để nhóm trưởng (`PM`) xác nhận và chuẩn bị slide/kịch bản demo. | - Hồ sơ kiểm thử và Biên bản nghiệm thu nội bộ có xác nhận của `PM` (**SP-06** hoàn chỉnh).<br>- Slide thuyết trình và kịch bản demo. |
| **1.7.4** | Trình bày demo, bảo vệ và nghiệm thu dự án với Giảng viên hướng dẫn | Trình diễn ứng dụng hoạt động, trình bày kết quả đánh giá các phương pháp dự báo và nộp toàn bộ hồ sơ, mã nguồn theo đúng cấu trúc nhánh `nhom04-66httt2` để Giảng viên hướng dẫn (`TS. Đỗ Oanh Cường`) đánh giá, nghiệm thu. | - Kết quả đánh giá, xác nhận nghiệm thu dự án và học phần QLDACNTT từ Giảng viên hướng dẫn. |

---

## 4. MA TRẬN ĐỐI CHIẾU PHẠM VI VÀ SẢN PHẨM BÀN GIAO

Để bảo đảm tính nhất quán giữa `02_tuyen_bo_pham_vi.md` và `03_wbs_phan_ra_cong_viec.md`, bảng dưới đây đối chiếu trực tiếp 06 Sản phẩm bàn giao với các gói công việc WBS tương ứng:

| Mã SP | Tên sản phẩm bàn giao (theo `02_tuyen_bo_pham_vi.md`) | Các gói công việc WBS tạo nên sản phẩm |
| :---: | :--- | :--- |
| **SP-01** | Bộ hồ sơ xác định phạm vi dự án (TASK 01) | `1.1.1`, `1.1.2`, `1.1.3`, `1.1.4`, `1.1.5` |
| **SP-02** | Tài liệu đặc tả yêu cầu và thiết kế hệ thống | `1.2.1`, `1.2.2`, `1.2.3`, `1.2.4`, `1.2.5`, `1.3.1`, `1.3.2`, `1.3.3`, `1.3.4` |
| **SP-03** | Ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên | `1.4.1`, `1.4.2`, `1.4.3`, `1.4.4`, `1.4.5` |
| **SP-04** | Mô-đun thử nghiệm các phương pháp dự báo chi tiêu đơn giản & Bộ dữ liệu thử nghiệm | `1.5.1`, `1.5.2`, `1.5.3`, `1.5.4` |
| **SP-05** | Báo cáo đánh giá độ chính xác dự báo và Báo cáo tổng kết NCKH | `1.6.1`, `1.7.1`, `1.7.2` |
| **SP-06** | Hồ sơ kiểm thử và Biên bản nghiệm thu nội bộ | `1.6.2`, `1.6.3`, `1.6.4`, `1.7.3`, `1.7.4` |

### Ghi nhận xử lý các mục `[NHÓM CẦN XÁC NHẬN]` từ Tuyên bố phạm vi
Các tham số kỹ thuật đang gắn thẻ `[NHÓM CẦN XÁC NHẬN]` trong `02_tuyen_bo_pham_vi.md` được gắn trách nhiệm chốt tại các gói công việc sau:
- **Gói `1.1.3`:** Chốt khung mốc thời gian giai đoạn, số giờ cam kết/tuần, ngưỡng kiểm thử và cập nhật vào `02_tuyen_bo_pham_vi.md`.
- **Gói `1.2.1`, `1.2.2`, `1.2.3`:** Chốt quy tắc tùy chỉnh danh mục, chu kỳ ngân sách, ngưỡng cảnh báo sớm, đơn vị tiền tệ và mô hình tài khoản/phiên sử dụng.
- **Gói `1.2.4`:** Chốt danh sách phương pháp dự báo đơn giản, đối tượng dự báo (tổng chi hay theo nhóm danh mục) và bộ chỉ số đánh giá sai số.
- **Gói `1.3.1`:** Chốt nền tảng ứng dụng mục tiêu (Web hay Mobile), framework, CSDL và công cụ chạy thuật toán dự báo.
- **Gói `1.5.1`, `1.5.2`:** Chốt nguồn dữ liệu (khảo sát thực tế hay mô phỏng), kích thước mẫu, độ dài chuỗi thời gian và quy tắc phân chia tập kiểm chứng.
