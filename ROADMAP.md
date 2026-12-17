# Engineering Roadmap

**Baseline:** December 16, 2026. Priorities are proposed and may change after verification.

## Foundation: completed discovery and documentation baseline

- [x] HD-001–HD-012 — Repository foundation, vision, architecture, design standards and initial diagram (prior Git history).
- [x] HD-013A — Read-only infrastructure discovery; Raspberry Pi retirement confirmed.
- [ ] Review and approve the December documentation refresh before publication.

## Reliability and operational readiness

| Ticket | Priority | Objective / acceptance criteria |
|---|---|---|
| HD-014 | High | Verify backup coverage and last success; perform isolated sample restore; record measured recovery time. |
| HD-015 | High | Map storage dependencies and measure capacity trends; validate share capacity notification delivery. |
| HD-016 | High | Privately review effective firewall, Docker publishing, router forwarding and Tailscale policies; document intended reachability. |
| HD-017 | Medium | Review updates; approve maintenance after recovery readiness; record service and mount checks after maintenance. |
| HD-018 | Medium | Verify physical drive health, SMART coverage and notification delivery. |
| HD-019 | Medium | Inventory image versions, define update scope and rollback strategy; validate version pinning on a test workload. |
| HD-020 | Medium | Review container health coverage; document intended stopped workloads; verify recovery behavior safely. |
| HD-021 | Medium | Review proposed current diagrams; reconcile source and export, and resolve unverified labels. |
| HD-022 | Medium | Complete original HD-013 network documentation; validate topology, DNS, addressing and access boundaries. |
| HD-023 | Medium | Establish critical workload alerts, capacity trends and maintenance checks; test notifications. |

Tickets describe planned work, not completed remediation. Production changes require separate operator approval.

## Future learning milestones

| Milestone | Focus | Entry condition |
|---|---|---|
| Foundation | Reliable single-host operations | Verified restore, inventory, monitoring and maintenance |
| Storage & virtualization | Storage architecture, virtualization and segmentation | Recovery baseline demonstrated |
| Automation & IaC | Ansible, Terraform, repeatable configuration | Validated configuration and test environment |
| Hybrid cloud | Cloud networking and object storage | Cost/security review and isolated cloud lab |
| Platform engineering | Kubernetes, GitOps, CI/CD, observability | Container operations and automation fundamentals |

No future technology is represented as installed.
