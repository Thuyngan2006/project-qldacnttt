# TỔNG QUAN VÀ MỤC TIÊU DỰ ÁN (PROJECT OVERVIEW & OBJECTIVES)

**Thông tin quản lý tài liệu:**

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Học phần** | Quản lý dự án Công nghệ thông tin (QLDACNTT) |
| **Tên đề tài NCKH** | Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản |
| **Nhóm thực hiện** | `nhom04-66httt2` (Lớp học phần: 66HTTT2) |
| **Giảng viên hướng dẫn** | TS. Đỗ Oanh Cường |
| **Thành viên phụ trách tài liệu** | Vi Thị Thúy Ngân (MSV: 2451160815 – Vai trò: Nhóm trưởng / PM) |
| **Trạng thái tài liệu** | Bản hoàn thiện v1.0 (đồng bộ với `02_tuyen_bo_pham_vi.md` và `03_wbs_phan_ra_cong_viec.md`) |

---

## 1. TỔNG QUAN DỰ ÁN

### 1.1. Tên đề tài NCKH

**Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản.**

### 1.2. Bối cảnh và bài toán thực tiễn cần giải quyết

Sinh viên là nhóm đối tượng có đặc thù tài chính rất riêng: nguồn thu nhập hàng tháng thường hạn chế và mang tính chu kỳ (trợ cấp gia đình, học bổng, làm thêm bán thời gian), trong khi các khoản chi tiêu lại phân tán theo nhiều nhóm nhu cầu như ăn uống, nhà trọ, đi lại, học tập, sinh hoạt và giải trí. Trên thực tế, nhiều sinh viên còn ghi chép rời rạc hoặc không theo dõi dòng tiền, dẫn đến ba vấn đề phổ biến:

1. **Khó kiểm soát chi tiêu theo thời gian thực:** Không nắm rõ mình đã chi bao nhiêu ở từng danh mục trong tuần/tháng, dễ chi tiêu quá tay vào đầu chu kỳ và thiếu hụt vào cuối tháng.
2. **Thiếu cảnh báo sớm khi tiệm cận hoặc vượt ngân sách:** Việc chỉ phát hiện thiếu tiền khi số dư đã cạn khiến sinh viên bị động trong việc điều chỉnh thói quen chi tiêu kịp thời.
3. **Khó ước lượng mức chi tiêu kỳ tiếp theo trên dữ liệu ngắn hạn:** Dữ liệu chi tiêu cá nhân của sinh viên thường có chuỗi thời gian ngắn, ít biến phụ thuộc và có thể xuất hiện biến động theo thời điểm (đầu học kỳ, thi cử, lễ Tết), nên các mô hình học sâu (*Deep Learning*) phức tạp thường không phù hợp hoặc khó giải thích. Vì vậy, cần có một nghiên cứu thực nghiệm đối chiếu **độ chính xác của các phương pháp dự báo chi tiêu đơn giản** (như Trung bình động – SMA, Trung bình động có trọng số – WMA, San bằng mũ đơn giản – SES, Hồi quy tuyến tính đơn giản…) để chọn ra phương pháp gọn nhẹ, dễ hiểu và hiệu quả nhất để tích hợp vào ứng dụng.

Xuất phát từ bài toán trên, dự án kết hợp hai trụ cột song song: **(1) Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách** phục vụ sinh viên, và **(2) Thử nghiệm, đo lường, đánh giá khách quan độ chính xác của các phương pháp dự báo chi tiêu đơn giản** trên dữ liệu chi tiêu đặc thù của sinh viên.

### 1.3. Sản phẩm cốt lõi dự kiến (Core Deliverables)

Theo quy hoạch sản phẩm bàn giao (`SP-01` đến `SP-06`) của nhóm `nhom04-66httt2`, các đầu ra chính của dự án gồm:

