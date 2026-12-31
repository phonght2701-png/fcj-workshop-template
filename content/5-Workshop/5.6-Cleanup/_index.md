---
title: "Clean Up"
date: 2026-12-30
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

Congratulations on deploying, verifying, and auditing **Project V** in **Asia Pacific (Singapore) ap-southeast-1**! Across this workshop, you put three practical AWS patterns into action:

+ Provisioning the full stack reproducibly with **Terraform** while keeping runtime secrets encrypted in **SSM Parameter Store** instead of plaintext .env files.
+ Running zero-SSH operations through **Caddy** automatic HTTPS, **SSM Session Manager**, and 7-day **CloudWatch Logs**.
+ Controlling costs with a repeatable teardown workflow that drops idle cloud spend back to **$0.00/month**.

#### Clean Up Resources to $0.00/Month

1. Disable production database protection first (skip this step if you stayed in default demo mode):
+ If you enabled **production_mode** in Section 5.4.4, set **production_mode** back to **false** in **infra/terraform.tfvars** and run **terraform apply** so RDS deletion protection does not block teardown.

2. Empty the **Amazon S3 Knowledge Vault** bucket if you uploaded any test documents during verification:
+ Terraform will refuse to delete a non-empty S3 bucket. Remove test objects first with AWS CLI:

```powershell
aws s3 rm s3://<your-bucket-name> --recursive --region ap-southeast-1 --profile project-v-cli
```

3. Destroy the infrastructure with **Terraform** from the **infra** directory, typing **yes** when prompted:

```powershell
cd infra
$env:AWS_PROFILE = "project-v-cli"
terraform destroy
```

+ Wait roughly 3 to 5 minutes for Terraform to remove the EC2 instance, RDS PostgreSQL database, S3 bucket, security groups, IAM role, CloudWatch log group, and any optional Elastic IP.

4. Confirm in the **AWS Management Console** (**ap-southeast-1**) that zero billable resources remain:
+ **Amazon EC2:** 0 running instances and 0 unattached Elastic IP addresses (an idle public IPv4 address still bills $0.005/hour).
+ **Amazon RDS:** 0 active DB instances and no unintended manual snapshots.
+ **Amazon S3:** The Knowledge Vault bucket no longer exists.

{{% notice info %}}
Standard **SSM Parameter Store** entries under /project-v/prod/* stay stored at **$0.00/month**, so leaving them intact lets your next **terraform apply** demo spin up without re-running **seed-ssm.ps1**. If you prefer a completely blank AWS account, delete the /project-v/prod/* parameters manually from the Parameter Store console or via AWS CLI.
{{% /notice %}}

> **Screenshot Placeholder:** Add screenshots of the terminal showing terraform destroy finishing with Destroy complete, plus the clean EC2 and RDS console views in ap-southeast-1.
