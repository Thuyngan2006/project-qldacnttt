# BẢNG ƯỚC LƯỢNG PERT 31 GÓI WBS CẤP 3, TỔNG HỢP BOTTOM-UP, KHOẢNG TIN CẬY VÀ NGÂN SÁCH — [task03]

**Thông tin quản lý tài liệu:**

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Học phần** | Quản lý dự án Công nghệ thông tin (QLDACNTT) |
| **Mã / Nhóm thực hiện** | `nhom04-66httt2` (Lớp học phần: 66HTTT2) |
| **Tên đề tài NCKH** | Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản |
| **Giảng viên hướng dẫn** | TS. Đỗ Oanh Cường |
| **Kho lưu trữ & Nhánh** | `Thuyngan2006/project-qldacnttt` — nhánh `nhom04-66httt2` |
| **GitHub Project (Public)** | https://github.com/users/Thuyngan2006/projects/2 |
| **Phạm vi đối chiếu** | 31 gói WBS Cấp 3 (`1.1.1` – `1.7.4`) thuộc `In-Scope`, ánh xạ với GitHub Issues `#1` – `#31`; loại trừ `Out-of-Scope` (`#32` `[CR-01]`, đóng `not_planned`) |
| **Phiên bản** | Bản cập nhật v1.1 — bổ sung công nghệ vào cơ sở ước lượng và rà soát phép tính PERT |

---

## 1. QUY ƯỚC ƯỚC LƯỢNG PERT, CÔNG NGHỆ ÁP DỤNG VÀ RÀ SOÁT CÔNG VIỆC ẨN

### 1.1. Nguyên tắc ước lượng

- Áp dụng phương pháp ước lượng Bottom-Up kết hợp PERT ba điểm cho toàn bộ **31 gói công việc WBS Cấp 3** thuộc phạm vi `In-Scope`.
- Đơn vị ước lượng là giờ công thực hiện của thành viên, không phải thời gian lịch.
- Không tự ý bổ sung gói công việc hoặc đưa các hạng mục `Out-of-Scope` vào bảng.
- Các giá trị O, M, P được giữ theo bảng ước lượng ban đầu của nhóm; các giá trị E, độ lệch chuẩn và phương sai được tính lại theo công thức thống nhất.

### 1.2. Công thức PERT ba điểm

Mỗi gói công việc được ước lượng theo ba kịch bản:

- **O — Optimistic:** Thời gian thực hiện trong điều kiện thuận lợi.
- **M — Most Likely:** Thời gian thực hiện có khả năng xảy ra cao nhất.
- **P — Pessimistic:** Thời gian thực hiện khi có rủi ro kỹ thuật, dữ liệu hoặc phải chỉnh sửa nhiều lần.

Điều kiện bắt buộc:

\[
O \leq M \leq P
\]

Giá trị kỳ vọng:

\[
E = \frac{O+4M+P}{6}
\]

Độ lệch chuẩn:

\[
\sigma = \frac{P-O}{6}
\]

Phương sai:

\[
V_i = \sigma_i^2 = \left(\frac{P-O}{6}\right)^2
\]

Các gói có \(\sigma \geq 1,33\) giờ được đánh dấu cần theo dõi rủi ro tiến độ và xem xét phân bổ thời gian dự phòng.

### 1.3. Ngăn xếp công nghệ và công cụ dự kiến

Căn cứ vào phương án tài nguyên, phần mềm và công cụ đã nêu trong kế hoạch, nhóm sử dụng ngăn xếp công nghệ dự kiến như sau:

| Thành phần | Công nghệ / công cụ dự kiến | Phạm vi sử dụng |
| :--- | :--- | :--- |
| Giao diện ứng dụng | HTML5, CSS3, JavaScript | Xây dựng màn hình nhập liệu, quản lý giao dịch, ngân sách, cảnh báo và báo cáo |
| Xử lý nghiệp vụ phía máy chủ | Node.js | Xử lý yêu cầu, kiểm tra dữ liệu và kết nối cơ sở dữ liệu |
| Cơ sở dữ liệu | SQLite | Lưu trữ tài khoản, danh mục, giao dịch, ngân sách, cảnh báo và kết quả dự báo |
| Xử lý dữ liệu | Python, Pandas, NumPy | Đọc dữ liệu CSV/JSON, làm sạch, chuẩn hóa và tổng hợp chuỗi thời gian |
| Phương pháp dự báo | Python, Statsmodels và các hàm tính toán NumPy | Cài đặt trung bình trượt, trung bình trượt có trọng số, làm mịn mũ và hồi quy tuyến tính đơn giản |
| Biểu đồ và trực quan hóa | Matplotlib | Vẽ biểu đồ so sánh dự báo với thực tế, biểu đồ sai số và kết quả thực nghiệm |
| Quản lý mã nguồn | Git, GitHub | Quản lý phiên bản, nhánh làm việc, commit và Pull Request |
| Quản lý công việc | GitHub Projects, GitHub Issues | Theo dõi tiến độ, người phụ trách, ước lượng và trạng thái công việc |
| Thiết kế sơ đồ | draw.io | Vẽ sơ đồ kiến trúc, luồng dữ liệu và mô hình hệ thống |
| Soạn thảo tài liệu | Markdown, GitHub và công cụ soạn thảo văn bản | Xây dựng SRS, WBS, báo cáo, biên bản và hướng dẫn sử dụng |

