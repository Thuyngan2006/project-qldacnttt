# 01. Thiết Kế Kiến Trúc Hệ Thống Và Luồng Dữ Liệu Dự Báo

- **Học phần:** Quản lý dự án Công nghệ thông tin (QLDACNTT)
- **Tên đề tài NCKH:** Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản.
- **Nhóm thực hiện:** `nhom04-66httt2`
- **Mã công việc WBS:** `WBS-1.3.2`
- **Issue:** `#12`
- **Sản phẩm bàn giao:** `SP-02`
- **Trạng thái:** Bản thiết kế kiến trúc logic, chờ xác nhận Tech Stack.

---

## 1. MỤC ĐÍCH VÀ PHẠM VI THIẾT KẾ

### 1.1. Mục đích

Tài liệu xác định kiến trúc tổng thể của ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời mô tả cách thức kết nối dữ liệu giữa các thành phần nghiệp vụ và mô-đun dự báo chi tiêu.

Thiết kế nhằm đảm bảo các chức năng quản lý giao dịch, quản lý ngân sách, thống kê và dự báo có thể phối hợp với nhau theo một luồng xử lý thống nhất.

### 1.2. Phạm vi

Kiến trúc bao gồm các thành phần:

- Giao diện người dùng.
- Tầng xử lý nghiệp vụ.
- Tầng truy xuất và lưu trữ dữ liệu.
- Mô-đun dự báo chi tiêu.
- Thành phần tổng hợp và cung cấp kết quả thống kê, dự báo cho giao diện.

### 1.3. Nguyên tắc thiết kế

1. Phân tách giao diện, xử lý nghiệp vụ, lưu trữ dữ liệu và chức năng dự báo.
2. Dữ liệu giao dịch phải được kiểm tra hợp lệ trước khi lưu trữ.
3. Kết quả thống kê, ngân sách và dự báo phải được tính toán dựa trên dữ liệu phù hợp.
4. Mô-đun dự báo không trực tiếp thay đổi dữ liệu giao dịch gốc.
5. Kết quả dự báo chỉ mang tính tham khảo, không được xem là số tiền chi tiêu chắc chắn trong tương lai.
6. Kiến trúc không phụ thuộc vào một framework hoặc hệ quản trị cơ sở dữ liệu cụ thể trước khi nhóm thống nhất Tech Stack.

---
## 2. KIẾN TRÚC TỔNG THỂ HỆ THỐNG

### 2.1. Sơ đồ kiến trúc tổng thể

```mermaid
flowchart TB
    U["Sinh viên / Người sử dụng"]

    subgraph UI["TẦNG GIAO DIỆN"]
        UI1["Quản lý giao dịch thu / chi"]
        UI2["Quản lý danh mục"]
        UI3["Quản lý ngân sách"]
        UI4["Thống kê và biểu đồ"]
        UI5["Hiển thị kết quả dự báo"]
    end

    subgraph BL["TẦNG XỬ LÝ NGHIỆP VỤ"]
        B1["Xử lý giao dịch"]
        B2["Xử lý danh mục"]
        B3["Tính toán ngân sách"]
        B4["Kiểm tra và phát cảnh báo"]
        B5["Tổng hợp dữ liệu thống kê"]
        B6["Điều phối yêu cầu dự báo"]
    end

    subgraph DATA["TẦNG TRUY XUẤT VÀ LƯU TRỮ DỮ LIỆU"]
        D1[("Dữ liệu người dùng")]
        D2[("Dữ liệu giao dịch")]
        D3[("Dữ liệu danh mục")]
        D4[("Dữ liệu ngân sách")]
        D5[("Kết quả dự báo")]
    end

    subgraph FORECAST["MÔ-ĐUN DỰ BÁO CHI TIÊU"]
        F1["Trích xuất và tổng hợp lịch sử chi tiêu"]
        F2["Kiểm tra và chuẩn hóa dữ liệu"]
        F3["SMA / WMA / SES"]
        F5["Trả kết quả dự báo"]
    end

    subgraph EXPERIMENT["QUY TRÌNH ĐÁNH GIÁ THỰC NGHIỆM"]
        F4["Đánh giá sai số dự báo (MAE / RMSE / MAPE)"]
    end

    U --> UI
    UI --> BL
    BL --> DATA
    DATA --> BL
    B6 --> F1
    F1 --> F2
    F2 --> F3
    F3 --> F5
    F3 -.->|Sử dụng trong thực nghiệm| F4
    F5 --> B6
    B5 --> UI4
    B4 --> UI
    B6 --> UI5
```

