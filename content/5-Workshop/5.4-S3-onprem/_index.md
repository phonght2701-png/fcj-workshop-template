---
title: "Verify Deployment and Zero-SSH Operations"
date: 2026-12-30
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

#### Overview

Now that Terraform has built the **ap-southeast-1** stack, you will walk through four checks that confirm the live app works and show how day-to-day operations run without SSH:

+ Reach the app over public HTTPS with **Caddy** handling Let's Encrypt certificates automatically.
+ Inspect the EC2 host and Docker containers through **AWS Systems Manager Session Manager** — no open port 22, no bastion host, and no SSH keys.
+ Check centralized JSON container logs inside **Amazon CloudWatch Logs** under **/project-v/prod**.
+ Review the opt-in upgrades for a public launch: static Elastic IP, custom domain, RDS backups with deletion protection, and **GitHub Actions OIDC** deployments.

#### Content

- [Verify Live HTTPS Application](5.4.1-prepare/)
- [Inspect EC2 with SSM Session Manager](5.4.2-create-interface-enpoint/)
- [Verify Container Logs in CloudWatch](5.4.3-test-endpoint/)
- [Optional Public Launch and OIDC CD](5.4.4-dns-simulation/)
