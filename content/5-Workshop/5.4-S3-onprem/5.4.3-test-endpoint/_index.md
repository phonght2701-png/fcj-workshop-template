---
title: "Verify Container Logs in CloudWatch"
date: 2026-12-30
weight: 3
chapter: false
pre: " <b> 5.4.3 </b> "
---

#### Inspect Log Streams in the AWS Console

1. Open **Amazon CloudWatch** in **ap-southeast-1** and choose **Log groups** from the left navigation pane.
2. Open the **/project-v/prod** log group created by Terraform.
3. Confirm that structured JSON log events appear across three separate streams shipped by Docker's **awslogs** driver (configured via the **docker-compose.aws.yml** override):
+ The **migrate** stream confirms SQL migrations 001 through 004 ran cleanly against Amazon RDS.
+ The **api** stream captures Express startup messages, incoming request logs, and multi-provider LLM routing activity.
+ The **web** stream records frontend container serving activity.
4. Check the **Retention** column on **/project-v/prod** and confirm it is set to **7 days**. That short retention window keeps log storage comfortably inside the 5 GB/month CloudWatch Free Tier allowance.

#### Optional CLI Verification

1. If you prefer checking from your local terminal, list the active log streams with AWS CLI:

```powershell
aws logs describe-log-streams --log-group-name /project-v/prod --region ap-southeast-1 --profile project-v-cli
```

2. One detail worth keeping in mind if you edit **docker-compose.aws.yml** later: Docker Engine requires the exact **awslogs-stream** driver option name (caught and fixed during live rehearsal) so each container routes to its dedicated stream without failing on startup.

> **Screenshot Placeholder:** Add a screenshot of the /project-v/prod log group in Amazon CloudWatch showing the migrate, api, and web streams along with sample structured JSON log events.
