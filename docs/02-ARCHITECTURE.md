# Home-Datacenter Architecture

## Purpose

This document describes the current architecture using focused views rather than a single overloaded diagram.

**Baseline:** December 16, 2026. Sources: owner-confirmed hardware changes, prior repository topology and a non-privileged read-only SSH audit of the Lenovo. Observations are point-in-time; unverified details are identified explicitly.

## Physical infrastructure overview

![Physical infrastructure overview](../diagrams/exports/physical-infrastructure.svg)

The Lenovo ThinkCentre is now the primary host for both infrastructure services and application workloads. The Raspberry Pi 4 was retired, and the owner confirmed that its services migrated to the Lenovo. The DD-WRT router and Gigabit switch remain in service according to the owner. The upstream modem and links follow the previous documented topology; physical cabling has not been independently inspected.

## Logical service architecture

![Logical service architecture](../diagrams/exports/service-architecture.svg)

The audit observed Docker, Tailscale, local DNS resolution and application workload categories. Logical associations in this diagram do not assert a verified traffic path, particular container dependency or access policy.

See [services](04-SERVICES.md), [networking](03-NETWORK.md) and [security](05-SECURITY.md).

## Storage

![Storage layout](../diagrams/exports/storage-layout.svg)

The host uses a local system disk, additional local devices and a mounted network share. Detailed volume-to-application and device-to-mount mappings remain pending verification. See [storage](06-STORAGE.md).

## Architectural decision: consolidate compute

| Aspect | Description |
|---|---|
| Previous design | Raspberry Pi for infrastructure services; Lenovo for applications |
| Current design | Single Lenovo host for both workload classes |
| Potential benefit | Less hardware and fewer hosts to maintain |
| Trade-off | A Lenovo outage can affect both infrastructure and application workloads |
| Mitigation to validate | Recoverable backups, restore procedures, maintenance plan and alerts |
| Decision rationale | Migration is owner-confirmed; original reasons and migration date were not supplied |

## Diagram register

| View | Status |
|---|---|
| Physical infrastructure | Updated baseline |
| Service architecture | Baseline categories; dependencies pending |
| Storage layout | Baseline inventory; mappings pending |
| Network topology | Detailed addressing and traffic paths pending |
| Security model / remote access | Effective policy and reachability pending |

Editable Draw.io sources are stored in [diagrams/drawio](../diagrams/drawio/).
