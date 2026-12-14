# 02. BẢNG ƯỚC LƯỢNG NGUỒN LỰC THEO PHƯƠNG PHÁP BOTTOM-UP VÀ PERT 3 ĐIỂM

- **Học phần:** Quản lý dự án Công nghệ thông tin (QLDACNTT) — Nhiệm vụ 03
- **Tên đề tài NCKH:** Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản.
- **Nhóm:** Nhóm 04 — Lớp 66HTTT2
- **Nhánh Git:** `nhom04-66httt2`
- **Phương pháp:** Bottom-Up kết hợp PERT ba điểm.
- **Đơn vị ước lượng:** Giờ công (person-hours).

---

## 1. Nguyên tắc và công thức ước lượng

### 1.1. Phương pháp Bottom-Up

Ước lượng được thực hiện từ các gói công việc nhỏ nhất thuộc WBS Cấp 3, sau đó cộng dồn theo từng giai đoạn WBS Cấp 2 và tổng hợp cho toàn dự án.

Quy trình:

`WBS Cấp 3 → Ước lượng từng Issue → Cộng theo WBS Cấp 2 → Tổng hợp toàn dự án`

Bảng ước lượng cần bao gồm các công việc chính và công việc thường dễ bị bỏ sót như họp nhóm, thu thập và làm sạch dữ liệu, tích hợp, kiểm thử, sửa lỗi, viết báo cáo, chuẩn bị slide và bảo vệ.

### 1.2. Công thức PERT ba điểm

Mỗi gói công việc được ước lượng bằng ba giá trị:

| Ký hiệu | Ý nghĩa | Cách xác định |
|---|---|---|
| O | Optimistic – tốt nhất | Nỗ lực khi các điều kiện thuận lợi |
| M | Most Likely – khả dĩ nhất | Nỗ lực có khả năng xảy ra cao nhất |
| P | Pessimistic – xấu nhất | Nỗ lực khi rủi ro kỹ thuật xảy ra |

Điều kiện bắt buộc:

`O ≤ M ≤ P`

Giá trị kỳ vọng:

`E = (O + 4M + P) / 6`

Độ bất định:

`σ = (P - O) / 6`

Trong đó:
- `E`: số giờ công kỳ vọng dùng để lập kế hoạch.
- `σ`: độ bất định của ước lượng; giá trị càng lớn thì phạm vi biến động nỗ lực càng rộng.

**Quy tắc làm tròn:** Bảng PERT giữ hai chữ số thập phân. Khi cập nhật GitHub Projects, nhóm phải thống nhất cách làm tròn và không thay đổi giá trị gốc trong bảng PERT.

### 1.3. Cơ sở ước lượng

Cơ sở ước lượng (Basis of Estimates) được ghi theo đầu ra hoặc khối lượng công việc cụ thể của từng gói, chẳng hạn:
- Số tài liệu cần biên soạn và số nội dung cần rà soát.
- Số chức năng, màn hình hoặc thành phần cần thiết kế.
- Số bảng dữ liệu, luồng xử lý và chức năng cần phát triển.
- Số bước tiền xử lý dữ liệu, phương pháp dự báo và kịch bản thực nghiệm.
- Số ca kiểm thử, lỗi cần xử lý và tài liệu cần hoàn thiện.

Các giá trị O, M, P trong bảng là ước lượng hiện tại của nhóm; cần được các thành viên rà soát và xác nhận trước khi nghiệm thu.

---

## 2. Bảng ước lượng PERT cho các gói công việc WBS Cấp 3

**Lưu ý đối chiếu:** Bảng hiện tại liệt kê 31 dòng, tương ứng Issue `#1` đến `#31`. File nhóm trước đó ghi 29 gói công việc. Nhóm cần đối chiếu lại với WBS gốc và danh sách GitHub Issues để xác nhận số lượng chính thức. Không tự xóa hoặc thêm gói công việc khi chưa xác minh.

