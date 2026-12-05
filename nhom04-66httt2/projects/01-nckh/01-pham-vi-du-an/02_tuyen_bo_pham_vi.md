# TUYÊN BỐ PHẠM VI DỰ ÁN (PROJECT SCOPE STATEMENT)

**Thông tin quản lý tài liệu:**

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Học phần** | Quản lý dự án Công nghệ thông tin (QLDACNTT) |
| **Tên đề tài NCKH** | Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản |
| **Nhóm thực hiện** | `nhom04-66httt2` (Lớp học phần: 66HTTT2) |
| **Giảng viên hướng dẫn** | TS. Đỗ Oanh Cường |
| **Thành viên phụ trách tài liệu** | Nguyễn Linh Chi (MSV: 2451160750 – Vai trò: BA) |
| **Trạng thái tài liệu** | Bản dự thảo v1.0 – Đang chờ rà soát nội bộ `[NHÓM CẦN XÁC NHẬN]` |

---

## 1. TỔNG QUAN TUYÊN BỐ PHẠM VI

### 1.1. Tên dự án
**Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản.**

### 1.2. Mô tả ngắn gọn dự án
Dự án được nhóm `nhom04-66httt2` triển khai trong khuôn khổ học phần Quản lý dự án Công nghệ thông tin dựa trên đề tài nghiên cứu khoa học (NCKH) của nhóm. Dự án hướng tới giải quyết nhu cầu thực tế của sinh viên trong việc ghi chép, kiểm soát dòng tiền cá nhân và phòng tránh tình trạng chi tiêu mất cân đối, vượt quá khả năng tài chính theo từng chu kỳ.

Về mặt sản phẩm và nghiên cứu, dự án tập trung vào hai trụ cột chính:
1. **Xây dựng ứng dụng phần mềm** hỗ trợ sinh viên quản lý các khoản thu, chi, phân loại danh mục, thiết lập hạn mức ngân sách, nhận cảnh báo kịp thời khi chi tiêu tiệm cận hoặc vượt ngân sách, và xem thống kê báo cáo trực quan.
2. **Thử nghiệm và đánh giá các phương pháp dự báo chi tiêu đơn giản** trên dữ liệu chi tiêu đặc thù của sinh viên, từ đó đối chiếu độ chính xác giữa các phương pháp và rút ra nhận xét khoa học về tính phù hợp khi tích hợp hỗ trợ dự báo chi tiêu cá nhân.

### 1.3. Mục đích của tài liệu tuyên bố phạm vi
Tài liệu Tuyên bố phạm vi dự án được lập nhằm thực hiện các mục đích sau:
- **Xác lập ranh giới rõ ràng cho dự án:** Phân định minh bạch các hạng mục công việc thuộc phạm vi thực hiện (`In-Scope`) và các hạng mục không thực hiện (`Out-of-Scope`) trong phiên bản hiện tại, ngăn ngừa tình trạng mở rộng phạm vi tự phát (*scope creep*).
- **Chuẩn hóa sản phẩm bàn giao và tiêu chí nghiệm thu:** Định nghĩa cụ thể từng sản phẩm bàn giao (*Deliverables*) kèm điều kiện kiểm tra, làm căn cứ đánh giá mức độ hoàn thành của nhóm.
- **Tạo cơ sở thống nhất giữa các bên liên quan:** Làm tài liệu tham chiếu chung giữa 04 thành viên nhóm `nhom04-66httt2` và giảng viên hướng dẫn (`TS. Đỗ Oanh Cường`) trước khi chuyển sang bước phân rã công việc (`WBS`), phân công trách nhiệm (`RACI`) và lập kế hoạch tiến độ chi tiết.
- **Nhận diện sớm các giả định và ràng buộc:** Ghi nhận các điều kiện tiền đề và giới hạn về thời gian, nhân lực, công nghệ cũng như dữ liệu thử nghiệm để chủ động kiểm soát rủi ro trong quá trình triển khai.

---

## 2. SẢN PHẨM BÀN GIAO (DELIVERABLES)

Bảng dưới đây tổng hợp các sản phẩm dự kiến bàn giao của dự án kèm mô tả chi tiết và tiêu chí nghiệm thu tương ứng:

