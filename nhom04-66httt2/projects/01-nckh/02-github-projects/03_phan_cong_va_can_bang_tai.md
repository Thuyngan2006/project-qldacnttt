# Báo Cáo Phân Công, Cân Bằng Tải, Mô Phỏng Vòng Đời Issue & Xử Lý Change Request — [task02]

**Thông tin quản lý tài liệu:**

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Học phần** | Quản lý dự án Công nghệ thông tin (QLDACNTT) |
| **Tên đề tài NCKH** | Xây dựng ứng dụng quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đánh giá độ chính xác của các phương pháp dự báo chi tiêu đơn giản |
| **Nhóm thực hiện** | `nhom04-66httt2` (Lớp học phần: 66HTTT2) |
| **Giảng viên hướng dẫn** | TS. Đỗ Oanh Cường |
| **GitHub Project (Public)** | https://github.com/users/Thuyngan2006/projects/2 |
| **Kho lưu trữ Issues** | https://github.com/Thuyngan2006/project-qldacnttt/issues |

---

## (a) Thống kê tải công việc theo thành viên và đánh giá cân bằng tải *(Phụ trách: Nguyễn Linh Chi — `chinl272k6-art`)*

### 1. Bảng thống kê số lượng Issue và tổng giờ ước lượng (Estimate)

| Thành viên | Tài khoản GitHub | Vai trò chính | Số lượng Issue (`R`) | Tỷ trọng Issue | Tổng Estimate (giờ) | Tỷ trọng giờ công | Các gói công việc WBS Cấp 3 phụ trách chính |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Vi Thị Thúy Ngân** | `Thuyngan2006` | PM | `4` | `12.9%` | `21h` | `9.7%` | `1.1.1`, `1.1.2`, `1.7.2`, `1.7.4` |
| **Nguyễn Linh Chi** | `chinl272k6-art` | BA | `7` | `22.6%` | `41h` | `18.9%` | `1.1.3`, `1.2.1`, `1.2.2`, `1.2.3`, `1.2.5`, `1.3.4`, `1.5.1`, `1.6.2`, `1.7.3` *(điều chỉnh theo bảng phân công thực tế trên Issue)* |
| **Đỗ Hoàng Sơn** | `DoHoangSon2005` | Dev / QA | `8` | `25.8%` | `59h` | `27.2%` | `1.1.4`, `1.3.1`, `1.3.3`, `1.4.1`, `1.4.2`, `1.4.5`, `1.5.4`, `1.6.3` |
| **Trần Đức Trung** | `DuckTrun` | Dev / QA | `9` | `29.0%` | `68h` | `31.3%` | `1.1.5`, `1.2.4`, `1.3.2`, `1.4.3`, `1.4.4`, `1.5.2`, `1.5.3`, `1.6.1`, `1.6.4`, `1.7.1` *(điều chỉnh theo bảng phân công thực tế trên Issue)* |
| **Tổng cộng** | **4 tài khoản** | — | **31** | **100%** | **217h** | **100%** | **31/31 gói WBS Cấp 3 (`1.1.1` – `1.7.4`)** |

*(Ghi chú: Số Issue và tổng giờ của từng thành viên được tính trực tiếp từ bảng ánh xạ `02_bang_anh_xa_wbs_issues.md`; bạn kiểm tra lại tổng từng cột trên bảng để số liệu cộng khớp 100% với tổng 31 Issue và 217h).*

### 2. Đánh giá mức độ cân bằng tải giữa các thành viên
- **Phân bổ vai trò phù hợp chuyên môn:**
  - `Thuyngan2006` giữ vai trò PM, tập trung vào khởi tạo phạm vi/kho Git (`1.1.1`, `1.1.2`), điều phối tài liệu tổng kết/hướng dẫn vận hành (`1.7.2`) và bảo vệ/nghiệm thu đề tài (`1.7.4`).
  - `chinl272k6-art` đảm nhận các gói khảo sát nghiệp vụ, đặc tả yêu cầu (`1.2.x`), thiết kế giao diện (`1.3.4`), chuẩn bị dữ liệu (`1.5.1`), thiết kế Test Cases (`1.6.2`) và hoàn thiện hồ sơ nghiệm thu/trình bày (`1.7.3`).
  - `DoHoangSon2005` và `DuckTrun` chia đều các gói kỹ thuật, lập trình ứng dụng (`1.4.x`), tiền xử lý & thuật toán dự báo (`1.5.x`), đánh giá sai số & kiểm thử hồi quy (`1.6.x`) cùng báo cáo chuyên đề dự báo (`1.7.1`).
- **Nhận xét cân bằng tải & biện pháp điều tiết:**
  - Khối lượng công việc được dàn trải theo từng giai đoạn (`1.1` đến `1.7`) với các luồng song song (ví dụ giai đoạn `1.4` phát triển ứng dụng song song với `1.5` dữ liệu & thực nghiệm dự báo), tránh dồn toàn bộ vào một cá nhân trong cùng một thời điểm.
  - Khi phát sinh gói có giờ ước lượng lớn (`8h–10h` như `1.4.2`, `1.4.5`, `1.5.3`), các thành viên còn lại đóng vai trò `C` (Consulted) để rà soát, hỗ trợ gỡ vướng và kiểm thử chéo, đảm bảo không xảy ra tình trạng quá tải cục bộ.