| Mã WBS | Issue | Tên gói công việc | Giai đoạn | SP | Người phụ trách | O | M | P | E | σ | Rủi ro | Basis of Estimates |
|---|---:|---|---|---|---|---:|---:|---:|---:|---:|---|---|
| 1.1.1 | #1 | Thống nhất đề tài, cập nhật danh sách nhóm và chuẩn hóa kho lưu trữ Git | 1.1 | SP-01 | Ngân, Sơn | 3 | 4 | 6 | 4.17 | 0.50 | Thấp | Cập nhật `danhsachnhom.md` và cấu trúc thư mục nhánh nhóm |
| 1.1.2 | #2 | Xác định tổng quan dự án, mục tiêu SMART và các bên liên quan | 1.1 | SP-01 | Ngân | 4 | 6 | 9 | 6.17 | 0.83 | Thấp | Biên soạn tài liệu tổng quan, mục tiêu SMART và stakeholder |
| 1.1.3 | #3 | Xây dựng tuyên bố phạm vi dự án và chốt các tham số kỹ thuật | 1.1 | SP-01 | Chi, Ngân | 5 | 7 | 11 | 7.33 | 1.00 | Thấp | Lập tuyên bố phạm vi và rà soát các tham số cần xác nhận |
| 1.1.4 | #4 | Xây dựng WBS 3 cấp và từ điển WBS | 1.1 | SP-01 | Sơn | 5 | 7 | 10 | 7.17 | 0.83 | Thấp | Xây dựng cây WBS và mô tả đầu ra từng gói |
| 1.1.5 | #5 | Lập ma trận RACI và quy trình kiểm soát thay đổi phạm vi | 1.1 | SP-01 | Trung, Ngân | 4 | 6 | 9 | 6.17 | 0.83 | Thấp | Lập ma trận RACI và quy trình kiểm soát thay đổi |
| 1.2.1 | #6 | Khảo sát đặc điểm thu – chi sinh viên và chuẩn hóa danh mục mặc định | 1.2 | SP-02 | Chi | 4 | 6 | 9 | 6.17 | 0.83 | Thấp | Khảo sát chu kỳ thu/chi và xác định danh mục |
| 1.2.2 | #7 | Đặc tả yêu cầu chức năng quản lý thu/chi, ngân sách, cảnh báo và báo cáo | 1.2 | SP-02 | Chi | 6 | 8 | 12 | 8.33 | 1.00 | Thấp | Đặc tả luồng thu/chi, ngân sách, cảnh báo và báo cáo |
| 1.2.3 | #8 | Đặc tả yêu cầu phi chức năng và ràng buộc công nghệ/bảo mật | 1.2 | SP-02 | Chi, Trung | 4 | 6 | 9 | 6.17 | 0.83 | Thấp | Đặc tả hiệu năng, tính dễ dùng, bảo mật và công nghệ |
| 1.2.4 | #9 | Xác định yêu cầu bài toán dự báo, dữ liệu đầu vào và chỉ số sai số | 1.2 | SP-02 | Trung, Chi | 5 | 7 | 11 | 7.33 | 1.00 | Thấp | Xác định phương pháp dự báo, dữ liệu và thước đo sai số |
| 1.2.5 | #10 | Rà soát và phê duyệt nội bộ tài liệu đặc tả yêu cầu | 1.2 | SP-02 | Ngân, Chi | 2 | 3 | 5 | 3.17 | 0.50 | Thấp | Đối chiếu SRS với phạm vi và họp rà soát |
| 1.3.1 | #11 | Lựa chọn nền tảng, công nghệ phát triển và công cụ thực nghiệm | 1.3 | SP-02 | Sơn, Trung | 4 | 6 | 9 | 6.17 | 0.83 | Thấp | Đánh giá và lựa chọn công nghệ phù hợp |
| 1.3.2 | #12 | Thiết kế kiến trúc hệ thống và luồng kết nối dữ liệu với mô-đun dự báo | 1.3 | SP-02 | Sơn | 5 | 8 | 12 | 8.17 | 1.17 | Trung bình | Thiết kế sơ đồ kiến trúc và luồng dữ liệu |
| 1.3.3 | #13 | Thiết kế mô hình dữ liệu và lược đồ cơ sở dữ liệu | 1.3 | SP-02 | Sơn | 5 | 7 | 11 | 7.33 | 1.00 | Thấp | Thiết kế ERD và các bảng dữ liệu |
| 1.3.4 | #14 | Thiết kế giao diện người dùng cho ứng dụng và màn hình dự báo | 1.3 | SP-02 | Chi, Sơn | 5 | 8 | 12 | 8.17 | 1.17 | Trung bình | Thiết kế wireframe/mockup các màn hình chính |
| 1.4.1 | #15 | Khởi tạo khung ứng dụng, cấu hình CSDL và quản lý tài khoản cơ bản | 1.4 | SP-03 | Sơn | 5 | 7 | 11 | 7.33 | 1.00 | Thấp | Khởi tạo dự án, CSDL và dữ liệu mẫu |
| 1.4.2 | #16 | Phát triển chức năng quản lý giao dịch thu/chi và phân loại danh mục | 1.4 | SP-03 | Sơn | 7 | 10 | 15 | 10.33 | 1.33 | Trung bình | Phát triển CRUD, lọc, tìm kiếm và kiểm tra dữ liệu |
| 1.4.3 | #17 | Phát triển chức năng thiết lập và theo dõi hạn mức ngân sách | 1.4 | SP-03 | Sơn | 6 | 9 | 14 | 9.33 | 1.33 | Trung bình | Tính tổng chi, số dư và tỷ lệ ngân sách đã dùng |
| 1.4.4 | #18 | Phát triển chức năng cảnh báo tiệm cận và vượt ngưỡng ngân sách | 1.4 | SP-03 | Sơn | 5 | 8 | 12 | 8.17 | 1.17 | Trung bình | Xử lý cảnh báo theo ngưỡng ngân sách |
| 1.4.5 | #19 | Phát triển thống kê, báo cáo trực quan và hiển thị kết quả dự báo | 1.4 | SP-03 | Chi, Sơn | 6 | 9 | 14 | 9.33 | 1.33 | Trung bình | Biểu đồ thu/chi, danh mục và kết quả dự báo |
| 1.5.1 | #20 | Chuẩn bị bộ dữ liệu chi tiêu sinh viên phục vụ thử nghiệm dự báo | 1.5 | SP-04 | Chi, Trung | 6 | 9 | 14 | 9.33 | 1.33 | Trung bình | Thu thập dữ liệu và chuẩn bị chuỗi dữ liệu mẫu |
| 1.5.2 | #21 | Tiền xử lý dữ liệu, chuẩn hóa chuỗi thời gian và chia tập kiểm chứng | 1.5 | SP-04 | Trung | 5 | 8 | 13 | 8.33 | 1.33 | Trung bình | Làm sạch, xử lý dữ liệu thiếu và chia train/test |
| 1.5.3 | #22 | Cài đặt các phương pháp dự báo chi tiêu đơn giản đã thống nhất | 1.5 | SP-04 | Trung | 7 | 11 | 17 | 11.33 | 1.67 | Cao | Cài đặt và kiểm tra các phương pháp dự báo |
| 1.5.4 | #23 | Vận hành thực nghiệm có thể tái lập và xuất kết quả dự báo | 1.5 | SP-04 | Trung | 4 | 6 | 10 | 6.33 | 1.00 | Thấp | Chạy kịch bản, cố định tham số và xuất kết quả |
| 1.6.1 | #24 | Tính chỉ số sai số và đối chiếu độ chính xác giữa các phương pháp | 1.6 | SP-05 | Trung, Ngân | 5 | 7 | 11 | 7.33 | 1.00 | Thấp | Tính chỉ số sai số và lập bảng so sánh |
| 1.6.2 | #25 | Thiết kế bộ kịch bản kiểm thử chức năng và tình huống biên | 1.6 | SP-06 | Chi | 4 | 6 | 9 | 6.17 | 0.83 | Thấp | Xây dựng test case chức năng và tình huống biên |
| 1.6.3 | #26 | Thực thi kiểm thử ứng dụng và kiểm chứng công thức ngân sách, cảnh báo, dự báo | 1.6 | SP-06 | Sơn, Chi | 5 | 8 | 13 | 8.33 | 1.33 | Trung bình | Chạy test, kiểm tra kết quả và ghi nhận lỗi |
| 1.6.4 | #27 | Khắc phục lỗi và kiểm thử hồi quy hoàn thiện hệ thống | 1.6 | SP-06 | Sơn, Trung | 4 | 7 | 12 | 7.33 | 1.33 | Trung bình | Sửa lỗi và thực hiện kiểm thử hồi quy |
| 1.7.1 | #28 | Biên soạn báo cáo đánh giá độ chính xác các phương pháp dự báo | 1.7 | SP-05 | Ngân, Trung | 6 | 9 | 14 | 9.33 | 1.33 | Trung bình | Tổng hợp lý thuyết, kết quả sai số và nhận xét |
| 1.7.2 | #29 | Biên soạn báo cáo tổng kết và hướng dẫn cài đặt/vận hành demo | 1.7 | SP-05 | Ngân | 5 | 8 | 12 | 8.17 | 1.17 | Trung bình | Hoàn thiện báo cáo và hướng dẫn vận hành |
| 1.7.3 | #30 | Hoàn thiện hồ sơ kiểm thử, nghiệm thu nội bộ và tài liệu trình bày | 1.7 | SP-06 | Ngân, Chi | 4 | 6 | 9 | 6.17 | 0.83 | Thấp | Tổng hợp hồ sơ test, biên bản và slide |
| 1.7.4 | #31 | Trình bày demo, bảo vệ và nghiệm thu dự án với giảng viên hướng dẫn | 1.7 | SP-06 | Ngân, Chi, Sơn, Trung | 3 | 4 | 6 | 4.17 | 0.50 | Thấp | Chuẩn bị demo và bảo vệ với giảng viên |