**Lưu ý:** Đây là ngăn xếp công nghệ dự kiến theo kế hoạch nguồn lực. Nhóm cần xác nhận và thống nhất chính thức tại gói `1.3.1` trước khi triển khai. Nếu thay đổi công nghệ, cần cập nhật đồng bộ WBS, RACI, tài liệu thiết kế và các Issue liên quan.

### 1.4. Quy tắc làm tròn

- Giá trị E, \(\sigma\) và \(V_i\) được hiển thị đến 02 chữ số thập phân.
- Các phép tổng hợp được thực hiện từ giá trị chưa làm tròn, sau đó mới làm tròn kết quả hiển thị.
- Khi cập nhật trường `Estimate` trên GitHub Issues / GitHub Projects, nhóm quy đổi về bội số 0,5 giờ hoặc số nguyên gần nhất theo yêu cầu giao diện.
- Nếu giá trị trên GitHub được làm tròn khác với bảng PERT, cần ghi chú trong Issue để tránh nhầm lẫn giữa số liệu ước lượng chi tiết và số liệu hiển thị.

### 1.5. Rà soát các công việc dễ bị bỏ sót

Các hoạt động sau đã được tính vào O, M, P của những gói công việc liên quan:

- Họp nhóm, rà soát chéo tài liệu và xử lý các vấn đề phụ thuộc giữa các thành viên.
- Thu thập, ẩn danh hóa, làm sạch, xử lý dữ liệu thiếu và ngoại lệ.
- Thiết kế, lập trình và tích hợp giao diện, xử lý nghiệp vụ, cơ sở dữ liệu và mô-đun dự báo.
- Kiểm thử chức năng, ghi nhận lỗi, sửa lỗi và kiểm thử hồi quy.
- Biên soạn báo cáo nghiên cứu, báo cáo tổng kết, hướng dẫn cài đặt, slide và kịch bản bảo vệ.

---

## 2. BẢNG ƯỚC LƯỢNG PERT CHI TIẾT CHO 31 GÓI WBS CẤP 3

**Quy ước:** Cột `Phụ trách (R)` là người thực hiện chính trước khi cân bằng tải. Công nghệ trong cột Basis of Estimates thể hiện công cụ và kỹ thuật dự kiến sử dụng để thực hiện gói công việc, không đồng nghĩa với việc sản phẩm đã hoàn thành.

