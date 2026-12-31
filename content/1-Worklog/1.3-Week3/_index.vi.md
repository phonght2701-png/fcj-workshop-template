---
title: "Worklog Tuần 3"
date: 2026-12-02
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

- Xây dựng cấu hình Docker Compose dành riêng cho môi trường production của Project V.
- Cấu hình HTTPS/TLS và reverse proxy bằng Caddy.
- Tăng cường bảo mật mặc định, cô lập mạng database và thiết lập healthcheck cho toàn bộ dịch vụ.

### Các công việc đã triển khai trong tuần này:

| STT | Mã Ticket | Công việc | Ngày bắt đầu | Ngày hoàn thành | PR |
| --- | --- | --- | --- | --- | --- |
| 1 | **WCM-55** | Tạo Production Docker Profile (`docker-compose.prod.yml`, `client/Dockerfile.prod`, `.env.prod.example`) | 02/12/2026 | 02/12/2026 | PR #40 |
| 2 | **WCM-55** | Cấu hình Caddy 2 reverse proxy với HTTPS/TLS tự động, HTTP/2 và định tuyến SSE `/api/*` (`flush_interval -1`) | 02/12/2026 | 02/12/2026 | PR #40 |
| 3 | **WCM-55** | Áp dụng chuẩn bảo mật production (`HttpOnly; Secure` cookie, CORS nghiêm ngặt, security headers, mạng nội bộ DB, healthchecks) | 02/12/2026 | 02/12/2026 | PR #40 |

### Kết quả đạt được tuần 3:

- Hoàn thành **Production Docker Profile & HTTPS Reverse Proxy (`WCM-55`, PR #40)** sẵn sàng triển khai lên môi trường staging/production.
- Thiết lập thành công **Caddy 2** hỗ trợ HTTPS tự động, HTTP/2 và streaming phản hồi AI qua Server-Sent Events (SSE) ổn định.
- Kiểm thử thành công bản chạy HTTPS cục bộ (`HTTP/2 200` trên `/` và `/api/health`) với đầy đủ healthcheck cho `postgres`, `api` và `web`.