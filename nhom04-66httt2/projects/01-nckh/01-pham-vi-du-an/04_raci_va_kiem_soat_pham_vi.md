## 4. MA TRẬN PHÂN CÔNG TRÁCH NHIỆM (RACI)

### 4.1. Quy ước

- **R (Responsible):** Người trực tiếp thực hiện công việc.
- **A (Accountable):** Người chịu trách nhiệm cuối cùng về kết quả công việc.
- **C (Consulted):** Người được tham vấn trong quá trình thực hiện.
- **I (Informed):** Người được thông báo về tiến độ hoặc kết quả.

Nguyên tắc áp dụng:
1. Mỗi gói công việc WBS phải có ít nhất một người R.
2. Mỗi gói công việc chỉ có duy nhất một người A.
3. Một thành viên có thể đồng thời đảm nhận vai trò A và R (A/R).
4. Việc phân công phải phù hợp với chuyên môn, vai trò và năng lực của từng thành viên.
5. Các thành viên có trách nhiệm phối hợp và bàn giao đầu ra theo mô tả trong Từ điển WBS.

### 4.2. Ma trận RACI chi tiết theo WBS

| Mã WBS | Gói công việc | Vi Thị Thúy Ngân (PM) | Nguyễn Linh Chi (BA) | Đỗ Hoàng Sơn (Dev/QA) | Trần Đức Trung (Dev/QA) |
|:---:|---|:---:|:---:|:---:|:---:|
| 1.1.1 | Thống nhất đề tài, cập nhật danh sách nhóm và chuẩn hóa kho Git | A | C | R | R |
| 1.1.2 | Xác định tổng quan dự án, mục tiêu SMART và các bên liên quan | A/R | C | C | C |
| 1.1.3 | Xây dựng Tuyên bố phạm vi dự án và chốt tham số kỹ thuật | C | A/R | C | R |
| 1.1.4 | Xây dựng WBS 3 cấp và Từ điển WBS | C | C | A/R | C |
| 1.1.5 | Lập ma trận RACI và quy trình kiểm soát thay đổi phạm vi | A | C | C | R |
| 1.2.1 | Khảo sát đặc điểm thu – chi sinh viên và chuẩn hóa danh mục | C | A/R | C | R |
| 1.2.2 | Đặc tả yêu cầu chức năng quản lý thu/chi, ngân sách, cảnh báo và báo cáo | C | A/R | R | C |
| 1.2.3 | Đặc tả yêu cầu phi chức năng và ràng buộc công nghệ/bảo mật | A | R | R | C |
| 1.2.4 | Xác định yêu cầu bài toán dự báo, dữ liệu đầu vào và chỉ số sai số | C | A/R | R | C |
| 1.2.5 | Rà soát và phê duyệt nội bộ tài liệu đặc tả yêu cầu | A | R | C | C |
| 1.3.1 | Lựa chọn nền tảng, công nghệ phát triển và công cụ thực nghiệm | A | C | R | R |
| 1.3.2 | Thiết kế kiến trúc hệ thống và luồng dữ liệu với mô-đun dự báo | C | C | A/R | R |
| 1.3.3 | Thiết kế mô hình dữ liệu và lược đồ cơ sở dữ liệu | I | C | A/R | R |
| 1.3.4 | Thiết kế giao diện người dùng UI/UX và màn hình dự báo | C | A | R | R |
| 1.4.1 | Khởi tạo khung ứng dụng, CSDL và quản lý tài khoản/phiên | I | C | A/R | R |
| 1.4.2 | Phát triển chức năng quản lý giao dịch thu/chi và danh mục | I | C | A | R |
| 1.4.3 | Phát triển chức năng thiết lập và theo dõi ngân sách | C | C | A | R |
| 1.4.4 | Phát triển chức năng cảnh báo tiệm cận và vượt ngân sách | C | C | A | R |
| 1.4.5 | Phát triển thống kê, báo cáo trực quan và hiển thị dự báo | I | C | A | R |
| 1.5.1 | Chuẩn bị bộ dữ liệu chi tiêu sinh viên phục vụ thử nghiệm | C | A | R | R |
| 1.5.2 | Tiền xử lý dữ liệu, chuẩn hóa chuỗi thời gian và chia tập kiểm chứng | I | A | R | R |
| 1.5.3 | Cài đặt các phương pháp dự báo chi tiêu đơn giản | I | C | A | R |
| 1.5.4 | Vận hành thực nghiệm và xuất kết quả dự báo | I | C | A | R |
| 1.6.1 | Tính toán chỉ số sai số và so sánh độ chính xác dự báo | C | A | R | R |
| 1.6.2 | Thiết kế bộ kịch bản kiểm thử chức năng và tình huống biên | I | C | R | A |
| 1.6.3 | Thực thi kiểm thử ứng dụng và kiểm chứng công thức | I | C | R | A |
| 1.6.4 | Khắc phục lỗi và kiểm thử hồi quy | I | C | R | A |
| 1.7.1 | Biên soạn báo cáo đánh giá độ chính xác dự báo | C | A/R | C | R |
| 1.7.2 | Biên soạn báo cáo tổng kết NCKH và hướng dẫn vận hành | A | R | C | R |
| 1.7.3 | Hoàn thiện hồ sơ kiểm thử, nghiệm thu nội bộ và slide | A | C | R | R |
| 1.7.4 | Trình bày demo, bảo vệ và nghiệm thu dự án | A/R | R | R | R |

