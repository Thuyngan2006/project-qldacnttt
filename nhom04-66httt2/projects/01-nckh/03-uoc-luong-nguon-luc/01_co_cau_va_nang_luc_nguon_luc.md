# Cơ Cấu Nhân Sự, Năng Lực Kỹ Năng Và Nguồn Lực Hạ Tầng/Dữ Liệu — [task03]

**Thông tin quản lý tài liệu:**

| Thuộc tính                      | Nội dung                                                                                                                                                                                           |
| :------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Học phần**                    | Quản lý dự án Công nghệ thông tin (QLDACNTT)                                                                                                                                                       |
| **Mã / Nhóm thực hiện**         | `nhom04-66httt2` (Lớp học phần: 66HTTT2)                                                                                                                                                           |
| **Tên đề tài NCKH**             | Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản                                                    |
| **Giảng viên hướng dẫn**        | TS. Đỗ Oanh Cường                                                                                                                                                                                  |
| **Kho lưu trữ & Nhánh**         | `Thuyngan2006/project-qldacnttt` — nhánh `nhom04-66httt2`                                                                                                                                          |
| **GitHub Project (Public)**     | https://github.com/users/Thuyngan2006/projects/2                                                                                                                                                   |
| **Phạm vi kế thừa (TH1 & TH2)** | 31 gói WBS Cấp 3 (`1.1.1` – `1.7.4`) trên 7 giai đoạn (`1.1` – `1.7`) thuộc `In-Scope`; ánh xạ 1–1 sang GitHub Issues với Milestones, Assignees, Labels, `Start Date`, `Target Date` và `Estimate` |

---

## 1. Bối cảnh và nguyên tắc tổ chức nguồn lực dự án

Đề tài nghiên cứu khoa học kết hợp phát triển ứng dụng quản lý chi tiêu, cảnh báo ngân sách và đánh giá các phương pháp dự báo chi tiêu đơn giản cho sinh viên được thực hiện bởi **04 thành viên** của nhóm `nhom04-66httt2`. Để đảm bảo khả thi về nhân lực, thời gian, kỹ thuật và dữ liệu xuyên suốt 7 giai đoạn (`1.1` – `1.7`), việc tổ chức nguồn lực tuân thủ các nguyên tắc sau:

1. **Bám sát phạm vi `In-Scope` và không mở rộng trái phép:** Toàn bộ việc phân bổ nguồn lực chỉ áp dụng cho **31 gói WBS Cấp 3** đã được xác nhận trong TH1 và ánh xạ 1–1 sang GitHub Issues (`#1`–`#31`) trong TH2. Không tạo Issue mới và không tính nguồn lực cho các hạng mục nằm ngoài phạm vi (`Out-of-Scope`, như Issue `#32` `[CR-01]` đã đóng ở trạng thái `not_planned`). Mọi phát sinh hoặc điều chỉnh đều đi qua quy trình kiểm soát thay đổi.
2. **Tách bạch vai trò chủ đạo (`R`) và hỗ trợ/rà soát (`C`):** Mỗi gói WBS Cấp 3 có đầu mối chịu trách nhiệm thực hiện chính (`Assignee` trên GitHub Issue) bám theo ma trận RACI của TH1 và cân bằng tải ở TH3, đồng thời bố trí cơ chế hỗ trợ chéo giữa các thành viên để tránh dồn việc và hạn chế điểm nghẽn kiến thức (`SPOF`).
3. **Tính năng lực khả dụng thực tế (`Available Hours`):** Không lấy toàn bộ quỹ thời gian rảnh lý thuyết mà áp dụng `Focus Factor` trong khoảng `0.70 – 0.80` (chọn `0.75` cho toàn nhóm) sau khi đã trừ lịch học trên lớp, lịch thi/kiểm tra và sinh hoạt cá nhân.
4. **Tôn trọng quan hệ phụ thuộc (`Depends on`) và phối hợp luồng song song:** Các gói nền tảng (`1.1.x`, `1.2.x`, `1.3.x`) tạo tiền đề cho luồng phát triển ứng dụng (`1.4.x`) và luồng xây dựng dữ liệu/thực nghiệm dự báo (`1.5.x`) triển khai song song có kiểm soát, trước khi bước vào đánh giá sai số/kiểm thử (`1.6.x`) và tổng hợp/nghiệm thu (`1.7.x`).
5. **Đồng bộ dữ liệu trên GitHub:** Mọi cập nhật về `Estimate`, `Start Date`, `Target Date`, `Assignee` và trạng thái trên GitHub Project phải khớp với tài liệu ước lượng/cân bằng tải và được thực hiện trực tiếp bằng tài khoản GitHub cá nhân của từng thành viên trên nhánh `nhom04-66httt2`.

