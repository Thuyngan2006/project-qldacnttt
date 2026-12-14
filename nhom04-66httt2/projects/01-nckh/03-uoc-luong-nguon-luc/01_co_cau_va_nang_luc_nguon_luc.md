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

1. **Bám sát phạm vi `In-Scope` và không mở rộng trái phép:** Toàn bộ việc phân bổ nguồn lực chỉ áp dụng cho 31 gói WBS Cấp 3 đã được xác nhận trong TH1 và ánh xạ 1–1 sang GitHub Issues trong TH2. Không tạo Issue mới và không tính nguồn lực cho các hạng mục nằm ngoài phạm vi (`Out-of-Scope`, ví dụ các yêu cầu từ chối như Issue `#32` đóng ở trạng thái `not_planned`). Mọi phát sinh hoặc điều chỉnh đều đi qua quy trình kiểm soát thay đổi.
2. **Tách bạch vai trò chủ đạo (`R`) và hỗ trợ/rà soát (`C`):** Mỗi gói WBS Cấp 3 có đầu mối chịu trách nhiệm thực hiện chính (`Assignee` trên GitHub Issue) bám theo ma trận RACI của TH1, đồng thời bố trí cơ chế hỗ trợ chéo giữa các thành viên để tránh dồn việc và hạn chế điểm nghẽn kiến thức.
3. **Tính năng lực khả dụng thực tế (`Available Hours`):** Không lấy toàn bộ quỹ thời gian rảnh lý thuyết mà áp dụng `Focus Factor` trong khoảng `0.70 – 0.80` (chọn `0.75` cho toàn nhóm) sau khi đã trừ lịch học trên lớp, lịch thi/kiểm tra và sinh hoạt cá nhân.
4. **Tôn trọng quan hệ phụ thuộc (`Depends on`) và phối hợp luồng song song:** Các gói nền tảng (`1.1.x`, `1.2.x`, `1.3.x`) tạo tiền đề cho luồng phát triển ứng dụng (`1.4.x`) và luồng xây dựng dữ liệu/thực nghiệm dự báo (`1.5.x`) triển khai song song có kiểm soát, trước khi bước vào đánh giá sai số/kiểm thử (`1.6.x`) và tổng hợp/nghiệm thu (`1.7.x`).
5. **Đồng bộ dữ liệu trên GitHub:** Mọi cập nhật về `Estimate`, `Start Date`, `Target Date`, `Assignee` và trạng thái trên GitHub Project phải khớp với tài liệu ước lượng/cân bằng tải và được thực hiện trực tiếp bằng tài khoản GitHub cá nhân của từng thành viên trên nhánh `nhom04-66httt2`.

---

## 2. Cơ cấu nhân sự và bảng RBS nhân lực (`Available Hours`)

Công thức tính năng lực khả dụng theo TH3:

$$\text{Available Hours} = \text{Số tuần thực hiện} \times \text{Giờ rảnh/tuần} \times \text{Focus Factor}$$

- **Giờ rảnh/tuần:** Là số giờ thực tế mỗi tuần thành viên có thể dành cho dự án **sau khi đã trừ lịch học trên lớp, lịch thi/kiểm tra và sinh hoạt cá nhân**.
- **Focus Factor:** Chọn **`0.75`** (nằm trong chuẩn `0.70 – 0.80`) để phản ánh phần thời gian hao hụt do họp nhóm, trao đổi/rà soát chéo, chuyển ngữ cảnh và các biến động nhỏ trong tuần.
- **Số tuần thực hiện:** Áp dụng **`8` tuần** theo khung triển khai kế hoạch của nhóm (có thể điều chỉnh theo mốc thời gian thực tế trên GitHub Project nếu cần).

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

## 3. Phân công trách nhiệm trọng tâm theo vai trò (khớp TH1 & TH2)

