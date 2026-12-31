---
title: "Blog 1"
date: 2026-12-02
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Cấu hình Docker Compose Production với Caddy HTTPS & SSE Streaming cho Project V

Khi chuyển **Project V** từ môi trường phát triển cục bộ sang cấu hình production đóng gói bằng Docker (`WCM-55`, PR #40), một trong những yêu cầu quan trọng là bật HTTPS bảo mật mà vẫn giữ cho luồng phản hồi AI thời gian thực (Server-Sent Events – SSE) không bị trễ hay gián đoạn.

### Các điểm chính

- **Tách riêng Production Profile:** Sử dụng `docker-compose.prod.yml`, `client/Dockerfile.prod` và `.env.prod.example` tách biệt hoàn toàn với môi trường local để tránh rò rỉ biến môi trường hoặc công cụ debug.
- **HTTPS tự động với Caddy 2:** Đặt Caddy làm reverse proxy phía trước API và giao diện web tĩnh để tự động quản lý TLS/HTTPS và phục vụ qua HTTP/2 với cấu hình gọn nhẹ.
- **Định tuyến SSE không bị buffer:** Thêm `flush_interval -1` cho route `/api/*` trên Caddy để các token phản hồi từ AI được đẩy thẳng tới trình duyệt ngay lập tức.
- **Tăng cường bảo mật mặc định:** Bật cookie `HttpOnly; Secure`, giới hạn CORS nghiêm ngặt, thêm security headers, thiết lập healthcheck cho cả `postgres`, `api`, `web` và cô lập database trong mạng Docker nội bộ.

Cấu hình này đã được kiểm thử thực tế trên máy cục bộ với phản hồi `HTTP/2 200` tại `/` và `/api/health`, tạo nền tảng sẵn sàng cho việc triển khai lên môi trường staging và cloud.