- **Bộ hồ sơ xác định phạm vi và quản lý dự án (`SP-01`, `SP-02`):** Gồm `danhsachnhom.md`, bộ 04 tài liệu xác định phạm vi (`01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`), tài liệu đặc tả yêu cầu và thiết kế hệ thống (kiến trúc, CSDL, giao diện, luồng dữ liệu dự báo).
- **Ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên (`SP-03`):** Phần mềm hoàn chỉnh ở quy mô đề tài NCKH với các chức năng: quản lý tài khoản/phiên sử dụng cơ bản, ghi nhận và phân loại giao dịch thu/chi, thiết lập và theo dõi hạn mức ngân sách theo chu kỳ, phát cảnh báo khi chi tiêu chạm ngưỡng cảnh báo sớm hoặc vượt 100% hạn mức, thống kê trực quan (bảng biểu, biểu đồ) và hiển thị kết quả dự báo chi tiêu.
- **Mô-đun thử nghiệm dự báo & Bộ dữ liệu thử nghiệm (`SP-04`):** Bộ dữ liệu chi tiêu sinh viên đã được làm sạch/chuẩn hóa kèm mã nguồn thực nghiệm các phương pháp dự báo chi tiêu đơn giản có thể tái lập kết quả.
- **Báo cáo đánh giá độ chính xác dự báo, Báo cáo tổng kết NCKH và Hồ sơ kiểm thử (`SP-05`, `SP-06`):** Bảng số liệu và biểu đồ đối chiếu sai số giữa các phương pháp dự báo (thông qua các thước đo chuẩn như MAE, RMSE, MAPE), kết luận khoa học về phương pháp phù hợp nhất, kịch bản kiểm thử (*Test Cases*), biên bản nghiệm thu nội bộ và hướng dẫn cài đặt/demo.

### 1.4. Các bên liên quan chính (Stakeholders)

| STT | Bên liên quan | Vai trò trong dự án | Mối quan tâm & Trách nhiệm chính |
| :-: | :--- | :--- | :--- |
| 1 | **TS. Đỗ Oanh Cường** | Giảng viên hướng dẫn | Định hướng chuyên môn, góp ý phạm vi đề tài NCKH, theo dõi tiến độ các mốc bài nộp và nghiệm thu kết quả dự án. |
| 2 | **Vi Thị Thúy Ngân** (`2451160815`) | Nhóm trưởng (PM) | Điều phối tiến độ chung, tổng hợp hồ sơ dự án, phụ trách Tổng quan & Mục tiêu dự án, rà soát tính nhất quán giữa các tài liệu và chủ trì nghiệm thu nội bộ. |
| 3 | **Nguyễn Linh Chi** (`2451160750`) | Thành viên (BA) | Phân tích nghiệp vụ, phụ trách Tuyên bố phạm vi dự án (`In-Scope` / `Out-of-Scope`, giả định, ràng buộc) và đặc tả yêu cầu. |
| 4 | **Đỗ Hoàng Sơn** (`2451160820`) | Thành viên (Dev/QA) | Phụ trách Cấu trúc phân rã công việc (WBS), thiết kế/phát triển kỹ thuật, cài đặt mô-đun và kiểm thử hệ thống. |
| 5 | **Trần Đức Trung** (`2251162191`) | Thành viên (Dev/QA) | Phụ trách Ma trận RACI & kiểm soát thay đổi phạm vi, tham gia phát triển, thực nghiệm dự báo và kiểm thử chất lượng. |
| 6 | **Sinh viên (Người dùng cuối & Đối tượng khảo sát)** | Người sử dụng mục tiêu / Cung cấp dữ liệu thử nghiệm | Sử dụng thử nghiệm ứng dụng, phản hồi tính dễ dùng của giao diện, độ hữu ích của cảnh báo ngân sách và cung cấp dữ liệu chi tiêu ẩn danh (nếu khảo sát thực tế). |

### 1.5. Tóm tắt phạm vi và giới hạn dự án