| Thành viên (GitHub)                    | Vai trò chính | Phân công trọng tâm xuyên suốt 7 giai đoạn (`1.1` – `1.7`)                                                                                                                                                                                                                                                                                                                                                                                                                                              | Khả năng đáp ứng & mức độ phù hợp                                                                                                                                                             |
| :------------------------------------- | :-----------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Vi Thị Thúy Ngân** (`Thuyngan2006`)  |    **PM**     | Điều phối tiến độ tổng thể, quản trị cấu hình/theo dõi GitHub Project (`Table`, `Board`, `Road Map`), kiểm soát quy trình Git & Pull Request, rà soát phê duyệt yêu cầu (`1.2.5`), khởi tạo phạm vi & kế hoạch (`1.1.1`, `1.1.2`), biên soạn báo cáo tổng kết NCKH & tài liệu hướng dẫn (`1.7.2`), điều hành kịch bản bảo vệ & nghiệm thu (`1.7.4`).                                                                                                                                                    | Phù hợp vai trò PM: nắm bức tranh tổng thể, điều phối đầu mối giữa các thành viên, kiểm soát tiến độ Milestone/Issue và trình bày báo cáo/nghiệm thu rõ ràng.                                 |
| **Nguyễn Linh Chi** (`chinl272k6-art`) |    **BA**     | Khảo sát hành vi thu – chi sinh viên & xây dựng danh mục mặc định (`1.2.1`), đặc tả yêu cầu chức năng (`1.2.2`) và phi chức năng (`1.2.3`), thiết kế giao diện UI/UX ứng dụng & màn hình dự báo (`1.3.4`), chuẩn bị bộ dữ liệu chi tiêu sinh viên (`1.5.1`), thiết kế bộ test case chức năng/cảnh báo/tình huống biên (`1.6.2`), tổng hợp hồ sơ kiểm thử/nghiệm thu & slide (`1.7.3`) cùng gói `1.1.3`.                                                                                                 | Phù hợp vai trò BA: phân tích luồng nghiệp vụ quản lý chi tiêu/ngân sách, chuẩn hóa yêu cầu và dữ liệu đầu vào, thiết kế giao diện dễ dùng và xây dựng kịch bản kiểm thử chặt chẽ.            |
| **Đỗ Hoàng Sơn** (`DoHoangSon2005`)    | **Dev / QA**  | Lựa chọn công nghệ & môi trường triển khai (`1.3.1`), thiết kế mô hình & lược đồ cơ sở dữ liệu (`1.3.3`), khởi tạo khung ứng dụng/CSDL/phiên dùng (`1.4.1`), phát triển quản lý giao dịch thu/chi & danh mục (`1.4.2`), phát triển thống kê trực quan & hiển thị kết quả dự báo (`1.4.5`), vận hành kịch bản thực nghiệm tái lập (`1.5.4`), thực thi kiểm thử ứng dụng (`1.6.3`) cùng gói `1.1.4`.                                                                                                      | Phù hợp phát triển ứng dụng & kiểm thử hệ thống: triển khai các chức năng quản lý chi tiêu, hiển thị biểu đồ thống kê/dự báo, đảm bảo tính ổn định dữ liệu và chạy kiểm thử ứng dụng.         |
| **Trần Đức Trung** (`DuckTrun`)        | **Dev / QA**  | Thiết kế kiến trúc hệ thống & luồng kết nối dữ liệu dự báo (`1.3.2`), phát triển thiết lập hạn mức ngân sách theo chu kỳ (`1.4.3`), phát triển cơ chế cảnh báo tiệm cận & vượt ngân sách (`1.4.4`), tiền xử lý chuỗi thời gian & chia tập kiểm chứng (`1.5.2`), cài đặt các phương pháp dự báo chi tiêu đơn giản (`1.5.3`), tính chỉ số sai số & so sánh độ chính xác (`1.6.1`), sửa lỗi & kiểm thử hồi quy (`1.6.4`), biên soạn báo cáo đánh giá phương pháp dự báo (`1.7.1`) cùng `1.1.5` và `1.2.4`. | Phù hợp luồng dự báo, cảnh báo ngân sách & kiểm thử hồi quy: xử lý chuỗi thời gian, cài đặt và đối chiếu các phương pháp dự báo đơn giản, tính độ đo sai số và rà soát hồi quy sau chỉnh sửa. |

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
   - _Các gói chịu tác động:_ `1.2.4`, `1.5.2`, `1.5.3`, `1.6.1`, `1.7.1`.
   - _Biện pháp khắc phục:_ Giao người thực hiện chính (`R`) là `DuckTrun` (mức `4` ở Python/mô hình dự báo, xử lý dữ liệu và QA); đưa thời gian đọc tài liệu/thử nghiệm thực tế vào khoảng ước lượng `M` và `P` của PERT; tổ chức rà soát chéo (`Peer Review`) với `DoHoangSon2005` (mức `3` mô hình dự báo, mức `4` QA) và `chinl272k6-art` (mức `4` xử lý dữ liệu) để kiểm tra tính đúng đắn của chuỗi thời gian và công thức sai số.
