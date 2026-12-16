# Bảng Ước Lượng PERT 31 Gói WBS Cấp 3, Tổng Hợp Bottom-Up, Khoảng Tin Cậy Và Ngân Sách — [task03]

**Thông tin quản lý tài liệu:**

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Học phần** | Quản lý dự án Công nghệ thông tin (QLDACNTT) |
| **Mã / Nhóm thực hiện** | `nhom04-66httt2` (Lớp học phần: 66HTTT2) |
| **Tên đề tài NCKH** | Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản |
| **Giảng viên hướng dẫn** | TS. Đỗ Oanh Cường |
| **Kho lưu trữ & Nhánh** | `Thuyngan2006/project-qldacnttt` — nhánh `nhom04-66httt2` |
| **GitHub Project (Public)** | https://github.com/users/Thuyngan2006/projects/2 |
| **Phạm vi đối chiếu** | 31 gói WBS Cấp 3 (`1.1.1` – `1.7.4`) thuộc `In-Scope` (TH1) ánh xạ 1–1 sang GitHub Issues (`#1` – `#31`, TH2); loại trừ `Out-of-Scope` (`#32` `[CR-01]` đóng `not_planned`) |

---

## 1. Quy ước ước lượng PERT, quy tắc làm tròn và rà soát công việc ẩn

1. **Nguyên tắc phạm vi tuyệt đối:**
   - Chỉ thực hiện ước lượng Bottom-Up kết hợp PERT ba điểm cho **100% gói công việc WBS Cấp 3 (`1.1.1` – `1.7.4`, tổng 31 gói)** thuộc `In-Scope`.
   - Không tự ý tạo thêm Issue mới và không đưa các hạng mục thuộc `Out-of-Scope` vào bảng ước lượng.
2. **Công thức PERT ba điểm (đơn vị: giờ công):**
   - Mỗi gói công việc được ước lượng theo 3 kịch bản:
     - **$O$ (*Optimistic* — tốt nhất):** Nỗ lực thực hiện khi mọi điều kiện kỹ thuật, dữ liệu và phối hợp đều thuận lợi.
     - **$M$ (*Most Likely* — khả dĩ nhất):** Nỗ lực thực tế thường gặp trong điều kiện làm việc bình thường của nhóm.
     - **$P$ (*Pessimistic* — xấu nhất):** Nỗ lực khi phát sinh rủi ro kỹ thuật, dữ liệu nhiễu/khuyết thiếu hoặc phải chỉnh sửa nhiều vòng.
   - **Ràng buộc bắt buộc:** $O \le M \le P$.
   - **Giá trị kỳ vọng ($E$):**
     $$E = \frac{O + 4M + P}{6}$$
   - **Độ lệch chuẩn / độ bất định ($\sigma$) và Phương sai ($V_i$):**
     $$\sigma = \frac{P - O}{6}, \qquad V_i = \sigma_i^2 = \left(\frac{P - O}{6}\right)^2$$
   - Các gói có $\sigma \ge 1.33\text{ giờ}$ (tương ứng $P - O \ge 8\text{ giờ}$) được gắn cờ theo dõi rủi ro tiến độ và phân bổ dự phòng.
3. **Quy tắc làm tròn đồng nhất:**
   - Trong toàn bộ bảng tính PERT, bảng tổng hợp Bottom-Up và phân tích khoảng tin cậy dưới đây, các chỉ số $E$, $\sigma$ và $V_i$ được giữ **02 chữ số thập phân** để bảo toàn độ chính xác toán học.
   - Khi đồng bộ lên trường `Estimate` của GitHub Issue / GitHub Project, nhóm quy tròn về bội số `0.5 giờ` (hoặc số nguyên gần nhất nếu giao diện yêu cầu) và ghi chú rõ trong bình luận Issue nếu có điều chỉnh phân công.
