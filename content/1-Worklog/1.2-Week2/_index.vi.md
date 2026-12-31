---
title: "Worklog Tuần 2"
date: 2026-11-17
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

- Triển khai bản migration `pending_actions` phục vụ cơ chế phê duyệt (HITL).
- Đóng gói môi trường phát triển cục bộ bằng Docker Compose với PostgreSQL (`pgvector`).
- Xây dựng API xác thực (Auth) và đăng nhập demo nhanh (1-Click Demo Login).
- Lên kế hoạch chuẩn hóa mã nguồn và trình chạy kiểm thử thống nhất.

### Các công việc đã triển khai trong tuần này:

| STT | Mã Ticket | Công việc | Ngày bắt đầu | Ngày hoàn thành | PR |
| --- | --- | --- | --- | --- | --- |
| 1 | **WCM-24** | Migration 005 – Tạo bảng `pending_actions` | 17/11/2026 | 17/11/2026 | PR #5 |
| 2 | **WCM-25** | Docker Compose Local Stack (`postgres` `pgvector`, API, Web) | 17/11/2026 | 17/11/2026 | PR #6 |
| 3 | **WCM-43** | Auth & 1-Click Demo Login API (`POST`) | 25/11/2026 | 25/11/2026 | PR #15 |
| 4 | **WCM-48** | *(Backlog)* Dọn dẹp repo, Unified Test Runner | 25/11/2026 | Backlog | PR #16 |

### Kết quả đạt được tuần 2:

- Hoàn thành **Migration 005 (`WCM-24`, PR #5)** cho bảng `pending_actions`.
- Thiết lập thành công **Docker Compose Local Stack (`WCM-25`, PR #6)** giúp chạy đồng bộ database `pgvector`, backend API và frontend.
- Hoàn thiện **Auth & 1-Click Demo Login API (`WCM-43`, PR #15)** phục vụ đăng nhập và trải nghiệm demo nhanh.
- Lên khung công việc **Repo Hygiene & Unified Test Runner (`WCM-48`, PR #16)** để tiếp tục chuẩn hóa trong các tuần sau.