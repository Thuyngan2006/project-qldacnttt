# 01. Đặc Tả Bài Toán Dự Báo Chi Tiêu Và Bộ Chỉ Số Đánh Giá

- **Học phần:** Quản lý dự án Công nghệ thông tin (QLDACNTT)
- **Tên đề tài NCKH:** Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản.
- **Mã công việc:** WBS-1.2.4
- **Sản phẩm:** SP-02 – Tài liệu đặc tả yêu cầu và thiết kế hệ thống
- **Phiên bản:** 1.0
- **Trạng thái:** Bản dự thảo chờ rà soát

## 1. Mục đích và phạm vi bài toán

### 1.1. Mục đích

Bài toán dự báo nhằm ước lượng tổng số tiền mà sinh viên có thể chi tiêu trong kỳ tiếp theo dựa trên lịch sử chi tiêu đã phát sinh.

Kết quả dự báo được sử dụng để:

- Hỗ trợ sinh viên chủ động lập kế hoạch tài chính.
- Cung cấp cơ sở tham khảo để kiểm soát ngân sách.
- Hỗ trợ phát hiện nguy cơ chi tiêu vượt ngân sách.
- So sánh và đánh giá độ chính xác của các phương pháp dự báo đơn giản.

### 1.2. Phạm vi

Nghiên cứu tập trung vào ba phương pháp dự báo chuỗi thời gian:

1. Simple Moving Average (SMA).
2. Weighted Moving Average (WMA).
3. Simple Exponential Smoothing (SES).

Các phương pháp được áp dụng trên cùng một chuỗi dữ liệu chi tiêu theo tháng và được đánh giá bằng MAE, RMSE và MAPE.

Nghiên cứu không mở rộng sang các mô hình học sâu hoặc thuật toán dự báo phức tạp ngoài phạm vi đã thống nhất.

## 2. Đặc tả đầu vào và đầu ra

### 2.1. Đầu vào

Dữ liệu đầu vào là lịch sử chi tiêu thực tế của sinh viên, được tổng hợp thành chuỗi thời gian theo tháng.

| Thuộc tính | Kiểu dữ liệu | Mô tả |
|---|---|---|
| user_id | String/Integer | Mã định danh người dùng |
| period | YYYY-MM | Tháng ghi nhận chi tiêu |
| total_expense | Decimal | Tổng chi tiêu thực tế trong tháng (VNĐ) |
| transaction_count | Integer | Số lượng giao dịch trong tháng |
| budget | Decimal | Ngân sách dự kiến của tháng (VNĐ), nếu có |

Trong đó, `period` và `total_expense` là hai trường dữ liệu tối thiểu bắt buộc cho bài toán dự báo.

Các thuộc tính còn lại hỗ trợ quản lý và phân tích dữ liệu.

### 2.2. Quy tắc tổng hợp dữ liệu

- Chỉ tính các khoản chi tiêu thực tế đã được ghi nhận hợp lệ.
- Tổng chi tiêu tháng bằng tổng số tiền của các giao dịch chi tiêu thuộc tháng đó.
- Không tính các khoản thu nhập vào tổng chi tiêu.
- Không đưa giao dịch bị hủy hoặc đã xóa vào dữ liệu dự báo.
- Các tháng không phát sinh giao dịch được biểu diễn bằng giá trị 0 nếu xác định được đó là tháng không có chi tiêu.
- Phải sắp xếp dữ liệu theo thứ tự thời gian tăng dần.
- Không sử dụng dữ liệu tương lai để tính giá trị dự báo tại thời điểm hiện tại.

### 2.3. Đầu ra

| Thuộc tính | Mô tả |
|---|---|
| forecast_period | Tháng được dự báo |
| forecast_value | Tổng chi tiêu dự kiến (VNĐ) |
| forecasting_method | Phương pháp dự báo được sử dụng |
| evaluation_metrics | Các chỉ số đánh giá sai số |
| actual_value | Tổng chi tiêu thực tế khi có dữ liệu đối chiếu |

Đầu ra chính là giá trị dự báo tổng chi tiêu của tháng tiếp theo.

