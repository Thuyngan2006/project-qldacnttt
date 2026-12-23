# 03. SƠ ĐỒ MẠNG CÔNG VIỆC VÀ ĐƯỜNG GĂNG CPM – TASK 04

## 1. Thông tin chung

- **Tên dự án:** Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản.
- **Nhóm thực hiện:** Nhóm 04 – 66HTTT2.
- **Môn học:** Quản lý dự án Công nghệ thông tin.
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường.
- **Ngày bắt đầu dự án:** 05/12/2026.
- **Phương pháp lập lịch:** CPM (Critical Path Method).

## 2. Mục đích xây dựng sơ đồ mạng

Sơ đồ mạng công việc được xây dựng nhằm thể hiện trình tự thực hiện các công việc trong dự án, mối quan hệ phụ thuộc giữa các công việc và các nhánh công việc có thể triển khai song song.

Thông qua sơ đồ mạng, nhóm xác định được đường găng, thời gian hoàn thành dự án và những công việc cần được ưu tiên theo dõi để hạn chế nguy cơ chậm tiến độ.

Sơ đồ được xây dựng dựa trên danh sách công việc, thời lượng và quan hệ phụ thuộc đã trình bày trong:

- `01_danh_sach_cong_viec.md`
- `02_tinh_toan_cpm_va_duong_gang.md`

## 3. Quy ước ký hiệu

| Ký hiệu | Ý nghĩa |
|---|---|
| WBS | Mã công việc trong cấu trúc phân rã công việc |
| D | Thời lượng thực hiện công việc (ngày) |
| FS | Công việc sau bắt đầu khi công việc trước hoàn thành |
| SS | Hai công việc có thể bắt đầu đồng thời hoặc theo độ trễ quy định |
| SS+1d | Công việc sau bắt đầu sau khi công việc trước bắt đầu 1 ngày |
| SS+2d | Công việc sau bắt đầu sau khi công việc trước bắt đầu 2 ngày |
| FS-2d | Công việc sau được phép bắt đầu trước khi công việc trước hoàn thành 2 ngày |

**Quy ước màu sắc:**
- Màu đỏ: Công việc thuộc đường găng, có tổng độ dự trữ bằng 0.
- Màu xanh: Công việc không thuộc đường găng.

## 4. Sơ đồ mạng công việc CPM

Sơ đồ dưới đây thể hiện 31 công việc thuộc phạm vi dự án. Mỗi nút ghi mã WBS và thời lượng thực hiện. Nhãn trên các mũi tên thể hiện quan hệ phụ thuộc giữa hai công việc.

```mermaid
flowchart LR
    A(("Bắt đầu"))

    N111["1.1.1<br/>D = 2"]
    N112["1.1.2<br/>D = 6"]
    N113["1.1.3<br/>D = 3"]
    N114["1.1.4<br/>D = 4"]
    N115["1.1.5<br/>D = 4"]

    N121["1.2.1<br/>D = 3"]
    N122["1.2.2<br/>D = 4"]
    N123["1.2.3<br/>D = 5"]
    N124["1.2.4<br/>D = 5"]
    N125["1.2.5<br/>D = 3"]

    N131["1.3.1<br/>D = 3"]
    N132["1.3.2<br/>D = 3"]
    N133["1.3.3<br/>D = 3"]
    N134["1.3.4<br/>D = 4"]

    N141["1.4.1<br/>D = 4"]
    N142["1.4.2<br/>D = 8"]
    N143["1.4.3<br/>D = 5"]
    N144["1.4.4<br/>D = 5"]
    N145["1.4.5<br/>D = 9"]

    N151["1.5.1<br/>D = 7"]
    N152["1.5.2<br/>D = 5"]
    N153["1.5.3<br/>D = 8"]
    N154["1.5.4<br/>D = 7"]

    N161["1.6.1<br/>D = 5"]
    N162["1.6.2<br/>D = 6"]
    N163["1.6.3<br/>D = 5"]
    N164["1.6.4<br/>D = 5"]

    N171["1.7.1<br/>D = 5"]
    N172["1.7.2<br/>D = 5"]
    N173["1.7.3<br/>D = 6"]
    N174["1.7.4<br/>D = 3"]

    Z(("Kết thúc"))

    A --> N111

    N111 -->|FS| N112
    N111 -->|FS| N113
    N113 -->|FS| N114
    N114 -->|SS+1d| N115

    N112 -->|FS| N121
    N113 -->|FS| N121

    N121 -->|FS| N122
    N121 -->|FS| N123
    N121 -->|FS| N124

    N115 -->|FS| N125
    N122 -->|FS| N125
    N123 -->|FS| N125
    N124 -->|FS| N125

    N125 -->|SS+1d| N131
    N131 -->|FS| N132
    N132 -->|SS+1d| N133
    N132 -->|SS+1d| N134

    N133 -->|FS| N141
    N134 -->|FS| N142
    N141 -->|SS+2d| N142
    N141 -->|SS+2d| N143
    N143 -->|SS+2d| N144
    N142 -->|FS-2d| N145
    N144 -->|FS| N145

    N124 -->|FS| N151
    N151 -->|FS| N152
    N152 -->|FS| N153
    N153 -->|FS| N154

    N154 -->|FS| N161
    N125 -->|FS| N162
    N134 -->|FS| N162
    N145 -->|FS| N163
    N154 -->|FS| N163
    N162 -->|FS| N163
    N163 -->|FS| N164

    N161 -->|FS| N171
    N164 -->|FS| N172
    N171 -->|FS| N172
    N164 -->|FS| N173
    N172 -->|FS| N174
    N173 -->|FS| N174

    N174 --> Z

    classDef critical fill:#ffd6d6,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
    classDef normal fill:#dceeff,stroke:#2878b5,stroke-width:1px,color:#12344d;

    class N111,N112,N121,N124,N151,N152,N153,N154,N163,N164,N173,N174 critical;
    class N113,N114,N115,N122,N123,N125,N131,N132,N133,N134,N141,N142,N143,N144,N145,N161,N162,N171,N172 normal;
```