### 2.2. Mô tả các tầng kiến trúc

| Thành phần | Trách nhiệm chính |
|---|---|
| Tầng giao diện | Tiếp nhận thao tác, hiển thị giao dịch, ngân sách, cảnh báo, thống kê và kết quả dự báo. |
| Tầng xử lý nghiệp vụ | Kiểm tra dữ liệu đầu vào, xử lý giao dịch, tính ngân sách, tạo cảnh báo và điều phối yêu cầu dự báo. |
| Tầng truy xuất và lưu trữ dữ liệu | Quản lý việc đọc, ghi và truy xuất dữ liệu người dùng, giao dịch, danh mục, ngân sách và kết quả dự báo. |
| Mô-đun dự báo | Tổng hợp lịch sử chi tiêu, chuẩn hóa chuỗi thời gian, thực hiện SMA/WMA/SES và cung cấp kết quả dự báo. |

### 2.3. Nguyên tắc kết nối giữa các tầng

- Giao diện gửi yêu cầu đến tầng xử lý nghiệp vụ, không truy cập trực tiếp cơ sở dữ liệu.
- Tầng xử lý nghiệp vụ chịu trách nhiệm kiểm tra quyền truy cập và tính hợp lệ của dữ liệu trước khi thực hiện thao tác.
- Mô-đun dự báo nhận dữ liệu lịch sử chi tiêu đã được tổng hợp, không tự ý chỉnh sửa giao dịch gốc.
- Kết quả dự báo được trả về tầng nghiệp vụ để kiểm tra, lưu trữ nếu cần và cung cấp cho giao diện.
- Việc trao đổi dữ liệu giữa các thành phần được triển khai thông qua cơ chế tích hợp phù hợp với Tech Stack được nhóm lựa chọn.

---

## 3. LUỒNG XỬ LÝ GIAO DỊCH THU / CHI

### 3.1. Sơ đồ luồng xử lý giao dịch

```mermaid
flowchart TD
    A(["Sinh viên thực hiện thao tác giao dịch"])
    B["Nhập hoặc chỉnh sửa thông tin giao dịch"]
    C["Giao diện gửi yêu cầu đến tầng xử lý nghiệp vụ"]
    D{"Dữ liệu hợp lệ và người dùng có quyền thao tác?"}
    E["Trả thông báo lỗi và yêu cầu kiểm tra lại"]
    F["Lưu, cập nhật hoặc xóa giao dịch"]
    G{"Loại giao dịch?"}
    H["Cập nhật dữ liệu thu nhập"]
    I["Tổng hợp chi tiêu thực tế theo kỳ ngân sách"]
    J{"Chi tiêu đạt ngưỡng cảnh báo hoặc vượt ngân sách?"}
    K["Tạo cảnh báo cho người dùng"]
    L["Cập nhật thống kê và biểu đồ"]
    M["Cập nhật dữ liệu lịch sử phục vụ dự báo"]
    N(["Hoàn tất xử lý"])

    A --> B
    B --> C
    C --> D
    D -->|Không| E
    E --> B
    D -->|Có| F
    F --> G
    G -->|Thu nhập| H
    G -->|Chi tiêu| I
    H --> L
    I --> J
    J -->|Có| K
    J -->|Không| L
    K --> L
    L --> M
    M --> N
```

### 3.2. Các bước xử lý


