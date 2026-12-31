---
title: "Nạp Secrets vào SSM Parameter Store"
date: 2026-12-30
weight: 1
chapter: false
pre: " <b> 5.3.1 </b> "
---

#### Chuẩn bị biến cấu hình và Nạp Runtime Secrets

1. Từ thư mục gốc của kho mã nguồn **Project V**, sao chép **infra/terraform.tfvars.example** sang **infra/terraform.tfvars** rồi điền thông số triển khai của bạn:

```powershell
Copy-Item infra/terraform.tfvars.example infra/terraform.tfvars
```

+ Điền một tên **Amazon S3** bucket viết thường, duy nhất trên toàn cầu cho Knowledge Vault.
+ Đặt tên tài khoản quản trị **PostgreSQL** và mật khẩu đủ mạnh cho Amazon RDS.
+ Giữ các cờ public-launch tùy chọn (**enable_elastic_ip**, **custom_domain** và **production_mode**) ở giá trị false để hệ thống ở chế độ demo có thể xóa sạch về $0.00.

{{% notice note %}}
Luôn nạp **SSM Parameter Store** trước khi chạy **terraform apply**. Trong lần khởi động đầu tiên, EC2 cloud-init sẽ chạy **sync-and-up.sh** để kéo toàn bộ tham số dưới /project-v/prod/* trực tiếp từ Parameter Store. Nếu các khóa này chưa có sẵn trên SSM khi máy chủ bật lên, script khởi tạo sẽ không tạo được tệp môi trường chạy và các container không thể khởi động.
{{% /notice %}}

2. Chạy **seed-ssm.ps1** từ thư mục gốc của dự án bằng profile **project-v-cli**:

```powershell
$env:AWS_PROFILE = "project-v-cli"
.\seed-ssm.ps1
```

+ **AWS Systems Manager Parameter Store** mã hóa toàn bộ tham số SecureString khi lưu trữ bằng khóa KMS do AWS quản lý (**alias/aws/ssm**).
+ Script cũng tự sinh một chuỗi hex dài 64 ký tự cho **LOCAL_KMS_KEY**, được backend dùng để bọc khóa LLM API (BYOK) của người dùng trước khi lưu vào PostgreSQL.

3. Xác nhận danh sách tên tham số đã có mặt dưới **/project-v/prod** mà không in giá trị đã giải mã ra màn hình terminal:

```powershell
aws ssm get-parameters-by-path --path /project-v/prod --region ap-southeast-1 --profile project-v-cli --query Parameters[].Name
```

+ Bạn cũng có thể mở bảng điều khiển **AWS Systems Manager** tại **ap-southeast-1**, chọn **Parameter Store** ở thanh điều hướng bên trái và kiểm tra các mục /project-v/prod/* hiển thị với kiểu **SecureString**.

> **Vị trí ảnh chụp màn hình:** Bổ sung ảnh chụp danh sách AWS Systems Manager Parameter Store tại ap-southeast-1 hiển thị tên các tham số SecureString dưới /project-v/prod/*. Không bấm Show decrypted value trước khi chụp màn hình.
