# Routing, Switching and Server Services

## VLANs and switching
Recorded HQ1 VLANs: 10 ADMIN, 20 HR, 30 FINANCE, 40 IT, 50 MANAGEMENT, 60 SALES and 170 SERVER-FARM. VLAN 99 CORE-TRANSIT appears in earlier notes and requires verification.

Useful switch checks:
```text
show vlan brief
show interfaces trunk
show interfaces status
```

## Layer 3 gateways and DHCP relay
HQ1 departmental gateways were configured as SVIs on `SW-CORE1`. The server-farm SVI is `192.168.170.1/24`. DHCP relay on the HQ1 departmental SVIs points to `192.168.170.11`.

Example only:
```text
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.170.11
 no shutdown
```
Check the live configuration before applying any command.

## OSPF
The recorded configuration uses OSPF Process 1, Area 0. R-GAL and R-HQ1 screenshots showed OSPF neighbours in FULL state. R-GAL's routing table included an OSPF route to `192.168.170.0/24` via `10.255.1.1`.

Verification commands:
```text
show ip ospf neighbor
show ip protocols
show ip route
show ip ospf interface brief
show ip interface brief
```
A FULL adjacency alone does not prove all required LAN routes or client end-to-end connectivity.

## Server services

| Server | Address | Service |
|---|---|---|
| SRV-WEB | 192.168.170.2/24 | HTTP / HTTPS |
| SRV-DNS | 192.168.170.10/24 | DNS |
| SRV-DHCP | 192.168.170.11/24 | DHCP |

Recorded DNS A record: `www.nexora.local` → `192.168.170.2`.

Six HQ1 DHCP pools were recorded: `ADMIN_V10`, `HR_V20`, `FINANCE_V30`, `IT_V40`, `MANAGEMENT_V50` and `SALES_V60`. Each uses a /24 mask, starts at `.100`, points to its VLAN gateway, and uses DNS `192.168.170.10`.

HTTP was tested successfully from department PCs using `http://www.nexora.local`. HTTPS was switched on, but a separate successful browser test was not confirmed. FTP and Email appear in the topology, but their complete service tests are not evidenced.

## Saving configurations
On routers and switches, after checking the device:
```text
enable
copy running-config startup-config
```
Save the Packet Tracer simulation separately using **File → Save As**.