| Mã WBS | Issue | Tên gói công việc WBS Cấp 3 | O | M | P | E | σ | Vi | Phụ trách (R) | Basis of Estimates — Cơ sở ước lượng và công nghệ |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `1.1.1` | `#1` | Xác lập bối cảnh, mục tiêu và tuyên bố phạm vi dự án | 4 | 6 | 10 | **6.33** | **1.00** | **1.00** | `Thuyngan2006` | Xây dựng 01 tài liệu Scope Statement khoảng 6 trang, rà soát 02 vòng. Sử dụng Markdown để soạn thảo, Git/GitHub để quản lý phiên bản và đối chiếu phạm vi `In-Scope` / `Out-of-Scope`. |
| `1.1.2` | `#2` | Lập kế hoạch tổng thể, Milestone và quy trình quản lý Git | 4 | 6 | 8 | **6.00** | **0.67** | **0.44** | `Thuyngan2006` | Cấu hình nhánh `nhom04-66httt2`, 07 Milestones và quy tắc commit. Sử dụng Git, GitHub Issues, GitHub Projects và Markdown để quản lý mã nguồn, tiến độ và biểu mẫu công việc. |
| `1.1.3` | `#3` | Xây dựng cây WBS 3 cấp và từ điển gói công việc | 4 | 6 | 10 | **6.33** | **1.00** | **1.00** | `chinl272k6-art` | Phân rã 03 cấp gồm 07 gói cấp 2 và 31 gói cấp 3; mô tả đầu ra và tiêu chí nghiệm thu. Sử dụng Markdown để lập từ điển WBS, draw.io để trình bày cây phân rã và GitHub để quản lý phiên bản. |
| `1.1.4` | `#4` | Thiết lập ma trận trách nhiệm RACI và cơ chế phối hợp | 3 | 4 | 7 | **4.33** | **0.67** | **0.44** | `DoHoangSon2005` | Xây dựng ma trận RACI cho 04 thành viên trên 31 gói WBS. Sử dụng bảng Markdown hoặc bảng tính để lập ma trận, GitHub Projects để đối chiếu người phụ trách và trạng thái công việc. |
| `1.1.5` | `#5` | Thiết lập quy trình kiểm soát thay đổi và quản lý rủi ro | 3 | 4 | 7 | **4.33** | **0.67** | **0.44** | `DuckTrun` | Xây dựng quy trình Change Request 04 bước, biểu mẫu CR và danh sách 08 rủi ro. Sử dụng GitHub Issues để ghi nhận yêu cầu thay đổi, nhãn Issue để phân loại và Markdown để lưu sổ rủi ro. |
| `1.2.1` | `#6` | Khảo sát hành vi chi tiêu sinh viên và danh mục mặc định | 4 | 6 | 10 | **6.33** | **1.00** | **1.00** | `chinl272k6-art` | Thiết kế phiếu khảo sát 12 câu hỏi, thu thập phản hồi 30–50 sinh viên và chuẩn hóa 08 danh mục. Sử dụng Google Forms hoặc biểu mẫu trực tuyến để khảo sát; xuất CSV, dùng Python và Pandas để tổng hợp, kiểm tra và thống kê dữ liệu. |
| `1.2.2` | `#7` | Đặc tả yêu cầu chức năng quản lý thu chi và ngân sách | 6 | 9 | 14 | **9.33** | **1.33** | **1.78** | `chinl272k6-art` | Đặc tả 06 nhóm chức năng và 12 use case. Sử dụng Markdown để viết SRS, draw.io để mô tả Use Case và Activity Diagram; đối chiếu yêu cầu với các chức năng dự kiến triển khai bằng JavaScript và Node.js. |
| `1.2.3` | `#8` | Đặc tả yêu cầu phi chức năng (hiệu năng, bảo mật, UI) | 4 | 6 | 9 | **6.17** | **0.83** | **0.69** | `chinl272k6-art` | Xác định 10 tiêu chí phi chức năng, gồm thời gian phản hồi, tính toàn vẹn số liệu và khả dụng. Sử dụng Markdown để lập đặc tả; xác định tiêu chí kiểm tra cho giao diện HTML/CSS/JavaScript, xử lý Node.js và lưu trữ SQLite. |
| `1.2.4` | `#9` | Xác định bài toán và yêu cầu đánh giá phương pháp dự báo | 4 | 5 | 8 | **5.33** | **0.67** | **0.44** | `DuckTrun` | Xác định bài toán dự báo chuỗi thời gian theo tuần/tháng, 04 phương pháp và 03 chỉ số MAE, RMSE, MAPE. Sử dụng Python, Pandas, NumPy và Statsmodels để xác định cấu trúc dữ liệu, phương pháp và tiêu chí đánh giá. |
| `1.2.5` | `#10` | Rà soát, đối chiếu và phê duyệt tài liệu đặc tả yêu cầu | 3 | 5 | 8 | **5.17** | **0.83** | **0.69** | `Thuyngan2006` | Tổ chức review chéo toàn nhóm, kiểm tra tính nhất quán giữa SRS và phạm vi. Sử dụng GitHub để quản lý phiên bản, Pull Request để rà soát thay đổi và Markdown để ghi nhận kết quả phê duyệt. |
| `1.3.1` | `#11` | Lựa chọn công nghệ, thư viện và môi trường triển khai | 4 | 6 | 9 | **6.17** | **0.83** | **0.69** | `DoHoangSon2005` | Đánh giá 03 phương án Tech Stack miễn phí và chạy thử môi trường trên 04 máy. So sánh HTML5/CSS3/JavaScript, Node.js, SQLite với Python, Pandas, NumPy, Statsmodels và Matplotlib; kiểm tra khả năng cài đặt, tương thích và tích hợp trước khi chốt. |
| `1.3.2` | `#12` | Thiết kế kiến trúc hệ thống và luồng kết nối dự báo | 4 | 6 | 10 | **6.33** | **1.00** | **1.00** | `DuckTrun` | Thiết kế 03 sơ đồ: kiến trúc tổng thể, luồng dữ liệu giao dịch–cảnh báo và luồng dữ liệu dự báo. Sử dụng draw.io để mô tả giao diện HTML/CSS/JavaScript, máy chủ Node.js, CSDL SQLite và mô-đun Python; xác định trao đổi dữ liệu qua CSV/JSON. |
| `1.3.3` | `#13` | Thiết kế mô hình dữ liệu và lược đồ cơ sở dữ liệu | 4 | 6 | 9 | **6.17** | **0.83** | **0.69** | `DoHoangSon2005` | Thiết kế ERD và 06 bảng Users, Categories, Transactions, Budgets, Alerts, ForecastResults. Sử dụng draw.io để vẽ ERD, SQLite để xác định kiểu dữ liệu, khóa chính, khóa ngoại và ràng buộc toàn vẹn. |
| `1.3.4` | `#14` | Thiết kế giao diện UI/UX ứng dụng và màn hình dự báo | 5 | 8 | 12 | **8.17** | **1.17** | **1.36** | `chinl272k6-art` | Thiết kế wireframe/mockup cho 07 màn hình chính. Sử dụng công cụ thiết kế giao diện phù hợp và draw.io để mô tả luồng thao tác; định hướng triển khai giao diện bằng HTML5, CSS3 và JavaScript. |
| `1.4.1` | `#15` | Khởi tạo khung ứng dụng, CSDL và quản lý phiên dùng | 5 | 8 | 12 | **8.17** | **1.17** | **1.36** | `DoHoangSon2005` | Dựng cấu trúc mã nguồn gồm `frontend`, `backend`, `database`; khởi tạo 06 bảng CSDL và dữ liệu danh mục. Sử dụng HTML/CSS/JavaScript cho giao diện, Node.js cho xử lý phía máy chủ và SQLite cho lưu trữ dữ liệu; Git để quản lý mã nguồn. |
| `1.4.2` | `#16` | Phát triển chức năng quản lý giao dịch thu/chi và danh mục | 6 | 9 | 14 | **9.33** | **1.33** | **1.78** | `DoHoangSon2005` | Xây dựng CRUD cho giao dịch và danh mục, gồm khoảng 08 API/hàm xử lý, kiểm tra dữ liệu và giao diện thao tác. Sử dụng JavaScript để xử lý giao diện, Node.js để tiếp nhận và xử lý yêu cầu, SQLite để truy vấn và cập nhật giao dịch. |
| `1.4.3` | `#17` | Phát triển thiết lập hạn mức ngân sách theo chu kỳ | 4 | 6 | 9 | **6.17** | **0.83** | **0.69** | `DuckTrun` | Xây dựng logic và giao diện thiết lập ngân sách tổng/theo danh mục. Sử dụng JavaScript và Node.js để tính tổng chi, số dư, tỷ lệ sử dụng; truy vấn SQLite để lấy giao dịch theo tuần/tháng và cập nhật ngân sách. |
| `1.4.4` | `#18` | Phát triển cơ chế cảnh báo tiệm cận và vượt ngân sách | 4 | 6 | 10 | **6.33** | **1.00** | **1.00** | `DuckTrun` | Xây dựng quy tắc cảnh báo 02 mức: tiệm cận 80% và vượt 100%. Sử dụng JavaScript/Node.js để tính tỷ lệ sử dụng ngân sách, truy vấn SQLite để kiểm tra dữ liệu và hiển thị trạng thái cảnh báo trên giao diện HTML/CSS. |
| `1.4.5` | `#19` | Phát triển thống kê trực quan và hiển thị kết quả dự báo | 6 | 9 | 14 | **9.33** | **1.33** | **1.78** | `DoHoangSon2005` | Tích hợp 03 nhóm biểu đồ: cơ cấu danh mục, xu hướng thu–chi và đối chiếu thực tế–dự báo. Sử dụng Node.js/SQLite để tổng hợp dữ liệu, JavaScript để hiển thị trên giao diện; Python và Matplotlib để tạo biểu đồ phục vụ phân tích thực nghiệm và báo cáo. |
| `1.5.1` | `#20` | Thu thập và chuẩn bị bộ dữ liệu chi tiêu sinh viên | 5 | 8 | 13 | **8.33** | **1.33** | **1.78** | `chinl272k6-art` | Tổng hợp, ẩn danh hóa và chuẩn hóa 50–150 chuỗi/bản ghi chi tiêu. Sử dụng biểu mẫu khảo sát để thu thập, xuất dữ liệu CSV/JSON và Python/Pandas để kiểm tra cấu trúc, trường dữ liệu, tính đầy đủ và tính hợp lệ. |
| `1.5.2` | `#21` | Tiền xử lý, làm sạch chuỗi thời gian và chia tập kiểm chứng | 4 | 6 | 10 | **6.33** | **1.00** | **1.00** | `DuckTrun` | Viết quy trình làm sạch 04 bước: chuẩn hóa ngày, xử lý giá trị thiếu, xử lý ngoại lệ và tổng hợp theo kỳ. Sử dụng Python, Pandas và NumPy để làm sạch dữ liệu, sắp xếp chuỗi thời gian và chia tập train/test theo thứ tự thời gian. |
| `1.5.3` | `#22` | Cài đặt các phương pháp dự báo chi tiêu đơn giản | 6 | 9 | 15 | **9.50** | **1.50** | **2.25** | `DuckTrun` | Cài đặt 04 phương pháp: SMA, WMA, SES và hồi quy tuyến tính đơn giản. Sử dụng Python và NumPy cho tính toán, Pandas cho quản lý chuỗi thời gian, Statsmodels cho phương pháp làm mịn mũ; kiểm tra kết quả bằng bộ dữ liệu thử nghiệm. |
| `1.5.4` | `#23` | Vận hành kịch bản thực nghiệm và ghi nhận kết quả tái lập | 5 | 7 | 11 | **7.33** | **1.00** | **1.00** | `DoHoangSon2005` | Đóng gói kịch bản chạy thực nghiệm trên cùng bộ dữ liệu và cấu hình. Sử dụng Python để chạy các phương pháp, Pandas để tổng hợp kết quả, CSV/JSON để lưu đầu ra và GitHub để quản lý mã nguồn kịch bản. |
| `1.6.1` | `#24` | Tính toán chỉ số sai số và so sánh độ chính xác dự báo | 4 | 5 | 8 | **5.33** | **0.67** | **0.44** | `DuckTrun` | Tính MAE, RMSE và MAPE cho 04 phương pháp. Sử dụng Python, NumPy và Pandas để tính toán, Matplotlib để vẽ biểu đồ đối chiếu dự báo với thực tế và tổng hợp kết quả. |
| `1.6.2` | `#25` | Xây dựng bộ test case chức năng, cảnh báo và tình huống biên | 5 | 7 | 11 | **7.33** | **1.00** | **1.00** | `chinl272k6-art` | Viết 35–40 test case bao phủ nhập thu/chi, ngân sách, cảnh báo 80%/100% và tình huống biên. Sử dụng bảng tính hoặc Markdown để quản lý test case, GitHub Issues để liên kết lỗi và xác định tiêu chí kiểm thử cho giao diện, Node.js và SQLite. |
| `1.6.3` | `#26` | Thực thi kiểm thử ứng dụng và ghi nhận danh sách lỗi | 4 | 6 | 9 | **6.17** | **0.83** | **0.69** | `DoHoangSon2005` | Thực thi 35–40 test case trên bản ứng dụng tích hợp; kiểm tra giao diện, xử lý nghiệp vụ và dữ liệu lưu trữ. Sử dụng trình duyệt để kiểm thử giao diện HTML/CSS/JavaScript, kiểm tra xử lý Node.js, truy vấn SQLite và ghi nhận Bug Log trên GitHub Issues. |
| `1.6.4` | `#27` | Sửa lỗi (bug fixing) và kiểm thử hồi quy sau chỉnh sửa | 4 | 6 | 10 | **6.33** | **1.00** | **1.00** | `DuckTrun` | Khắc phục lỗi từ gói `1.6.3`, chạy lại các luồng chính sau khi chỉnh sửa. Sử dụng Git để quản lý thay đổi mã nguồn, GitHub Issues để theo dõi lỗi và thực hiện kiểm thử lại giao diện, Node.js, SQLite cùng mô-đun Python khi có liên quan. |
| `1.7.1` | `#28` | Biên soạn báo cáo đánh giá độ chính xác phương pháp dự báo | 4 | 5 | 8 | **5.33** | **0.67** | **0.44** | `DuckTrun` | Viết chuyên đề khoảng 8–10 trang, trình bày dữ liệu, phương pháp và kết quả. Sử dụng Markdown hoặc công cụ soạn thảo văn bản; lấy bảng kết quả từ Pandas và biểu đồ Matplotlib để phân tích MAE, RMSE, MAPE. |
| `1.7.2` | `#29` | Biên soạn báo cáo tổng kết NCKH và tài liệu hướng dẫn | 8 | 11 | 17 | **11.50** | **1.50** | **2.25** | `Thuyngan2006` | Hoàn thiện báo cáo tổng kết khoảng 25–35 trang và hướng dẫn cài đặt/sử dụng. Sử dụng Markdown hoặc công cụ soạn thảo văn bản; đưa vào báo cáo sơ đồ draw.io, bảng dữ liệu, kết quả Python và hướng dẫn cài đặt Node.js, SQLite, Python cùng thư viện liên quan. |
| `1.7.3` | `#30` | Tổng hợp hồ sơ kiểm thử, nghiệm thu và bộ slide trình bày | 4 | 6 | 9 | **6.17** | **0.83** | **0.69** | `chinl272k6-art` | Tổng hợp biên bản kiểm thử, nghiệm thu và minh chứng GitHub; thiết kế 12–15 slide. Sử dụng GitHub để trích xuất trạng thái Issue/Project, công cụ trình chiếu để thiết kế slide và Markdown để lưu hồ sơ nghiệm thu. |
| `1.7.4` | `#31` | Chuẩn bị kịch bản bảo vệ, diễn tập demo và nghiệm thu | 8 | 11 | 17 | **11.50** | **1.50** | **2.25** | `Thuyngan2006` | Xây dựng kịch bản trình bày 12–15 phút, 15 câu hỏi phản biện và diễn tập demo. Kiểm tra ứng dụng Node.js/SQLite, giao diện HTML/CSS/JavaScript, mô-đun dự báo Python và toàn bộ hồ sơ trên GitHub trước khi nghiệm thu. |

