# NHIỆM VỤ 01 (TASK 01): XÁC ĐỊNH PHẠM VI DỰ ÁN TỪ ĐỀ TÀI NCKH

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Môi trường thực hiện:** Thực hiện trực tiếp trên **kho Fork và nhánh riêng hiện có của nhóm** (`<ten-nhom>-<ten-lop>`), không tạo kho Fork mới.
- **Yêu cầu cốt lõi:** 100% thành viên trong nhóm phải tham gia thực hiện, tự tạo tệp phần việc được phân công và thực hiện `git commit`, `git push` bằng tài khoản GitHub cá nhân lên nhánh nhóm.

---

## Phần 1. Quy Chuẩn Cấu Trúc Thư Mục Trên Kho Fork Hiện Có

Để các dự án và bài tập tiếp theo trong học phần vẫn sử dụng chung kho Fork và nhánh nhóm hiện tại (không phải Fork lại), mỗi nhóm tổ chức thư mục con `projects/` ngay bên trong thư mục nhóm của mình:

```text
<ten-nhom>-<ten-lop>/
├── danhsachnhom.md                         # Bắt buộc cập nhật đầy đủ thông tin thật của tất cả thành viên
└── projects/                               # Ngăn chứa toàn bộ các dự án của học phần
    └── 01-nckh/                            # Dự án 01: Đề tài NCKH của nhóm
        └── 01-pham-vi-du-an/               # Thư mục nộp bài Nhiệm vụ 01
            ├── 01_tong_quan_va_muc_tieu.md
            ├── 02_tuyen_bo_pham_vi.md
            ├── 03_wbs_phan_ra_cong_viec.md
            ├── 04_raci_va_kiem_soat_pham_vi.md
            └── tai_lieu_nckh_goc/          # (Tùy chọn) Đề cương/bài báo NCKH đầu vào (PDF/DOCX)
```

**Lưu ý mở rộng về sau:** Khi giảng viên giao các dự án mới ở các buổi sau, nhóm chỉ cần bổ sung thư mục mới ngang hàng trong `projects/` (ví dụ: `projects/02-du-an-moi/`, `projects/03-do-an-cuoi-ky/`) trên cùng kho Fork và nhánh `<ten-nhom>-<ten-lop>`.

---

## Phần 2. Yêu Cầu Nội Dung Và Phân Công Thực Hiện (4 Tệp Độc Lập)

Nhóm trưởng phân công mỗi thành viên phụ trách trực tiếp ít nhất **01 tệp** trong thư mục `<ten-nhom>-<ten-lop>/projects/01-nckh/01-pham-vi-du-an/` để làm song song và tránh xung đột mã nguồn (merge conflict):

| STT | Tên tệp bắt buộc | Nội dung kỹ thuật cần xây dựng từ đề tài NCKH |
| :-: | :--- | :--- |
| 1 | `01_tong_quan_va_muc_tieu.md` | **Tổng quan & Mục tiêu dự án:** Tên đề tài NCKH, bối cảnh và bài toán thực tiễn cần giải quyết, mục tiêu dự án viết theo tiêu chí SMART (Specific, Measurable, Achievable, Relevant, Time-bound), sản phẩm cốt lõi dự kiến và danh sách các bên liên quan chính (Stakeholders). |
| 2 | `02_tuyen_bo_pham_vi.md` | **Tuyên bố phạm vi dự án (Project Scope Statement):** Danh mục sản phẩm bàn giao (Deliverables), tiêu chí nghiệm thu (Acceptance Criteria) cho từng sản phẩm, phân định tường minh **Trong phạm vi (In-Scope)** và **Ngoài phạm vi (Out-of-Scope)**, các giả định (Assumptions) và ràng buộc (Constraints về thời gian, nhân lực, công nghệ). |
| 3 | `03_wbs_phan_ra_cong_viec.md` | **Cấu trúc phân rã công việc (WBS):** Sơ đồ cây hoặc bảng phân rã công việc tối thiểu **3 cấp** (Cấp 1: Dự án -> Cấp 2: Giai đoạn/Hạng mục -> Cấp 3: Gói công việc - Work Packages) kèm bảng Từ điển WBS (Mã WBS, Tên gói công việc, Mô tả công việc, Đầu ra dự kiến). |
| 4 | `04_raci_va_kiem_soat_pham_vi.md` | **Phân công trách nhiệm & Kiểm soát phạm vi:** Ma trận trách nhiệm **RACI** (Responsible, Accountable, Consulted, Informed) ánh xạ từng thành viên trong nhóm với các gói công việc WBS ở tệp số 3; mô tả quy trình đề xuất, đánh giá tác động và phê duyệt thay đổi phạm vi (Change Request). |

