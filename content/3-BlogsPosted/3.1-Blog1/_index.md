---
title: "Blog 1"
date: 2026-12-02
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Configuring Production Docker Compose with Caddy HTTPS & SSE Streaming for Project V

When moving **Project V** from local development to a production-ready containerized setup (`WCM-55`, PR #40), one of the key challenges was securing the application with HTTPS while keeping real-time AI chat streaming (Server-Sent Events) fast and uninterrupted.

### Key Takeaways

- **Dedicated Production Profile:** Separated local development from production using `docker-compose.prod.yml`, `client/Dockerfile.prod`, and `.env.prod.example` so secrets and debug tools never leak into production builds.
- **Automatic HTTPS with Caddy 2:** Placed Caddy as the reverse proxy in front of the API and static web build to handle automatic TLS termination and HTTP/2 serving with minimal configuration.
- **SSE-Safe Proxying:** Configured Caddy with `flush_interval -1` on the `/api/*` route so streamed AI responses are flushed immediately to the browser instead of being buffered.
- **Hardened Security Defaults:** Enforced `HttpOnly; Secure` cookies, strict CORS origins, security headers, container healthchecks across `postgres`, `api`, and `web`, and isolated PostgreSQL on an internal-only Docker network.

This setup verified clean local HTTPS traffic returning `HTTP/2 200` on both `/` and `/api/health`, providing a reliable foundation for staging and cloud deployment.