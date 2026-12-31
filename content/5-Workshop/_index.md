---
title: "Workshop"
date: 2026-12-30
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# PROJECT V: ZERO-SSH AI ORCHESTRATOR AND RAG DEPLOYMENT ON AWS

#### Overview

In this hands-on workshop, you deploy **Project V** — a containerized React/Vite, Node.js/Express, PostgreSQL 16 pgvector, and Amazon S3 AI workspace — in **Asia Pacific Singapore (ap-southeast-1)** using **Terraform** with no open SSH access.

The same Terraform configuration runs in two modes depending on how long you want the stack up:

+ **On-Demand Demo Mode:** Brings up the full HTTPS stack (EC2 with Caddy, private RDS, S3, SSM, and CloudWatch Logs) with Terraform, then tears everything down to $0.00/month when you are done.
+ **Public Launch Mode:** Toggles opt-in Terraform variables on the exact same codebase to add a static Elastic IP, custom domain, 7-day automated RDS backups, deletion protection, and optional GitHub Actions OIDC deployments.

#### Content

1. [Introduction](5.1-Workshop-overview)
2. [Prerequisites](5.2-Prerequiste/)
3. [Configure Secrets and Provision Infrastructure](5.3-S3-vpc/)
4. [Verify Deployment and Zero-SSH Operations](5.4-S3-onprem/)
5. [Security and Least-Privilege Policy Review](5.5-Policy/)
6. [Clean Up](5.6-Cleanup/)
