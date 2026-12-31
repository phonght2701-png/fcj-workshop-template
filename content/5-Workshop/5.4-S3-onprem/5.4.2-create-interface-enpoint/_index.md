---
title: "Inspect EC2 with SSM Session Manager"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 5.4.2 </b> "
---

When something looks off on the server — or when you just want to verify container health directly — you connect through **AWS Systems Manager Session Manager** instead of SSH.

1. Open the **AWS Management Console** in **Asia Pacific (Singapore) ap-southeast-1** and search for **Systems Manager**.
2. In the left navigation menu under **Node Management**, click **Session Manager**, then choose **Start session**.
3. Select the running Project V EC2 instance and click **Start session** to open an audited shell right in your browser.


4. Check the tail of the cloud-init bootstrap log and inspect all Docker containers on the host:

```bash
sudo tail -n 50 /var/log/cloud-init-output.log
sudo docker ps -a
```

+ Verify that **project_v_migrate** exited with status **0** after applying SQL migrations 001 through 004.
+ Verify that **project-v-api**, **project-v-web**, and **Caddy** all show an **Up** status.

5. Confirm the bootstrap script wrote the runtime environment file onto the host without printing any secret values to your screen:

```bash
ls -l /opt/project-v/.env.prod
```

6. Click **Terminate** when you are done so the Session Manager session closes cleanly.

> **Screenshot Placeholder:** Add a screenshot of the SSM Session Manager browser shell showing sudo docker ps -a with project_v_migrate exited (0) and project-v-api, project-v-web, and Caddy running.

Now that you have confirmed the containers are healthy on the host, the next step checks how their logs stream into Amazon CloudWatch Logs.