---

## 2. Cơ cấu nhân sự và bảng RBS nhân lực (`Available Hours`)

Công thức tính năng lực khả dụng theo TH3:

$$\text{Available Hours} = \text{Số tuần thực hiện} \times \text{Giờ rảnh/tuần} \times \text{Focus Factor}$$

- **Giờ rảnh/tuần:** Là số giờ thực tế mỗi tuần thành viên có thể dành cho dự án **sau khi đã trừ lịch học chính khóa trên lớp, lịch thi giữa kỳ/cuối kỳ và sinh hoạt cá nhân**.
- **Focus Factor:** Chọn **`0.75`** (nằm trong chuẩn `0.70 – 0.80`) để phản ánh phần thời gian hao hụt do họp nhóm, trao đổi/rà soát chéo, chuyển ngữ cảnh và các biến động nhỏ trong tuần.
- **Số tuần thực hiện:** Áp dụng **`8` tuần** theo khung triển khai kế hoạch của nhóm (`2026-12-05` đến `2027-01-26`, khớp với 7 Milestones trên GitHub Projects).

| STT | Họ và tên        | Tài khoản GitHub | Vai trò chính | Giờ rảnh/tuần (đã trừ học/thi) | Focus Factor | Số tuần thực hiện | Available Hours |
| :-: | :--------------- | :--------------- | :-----------: | :----------------------------: | :----------: | :---------------: | :-------------: |
|  1  | Vi Thị Thúy Ngân | `Thuyngan2006`   |      PM       |               10               |     0.75     |         8         |    **60.00**    |
|  2  | Nguyễn Linh Chi  | `chinl272k6-art` |      BA       |               12               |     0.75     |         8         |    **72.00**    |
|  3  | Đỗ Hoàng Sơn     | `DoHoangSon2005` |   Dev / QA    |               12               |     0.75     |         8         |    **72.00**    |
|  4  | Trần Đức Trung   | `DuckTrun`       |   Dev / QA    |               12               |     0.75     |         8         |    **72.00**    |

- **Tổng `Available Hours` toàn nhóm:** $60.00 + 72.00 + 72.00 + 72.00 = \mathbf{276.00\text{ giờ}}$.
- **Ngưỡng sử dụng tối ưu khuyến nghị ($\le 85\%$ Available Hours):**
  - `Thuyngan2006` (PM): tối đa **`51.00` giờ** ở mức `85.00%`.
  - `chinl272k6-art` (BA): tối đa **`61.20` giờ** ở mức `85.00%`.
  - `DoHoangSon2005` (Dev / QA): tối đa **`61.20` giờ** ở mức `85.00%`.
  - `DuckTrun` (Dev / QA): tối đa **`61.20` giờ** ở mức `85.00%`.

---

## 3. Phân công trách nhiệm trọng tâm theo vai trò (sau cân bằng tải TH3)