### 4.3. Kiểm tra tính hợp lệ của ma trận

Ma trận được xây dựng theo các tiêu chí:

- Bao phủ đầy đủ 29 gói công việc cấp 3 của WBS.
- Mỗi hàng có ít nhất một người trực tiếp thực hiện (R).
- Mỗi hàng có đúng một người chịu trách nhiệm cuối cùng (A).
- Các thành viên đều có trách nhiệm tham gia vào quá trình triển khai và phối hợp.
- Không sử dụng vai trò RACI để thay thế việc mô tả đầu ra và tiêu chí nghiệm thu trong Từ điển WBS.

Nhóm trưởng có trách nhiệm điều phối chung và giám sát kết quả. Các thành viên phụ trách chuyên môn chịu trách nhiệm thực hiện và bàn giao đầu ra theo nhiệm vụ được phân công.

### 4.4. Cơ chế điều chỉnh phân công

Khi có thay đổi về nhân lực, năng lực thành viên hoặc tiến độ, nhóm trưởng chủ trì xem xét điều chỉnh ma trận. Việc điều chỉnh phải được thông báo cho các thành viên liên quan và cập nhật trong phiên bản tài liệu mới.

---

## 5. ĐƯỜNG CƠ SỞ PHẠM VI VÀ GIỚI HẠN KIỂM SOÁT

### 5.1. Nội dung phạm vi cần theo dõi

Nhóm tập trung kiểm soát ba nội dung trọng tâm:

1. Xây dựng ứng dụng phục vụ quản lý chi tiêu của sinh viên.
2. Xây dựng chức năng cảnh báo khi chi tiêu tiệm cận hoặc vượt ngân sách theo yêu cầu đã thống nhất.
3. Thực hiện đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản theo dữ liệu và phương pháp nghiên cứu đã xác định.

Các chức năng cụ thể, dữ liệu, phương pháp dự báo và tiêu chí nghiệm thu phải tuân thủ Tuyên bố phạm vi dự án.

### 5.2. Những nội dung ngoài phạm vi

Các yêu cầu sau không được mặc nhiên đưa vào dự án:

- Tích hợp trực tiếp với tài khoản ngân hàng hoặc ví điện tử.
- Tự động thực hiện giao dịch, chuyển tiền hoặc thanh toán.
- Phát triển hệ thống kế toán hoặc tài chính toàn diện.
- Bổ sung mô hình Deep Learning hoặc thuật toán phức tạp ngoài mục tiêu nghiên cứu.
- Phát triển OCR hoặc các chức năng không nằm trong phạm vi đã thống nhất.
- Triển khai thương mại hoặc vận hành quy mô lớn.