1. **Tiếp nhận thao tác:** Người dùng thực hiện thêm, chỉnh sửa hoặc xóa giao dịch thu/chi trên giao diện.
2. **Gửi yêu cầu:** Giao diện chuyển thông tin giao dịch đến tầng xử lý nghiệp vụ.
3. **Kiểm tra dữ liệu:** Hệ thống kiểm tra các trường bắt buộc, số tiền, ngày giao dịch, loại giao dịch, danh mục và quyền thao tác của người dùng.
4. **Xử lý giao dịch:** Nếu dữ liệu hợp lệ, hệ thống thực hiện thao tác tương ứng và cập nhật dữ liệu giao dịch.
5. **Cập nhật ngân sách:** Với giao dịch chi tiêu, hệ thống tính lại tổng chi tiêu thực tế trong kỳ ngân sách tương ứng.
6. **Kiểm tra cảnh báo:** Hệ thống đối chiếu mức chi tiêu với ngưỡng cảnh báo hoặc ngân sách đã thiết lập. Nếu đạt điều kiện, hệ thống tạo thông báo cho người dùng.
7. **Cập nhật thống kê:** Hệ thống cập nhật số liệu thu, chi và các thông tin thống kê liên quan.
8. **Cập nhật dữ liệu dự báo:** Lịch sử chi tiêu hợp lệ được sử dụng làm dữ liệu đầu vào cho mô-đun dự báo khi người dùng có yêu cầu.

### 3.3. Quy tắc kiểm tra và xử lý dữ liệu

- Số tiền giao dịch phải là giá trị dương và phù hợp với quy tắc nhập liệu của hệ thống.
- Giao dịch phải xác định rõ loại thu nhập hoặc chi tiêu.
- Ngày giao dịch phải có giá trị hợp lệ.
- Danh mục được chọn phải tồn tại và phù hợp với loại giao dịch.
- Người dùng chỉ được thao tác trên những giao dịch thuộc phạm vi dữ liệu mà họ được phép truy cập.
- Khi chỉnh sửa hoặc xóa giao dịch, hệ thống phải tính toán lại số liệu thống kê và mức sử dụng ngân sách có liên quan.
- Việc xác định ngưỡng cảnh báo được thực hiện theo cấu hình ngân sách đã thống nhất; không mặc định một tỷ lệ cố định khi nhóm chưa chốt yêu cầu.

### 3.4. Nguyên tắc đồng bộ với mô-đun dự báo

- Mô-đun dự báo sử dụng dữ liệu chi tiêu đã được lưu trữ và tổng hợp theo kỳ thời gian phù hợp.
- Việc thêm, chỉnh sửa hoặc xóa giao dịch phải được phản ánh trong dữ liệu lịch sử dùng cho những lần dự báo tiếp theo.
- Dữ liệu giao dịch gốc không bị thay đổi bởi quá trình tính toán dự báo.
- Kết quả dự báo chỉ có vai trò tham khảo, không tự động tạo giao dịch hoặc thay đổi ngân sách của người dùng.
- Cách thức đồng bộ và lưu trữ kết quả dự báo sẽ được cụ thể hóa sau khi nhóm thống nhất Tech Stack.

---

## 4. LUỒNG DỮ LIỆU VÀ TÍCH HỢP MÔ-ĐUN DỰ BÁO

### 4.1. Sơ đồ luồng dữ liệu dự báo

```mermaid
flowchart TD
    A[Người dùng yêu cầu dự báo] --> B[Tầng giao diện tiếp nhận yêu cầu]
    B --> C[Tầng nghiệp vụ kiểm tra yêu cầu]
    C --> D[Lấy lịch sử giao dịch chi tiêu]
    D --> E[Tổng hợp chi tiêu theo kỳ thời gian]
    E --> F[Kiểm tra và chuẩn hóa dữ liệu]
    F --> G{Dữ liệu đáp ứng điều kiện?}
    G -->|Không| H[Thông báo dữ liệu không đủ]
    H --> O[Hiển thị thông báo trên giao diện]
    G -->|Có| I[Chọn phương pháp dự báo]
    I --> J[Tính toán SMA, WMA hoặc SES]
    J --> L[Tạo kết quả dự báo]
    L --> M[Tầng nghiệp vụ tiếp nhận kết quả]
    M --> N[Lưu kết quả nếu được yêu cầu]
    N --> O[Hiển thị kết quả trên giao diện]
```

---

### 4.2. Mô tả các bước xử lý dữ liệu dự báo

1. **Tiếp nhận yêu cầu dự báo:** Người dùng lựa chọn chức năng dự báo chi tiêu. Tầng giao diện gửi yêu cầu đến tầng xử lý nghiệp vụ.

2. **Truy xuất lịch sử giao dịch:** Hệ thống lấy các giao dịch chi tiêu hợp lệ thuộc phạm vi dữ liệu của người dùng và khoảng thời gian được yêu cầu. Các giao dịch thu nhập không được sử dụng làm dữ liệu đầu vào cho dự báo chi tiêu.

