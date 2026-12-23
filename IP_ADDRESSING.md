# IP Addressing

Only addresses supported by the available configuration records are listed as confirmed. Historical or proposed values are labelled.

## HQ1 departmental networks

| VLAN | Department | Network | Mask | Gateway |
|---:|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 |
| 30 | FINANCE | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 |
| 40 | IT | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 |
| 50 | MANAGEMENT | 192.168.50.0/24 | 255.255.255.0 | 192.168.50.1 |
| 60 | SALES | 192.168.60.0/24 | 255.255.255.0 | 192.168.60.1 |

## Server farm

| Device | Role | IP / Mask | Gateway | DNS |
|---|---|---|---|---|
| SRV-WEB | HTTP/HTTPS | 192.168.170.2/24 | 192.168.170.1 | 192.168.170.10 |
| SRV-DNS | DNS | 192.168.170.10/24 | 192.168.170.1 | Verify |
| SRV-DHCP | DHCP | 192.168.170.11/24 | 192.168.170.1 | 192.168.170.10 |
| Server-farm SVI | Gateway | 192.168.170.1/24 | — | — |

## Recorded HQ1 DHCP pools

| Pool | VLAN | Start IP | Gateway | DNS | Mask | Max users |
|---|---:|---|---|---|---|---:|
| ADMIN_V10 | 10 | 192.168.10.100 | 192.168.10.1 | 192.168.170.10 | /24 | 100 |
| HR_V20 | 20 | 192.168.20.100 | 192.168.20.1 | 192.168.170.10 | /24 | 100 |
| FINANCE_V30 | 30 | 192.168.30.100 | 192.168.30.1 | 192.168.170.10 | /24 | 100 |
| IT_V40 | 40 | 192.168.40.100 | 192.168.40.1 | 192.168.170.10 | /24 | 100 |
| MANAGEMENT_V50 | 50 | 192.168.50.100 | 192.168.50.1 | 192.168.170.10 | /24 | 100 |
| SALES_V60 | 60 | 192.168.60.100 | 192.168.60.1 | 192.168.170.10 | /24 | 100 |

## Recorded routed links

| Device | Interface | Address | Prefix | Note |
|---|---|---|---|---|
| R-HQ1 | Gi0/0 | 10.255.0.1 | /30 | Link to SW-CORE1 |
| SW-CORE1 | Routed interface (recorded Gi0/1) | 10.255.0.2 | /30 | Verify exact interface |
| R-HQ1 | S0/2/0 | 10.255.1.1 | /30 | Previously up/up |
| R-HQ1 | S0/2/1 | 10.255.1.5 | /30 | Previously up/up |
| R-HQ1 | S0/3/1 | 10.255.1.9 | /30 | Previously up/up |
| R-HQ2 | S0/2/0 | 10.255.1.17 | /30 | Previously recorded |
| R-HQ2 | S0/2/1 | 10.255.1.13 | /30 | Previously recorded |
| R-HQ2 | S0/3/1 | 10.255.1.21 | /30 | Previously recorded |

HQ2 proposed VLANs were `192.168.110.0/24` to `192.168.160.0/24`, with gateways ending `.1`; verify before use. Branch LAN subnets, gateways and DHCP ranges were not fully inventoried and must not be guessed.

## Address overlap warning
R-GAL's captured subinterface configuration uses gateways `192.168.10.1` through `192.168.60.1`, matching the recorded HQ1 ranges. If these are separate routed sites, address overlap must be resolved or explicitly accounted for in the design.