| Mã SP | Tên sản phẩm bàn giao | Mô tả cụ thể | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :---: | :--- | :--- | :--- |
| **SP-01** | **Bộ hồ sơ xác định phạm vi dự án (TASK 01)** | Gồm `danhsachnhom.md` và 04 tài liệu phạm vi (`01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`) lưu trữ đúng cấu trúc thư mục của nhóm trên nhánh `nhom04-66httt2`. | - Đủ tệp theo quy định TASK 01, không có nội dung giữ chỗ chưa hoàn thiện và không còn mục `[NHÓM CẦN XÁC NHẬN]` chưa chốt.<br>- Thông tin đề tài, thành viên và ánh xạ giữa WBS – Phạm vi – RACI nhất quán 100% giữa các tệp.<br>- 100% thành viên có commit hợp lệ gắn `[task01]` từ tài khoản GitHub cá nhân trên nhánh `nhom04-66httt2`. |
| **SP-02** | **Tài liệu đặc tả yêu cầu và thiết kế hệ thống** | Tài liệu mô tả yêu cầu chức năng, phi chức năng của ứng dụng; luồng nghiệp vụ thu/chi, ngân sách, cảnh báo; mô hình dữ liệu và thiết kế giao diện chính; kèm thiết kế luồng dữ liệu cho mô-đun dự báo. | - Bao phủ toàn bộ các hạng mục `In-Scope` của ứng dụng và bài toán dự báo.<br>- Mô hình dữ liệu thể hiện đầy đủ thực thể, thuộc tính và quan hệ cho giao dịch thu/chi, danh mục, ngân sách, cảnh báo và dữ liệu dự báo.<br>- Được tất cả thành viên nhóm rà soát và nhóm trưởng (`PM`) phê duyệt trước khi cài đặt (`[NHÓM CẦN XÁC NHẬN]` mức độ chi tiết tài liệu theo chuẩn mẫu báo cáo). |
| **SP-03** | **Ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên** | Sản phẩm phần mềm hoàn chỉnh ở quy mô đề tài NCKH trên nền tảng mục tiêu (`[NHÓM CẦN XÁC NHẬN]` Web hay Mobile), tích hợp đầy đủ các chức năng: quản lý thu/chi, phân loại danh mục, thiết lập và theo dõi ngân sách, cảnh báo vượt ngân sách, thống kê/báo cáo và giao diện xem kết quả dự báo chi tiêu. | - 100% chức năng `In-Scope` hoạt động đúng luồng nghiệp vụ, lưu trữ và truy xuất dữ liệu chính xác.<br>- Logic tính tổng thu, tổng chi, số dư còn lại của ngân sách và kích hoạt cảnh báo khi đạt/vượt ngưỡng (`[NHÓM CẦN XÁC NHẬN]` ngưỡng cảnh báo sớm) cho kết quả chính xác qua kiểm thử.<br>- Chạy ổn định trên môi trường thử nghiệm nội bộ mà không phát sinh lỗi nghiêm trọng (*Critical/Blocker*) làm gián đoạn luồng chính. |
| **SP-04** | **Mô-đun thử nghiệm các phương pháp dự báo chi tiêu đơn giản & Bộ dữ liệu thử nghiệm** | Mã nguồn/chương trình thực nghiệm các phương pháp dự báo chi tiêu đơn giản (`[NHÓM CẦN XÁC NHẬN]` danh sách và số lượng phương pháp cụ thể) kèm bộ dữ liệu đầu vào phục vụ huấn luyện/kiểm chứng và quy trình tiền xử lý dữ liệu. | - Cài đặt và thực thi thành công tất cả các phương pháp dự báo đơn giản đã thống nhất trên cùng một bộ dữ liệu thử nghiệm (`[NHÓM CẦN XÁC NHẬN]` nguồn, kích thước mẫu và độ dài chuỗi thời gian).<br>- Dữ liệu thử nghiệm có mô tả rõ cấu trúc trường thông tin, quy tắc làm sạch và cách phân chia tập kiểm chứng (*train/test* hoặc cửa sổ trượt).<br>- Kết quả dự báo có thể tái lập khi chạy lại trên cùng cấu hình và dữ liệu đầu vào. |
| **SP-05** | **Báo cáo đánh giá độ chính xác dự báo và Báo cáo tổng kết NCKH** | Báo cáo phân tích, đối chiếu độ chính xác của các phương pháp dự báo dựa trên các chỉ số đánh giá sai số (`[NHÓM CẦN XÁC NHẬN]` bộ chỉ số đo lường chính thức), kèm tài liệu tổng kết đề tài NCKH và hướng dẫn cài đặt/vận hành demo. | - Trình bày đầy đủ bảng kết quả định lượng và biểu đồ so sánh sai số của từng phương pháp dự báo trên bộ dữ liệu thử nghiệm.<br>- Đưa ra được kết luận khách quan về ưu, nhược điểm và phương pháp phù hợp nhất với bài toán chi tiêu sinh viên.<br>- Tài liệu hướng dẫn cài đặt cho phép người đánh giá khởi chạy lại bản demo theo đúng các bước mô tả. |
| **SP-06** | **Hồ sơ kiểm thử và Biên bản nghiệm thu nội bộ** | Bộ kịch bản kiểm thử (*Test Cases*), kết quả thực thi kiểm thử chức năng ứng dụng, kiểm chứng công thức ngân sách – cảnh báo – dự báo và biên bản xác nhận hoàn thành nội bộ của nhóm. | - Có kịch bản kiểm thử cho từng nhóm chức năng trong phạm vi (`In-Scope`) và các tình huống biên (chi tiêu bằng 0, đạt ngưỡng cảnh báo, vượt hạn mức ngân sách, thiếu dữ liệu đầu vào dự báo).<br>- Đạt tỷ lệ kiểm thử thành công và giới hạn lỗi tồn đọng theo ngưỡng nhóm thống nhất (`[NHÓM CẦN XÁC NHẬN]`). |