3. **Lọc và kiểm tra dữ liệu:** Hệ thống loại bỏ các bản ghi không hợp lệ, kiểm tra ngày giao dịch, số tiền và trạng thái dữ liệu trước khi tổng hợp.

4. **Tổng hợp chi tiêu theo kỳ:** Các giao dịch chi tiêu được nhóm theo kỳ thời gian, dự kiến là tháng. Tổng chi tiêu của mỗi kỳ được tính bằng tổng số tiền của các giao dịch chi tiêu hợp lệ trong kỳ đó.

5. **Chuẩn hóa chuỗi dữ liệu:** Hệ thống sắp xếp các kỳ theo thứ tự thời gian từ cũ đến mới và chuẩn hóa dữ liệu để bảo đảm định dạng đầu vào thống nhất. Tháng không phát sinh giao dịch được biểu diễn bằng 0 khi xác định được đó là tháng không có chi tiêu. Dữ liệu thiếu hoặc không xác định được phải được kiểm tra, không tự động xem là 0.

6. **Kiểm tra điều kiện dự báo:** Hệ thống kiểm tra số lượng kỳ dữ liệu lịch sử và tính hợp lệ của chuỗi dữ liệu theo điều kiện đầu vào của phương pháp được chọn. Nếu dữ liệu không đáp ứng điều kiện, hệ thống thông báo rõ nguyên nhân và không tạo kết quả dự báo giả định.

7. **Thực hiện tính toán:** Chuỗi chi tiêu sau khi chuẩn hóa được chuyển đến mô-đun dự báo. Mô-đun thực hiện tính toán bằng phương pháp SMA, WMA hoặc SES theo phương pháp được lựa chọn và các tham số đã thống nhất.

8. **Trả kết quả dự báo:** Mô-đun trả kết quả về tầng xử lý nghiệp vụ. Hệ thống có thể lưu kết quả theo thiết kế dữ liệu và hiển thị giá trị dự báo, kỳ dự báo cùng phương pháp đã sử dụng trên giao diện.

#### Nguyên tắc xử lý dữ liệu đầu vào

- Chỉ sử dụng dữ liệu chi tiêu hợp lệ, không trộn lẫn dữ liệu thu nhập với dữ liệu chi tiêu.
- Dữ liệu phải được sắp xếp đúng trình tự thời gian trước khi tính toán.
- Đơn vị tiền tệ và kỳ tổng hợp phải thống nhất trong cùng một chuỗi dữ liệu.
- Không tự ý bổ sung dữ liệu hoặc suy diễn giá trị cho những khoảng thời gian bị thiếu.
- Số kỳ lịch sử tối thiểu và các tham số của SMA, WMA, SES sẽ được xác định theo đặc tả yêu cầu và kết quả thống nhất của nhóm.

---

### 4.3. Nguyên tắc tích hợp các phương pháp dự báo

Mô-đun dự báo được thiết kế độc lập với các tầng giao diện và xử lý giao dịch. Mô-đun tiếp nhận chuỗi dữ liệu chi tiêu đã được tổng hợp, thực hiện tính toán theo phương pháp được lựa chọn và trả kết quả về tầng nghiệp vụ.

Ba phương pháp dự báo được tích hợp gồm:

#### a. Trung bình trượt đơn giản (SMA)

- Sử dụng trung bình cộng của một số kỳ chi tiêu thực tế gần nhất để dự báo kỳ tiếp theo.
- Các kỳ trong cửa sổ tính toán có trọng số như nhau.
- Kích thước cửa sổ tính toán phải phù hợp với số kỳ dữ liệu lịch sử hiện có.

#### b. Trung bình trượt có trọng số (WMA)

- Sử dụng trung bình có trọng số của các kỳ chi tiêu thực tế gần nhất.
- Các kỳ gần hiện tại có thể được gán trọng số lớn hơn các kỳ xa hơn để phản ánh mức độ ảnh hưởng khác nhau của dữ liệu.
- Tổng các trọng số được sử dụng phải bằng 1.

#### c. San bằng mũ đơn giản (SES)

