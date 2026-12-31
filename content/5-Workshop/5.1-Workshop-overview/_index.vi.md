---
title: "Giới thiệu"
date: 2026-12-30
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

#### Project V và Mô hình Triển khai Zero-SSH trên AWS

**Project V** là không gian làm việc điều phối AI kiêm Retrieval-Augmented Generation (RAG) có thể tự host, kết nối bốn thành phần chính chạy cùng nhau tại Singapore (ap-southeast-1):

+ Giao diện frontend React/Vite (**project-v-web**) cung cấp màn hình Chat Arena đa nhà cung cấp và khu vực quản lý Knowledge Vault.
+ Backend Node.js/Express (**project-v-api**) xử lý xác thực, định tuyến đa LLM theo thứ tự ưu tiên, lưu chuyển trạng thái LangGraph, phát luồng phản hồi qua Server-Sent Events (SSE) và chạy tác vụ tạo vector embedding cho tài liệu.
+ **PostgreSQL 16 tích hợp pgvector** trên **Amazon RDS** đặt bên trong ranh giới VPC nội bộ để lưu dữ liệu quan hệ, bảng trạng thái LangGraph, telemetry logs và vector embedding mà không mở cổng 5432 ra internet.
+ Một bucket **Amazon S3** Knowledge Vault nội bộ lưu tài liệu nguồn tải lên với mã hóa phía máy chủ AES256, quyền sở hữu BucketOwnerEnforced và chặn hoàn toàn truy cập công khai.

Nếu dựng hệ thống này bằng cách bấm tay trên AWS Console và quản trị máy chủ qua cổng SSH 22, bạn rất dễ gặp sai lệch cấu hình, lộ tệp .env, hở cổng SSH ra internet và quên tắt tài nguyên gây tốn phí qua đêm. Kết hợp **Terraform**, **AWS Systems Manager (SSM)** và **Caddy** giải quyết gọn các rủi ro đó: Terraform tạo và xóa hạ tầng nhất quán ở mọi lần chạy, Session Manager cung cấp phiên shell có ghi nhật ký kiểm toán khi cổng 22 đóng kín, Caddy tự động cấp chứng chỉ TLS Let's Encrypt, và máy chủ EC2 tự kéo secrets đã mã hóa từ SSM Parameter Store lúc khởi động nhờ IAM instance profile không khóa tĩnh.

#### Tổng quan bài thực hành

Trong các phần tiếp theo của bài lab, bạn sẽ thực hành trực tiếp bốn kỹ thuật vận hành cốt lõi trên AWS:

+ Giữ mật khẩu cơ sở dữ liệu, khóa JWT, cấu hình OAuth và khóa mã hóa ra khỏi Git bằng cách lưu chúng dưới /project-v/prod/* trong **SSM Parameter Store** ở dạng SecureString có mã hóa.
+ Khởi tạo toàn bộ hạ tầng **ap-southeast-1** bằng Terraform — gồm Amazon EC2 cài Docker Engine và Caddy, Amazon RDS PostgreSQL 16 có pgvector nội bộ, bucket Amazon S3 riêng tư, IAM role phân quyền tối thiểu, Security Group và Amazon CloudWatch Logs.
+ Vận hành hằng ngày hoàn toàn không dùng SSH bằng cách kết nối qua **SSM Session Manager** hoặc **Run Command**, đồng thời theo dõi container logs tập trung trên **Amazon CloudWatch Logs** dưới nhóm /project-v/prod.
+ Kiểm soát chi phí chủ động: chạy hệ thống RAG có HTTPS liên tục 24/7 tiêu tốn khoảng $36/tháng trước tín dụng Free Tier, còn chạy **terraform destroy** giữa các buổi demo sẽ đưa chi phí tính toán, cơ sở dữ liệu và IPv4 theo giờ về $0.00/tháng.

#### Sơ đồ kiến trúc

![Kiến trúc Giải pháp AWS của Project V](/fcaj-internship-report/images/project-v-architecture.png)

*Kiến trúc Giải pháp AWS của Project V tại ap-southeast-1 (Singapore) — ngăn xếp zero-SSH quản lý bằng Terraform gồm Amazon EC2 (Caddy HTTPS), Amazon RDS PostgreSQL 16 (pgvector) nội bộ, S3 Knowledge Vault, SSM, Amazon CloudWatch Logs và GitHub Actions OIDC tùy chọn.*

#### Lộ trình thực hành

| Phần | Tiêu đề | Trọng tâm | Thời lượng dự kiến |
| --- | --- | --- | --- |
| 5.2 | Các bước chuẩn bị | Cài đặt công cụ cục bộ, gắn IAM policy cho deployer và cấu hình AWS CLI tại ap-southeast-1 | 5 phút |
| 5.3 | Cấu hình Secrets và Khởi tạo Hạ tầng | Nạp tham số SSM SecureString, điền terraform.tfvars và chạy terraform apply | 10 phút |
| 5.4 | Kiểm tra Triển khai và Vận hành Zero-SSH | Kiểm tra HTTPS tự động, xem CloudWatch Logs và kết nối EC2 qua SSM Session Manager | 10 phút |
| 5.5 | Rà soát Bảo mật và Chính sách Least-Privilege | Kiểm tra phạm vi EC2 IAM role, bắt buộc IMDSv2, nối chuỗi Security Group cho RDS và quyền riêng tư S3 | 5 phút |
| 5.6 | Dọn dẹp tài nguyên | Xóa toàn bộ tài nguyên do Terraform quản lý và xác nhận trạng thái nhàn rỗi $0.00/tháng | 5 phút |