Giá trị dự báo được làm tròn phù hợp với đơn vị tiền tệ VNĐ. Nếu kết quả tính toán âm, ứng dụng giới hạn giá trị hiển thị tối thiểu bằng 0.

## 3. Các phương pháp dự báo

Ký hiệu chung:

- `Y_t`: Chi tiêu thực tế tại tháng t.
- `F_(t+1)`: Giá trị dự báo cho tháng tiếp theo.
- `n`: Số kỳ được sử dụng trong tính toán.
- `t`: Chỉ số thời gian.

### 3.1. Simple Moving Average (SMA)

**Khái niệm:**

SMA là phương pháp trung bình động đơn giản, dự báo giá trị kỳ tiếp theo bằng trung bình cộng của một số kỳ gần nhất.

**Công thức:**

F_(t+1) = (Y_t + Y_(t-1) + ... + Y_(t-n+1)) / n

Trong đó:

- n: Số tháng gần nhất được lựa chọn.
- Y_(t-i): Chi tiêu thực tế của từng tháng trong khoảng dữ liệu được chọn.

**Ví dụ:**

Giả sử chi tiêu trong ba tháng gần nhất lần lượt là:

- Tháng 1: 2.000.000 VNĐ.
- Tháng 2: 2.500.000 VNĐ.
- Tháng 3: 2.400.000 VNĐ.

Dự báo tháng 4:

F_4 = (2.000.000 + 2.500.000 + 2.400.000) / 3

F_4 = 2.300.000 VNĐ

**Ưu điểm:**

- Công thức đơn giản, dễ triển khai.
- Dễ giải thích kết quả dự báo.
- Làm mượt những biến động ngẫu nhiên trong dữ liệu.

**Hạn chế:**

- Các tháng trong cửa sổ được gán trọng số bằng nhau.
- Phản ứng chậm khi xu hướng chi tiêu thay đổi đột ngột.
- Cần có đủ số kỳ dữ liệu theo cửa sổ đã chọn.

### 3.2. Weighted Moving Average (WMA)

**Khái niệm:**

WMA là phương pháp trung bình động có trọng số, trong đó các kỳ gần hiện tại được ưu tiên bằng cách gán trọng số lớn hơn.

**Công thức:**

F_(t+1) = (w_0*Y_t + w_1*Y_(t-1) + ... + w_(n-1)*Y_(t-n+1)) / (w_0 + w_1 + ... + w_(n-1))

Trong đó:

- w_i: Trọng số được gán cho từng kỳ.
- Trọng số không âm và tổng trọng số phải lớn hơn 0.
- Các kỳ gần hiện tại được ưu tiên trọng số lớn hơn.

**Ví dụ:**

Sử dụng ba tháng gần nhất với trọng số tương ứng:

- Tháng 1 (xa nhất): 1.
- Tháng 2: 2.
- Tháng 3 (gần hiện tại nhất): 3.

Dự báo tháng 4:

F_4 = (1*2.000.000 + 2*2.500.000 + 3*2.400.000) / (1+2+3)

F_4 = 2.366.667 VNĐ (làm tròn)

**Ưu điểm:**

- Ưu tiên dữ liệu gần hiện tại.
- Linh hoạt trong việc lựa chọn trọng số.
- Có khả năng phản ứng nhanh hơn SMA khi hành vi chi tiêu thay đổi.

**Hạn chế:**

- Việc lựa chọn trọng số ảnh hưởng đáng kể đến kết quả.
- Cần xác định bộ trọng số thống nhất trước khi thực nghiệm.
- Không tự động thích nghi với mọi thay đổi của chuỗi thời gian.

### 3.3. Simple Exponential Smoothing (SES)

**Khái niệm:**

SES là phương pháp làm trơn hàm mũ đơn giản, sử dụng giá trị dự báo trước đó và dữ liệu thực tế mới nhất để cập nhật dự báo.

**Công thức:**

F_(t+1) = alpha*Y_t + (1-alpha)*F_t

Trong đó:

