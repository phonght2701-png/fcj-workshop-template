---
title: "Optional Public Launch and OIDC CD"
date: 2026-12-30
weight: 4
chapter: false
pre: " <b> 5.4.4 </b> "
---

For workshops and short demos, the default **sslip.io** setup keeps things quick and easy to tear down. When you are ready to promote the exact same codebase into a public beta, three opt-in Terraform toggles plus **GitHub Actions OIDC** handle the upgrade without changing a line of application code.

#### Enable Static Elastic IP and Custom Domain

1. In **infra/terraform.tfvars**, enable **enable_elastic_ip** and point **custom_domain** at your own hostname:

```hcl
enable_elastic_ip = true
custom_domain     = "app.example.com"
```

2. Run **terraform apply** so Terraform allocates a persistent Elastic IP and attaches it to the EC2 instance.
3. Create a DNS A record pointing your domain to that Elastic IP. Using Cloudflare Free DNS keeps DNS at $0.00/month compared to $0.50/month for an Amazon Route 53 Hosted Zone. Once DNS propagates, Caddy detects **custom_domain** automatically and provisions a Let's Encrypt TLS certificate for it.

#### Enable Production Database Safeguards

1. Set **production_mode** to **true** in **infra/terraform.tfvars** and run **terraform apply**. That single toggle turns on 7-day automated Amazon RDS backups, creates a final snapshot (**project-v-db-final-snapshot**) on teardown, and enables RDS deletion protection.

{{% notice note %}}
Keep two operational gotchas in mind when using public-launch toggles. First, if **production_mode** is enabled, RDS deletion protection will block **terraform destroy** until you set **production_mode** back to false and run **terraform apply**. Second, stopping EC2 while leaving an Elastic IP unattached still incurs AWS's public IPv4 fee of $0.005/hour (roughly $3.65/month).
{{% /notice %}}

#### Automate Zero-SSH Releases with GitHub Actions OIDC

1. Enable the GitHub OIDC deployment role toggle in Terraform so AWS trusts your GitHub repository directly — no static AWS access keys ever sit inside GitHub Secrets.
2. When you push a new release tag that publishes updated **project-v-api** and **project-v-web** images to GHCR, the **deploy-aws.yml** workflow assumes the federated IAM role and sends an **SSM Run Command** to execute **/opt/project-v/sync-and-up.sh** on the EC2 host.

In this section, you verified public HTTPS access through Caddy, checked live containers and runtime secrets over SSM Session Manager with port 22 closed, confirmed 7-day centralized logging in Amazon CloudWatch Logs, and walked through the opt-in Terraform toggles and OIDC workflow that move this demo stack into a domain-backed public launch.
