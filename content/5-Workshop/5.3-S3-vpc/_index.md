---
title: "Configure Secrets and Provision Infrastructure"
date: 2026-12-30
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

#### Zero-Touch Secrets and Terraform Provisioning

Deploying Project V in **Asia Pacific Singapore (ap-southeast-1)** splits cleanly into two steps. First, you push encrypted runtime secrets into **AWS Systems Manager Parameter Store** so no plaintext .env files ever touch Git. Second, you run **Terraform** inside the **infra** directory to spin up the full compute, database, storage, IAM, and logging stack repeatably.

#### Content

- [Seed Secrets into SSM Parameter Store](5.3.1-create-gwe/)
- [Provision AWS Infrastructure with Terraform](5.3.2-test-gwe/)
