---
title: "Kiểm tra Triển khai và Vận hành Zero-SSH"
date: 2026-12-30
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

#### Tổng quan

Sau khi Terraform khởi tạo xong hạ tầng tại **ap-southeast-1**, bạn sẽ thực hiện bốn bước kiểm tra để xác nhận ứng dụng đang chạy ổn định và xem cách vận hành hằng ngày mà không dùng SSH:

+ Truy cập ứng dụng qua HTTPS công khai với **Caddy** tự động xử lý chứng chỉ Let's Encrypt.
+ Kiểm tra máy chủ Amazon EC2 và các container Docker thông qua **AWS Systems Manager Session Manager** — không mở cổng 22, không cần bastion host và không dùng SSH key.
+ Kiểm tra container logs dạng JSON tập trung trong **Amazon CloudWatch Logs** tại nhóm **/project-v/prod**.
+ Điểm qua các tùy chọn nâng cấp cho bản public launch: Elastic IP tĩnh, custom domain, sao lưu RDS kèm bảo vệ xóa, và triển khai tự động qua **GitHub Actions OIDC**.

#### Nội dung

- [Kiểm tra Ứng dụng HTTPS Trực tiếp](5.4.1-prepare/)
- [Kiểm tra EC2 bằng SSM Session Manager](5.4.2-create-interface-enpoint/)
- [Kiểm tra Container Logs trên CloudWatch](5.4.3-test-endpoint/)
- [Tùy chọn Public Launch và OIDC CD](5.4.4-dns-simulation/)