---

## 3. TỔNG HỢP BOTTOM-UP THEO WBS CẤP 2 VÀ CONTINGENCY RESERVE

### 3.1. Phương pháp tổng hợp

Tổng nỗ lực kỳ vọng của từng giai đoạn được tính bằng tổng giá trị E của các gói công việc Cấp 3 trực thuộc:

\[
E_{\text{giai đoạn}} = \sum E_i
\]

Giả định các gói công việc độc lập về nguồn rủi ro, phương sai của giai đoạn được tính bằng tổng phương sai của các gói:

\[
V_{\text{giai đoạn}} = \sum V_i
\]

Độ lệch chuẩn của giai đoạn:

\[
\sigma_{\text{giai đoạn}} = \sqrt{\sum V_i}
\]

### 3.2. Bảng tổng hợp Bottom-Up

| Mã Cấp 2 | Tên giai đoạn / Milestone | Số gói | Tổng E (giờ) | Tổng phương sai ΣVi | Độ lệch chuẩn σ (giờ) | Nhận xét rủi ro và gói cần giám sát |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `1.1` | Khởi tạo và hoạch định phạm vi `[SP-01]` | 5 | **27.33** | **3.33** | **1.83** | Cần chốt sớm phạm vi, WBS, RACI và quy trình quản lý thay đổi để tránh ảnh hưởng các giai đoạn sau. |
| `1.2` | Khảo sát nghiệp vụ và phân tích yêu cầu `[SP-02]` | 5 | **32.33** | **4.61** | **2.15** | Gói `1.2.2` có E = 9.33 giờ, σ = 1.33 giờ; cần rà soát kỹ yêu cầu chức năng và quy tắc nghiệp vụ. |
| `1.3` | Thiết kế kiến trúc, dữ liệu và giao diện `[SP-02]` | 4 | **26.83** | **3.75** | **1.94** | Gói `1.3.4` có E = 8.17 giờ; cần đảm bảo thiết kế giao diện phù hợp với kiến trúc và dữ liệu đã thống nhất. |
| `1.4` | Phát triển ứng dụng quản lý chi tiêu và cảnh báo `[SP-03]` | 5 | **39.33** | **6.61** | **2.57** | Giai đoạn có nỗ lực cao nhất; cần theo dõi các gói `1.4.2`, `1.4.5` vì có khối lượng phát triển và tích hợp lớn. |
| `1.5` | Xây dựng dữ liệu và thực nghiệm dự báo `[SP-04]` | 4 | **31.50** | **6.03** | **2.46** | Gói `1.5.3` có σ = 1.50 giờ; cần kiểm soát chất lượng dữ liệu và tính đúng đắn của các phương pháp dự báo. |
| `1.6` | Đánh giá độ chính xác dự báo và kiểm thử hệ thống `[SP-05, SP-06]` | 4 | **25.17** | **3.14** | **1.77** | Cần bảo đảm đủ thời gian cho 35–40 test case, sửa lỗi và kiểm thử hồi quy. |
| `1.7` | Hoàn thiện tài liệu, báo cáo và nghiệm thu dự án `[SP-05, SP-06]` | 4 | **34.50** | **5.64** | **2.37** | Gói `1.7.2` và `1.7.4` có σ = 1.50 giờ; cần dành thời gian cho biên tập báo cáo và diễn tập bảo vệ. |
| — | **Tổng nỗ lực trước dự phòng (Total E)** | **31** | **217.00** | **33.11** | **5.75** | Tổng nỗ lực kỳ vọng của 100% gói WBS Cấp 3 thuộc `In-Scope`. |
| — | **Contingency Reserve (15% Total E)** | — | **32.55** | — | — | Dự phòng thời gian để xử lý các rủi ro kỹ thuật, dữ liệu và chỉnh sửa sản phẩm. |
| — | **Tổng kế hoạch nguồn lực (Total E + Reserve)** | — | **249.55** | — | — | Thấp hơn quỹ khả dụng toàn nhóm 276.00 giờ, còn chênh lệch 26.45 giờ. |