4. **Rà soát các công việc dễ bị bỏ sót đã được tính trực tiếp vào `O`, `M`, `P`:**
   - Họp nhóm định kỳ hằng tuần, rà soát chéo sản phẩm và họp giải quyết rủi ro/phụ thuộc.
   - Thu thập, ẩn danh hóa, làm sạch, xử lý giá trị thiếu/ngoại lệ và chia tập kiểm chứng dữ liệu (`1.2.1`, `1.5.1`, `1.5.2`).
   - Tích hợp giữa giao diện nhập liệu, cơ sở dữ liệu, logic cảnh báo ngân sách và mô-đun dự báo (`1.3.2`, `1.4.1–1.4.5`).
   - Thiết kế test case, chạy kiểm thử chức năng, sửa lỗi (`bug fixing`) và kiểm thử hồi quy (`1.6.2–1.6.4`).
   - Biên soạn báo cáo đánh giá phương pháp dự báo, báo cáo tổng kết NCKH, tài liệu hướng dẫn, slide và kịch bản bảo vệ (`1.7.1–1.7.4`).

---

## 2. Bảng ước lượng PERT chi tiết cho 31 gói WBS Cấp 3 (`1.1.1` – `1.7.4`)

*(Ghi chú: Cột `Phụ trách (R)` phản ánh phân công trước cân bằng tải để đối chiếu với bảng Demand ban đầu ở `03_danh_gia_va_can_bang_nguon_luc.md`; sau cân bằng tải `Resource Smoothing`, phần điều chuyển giữa các thành viên được cập nhật đồng bộ lên GitHub Issues).*

