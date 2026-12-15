# TMS - Hệ thống Quản lý Đào tạo (ICTU)

Repository quản lý yêu cầu cho dự án TMS, thực hành Chương 5 (Công cụ hỗ trợ quản lý yêu cầu) - môn Phân tích và Quản lý Yêu cầu (AMS331).

## Thông tin dự án

- **Sinh viên thực hiện:** Quyen2496 (điền họ tên và MSSV của bạn)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)
- **Công cụ RM:** GitHub Issues & Projects, GitHub Actions
- **Kanban Board:** https://github.com/users/Quyen2496/projects/1

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu

| Tầng | Cách biểu diễn trên GitHub | Ví dụ |
|---|---|---|
| NEED | Issue (label `feature`, `NEED-xx`) kèm milestone | #1 NEED-01, #2 NEED-02 |
| FEAT | Issue dùng template Feature Request (label `feature`) | #3 FEAT-01, #4 FEAT-02, #5 FEAT-03 |
| UC | Issue dùng template User Story (label `use-case`) | #6 UC-DK-01, #7 UC-DK-02, #8 UC-DK-03 |
| SUPL | Issue label `non-functional` + `FURPS-x` | (chưa tạo trong bài thực hành này) |

### Labels

| Nhóm | Labels |
|---|---|
| Loại yêu cầu | `feature`, `use-case`, `non-functional`, `bug`, `change-request` |
| NEED | `NEED-01`, `NEED-02`, `NEED-03` |
| Ưu tiên | `P0-Critical`, `P1-High`, `P2-Medium`, `P3-Low` |
| Trạng thái | `needs-analysis`, `ready-for-dev`, `in-progress`, `blocked` |
| FURPS+ | `FURPS-F`, `FURPS-U`, `FURPS-R`, `FURPS-P`, `FURPS-S` |

### Milestones (baseline theo phase)

| Milestone | Thời gian | Nội dung |
|---|---|---|
| Phase 1 - MVP | Tháng 1-4 | NEED-01, FEAT-01, FEAT-02 |
| Phase 2 - Enhanced | Tháng 5-8 | NEED-02, FEAT-03 |
| Phase 3 - Advanced | Tháng 9-12 | NEED-03 |

### Vòng đời yêu cầu (cột trên Project board)

| Cột | Ý nghĩa |
|---|---|
| Backlog | Chưa được ưu tiên cho sprint hiện tại |
| In Analysis | BA đang phân tích, viết acceptance criteria |
| Specified | Đã đặc tả đầy đủ, sẵn sàng cho dev |
| In Development | Developer đang code |
| In Review | QA đang test, PR đang review |
| Done | Đã hoàn thành, đã merge |

### Issue Templates

Nằm trong `.github/ISSUE_TEMPLATE/`: `feature-request.md`, `user-story.md`, `bug-report.md`, `change-request.md`, `config.yml`.

### Traceability

- Epic NEED chứa task list liên kết đến FEAT con (ví dụ #1 -> #3, #4).
- Epic FEAT chứa task list liên kết đến UC con (ví dụ #3 -> #6, #7, #8).
- Mỗi UC ghi `FEAT ID: FEAT-xx (#n)` để truy vết về FEAT cha.
- Mỗi Pull Request phải mention ít nhất 1 issue (`Closes #n`).

### Tự động hóa

| Cơ chế | Mô tả |
|---|---|
| Project workflow: Auto-add to project | Issue có label `use-case` tự động vào board |
| Project workflow: Item closed | Issue đóng thì Status chuyển sang Done |
| Project workflow: Item reopened | Issue mở lại thì Status về In Analysis |
| GitHub Actions: `check-traceability.yml` | Mỗi sáng thứ Hai (và chạy tay được), liệt kê UC chưa liên kết FEAT |

## Nhật ký sự cố

1. **Template không hiện ở trang New issue.** Các file template tạo từ web bị nghi chứa ký tự ẩn khi copy từ PDF. Cách xử lý: ghi lại bằng PowerShell ở dạng UTF-8 không BOM (`Save-NoBom`). Lần commit đầu thất bại vì Git chưa có `user.name` và `user.email`, nên `git push` báo `Everything up-to-date` và GitHub chưa nhận file. Sau khi cấu hình danh tính và commit lại, 4 template đã hiện đúng.
2. **Trùng project.** Có 3 project (1 cái đặt tên đúng, 2 cái "untitled"). Đã xóa 2 project trống, giữ project số 1 chứa 8 issue và đổi tên.
3. **Board còn cột Todo.** Các issue cũ giữ Status "Todo" sau khi đổi option. Đã sắp lại thứ tự 6 option trong Settings và gán Status cho 8 issue bằng GitHub CLI.
4. **Lệnh `--jq` lỗi trên Windows PowerShell 5.1** do dấu nháy kép. Đã chuyển sang `ConvertFrom-Json` trong PowerShell.
5. **Workflow Check Traceability.** Bản mẫu trong bài giảng kiểm tra chuỗi `FEAT ID:` vốn luôn có sẵn trong template nên không bao giờ phát hiện GAP. Đã sửa thành kiểm tra `FEAT ID: FEAT-<số>`, đồng thời thêm `--state open` và `--limit 200`.

## Lịch sử

Xem tab **Commits** để thấy toàn bộ quá trình, gồm cả các commit đầu tiên và commit sửa lỗi template.