---
title: "Verify Live HTTPS Application"
date: 2026-12-30
weight: 1
chapter: false
pre: " <b> 5.4.1 </b> "
---

Right after **terraform apply** finishes, EC2 cloud-init kicks off **sync-and-up.sh** in the background to bring the whole stack online:

+ Pulls the pre-built **project-v-web** and **project-v-api** images from GitHub Container Registry (GHCR).
+ Runs SQL migrations 001 through 004 against private Amazon RDS via **project_v_migrate**.
+ Starts **Caddy**, which automatically requests a Let's Encrypt TLS certificate for your public address.

#### Open the HTTPS Endpoint

1. Grab the **app_url** output printed at the end of Section 5.3.2. In default demo mode, Caddy serves Project V over a dashed-IP **sslip.io** HTTPS domain.
2. Open that URL in your browser and check the address bar padlock. You should see a valid Let's Encrypt certificate with HTTP/3 (QUIC) active over UDP port 443.
3. If your browser reports a refused connection or a pending TLS handshake on the first try, wait 1 to 2 minutes for cloud-init and Caddy to finish starting up, then refresh the page.

#### Smoke-Test Core Application Flows

1. Confirm the React Chat Arena loads cleanly from **project-v-web** with no console or asset errors.
2. Check that backend API health and authentication routes respond normally through Caddy's reverse proxy to **project-v-api**.
3. If you want an end-to-end check, sign in and send a test prompt across **Gemini**, **Groq**, or **OpenRouter** using your own BYOK key, or upload a small document to the **Knowledge Vault** to confirm Amazon RDS pgvector indexing and private Amazon S3 storage work together.

> **Screenshot Placeholder:** Add a browser screenshot of the live Project V application over HTTPS showing the valid TLS padlock and the sslip.io URL in the address bar.
