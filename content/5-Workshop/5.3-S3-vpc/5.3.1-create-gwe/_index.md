---
title: "Seed Secrets into SSM Parameter Store"
date: 2026-12-30
weight: 1
chapter: false
pre: " <b> 5.3.1 </b> "
---

#### Prepare Variables and Upload Runtime Secrets

1. From the root of your **Project V** repository, copy **infra/terraform.tfvars.example** to **infra/terraform.tfvars** and edit it with your deployment settings:

```powershell
Copy-Item infra/terraform.tfvars.example infra/terraform.tfvars
```

+ Set a globally unique, lowercase **Amazon S3** bucket name for the Knowledge Vault.
+ Set the **PostgreSQL** master username and a strong password for Amazon RDS.
+ Leave the opt-in public-launch flags (**enable_elastic_ip**, **custom_domain**, and **production_mode**) set to false so the stack stays in $0.00 demo-teardown mode.

{{% notice note %}}
Always seed **SSM Parameter Store** before running **terraform apply**. During first boot, EC2 cloud-init runs **sync-and-up.sh** to pull every parameter under /project-v/prod/* straight from Parameter Store. If those keys are not in SSM yet when the instance starts, the bootstrap script cannot build the runtime environment or launch the containers.
{{% /notice %}}

2. Run **seed-ssm.ps1** from the repository root using your **project-v-cli** profile:

```powershell
$env:AWS_PROFILE = "project-v-cli"
.\seed-ssm.ps1
```

+ **AWS Systems Manager Parameter Store** encrypts every SecureString parameter at rest with the AWS-managed KMS key (**alias/aws/ssm**).
+ The script also generates a 64-character hex **LOCAL_KMS_KEY**, which the backend uses to wrap user-supplied BYOK LLM API keys before saving them in PostgreSQL.

3. Confirm that the parameter names exist under **/project-v/prod** without printing decrypted values to your terminal:

```powershell
aws ssm get-parameters-by-path --path /project-v/prod --region ap-southeast-1 --profile project-v-cli --query Parameters[].Name
```

+ You can also open the **AWS Systems Manager** console in **ap-southeast-1**, choose **Parameter Store** in the left navigation pane, and verify that your /project-v/prod/* entries appear as **SecureString**.

> **Screenshot Placeholder:** Add a screenshot of the AWS Systems Manager Parameter Store list in ap-southeast-1 showing the /project-v/prod/* SecureString parameter names. Do not click Show decrypted value before capturing the screenshot.
