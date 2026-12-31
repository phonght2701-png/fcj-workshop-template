---
title: "Khởi tạo Hạ tầng AWS với Terraform"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 5.3.2 </b> "
---

#### Khởi tạo và Kiểm tra cú pháp Terraform

1. Mở terminal và di chuyển vào thư mục **infra** bên trong kho mã nguồn **Project V**.
2. Chạy **terraform init** để tải provider **hashicorp/aws**, sau đó chạy **terraform validate** để kiểm tra cấu hình trước khi tác động lên AWS:

```powershell
cd infra
$env:AWS_PROFILE = "project-v-cli"
terraform init
terraform validate
```

+ Xác nhận Terraform báo cấu hình hợp lệ trước khi đi tiếp.

#### Xem trước và Áp dụng Ngăn xếp hạ tầng

1. Chạy **terraform plan** để rà soát từng tài nguyên Terraform chuẩn bị khởi tạo tại **ap-southeast-1**:

```powershell
terraform plan
```

+ **Tính toán (Compute):** Một máy chủ **Amazon EC2 t3.micro** chạy Ubuntu 24.04 LTS (bắt buộc IMDSv2, ổ gốc EBS gp3 20 GB có mã hóa) cài sẵn Docker Engine và Caddy.
+ **Cơ sở dữ liệu (Database):** Một **Amazon RDS PostgreSQL 16** (**db.t4g.micro**) nội bộ tích hợp pgvector, 20 GB lưu trữ gp3 mã hóa và **publicly_accessible** đặt bằng false.
+ **Lưu trữ và Nhật ký (Storage & Logs):** Một bucket **S3 Knowledge Vault** riêng tư (mã hóa AES256, BucketOwnerEnforced, chặn toàn bộ truy cập công khai) cùng CloudWatch Log Group **/project-v/prod** có thời gian lưu giữ 7 ngày.
+ **Bảo mật (Security):** IAM instance profile phân quyền tối thiểu **ProjectV-EC2-Role** đi kèm các Security Group đóng kín cổng SSH 22 và chỉ cho phép lưu lượng cổng RDS 5432 đi từ Security Group của EC2.

2. Áp dụng bản kế hoạch và nhập **yes** khi Terraform yêu cầu xác nhận:

```powershell
terraform apply
```

{{% notice info %}}
Quá trình khởi tạo mất khoảng 5 đến 8 phút, phần lớn thời gian dùng để chờ Amazon RDS hoàn tất khởi chạy. Sau khi **terraform apply** kết thúc, hãy chờ thêm 2 đến 3 phút để EC2 cloud-init chạy xong **sync-and-up.sh**, kéo ảnh container từ GHCR, áp dụng các bản SQL migration 001 đến 004 và xin chứng chỉ TLS Let's Encrypt qua Caddy.
{{% /notice %}}

#### Kiểm tra các giá trị đầu ra của Terraform

1. Khi **terraform apply** hoàn tất, lưu lại bốn giá trị đầu ra in ở cuối màn hình terminal:
+ **app_url:** Địa chỉ HTTPS trực tiếp (tự động dùng tên miền sslip.io ở chế độ demo).
+ **ec2_public_ip:** Địa chỉ public IPv4 gắn cho máy chủ EC2.
+ **rds_endpoint:** Tên máy chủ PostgreSQL 16 nội bộ bên trong VPC.
+ **s3_bucket_name:** Tên bucket Knowledge Vault duy nhất toàn cầu do Terraform tạo ra.

2. Nếu sau này bạn tùy chỉnh cấu hình mã hóa, lưu ý một chi tiết đã kiểm chứng trong buổi diễn tập thực tế: biến **kms_key_arn** trong **infra/ec2.tf** được kiểm tra an toàn với giá trị null để khi bỏ trống, hệ thống dùng khóa SSM mặc định do AWS quản lý mà không gặp lỗi template của Terraform.

> **Vị trí ảnh chụp màn hình:** Bổ sung ảnh chụp terminal hiển thị kết quả terraform apply hoàn tất kèm các giá trị đầu ra app_url, ec2_public_ip, rds_endpoint và s3_bucket_name.

#### Tóm tắt phần

Bạn đã nạp các runtime secrets của Project V vào **SSM Parameter Store** dưới dạng SecureString có mã hóa và khởi tạo trọn bộ hạ tầng tại **ap-southeast-1** bằng **Terraform**. Máy chủ tính toán, cơ sở dữ liệu RDS PostgreSQL nội bộ, S3 Knowledge Vault và CloudWatch Log Group hiện đã hoạt động phía sau các Security Group khóa chặt với cổng SSH 22 đóng. Ở Phần 5.4, chúng ta sẽ kiểm tra ứng dụng HTTPS trực tiếp, mở phiên Session Manager và xem container logs trên CloudWatch.
