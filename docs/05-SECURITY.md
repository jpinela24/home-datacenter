# Security

**Baseline:** December 16, 2026. This is an observation summary, not a security certification.

| Control | Observation | Pending verification |
|---|---|---|
| UFW | Reported active | Effective filtering and Docker-published traffic |
| AppArmor | Reported active | Enforced profiles |
| Fail2ban | Reported active | Active jails, alerting |
| SSH | Readable configuration disabled password and keyboard-interactive authentication | Effective settings, conditional overrides and root login policy |
| Tailscale | Daemon/interface present | Access policy, peer access and reachability |
| Automatic OS updates | Unattended upgrades active | Patch classification and maintenance schedule |

## Network boundaries

The audit observed broad socket bindings but did not establish actual reachability. Review host firewall behavior, published container ports, router forwarding and tailnet access together. Do not describe the environment as having no public exposure until verified.

## Publication standard

Do not commit credentials, addresses, hostnames, device identifiers, private file paths, raw environment variables or detailed listener mappings. Keep original audit evidence private. Publish sanitized examples and high-level findings only.

No production security settings were changed during the audit.