---

## 3. PHẠM VI CÔNG VIỆC (PROJECT SCOPE)

Để tạo ra các sản phẩm bàn giao nêu tại Mục 2, nhóm `nhom04-66httt2` sẽ triển khai các nhóm công việc chính sau theo trình tự quản lý dự án:

1. **Khởi tạo và hoạch định phạm vi dự án:**
   - Thống nhất thông tin đề tài, vai trò thành viên và hoàn thiện bộ hồ sơ phạm vi dự án (TASK 01), thiết lập cấu trúc phân rã công việc (`WBS`), ma trận `RACI` và cơ chế kiểm soát thay đổi phạm vi.
2. **Khảo sát nghiệp vụ và phân tích yêu cầu:**
   - Tổng hợp đặc điểm thu, chi phổ biến của sinh viên, xác định danh mục thu/chi, cơ chế thiết lập ngân sách, quy tắc cảnh báo vượt ngân sách và đặc tả yêu cầu dữ liệu cho bài toán dự báo.
3. **Thiết kế kiến trúc, dữ liệu và giao diện:**
   - Lựa chọn nền tảng công nghệ phù hợp (`[NHÓM CẦN XÁC NHẬN]`), thiết kế cơ sở dữ liệu, thiết kế các màn hình chức năng và xác định cách thức kết nối giữa dữ liệu chi tiêu của ứng dụng với mô-đun dự báo.
4. **Phát triển ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách:**
   - Hiện thực hóa các chức năng quản lý giao dịch thu/chi, phân loại danh mục, quản lý ngân sách, cơ chế cảnh báo và hệ thống thống kê, biểu đồ báo cáo.
5. **Xây dựng dữ liệu và thực nghiệm các phương pháp dự báo chi tiêu đơn giản:**
   - Chuẩn bị bộ dữ liệu thử nghiệm (`[NHÓM CẦN XÁC NHẬN]`), cài đặt các phương pháp dự báo chi tiêu đơn giản đã chọn và tiến hành chạy thử nghiệm theo kịch bản đánh giá thống nhất.
6. **Đánh giá độ chính xác dự báo và kiểm thử hệ thống:**
   - Tính toán các chỉ số đánh giá sai số dự báo, so sánh kết quả giữa các phương pháp; thực hiện kiểm thử chức năng, kiểm thử logic tính toán/cảnh báo và khắc phục lỗi phát sinh.
7. **Hoàn thiện tài liệu, báo cáo và nghiệm thu dự án:**
   - Biên soạn báo cáo đánh giá độ chính xác phương pháp dự báo, báo cáo tổng kết đề tài NCKH, hướng dẫn sử dụng/cài đặt và tổ chức nghiệm thu với giảng viên hướng dẫn.

---

## 4. TRONG PHẠM VI (IN-SCOPE)

Phiên bản dự án hiện tại **bao gồm** các nội dung chức năng và nghiên cứu sau:

### 4.1. Các chức năng của ứng dụng quản lý chi tiêu
- **Quản lý thu nhập và chi tiêu:**
  - Cho phép người dùng ghi nhận mới, xem danh sách, tìm kiếm/lọc theo thời gian hoặc danh mục, chỉnh sửa và xóa các khoản thu nhập và chi tiêu (số tiền, ngày giao dịch, danh mục, ghi chú).
  - Xác thực tính hợp lệ của dữ liệu đầu vào cơ bản (ví dụ: số tiền hợp lệ, ngày giao dịch hợp lệ, bắt buộc chọn danh mục).
- **Phân loại các khoản thu, chi:**
  - Cung cấp bộ danh mục thu và danh mục chi mặc định gắn với bối cảnh sinh viên (như ăn uống, nhà trọ, đi lại, học tập, sinh hoạt cá nhân, trợ cấp gia đình, làm thêm...).
  - Cho phép quản lý danh mục ở mức cơ bản (`[NHÓM CẦN XÁC NHẬN]` phạm vi cho phép thêm/sửa/xóa danh mục tùy chỉnh của người dùng hay cố định bộ danh mục chuẩn để phục vụ thống nhất dữ liệu dự báo).
- **Thiết lập và theo dõi ngân sách:**
  - Cho phép thiết lập hạn mức ngân sách chi tiêu theo chu kỳ (`[NHÓM CẦN XÁC NHẬN]` theo tháng, tuần hoặc tùy chọn chu kỳ) cho tổng chi tiêu và/hoặc theo từng danh mục chi tiêu.
  - Tự động cập nhật tổng số tiền đã chi, số dư ngân sách còn lại và tỷ lệ phần trăm ngân sách đã sử dụng ngay khi phát sinh hoặc chỉnh sửa/xóa giao dịch chi tiêu.
- **Cảnh báo khi chi tiêu vượt ngân sách:**
  - Theo dõi ngưỡng sử dụng ngân sách và phát sinh thông báo cảnh báo trực quan ngay trên giao diện ứng dụng khi chi tiêu chạm mốc cảnh báo sớm (`[NHÓM CẦN XÁC NHẬN]` ngưỡng phần trăm kích hoạt cảnh báo sớm) hoặc vượt quá 100% hạn mức ngân sách.
  - Ghi nhận và hiển thị danh sách/trạng thái các hạng mục ngân sách đang ở mức cảnh báo hoặc đã vượt hạn mức.
- **Thống kê, báo cáo chi tiêu:**
  - Tổng hợp số liệu tổng thu, tổng chi, chênh lệch thu – chi theo khoảng thời gian (`[NHÓM CẦN XÁC NHẬN]` ngày/tuần/tháng).
  - Trực quan hóa cơ cấu chi tiêu theo danh mục và biến động chi tiêu theo thời gian bằng bảng số liệu và biểu đồ.
- **Quản lý tài khoản/phiên sử dụng ở mức cơ bản:**
  - `[NHÓM CẦN XÁC NHẬN]` Xác định mô hình sử dụng là đa người dùng có đăng ký/đăng nhập cơ bản hay chế độ đơn người dùng cục bộ phục vụ thử nghiệm NCKH.

### 4.2. Nghiên cứu, thử nghiệm và đánh giá các phương pháp dự báo chi tiêu đơn giản
- **Xây dựng và thử nghiệm các phương pháp dự báo chi tiêu đơn giản:**
  - Lựa chọn và cài đặt các phương pháp dự báo chi tiêu ở mức độ đơn giản, dễ giải thích và phù hợp với đặc thù dữ liệu giao dịch ngắn hạn của sinh viên (`[NHÓM CẦN XÁC NHẬN]` danh sách cụ thể các phương pháp đưa vào so sánh).
  - Thực nghiệm dự báo mức chi tiêu cho kỳ tiếp theo (theo tổng chi tiêu hoặc theo nhóm chi tiêu chính `[NHÓM CẦN XÁC NHẬN]`) và hiển thị kết quả dự báo tham khảo trong ứng dụng hoặc mô-đun thử nghiệm.
- **Đánh giá độ chính xác của các phương pháp dự báo:**
  - Thiết kế kịch bản đánh giá trên cùng một tập dữ liệu thử nghiệm (`[NHÓM CẦN XÁC NHẬN]` dữ liệu khảo sát thực tế hay dữ liệu mô phỏng, số lượng mẫu và cách chia tập dữ liệu).
  - Đo lường và so sánh độ chính xác giữa các phương pháp bằng hệ thống chỉ số sai số thống nhất (`[NHÓM CẦN XÁC NHẬN]` các thước đo cụ thể được chọn), từ đó phân tích sai lệch và đề xuất phương pháp phù hợp nhất.