### 3.3. Phân tích dự phòng

Nhóm lựa chọn mức dự phòng 15% trên tổng nỗ lực kỳ vọng:

\[
Reserve = 217.00 \times 15\% = 32.55\text{ giờ}
\]

Tổng kế hoạch nguồn lực sau dự phòng:

\[
Total = 217.00 + 32.55 = 249.55\text{ giờ}
\]

So sánh với quỹ thời gian khả dụng:

\[
276.00 - 249.55 = 26.45\text{ giờ}
\]

Như vậy, tổng kế hoạch nguồn lực sau dự phòng vẫn nằm trong giới hạn 276 giờ khả dụng của nhóm. Phần chênh lệch 26.45 giờ là biên độ còn lại, không được tự động sử dụng để mở rộng phạm vi dự án.

---

## 4. PHÂN TÍCH KHOẢNG TIN CẬY VÀ XÁC SUẤT HOÀN THÀNH THEO Z-SCORE

### 4.1. Cơ sở tính toán

Tổng giá trị kỳ vọng:

\[
E_{\text{tổng}} = 217.00\text{ giờ}
\]

Tổng phương sai:

\[
V_{\text{tổng}} = 33.11
\]

Độ lệch chuẩn tổng hợp:

\[
\sigma_{\text{tổng}} = \sqrt{33.11} \approx 5.75\text{ giờ}
\]

