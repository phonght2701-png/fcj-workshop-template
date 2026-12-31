---
title: "Các bước chuẩn bị"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

#### Tài khoản và Công cụ cục bộ cần thiết

Trước khi tạo tài nguyên tại **Asia Pacific Singapore (ap-southeast-1)**, hãy kiểm tra máy tính của bạn đã sẵn sàng các mục sau:

+ Một **tài khoản AWS** đang hoạt động, sử dụng vùng **ap-southeast-1** cùng IAM user hoặc role có quyền chạy Terraform và ghi tham số SSM.
+ **Git** và cửa sổ dòng lệnh **PowerShell** (Windows) hoặc **Bash** (macOS/Linux).
+ **AWS CLI v2** để xác thực profile, nạp secrets lên SSM và mở phiên Session Manager.
+ **Terraform 1.17+** để chạy plan, apply và destroy bộ cấu hình trong **infra/**.
+ Bản sao cục bộ của kho mã nguồn **Project V**.

Nếu máy chưa cài **AWS CLI v2**, hãy cài bằng bộ cài chính thức theo hệ điều hành của bạn:

```powershell
# Windows (PowerShell) — official AWS CLI v2 MSI installer
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```

```bash
# macOS — official AWS CLI v2 package
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /

# Linux (x86_64) — official AWS CLI v2 bundle
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

Kiểm tra cả **AWS CLI v2** lẫn **Terraform 1.17+** đều đã nhận trên PATH, sau đó clone kho mã nguồn **Project V**:

```powershell
aws --version
terraform version

git clone https://github.com/<your-org-or-username>/project-v.git
cd project-v
```

#### Quyền IAM cho tài khoản triển khai (Deployer User)

Gắn policy dưới đây cho IAM user hoặc IAM role bạn dùng để chạy Terraform và nạp secrets. Policy này giới hạn vào đúng các dịch vụ AWS mà Project V sử dụng: Amazon EC2 (mạng VPC, Security Group và Elastic IP tùy chọn), Amazon RDS, Amazon S3, Amazon CloudWatch Logs, AWS Systems Manager (Parameter Store, Session Manager và Run Command), cùng AWS IAM (role, policy, instance profile và GitHub OIDC provider tùy chọn).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProjectVComputeAndNetworking",
      "Effect": "Allow",
      "Action": [
        "ec2:AllocateAddress",
        "ec2:AssociateAddress",
        "ec2:AssociateIamInstanceProfile",
        "ec2:AssociateRouteTable",
        "ec2:AttachInternetGateway",
        "ec2:AuthorizeSecurityGroupEgress",
        "ec2:AuthorizeSecurityGroupIngress",
        "ec2:CreateInternetGateway",
        "ec2:CreateRoute",
        "ec2:CreateRouteTable",
        "ec2:CreateSecurityGroup",
        "ec2:CreateSubnet",
        "ec2:CreateTags",
        "ec2:CreateVpc",
        "ec2:DeleteInternetGateway",
        "ec2:DeleteRoute",
        "ec2:DeleteRouteTable",
        "ec2:DeleteSecurityGroup",
        "ec2:DeleteSubnet",
        "ec2:DeleteTags",
        "ec2:DeleteVpc",
        "ec2:Describe*",
        "ec2:DetachInternetGateway",
        "ec2:DisassociateAddress",
        "ec2:DisassociateIamInstanceProfile",
        "ec2:DisassociateRouteTable",
        "ec2:ModifyInstanceAttribute",
        "ec2:ModifyInstanceMetadataOptions",
        "ec2:ModifySubnetAttribute",
        "ec2:ModifyVpcAttribute",
        "ec2:ReleaseAddress",
        "ec2:ReplaceIamInstanceProfileAssociation",
        "ec2:RevokeSecurityGroupEgress",
        "ec2:RevokeSecurityGroupIngress",
        "ec2:RunInstances",
        "ec2:StartInstances",
        "ec2:StopInstances",
        "ec2:TerminateInstances"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ProjectVRdsPostgreSql",
      "Effect": "Allow",
      "Action": [
        "rds:AddTagsToResource",
        "rds:CreateDBInstance",
        "rds:CreateDBSubnetGroup",
        "rds:DeleteDBInstance",
        "rds:DeleteDBSnapshot",
        "rds:DeleteDBSubnetGroup",
        "rds:DescribeDBInstances",
        "rds:DescribeDBSnapshots",
        "rds:DescribeDBSubnetGroups",
        "rds:ListTagsForResource",
        "rds:ModifyDBInstance",
        "rds:ModifyDBSubnetGroup",
        "rds:RemoveTagsFromResource"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ProjectVS3KnowledgeVault",
      "Effect": "Allow",
      "Action": [
        "s3:CreateBucket",
        "s3:DeleteBucket",
        "s3:DeleteBucketPolicy",
        "s3:DeleteObject",
        "s3:DeleteObjectVersion",
        "s3:GetAccelerateConfiguration",
        "s3:GetBucketAcl",
        "s3:GetBucketCORS",
        "s3:GetBucketLocation",
        "s3:GetBucketLogging",
        "s3:GetBucketObjectLockConfiguration",
        "s3:GetBucketOwnershipControls",
        "s3:GetBucketPolicy",
        "s3:GetBucketPublicAccessBlock",
        "s3:GetBucketRequestPayment",
        "s3:GetBucketTagging",
        "s3:GetBucketVersioning",
        "s3:GetBucketWebsite",
        "s3:GetEncryptionConfiguration",
        "s3:GetLifecycleConfiguration",
        "s3:GetObject",
        "s3:GetReplicationConfiguration",
        "s3:ListAllMyBuckets",
        "s3:ListBucket",
        "s3:ListBucketVersions",
        "s3:PutBucketOwnershipControls",
        "s3:PutBucketPolicy",
        "s3:PutBucketPublicAccessBlock",
        "s3:PutBucketTagging",
        "s3:PutBucketVersioning",
        "s3:PutEncryptionConfiguration",
        "s3:PutLifecycleConfiguration",
        "s3:PutObject"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ProjectVCloudWatchLogs",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:DeleteLogGroup",
        "logs:DescribeLogGroups",
        "logs:DescribeLogStreams",
        "logs:GetLogEvents",
        "logs:ListTagsForResource",
        "logs:PutRetentionPolicy",
        "logs:TagResource",
        "logs:UntagResource"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ProjectVSsmParametersAndOperations",
      "Effect": "Allow",
      "Action": [
        "ssm:AddTagsToResource",
        "ssm:DeleteParameter",
        "ssm:DescribeInstanceInformation",
        "ssm:DescribeInstanceProperties",
        "ssm:DescribeParameters",
        "ssm:DescribeSessions",
        "ssm:GetCommandInvocation",
        "ssm:GetConnectionStatus",
        "ssm:GetParameter",
        "ssm:GetParameters",
        "ssm:GetParametersByPath",
        "ssm:ListCommandInvocations",
        "ssm:ListCommands",
        "ssm:ListTagsForResource",
        "ssm:PutParameter",
        "ssm:RemoveTagsFromResource",
        "ssm:ResumeSession",
        "ssm:SendCommand",
        "ssm:StartSession",
        "ssm:TerminateSession"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ProjectVIamRolesPoliciesAndOidc",
      "Effect": "Allow",
      "Action": [
        "iam:AddRoleToInstanceProfile",
        "iam:AttachRolePolicy",
        "iam:CreateInstanceProfile",
        "iam:CreateOpenIDConnectProvider",
        "iam:CreatePolicy",
        "iam:CreatePolicyVersion",
        "iam:CreateRole",
        "iam:DeleteInstanceProfile",
        "iam:DeleteOpenIDConnectProvider",
        "iam:DeletePolicy",
        "iam:DeletePolicyVersion",
        "iam:DeleteRole",
        "iam:DeleteRolePolicy",
        "iam:DetachRolePolicy",
        "iam:GetInstanceProfile",
        "iam:GetOpenIDConnectProvider",
        "iam:GetPolicy",
        "iam:GetPolicyVersion",
        "iam:GetRole",
        "iam:GetRolePolicy",
        "iam:ListAttachedRolePolicies",
        "iam:ListInstanceProfilesForRole",
        "iam:ListOpenIDConnectProviders",
        "iam:ListPolicyVersions",
        "iam:ListRolePolicies",
        "iam:PassRole",
        "iam:PutRolePolicy",
        "iam:RemoveRoleFromInstanceProfile",
        "iam:TagInstanceProfile",
        "iam:TagOpenIDConnectProvider",
        "iam:TagPolicy",
        "iam:TagRole",
        "iam:UntagRole",
        "iam:UpdateAssumeRolePolicy"
      ],
      "Resource": "*"
    }
  ]
}
```

> **Lưu ý bảo mật:** Policy trên để Resource ở dạng ký tự đại diện (*) để bạn thiết lập nhanh trong một tài khoản sandbox tách biệt. Trên tài khoản dùng chung hoặc môi trường production, hãy thu hẹp Resource ARN về đúng mã tài khoản AWS của bạn, vùng ap-southeast-1 và các tiền tố tài nguyên của Project V như /project-v/prod/* cho tham số SSM, project-v-* cho S3 bucket cùng RDS instance, và ProjectV-* cho IAM role.

#### Cấu hình AWS CLI và Đặt tên S3 Bucket

Tạo một AWS CLI profile riêng tên là **project-v-cli** trỏ về **ap-southeast-1**, sau đó kiểm tra nhanh danh tính trước khi chuyển sang Phần 5.3:

```powershell
aws configure --profile project-v-cli
# AWS Access Key ID: <your-access-key-id>
# AWS Secret Access Key: <your-secret-access-key>
# Default region name: ap-southeast-1
# Default output format: json

aws sts get-caller-identity --profile project-v-cli
```

Kiểm tra phản hồi JSON trả về đúng mã tài khoản AWS và danh tính IAM mà bạn dự định dùng.

Một điểm nữa trước khi sang Phần 5.3: hãy chọn sẵn tên cho bucket **Amazon S3 Knowledge Vault**. Tên S3 bucket phải là duy nhất trên toàn cầu đối với mọi tài khoản AWS và chỉ gồm chữ thường, chữ số cùng dấu gạch ngang (ví dụ: project-v-vault-tenban-2026). Bạn sẽ điền tên này vào tệp **infra/terraform.tfvars** ở bước kế tiếp.
