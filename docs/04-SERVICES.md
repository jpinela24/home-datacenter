# Services and Container Infrastructure

**Baseline:** December 16, 2026.

![Service architecture](../diagrams/exports/service-architecture.svg)

## Docker inventory

| Metric | Observed |
|---|---:|
| Containers | 37 |
| Running | 29 |
| Exited | 7 |
| Created | 1 |
| Explicitly healthy among running | 13 |
| Running without reported health result | 16 |
| Local image listings | 43 |
| Local Docker volumes | 16 |
| Docker networks | 8 (6 bridge, 1 host, 1 null) |

No health result is not evidence of an unhealthy container. Exited container intent is unverified.

## Workload catalog

| Category | Observed |
|---|---|
| Access | Reverse proxy workload; Tailscale host daemon |
| Data services | PostgreSQL and Redis |
| Applications | Automation, documents, file sharing, media |
| Operations | Monitoring workloads, Watchtower and Autoheal |

The previous README listed individual applications, but the December report deliberately redacted detailed names. Their present deployment and ownership are pending verification.

## Engineering backlog

- Create a private service inventory mapping each workload to image, version, dependencies, storage and intended clients.
- Review update automation scope and rollback process; prefer explicit image versions or digests where appropriate.
- Review health-check coverage and confirm intentional stopped containers.
- Publish only sanitized, validated configuration examples.

Detailed port maps, environment variables and raw Docker inspection output are excluded.
