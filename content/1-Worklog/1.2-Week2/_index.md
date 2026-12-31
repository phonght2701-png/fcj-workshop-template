---
title: "Week 2 Worklog"
date: 2026-11-17
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

- Implement the `pending_actions` database migration to support workflow/HITL approvals.
- Containerize the local development environment using Docker Compose with PostgreSQL (`pgvector`).
- Build authentication and 1-click demo login APIs.
- Plan repository hygiene and a unified test runner.

### Tasks to be carried out this week:

| STT | Ticket | Task Description | Start Date | Completion Date | PR |
| --- | --- | --- | --- | --- | --- |
| 1 | **WCM-24** | Migration 005 – Create `pending_actions` table | 17/11/2026 | 17/11/2026 | PR #5 |
| 2 | **WCM-25** | Docker Compose Local Stack (`postgres` with `pgvector`, API, Web) | 17/11/2026 | 17/11/2026 | PR #6 |
| 3 | **WCM-43** | Auth & 1-Click Demo Login API (`POST`) | 25/11/2026 | 25/11/2026 | PR #15 |
| 4 | **WCM-48** | *(Backlog)* Repo Hygiene, Unified Test Runner & cleanup | 25/11/2026 | In Backlog | PR #16 |

### Week 2 Achievements:

- Completed **Migration 005 (`WCM-24`, PR #5)** for the `pending_actions` table.
- Successfully set up the **Docker Compose Local Stack (`WCM-25`, PR #6)** with PostgreSQL (`pgvector`), backend API, and frontend containers.
- Delivered the **Auth & 1-Click Demo Login API (`WCM-43`, PR #15)** enabling streamlined user authentication and demo access.
- Scoped **Repo Hygiene & Unified Test Runner (`WCM-48`, PR #16)** for subsequent cleanup and test standardization.