2. **Khoảng trống kỹ năng đồng bộ dữ liệu đầu vào, cảnh báo ngân sách và hiển thị biểu đồ dự báo:**
   - _Các gói chịu tác động:_ `1.2.1`, `1.3.2`, `1.3.4`, `1.4.3`, `1.4.4`, `1.4.5`, `1.5.1`.
   - _Biện pháp khắc phục:_ Chốt định dạng dữ liệu/danh mục và luồng kết nối từ sớm ở giai đoạn `1.2–1.3`; ghép cặp làm việc/kiểm tra nhanh giữa `DoHoangSon2005` và `DuckTrun` ở điểm giao giữa giao diện/CSDL/biểu đồ và kết quả dự báo/cảnh báo ngân sách.
3. **Tổng thời gian đào tạo / làm quen bổ sung dự kiến:** Khoảng **`10 – 12` giờ** (đã lồng ghép vào `M` và `P` của các gói công việc liên quan trong bảng PERT, không tạo thêm Issue ngoài danh sách 31 gói WBS).

### 4.2. Phân tích SPOF (Single Point of Failure) và phương án dự phòng

1. **SPOF 1 — Luồng dữ liệu chuỗi thời gian, mô hình dự báo đơn giản & tính sai số (`DuckTrun`):**
   - _Rủi ro:_ Nếu `DuckTrun` gặp sự cố sức khỏe, bận lịch thi hoặc vướng thuật toán ở một giai đoạn, các gói `1.5.2`, `1.5.3`, `1.6.1`, `1.7.1` có thể bị chậm.
   - _Biện pháp giảm thiểu:_ Giữ cấu trúc mô hình dự báo đơn giản, rõ ràng, dễ kiểm chứng; ghi chú thuật toán và định dạng dữ liệu chuẩn; `DoHoangSon2005` đóng vai trò người hỗ trợ/backup kỹ thuật (`C`) để chạy thử nghiệm và rà soát kết quả khi cần.
2. **SPOF 2 — Xây dựng ứng dụng cốt lõi, CSDL & trực quan hóa báo cáo/dự báo (`DoHoangSon2005`):**
   - _Rủi ro:_ Nếu `1.4.1`, `1.4.2` hoặc `1.4.5` bị trễ, tiến độ tích hợp ứng dụng và chuẩn bị demo nghiệm thu (`1.6.3`, `1.7.4`) sẽ bị ảnh hưởng.
   - _Biện pháp giảm thiểu:_ Chốt sớm lược đồ CSDL (`1.3.3`) và thiết kế giao diện (`1.3.4`); chia nhỏ từng chức năng theo từng Issue nhỏ dễ kiểm thử; `DuckTrun` và `chinl272k6-art` hỗ trợ kiểm thử từng phần sớm.