Mọi yêu cầu bổ sung phải trải qua quy trình Change Request trước khi được thực hiện.

### 5.3. Đường cơ sở phạm vi

Đường cơ sở phạm vi bao gồm:

- Tuyên bố phạm vi dự án: `02_tuyen_bo_pham_vi.md`.
- Cấu trúc phân rã công việc: `03_wbs_phan_ra_cong_viec.md`.
- Ma trận trách nhiệm: `04_raci_va_kiem_soat_pham_vi.md`.
- Các quyết định thay đổi phạm vi đã được phê duyệt.

Các tài liệu phải được cập nhật đồng bộ khi có thay đổi được chấp thuận.

---

## 6. QUY TRÌNH KIỂM SOÁT THAY ĐỔI PHẠM VI

Mọi yêu cầu bổ sung, loại bỏ hoặc điều chỉnh chức năng, yêu cầu, đầu ra, tiêu chí nghiệm thu hay công việc đã thống nhất đều phải được xem xét theo quy trình sau.

### 6.1. Bước 1 – Tiếp nhận yêu cầu thay đổi

Thành viên có nhu cầu thay đổi gửi đề xuất cho người phụ trách kiểm soát phạm vi (Trần Đức Trung).

Yêu cầu phải có nội dung mô tả sơ bộ và lý do đề xuất. Người phụ trách ghi nhận yêu cầu vào Nhật ký Change Request và cấp mã CR tương ứng.

Không tự ý triển khai nội dung thay đổi trong giai đoạn này.

### 6.2. Bước 2 – Ghi nhận và phân loại

Người phụ trách kiểm soát phạm vi phối hợp với BA để làm rõ:

- Nội dung hiện tại.
- Nội dung đề xuất thay đổi.
- Lý do và lợi ích mong đợi.
- Mức độ cần thiết.
- Các tài liệu và gói công việc WBS có liên quan.

Yêu cầu được phân loại theo mức độ ảnh hưởng: nhỏ, trung bình hoặc lớn.

### 6.3. Bước 3 – Phân tích tác động

Các thành viên phối hợp đánh giá tối thiểu sáu khía cạnh:

| Khía cạnh | Nội dung đánh giá | Người phối hợp |
|---|---|---|
| Phạm vi | Ảnh hưởng đến mục tiêu, chức năng và sản phẩm bàn giao | Nguyễn Linh Chi |
| Tiến độ | Ảnh hưởng đến thời hạn và các mốc bàn giao | Vi Thị Thúy Ngân |
| Nguồn lực | Nhân lực, năng lực kỹ thuật, công cụ và thời gian bổ sung | Vi Thị Thúy Ngân |
| WBS | Các gói công việc cần thêm, sửa hoặc loại bỏ | Đỗ Hoàng Sơn |
| Chất lượng | Ảnh hưởng đến tiêu chí nghiệm thu và kiểm thử | Trần Đức Trung |
| Nghiên cứu | Ảnh hưởng đến dữ liệu, phương pháp dự báo và tính khách quan của kết quả | Nguyễn Linh Chi |

Trần Đức Trung tổng hợp kết quả phân tích để trình nhóm trưởng xem xét.

### 6.4. Bước 4 – Xem xét và phê duyệt

Nhóm trưởng Vi Thị Thúy Ngân chủ trì xem xét đề xuất dựa trên kết quả phân tích tác động và ý kiến của các thành viên.

Có ba kết quả xử lý:

- **Approved:** Chấp thuận yêu cầu thay đổi.
- **Rejected:** Từ chối yêu cầu thay đổi.
- **Deferred:** Tạm hoãn để xem xét thêm hoặc chờ điều kiện phù hợp.