| Mã WBS | Issue | Tên gói công việc WBS Cấp 3 | O | M | P | E | sigma | $V_i = \sigma^2$ | Phụ trách (`R`) | Basis of Estimates (Cơ sở ước lượng chi tiết) |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `1.1.1` | `#1` | Xác lập bối cảnh, mục tiêu & tuyên bố phạm vi dự án | 4 | 6 | 10 | **6.33** | **1.00** | 1.00 | `Thuyngan2006` | `01` tài liệu Scope Statement (`~6` trang), rà soát `02` vòng với nhóm và GVHD để chốt rõ `In-Scope` / `Out-of-Scope`. |
| `1.1.2` | `#2` | Lập kế hoạch tổng thể, Milestone & quy trình quản lý Git | 4 | 6 | 8 | **6.00** | **0.67** | 0.44 | `Thuyngan2006` | Cấu hình nhánh `nhom04-66httt2`, `07` Milestones trên GitHub Projects, quy ước commit & template Issue/PR. |
| `1.1.3` | `#3` | Xây dựng cây WBS 3 cấp & từ điển gói công việc | 4 | 6 | 10 | **6.33** | **1.00** | 1.00 | `chinl272k6-art` | Phân rã `03` cấp gồm `07` gói cấp 2 và `31` gói cấp 3; viết từ điển mô tả đầu ra và tiêu chí nghiệm thu cho từng gói. |
| `1.1.4` | `#4` | Thiết lập ma trận trách nhiệm RACI & cơ chế phối hợp | 3 | 4 | 7 | **4.33** | **0.67** | 0.44 | `DoHoangSon2005` | Bảng RACI cho `04` thành viên trên `31` gói WBS, quy tắc bàn giao & lịch họp đồng bộ hằng tuần. |
| `1.1.5` | `#5` | Thiết lập quy trình kiểm soát thay đổi & quản lý rủi ro | 3 | 4 | 7 | **4.33** | **0.67** | 0.44 | `DuckTrun` | Luồng xử lý Change Request (`04` bước), template CR và sổ nhận diện `08` rủi ro kỹ thuật/dữ liệu ban đầu. |
| `1.2.1` | `#6` | Khảo sát hành vi chi tiêu sinh viên & danh mục mặc định | 4 | 6 | 10 | **6.33** | **1.00** | 1.00 | `chinl272k6-art` | Tạo phiếu khảo sát (`12` câu hỏi), thu thập/tổng hợp phản hồi của `30–50` sinh viên và chuẩn hóa `08` danh mục thu-chi mặc định. |
| `1.2.2` | `#7` | Đặc tả yêu cầu chức năng quản lý thu chi & ngân sách | 6 | 9 | 14 | **9.33** | **1.33** | 1.78 | `chinl272k6-art` | Đặc tả `06` nhóm chức năng cốt lõi và `12` use case chi tiết (`~1.5h/use case` ở mức `M`), dự phòng `5h` chỉnh sửa luồng nghiệp vụ. |
| `1.2.3` | `#8` | Đặc tả yêu cầu phi chức năng (hiệu năng, bảo mật, UI) | 4 | 6 | 9 | **6.17** | **0.83** | 0.69 | `chinl272k6-art` | Xác định `10` tiêu chí phi chức năng (thời gian phản hồi `< 2s`, tính toàn vẹn số liệu tiền tệ, ẩn danh dữ liệu & khả dụng). |
| `1.2.4` | `#9` | Xác định bài toán & yêu cầu đánh giá phương pháp dự báo | 4 | 5 | 8 | **5.33** | **0.67** | 0.44 | `DuckTrun` | Định nghĩa bài toán dự báo chuỗi thời gian chi tiêu theo tuần/tháng, lựa chọn `04` mô hình đơn giản và `03` chỉ số sai số (`MAE`, `RMSE`, `MAPE`). |
| `1.2.5` | `#10` | Rà soát, đối chiếu & phê duyệt tài liệu đặc tả yêu cầu | 3 | 5 | 8 | **5.17** | **0.83** | 0.69 | `Thuyngan2006` | Tổ chức buổi review chéo toàn nhóm (`2h`), kiểm tra tính nhất quán SRS với phạm vi và lập biên bản chốt baseline yêu cầu. |
| `1.3.1` | `#11` | Lựa chọn công nghệ, thư viện & môi trường triển khai | 4 | 6 | 9 | **6.17** | **0.83** | 0.69 | `DoHoangSon2005` | Đánh giá `03` phương án tech stack miễn phí, chốt công cụ lập trình/CSDL/thư viện biểu đồ & chạy thử môi trường trên `04` máy. |
| `1.3.2` | `#12` | Thiết kế kiến trúc hệ thống & luồng kết nối dự báo | 4 | 6 | 10 | **6.33** | **1.00** | 1.00 | `DuckTrun` | Vẽ `03` sơ đồ (kiến trúc tổng thể, luồng dữ liệu giao dịch–cảnh báo, luồng xuất dữ liệu sang mô-đun dự báo) bằng draw.io. |
| `1.3.3` | `#13` | Thiết kế mô hình dữ liệu & lược đồ cơ sở dữ liệu | 4 | 6 | 9 | **6.17** | **0.83** | 0.69 | `DoHoangSon2005` | Thiết kế ERD và đặc tả chi tiết `06` bảng dữ liệu (`Users`, `Categories`, `Transactions`, `Budgets`, `Alerts`, `ForecastResults`). |
| `1.3.4` | `#14` | Thiết kế giao diện UI/UX ứng dụng & màn hình dự báo | 5 | 8 | 12 | **8.17** | **1.17** | 1.36 | `chinl272k6-art` | Thiết kế wireframe/mockup cho `07` màn hình chính (`~1.1h/màn hình` ở mức `M`), dự phòng `4h` tối ưu bố cục cảnh báo & biểu đồ. |
| `1.4.1` | `#15` | Khởi tạo khung ứng dụng, CSDL & quản lý phiên dùng | 5 | 8 | 12 | **8.17** | **1.17** | 1.36 | `DoHoangSon2005` | Dựng cấu trúc thư mục `src/` (`frontend`, `backend`, `database`), tạo script `06` bảng CSDL, dữ liệu khởi tạo và phiên làm việc. |
| `1.4.2` | `#16` | Phát triển chức năng quản lý giao dịch thu/chi & danh mục | 6 | 9 | 14 | **9.33** | **1.33** | 1.78 | `DoHoangSon2005` | Xây dựng CRUD cho giao dịch thu/chi và danh mục (`08` API/hàm xử lý + validate dữ liệu + giao diện thao tác), dự phòng `5h` lỗi nhập liệu. |
| `1.4.3` | `#17` | Phát triển thiết lập hạn mức ngân sách theo chu kỳ | 4 | 6 | 9 | **6.17** | **0.83** | 0.69 | `DuckTrun` | Xây dựng logic & giao diện thiết lập ngân sách tổng và theo từng danh mục chi tiêu theo tuần/tháng (`04` chức năng chính). |
| `1.4.4` | `#18` | Phát triển cơ chế cảnh báo tiệm cận & vượt ngân sách | 4 | 6 | 10 | **6.33** | **1.00** | 1.00 | `DuckTrun` | Lập trình bộ quy tắc tính tỷ lệ sử dụng ngân sách, cảnh báo `02` mức (tiệm cận `80%` và vượt `100%`) kèm hiển thị thông báo trực quan. |
| `1.4.5` | `#19` | Phát triển thống kê trực quan & hiển thị kết quả dự báo | 6 | 9 | 14 | **9.33** | **1.33** | 1.78 | `DoHoangSon2005` | Tích hợp `03` biểu đồ trực quan (tỷ trọng danh mục, xu hướng thu-chi, đường đối chiếu thực tế vs dự báo), dự phòng `5h` khớp định dạng dữ liệu. |
| `1.5.1` | `#20` | Thu thập & chuẩn bị bộ dữ liệu chi tiêu sinh viên | 5 | 8 | 13 | **8.33** | **1.33** | 1.78 | `chinl272k6-art` | Tổng hợp, ẩn danh hóa và chuẩn hóa định dạng CSV/JSON cho `50–150` chuỗi/bản ghi chi tiêu sinh viên; dự phòng `5h` nếu thiếu mẫu hợp lệ. |
| `1.5.2` | `#21` | Tiền xử lý, làm sạch chuỗi thời gian & chia tập kiểm chứng | 4 | 6 | 10 | **6.33** | **1.00** | 1.00 | `DuckTrun` | Viết script làm sạch (`04` bước: chuẩn hóa mốc ngày, điền khuyết, xử lý ngoại lệ, tổng hợp theo kỳ) và chia tập `train/test` theo thời gian. |
| `1.5.3` | `#22` | Cài đặt các phương pháp dự báo chi tiêu đơn giản | 6 | 9 | 15 | **9.50** | **1.50** | 2.25 | `DuckTrun` | Cài đặt & tinh chỉnh `04` phương pháp dự báo đơn giản (SMA, WMA, SES, hồi quy tuyến tính đơn giản), dự phòng `6h` ($\sigma = 1.50\text{h}$) khi dữ liệu nhiễu. |
| `1.5.4` | `#23` | Vận hành kịch bản thực nghiệm & ghi nhận kết quả tái lập | 5 | 7 | 11 | **7.33** | **1.00** | 1.00 | `DoHoangSon2005` | Đóng gói kịch bản chạy thực nghiệm tự động, chạy kiểm chứng lặp lại trên nhiều chuỗi chi tiêu và xuất bảng kết quả thô có thể tái lập. |
| `1.6.1` | `#24` | Tính toán chỉ số sai số & so sánh độ chính xác dự báo | 4 | 5 | 8 | **5.33** | **0.67** | 0.44 | `DuckTrun` | Tính toán `03` chỉ số sai số (`MAE`, `RMSE`, `MAPE`) cho cả `04` phương pháp, lập bảng xếp hạng và phân tích ưu/nhược điểm từng mô hình. |
| `1.6.2` | `#25` | Xây dựng bộ test case chức năng, cảnh báo & tình huống biên | 5 | 7 | 11 | **7.33** | **1.00** | 1.00 | `chinl272k6-art` | Viết `35–40` test case bao phủ đầy đủ luồng nhập thu-chi, tính toán ngân sách, kích hoạt cảnh báo `80%/100%` và các trường hợp biên. |
| `1.6.3` | `#26` | Thực thi kiểm thử ứng dụng & ghi nhận danh sách lỗi | 4 | 6 | 9 | **6.17** | **0.83** | 0.69 | `DoHoangSon2005` | Thực thi toàn bộ `35–40` test case trên bản chạy tích hợp, chụp ảnh/log minh chứng và lập danh sách lỗi (`Bug Log`) phân theo mức độ nghiêm trọng. |
| `1.6.4` | `#27` | Sửa lỗi (bug fixing) & kiểm thử hồi quy sau chỉnh sửa | 4 | 6 | 10 | **6.33** | **1.00** | 1.00 | `DuckTrun` | Khắc phục các lỗi chức năng/hiển thị được ghi nhận ở `1.6.3` và chạy kiểm thử hồi quy toàn bộ luồng chính để chốt bản ổn định. |
| `1.7.1` | `#28` | Biên soạn báo cáo đánh giá độ chính xác phương pháp dự báo | 4 | 5 | 8 | **5.33** | **0.67** | 0.44 | `DuckTrun` | Viết chuyên đề phân tích kết quả thực nghiệm dự báo (`~8–10` trang), biểu đồ so sánh sai số và khuyến nghị lựa chọn mô hình phù hợp. |
| `1.7.2` | `#29` | Biên soạn báo cáo tổng kết NCKH & tài liệu hướng dẫn | 8 | 11 | 17 | **11.50** | **1.50** | 2.25 | `Thuyngan2006` | Hoàn thiện báo cáo tổng kết NCKH (`25–35` trang) và hướng dẫn cài đặt/sử dụng; dự phòng `6h` ($\sigma = 1.50\text{h}$) cho `02` vòng biên tập, chuẩn hóa trích dẫn. |
| `1.7.3` | `#30` | Tổng hợp hồ sơ kiểm thử, nghiệm thu & bộ slide trình bày | 4 | 6 | 9 | **6.17** | **0.83** | 0.69 | `chinl272k6-art` | Tổng hợp biên bản kiểm thử/nghiệm thu, phụ lục minh chứng GitHub và thiết kế bộ `12–15` slide báo cáo tổng kết. |
| `1.7.4` | `#31` | Chuẩn bị kịch bản bảo vệ, diễn tập demo & nghiệm thu | 8 | 11 | 17 | **11.50** | **1.50** | 2.25 | `Thuyngan2006` | Xây dựng kịch bản trình bày `12–15` phút, bộ `15` câu hỏi phản biện dự kiến, diễn tập demo dữ liệu thật và rà soát chốt toàn bộ hồ sơ nộp. |