### 4.3. Tài liệu và kiểm thử đi kèm
- Hoàn thiện hồ sơ quản lý phạm vi dự án theo TASK 01 và các tài liệu báo cáo nghiên cứu, thiết kế, kiểm thử, hướng dẫn demo tương ứng với danh mục Sản phẩm bàn giao tại Mục 2.

---

## 5. NGOÀI PHẠM VI (OUT-OF-SCOPE)

Nhằm đảm bảo dự án phù hợp với quy mô đề tài NCKH của sinh viên và khung thời gian học phần, các nội dung sau đây **không thuộc phạm vi thực hiện** trong phiên bản này:

1. **Kết nối ngân hàng, ví điện tử và giao dịch tài chính thực:**
   - Không tích hợp Open Banking, API ngân hàng, ví điện tử để tự động đồng bộ biến động số dư hoặc đọc tin nhắn SMS/Email giao dịch ngân hàng.
   - Không hỗ trợ chức năng thanh toán hóa đơn, nạp tiền hoặc chuyển khoản trực tuyến.
2. **Nghiệp vụ tài chính nâng cao ngoài chi tiêu sinh viên cơ bản:**
   - Không xây dựng các tính năng quản lý đầu tư (chứng khoán, trái phiếu, tiền mã hóa), quản lý tài sản cố định, tính thuế thu nhập, hạch toán kế toán doanh nghiệp hoặc quản lý cho vay/trả góp đa bên phức tạp.
3. **Các mô hình dự báo phức tạp vượt ngoài phạm vi "phương pháp đơn giản":**
   - Không triển khai huấn luyện các mô hình học sâu (*Deep Learning*), mô hình ngôn ngữ lớn hoặc hệ thống khuyến nghị AI quy mô lớn đòi hỏi hạ tầng GPU và tập dữ liệu hàng trăm nghìn bản ghi (trừ khi có đề xuất thay đổi phạm vi được phê duyệt chính thức).
4. **Tính năng nhập liệu tự động nâng cao và đa kênh mở rộng:**
   - Không xây dựng chức năng nhận dạng hóa đơn bằng OCR/thị giác máy tính, nhập liệu bằng giọng nói, chatbot trợ lý ảo tự động hoặc gửi thông báo qua SMS/Zalo/Email bên ngoài ứng dụng (`[NHÓM CẦN XÁC NHẬN]` đối với thông báo đẩy ngoài trình duyệt/thiết bị).
5. **Phát triển đa nền tảng đồng thời và vận hành thương mại:**
   - Không phát triển song song nhiều nền tảng độc lập hoàn chỉnh (ví dụ vừa phát hành ứng dụng Web đầy đủ vừa phát hành ứng dụng di động gốc trên cả iOS và Android).
   - Không hỗ trợ đa ngôn ngữ và quy đổi đa tiền tệ tự động (mặc định tập trung bối cảnh sinh viên tại Việt Nam, đơn vị tiền tệ VND `[NHÓM CẦN XÁC NHẬN]`).
   - Không thực hiện triển khai vận hành thương mại quy mô lớn trên hạ tầng đám mây trả phí, không cam kết SLA bảo trì sau khi kết thúc nghiệm thu học phần và đề tài NCKH.

---

## 6. GIẢ ĐỊNH (ASSUMPTIONS)

Việc lập kế hoạch và thực hiện dự án dựa trên các giả định cốt lõi sau:

