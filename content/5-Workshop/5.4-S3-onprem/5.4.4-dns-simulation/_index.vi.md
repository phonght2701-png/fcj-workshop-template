---
title: "Tùy chọn Public Launch và OIDC CD"
date: 2026-12-30
weight: 4
chapter: false
pre: " <b> 5.4.4 </b> "
---

Với bài thực hành và các buổi demo ngắn, chế độ **sslip.io** mặc định giúp triển khai nhanh và dễ dọn dẹp. Khi bạn sẵn sàng đưa đúng bộ mã nguồn đó lên phiên bản public beta, ba cờ Terraform tùy chọn cùng **GitHub Actions OIDC** sẽ xử lý việc nâng cấp mà không phải sửa dòng mã ứng dụng nào.

#### Bật Elastic IP tĩnh và Custom Domain

1. Trong tệp **infra/terraform.tfvars**, bật **enable_elastic_ip** và trỏ **custom_domain** về tên miền riêng của bạn:

```hcl
enable_elastic_ip = true
custom_domain     = "app.example.com"
```

2. Chạy **terraform apply** để Terraform cấp phát một Elastic IP cố định và gắn vào máy chủ EC2.
3. Tạo một bản ghi DNS A trỏ tên miền của bạn về địa chỉ Elastic IP vừa cấp. Dùng Cloudflare Free DNS giữ chi phí DNS ở mức $0.00/tháng thay vì $0.50/tháng cho một Amazon Route 53 Hosted Zone. Ngay khi DNS lan truyền xong, Caddy tự nhận **custom_domain** và cấp chứng chỉ TLS Let's Encrypt cho tên miền đó.

#### Bật cơ chế bảo vệ cơ sở dữ liệu Production

1. Đặt **production_mode** thành **true** trong **infra/terraform.tfvars** rồi chạy **terraform apply**. Chỉ một cờ này sẽ kích hoạt sao lưu tự động 7 ngày trên Amazon RDS, chụp snapshot cuối cùng (**project-v-db-final-snapshot**) khi xóa và bật tính năng bảo vệ xóa cho RDS.

{{% notice note %}}
Lưu ý hai điểm vận hành quan trọng khi dùng các cờ public-launch. Thứ nhất, khi **production_mode** đang bật, tính năng bảo vệ xóa trên RDS sẽ chặn **terraform destroy** cho đến khi bạn đổi **production_mode** về lại false và chạy **terraform apply**. Thứ hai, nếu bạn dừng EC2 nhưng vẫn giữ một Elastic IP không gắn vào máy nào, AWS vẫn tính phí địa chỉ public IPv4 là $0.005/giờ (khoảng $3.65/tháng).
{{% /notice %}}

#### Tự động hóa phát hành Zero-SSH với GitHub Actions OIDC

1. Bật cờ tạo IAM role triển khai GitHub OIDC trong Terraform để AWS tin cậy trực tiếp kho GitHub của bạn — không bao giờ phải lưu khóa truy cập AWS tĩnh trong GitHub Secrets.
2. Mỗi khi bạn đẩy một release tag mới để xuất bản ảnh **project-v-api** và **project-v-web** cập nhật lên GHCR, workflow **deploy-aws.yml** sẽ đảm nhận IAM role liên kết đó rồi gửi lệnh qua **SSM Run Command** để chạy **/opt/project-v/sync-and-up.sh** trên máy chủ EC2.

Trong phần này, bạn đã kiểm tra truy cập HTTPS công khai qua Caddy, rà soát container đang chạy và tệp secrets qua SSM Session Manager khi cổng 22 đóng kín, xác nhận cơ chế ghi log tập trung 7 ngày trên Amazon CloudWatch Logs, đồng thời nắm rõ các cờ Terraform tùy chọn và luồng OIDC giúp chuyển bản demo thành hệ thống công khai chạy trên tên miền riêng.
