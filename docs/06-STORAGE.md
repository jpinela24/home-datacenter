# Storage

**Baseline:** December 16, 2026. Measurements are rounded point-in-time filesystem values, not physical disk health.

![Storage layout](../diagrams/exports/storage-layout.svg)

| Filesystem | Capacity | Available | Used |
|---|---:|---:|---:|
| Root (ext4) | 98 GiB | 34 GiB | 64% |
| Boot (ext4) | 2 GiB | 1.7 GiB | 11% |
| EFI (VFAT) | 1.1 GiB | 1.1 GiB | 1% |
| FUSE block mount | 1.9 TiB | 543 GiB | 71% |
| CIFS network share | 1.9 TiB | 191 GiB | 90% |
| exFAT data filesystem | 466 GiB | 324 GiB | 31% |
| NTFS3 data filesystem | 466 GiB | 326 GiB | 31% |

The CIFS share is the immediate capacity-management priority. Growth rate, quotas, dependent workloads and share-side redundancy are unknown. Do not add filesystem capacities together as a measure of unique physical capacity.

The audit observed an NVMe system disk with LVM, two additional rotating disks and one additional SSD. Device-to-mount mapping, volume-group free space, actual SMART health and application storage mappings were not collected. No active Linux MD array was observed; redundancy elsewhere remains unknown.

## Next actions

- Establish mount ownership and dependencies privately.
- Measure share growth and configure capacity notifications.
- Verify SMART coverage, drive wear and self-test results.
- Validate redundant and off-host recovery coverage before storage changes.
