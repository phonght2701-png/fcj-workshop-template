---
title: "Cấu hình Secrets và Khởi tạo Hạ tầng"
date: 2026-12-30
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

#### Nạp Secrets tự động và Khởi tạo Hạ tầng bằng Terraform

Quá trình triển khai Project V tại **Asia Pacific Singapore (ap-southeast-1)** tách gọn thành hai bước. Đầu tiên, bạn đẩy toàn bộ runtime secrets đã mã hóa lên **AWS Systems Manager Parameter Store** để không bao giờ đưa tệp .env dạng văn bản thuần vào Git. Tiếp theo, bạn chạy **Terraform** trong thư mục **infra** để dựng lặp lại toàn bộ hạ tầng tính toán, cơ sở dữ liệu, lưu trữ, IAM và ghi log.

#### Nội dung

- [Nạp Secrets vào SSM Parameter Store](5.3.1-create-gwe/)
- [Khởi tạo Hạ tầng AWS với Terraform](5.3.2-test-gwe/)