*(Trường hợp nhóm có 5 thành viên: thành viên thứ 5 có thể tách riêng phần Quy trình kiểm soát thay đổi phạm vi thành tệp `05_kiem_soat_thay_doi_pham_vi.md` hoặc phụ trách biên soạn tài liệu đầu vào và hoàn thiện `danhsachnhom.md`.)*

---

## Phần 3. Quy Trình Thực Hiện Git Commit, Push Và Tiêu Chí Nghiệm Thu

### 3.1. Điều kiện tiên quyết trước khi làm bài
1. **Nhánh làm việc:** Kiểm tra tên nhánh phải đúng định dạng chữ thường `<ten-nhom>-<ten-lop>` (ví dụ: `nhom01-66httt1`, `nhom10-66httt1`; không viết hoa ký tự lớp). Tuyệt đối không commit vào `main`.
2. **Định danh Git cá nhân:** Mỗi thành viên thiết lập đúng họ tên thật và email trùng với tài khoản GitHub:
   ```bash
   git config --global user.name "Ho va Ten Sinh Vien"
   git config --global user.email "email_github@example.com"
   ```
3. **Hoàn thiện `danhsachnhom.md`:** Điền đầy đủ thông tin thực tế (tên đề tài, giảng viên hướng dẫn, họ tên, mã sinh viên, lớp sinh hoạt, vai trò, nhiệm vụ, tỷ lệ đóng góp, email); xóa toàn bộ nội dung giữ chỗ `[Nguyễn Văn A]`, `[Điền...]`, `[Cập nhật]`.

### 3.2. Các bước thực hiện commit và push trên kho Fork của nhóm
Mỗi thành viên tự thực hiện trên máy cá nhân đối với tệp mình được phân công:

```bash
# 1. Chuyển sang nhánh nhóm và kéo bản mới nhất từ kho Fork (origin)
git checkout <ten-nhom>-<ten-lop>
git pull origin <ten-nhom>-<ten-lop>

# 2. Tạo/chỉnh sửa tệp được phân công trong:
#    <ten-nhom>-<ten-lop>/projects/01-nckh/01-pham-vi-du-an/

# 3. Kiểm tra trạng thái tệp (100% tệp thay đổi phải nằm trong thư mục nhóm)
git status

# 4. Đưa đúng thư mục nhóm vào staging (không dùng git add . ở thư mục gốc)
git add <ten-nhom>-<ten-lop>/

# 5. Commit theo đúng cú pháp gắn mã [task01]
git commit -m "docs(<ten-nhom>-<ten-lop>): [task01] <mo-ta-phan-viec-da-lam>"

# 6. Đẩy lên nhánh nhóm trên kho Fork
git push origin <ten-nhom>-<ten-lop>
```

*Ví dụ thông điệp commit chuẩn:*
- `git commit -m "docs(nhom07-66httt1): [task01] hoan thien tong quan va muc tieu du an nckh"`
- `git commit -m "docs(nhom07-66httt1): [task01] bo sung tuyen bo pham vi in-scope va out-of-scope"`
- `git commit -m "docs(nhom07-66httt1): [task01] xay dung cay WBS 3 cap va tu dien WBS"`
- `git commit -m "docs(nhom07-66httt1): [task01] lap ma tran RACI va quy trinh kiem soat pham vi"`

*(Nếu bị từ chối push do thành viên khác vừa đẩy trước, chạy `git pull --rebase origin <ten-nhom>-<ten-lop>` rồi `git push` lại.)*

### 3.3. Tiêu chí kiểm tra và nghiệm thu Nhiệm vụ 01

| STT | Tiêu chí kiểm tra | Yêu cầu bắt buộc |
| :-: | :--- | :--- |
| 1 | Cấu trúc thư mục | Đúng đường dẫn `<ten-nhom>-<ten-lop>/projects/01-nckh/01-pham-vi-du-an/`, nhánh nhóm viết thường, không commit vào `main`. |
| 2 | Đầy đủ tài liệu | Có đủ 4 tệp nội dung phạm vi dự án và tệp `danhsachnhom.md` đã điền đầy đủ thông tin thật. |
| 3 | Tỷ lệ tham gia cá nhân | 100% thành viên có tên trong `danhsachnhom.md` phải có ít nhất **01 commit** hợp lệ gắn `[task01]` từ tài khoản GitHub cá nhân. |
| 4 | Chuẩn thông điệp commit | Tuân thủ cú pháp `docs(<ten-nhom>-<ten-lop>): [task01] <mo-ta>`. |
| 5 | Tính toàn vẹn kho | Không chỉnh sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...). |