---

## 3. Tổng hợp Bottom-Up theo WBS Cấp 2 và Contingency Reserve

- **Phương pháp hợp nhất độ bất định ($\sigma$):** Áp dụng giả định các gói công việc độc lập về nguồn rủi ro kỹ thuật, phương sai của mỗi giai đoạn Cấp 2 bằng tổng phương sai các gói Cấp 3 bên trong ($\sum V_i = \sum \sigma_i^2$), và độ lệch chuẩn giai đoạn là $\sigma_{\text{giai đoạn}} = \sqrt{\sum V_i}$.

| Mã Cấp 2 | Tên giai đoạn / Milestone | Số gói | Tổng `E` (giờ) | Tổng phương sai $\sum V_i$ | Độ lệch chuẩn $\sigma = \sqrt{\sum V_i}$ (giờ) | Nhận xét rủi ro & gói cần giám sát |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `1.1` | Khởi tạo và hoạch định phạm vi `[SP-01]` | 5 | **27.32** | 3.67 | 1.91 | Rủi ro thấp; cần chốt sớm phạm vi & WBS để mở khóa các giai đoạn sau |
| `1.2` | Khảo sát nghiệp vụ và phân tích yêu cầu `[SP-02]` | 5 | **32.33** | 4.42 | 2.10 | Gói `1.2.2` (`9.33h`, $\sigma=1.33\text{h}$) có khối lượng đặc tả lớn; cần review kỹ ở `1.2.5` |
| `1.3` | Thiết kế kiến trúc, dữ liệu và giao diện `[SP-02]` | 4 | **26.84** | 3.72 | 1.93 | Gói `1.3.4` (`8.17h`, $\sigma=1.17\text{h}$); là nút giao quan trọng trước khi lập trình |
| `1.4` | Phát triển ứng dụng quản lý chi tiêu & cảnh báo `[SP-03]` | 5 | **39.33** | 6.58 | 2.57 | Giai đoạn nỗ lực cao nhất (`39.33h`); tập trung theo dõi `1.4.2` và `1.4.5` (`9.33h`, $\sigma=1.33\text{h}$) |
| `1.5` | Xây dựng dữ liệu & thực nghiệm dự báo đơn giản `[SP-04]` | 4 | **31.49** | 5.97 | 2.44 | Chứa gói rủi ro cao `1.5.3` (`9.50h`, $\sigma=1.50\text{h}$) và `1.5.1` (`8.33h`, $\sigma=1.33\text{h}$) |
| `1.6` | Đánh giá độ chính xác dự báo & kiểm thử hệ thống `[SP-05, SP-06]` | 4 | **25.16** | 3.12 | 1.77 | Dành đủ biên độ cho `1.6.2` (`7.33h`) và kiểm thử hồi quy `1.6.4` (`6.33h`) |
| `1.7` | Hoàn thiện tài liệu, báo cáo & nghiệm thu dự án `[SP-05, SP-06]` | 4 | **34.50** | 6.80 | 2.61 | Giai đoạn có độ bất định lớn nhất ($\sigma=2.61\text{h}$) do `1.7.2` và `1.7.4` (`11.50h`, $\sigma=1.50\text{h}$) |
| — | **Tổng nỗ lực trước dự phòng (`Total E`)** | **31** | **217.13** | **34.28** | **5.86** | Tổng nỗ lực kỳ vọng của 100% WBS Cấp 3 `In-Scope` |
| — | **Contingency Reserve (`15%` trên `Total E`)** | — | **32.57** | — | — | Chọn mức **`15%`** (nằm giữa chuẩn `10%–20%`) để hấp thụ rủi ro từ các gói $\sigma \ge 1.33\text{h}$ |
| — | **Tổng kế hoạch nguồn lực (`Total E + Reserve`)** | — | **249.70** | — | — | Thấp hơn tổng quỹ khả dụng toàn nhóm (`276.00h`), đảm bảo tính khả thi |