- Sử dụng giá trị thực tế và kết quả san bằng của kỳ trước để tính toán dự báo cho kỳ tiếp theo.
- Phương pháp sử dụng hệ số san bằng alpha, với điều kiện 0 < alpha < 1.
- Giá trị alpha được xác định theo cấu hình hoặc quy trình đánh giá phương pháp đã thống nhất.

#### Nguyên tắc tích hợp chung

- Các phương pháp sử dụng chung một nguồn dữ liệu chi tiêu đã được chuẩn hóa để bảo đảm khả năng so sánh.
- Người dùng hoặc tầng nghiệp vụ xác định phương pháp dự báo theo yêu cầu chức năng đã thống nhất.
- Mô-đun phải kiểm tra điều kiện đầu vào và tham số trước khi thực hiện tính toán.
- Không gắn cố định thuật toán với một công nghệ hoặc thư viện cụ thể khi Tech Stack chưa được xác nhận.
- Việc thay đổi hoặc bổ sung phương pháp dự báo không được làm ảnh hưởng đến chức năng quản lý giao dịch thu/chi.

---

### 4.4. Cấu trúc dữ liệu đầu vào và đầu ra của mô-đun dự báo

#### a. Dữ liệu đầu vào

Tầng xử lý nghiệp vụ cung cấp cho mô-đun dự báo các thông tin cần thiết sau:

| Trường dữ liệu | Mô tả |
|---|---|
| Dữ liệu chi tiêu đã được phân quyền | Tập hợp dữ liệu chi tiêu mà tầng nghiệp vụ đã kiểm tra quyền truy cập và cung cấp cho mô-đun. |
| Danh sách kỳ thời gian | Các kỳ dữ liệu được sắp xếp theo thứ tự từ cũ đến mới. |
| Kỳ tổng hợp | Khoảng thời gian dùng để tổng hợp chi tiêu, ví dụ theo tháng. |
| Đơn vị tiền tệ | Đơn vị tiền tệ thống nhất được sử dụng cho toàn bộ chuỗi dữ liệu. |
| Tổng chi tiêu từng kỳ | Tổng số tiền chi tiêu hợp lệ của mỗi kỳ. |
| Phương pháp dự báo | Phương pháp được lựa chọn: SMA, WMA hoặc SES. |
| Tham số dự báo | Các tham số cần thiết tương ứng với phương pháp được lựa chọn. |
| Kỳ cần dự báo | Kỳ thời gian mà hệ thống cần ước lượng chi tiêu. |

#### b. Dữ liệu đầu ra

Sau khi thực hiện tính toán, mô-đun dự báo trả về các thông tin sau:

| Trường dữ liệu | Mô tả |
|---|---|
| Trạng thái xử lý | Cho biết yêu cầu dự báo thành công hoặc không thành công. |
| Phương pháp dự báo | Tên phương pháp đã sử dụng: SMA, WMA hoặc SES. |
| Kỳ dự báo | Kỳ thời gian tương ứng với kết quả dự báo. |
| Giá trị dự báo | Mức chi tiêu ước lượng cho kỳ được yêu cầu. |
| Thông tin tham số | Các tham số đã sử dụng trong quá trình tính toán. |
| Thông báo | Nội dung giải thích khi dữ liệu không hợp lệ hoặc không đủ điều kiện dự báo. |

#### c. Nguyên tắc trao đổi dữ liệu

- Dữ liệu đầu vào phải được kiểm tra trước khi chuyển đến mô-đun dự báo.
- Mỗi giá trị chi tiêu phải gắn với một kỳ thời gian xác định và có đơn vị tiền tệ thống nhất.
- Kết quả dự báo phải thể hiện rõ phương pháp và kỳ dự báo để người dùng hiểu đúng ý nghĩa.
- Khi xử lý thất bại, mô-đun phải trả về trạng thái và thông báo phù hợp, không trả kết quả dự báo giả định.
- Mô-đun dự báo không được trực tiếp thay đổi dữ liệu giao dịch gốc.
- Cấu trúc trao đổi cụ thể sẽ được ánh xạ sang định dạng và cơ chế giao tiếp phù hợp sau khi Tech Stack được xác nhận.

---


### 4.5. Luồng đánh giá độ chính xác của các phương pháp dự báo