- alpha: Hệ số làm trơn, 0 < alpha <= 1.
- Y_t: Giá trị thực tế tại kỳ hiện tại.
- F_t: Giá trị dự báo tại kỳ hiện tại.

**Ví dụ:**

Giả sử:

- Chi tiêu thực tế tháng 3: 2.400.000 VNĐ.
- Dự báo tháng 3: 2.200.000 VNĐ.
- Hệ số làm trơn: alpha = 0,3.

Dự báo tháng 4:

F_4 = 0,3*2.400.000 + 0,7*2.200.000

F_4 = 2.260.000 VNĐ

**Ưu điểm:**

- Cập nhật dự báo khi có dữ liệu mới.
- Không cần lưu toàn bộ lịch sử để tính toán mỗi lần cập nhật.
- Có thể điều chỉnh mức độ phản ứng thông qua hệ số alpha.

**Hạn chế:**

- Cần xác định giá trị khởi tạo và hệ số làm trơn.
- Không xử lý riêng xu hướng tăng giảm hoặc tính mùa vụ.
- Kết quả có thể bị ảnh hưởng bởi cách lựa chọn giá trị khởi tạo.

## 4. Bộ chỉ số đánh giá sai số

Để so sánh các phương pháp dự báo, nghiên cứu sử dụng ba chỉ số: MAE, RMSE và MAPE.

Ký hiệu:

- Y_t: Giá trị thực tế tại kỳ t.
- F_t: Giá trị dự báo tại kỳ t.
- m: Tổng số kỳ được đánh giá.

### 4.1. Mean Absolute Error (MAE)

**Khái niệm:**

MAE đo lường trung bình độ lớn sai lệch tuyệt đối giữa giá trị thực tế và giá trị dự báo.

**Công thức:**

MAE = (1/m) * SUM(|Y_t - F_t|)

**Ý nghĩa:**

- MAE càng nhỏ thì dự báo càng chính xác.
- Đơn vị của MAE giống đơn vị dữ liệu thực tế, ở đây là VNĐ.
- Không phân biệt sai lệch dự báo cao hơn hay thấp hơn thực tế.

### 4.2. Root Mean Squared Error (RMSE)

**Khái niệm:**

RMSE đo lường căn bậc hai của trung bình bình phương sai số dự báo.

**Công thức:**

RMSE = SQRT((1/m) * SUM((Y_t - F_t)^2))

**Ý nghĩa:**

- RMSE càng nhỏ thì dự báo càng chính xác.
- Đơn vị đo là VNĐ.
- Phạt các sai số lớn mạnh hơn MAE do phép bình phương.

### 4.3. Mean Absolute Percentage Error (MAPE)

**Khái niệm:**

MAPE đo lường sai số tuyệt đối trung bình dưới dạng tỷ lệ phần trăm so với giá trị thực tế.

**Công thức:**

MAPE = (100%/m) * SUM(|(Y_t - F_t)/Y_t|)

**Ý nghĩa:**

- MAPE càng nhỏ thì mức sai lệch tương đối càng thấp.
- Kết quả được biểu diễn bằng phần trăm.
- Giúp so sánh sai số tương đối giữa các chuỗi có quy mô chi tiêu khác nhau.

**Lưu ý xử lý dữ liệu bằng 0:**

MAPE không xác định khi giá trị thực tế Y_t = 0. Vì vậy:

- Không thực hiện phép chia cho 0.
- Chỉ tính MAPE trên các kỳ có giá trị thực tế lớn hơn 0.
- Báo cáo số kỳ hợp lệ được sử dụng tính MAPE.
- Ghi nhận số kỳ có chi tiêu thực tế bằng 0.
- Không tự ý thay giá trị 0 bằng một hằng số tùy ý.

MAE và RMSE vẫn được tính trên toàn bộ các kỳ đánh giá hợp lệ, kể cả kỳ có chi tiêu thực tế bằng 0.

## 5. Quy trình thực nghiệm và so sánh

### 5.1. Chuẩn bị dữ liệu

