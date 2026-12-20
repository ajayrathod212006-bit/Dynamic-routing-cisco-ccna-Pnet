# Dynamic-routing-cisco-ccna-Pnet
Dynamic routing topology with three Cisco C3725 routers in a linear chain, four L2 switches, and eight VPCS hosts across four LAN subnets (192.168.10.0–.40.0)
Nodes (15): 3 Routers (Router 1, Router 2, Router 3), 4 L2 Switches (Switch 1, Switch 2, R11, R13), 8 VPCS

Connections:
Router 1 (fa0/0) ↔ Router 2 (fa0/1) · Router 2 (fa0/0) ↔ Router 3 (fa0/0)
Router 1 (fa0/1) ↔ Switch 1 (e0/0) ↔ 192.168.10.2, .3
Router 1 (fa1/0) ↔ R11 (e0/1) ↔ 192.168.20.2, .3
Router 3 (fa0/1) ↔ Switch 2 (e0/0) ↔ 192.168.30.2, .3
Router 3 (fa1/0) ↔ R13 (e0/0) ↔ 192.168.40.2, .3

IP Labels:
Router-to-router links: 172.16.1.2 ↔ 172.16.1.1 and 172.16.2.1 ↔ 172.16.2.2
LAN gateways: 192.168.10.1, 192.168.20.1, 192.168.30.1, 192.168.40.1
