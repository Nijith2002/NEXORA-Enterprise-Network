# Network Design

## Objective
Design and simulate a multi-site enterprise network that supports communication between two head offices, branch offices, departmental LANs and centralised network services.

## Topology
The Packet Tracer topology includes:
- Head Office 1 and Head Office 2.
- Branch routers/sites identified in the project as KDY, GAL, AF, KUR, BAT and AT.
- Core, distribution and access switches.
- Departmental PCs and a central server farm.

Add the final topology screenshot at `../images/topology-overview.png` and reference it here:
`![NEXORA topology](../images/topology-overview.png)`

## Architecture
- **Core:** Layer 3 connectivity and routing between network segments.
- **Distribution:** Aggregates access switches and connects them to the core.
- **Access:** Connects end-user PCs and assigns switch ports to VLANs.
- **WAN:** Routers connect head offices and branches. OSPF Process 1, Area 0 is present in recorded configurations.
- **Server farm:** Central DHCP, DNS and web services on `192.168.170.0/24`.

## HQ1 VLAN plan

| VLAN | Department | Network | Gateway |
|---:|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 |
| 30 | FINANCE | 192.168.30.0/24 | 192.168.30.1 |
| 40 | IT | 192.168.40.0/24 | 192.168.40.1 |
| 50 | MANAGEMENT | 192.168.50.0/24 | 192.168.50.1 |
| 60 | SALES | 192.168.60.0/24 | 192.168.60.1 |
| 170 | SERVER-FARM | 192.168.170.0/24 | 192.168.170.1 |

VLAN 99 is mentioned in earlier notes as CORE-TRANSIT, but its exact current mapping needs verification.

## Benefits
- VLANs separate departmental broadcast domains.
- Layer 3 gateways enable inter-VLAN routing.
- OSPF dynamically exchanges routes.
- Central DHCP reduces manual IP configuration.
- DNS provides hostname-based access to internal services.

## Design item to review
The captured R-GAL configuration appears to use `192.168.10.0/24` through `192.168.60.0/24`, which are also recorded as HQ1 networks. If GAL is a separate routed site, this is an overlapping-address issue. Confirm the intended design and final live configuration before calling the multi-site addressing plan complete.