---

## 4. Phân tích khoảng tin cậy và xác suất hoàn thành theo Z-score

Với tổng giá trị kỳ vọng $E_{\text{tổng}} = \mathbf{217.13\text{ giờ}}$ và độ lệch chuẩn tổng hợp $\sigma_{\text{tổng}} = \sqrt{34.28} = \mathbf{5.86\text{ giờ}}$:

| Mức độ tin cậy | Giá trị `Z-score` | Công thức tính khoảng | Khoảng ước lượng giờ công | Khoảng tin cậy 95% theo từng giai đoạn & giải trình |
| :---: | :---: | :---: | :---: | :--- |
| **68.27%** | $Z = \pm 1.00$ | $E_{\text{tổng}} \pm 1.00 \times \sigma_{\text{tổng}}$ | **`211.27h – 222.99h`** | Khoảng dao động thông thường khi các mốc kỹ thuật và dữ liệu diễn ra đúng kế hoạch. |
| **90.00%** | $Z = \pm 1.645$ | $E_{\text{tổng}} \pm 1.645 \times \sigma_{\text{tổng}}$ | **`207.49h – 226.77h`** | Ngưỡng cam kết độ tin cậy cao (`90%` xác suất tổng nỗ lực không vượt `226.77h`). |
| **95.00%** | $Z = \pm 1.96$ | $E_{\text{tổng}} \pm 1.96 \times \sigma_{\text{tổng}}$ | **`205.64h – 228.62h`** | Ngưỡng an toàn thống kê `95%` (vẫn thấp hơn tổng quỹ `Available Hours = 276.00h` là `47.38h`). |
| **99.73%** | $Z = \pm 3.00$ | $E_{\text{tổng}} \pm 3.00 \times \sigma_{\text{tổng}}$ | **`199.55h – 234.71h`** | Kịch bản cực đoan gần như tuyệt đối; mức dự phòng `15%` (`+32.57h` $\rightarrow$ `249.70h`) bao phủ dư toàn bộ biên này. |