| Thành viên (GitHub)                    | Vai trò chính | Phân công trọng tâm xuyên suốt 7 giai đoạn (`1.1` – `1.7`) *(8 – 8 – 8 – 7 gói sau cân bằng)* | Khả năng đáp ứng & mức độ phù hợp                                                                                                                                                             |
| :------------------------------------- | :-----------: | :--------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Vi Thị Thúy Ngân** (`Thuyngan2006`)  |    **PM**     | Điều phối tiến độ tổng thể, quản trị cấu hình GitHub Project (`Table`, `Board`, `Road Map`), kiểm soát Git/PR; phụ trách chính 8 gói: `1.1.1`, `1.1.2`, `1.2.5` (rà soát/phê duyệt SRS), `1.5.4` (chạy đối chứng kịch bản dự báo cùng Trung), `1.7.1` (chủ trì biên soạn báo cáo đánh giá dự báo), `1.7.2` (báo cáo tổng kết & hướng dẫn demo), `1.7.3` (hồ sơ nghiệm thu & slide), `1.7.4` (điều hành bảo vệ). | Phù hợp vai trò PM: nắm bức tranh tổng thể, giảm tải viết báo cáo/nghiệm thu cho khối Dev, trực tiếp kiểm chứng tính tái lập thực nghiệm (`1.5.4`) và điều hành nghiệm thu. |
| **Nguyễn Linh Chi** (`chinl272k6-art`) |    **BA**     | Phụ trách chính 8 gói: `1.1.3` (Tuyên bố phạm vi), `1.2.1` (khảo sát thu–chi & danh mục chuẩn), `1.2.2` (đặc tả chức năng), `1.2.3` (đặc tả phi chức năng), `1.3.4` (thiết kế UI/UX & màn hình dự báo), `1.5.1` (thu thập/chuẩn bị bộ dữ liệu chi tiêu sinh viên), `1.6.2` (thiết kế bộ Test Cases), `1.6.3` (trực tiếp thực thi kiểm thử chức năng & công thức theo Test Cases). | Phù hợp vai trò BA/QA chức năng: am hiểu luồng nghiệp vụ và bộ tiêu chí kiểm thử nên thực thi test (`1.6.3`) liền mạch sau bước thiết kế (`1.6.2`). |
| **Đỗ Hoàng Sơn** (`DoHoangSon2005`)    | **Dev / QA**  | Phụ trách chính 8 gói: `1.1.4` (WBS 3 cấp & Từ điển WBS), `1.3.1` (chốt tech stack), `1.3.2` (kiến trúc hệ thống & luồng dữ liệu dự báo — khớp `A/R` trong RACI), `1.3.3` (mô hình dữ liệu & ERD), `1.4.1` (khung ứng dụng & CSDL), `1.4.2` (quản lý giao dịch thu/chi & danh mục), `1.4.5` (thống kê trực quan & hiển thị dự báo), `1.6.4` (sửa lỗi & kiểm thử hồi quy hệ thống). | Phù hợp phát triển kiến trúc, CSDL và ứng dụng cốt lõi: nắm xuyên suốt kiến trúc từ `1.3.x` sang `1.4.x` giúp xử lý lỗi và kiểm thử hồi quy (`1.6.4`) nhanh và nhất quán. |
| **Trần Đức Trung** (`DuckTrun`)        | **Dev / QA**  | Phụ trách chính 7 gói: `1.1.5` (RACI & kiểm soát phạm vi), `1.2.4` (đặc tả bài toán dự báo & chỉ số sai số), `1.4.3` (thiết lập/theo dõi hạn mức ngân sách), `1.4.4` (cơ chế cảnh báo tiệm cận & vượt ngưỡng), `1.5.2` (tiền xử lý chuỗi thời gian & chia tập kiểm chứng), `1.5.3` (cài đặt các phương pháp dự báo đơn giản), `1.6.1` (tính MAE, RMSE, MAPE & đối chiếu độ chính xác). | Phù hợp mũi nhọn thuật toán dự báo & logic ngân sách/cảnh báo: tập trung sâu vào chuỗi thời gian, cài đặt mô hình và tính toán định lượng sai số mà không bị quá tải bởi viết báo cáo. |

---

## 4. Bảng Skill Matrix (thang 1–5), Skill Gap và SPOF

Thang đánh giá kỹ năng theo TH3:

- **`1`:** Chưa biết hoặc cần hướng dẫn nhiều.
- **`3`:** Làm được công việc cơ bản độc lập.
- **`5`:** Chuyên gia, có thể thực hiện tốt độc lập và hỗ trợ/rà soát cho người khác.

| Thành viên (GitHub) | Vai trò  | Python / Mô hình dự báo | Xử lý & làm sạch dữ liệu | Kiến trúc / CSDL / Ứng dụng | BA / Đặc tả & Tài liệu | QA / Kiểm thử & Đánh giá sai số |
| :------------------ | :------: | :---------------------: | :----------------------: | :-------------------------: | :--------------------: | :-----------------------------: |
| `Thuyngan2006`      |    PM    |            2            |            2             |              3              |           4            |                3                |
| `chinl272k6-art`    |    BA    |            2            |            4             |              3              |           5            |                4                |
| `DoHoangSon2005`    | Dev / QA |            3            |            3             |              4              |           3            |                4                |
| `DuckTrun`          | Dev / QA |            4            |            4             |              3              |           3            |                4                |

### 4.1. Phân tích Skill Gap và biện pháp khắc phục

