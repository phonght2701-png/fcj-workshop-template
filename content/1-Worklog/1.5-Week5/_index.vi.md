---
title: "Worklog Tuần 5"
date: 2026-12-29
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

- Triển khai nhánh `main` mới nhất của Project V trên máy cục bộ bằng Docker Compose và thực hiện kiểm thử E2E / UAT.
- Tổng hợp và báo cáo kết quả UAT (lỗi provider, lỗi state machine HITL, lỗi giao diện responsive).
- Thiết lập và xuất bản trang báo cáo thực tập cá nhân bằng Hugo trên GitHub Pages.

### Các công việc đã triển khai trong tuần này:

| STT | Công việc / Ticket | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | **Docker Build & Deploy** | Kéo nhánh `main` mới nhất của `LuisLuu/WCMIH_AWS_I` và chạy 3 container (`api`, `web`, `db` tại `:3001`, `:5174`, `:5432`) | 29/12/2026 | 29/12/2026 | Tất cả dịch vụ `Healthy`/`Running` |
| 2 | **UAT (`WCM-87`)** | Kiểm thử chấp nhận người dùng (E2E/UAT) cho các luồng chat AI, HITL và giao diện responsive | 30/12/2026 | 30/12/2026 | Đã tổng hợp danh sách lỗi |
| 3 | **Documentation Pack** | Tích hợp gói tài liệu chung `project-v-shared-pack.zip` (Proposal, Workshop, Kiến trúc & Ngân sách) vào template Hugo | 31/12/2026 | 31/12/2026 | 31 file dùng chung |
| 4 | **Internship Report Site** | Fork, clone và cập nhật `fcj-workshop-template` với Worklog Tuần 1–5, sẵn sàng xuất bản lên GitHub Pages | 31/12/2026 | 31/12/2026 | `phonght2701-png/fcj-workshop-template` |

### Kết quả đạt được tuần 5:

- Build và chạy ổn định toàn bộ hệ thống Project V (`api`, `web`, `db`) từ nhánh `main` mới nhất.
- Hoàn tất **UAT (`WCM-87`)** và ghi nhận đầy đủ các lỗi liên quan đến provider, state machine HITL và hiển thị responsive.
- Hoàn thiện tích hợp gói tài liệu chung (`project-v-shared-pack.zip`) cùng toàn bộ **Worklog Tuần 1–5** lên trang báo cáo thực tập cá nhân.