Khoảng ước lượng được tính theo công thức:

\[
E_{\text{tổng}} \pm Z \times \sigma_{\text{tổng}}
\]

### 4.2. Bảng khoảng tin cậy

| Mức độ tin cậy | Giá trị Z-score | Công thức tính khoảng | Khoảng ước lượng giờ công | Ý nghĩa |
| :---: | :---: | :--- | :---: | :--- |
| **68.27%** | Z = ±1 | \(217.00 \pm 1 \times 5.75\) | **211.25h – 222.75h** | Khoảng dao động thông thường quanh giá trị kỳ vọng. |
| **95.45%** | Z = ±2 | \(217.00 \pm 2 \times 5.75\) | **205.49h – 228.51h** | Khoảng tin cậy mở rộng, giúp nhóm đánh giá mức biến động nỗ lực có thể xảy ra. |
| **99.73%** | Z = ±3 | \(217.00 \pm 3 \times 5.75\) | **199.74h – 234.26h** | Khoảng bao phủ rộng, thể hiện kịch bản biến động lớn quanh giá trị kỳ vọng theo giả định phân phối chuẩn. |

*Lưu ý: Các mức 68.27%, 95.45% và 99.73% tương ứng với quy tắc 1σ, 2σ và 3σ của phân phối chuẩn. Đây là khoảng ước lượng thống kê dựa trên giả định mô hình, không phải cam kết tuyệt đối về thời gian hoàn thành.*

### 4.3. Khoảng ước lượng 95.45% theo từng giai đoạn WBS Cấp 2

Sử dụng công thức:

\[
CI = E_{\text{giai đoạn}} \pm 2\sigma_{\text{giai đoạn}}
\]

| Mã giai đoạn | Tổng E (giờ) | σ (giờ) | Cận dưới (giờ) | Cận trên (giờ) |
| :---: | :---: | :---: | :---: | :---: |
| `1.1` | 27.33 | 1.83 | **23.68** | **30.98** |
| `1.2` | 32.33 | 2.15 | **28.04** | **36.63** |
| `1.3` | 26.83 | 1.94 | **22.96** | **30.71** |
| `1.4` | 39.33 | 2.57 | **34.19** | **44.48** |
| `1.5` | 31.50 | 2.46 | **26.59** | **36.41** |
| `1.6` | 25.17 | 1.77 | **21.62** | **28.71** |
| `1.7` | 34.50 | 2.37 | **29.75** | **39.25** |

### 4.4. Kiểm chứng mức dự phòng

