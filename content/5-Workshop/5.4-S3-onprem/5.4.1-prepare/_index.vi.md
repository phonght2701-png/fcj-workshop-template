---
title: "Kiểm tra Ứng dụng HTTPS Trực tiếp"
date: 2026-12-30
weight: 1
chapter: false
pre: " <b> 5.4.1 </b> "
---

Ngay sau khi **terraform apply** kết thúc, EC2 cloud-init sẽ chạy nền **sync-and-up.sh** để đưa toàn bộ ứng dụng lên mạng:

+ Kéo các ảnh dựng sẵn **project-v-web** và **project-v-api** từ GitHub Container Registry (GHCR).
+ Chạy các bản SQL migration 001 đến 004 trên Amazon RDS nội bộ thông qua **project_v_migrate**.
+ Khởi chạy **Caddy** để tự động xin chứng chỉ TLS Let's Encrypt cho địa chỉ công khai của bạn.

#### Mở điểm truy cập HTTPS

1. Lấy giá trị **app_url** đã in ra ở cuối Phần 5.3.2. Ở chế độ demo mặc định, Caddy phục vụ Project V qua một tên miền HTTPS dạng **sslip.io** gắn theo địa chỉ IP.
2. Mở địa chỉ đó trên trình duyệt và kiểm tra biểu tượng ổ khóa trên thanh địa chỉ. Bạn sẽ thấy chứng chỉ Let's Encrypt hợp lệ kèm giao thức HTTP/3 (QUIC) hoạt động trên cổng UDP 443.
3. Nếu trình duyệt báo từ chối kết nối hoặc chưa hoàn tất bắt tay TLS ở lần mở đầu tiên, hãy đợi thêm 1 đến 2 phút để cloud-init và Caddy khởi động xong rồi tải lại trang.

#### Kiểm thử nhanh các luồng cốt lõi của ứng dụng

1. Xác nhận giao diện React Chat Arena tải lên trọn vẹn từ **project-v-web** mà không có lỗi console hay thiếu tài nguyên tĩnh.
2. Kiểm tra các tuyến API health và xác thực từ backend phản hồi bình thường qua reverse proxy của Caddy trỏ vào **project-v-api**.
3. Nếu muốn kiểm chứng trọn chu trình, hãy đăng nhập và gửi thử một câu lệnh tới **Gemini**, **Groq** hoặc **OpenRouter** bằng khóa BYOK của riêng bạn, hoặc tải thử một tài liệu nhỏ vào **Knowledge Vault** để xác nhận chỉ mục Amazon RDS pgvector và lưu trữ Amazon S3 riêng tư phối hợp đúng.

> **Vị trí ảnh chụp màn hình:** Bổ sung ảnh chụp trình duyệt đang mở ứng dụng Project V qua HTTPS, hiển thị rõ biểu tượng ổ khóa TLS hợp lệ và địa chỉ sslip.io trên thanh URL.