---

## 3. Tổng hợp ước lượng Bottom-Up theo WBS Cấp 2

Tổng hợp theo các giá trị E đang hiển thị trong bảng ở Mục 2:

| Giai đoạn WBS Cấp 2 | Số dòng hiện có | Tổng E (giờ) | Tổng σ (giờ, RSS) | Nhận xét |
|---|---:|---:|---:|---|
| 1.1 – Khởi tạo và phạm vi | 5 | 31.01 | 1.82 | Cần thống nhất tài liệu và phạm vi |
| 1.2 – Khảo sát và phân tích | 5 | 31.17 | 1.90 | Cần rà soát yêu cầu và dữ liệu đầu vào |
| 1.3 – Thiết kế hệ thống | 4 | 29.84 | 2.10 | Có bất định ở kiến trúc và UI/UX |
| 1.4 – Phát triển ứng dụng | 5 | 44.49 | 2.77 | Giai đoạn có tổng nỗ lực lớn nhất |
| 1.5 – Dữ liệu và dự báo | 4 | 35.32 | 2.71 | Cần chú ý rủi ro triển khai phương pháp dự báo |
| 1.6 – Đánh giá và kiểm thử | 4 | 29.16 | 2.29 | Có thể phát sinh thời gian sửa lỗi |
| 1.7 – Báo cáo và nghiệm thu | 4 | 27.84 | 2.02 | Cần dành thời gian hoàn thiện báo cáo và demo |
| **Tổng cộng theo 31 dòng hiện có** | **31** | **228.83** | **5.97** | Cần xác nhận lại số lượng WBS chính thức |

