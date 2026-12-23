# Test Results and Troubleshooting

## Successful tests recorded

| Test | Source | Destination | Result |
|---|---|---|---|
| Server gateway | SRV-DNS | 192.168.170.1 | 4/4 replies, 0% loss |
| HQ1 ADMIN | PC-ADMIN-01 | Gateway and DNS | Pass |
| HQ1 HR | PC-HR-01 | Gateway and DNS | Pass |
| HQ1 FINANCE | PC-FIN-01 | Gateway and DNS | Pass |
| HQ1 IT | PC-IT-01 | Gateway and DNS | Pass |
| HQ1 MANAGEMENT | PC-MGT-01 | Gateway and DNS | Pass |
| HQ1 SALES | PC-SALES-01 | Gateway and DNS | Pass |
| DNS | PC-ADMIN-01 | www.nexora.local | Resolved to 192.168.170.2 |
| HTTP | Department PCs | http://www.nexora.local | Page opened |
| OSPF | R-GAL / R-HQ1 | Neighbours | FULL shown in captured output |
| R-GAL to DHCP server | R-GAL | 192.168.170.11 | 5/5 replies |
| GAL local gateway | PC-GAL-01 (static test) | 192.168.60.1 | 4/4 replies |

## Failed or pending tests

| Test | Result | Status |
|---|---|---|
| GAL PC DHCP | DHCP failed; APIPA `169.254.0.7` | Failed / investigate |
| GAL PC to 192.168.170.11 | Request timed out | Failed / investigate |
| HTTPS browser test | Not evidenced | Pending |
| Inter-VLAN PC tests | No complete test matrix | Pending |
| HQ1-to-HQ2 bidirectional tests | Not fully evidenced | Pending |
| Branch-to-HQ tests | Not fully evidenced | Pending |
| FTP and Email | Service tests incomplete | Pending |
| WAN/core failover | Not evidenced | Pending |

## GAL client troubleshooting evidence
The captured `PC-GAL-01` static test used `192.168.60.250/24`, gateway `192.168.60.1`, DNS `192.168.170.10`. The PC reached its local gateway but not `192.168.170.11`; R-GAL itself reached `192.168.170.11`. DHCP selection then failed and the PC received APIPA `169.254.0.7`.

The R-GAL configuration screenshot showed helper addresses pointing to `192.168.170.11` on subinterfaces `.10` to `.50`, but no helper line was visible under `.60`. This is a likely relay omission, not a confirmed root cause. Also verify the server's return route, VLAN 60 access-port assignment, trunk VLAN allowance and addressing overlap.

Useful read-only checks:
```text
show ip interface brief
show vlan brief
show interfaces trunk
show ip route
show ip ospf neighbor
show running-config
```

## Screenshots to add
Save evidence in an `images/` directory:
- Full topology.
- VLAN and trunk outputs.
- Router/core interface status.
- OSPF neighbour and routing-table outputs.
- DHCP lease details for each site.
- DNS lookup and HTTP/HTTPS browser tests.
- Successful HQ-to-HQ and branch-to-HQ pings.

Only change a test to PASS after repeating it successfully on the final saved `.pkt` file.
