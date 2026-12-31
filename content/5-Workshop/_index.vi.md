---
title: "Workshop"
date: 2026-12-30
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# PROJECT V: TRIỂN KHAI AI ORCHESTRATOR VÀ RAG ZERO-SSH TRÊN AWS

#### Tổng quan

Trong bài thực hành này, bạn sẽ triển khai **Project V** — một không gian làm việc AI đóng gói bằng container gồm React/Vite, Node.js/Express, PostgreSQL 16 pgvector và Amazon S3 — tại vùng **Asia Pacific Singapore (ap-southeast-1)** bằng **Terraform** mà không mở cổng SSH.

Cùng một bộ mã Terraform hỗ trợ hai chế độ vận hành tùy theo thời gian bạn muốn giữ hệ thống chạy:

+ **Chế độ Demo theo nhu cầu (On-Demand Demo Mode):** Khởi tạo trọn bộ ngăn xếp HTTPS (Amazon EC2 chạy Caddy, Amazon RDS nội bộ, Amazon S3, SSM và Amazon CloudWatch Logs) bằng Terraform, rồi xóa sạch về $0.00/tháng khi kết thúc.
+ **Chế độ Public Launch (Public Launch Mode):** Bật các biến Terraform tùy chọn trên đúng bộ mã nguồn đó để gắn Elastic IP tĩnh, sử dụng custom domain, kích hoạt sao lưu RDS tự động 7 ngày, bật bảo vệ xóa và tích hợp triển khai tự động qua GitHub Actions OIDC.

#### Nội dung

1. [Giới thiệu](5.1-Workshop-overview)
2. [Các bước chuẩn bị](5.2-Prerequiste/)
3. [Cấu hình Secrets và Khởi tạo Hạ tầng](5.3-S3-vpc/)
4. [Kiểm tra Triển khai và Vận hành Zero-SSH](5.4-S3-onprem/)
5. [Rà soát Bảo mật và Chính sách Least-Privilege](5.5-Policy/)
6. [Dọn dẹp tài nguyên](5.6-Cleanup/)