**Cách tính độ bất định tổng hợp:** Nhóm tạm sử dụng công thức căn bậc hai tổng bình phương độ bất định:

`σ tổng = √(σ1² + σ2² + ... + σn²)`

Cách tính này giả định các rủi ro độc lập tương đối. Nếu các rủi ro có liên hệ với nhau, nhóm cần xem xét lại giả định trước khi sử dụng kết quả.

---

## 4. Contingency Reserve và tổng nỗ lực kế hoạch

Nhóm lựa chọn mức dự phòng 15%, nằm trong khoảng 10%–20% theo yêu cầu TH3. Mức dự phòng dùng để xử lý các biến động và rủi ro có thể phát sinh trong quá trình thực hiện.

| Hạng mục | Công thức | Giá trị |
|---|---|---:|
| Tổng nỗ lực kỳ vọng cơ sở | Tổng E của 31 dòng hiện có | 228.83 giờ |
| Contingency Reserve | 228.83 × 15% | 34.32 giờ |
| **Tổng nỗ lực kế hoạch tạm tính** | 228.83 + 34.32 | **263.15 giờ** |

**Lưu ý:** Tổng trên được tính từ 31 dòng hiện có trong bảng, chưa phải số liệu nghiệm thu cuối cùng. Sau khi xác nhận lại WBS và Issue, nhóm phải tính lại tổng E, dự phòng và tổng kế hoạch nếu số dòng thay đổi.