- **Trong phạm vi (`In-Scope`):** Quản lý giao dịch thu/chi và phân loại danh mục phù hợp sinh viên; thiết lập hạn mức ngân sách theo chu kỳ và cảnh báo trực quan trên giao diện khi tiệm cận/vượt ngưỡng; thống kê biểu đồ thu – chi; cài đặt và đánh giá độ chính xác một số phương pháp dự báo chi tiêu đơn giản trên cùng một tập dữ liệu chuẩn hóa; hoàn thiện bộ hồ sơ quản lý dự án và tài liệu kiểm thử.
- **Ngoài phạm vi (`Out-of-Scope`):** Không kết nối Open Banking/API ngân hàng hay ví điện tử để đồng bộ giao dịch và thanh toán thực; không xử lý nghiệp vụ đầu tư/kế toán doanh nghiệp; không dùng các mô hình học sâu (*Deep Learning*) hoặc LLM phức tạp; không tích hợp OCR quét hóa đơn/nhập liệu giọng nói; không phát hành đa nền tảng thương mại đồng thời hay vận hành trên hạ tầng trả phí. *(Chi tiết đầy đủ xem tại `02_tuyen_bo_pham_vi.md`).*

---

## 2. MỤC TIÊU DỰ ÁN

### 2.1. Mục tiêu tổng quát

Xây dựng hoàn chỉnh ứng dụng hỗ trợ sinh viên quản lý thu/chi cá nhân, theo dõi hạn mức ngân sách và cảnh báo kịp thời khi có nguy cơ vượt ngân sách; đồng thời tiến hành thực nghiệm, so sánh và đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản trên dữ liệu chi tiêu sinh viên để đề xuất phương pháp phù hợp nhất tích hợp vào hệ thống, bảo đảm hoàn thành đúng tiến độ và chuẩn mực của học phần Quản Lý Dự Án CNTT.

### 2.2. Mục tiêu cụ thể (theo tiêu chí SMART)

| Mã MT | Mục tiêu cụ thể | Specific (Cụ thể) | Measurable (Đo lường được) | Achievable (Khả thi) | Relevant (Liên quan) | Time-bound (Thời hạn) |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| **MT-01** | **Hoàn thiện hồ sơ khởi tạo và phạm vi dự án** | Lập đầy đủ bộ hồ sơ phạm vi dự án NCKH gồm Tổng quan & Mục tiêu, Tuyên bố phạm vi, WBS 3 cấp, RACI & kiểm soát phạm vi trên nhánh `nhom04-66httt2`. | Đủ 100% tệp quy định tại TASK 01; 4/4 thành viên có commit hợp lệ gắn `[task01]`; 0 mục giữ chỗ chưa xử lý khi chốt. | Nhóm 04 thành viên đã phân công rõ từng tệp độc lập, dùng chung quy chuẩn Git của học phần. | Tạo nền tảng thống nhất để kiểm soát phạm vi, tránh *scope creep* cho toàn bộ vòng đời dự án. | Hoàn thành trong giai đoạn **TASK 01** theo lịch nộp bài của giảng viên hướng dẫn. |
| **MT-02** | **Xây dựng ứng dụng quản lý thu/chi và thống kê cho sinh viên** | Phát triển đầy đủ các chức năng ghi nhận thu/chi (thêm, sửa, xóa, tìm kiếm, lọc), phân loại danh mục sinh viên và biểu đồ thống kê theo ngày/tuần/tháng. | 100% chức năng `In-Scope` hoạt động đúng luồng, vượt qua bộ kịch bản kiểm thử (*Test Cases*) không còn lỗi nghiêm trọng (*Critical/Blocker*). | Sử dụng công nghệ nguồn mở/miễn phí phù hợp năng lực của 04 thành viên (quy mô đồ án sinh viên). | Giải quyết trực tiếp nhu cầu ghi chép và theo dõi dòng tiền minh bạch của sinh viên. | Hoàn thành phát triển và kiểm thử trước mốc nghiệm thu **giữa kỳ / cuối học phần** theo kế hoạch nhóm. |
| **MT-03** | **Xây dựng cơ chế ngân sách và cảnh báo vượt ngưỡng** | Cho phép cài đặt hạn mức ngân sách tổng và/hoặc theo danh mục, tự động cập nhật số dư còn lại và phát cảnh báo trực quan khi chạm mốc cảnh báo sớm hoặc vượt 100%. | Logic tính tổng chi, phần trăm tiêu thụ và kích hoạt cảnh báo đạt độ chính xác 100% trên toàn bộ ca kiểm thử biên (dưới ngưỡng, chạm ngưỡng, vượt ngưỡng). | Tính toán dựa trên công thức tổng hợp trực tiếp từ CSDL giao dịch, không phụ thuộc hệ thống ngoài. | Là chức năng trọng tâm giúp sinh viên phòng tránh tình trạng chi tiêu vượt mức. | Hoàn thành tích hợp và kiểm chứng cùng đợt phát hành **SP-03** và **SP-06**. |
| **MT-04** | **Thực nghiệm và đánh giá các phương pháp dự báo chi tiêu đơn giản** | Cài đặt tối thiểu 03 phương pháp dự báo đơn giản (ví dụ: SMA, WMA/SES, Hồi quy tuyến tính đơn giản), chạy thực nghiệm trên cùng tập dữ liệu chi tiêu sinh viên đã tiền xử lý. | Có bảng số liệu và biểu đồ so sánh tối thiểu 02–03 chỉ số sai số chuẩn (như MAE, RMSE, MAPE) cho tất cả phương pháp; kết quả tái lập được khi chạy lại. | Các phương pháp dự báo đơn giản có công thức rõ ràng, triển khai nhanh bằng thư viện phổ biến và phù hợp chuỗi thời gian ngắn. | Trả lời trực tiếp câu hỏi nghiên cứu cốt lõi của đề tài NCKH và cung cấp dữ liệu dự báo tham khảo cho ứng dụng. | Hoàn thành thực nghiệm, báo cáo đánh giá (**SP-04**, **SP-05**) trước mốc báo cáo tổng kết học phần. |