Tại ngưỡng tổng kế hoạch nguồn lực sau dự phòng:

\[
T = 249.55\text{ giờ}
\]

Giá trị Z:

\[
Z = \frac{249.55-217.00}{5.75} \approx 5.66
\]

Theo giả định phân phối chuẩn, ngưỡng này nằm cao hơn mức 3σ. Do đó, mức dự phòng 15% có biên độ lớn hơn khoảng dao động 3σ của tổng nỗ lực kỳ vọng.

Tuy nhiên, xác suất hoàn thành thực tế còn phụ thuộc vào mức độ độc lập giữa các gói công việc, năng lực thành viên, tiến độ bàn giao và các rủi ro phát sinh. Vì vậy, nhóm vẫn cần theo dõi tiến độ thực tế trên GitHub Projects và cập nhật ước lượng khi có thay đổi được phê duyệt.

---

## 5. ƯỚC LƯỢNG NGUỒN LỰC PHI NHÂN LỰC VÀ NGÂN SÁCH

Toàn bộ chi phí được quy đổi thống nhất sang VNĐ. Nhóm ưu tiên phần mềm mã nguồn mở và công cụ miễn phí để đảm bảo tính khả thi của đề tài NCKH sinh viên.

| Nhóm RBS | Hạng mục | Số lượng | Đơn vị | Đơn giá (VNĐ) | Thành tiền (VNĐ) | Rủi ro và phương án dự phòng / thay thế |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Hạ tầng và thiết bị** | Laptop cá nhân của 04 thành viên để lập trình, kiểm thử và chạy mô hình dự báo đơn giản | 4 | máy | 0 | **0** | Không yêu cầu GPU chuyên dụng. Nếu máy cá nhân gặp sự cố, nhóm đồng bộ mã nguồn qua GitHub và chuyển sang máy thành viên khác hoặc môi trường Google Colab/Kaggle miễn phí. |
| **Phần mềm và công cụ** | VS Code, Git/GitHub, GitHub Projects, Python, Pandas, NumPy, Statsmodels, Matplotlib, Node.js, SQLite, draw.io | 1 | bộ | 0 | **0** | Ưu tiên công cụ mã nguồn mở và miễn phí. Nếu công cụ trực tuyến bị giới hạn, chuyển sang phần mềm cục bộ có chức năng tương đương. |
| **Dữ liệu và thực nghiệm** | Bộ dữ liệu khảo sát chi tiêu sinh viên đã ẩn danh và chuỗi thời gian chuẩn hóa | 1 | bộ | 0 | **0** | Dữ liệu được thu thập tự nguyện, ẩn danh. Nếu số lượng dữ liệu thực tế không đủ, nhóm sử dụng dữ liệu mô phỏng có cơ sở và ghi rõ nguồn gốc trong báo cáo. |
| **Ngân sách trực tiếp** | Chi phí in ấn, hoàn thiện hồ sơ và tài liệu trình bày | 1 | gói | 0 | **0** | Ưu tiên nộp tài liệu điện tử. Nếu cần in ấn, chi phí phát sinh dự kiến tối đa 150.000 VNĐ và được nhóm thống nhất trước khi sử dụng. |
| **Dự phòng tiến độ** | Contingency Reserve 15% tổng nỗ lực | 32.55 | giờ công | — | **Không quy đổi thành tiền mặt** | Dùng để xử lý rủi ro kỹ thuật, dữ liệu, sửa lỗi và chỉnh sửa tài liệu; không phải khoản chi tiền mặt. |
| **Tổng ngân sách tiền mặt bắt buộc** | — | — | — | — | **0 VNĐ** | Dự án sử dụng thiết bị cá nhân và công cụ miễn phí; chi phí in ấn nếu có được xem là khoản phát sinh tùy chọn. |

### 5.1. Đánh giá tính khả thi về nguồn lực

- **Nhân lực:** Tổng nỗ lực kỳ vọng 217.00 giờ, sau khi cộng dự phòng 15% là 249.55 giờ.
- **Năng lực khả dụng:** Quỹ thời gian khả dụng của nhóm là 276.00 giờ.
- **Phần mềm:** Sử dụng các công cụ miễn phí và mã nguồn mở, không yêu cầu mua giấy phép thương mại.
- **Thiết bị:** Sử dụng laptop cá nhân của 04 thành viên; không yêu cầu phần cứng chuyên dụng.
- **Dữ liệu:** Ưu tiên khảo sát tự nguyện, ẩn danh; dữ liệu mô phỏng chỉ sử dụng khi có ghi chú rõ ràng.

Kết quả ước lượng cho thấy kế hoạch có thể triển khai trong giới hạn nguồn lực đã xác định, với điều kiện nhóm duy trì tiến độ, thống nhất công nghệ trước khi phát triển và không mở rộng phạm vi ngoài kế hoạch.

---

## 6. NGUYÊN TẮC CÂN BẰNG TẢI VÀ KIỂM SOÁT THAY ĐỔI ƯỚC LƯỢNG

### 6.1. Nguyên tắc cân bằng tải

