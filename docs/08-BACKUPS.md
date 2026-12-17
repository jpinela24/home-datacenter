# Backup Strategy

**Status:** Pending verification — December 16, 2026.

The audit observed an inactive backup application and evidence of a possible scheduled job; it did not verify successful application backups or establish that no backups exist.

## Proposed coverage checklist

- Application databases and consistent exports.
- Persistent Docker volumes and bind mounts.
- Sanitized deployment configuration and host configuration needed for recovery.
- Critical documents, photos and other irreplaceable files.
- Off-host copies, retention, encryption and access control.

## Verification procedure

1. Identify backup tools, job schedules, destinations and last successful run privately.
2. Map critical workloads and their data to backup coverage.
3. Define acceptable recovery point (RPO) and recovery time (RTO) for each critical workload.
4. Restore a sample file and database into an isolated environment, not the production paths.
5. Verify integrity and functionality; record actual recovery time and gaps.
6. Schedule repeat restore tests and alert on backup failures.

No RPO, RTO, retention policy or successful restore is claimed until measured or confirmed.