1. Thu thập lịch sử giao dịch chi tiêu.
2. Làm sạch dữ liệu và loại bỏ giao dịch không hợp lệ.
3. Tổng hợp dữ liệu theo tháng.
4. Sắp xếp chuỗi thời gian theo thứ tự tăng dần.
5. Kiểm tra dữ liệu thiếu và các tháng không phát sinh chi tiêu.

### 5.2. Phân chia dữ liệu

Sử dụng phương pháp phân chia theo thứ tự thời gian (Chronological Split).

- Tập dữ liệu huấn luyện: Các kỳ nằm trước thời điểm đánh giá.
- Tập dữ liệu kiểm tra: Các kỳ nằm sau tập huấn luyện.

Không xáo trộn ngẫu nhiên dữ liệu vì việc này có thể làm rò rỉ thông tin từ tương lai vào quá trình dự báo.

Trong quá trình đánh giá, áp dụng phương pháp dự báo cuốn chiếu (Rolling Forecast Origin): chỉ sử dụng dữ liệu đã có tại thời điểm dự báo để dự đoán kỳ tiếp theo.

### 5.3. Điều kiện so sánh

Để đảm bảo tính công bằng:

- Các phương pháp sử dụng cùng nguồn dữ liệu.
- Các phương pháp dự báo cùng một kỳ thời gian.
- Sử dụng cùng tập kỳ đánh giá.
- Thống nhất quy tắc xử lý dữ liệu thiếu và dữ liệu bằng 0.
- Công bố rõ cửa sổ SMA, trọng số WMA và hệ số SES.
- Tham số được lựa chọn trên tập huấn luyện hoặc tập xác thực, không điều chỉnh dựa trên kết quả tập kiểm tra.

### 5.4. Bảng tổng hợp kết quả

| Phương pháp | MAE (VNĐ) | RMSE (VNĐ) | MAPE (%) |
|---|---:|---:|---:|
| SMA | Chờ thực nghiệm | Chờ thực nghiệm | Chờ thực nghiệm |
| WMA | Chờ thực nghiệm | Chờ thực nghiệm | Chờ thực nghiệm |
| SES | Chờ thực nghiệm | Chờ thực nghiệm | Chờ thực nghiệm |

Phương pháp có giá trị MAE, RMSE và MAPE thấp hơn được xem là có kết quả dự báo tốt hơn đối với chỉ số tương ứng.

Không kết luận phương pháp tốt nhất trước khi thực hiện thực nghiệm trên dữ liệu thực tế.

## 6. Tiêu chí nghiệm thu

| Mã | Tiêu chí | Kết quả cần đạt |
|---|---|---|
| AC-01 | Xác định đầu vào | Có cấu trúc dữ liệu chuỗi thời gian rõ ràng |
| AC-02 | Xác định đầu ra | Xác định được giá trị dự báo chi tiêu kỳ tiếp theo |
| AC-03 | Phương pháp SMA | Có công thức và giải thích biến số |
| AC-04 | Phương pháp WMA | Có công thức và giải thích biến số |
| AC-05 | Phương pháp SES | Có công thức và giải thích biến số |
| AC-06 | Chỉ số MAE | Có công thức và cách diễn giải |
| AC-07 | Chỉ số RMSE | Có công thức và cách diễn giải |
| AC-08 | Chỉ số MAPE | Có công thức và quy tắc xử lý giá trị thực tế bằng 0 |
| AC-09 | Quy trình đánh giá | Có nguyên tắc phân chia dữ liệu và so sánh công bằng |

## 7. Kết luận

Tài liệu đã xác định phạm vi bài toán dự báo chi tiêu theo tháng, cấu trúc dữ liệu đầu vào, đầu ra và ba phương pháp dự báo đơn giản gồm SMA, WMA và SES.

Ba chỉ số MAE, RMSE và MAPE được lựa chọn làm cơ sở đánh giá độ chính xác của các phương pháp.

Đây là cơ sở để nhóm triển khai thực nghiệm, so sánh kết quả và xác định phương pháp phù hợp với bài toán dự báo chi tiêu của sinh viên.

Các tham số cụ thể và kết quả thực nghiệm sẽ được thống nhất, kiểm chứng trong giai đoạn triển khai nghiên cứu tiếp theo.