---

## 5. Ước lượng tài nguyên phi nhân lực và ngân sách

### 5.1. Tài nguyên phi nhân lực

| Nhóm | Hạng mục | Số lượng/đơn vị | Chi phí dự kiến | Phương án thay thế | Giới hạn/rủi ro cần xác nhận |
|---|---|---|---:|---|---|
| Compute | Máy tính cá nhân | 04 máy | 0 VNĐ | Chia sẻ công việc trên máy thành viên | Phụ thuộc cấu hình và thời gian sử dụng máy |
| Compute | Google Colab/Kaggle hoặc môi trường tương đương | Theo nhu cầu thực nghiệm | Chưa phát sinh trong dự toán hiện tại | Chạy bằng CPU hoặc môi trường miễn phí khác | Có giới hạn tài nguyên và thời gian sử dụng |
| Data | Bộ dữ liệu chi tiêu sinh viên | Theo dữ liệu khảo sát/thử nghiệm | 0 VNĐ dự kiến | Dữ liệu mẫu tự tạo hoặc nguồn công khai phù hợp | Phải xác minh nguồn, quyền sử dụng và bảo vệ dữ liệu cá nhân |
| Tooling | GitHub | 01 kho nhóm | 0 VNĐ dự kiến | Lưu trữ mã nguồn cục bộ khi cần | Kiểm tra giới hạn tài khoản và quyền truy cập |
| Tooling | IDE và thư viện phát triển | Theo công cụ nhóm lựa chọn | 0 VNĐ dự kiến | Công cụ mã nguồn mở tương đương | Phải tương thích với cấu hình máy |
| Hosting/API | Hosting hoặc API bên ngoài | Chỉ sử dụng nếu phạm vi đã duyệt yêu cầu | Chưa xác định | Chạy demo cục bộ | Không tự bổ sung dịch vụ trả phí ngoài phạm vi |

Các công cụ miễn phí vẫn có thể có giới hạn về dung lượng, thời gian chạy, số lượt sử dụng hoặc quyền truy cập. Nhóm cần ghi nhận giới hạn thực tế của công cụ đã chọn trong tài liệu nguồn lực.

### 5.2. Dự toán chi phí quy đổi

| Hạng mục | Số lượng | Đơn giá tham chiếu | Thành tiền (VNĐ) | Ghi chú |
|---|---:|---:|---:|---|
| Máy tính cá nhân và môi trường chạy thử | 04 máy / 6 tuần | 0 VNĐ | 0 | Tận dụng thiết bị sẵn có |
| Khảo sát dữ liệu và in ấn hồ sơ (nếu cần) | 01 bộ | 150.000 VNĐ | 150.000 | Chi phí dự kiến theo bảng hiện tại của nhóm |
| Nhân công quy đổi giả định | 228.83 giờ | 50.000 VNĐ/giờ | 11.441.500 | Chỉ dùng để thực hành lập dự toán, không phải khoản tiền nhóm thực trả |
| **Tổng trước dự phòng** | | | **11.591.500** | Bao gồm chi phí khảo sát/in ấn và nhân công quy đổi |
| Dự phòng ngân sách 15% | | | **1.738.725** | 15% × 11.591.500 |
| **Tổng dự toán quy đổi tạm tính** | | | **13.330.225** | Cần cập nhật nếu tổng E thay đổi |