3. **SPOF 3 — Đặc tả nghiệp vụ/yêu cầu, bộ dữ liệu khảo sát & bộ test case (`chinl272k6-art`):**
   - _Rủi ro:_ Chậm hoàn thiện `1.2.1–1.2.3`, `1.5.1` hoặc `1.6.2` sẽ làm chậm các bước thiết kế giao diện, thực nghiệm dữ liệu và kiểm thử chức năng.
   - _Biện pháp giảm thiểu:_ Dùng bộ khung đặc tả và bộ danh mục chi tiêu sinh viên chuẩn hóa sớm; `Thuyngan2006` phối hợp rà soát tiến độ và tiêu chí nghiệm thu ở từng Milestone.

---

## 5. Bảng hạ tầng, thiết bị, phần mềm, dữ liệu và ngân sách (RBS)

Tất cả giá trị tiền tệ được quy đổi thống nhất sang **VNĐ**. Mọi tài nguyên sử dụng miễn phí/học thuật đều nêu rõ giới hạn và phương án dự phòng để đảm bảo đánh giá tính khả thi trung thực.

| Nhóm RBS                    | Hạng mục cụ thể                                                                                                | Khả năng cung ứng & Thông số / Giới hạn                                                                                         |  Chi phí ước tính (VNĐ)   | Rủi ro & Phương án thay thế / dự phòng                                                                                                    |
| :-------------------------- | :------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------ | :-----------------------: | :---------------------------------------------------------------------------------------------------------------------------------------- |
| **Nhân lực**                | 4 thành viên `nhom04-66httt2` (`Thuyngan2006`, `chinl272k6-art`, `DoHoangSon2005`, `DuckTrun`)                 | Đủ 4/4 thành viên; `Focus Factor = 0.75`; tổng `Available Hours = 276.00h` (8 tuần)                                             | 0 _(đồ án/NCKH học phần)_ | Rủi ro dồn tải hoặc kẹt lịch học/thi: điều chỉnh bằng `Resource Smoothing` / `Resource Leveling` và hỗ trợ chéo                           |
| **Hạ tầng & thiết bị**      | Laptop cá nhân của 4 thành viên (môi trường phát triển, xử lý dữ liệu & soạn thảo tài liệu)                    | Sẵn có 4 máy cá nhân; không yêu cầu GPU/máy chủ đắt tiền cho mô hình dự báo đơn giản                                            |             0             | Rủi ro lỗi/chậm máy cục bộ: đồng bộ thường xuyên lên GitHub; chuyển sang máy thành viên khác hoặc môi trường miễn phí (Colab/Kaggle)      |
| **Phần mềm, API & dữ liệu** | VS Code, Git/GitHub, GitHub Projects, thư viện phân tích/biểu đồ, dữ liệu chi tiêu sinh viên & chuỗi thời gian | Miễn phí/mã nguồn mở; không phụ thuộc API trả phí ngoài phạm vi `In-Scope`; dataset kiểm soát quyền sử dụng & tính khuyết thiếu |             0             | Rủi ro giới hạn quota miễn phí hoặc dữ liệu thực tế thiếu chu kỳ/nhiễu: dùng bộ dữ liệu chuỗi thời gian chuẩn hóa thay thế & làm sạch kỹ  |
| **Ngân sách & dự phòng**    | Chi phí vận hành/thử nghiệm trực tiếp & **Contingency Reserve (`15%`)**                                        | Không phát sinh chi phí tiền mặt bắt buộc trong phạm vi đề tài sinh viên; giữ dự phòng nỗ lực `15%` trên tổng `E`               | 0 _(dự phòng nỗ lực 15%)_ | Rủi ro phát sinh yêu cầu ngoài phạm vi (`Out-of-Scope`): từ chối hoặc đưa vào Change Request (`#32` đóng `not_planned`), giữ chặt phạm vi |
