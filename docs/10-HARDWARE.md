# Hardware Inventory

**Baseline:** December 16, 2026.

## Active equipment

| Component | Role | Evidence |
|---|---|---|
| Lenovo ThinkCentre Mini PC | Infrastructure and application host | Owner and audit; exact chassis model pending |
| Intel Core i3-8100T | 4 cores / 4 logical CPUs, 3.10 GHz | Audit |
| Memory | 15,343 MiB reported (~16 GB class) | Audit |
| System disk | 238.5 GiB NVMe, LVM | Audit |
| Additional HDD | 1.8 TiB, NTFS | Audit |
| Additional SSD | 465.8 GiB, FAT/exFAT partitions | Audit |
| Additional HDD | 465.8 GiB, NTFS | Audit |
| DD-WRT router | Gateway; Netgear R7000 in prior diagram | Active owner-confirmed; current model not reverified |
| Gigabit switch | LAN; TP-Link TL-SG108 in prior diagram | Active owner-confirmed; current model not reverified |
| ISP modem | Upstream device | Prior diagram; current model and link pending |

Operating system reported: Ubuntu 26.04.1 LTS, x86-64. Exact drive models, serials and private identifiers are omitted. Device-to-mount associations and SMART health require verification.

## Retired equipment

| Component | Former role | Status |
|---|---|---|
| Raspberry Pi 4 | Infrastructure node | Retired; services migrated to Lenovo (owner-confirmed); exact date unknown |

## Capacity assessment

Sampling indicated available CPU and memory headroom. Hardware expansion is not justified by this single observation alone; monitor demand and storage trends.