- **Khoảng tin cậy `95%` ($E \pm 1.96\sigma$) chi tiết theo từng giai đoạn WBS Cấp 2:**
  - `1.1` (`27.32h`, $\sigma = 1.91\text{h}$): **`23.57h – 31.07h`**
  - `1.2` (`32.33h`, $\sigma = 2.10\text{h}$): **`28.21h – 36.45h`**
  - `1.3` (`26.84h`, $\sigma = 1.93\text{h}$): **`23.06h – 30.62h`**
  - `1.4` (`39.33h`, $\sigma = 2.57\text{h}$): **`34.30h – 44.36h`**
  - `1.5` (`31.49h`, $\sigma = 2.44\text{h}$): **`26.70h – 36.28h`**
  - `1.6` (`25.16h`, $\sigma = 1.77\text{h}$): **`21.70h – 28.62h`**
  - `1.7` (`34.50h`, $\sigma = 2.61\text{h}$): **`29.39h – 39.61h`**
- **Kiểm chứng xác suất hoàn thành tại ngưỡng có dự phòng ($T = 249.70\text{h}$):**
  $$Z = \frac{249.70 - 217.13}{5.86} = \mathbf{+5.56} \implies P(T \le 249.70\text{h}) > \mathbf{99.9\%}$$
  Điều này khẳng định mức `Contingency Reserve 15%` hoàn toàn đủ sức hấp thụ các biến động bất lợi từ những gói có độ bất định cao (`1.5.3`, `1.7.2`, `1.7.4`).