- Bảng PERT tại Mục 2 thể hiện người phụ trách chính trước khi cân bằng tải.
- Khi một thành viên có tổng khối lượng công việc vượt quá năng lực khả dụng, nhóm xem xét điều chuyển một phần công việc cho thành viên còn năng lực.
- Việc điều chuyển phải bảo đảm người nhận có đủ kiến thức và khả năng thực hiện công việc.
- Sau khi cân bằng tải, người phụ trách mới phải được cập nhật đồng bộ trong RACI, GitHub Issues và GitHub Projects.
- Không tự ý thay đổi phạm vi, đầu ra hoặc tiêu chí nghiệm thu chỉ nhằm giảm khối lượng công việc.

### 6.2. Theo dõi các gói có độ bất định cao

Các gói cần được ưu tiên theo dõi gồm:

| Mã WBS | Gói công việc | E (giờ) | σ (giờ) | Nguyên nhân cần theo dõi |
| :---: | :--- | :---: | :---: | :--- |
| `1.2.2` | Đặc tả yêu cầu chức năng | 9.33 | 1.33 | Yêu cầu nghiệp vụ có thể thay đổi sau khi rà soát. |
| `1.4.2` | Phát triển chức năng quản lý giao dịch | 9.33 | 1.33 | Có nhiều luồng CRUD, kiểm tra dữ liệu và truy vấn CSDL. |
| `1.4.5` | Phát triển thống kê và hiển thị dự báo | 9.33 | 1.33 | Phụ thuộc vào dữ liệu tổng hợp và kết quả mô-đun dự báo. |
| `1.5.1` | Thu thập và chuẩn bị dữ liệu | 8.33 | 1.33 | Có thể thiếu dữ liệu hợp lệ hoặc chuỗi thời gian chưa đủ dài. |
| `1.5.3` | Cài đặt phương pháp dự báo | 9.50 | 1.50 | Có rủi ro về chất lượng dữ liệu và sai lệch kết quả dự báo. |
| `1.7.2` | Biên soạn báo cáo tổng kết | 11.50 | 1.50 | Cần thời gian tổng hợp, biên tập và chuẩn hóa nội dung. |
| `1.7.4` | Chuẩn bị bảo vệ và nghiệm thu | 11.50 | 1.50 | Phụ thuộc vào mức độ hoàn thiện của ứng dụng và hồ sơ. |

### 6.3. Kiểm soát thay đổi

Mọi thay đổi liên quan đến công nghệ, khối lượng công việc, người phụ trách hoặc thời gian ước lượng phải được ghi nhận và rà soát trước khi cập nhật.

Quy trình thực hiện:

1. Thành viên tạo yêu cầu thay đổi trên GitHub Issues.
2. Nhóm đánh giá ảnh hưởng đến phạm vi, WBS, PERT, RACI và tiến độ.
3. Nhóm trưởng cùng các thành viên liên quan thống nhất phương án xử lý.
4. Cập nhật tài liệu và GitHub Projects sau khi thay đổi được chấp thuận.

Các hạng mục ngoài phạm vi như Open Banking, thanh toán thực, OCR, Deep Learning và mở rộng thương mại không được tự ý đưa vào kế hoạch ước lượng. Yêu cầu thay đổi ngoài phạm vi phải được xử lý theo quy trình Change Request; Issue `#32` `[CR-01]` được giữ trạng thái `not_planned` theo quyết định phạm vi hiện tại.

---

## 7. KẾT LUẬN

Bảng ước lượng PERT được xây dựng theo phương pháp Bottom-Up cho 31 gói công việc WBS Cấp 3, bảo đảm mỗi gói có giá trị O, M, P, E, độ lệch chuẩn, phương sai, người phụ trách và cơ sở ước lượng cụ thể.

Để khắc phục yêu cầu bổ sung kỹ thuật, cơ sở ước lượng đã gắn công nghệ và công cụ dự kiến với từng nhóm công việc: Git/GitHub và Markdown cho quản lý dự án; draw.io cho thiết kế; HTML5, CSS3, JavaScript, Node.js và SQLite cho ứng dụng; Python, Pandas, NumPy, Statsmodels và Matplotlib cho xử lý dữ liệu, dự báo và đánh giá kết quả.

Kết quả tính toán sau rà soát:

- Tổng nỗ lực kỳ vọng: **217.00 giờ**.
- Tổng phương sai: **33.11**.
- Độ lệch chuẩn tổng hợp: **5.75 giờ**.
- Dự phòng 15%: **32.55 giờ**.
- Tổng kế hoạch sau dự phòng: **249.55 giờ**.
- Quỹ thời gian khả dụng: **276.00 giờ**.
- Chênh lệch còn lại: **26.45 giờ**.

Các kết quả này là cơ sở để nhóm tiếp tục cân bằng tải, theo dõi tiến độ trên GitHub Projects và kiểm soát việc thực hiện dự án theo đúng phạm vi đã thống nhất.

---

**Tài liệu liên quan:**

- `02_tuyen_bo_pham_vi.md` — Tuyên bố phạm vi dự án.
- `03_wbs_phan_ra_cong_viec.md` — Cấu trúc phân rã công việc và Từ điển WBS.
- `04_raci_va_kiem_soat_pham_vi.md` — Ma trận trách nhiệm và kiểm soát thay đổi.
- `03_danh_gia_va_can_bang_nguon_luc.md` — Đánh giá nguồn lực và cân bằng tải.
- GitHub Issues `#1` – `#31` — Các gói công việc thuộc phạm vi dự án.
- GitHub Issue `#32` — Yêu cầu thay đổi phạm vi `[CR-01]` đã được ghi nhận là `not_planned`.