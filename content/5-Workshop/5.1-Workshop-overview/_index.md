---
title: "Introduction"
date: 2026-12-30
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

#### Project V and Zero-SSH AWS Deployment

**Project V** is a self-hostable AI orchestrator and Retrieval-Augmented Generation (RAG) workspace built around four pieces that run together in Singapore (ap-southeast-1):

+ The React/Vite frontend (**project-v-web**) serves the multi-provider Chat Arena and Knowledge Vault UI.
+ The Node.js/Express backend (**project-v-api**) handles authentication, priority-based multi-LLM routing, LangGraph workflow state, Server-Sent Events streaming, and document embedding jobs.
+ Managed **PostgreSQL 16 with pgvector** on **Amazon RDS** sits inside a private VPC boundary so relational records, LangGraph state, telemetry logs, and vector embeddings stay off the public internet.
+ A private **Amazon S3** Knowledge Vault bucket stores uploaded source documents with AES256 server-side encryption, BucketOwnerEnforced ownership, and all public access blocked.

Setting all of that up by clicking through the AWS Console and administering the server over port 22 SSH usually ends in drift, leaked .env files, exposed SSH ports, and forgotten resources still billing overnight. Pairing **Terraform**, **AWS Systems Manager (SSM)**, and **Caddy** avoids those traps. Terraform creates and removes the stack the same way every time, Session Manager gives audited shell access with port 22 closed, Caddy handles Let's Encrypt TLS automatically, and the EC2 instance pulls its encrypted secrets from SSM Parameter Store at boot using a keyless IAM instance profile.

#### Workshop Overview

Across the rest of this lab, you walk through four core AWS practices:

+ Keep database credentials, JWT secrets, OAuth values, and encryption keys out of Git by storing them under /project-v/prod/* in **SSM Parameter Store** as encrypted SecureString parameters.
+ Provision the full **ap-southeast-1** stack from Terraform — EC2 with Docker Engine and Caddy, private RDS PostgreSQL 16 with pgvector, private S3 bucket, least-privilege IAM roles, security groups, and CloudWatch Logs.
+ Run day-to-day operations with zero SSH by connecting through **SSM Session Manager** or **Run Command** and inspecting container logs in **Amazon CloudWatch Logs** under **/project-v/prod**.
+ Stay in control of spend: running the full HTTPS RAG stack 24/7 costs roughly $36/month before Free Tier credits, while running **terraform destroy** between demos drops hourly compute, database, and IPv4 charges back to $0.00/month.

#### Architecture Diagram

![Project V AWS Solution Architecture](/fcaj-internship-report/images/project-v-architecture.png)

*Project V AWS Solution Architecture in ap-southeast-1 (Singapore) — Terraform-managed, zero-SSH stack with EC2 (Caddy HTTPS), private RDS PostgreSQL 16 (pgvector), S3 Knowledge Vault, SSM, CloudWatch Logs, and optional GitHub Actions OIDC.*

#### Workshop Roadmap

| Section | Title | Focus | Estimated Time |
| --- | --- | --- | --- |
| 5.2 | Prerequisites | Install local tools, attach deployer IAM permissions, and configure AWS CLI in ap-southeast-1 | 5 minutes |
| 5.3 | Configure Secrets and Provision Infrastructure | Seed SSM SecureString parameters, set terraform.tfvars, and run terraform apply | 10 minutes |
| 5.4 | Verify Deployment and Zero-SSH Operations | Validate automatic HTTPS, inspect CloudWatch Logs, and connect over SSM Session Manager | 10 minutes |
| 5.5 | Security and Least-Privilege Policy Review | Review EC2 IAM role scope, IMDSv2 enforcement, RDS security-group chaining, and S3 privacy controls | 5 minutes |
| 5.6 | Clean Up | Destroy all Terraform-managed resources and confirm a $0.00/month idle state | 5 minutes |
