---
title: "Rà soát Bảo mật và Chính sách Least-Privilege"
date: 2026-12-30
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Project V giữ chặt thông tin xác thực lúc chạy và các ranh giới mạng mà không lưu khóa truy cập AWS tĩnh trên máy chủ hay mở cổng SSH 22. Thay vì cấp quyền rộng toàn tài khoản, máy chủ Amazon EC2 xác thực bằng chứng chỉ tạm thời từ instance profile, kết nối PostgreSQL hoàn toàn nội bộ trong VPC và từ chối mọi yêu cầu đọc metadata không có token.

Trong phần này, bạn sẽ rà soát EC2 instance profile không khóa tĩnh (**ProjectV-EC2-Role**), kiểm tra cơ chế nối chuỗi Security Group giữa EC2 và Amazon RDS, đồng thời xác nhận cấu hình gia cố metadata trên máy chủ.

#### Rà soát EC2 Instance Profile không khóa tĩnh

1. Mở bảng điều khiển **AWS IAM**, chọn **Roles** ở menu bên trái và mở **ProjectV-EC2-Role** (được gắn vào máy chủ EC2 qua instance profile).
2. Xem lại các policy đang gắn và xác nhận từng quyền đều bị giới hạn trong phạm vi tài nguyên của Project V thay vì dùng ký tự đại diện toàn tài khoản:
+ Quyền đọc **Systems Manager Parameter Store** chỉ giới hạn trong đường dẫn /project-v/prod/*. Vì Parameter Store mã hóa các tham số SecureString này khi lưu trữ bằng khóa KMS do AWS quản lý (**alias/aws/ssm**), role không cần thêm policy KMS tùy chỉnh riêng.
+ Quyền trên **Amazon S3 Knowledge Vault** giới hạn các thao tác đối tượng vào đúng ARN của bucket Knowledge Vault, đi kèm quyền sở hữu **BucketOwnerEnforced**, mã hóa phía máy chủ **AES256** và chặn toàn bộ truy cập công khai.
+ Quyền ghi **Amazon CloudWatch Logs** chỉ giới hạn trong các log stream thuộc log group **/project-v/prod**.
+ Policy do AWS quản lý **AmazonSSMManagedInstanceCore** được gắn sẵn để Session Manager và Run Command hoạt động không cần SSH key hay bastion host.
3. Đoạn JSON dưới đây minh họa mẫu giới hạn phạm vi tài nguyên theo nguyên tắc least-privilege cho SSM Parameter Store và bucket S3 Knowledge Vault (đây là mẫu minh họa khái niệm, không phải bản sao nguyên văn của infra/iam.tf):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters",
        "ssm:GetParametersByPath"
      ],
      "Resource": "arn:aws:ssm:ap-southeast-1:<account-id>:parameter/project-v/prod/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::<your-knowledge-vault-bucket>",
        "arn:aws:s3:::<your-knowledge-vault-bucket>/*"
      ]
    }
  ]
}
```

4. Lưu ý cách mã hóa được tách rõ thành hai lớp: **SSM Parameter Store** bảo vệ secrets hạ tầng khi lưu trữ trên AWS, trong khi **LOCAL_KMS_KEY** của backend đảm nhiệm bọc khóa ở tầng ứng dụng cho các khóa LLM API (BYOK) của người dùng lưu trong PostgreSQL.

#### Kiểm tra Gia cố Mạng và Máy chủ

1. Mở bảng điều khiển **Amazon EC2** tại **ap-southeast-1** và kiểm tra các quy tắc chiều vào (inbound rules) trên **project-v-ec2-sg**:
+ Xác nhận chỉ mở HTTP (**TCP 80**), HTTPS (**TCP 443**) và HTTP/3 QUIC (**UDP 443**) ra internet công khai.
+ Xác nhận hoàn toàn không có quy tắc nào mở SSH (**TCP 22**).
2. Kiểm tra **project-v-rds-sg** cùng trang chi tiết của Amazon RDS instance:
+ Xác nhận lưu lượng PostgreSQL chiều vào (**TCP 5432**) chỉ chấp nhận kết nối từ đúng mã Security Group **project-v-ec2-sg** thay vì dải CIDR mở.
+ Xác nhận mục **Publicly accessible** hiển thị **No** (publicly_accessible = false).
3. Kiểm tra cấu hình metadata trên EC2 instance trong console (hoặc kiểm thử từ SSM Session Manager) để chắc chắn **IMDSv2** được bắt buộc, từ chối mọi yêu cầu metadata không kèm token.

> **Vị trí ảnh chụp màn hình:** Bổ sung ảnh chụp bảng tóm tắt quyền của ProjectV-EC2-Role trong IAM cùng các quy tắc inbound của project-v-ec2-sg và project-v-rds-sg trong EC2 console.

#### Tóm tắt phần

Qua việc rà soát **ProjectV-EC2-Role**, bạn đã xác nhận máy chủ EC2 chỉ truy cập đúng đường dẫn tham số SSM, bucket Knowledge Vault và CloudWatch log group của riêng mình bằng thông tin xác thực ngắn hạn. Cơ chế nối chuỗi Security Group giữ Amazon RDS chỉ nhận kết nối từ máy chủ ứng dụng, trong khi bắt buộc **IMDSv2** và đóng cổng TCP 22 thu nhỏ đáng kể bề mặt tấn công công khai. Ở Phần 5.6, chúng ta sẽ dọn dẹp sạch hạ tầng để đưa chi phí nhàn rỗi về $0.00/tháng.
