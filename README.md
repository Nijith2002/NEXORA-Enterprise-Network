# NEXORA Enterprise Network

A multi-site enterprise network simulation built in **Cisco Packet Tracer**. The topology connects two head offices, branch locations, departmental VLANs, and a central server farm.

> **Status:** Core services and several HQ1 tests are verified. Some branch end-to-end tests remain pending. The GAL client DHCP issue is documented below; do not describe all sites as fully validated until it is retested.

## Network overview
- Two head offices and branch locations: KDY, GAL, AF, KUR, BAT and AT.
- Departmental VLANs and Layer 3 gateways.
- Core, distribution and access switching.
- OSPF dynamic routing (Process 1, Area 0 in recorded configurations).
- Central DHCP, DNS and web services.

## Technologies
Cisco Packet Tracer · VLAN / 802.1Q · Layer 3 switching · OSPF · DHCP relay · DNS · HTTP/HTTPS

## Repository structure
```text
NEXORA-Enterprise-Network/
├── NEXORA_ENTERPRISE_NETWORK_FINAL.pkt
├── README.md
├── .gitignore
├── docs/
│   ├── NETWORK_DESIGN.md
│   ├── IP_ADDRESSING.md
│   ├── ROUTING_AND_SERVICES.md
│   ├── TEST_RESULTS.md
│   └── GITHUB_UPLOAD.md
└── images/
    └── topology-overview.png
```

Copy the final `.pkt` file into the root folder and add topology/test screenshots to `images/`.

## Verified highlights
- HQ1 VLANs 10, 20, 30, 40, 50 and 60 were configured on `SW-CORE1`.
- Server-farm gateway `192.168.170.1/24` was configured and pinged successfully from `SRV-DNS`.
- Six HQ1 DHCP pools were created; six departmental PCs obtained leases and passed local gateway/DNS checks.
- `www.nexora.local` resolves to `192.168.170.2`; the HTTP page was opened from department PCs.
- R-GAL showed OSPF neighbours in FULL state in captured output.
- R-GAL successfully pinged `192.168.170.11` (5/5) in the captured test.

## Known issue: GAL client
`PC-GAL-01` failed to obtain a DHCP lease and received APIPA address `169.254.0.7`. Its static test configuration (`192.168.60.250/24`, gateway `192.168.60.1`) could ping its local gateway but not `192.168.170.11`. R-GAL itself could ping that server. The captured R-GAL configuration showed DHCP helper addresses on subinterfaces `.10` through `.50`, but no helper line was visible on `.60`. This is a likely DHCP relay issue, not a confirmed root cause. Client-to-server connectivity also remains unverified.

## Documentation
- [Network design](docs/NETWORK_DESIGN.md)
- [IP addressing](docs/IP_ADDRESSING.md)
- [Routing and services](docs/ROUTING_AND_SERVICES.md)
- [Test results](docs/TEST_RESULTS.md)
- [GitHub upload](docs/GITHUB_UPLOAD.md)

## Open the simulation
Open `NEXORA_ENTERPRISE_NETWORK_FINAL.pkt` with Cisco Packet Tracer. Check any item marked **verify** or **pending** against the saved simulation before final submission.

This is an academic network simulation. The IP addresses are private lab addresses, not public services.