## 5. Đường găng của dự án

Căn cứ vào kết quả tính toán CPM tại File 02, đường găng của dự án gồm 12 công việc:

**1.1.1 → 1.1.2 → 1.2.1 → 1.2.4 → 1.5.1 → 1.5.2 → 1.5.3 → 1.5.4 → 1.6.3 → 1.6.4 → 1.7.3 → 1.7.4**

Tổng thời lượng các công việc trên:

2 + 6 + 3 + 5 + 7 + 5 + 8 + 7 + 5 + 5 + 6 + 3 = **62 ngày**.

Các công việc thuộc đường găng có tổng thời gian dự trữ (Total Float – TF) bằng 0. Nếu một công việc trên đường găng bị chậm mà không có biện pháp điều chỉnh phù hợp, thời điểm hoàn thành dự án cũng có nguy cơ bị chậm theo.

## 6. Kết quả phân tích sơ đồ mạng

| Nội dung | Kết quả |
|---|---|
| Tổng số công việc | 31 |
| Số công việc thuộc đường găng | 12 |
| Thời lượng đường găng | 62 ngày |
| Ngày bắt đầu | 05/12/2026 |
| Ngày hoàn thành theo CPM | 04/02/2027 |
| Thời hạn mục tiêu | 26/01/2027 |
| Số ngày vượt mục tiêu | 9 ngày |

Kết quả cho thấy thời lượng dự án theo sơ đồ mạng CPM là 62 ngày, vượt 9 ngày so với thời hạn mục tiêu 53 ngày.

Do đó, nhóm cần xem xét điều chỉnh lịch thực hiện, phân bổ lại nguồn lực hoặc tối ưu hóa những công việc phù hợp để rút ngắn tiến độ. Việc điều chỉnh cần đảm bảo không làm sai lệch phạm vi và chất lượng sản phẩm.

## 7. Biện pháp quản lý đường găng

Nhóm đề xuất các biện pháp sau:

1. Theo dõi thường xuyên tiến độ của 12 công việc thuộc đường găng.
2. Ưu tiên bố trí nguồn lực phù hợp cho các công việc có ảnh hưởng trực tiếp đến thời điểm hoàn thành dự án.
3. Chủ động phát hiện các công việc có nguy cơ chậm tiến độ để đưa ra phương án xử lý.
4. Tận dụng các công việc có thể triển khai song song khi quan hệ phụ thuộc cho phép.
5. Cập nhật lại sơ đồ mạng và kết quả CPM khi có thay đổi về thời lượng hoặc quan hệ phụ thuộc.

## 8. Kết luận

Sơ đồ mạng công việc CPM giúp nhóm hình dung tổng thể trình tự thực hiện dự án, xác định các mối quan hệ phụ thuộc và nhận diện những công việc có ảnh hưởng trực tiếp đến tiến độ hoàn thành.

Kết quả phân tích xác định đường găng gồm 12 công việc với tổng thời lượng 62 ngày. Đây là cơ sở để nhóm theo dõi, kiểm soát và điều chỉnh lịch biểu nhằm nâng cao khả năng hoàn thành dự án đúng thời hạn.

---

**Tài liệu liên quan:**
- `01_danh_sach_cong_viec.md`
- `02_tinh_toan_cpm_va_duong_gang.md`
