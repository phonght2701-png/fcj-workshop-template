---
title: "Provision AWS Infrastructure with Terraform"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 5.3.2 </b> "
---

#### Initialize and Validate Terraform

1. Open your terminal and change into the **infra** directory inside your **Project V** repository.
2. Run **terraform init** to download the **hashicorp/aws** provider, then run **terraform validate** to check the configuration before touching AWS:

```powershell
cd infra
$env:AWS_PROFILE = "project-v-cli"
terraform init
terraform validate
```

+ Confirm Terraform reports that the configuration is valid before moving on.

#### Preview and Apply the Stack

1. Run **terraform plan** to review every resource Terraform will create in **ap-southeast-1**:

```powershell
terraform plan
```

+ **Compute:** One **EC2 t3.micro** instance running Ubuntu 24.04 LTS (IMDSv2 enforced, 20 GB encrypted gp3 EBS root volume) configured with Docker Engine and Caddy.
+ **Database:** One private **RDS PostgreSQL 16** (**db.t4g.micro**) instance with pgvector, 20 GB of encrypted gp3 storage, and **publicly_accessible** set to false.
+ **Storage and Logs:** One private **S3 Knowledge Vault** bucket (AES256 encryption, BucketOwnerEnforced, all public access blocked) and the **/project-v/prod** CloudWatch Log Group with 7-day retention.
+ **Security:** The least-privilege **ProjectV-EC2-Role** IAM instance profile alongside security groups that keep SSH port 22 closed and allow RDS port 5432 traffic only from the EC2 security group.

2. Apply the configuration and enter **yes** when Terraform prompts for confirmation:

```powershell
terraform apply
```

{{% notice info %}}
Provisioning takes roughly 5 to 8 minutes, with most of that time spent waiting for Amazon RDS to finish initializing. After **terraform apply** completes, give EC2 cloud-init another 2 to 3 minutes to run **sync-and-up.sh**, pull the GHCR container images, apply SQL migrations 001 through 004, and request the Let's Encrypt TLS certificate via Caddy.
{{% /notice %}}

#### Inspect Terraform Outputs

1. When **terraform apply** finishes, copy or note the four outputs printed in your terminal:
+ **app_url:** The live HTTPS address (an automatic sslip.io domain in demo mode).
+ **ec2_public_ip:** The public IPv4 address attached to the EC2 host.
+ **rds_endpoint:** The private VPC hostname for PostgreSQL 16.
+ **s3_bucket_name:** The globally unique Knowledge Vault bucket created by Terraform.

2. If you later customize encryption settings, note one detail caught during live rehearsal: **kms_key_arn** in **infra/ec2.tf** is handled with a null-safe check so default AWS-managed SSM encryption works cleanly without Terraform template errors.

> **Screenshot Placeholder:** Add a screenshot of the terminal output showing terraform apply completing with app_url, ec2_public_ip, rds_endpoint, and s3_bucket_name printed at the end.

#### Section summary

You have seeded Project V's runtime secrets into **SSM Parameter Store** as encrypted SecureString values and provisioned the full **ap-southeast-1** infrastructure with **Terraform**. The compute host, private RDS PostgreSQL database, S3 Knowledge Vault, and CloudWatch Log Group are now running behind locked-down security groups with SSH port 22 closed. In Section 5.4, we will verify the live HTTPS app, open a zero-SSH Session Manager shell, and inspect container logs in CloudWatch.
