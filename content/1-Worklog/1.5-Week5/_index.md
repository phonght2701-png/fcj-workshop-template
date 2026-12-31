---
title: "Week 5 Worklog"
date: 2026-12-29
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Deploy the latest `main` branch of Project V locally via Docker Compose and execute End-to-End (E2E) / UAT verification.
- Document and report UAT findings (provider errors, HITL state machine edge cases, responsive UI issues).
- Set up and publish the personal internship report website using Hugo and GitHub Pages.

### Tasks to be carried out this week:

| STT | Task / Ticket | Task Description | Start Date | Completion Date | Notes |
| --- | --- | --- | --- | --- | --- |
| 1 | **Docker Build & Deploy** | Pull latest `main` branch of `LuisLuu/WCMIH_AWS_I` and run the 3-container stack (`api`, `web`, `db` on `:3001`, `:5174`, `:5432`) | 29/12/2026 | 29/12/2026 | All services `Healthy`/`Running` |
| 2 | **UAT (`WCM-87`)** | Perform End-to-End user acceptance testing across core chat, HITL, and responsive UI workflows | 30/12/2026 | 30/12/2026 | Compiled bug & issue list |
| 3 | **Documentation Pack** | Integrate shared Project V assets (`project-v-shared-pack.zip`: Proposal, Workshop, Architecture & Budget) into the Hugo template | 31/12/2026 | 31/12/2026 | 31 shared files added |
| 4 | **Internship Report Site** | Fork, clone, and configure `fcj-workshop-template` with personal Worklogs (Weeks 1–5) and prepare GitHub Pages deployment | 31/12/2026 | 31/12/2026 | `phonght2701-png/fcj-workshop-template` |

### Week 5 Achievements:

- Successfully rebuilt and verified the full local Project V stack (`api`, `web`, `db`) on the latest `main` branch.
- Completed **UAT (`WCM-87`)** and compiled actionable feedback covering provider errors, HITL state machine bugs, and responsive UI issues.
- Integrated the team's shared documentation (`project-v-shared-pack.zip`) and updated **Weeks 1–5 Worklogs** on the Hugo internship report website.