Đối với thay đổi ảnh hưởng đáng kể đến mục tiêu đề tài, yêu cầu học phần, thời hạn hoặc định hướng nghiên cứu, nhóm phải xin ý kiến giảng viên hướng dẫn trước khi điều chỉnh đường cơ sở.

Trong thời gian chờ phê duyệt, nhóm tiếp tục thực hiện theo phạm vi hiện tại.

### 6.5. Bước 5 – Cập nhật và thông báo

Sau khi yêu cầu được chấp thuận:

1. Cập nhật Tuyên bố phạm vi nếu có thay đổi về phạm vi.
2. Cập nhật WBS và Từ điển WBS nếu phát sinh hoặc điều chỉnh công việc.
3. Cập nhật ma trận RACI nếu trách nhiệm thành viên thay đổi.
4. Điều chỉnh kế hoạch tiến độ và nguồn lực có liên quan.
5. Cập nhật Nhật ký Change Request.
6. Thông báo quyết định và phiên bản tài liệu mới cho toàn bộ thành viên.

Chỉ sau khi hoàn tất các bước cập nhật, nội dung thay đổi mới được đưa vào kế hoạch thực hiện.

---

## 7. BIỂU MẪU VÀ NHẬT KÝ CHANGE REQUEST

### 7.1. Phiếu yêu cầu thay đổi phạm vi

Mỗi yêu cầu thay đổi phải được ghi nhận theo mẫu:

| Trường thông tin | Nội dung |
|---|---|
| Mã yêu cầu | CR-001, CR-002... |
| Ngày đề xuất | Ngày gửi yêu cầu |
| Người đề xuất | Họ tên thành viên |
| Nội dung hiện tại | Mô tả trạng thái hiện tại |
| Nội dung đề xuất | Mô tả nội dung muốn thay đổi |
| Lý do thay đổi | Nguyên nhân và lợi ích mong đợi |
| Mức độ ưu tiên | Thấp / Trung bình / Cao |
| Phạm vi ảnh hưởng | Các mã WBS và sản phẩm bàn giao liên quan |
| Tác động tiến độ | Thời gian tăng/giảm dự kiến |
| Tác động nguồn lực | Nhân lực, công cụ và năng lực cần bổ sung |
| Tác động chất lượng | Tiêu chí nghiệm thu và kiểm thử bị ảnh hưởng |
| Ý kiến đánh giá | Kết quả phân tích của các thành viên |
| Quyết định | Approved / Rejected / Deferred |
| Người phê duyệt | Nhóm trưởng hoặc cấp có thẩm quyền |
| Ngày quyết định | Ngày có kết luận |
| Trạng thái cập nhật | Chưa cập nhật / Đang cập nhật / Hoàn tất |

### 7.2. Nhật ký Change Request

| Mã CR | Ngày đề xuất | Người đề xuất | Nội dung thay đổi | Đánh giá tác động | Quyết định | Người phê duyệt | Trạng thái |
|---|---|---|---|---|---|---|---|
| CR-001 | Chưa phát sinh | — | — | — | — | — | Chưa có yêu cầu |

### 7.3. Quy định quản lý nhật ký

- Mỗi yêu cầu thay đổi được cấp một mã CR duy nhất.
- Không xóa yêu cầu đã ghi nhận, kể cả yêu cầu bị từ chối.
- Mọi quyết định phải có người chịu trách nhiệm và lý do rõ ràng.
- Các yêu cầu được chấp thuận phải có bằng chứng cập nhật tài liệu.
- Trần Đức Trung chịu trách nhiệm tổng hợp và duy trì nhật ký.

### 7.4. Quy ước trạng thái

| Trạng thái | Ý nghĩa |
|---|---|
| New | Mới ghi nhận |
| Reviewing | Đang đánh giá |
| Pending Approval | Chờ quyết định |
| Approved | Đã chấp thuận |
| Rejected | Đã từ chối |
| Deferred | Tạm hoãn |
| Updating | Đang cập nhật tài liệu |
| Completed | Đã hoàn tất |