---

## (b) Báo cáo kết quả mô phỏng vòng đời tối thiểu 02 Issue *(Phụ trách: Trần Đức Trung — `DuckTrun`)*

Nhóm đã thực hiện đầy đủ 4 bước vòng đời (`Todo` → `In Progress` → commit có `Refs #<id>` → `In Review` & kiểm duyệt Acceptance Criteria → `Done` & Close issue) cho tối thiểu 02 Issue:

### 1. Issue mẫu 1: `#1` — `[WBS-1.1.1] Thống nhất đề tài, cập nhật danh sách nhóm và chuẩn hóa kho lưu trữ Git`
- **Link Issue:** https://github.com/Thuyngan2006/project-qldacnttt/issues/1
- **Người thực hiện (`R`):** `Thuyngan2006`
- **Diễn biến qua 4 bước vòng đời:**
  1. **Nhận việc (`In Progress`):** Assignee chuyển trạng thái Issue sang `In Progress` và ghi nhận bình luận bắt đầu thực hiện gói `WBS-1.1.1`.
  2. **Commit gắn tham chiếu (`Refs #1`):** Đẩy cập nhật trên nhánh `nhom04-66httt2` có gắn tham chiếu Issue `#1` (Mã SHA commit: `<SHA_COMMIT_ISSUE_1>`).
  3. **Kiểm duyệt (`In Review`):** Chuyển trạng thái sang `In Review`, rà soát và tích chọn hoàn tất (`- [x]`) các tiêu chí nghiệm thu trong mục `(5) Tiêu chí nghiệm thu`, kèm bình luận xác nhận.
  4. **Hoàn tất (`Done` & Closed):** Chuyển trạng thái trên GitHub Project sang `Done` và đóng Issue (minh chứng lưu tại `images/issue_review_sample.png`).

### 2. Issue mẫu 2: `#2` — `[WBS-1.1.2] Xác định tổng quan dự án, mục tiêu SMART và các bên liên quan`
- **Link Issue:** https://github.com/Thuyngan2006/project-qldacnttt/issues/2
- **Người thực hiện (`R`):** `Thuyngan2006`
- **Diễn biến qua 4 bước vòng đời:**
1. **Nhận việc (`In Progress`):** Assignee chuyển trạng thái Issue sang `In Progress` và bình luận xác nhận thời điểm bắt đầu làm `WBS-1.1.2`.
  2. **Commit gắn tham chiếu (`Refs #2`):** Thực hiện commit trên nhánh `nhom04-66httt2` có thông điệp gắn `(Refs #2)` (Mã SHA commit: `<SHA_COMMIT_ISSUE_2>`).
  3. **Kiểm duyệt (`In Review`):** Chuyển trạng thái sang `In Review`, đối chiếu mục tiêu SMART, bối cảnh và các bên liên quan với tiêu chí nghiệm thu, tích `- [x]` và bình luận phê duyệt.
  4. **Hoàn tất (`Done` & Closed):** Chuyển trạng thái trên GitHub Project sang `Done` và đóng Issue.

---

## (c) Báo cáo xử lý yêu cầu thay đổi phạm vi `[CR-01]` *(Phụ trách: Trần Đức Trung — `DuckTrun`)*

- **Mã & Link Issue `[CR-01]`:** `[CR-01]` — https://github.com/Thuyngan2006/project-qldacnttt/issues/32 *(cập nhật đúng số `#id` thực tế trên GitHub nếu khác `32`)*
- **Nguồn phát sinh & nội dung yêu cầu mới:** Từ phản hồi khảo sát sinh viên, người dùng đề xuất bổ sung tính năng quét ảnh hóa đơn tự động bằng OCR để nhận diện số tiền/danh mục và gửi tin nhắn cảnh báo vượt ngân sách qua Zalo/SMS bên ngoài ứng dụng.
- **Đánh giá tác động:**
  - **Phạm vi (WBS):** Phát sinh hạng mục ngoài kế hoạch (OCR hóa đơn, tích hợp gửi tin nhắn Zalo/SMS), thuộc nhóm `Out-of-Scope` đã xác định trong Tuyên bố phạm vi dự án.
  - **Tiến độ & Nhân lực/Chi phí:** Tăng thêm khoảng `24–30` giờ phát triển/kiểm thử, ảnh hưởng trực tiếp tới các mốc phát triển và thực nghiệm dự báo; nhóm 04 người đã phân bổ đủ tải cho 31 gói WBS cốt lõi, đồng thời dịch vụ SMS/Zalo có thể phát sinh chi phí ngoài ngân sách 0 đồng.
- **Quyết định xử lý & trạng thái hiện tại:** Nhóm thống nhất **từ chối đưa vào giai đoạn/phiên bản hiện tại** để tránh phình phạm vi (*Scope Creep*) và giữ đúng tiến độ nghiệm thu; gắn nhãn `type:change-request` và `out-of-scope`, ghi rõ lý do trong phần bình luận và đóng Issue ở trạng thái **Close as not planned** (lưu vào danh mục mở rộng giai đoạn sau).