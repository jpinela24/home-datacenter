# 🏠 Home-Datacenter

> A production-inspired home datacenter built to learn, document, and demonstrate modern infrastructure engineering.

Home-Datacenter is my personal infrastructure project. It powers everyday self-hosted services while documenting how I design, operate, secure and improve Linux-based infrastructure.

**Current baseline:** December 16, 2026 — single-host architecture following the retirement of the Raspberry Pi 4.

## 🏗 Architecture

![Home-Datacenter physical infrastructure](diagrams/exports/physical-infrastructure.svg)

[Architecture overview](docs/02-ARCHITECTURE.md) · [Service architecture](docs/04-SERVICES.md) · [Hardware inventory](docs/10-HARDWARE.md)

## 🖥 Infrastructure

| Component | Role | Status |
|---|---|---|
| Lenovo ThinkCentre Mini PC | Infrastructure and application host | Active |
| DD-WRT router | Network gateway | Active |
| Gigabit switch | Wired LAN connectivity | Active |
| Raspberry Pi 4 | Former infrastructure node | Retired; services migrated to Lenovo |

The December audit observed an Intel Core i3-8100T (4 cores), approximately 16 GB RAM, Ubuntu 26.04.1 LTS and Docker on the Lenovo.

## 🛠 Technology stack

| Layer | Technology observed in the audit |
|---|---|
| Operating system | Ubuntu Linux |
| Containers | Docker, containerd |
| Networking | Tailscale, systemd-resolved, Docker bridge networks |
| Security tooling | UFW, AppArmor, Fail2ban |
| Application workloads | Reverse proxy, PostgreSQL, Redis, automation, documents, file sharing, media |
| Operations | Monitoring workloads, Watchtower, Autoheal, SMART monitoring |

Specific application names and deployment configurations are being revalidated. The former service list should not be interpreted as current inventory.

## 📊 Operating baseline

| Metric | December 16 snapshot |
|---|---:|
| Running containers | 29 |
| Total containers | 37 |
| CPU utilization (one-second sample) | 4% |
| Available memory | ~12.1 GiB |
| Uptime | ~12.6 days |

These are point-in-time observations, not availability or performance guarantees. Current engineering priorities are recovery verification, storage capacity, network exposure review and controlled maintenance.

## 🎯 Project objectives

- Develop Linux, networking, Docker and automation skills through hands-on work.
- Design maintainable, secure infrastructure and document its trade-offs.
- Practice monitoring, change management, backup and recovery.
- Build an engineering portfolio that reflects verified work and continuous improvement.

## 📚 Documentation

| Document | Scope |
|---|---|
| [Design standards](docs/00-DESIGN-STANDARDS.md) | Diagram conventions |
| [Vision](docs/01-VISION.md) | Project purpose |
| [Architecture](docs/02-ARCHITECTURE.md) | Current physical and logical design |
| [Networking](docs/03-NETWORK.md) | Network baseline and verification |
| [Services](docs/04-SERVICES.md) | Docker inventory and workload categories |
| [Security](docs/05-SECURITY.md) | Observed controls and verification |
| [Storage](docs/06-STORAGE.md) | Filesystem inventory and capacity |
| [Monitoring](docs/07-MONITORING.md) | Operational baseline and alerting |
| [Backups](docs/08-BACKUPS.md) | Recovery coverage and verification plan |
| [Disaster recovery](docs/09-DISASTER-RECOVERY.md) | Proposed recovery runbook |
| [Hardware inventory](docs/10-HARDWARE.md) | Active and retired equipment |
| [Roadmap](ROADMAP.md) | Prioritized engineering backlog |

## 🗺 Roadmap

**Current focus — Foundation and reliability:** verify backups and recovery, manage storage, validate network boundaries, document workloads and standardize maintenance.

**Future exploration:** Ansible, Terraform, virtualization, cloud integration, Kubernetes and CI/CD. These are learning goals, not deployed components.

See the [engineering roadmap](ROADMAP.md) for acceptance criteria.

## 📈 Learning journey

Build with purpose. Document with pride. Improve continuously.

This project follows a simple principle: distinguish verified observations from assumptions and document why decisions were made. Configuration examples and automation will be added only after validation and sanitization.

## 🤝 Contributing

Suggestions and discussions are welcome. Please do not include secrets or private network details in public issues.

## 📄 License

[MIT License](LICENSE)
