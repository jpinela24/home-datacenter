# Network

**Baseline:** December 16, 2026.

## Observed architecture

- DD-WRT router and Gigabit switch remain active (owner-confirmed).
- Ethernet was up with an IPv4 default route (audit-observed).
- Tailscale interface and daemon were present; peer connectivity was not tested.
- Six active Linux bridges and 25 active virtual Ethernet endpoints appeared in the snapshot.
- Local loopback DNS resolution configuration and systemd-resolved were present; upstream resolvers and successful lookups were not tested.

## Pending verification

| Area | Verification required |
|---|---|
| LAN subnet and addressing | Confirm privately; publish only an abstract topology |
| DHCP and reservations | Confirm gateway configuration and server address allocation |
| VLANs and segmentation | Confirm whether any segmentation exists |
| Service access | Map intended LAN, tailnet and local-only clients |
| Internet exposure | Review router forwarding and effective reachability |
| DNS | Identify upstream resolution, local naming and dependencies |
| Routing | Confirm interface ownership and policy routing before maintenance |

The physical overview is available in [Architecture](02-ARCHITECTURE.md). A detailed network diagram will be produced after the above items are verified. No external access, static IP or firewall guarantee is implied by this snapshot.