Quy trình đánh giá được thực hiện nhằm so sánh độ chính xác của ba phương pháp SMA, WMA và SES. Đây là quy trình phục vụ thực nghiệm và nghiên cứu, được tách biệt với luồng dự báo trực tiếp theo yêu cầu của người dùng.

#### a. Các bước thực hiện

1. Chuẩn bị chuỗi dữ liệu chi tiêu thực tế đã được làm sạch, tổng hợp theo tháng và sắp xếp theo thứ tự thời gian tăng dần.
2. Phân chia dữ liệu thành tập huấn luyện và tập kiểm tra theo thứ tự thời gian (Chronological Split). Các kỳ trong tập kiểm tra phải nằm sau các kỳ trong tập huấn luyện.
3. Xác định tham số cho từng phương pháp trên tập huấn luyện hoặc tập xác thực, không điều chỉnh tham số dựa trên kết quả của tập kiểm tra.
4. Thực hiện dự báo bằng SMA, WMA và SES trên cùng tập kỳ đánh giá.
5. Đối chiếu giá trị dự báo với chi tiêu thực tế tương ứng của từng kỳ.
6. Tính toán các chỉ số MAE, RMSE và MAPE theo quy tắc đã xác định trong tài liệu đặc tả bài toán dự báo.
7. Tổng hợp kết quả, so sánh sai số giữa các phương pháp và đưa ra nhận xét dựa trên số liệu thực nghiệm.

#### b. Các chỉ số đánh giá

| Chỉ số | Ý nghĩa | Nguyên tắc sử dụng |
|---|---|---|
| MAE | Sai số tuyệt đối trung bình giữa giá trị dự báo và thực tế. | Giá trị càng nhỏ thì sai số tuyệt đối trung bình càng thấp. Tính trên toàn bộ kỳ đánh giá hợp lệ. |
| RMSE | Căn bậc hai của sai số bình phương trung bình. | Giá trị càng nhỏ thì sai số càng thấp; chỉ số này nhạy hơn với các sai số lớn. Tính trên toàn bộ kỳ đánh giá hợp lệ. |
| MAPE | Sai số phần trăm tuyệt đối trung bình. | Chỉ tính trên các kỳ có chi tiêu thực tế lớn hơn 0; không chia cho 0. |

#### c. Quy tắc đảm bảo tính công bằng

- Ba phương pháp phải sử dụng cùng chuỗi dữ liệu đầu vào và cùng tập kỳ đánh giá.
- Tháng không phát sinh giao dịch được biểu diễn bằng 0 khi xác định được đó là tháng không có chi tiêu. Dữ liệu thiếu hoặc không xác định được phải được kiểm tra, không tự động xem là 0.
- Công bố rõ cửa sổ tính SMA, trọng số WMA và hệ số làm mượt SES được sử dụng.
- Không sử dụng thông tin của các kỳ tương lai để dự báo cho kỳ trước đó.
- Không điều chỉnh tham số dựa trên kết quả tập kiểm tra.
- Đối với MAPE, chỉ sử dụng các kỳ có chi tiêu thực tế lớn hơn 0; báo cáo riêng số kỳ được dùng để tính MAPE và số kỳ có chi tiêu thực tế bằng 0.
- MAE và RMSE vẫn tính trên các kỳ đánh giá hợp lệ có chi tiêu thực tế bằng 0.
- Không kết luận phương pháp tốt nhất trước khi có kết quả thực nghiệm.

#### d. Kết quả đánh giá

Kết quả đánh giá được tổng hợp để phục vụ so sánh giữa ba phương pháp:

| Phương pháp | MAE (VNĐ) | RMSE (VNĐ) | MAPE (%) |
|---|---:|---:|---:|
| SMA | Chờ thực nghiệm | Chờ thực nghiệm | Chờ thực nghiệm |
| WMA | Chờ thực nghiệm | Chờ thực nghiệm | Chờ thực nghiệm |
| SES | Chờ thực nghiệm | Chờ thực nghiệm | Chờ thực nghiệm |

Các kết quả thực nghiệm sẽ được lưu trữ hoặc tổng hợp trong báo cáo nghiên cứu. Việc lựa chọn phương pháp phù hợp phải dựa trên số liệu và phân tích thực tế, không mặc định phương pháp nào có độ chính xác cao nhất.

---