---

## 5. Ước lượng nguồn lực phi nhân lực và ngân sách (quy đổi VNĐ)

Toàn bộ chi phí được quy đổi thống nhất sang **VNĐ**. Các tài nguyên sử dụng miễn phí/học thuật đều nêu rõ giới hạn và phương án thay thế để đảm bảo đánh giá tính khả thi trung thực.

| Nhóm RBS | Hạng mục | Số lượng | Đơn vị | Đơn giá (VNĐ) | Thành tiền (VNĐ) | Rủi ro & Phương án dự phòng / thay thế |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Hạ tầng & thiết bị** | Laptop cá nhân của 4 thành viên (chạy cục bộ ứng dụng & mô hình dự báo đơn giản) | 4 | máy | 0 | **0** | Không cần GPU chuyên dụng; nếu máy cá nhân gặp sự cố thì đồng bộ qua GitHub sang máy thành viên khác hoặc dùng Google Colab / Kaggle miễn phí |
| **Phần mềm & công cụ** | VS Code, Git/GitHub, GitHub Projects (Public), Python (`pandas`, `numpy`, `statsmodels`, `matplotlib`), Node.js/SQLite/Web stack, draw.io | 1 | bộ | 0 | **0** | 100% mã nguồn mở / miễn phí; không dùng API trả phí; nếu công cụ trực tuyến giới hạn tài khoản thì chuyển sang công cụ cục bộ tương đương |
| **Dữ liệu & thực nghiệm** | Bộ dữ liệu khảo sát chi tiêu sinh viên ẩn danh & chuỗi thời gian chuẩn hóa (`50–150` chuỗi/bản ghi, `< 10 MB`) | 1 | bộ | 0 | **0** | Tuân thủ nguyên tắc ẩn danh & tự nguyện; nếu dữ liệu thu thập thực tế bị khuyết chu kỳ sẽ kết hợp dữ liệu chuỗi thời gian chuẩn hóa theo đặc trưng sinh viên |
| **Ngân sách trực tiếp & dự phòng** | Chi phí vận hành/in ấn hồ sơ tham chiếu & **Contingency Reserve (`15%`)** | 1 | gói | 0 | **0** *(tối đa `150.000 VNĐ` nếu in ấn)* | Toàn bộ chi phí phần mềm/dữ liệu bằng `0 VNĐ`; dự phòng nỗ lực `15%` (`32.57h`) kiểm soát rủi ro tiến độ và từ chối mở rộng ngoài phạm vi (`#32` đóng `not_planned`) |
| **Tổng ngân sách tiền mặt bắt buộc** | — | — | — | — | **0 VNĐ** | Đảm bảo khả thi 100% trong điều kiện thực hiện đề tài NCKH sinh viên |
