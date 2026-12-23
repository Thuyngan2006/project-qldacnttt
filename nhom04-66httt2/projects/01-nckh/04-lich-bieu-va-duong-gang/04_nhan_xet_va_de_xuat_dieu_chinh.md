# 04. NHẬN XÉT VÀ ĐỀ XUẤT ĐIỀU CHỈNH LỊCH BIỂU DỰ ÁN – TASK 04

## 1. Mục đích

Tài liệu này trình bày nhận xét về kết quả lập lịch biểu và xác định đường găng bằng phương pháp CPM (Critical Path Method) của dự án.

Thông qua kết quả tính toán tại File 02 và sơ đồ mạng công việc tại File 03, nhóm đánh giá mức độ đáp ứng thời hạn mục tiêu, xác định những vấn đề ảnh hưởng đến tiến độ và đề xuất các biện pháp điều chỉnh phù hợp.

## 2. Tổng hợp kết quả lập lịch biểu

Căn cứ vào danh sách 31 công việc, thời lượng và các quan hệ phụ thuộc đã xác định, nhóm thu được kết quả như sau:

| Chỉ tiêu | Kết quả |
|---|---|
| Tổng số công việc | 31 |
| Ngày bắt đầu dự án | 05/12/2026 |
| Thời hạn mục tiêu | 53 ngày |
| Ngày hoàn thành theo CPM | 04/02/2027 |
| Tổng thời lượng theo CPM | 62 ngày |
| Số ngày vượt mục tiêu | 9 ngày |
| Số công việc thuộc đường găng | 12 |

Đường găng của dự án:

**1.1.1 → 1.1.2 → 1.2.1 → 1.2.4 → 1.5.1 → 1.5.2 → 1.5.3 → 1.5.4 → 1.6.3 → 1.6.4 → 1.7.3 → 1.7.4**

Tổng thời lượng của đường găng là 62 ngày.

Kết quả cho thấy thời gian hoàn thành dự án theo lịch biểu hiện tại chưa đáp ứng thời hạn mục tiêu 53 ngày.

## 3. Nhận xét kết quả CPM

### 3.1. Về thời gian thực hiện

Thời lượng dự án được xác định theo CPM là 62 ngày, trong khi thời hạn mục tiêu là 53 ngày. Như vậy, tiến độ hiện tại vượt thời hạn mục tiêu 9 ngày.

Đây là dấu hiệu cho thấy nhóm cần xem xét lại cách phân bổ thời gian và nguồn lực, đặc biệt đối với các công việc thuộc đường găng.

### 3.2. Về đường găng

Đường găng gồm 12 công việc có tổng thời gian dự trữ (Total Float – TF) bằng 0.

Các công việc này có ảnh hưởng trực tiếp đến thời điểm hoàn thành dự án. Vì vậy, nhóm cần ưu tiên kiểm soát tiến độ, chất lượng và nguồn lực thực hiện.

Một số công việc ngoài đường găng có thời gian dự trữ lớn hơn 0. Nhóm có thể xem xét sử dụng khoảng thời gian dự trữ này để điều chỉnh lịch làm việc, tuy nhiên không được làm ảnh hưởng đến các mối quan hệ phụ thuộc.

### 3.3. Về quan hệ phụ thuộc

Sơ đồ mạng thể hiện cả quan hệ Finish-to-Start (FS) và Start-to-Start (SS), đồng thời có một số quan hệ kèm độ trễ hoặc độ dẫn.

Việc sử dụng các quan hệ này giúp mô tả sát hơn khả năng triển khai song song giữa các công việc thay vì giả định mọi công việc đều phải chờ công việc trước hoàn thành hoàn toàn.

Tuy nhiên, nhóm cần kiểm tra kỹ điều kiện thực tế trước khi áp dụng việc triển khai song song để tránh phát sinh công việc phải làm lại.

## 4. Nguyên nhân có nguy cơ gây chậm tiến độ

Qua kết quả phân tích, nhóm xác định một số nguyên nhân có thể ảnh hưởng đến tiến độ:

1. **Thời lượng công việc tương đối dài:** Một số công việc có thời lượng lớn, làm tăng tổng thời gian của các chuỗi công việc phụ thuộc.
2. **Quan hệ phụ thuộc giữa các công việc:** Một số công việc chỉ có thể bắt đầu khi công việc trước đáp ứng điều kiện cần thiết.
3. **Nguồn lực có giới hạn:** Các thành viên có thể phải đảm nhận nhiều nhiệm vụ, dẫn đến nguy cơ quá tải hoặc chậm bàn giao.
4. **Rủi ro trong quá trình phát triển và kiểm thử:** Lỗi phát sinh, yêu cầu chỉnh sửa hoặc kết quả kiểm thử chưa đạt có thể làm kéo dài thời gian thực hiện.
5. **Công việc thuộc đường găng thiếu thời gian dự trữ:** Các công việc có TF bằng 0 không có khoảng thời gian dự phòng theo lịch CPM hiện tại.

Các nguyên nhân trên là cơ sở để nhóm đề xuất biện pháp điều chỉnh và kiểm soát tiến độ.

## 5. Đề xuất điều chỉnh lịch biểu

Để giảm khoảng chênh lệch 9 ngày so với thời hạn mục tiêu, nhóm đề xuất các biện pháp sau:

### 5.1. Ưu tiên nguồn lực cho công việc đường găng

- Ưu tiên phân công thành viên có năng lực phù hợp cho các công việc thuộc đường găng.
- Theo dõi tiến độ của 12 công việc có TF bằng 0.
- Chủ động hỗ trợ thành viên khi phát sinh khó khăn trong quá trình thực hiện.
- Hạn chế tình trạng một thành viên phải xử lý quá nhiều nhiệm vụ quan trọng cùng thời điểm.

### 5.2. Tối ưu hóa các công việc có thể thực hiện song song

- Rà soát các quan hệ phụ thuộc dạng SS để xác định công việc có thể bắt đầu sớm hơn.
- Cho phép chuẩn bị tài liệu, môi trường phát triển hoặc dữ liệu kiểm thử trong thời gian các công việc liên quan đang được triển khai, nếu điều kiện kỹ thuật cho phép.
- Không tự ý thay đổi quan hệ phụ thuộc nếu công việc sau vẫn cần kết quả hoàn chỉnh của công việc trước.

### 5.3. Rút ngắn thời lượng có kiểm soát

Nhóm xem xét phương pháp Crashing (bổ sung hoặc tăng cường nguồn lực) đối với những công việc đường găng phù hợp.

Một số biện pháp có thể áp dụng:

- Phân chia công việc lớn thành các phần nhỏ để nhiều thành viên hỗ trợ.
- Chuẩn bị trước môi trường và tài liệu kỹ thuật.
- Tăng cường rà soát mã nguồn và kiểm thử sớm để hạn chế lỗi phát sinh ở giai đoạn cuối.
- Tận dụng công cụ và thư viện phù hợp để giảm thời gian triển khai.

Việc rút ngắn thời lượng chỉ được thực hiện khi có căn cứ về nguồn lực và khả năng kỹ thuật, không được làm giảm chất lượng sản phẩm.

### 5.4. Kiểm soát tiến độ định kỳ

- Cập nhật trạng thái công việc trên GitHub Projects.
- Theo dõi ngày bắt đầu, ngày kết thúc dự kiến và người phụ trách từng nhiệm vụ.
- Kiểm tra các công việc có nguy cơ chậm tiến độ.
- Đánh giá tác động của thay đổi đến đường găng.
- Cập nhật lại bảng CPM khi thời lượng hoặc quan hệ phụ thuộc thay đổi.

## 6. Kế hoạch kiểm soát tiến độ đề xuất

| Hoạt động kiểm soát | Nội dung thực hiện | Tần suất |
|---|---|---|
| Kiểm tra công việc đường găng | Theo dõi tiến độ các công việc TF = 0 | Hằng ngày |
| Cập nhật GitHub Projects | Cập nhật trạng thái và người phụ trách | Hằng ngày |
| Rà soát tiến độ nhóm | Đối chiếu tiến độ thực tế với kế hoạch | Hằng tuần |
| Kiểm tra rủi ro | Xác định công việc có nguy cơ chậm | Hằng tuần |
| Cập nhật CPM | Tính toán lại khi có thay đổi đáng kể | Khi cần thiết |

## 7. Đánh giá sau điều chỉnh

Sau khi áp dụng các biện pháp đề xuất, nhóm cần thực hiện tính toán lại lịch biểu để đánh giá hiệu quả.

Các tiêu chí đánh giá gồm:

- Thời lượng dự án sau điều chỉnh.
- Mức độ giảm chênh lệch so với thời hạn mục tiêu 53 ngày.
- Các công việc có thời gian dự trữ bằng 0.
- Sự thay đổi của đường găng.
- Khả năng đáp ứng nguồn lực của các thành viên.
- Chất lượng và mức độ hoàn thành các sản phẩm bàn giao.

**Lưu ý:** Hiện tại, 62 ngày là kết quả tính toán theo lịch biểu ban đầu. Các biện pháp trong tài liệu này là đề xuất, chưa được xem là phương án đã thực hiện hoặc đã chứng minh có thể rút ngắn dự án xuống còn 53 ngày. Muốn xác nhận thời hạn mới, nhóm phải cập nhật thời lượng hoặc quan hệ phụ thuộc có căn cứ và tính toán lại CPM.

## 8. Kết luận

Qua việc phân tích lịch biểu bằng phương pháp CPM, nhóm xác định thời lượng dự án là 62 ngày, vượt 9 ngày so với thời hạn mục tiêu 53 ngày.

Đường găng gồm 12 công việc có tổng thời gian dự trữ bằng 0. Đây là những công việc cần được ưu tiên theo dõi và kiểm soát.

Nhóm đề xuất tối ưu hóa việc phân bổ nguồn lực, tận dụng khả năng triển khai song song, rút ngắn thời lượng có kiểm soát và cập nhật tiến độ thường xuyên trên GitHub Projects.

Những nội dung này là cơ sở để nhóm tiếp tục hoàn thiện lịch biểu, kiểm soát rủi ro và nâng cao khả năng hoàn thành dự án đúng thời hạn.

---

**Tài liệu liên quan:**
- `01_danh_sach_cong_viec.md`
- `02_tinh_toan_cpm_va_duong_gang.md`
- `03_so_do_mang_cong_viec_cpm.md`
