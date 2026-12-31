---
title: "Dọn dẹp tài nguyên"
date: 2026-12-30
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

Chúc mừng bạn đã triển khai, kiểm chứng và rà soát bảo mật thành công cho **Project V** tại vùng **Asia Pacific (Singapore) ap-southeast-1**! Xuyên suốt bài thực hành này, bạn đã áp dụng ba mô hình thực tế trên AWS:

+ Khởi tạo toàn bộ hạ tầng nhất quán bằng **Terraform** đồng thời giữ runtime secrets mã hóa trong **SSM Parameter Store** thay cho tệp .env văn bản thuần.
+ Vận hành hằng ngày theo chuẩn zero-SSH với **Caddy** tự động cấp HTTPS, **SSM Session Manager** và **CloudWatch Logs** lưu giữ 7 ngày.
+ Kiểm soát ngân sách bằng quy trình dọn dẹp lặp lại được, đưa chi phí đám mây nhàn rỗi về **$0.00/tháng** giữa các phiên demo.

#### Dọn dẹp tài nguyên về $0.00/Tháng

1. Tắt tính năng bảo vệ xóa cơ sở dữ liệu trước (bỏ qua bước này nếu bạn chỉ chạy chế độ demo mặc định):
+ Nếu bạn đã bật **production_mode** ở Phần 5.4.4, hãy đổi **production_mode** về lại **false** trong **infra/terraform.tfvars** và chạy **terraform apply** để bảo vệ xóa trên RDS không chặn quá trình xóa tài nguyên.

2. Làm rỗng bucket **Amazon S3 Knowledge Vault** nếu bạn có tải tài liệu thử nghiệm lên trong bước kiểm tra:
+ Terraform sẽ từ chối xóa một S3 bucket còn chứa đối tượng bên trong. Xóa các tệp thử nghiệm trước bằng AWS CLI:

```powershell
aws s3 rm s3://<your-bucket-name> --recursive --region ap-southeast-1 --profile project-v-cli
```

3. Xóa toàn bộ hạ tầng bằng **Terraform** từ thư mục **infra**, nhập **yes** khi được hỏi xác nhận:

```powershell
cd infra
$env:AWS_PROFILE = "project-v-cli"
terraform destroy
```

+ Chờ khoảng 3 đến 5 phút để Terraform gỡ bỏ EC2 instance, cơ sở dữ liệu RDS PostgreSQL, S3 bucket, các Security Group, IAM role, CloudWatch log group và Elastic IP (nếu có).

4. Kiểm tra lại trên **AWS Management Console** (**ap-southeast-1**) để chắc chắn không còn tài nguyên tính phí nào sót lại:
+ **Amazon EC2:** 0 instance đang chạy và 0 địa chỉ Elastic IP chưa gắn (một địa chỉ public IPv4 nhàn rỗi vẫn bị tính $0.005/giờ).
+ **Amazon RDS:** 0 DB instance đang hoạt động và không có manual snapshot ngoài ý muốn.
+ **Amazon S3:** Bucket Knowledge Vault không còn tồn tại.

{{% notice info %}}
Các tham số chuẩn dưới /project-v/prod/* trong **AWS Systems Manager Parameter Store** có chi phí **$0.00/tháng**, nên việc giữ lại chúng giúp lần dựng demo tiếp theo với **terraform apply** chạy ngay mà không cần chạy lại **seed-ssm.ps1**. Nếu bạn muốn đưa tài khoản AWS về trạng thái hoàn toàn trống, hãy xóa thủ công các tham số dưới /project-v/prod/* trong bảng điều khiển Parameter Store hoặc qua AWS CLI.
{{% /notice %}}

> **Vị trí ảnh chụp màn hình:** Bổ sung ảnh chụp terminal hiển thị terraform destroy hoàn tất với dòng Destroy complete, cùng ảnh màn hình EC2 và RDS trống sạch tại ap-southeast-1.