1. **Khoảng trống kỹ năng xử lý chuỗi thời gian, cài đặt mô hình dự báo đơn giản & đánh giá sai số:**
   - _Các gói chịu tác động:_ `1.2.4`, `1.5.2`, `1.5.3`, `1.5.4`, `1.6.1`, `1.7.1`.
   - _Biện pháp khắc phục:_ Giao người thực hiện chính (`R`) phần thuật toán và tính sai số cho `DuckTrun` (mức `4` ở Python/mô hình dự báo, xử lý dữ liệu và QA); đưa thời gian đọc tài liệu/thử nghiệm thực tế vào khoảng ước lượng `M` và `P` của PERT; ghép cặp (`Pair Work`) giữa `DuckTrun` và `Thuyngan2006` ở gói `1.5.4` (chạy lại kịch bản tái lập) và `1.7.1` (viết báo cáo), đồng thời tổ chức rà soát chéo với `DoHoangSon2005` (mức `3` mô hình dự báo, mức `4` QA).
2. **Khoảng trống kỹ năng đồng bộ dữ liệu đầu vào, cảnh báo ngân sách và hiển thị biểu đồ dự báo:**
   - _Các gói chịu tác động:_ `1.2.1`, `1.3.2`, `1.3.4`, `1.4.3`, `1.4.4`, `1.4.5`, `1.5.1`.
   - _Biện pháp khắc phục:_ Chốt định dạng dữ liệu/danh mục và luồng kết nối từ sớm ở giai đoạn `1.2–1.3`; ghép cặp làm việc/kiểm tra nhanh giữa `DoHoangSon2005` và `DuckTrun` tại điểm giao giữa giao diện/CSDL/biểu đồ (`1.4.2`, `1.4.5`) với logic ngân sách/cảnh báo (`1.4.3`, `1.4.4`).
3. **Tổng thời gian đào tạo / làm quen bổ sung dự kiến:** Khoảng **`10 – 12` giờ** (đã lồng ghép vào `M` và `P` của các gói công việc liên quan trong bảng PERT, không tạo thêm Issue ngoài danh sách 31 gói WBS).

### 4.2. Phân tích SPOF (Single Point of Failure) và phương án dự phòng

1. **SPOF 1 — Luồng dữ liệu chuỗi thời gian, mô hình dự báo đơn giản & tính sai số (`DuckTrun`):**
   - _Rủi ro:_ Nếu `DuckTrun` gặp sự cố sức khỏe, bận lịch thi hoặc vướng thuật toán ở một giai đoạn, các gói `1.5.2`, `1.5.3`, `1.6.1` có thể bị chậm.
   - _Biện pháp giảm thiểu:_ Giữ cấu trúc mô hình dự báo đơn giản (SMA, WMA, SES, hồi quy tuyến tính đơn giản), dễ kiểm chứng; bàn giao kịch bản chạy tái lập (`1.5.4`) cho `Thuyngan2006` kiểm chứng chéo và bố trí `DoHoangSon2005` làm người dự phòng (`Backup`) kỹ thuật.
2. **SPOF 2 — Kiến trúc, CSDL, ứng dụng cốt lõi & sửa lỗi hồi quy (`DoHoangSon2005`):**
   - _Rủi ro:_ Nếu `1.3.2`, `1.3.3`, `1.4.1`, `1.4.2` hoặc `1.4.5` bị trễ, tiến độ tích hợp ứng dụng và kiểm thử (`1.6.3`, `1.6.4`) sẽ bị ảnh hưởng.
   - _Biện pháp giảm thiểu:_ Chốt sớm lược đồ CSDL (`1.3.3`) và thiết kế giao diện (`1.3.4`); chia nhỏ từng chức năng theo từng Issue nhỏ dễ kiểm thử; `DuckTrun` làm `Backup` phần backend/logic và `chinl272k6-art` đảm nhận thực thi kiểm thử (`1.6.3`) giúp giảm tải.