### 2.3. Tiêu chí đánh giá hoàn thành (Success Criteria)

Dự án được đánh giá là hoàn thành mục tiêu khi đáp ứng đầy đủ các tiêu chí sau:

1. **Về ứng dụng phần mềm (`SP-03`):** Người dùng (sinh viên) thực hiện trơn tru các luồng nghiệp vụ cốt lõi: quản lý giao dịch thu/chi theo danh mục, thiết lập hạn mức ngân sách, xem báo cáo thống kê trực quan và nhận cảnh báo chính xác ngay khi chi tiêu đạt ngưỡng cảnh báo sớm hoặc vượt 100% ngân sách.
2. **Về nghiên cứu thực nghiệm dự báo (`SP-04`, `SP-05`):** Mô-đun thử nghiệm chạy ổn định và tái lập được trên bộ dữ liệu đã chuẩn hóa; báo cáo cung cấp đầy đủ bảng định lượng, biểu đồ đối chiếu sai số giữa các phương pháp dự báo chi tiêu đơn giản kèm nhận xét khoa học về ưu/nhược điểm và phương pháp phù hợp nhất với dữ liệu sinh viên.
3. **Về chất lượng kiểm thử (`SP-06`):** Có đầy đủ bộ kịch bản kiểm thử chức năng và các trường hợp biên (chi tiêu bằng 0, vừa chạm ngưỡng cảnh báo, vượt ngân sách, thiếu dữ liệu đầu vào dự báo), không tồn tại lỗi nghiêm trọng làm gián đoạn luồng chính.
4. **Về quản lý dự án và lưu trữ (`SP-01`, `SP-02`):** Toàn bộ hồ sơ quản lý dự án, tài liệu thiết kế, mã nguồn và báo cáo tổng kết được đồng bộ đầy đủ, nhất quán trên đúng thư mục và nhánh `nhom04-66httt2`, được nhóm trưởng và giảng viên hướng dẫn (`TS. Đỗ Oanh Cường`) nghiệm thu.