1. **Về sự tham gia và phối hợp của nhóm:** Tất cả 04 thành viên trong nhóm `nhom04-66httt2` tham gia đầy đủ trong suốt vòng đời dự án, hoàn thành công việc đúng vai trò phân công và tuân thủ quy trình làm việc trên kho mã nguồn nhóm.
2. **Về hướng dẫn chuyên môn:** Giảng viên hướng dẫn (`TS. Đỗ Oanh Cường`) phản hồi và góp ý định hướng tại các mốc kiểm tra để nhóm kịp thời chốt phương pháp dự báo, chỉ số đánh giá và yêu cầu kỹ thuật.
3. **Về tính khả dụng của dữ liệu thử nghiệm:** Nhóm có khả năng thu thập được dữ liệu chi tiêu của sinh viên (qua khảo sát ẩn danh/tình nguyện) hoặc xây dựng bộ dữ liệu mô phỏng có cơ sở hợp lý (`[NHÓM CẦN XÁC NHẬN]`), đảm bảo đủ độ dài chuỗi thời gian tối thiểu để các phương pháp dự báo đơn giản hoạt động và so sánh được.
4. **Về tính trung thực của dữ liệu đầu vào khi vận hành:** Khi kiểm thử hoặc sử dụng ứng dụng, người dùng nhập các khoản thu, chi và hạn mức ngân sách đầy đủ, chính xác theo đúng danh mục để chức năng cảnh báo và dự báo phản ánh đúng tình hình tài chính.
5. **Về trang thiết bị và công cụ làm việc:** Mỗi thành viên có máy tính cá nhân và kết nối Internet ổn định; các công cụ phát triển, quản lý dự án và thư viện phân tích dữ liệu sử dụng nguồn mở hoặc gói miễn phí phục vụ học tập mà không phát sinh chi phí bản quyền ngoài dự kiến.
6. **Về tính ổn định của yêu cầu sau khi chốt:** Sau khi tài liệu tuyên bố phạm vi và đặc tả yêu cầu được thống nhất, các thay đổi lớn sẽ được kiểm soát qua quy trình thay đổi phạm vi (`Change Request`) ở tệp `04_raci_va_kiem_soat_pham_vi.md` thay vì chỉnh sửa tự phát.

---

## 7. RÀNG BUỘC (CONSTRAINTS)

Dự án chịu sự chi phối của bốn nhóm ràng buộc chính dưới đây:

### 7.1. Ràng buộc về thời gian thực hiện
- Dự án phải hoàn thành theo tiến độ chung của học phần **Quản lý dự án Công nghệ thông tin** và lịch nghiệm thu đề tài NCKH của nhà trường/khoa.
- Các bài nộp từng giai đoạn (bắt đầu từ **TASK 01 – Xác định phạm vi dự án**) có thời hạn nộp cố định; mọi chậm trễ ở giai đoạn phân tích hoặc chuẩn bị dữ liệu sẽ ảnh hưởng trực tiếp đến thời gian lập trình, thử nghiệm dự báo và viết báo cáo đánh giá.
- *(Mốc ngày bắt đầu, ngày kết thúc chính thức và lịch trình từng giai đoạn cụ thể `[NHÓM CẦN XÁC NHẬN]` theo kế hoạch học phần).*

### 7.2. Ràng buộc về nhân lực
- Quy mô nhân sự cố định gồm **04 thành viên sinh viên** (`Vi Thị Thúy Ngân`, `Nguyễn Linh Chi`, `Đỗ Hoàng Sơn`, `Trần Đức Trung`), không bổ sung nhân sự bên ngoài.
- Các thành viên thực hiện dự án song song với nhiều môn học khác trong học kỳ nên quỹ thời gian mỗi tuần bị phân tán; đồng thời kinh nghiệm thực tế về xây dựng hệ thống hoàn chỉnh, thiết kế thực nghiệm khoa học và đánh giá mô hình dự báo còn ở mức sinh viên.
- *(Số giờ cam kết trung bình mỗi tuần của từng thành viên `[NHÓM CẦN XÁC NHẬN]`).*

### 7.3. Ràng buộc về công nghệ
- Dự án không có ngân sách tài chính để thuê máy chủ thương mại, dịch vụ lưu trữ trả phí hay các API dữ liệu có phí; do đó hệ thống bắt buộc sử dụng các công nghệ, nền tảng, cơ sở dữ liệu và thư viện mã nguồn mở hoặc gói miễn phí (*free-tier*).
- Giải pháp kỹ thuật lựa chọn phải tương thích với cấu hình máy tính cá nhân của 04 thành viên, dễ cài đặt lại khi trình bày demo và phù hợp với năng lực tiếp cận công nghệ của nhóm trong thời gian ngắn.
- *(Nền tảng triển khai, ngôn ngữ lập trình, framework, hệ quản trị CSDL và công cụ chạy thuật toán dự báo `[NHÓM CẦN XÁC NHẬN]`).*