---

## 8. THEO DÕI VÀ XÁC MINH PHẠM VI

### 8.1. Theo dõi định kỳ

Người phụ trách kiểm soát phạm vi phối hợp với các thành viên theo dõi:

| Nội dung | Cách kiểm tra | Người phối hợp |
|---|---|---|
| Tiến độ công việc | Đối chiếu trạng thái thực tế với WBS | Tất cả thành viên |
| Công việc phát sinh | Kiểm tra sự phù hợp với phạm vi đã duyệt | Trần Đức Trung |
| Đầu ra bàn giao | Đối chiếu với Từ điển WBS | Người phụ trách đầu việc |
| Sai lệch tiến độ | Ghi nhận nguyên nhân và phương án xử lý | Vi Thị Thúy Ngân |
| Thay đổi phạm vi | Theo dõi trạng thái CR và quyết định | Trần Đức Trung |

### 8.2. Xác minh hoàn thành

Một công việc chỉ được ghi nhận hoàn thành khi:

- Có đầu ra hoặc bằng chứng phù hợp với mô tả trong WBS.
- Đáp ứng các tiêu chí chấp nhận đã thống nhất.
- Được người phụ trách và nhóm rà soát.
- Không có thay đổi chưa phê duyệt bị đưa vào kết quả bàn giao.

### 8.3. Xử lý sai lệch

Khi phát hiện công việc ngoài phạm vi hoặc đầu ra không đáp ứng yêu cầu:

1. Ghi nhận nội dung sai lệch và mã WBS liên quan.
2. Thông báo người phụ trách đầu việc và nhóm trưởng.
3. Phân tích nguyên nhân.
4. Đề xuất phương án xử lý.
5. Theo dõi đến khi có kết luận và cập nhật trạng thái.

Không được tự ý loại bỏ tiêu chí nghiệm thu để hợp thức hóa kết quả hoàn thành.

---

## 9. BÁO CÁO VÀ LƯU TRỮ

- Trần Đức Trung tổng hợp tình hình thực hiện, sai lệch và yêu cầu thay đổi.
- Nhóm trưởng chịu trách nhiệm thông báo các quyết định và điều chỉnh đến thành viên.
- Tài liệu được lưu trong thư mục `projects/01-nckh/01-pham-vi-du-an/` của repository nhóm.
- Mọi lần cập nhật phải ghi nhận lịch sử phiên bản.
- Các tài liệu Tuyên bố phạm vi, WBS và RACI phải được duy trì đồng bộ.
- Lịch sử thay đổi phải có khả năng truy vết.

---

## 10. KẾT LUẬN

Ma trận RACI giúp xác định rõ trách nhiệm của từng thành viên đối với toàn bộ 29 gói công việc thuộc WBS. Quy trình kiểm soát thay đổi phạm vi giúp nhóm đánh giá và xử lý có hệ thống các yêu cầu phát sinh, hạn chế tình trạng mở rộng phạm vi ngoài kế hoạch.

Việc áp dụng thống nhất các nguyên tắc trên giúp nhóm kiểm soát tiến độ, nguồn lực, chất lượng và tính nhất quán của các sản phẩm bàn giao, đồng thời bảo đảm dự án tập trung vào mục tiêu nghiên cứu đã xác định.

---

## LỊCH SỬ PHIÊN BẢN

| Phiên bản | Ngày cập nhật | Người cập nhật | Nội dung |
|---|---|---|---|
| 1.0 | 07/12/2026 | Trần Đức Trung | Tạo tài liệu phân công trách nhiệm và kiểm soát phạm vi |
| 2.0 | 12/12/2026 | Trần Đức Trung | Chuẩn hóa ma trận RACI theo 29 gói công việc WBS; bổ sung biểu mẫu Change Request và hoàn thiện quy trình kiểm soát phạm vi |