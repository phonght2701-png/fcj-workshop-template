---
title: "Prerequisites"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

#### Required Accounts and Local Tools

Before creating any resources in **Asia Pacific Singapore (ap-southeast-1)**, make sure these basics are ready on your machine:

+ An active **AWS account** targeting **ap-southeast-1** with an IAM user or role allowed to run Terraform and write SSM parameters.
+ **Git** and a terminal running **PowerShell** (Windows) or **Bash** (macOS/Linux).
+ **AWS CLI v2** for profile authentication, seeding SSM secrets, and opening Session Manager sessions.
+ **Terraform 1.17+** to plan, apply, and tear down the configuration under **infra/**.
+ A local clone of the **Project V** repository.

If **AWS CLI v2** is not installed yet, grab it with the official installer for your OS:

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

Check that both **AWS CLI v2** and **Terraform 1.17+** respond on your PATH, then clone **Project V**:

```powershell
aws --version
terraform version

git clone https://github.com/<your-org-or-username>/project-v.git
cd project-v
```

#### IAM Permissions for the Deployer User

Attach the policy below to the IAM user or role you will use to run Terraform and seed secrets. It covers only the AWS services Project V touches: Amazon EC2 (VPC networking, security groups, and optional Elastic IP), Amazon RDS, Amazon S3, Amazon CloudWatch Logs, AWS Systems Manager (Parameter Store, Session Manager, and Run Command), and AWS IAM (roles, policies, instance profiles, and the optional GitHub OIDC provider).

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

> **Security Note:** This policy leaves Resource as a wildcard so you can get running quickly in an isolated sandbox account. In shared or production accounts, tighten those Resource ARNs to your AWS account ID, ap-southeast-1, and Project V prefixes such as /project-v/prod/* for SSM parameters, project-v-* for S3 buckets and RDS instances, and ProjectV-* for IAM roles.

#### Configure AWS CLI and S3 Bucket Naming

Create a dedicated CLI profile named **project-v-cli** pointed at **ap-southeast-1**, then run a quick identity check before moving on to Section 5.3:

```powershell
aws configure --profile project-v-cli
# AWS Access Key ID: <your-access-key-id>
# AWS Secret Access Key: <your-secret-access-key>
# Default region name: ap-southeast-1
# Default output format: json

aws sts get-caller-identity --profile project-v-cli
```

Make sure the JSON response prints the AWS account ID and IAM identity you expect.

One last thing before Section 5.3: decide on a name for your **Amazon S3 Knowledge Vault** bucket. S3 bucket names are globally unique across every AWS account and must use only lowercase letters, numbers, and hyphens (for example, project-v-vault-yourname-2026). You will enter that name in **infra/terraform.tfvars** in the next step.