### 7.4. Ràng buộc về dữ liệu phục vụ thử nghiệm và đánh giá dự báo
- **Tính riêng tư và khó khăn thu thập:** Dữ liệu thu, chi cá nhân là thông tin nhạy cảm nên việc kêu gọi sinh viên cung cấp dữ liệu chi tiêu chi tiết liên tục trong nhiều tháng gặp nhiều hạn chế về số lượng mẫu và tính liên tục.
- **Đặc thù biến động dữ liệu sinh viên:** Chi tiêu của sinh viên thường biến động không đều theo thời điểm (đầu học kỳ đóng học phí, mua giáo trình, dịp lễ Tết, kỳ nghỉ hè hoặc thay đổi trợ cấp), tạo ra nhiều điểm ngoại lai (*outliers*) khiến các phương pháp dự báo đơn giản dễ bị tăng sai số nếu dữ liệu ngắn hoặc chưa được xử lý phù hợp.
- **Tính nhất quán dữ liệu đầu vào:** Sự khác biệt về cách ghi chép, phân loại danh mục hoặc dữ liệu bị khuyết ngày/kỳ có thể làm sai lệch kết quả đánh giá độ chính xác giữa các phương pháp nếu không có quy tắc làm sạch thống nhất.
- *(Nguồn dữ liệu chính thức, kích thước tập mẫu, độ dài chuỗi thời gian tối thiểu và quy tắc tiền xử lý dữ liệu `[NHÓM CẦN XÁC NHẬN]`).*

---

## 8. TIÊU CHÍ CHẤP NHẬN PHẠM VI

Phạm vi dự án chỉ được nhóm và giảng viên hướng dẫn xác nhận đã đáp ứng đầy đủ khi thỏa mãn đồng thời các điều kiện sau:

1. **Hoàn thiện và thống nhất các tham số còn chờ xác nhận:**
   - Toàn bộ các nội dung gắn thẻ `[NHÓM CẦN XÁC NHẬN]` trong tài liệu này (nền tảng công nghệ, danh sách phương pháp dự báo, bộ chỉ số đánh giá, nguồn và quy mô dữ liệu thử nghiệm, ngưỡng cảnh báo ngân sách, ngưỡng kiểm thử, mốc thời gian) đã được nhóm họp thống nhất và cập nhật đầy đủ vào hồ sơ dự án.
2. **Đáp ứng đầy đủ chuẩn mực hồ sơ quản lý dự án (TASK 01 và các giai đoạn tiếp theo):**
   - Toàn bộ tệp tài liệu phạm vi (`danhsachnhom.md` và 04 tệp thuộc thư mục `01-pham-vi-du-an/`) đồng bộ đúng tên đề tài NCKH, đúng cấu trúc thư mục và quy tắc Git trên nhánh `nhom04-66httt2`.
   - Có sự nhất quán xuyên suốt giữa Tuyên bố phạm vi (`02_tuyen_bo_pham_vi.md`), Cây WBS (`03_wbs_phan_ra_cong_viec.md`) và Ma trận RACI (`04_raci_va_kiem_soat_pham_vi.md`).
3. **Hoàn thành 100% hạng mục Trong phạm vi (`In-Scope`) và kiểm soát tốt Ngoài phạm vi (`Out-of-Scope`):**
   - Tất cả 06 nhóm sản phẩm bàn giao (`SP-01` đến `SP-06`) được hoàn thành và đạt đầy đủ tiêu chí nghiệm thu (*Acceptance Criteria*) tương ứng.
   - Không có hạng mục thuộc danh sách `Out-of-Scope` bị tự ý đưa vào thực hiện nếu không có Phiếu yêu cầu thay đổi phạm vi (*Change Request*) được nhóm và giảng viên chấp thuận.
4. **Xác nhận giá trị nghiên cứu khoa học của bài toán dự báo:**
   - Mô-đun thử nghiệm thực thi thành công trên bộ dữ liệu đã chốt; báo cáo thể hiện rõ bảng số liệu đối chiếu độ chính xác của từng phương pháp dự báo chi tiêu đơn giản kèm lập luận khoa học rõ ràng, không suy diễn kết quả.
5. **Phê duyệt chính thức của nhóm trưởng và giảng viên hướng dẫn:**
   - Nhóm trưởng (`Vi Thị Thúy Ngân`) xác nhận nghiệm thu nội bộ toàn bộ các sản phẩm bàn giao và biên bản kiểm thử.
   - Giảng viên hướng dẫn (`TS. Đỗ Oanh Cường`) kiểm tra, đánh giá và xác nhận dự án đáp ứng phạm vi đề tài NCKH cũng như yêu cầu học phần QLDACNTT.