3. **SPOF 3 — Đặc tả nghiệp vụ/yêu cầu, bộ dữ liệu khảo sát & bộ Test Case (`chinl272k6-art`):**
   - _Rủi ro:_ Chậm hoàn thiện `1.2.1–1.2.3`, `1.5.1` hoặc `1.6.2` sẽ làm chậm các bước thiết kế giao diện, thực nghiệm dữ liệu và kiểm thử chức năng.
   - _Biện pháp giảm thiểu:_ Dùng bộ danh mục chi tiêu sinh viên chuẩn hóa sớm; chuyển gói rà soát/phê duyệt SRS (`1.2.5`) và hồ sơ nghiệm thu (`1.7.3`) sang `Thuyngan2006` (`PM`) để `chinl272k6-art` tập trung chuyên sâu vào BA, dữ liệu và kiểm thử chức năng.

---

## 5. Bảng hạ tầng, thiết bị, phần mềm, dữ liệu và ngân sách (RBS)

Tất cả giá trị tiền tệ được quy đổi thống nhất sang **VNĐ**. Mọi tài nguyên sử dụng miễn phí/học thuật đều nêu rõ thông số, giới hạn và phương án dự phòng để đảm bảo đánh giá tính khả thi trung thực.

| Nhóm RBS | Hạng mục cụ thể | Khả năng cung ứng & Thông số / Giới hạn | Chi phí ước tính (VNĐ) | Rủi ro & Phương án thay thế / dự phòng |
| :--- | :--- | :--- | :---: | :--- |
| **1. Nhân lực** | 4 thành viên `nhom04-66httt2` (`Thuyngan2006`, `chinl272k6-art`, `DoHoangSon2005`, `DuckTrun`) | Đủ 4/4 thành viên; `Focus Factor = 0.75`; tổng `Available Hours = 276.00h` (8 tuần) | `0` *(nhân công quy đổi tham chiếu: `11.441.500 VNĐ` tại `02_bang_uoc_luong_pert_wbs.md`)* | Rủi ro dồn tải hoặc kẹt lịch học/thi: điều chỉnh bằng `Resource Smoothing` (đã xử lý hết quá tải) và hỗ trợ chéo |
| **2. Hạ tầng & thiết bị** | 04 Laptop cá nhân của thành viên; Google Colab / Kaggle (dự phòng nếu cần) | Sẵn có 04 laptop (`CPU Intel Core i5/Ryzen 5 trở lên`, `RAM 8–16 GB`, `SSD 256–512 GB`); các phương pháp dự báo đơn giản chạy trực tiếp trên CPU, không cần GPU chuyên dụng (`VRAM >= 0 GB`; Colab free giới hạn ~4–12h/phiên) | `0` | Rủi ro lỗi/chậm máy cục bộ: đồng bộ thường xuyên mã nguồn/dữ liệu lên nhánh `nhom04-66httt2`; chuyển sang máy thành viên khác hoặc Google Colab miễn phí |
| **3. Phần mềm, API & dữ liệu** | VS Code, Git/GitHub, GitHub Projects (Public), Python (`pandas`, `numpy`, `scikit-learn`/`statsmodels`, `matplotlib`), Node.js/SQLite/Web stack miễn phí, draw.io; Bộ dữ liệu chi tiêu sinh viên | 100% công cụ mã nguồn mở / gói miễn phí; **không sử dụng API trả phí** (không dùng Open Banking hay LLM API trả phí); bộ dữ liệu dự kiến `~50–150` chuỗi/bản ghi khảo sát ẩn danh (có sự đồng ý người tham gia, dung lượng `< 10 MB`) hoặc dữ liệu mô phỏng có kiểm soát | `0` | Rủi ro thiếu mẫu thực tế hoặc dữ liệu bị khuyết ngày/nhiễu: áp dụng bộ quy tắc làm sạch dữ liệu (`1.5.2`) kết hợp dữ liệu mô phỏng theo đặc trưng chi tiêu sinh viên để bảo đảm đủ độ dài chuỗi |
| **4. Ngân sách & dự phòng** | Chi phí khảo sát/in ấn hồ sơ (nếu có) & **Contingency Reserve (`15%`)** | Chi phí tiền mặt dự kiến tối đa `150.000 VNĐ` (hỗ trợ in ấn hồ sơ nộp nếu cần); giữ **Contingency Reserve `15%` = `34.32 giờ` công** (tách dòng riêng trên `228.83h` tổng `E`) | `150.000` *(tiền mặt tối đa)* | Rủi ro phát sinh yêu cầu ngoài phạm vi (`Out-of-Scope`): từ chối qua quy trình Change Request (`#32` `[CR-01]` đóng `not_planned`), bảo toàn tiến độ & ngân sách |