**Phân biệt:** Chi phí nhân công quy đổi là giá trị giả định phục vụ bài thực hành quản lý dự án. Chi phí tiền mặt dự kiến theo số liệu hiện có của nhóm là khoảng 150.000 VNĐ; con số này cần được nhóm xác nhận theo chi phí thực tế.

---

## 6. Cảnh báo và kiểm soát ước lượng

| Vấn đề | Biểu hiện trong bảng | Hướng xử lý |
|---|---|---|
| Độ bất định cao | Một số gói có σ từ 1.33 giờ trở lên | Theo dõi tiến độ và rà soát lại ước lượng khi có thông tin mới |
| Rủi ro kỹ thuật | Gói cài đặt phương pháp dự báo có mức rủi ro cao | Có người hỗ trợ kỹ thuật và kiểm tra kết quả theo từng bước |
| Rủi ro dữ liệu | Dữ liệu khảo sát có thể thiếu hoặc không đồng nhất | Kiểm tra dữ liệu đầu vào, ghi rõ nguồn và quyền sử dụng |
| Rủi ro tích hợp | Ứng dụng và mô-đun dự báo cần kết nối dữ liệu | Thống nhất định dạng dữ liệu và kiểm thử tích hợp |
| Rủi ro kiểm thử | Có thể phát sinh lỗi khi chạy các chức năng kết hợp | Ghi nhận lỗi, phân công xử lý và kiểm thử hồi quy |
| Sai lệch số lượng WBS | Bảng hiện có 31 dòng nhưng ghi chú cũ ghi 29 gói | Đối chiếu WBS gốc và GitHub Issues trước khi chốt số liệu |

---

## 7. Quy tắc đồng bộ với GitHub Projects

Sau khi nhóm xác nhận bảng ước lượng và hoàn tất cân bằng nguồn lực ở file `03_danh_gia_va_can_bang_nguon_luc.md`, nhóm thực hiện:

1. Đối chiếu từng mã WBS với Issue tương ứng.
2. Cập nhật Estimate theo giá trị E đã thống nhất.
3. Thống nhất cách làm tròn Estimate trên GitHub Projects.
4. Cập nhật Start Date và Target Date theo kế hoạch đã cân bằng.
5. Chỉ thay đổi Assignee khi có điều chỉnh người chịu trách nhiệm thực tế.
6. Nếu có thay đổi, ghi chú lý do, E trước/sau, người phụ trách mới và ngày cập nhật.

Không tạo Issue mới hoặc đưa công việc Out-of-Scope vào bảng ước lượng TH3. Nếu phát hiện thiếu hoặc sai ánh xạ WBS–Issue, nhóm cần ghi nhận theo quy trình Issue Change Request.

---

## 8. Kết luận

Bảng ước lượng sử dụng phương pháp Bottom-Up kết hợp PERT ba điểm để xác định nỗ lực cho từng gói công việc, tổng hợp theo các giai đoạn WBS và xác định phần dự phòng rủi ro.

Theo 31 dòng hiện có, tổng nỗ lực kỳ vọng là 228.83 giờ. Với mức dự phòng 15%, tổng nỗ lực kế hoạch tạm tính là 263.15 giờ.

Các số liệu này chỉ được xem là số liệu tạm tính cho đến khi nhóm xác nhận số lượng gói WBS, đối chiếu đầy đủ với GitHub Issues và đồng bộ kết quả cân bằng nguồn lực. Bảng PERT là đầu vào để đánh giá Capacity/Demand trong file `03_danh_gia_va_can_bang_nguon_luc.md`.

---

## 9. Lịch sử cập nhật tài liệu

| Phiên bản | Nội dung cập nhật | Trạng thái |
|---|---|---|
| v1.0 | Lập bảng ước lượng O, M, P, E và σ cho các gói công việc | Bản nhóm cung cấp |
| v1.1 | Bổ sung nguyên tắc PERT, tổng hợp Bottom-Up, dự phòng và dự toán; ghi nhận chênh lệch số lượng WBS và tổng E | Cần nhóm rà soát |
| v1.2 | Cập nhật sau khi đối chiếu WBS, GitHub Issues và cân bằng nguồn lực | Chờ thực hiện |