---
title: "Security and Least-Privilege Policy Review"
date: 2026-12-30
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Project V keeps runtime credentials and network boundaries locked down without placing static AWS access keys on the server or opening SSH port 22. Instead of relying on broad account permissions, the EC2 host authenticates through temporary instance-profile credentials, talks to PostgreSQL strictly inside the VPC, and refuses unauthenticated metadata requests.

In this section, you will audit the keyless EC2 instance profile (**ProjectV-EC2-Role**), confirm security-group chaining between EC2 and Amazon RDS, and verify host metadata hardening.

#### Audit the Keyless EC2 Instance Profile

1. Open the **AWS IAM** console, choose **Roles** from the left menu, and open **ProjectV-EC2-Role** (attached to the EC2 host through its instance profile).
2. Review the attached policies and confirm every permission stays scoped to Project V resources rather than account-wide wildcards:
+ **Systems Manager Parameter Store** read access stays restricted to the /project-v/prod/* path. Because Parameter Store encrypts those SecureString values at rest with the AWS-managed KMS key (**alias/aws/ssm**), the role does not require a separate custom KMS key policy.
+ **Amazon S3 Knowledge Vault** permissions scope object actions strictly to your Knowledge Vault bucket ARN, backed by **BucketOwnerEnforced** ownership, **AES256** server-side encryption, and all public access blocked.
+ **Amazon CloudWatch Logs** write permissions stay limited to log streams inside the **/project-v/prod** log group.
+ **AmazonSSMManagedInstanceCore** is attached so Session Manager and Run Command work without SSH keys or bastion hosts.
3. The snippet below illustrates this least-privilege resource scoping pattern for SSM Parameter Store and the S3 Knowledge Vault bucket (shown as a conceptual pattern rather than a verbatim copy of infra/iam.tf):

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

4. Notice how encryption stays separated across two layers: **SSM Parameter Store** protects infrastructure secrets at rest in AWS, while the backend's **LOCAL_KMS_KEY** performs application-level wrapping for user-supplied BYOK LLM API keys stored inside PostgreSQL.

#### Verify Network and Host Hardening

1. Open the **Amazon EC2** console in **ap-southeast-1** and inspect the inbound rules on **project-v-ec2-sg**:
+ Confirm only HTTP (**TCP 80**), HTTPS (**TCP 443**), and HTTP/3 QUIC (**UDP 443**) are open to the public internet.
+ Confirm SSH (**TCP 22**) is completely absent.
2. Inspect **project-v-rds-sg** and the Amazon RDS instance details:
+ Confirm inbound PostgreSQL (**TCP 5432**) accepts traffic strictly from the **project-v-ec2-sg** security group ID instead of an open CIDR range.
+ Confirm **Publicly accessible** is set to **No** (publicly_accessible = false).
3. Check the EC2 instance metadata settings in the console (or test from SSM Session Manager) to confirm **IMDSv2** is enforced so tokenless metadata requests are rejected.

> **Screenshot Placeholder:** Add screenshots of the ProjectV-EC2-Role permissions summary in IAM and the inbound rules for project-v-ec2-sg and project-v-rds-sg in the EC2 console.

#### Section Summary

By auditing **ProjectV-EC2-Role**, you confirmed that the EC2 host accesses only its own SSM parameter path, Knowledge Vault bucket, and CloudWatch log group using short-lived credentials. Security-group chaining keeps Amazon RDS reachable only from the application instance, while enforced **IMDSv2** and a closed TCP port 22 shrink the public attack surface. In Section 5.6, we will tear down the stack cleanly to return idle spend to $0.00/month.
