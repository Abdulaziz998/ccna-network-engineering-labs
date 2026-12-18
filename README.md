# CCNA Network Engineering Labs

**Abdulaziz | Hands-on networking portfolio | Cisco Packet Tracer**

I am building practical networking skills through Jeremy's IT Lab and documenting each completed exercise here. Each lab connects the task to the evidence: what I built, the skills practiced, and what the results actually demonstrate.

## Start Here

[Explore Lab 01: Packet Tracer Introduction](Labs/Lab-01-Packet-Tracer-Introduction.md) — a two-branch topology with 12 devices, labeled endpoints, and documented connections.

**Current progress:** thirty-five lab writeups with screenshot evidence. The documented exercises cover: topology construction, connecting devices, OSI/DHCP analysis, basic device security, Ethernet switching, IPv4 router configuration, interface management, static routing, routing troubleshooting, VLSM, VLANs, multilayer switching, VTP, STP, RSTP, and EtherChannel. Saved Packet Tracer files are pending. Verification results are recorded separately for each lab.

## Lab Progress

| Lab | Topic | Skills demonstrated | Status | Evidence |
| --- | --- | --- | --- | --- |
| 01 | [Packet Tracer Introduction](Labs/Lab-01-Packet-Tracer-Introduction.md) | Device placement, labeling, topology construction, automatic cable selection | Topology complete | [Topology screenshot](Photos/Day-01/01-completed-network-topology.png); `.pkt` pending |
| 02 | [Connecting Devices](Labs/Lab-02-Connecting-Devices.md) | Cable selection, device connections, distance considerations | Cabling documented | [Topology screenshot](Photos/Day-02/01-completed-network-topology.png); `.pkt` pending |
| 03 | [OSI Model & DHCP Packet Analysis](Labs/Lab-03-OSI-Model-DHCP-Packet-Analysis.md) | Simulation mode, OSPF PDU analysis, DHCP release/renew | Exercise complete; renewal result pending | [Simulation screenshot](Photos/Day-03/01-simulation-mode-traffic-analysis.png); `.pkt` pending |
| 04 | [Basic Device Security](Labs/Lab-04-Basic-Device-Security.md) | CLI modes, enable credentials, configuration saves | R1 verified; SW1 evidence pending | [R1 screenshot](Photos/Day-04/01-r1-password-configuration.png) and CLI excerpts; `.pkt` pending |
| 06 | [Ethernet LAN Switching](Labs/Lab-06-Ethernet-LAN-Switching-1.md) | ARP/ICMP analysis, MAC learning, table clearing | Ping and table checks verified | [Screenshots](Photos/Day-06/); `.pkt` pending |
| 08 | [IPv4 Address Configuration](Labs/Lab-08-IPv4-Address-Configuration.md) | Router interfaces, default gateways, cross-subnet ping tests | Interfaces and documented pings verified | [Screenshots](Photos/Lab-08/); `.pkt` pending |
| 09 | [Interface Configuration & Device Management](Labs/Lab-09-Interface-Configuration-and-Device-Management.md) | Speed/duplex, port descriptions, unused-port shutdown | Interface states and host checks documented | [Screenshots](Photos/Lab-09/); `.pkt` pending |
| 11.1 | [Configuring Static Routes](Labs/Lab-11.1-Configuring-Static-Routes.md) | Static routes, routing-table analysis, multi-router connectivity | PC1-to-PC2 ping verified | [Screenshots](Photos/Lab-11.1/); `.pkt` pending |
| 11.2 | [Troubleshooting Static Routes](Labs/Lab-11.2-Troubleshooting-Static-Routes.md) | Route diagnosis, next-hop and interface corrections, retesting | Final ping verified; R1 cleanup verification pending | [Screenshots](Photos/Lab-11.2/); `.pkt` pending |
| 15 | [VLSM & Static Routing](Labs/Lab-15-VLSM-and-Static-Routing.md) | VLSM allocation, interface addressing, static routes, connectivity testing | PC2-to-PC4 ping verified; PC2 gateway check pending | [Screenshots](Photos/Lab-15/); `.pkt` pending |
| 16 | [VLANs Part 1 & Inter-VLAN Routing](Labs/Lab-16-VLANs-Part-1-Inter-VLAN-Routing.md) | VLAN membership, access ports, physical-interface routing, broadcast domains | Inter-VLAN replies verified; initial ping losses recorded | [Screenshots](Photos/Lab-16/); `.pkt` pending |
| 17 | [VLANs Part 2: Trunks & Router-on-a-Stick](Labs/Lab-17-VLANs-Part-2-Trunks-and-Router-on-a-Stick.md) | Trunk lists, native VLAN diagnosis, subinterfaces | VLAN 10 verified; VLAN 30 and inter-VLAN checks pending | [Screenshots](Photos/Lab-17/); `.pkt` pending |
| 18 | [Multilayer Switching & SVIs](Labs/Lab-18-Multilayer-Switching-SVIs-and-Inter-VLAN-Routing.md) | Routed ports, SVIs, routing enablement, default routes | SVIs and simulated internet ping verified; inter-VLAN host tests pending | [Screenshots](Photos/Lab-18/); `.pkt` pending |
| 19 | [VTP, Trunking & VLAN Management](Labs/Lab-19-VTP-Trunking-and-VLAN-Management.md) | VTP modes, VLAN synchronization, DTP verification, access assignments | Configuration exercises verified; host ping evidence not supplied | [Screenshots](Photos/Lab-19/); `.pkt` pending |
| 20 | [Analyzing STP Port Roles](Labs/Lab-20-Analyzing-STP-Port-Roles.md) | Root election, path costs, port-ID tie-breakers, CLI verification | Root bridge and all participating port roles verified | [Screenshots](Photos/Lab-20/); `.pkt` pending |
| 21 | [Configuring Spanning Tree](Labs/Lab-21-Configuring-Spanning-Tree.md) | Per-VLAN roots, path costs, port-priority diagnosis, PortFast, BPDU Guard | Roots and edge settings verified; priority and path checks pending | [Screenshots](Photos/Lab-21/); `.pkt` pending |
| 22 | [RSTP Root Behavior & Link Types](Labs/Lab-22-RSTP-Root-Bridge-and-Link-Types.md) | Backup versus alternate roles, shared links, edge-port configuration | Port roles and edge settings verified; manual link-type overrides unconfirmed | [Screenshots](Photos/Lab-22/); `.pkt` pending |
| 23 | [EtherChannel & Load Balancing](Labs/Lab-23-EtherChannel-LACP-PAgP-and-Load-Balancing.md) | LACP, PAgP diagnosis, routed channels, static routes, hashing | LACP, PC2 ping, and hashing verified; PAgP and routed-member checks pending | [Screenshots](Photos/Lab-23/); `.pkt` pending |
| 24 | [Floating Static Routes & Failover](Labs/Lab-24-Floating-Static-Routes-and-Failover-Testing.md) | OSPF, administrative distance, backup routing, path verification | OSPF and route changes verified; backup-path test pending | [Screenshots](Photos/Lab-24/); `.pkt` pending |
| 25 | [EIGRP Neighbors & Load-Balancing Preparation](Labs/Lab-25-EIGRP-Neighbors-Auto-Summary-and-Load-Balancing.md) | EIGRP AS, loopbacks, auto-summary, passive interfaces, variance | Adjacencies verified; advertisements and unequal-cost load balancing pending | [Screenshots](Photos/Lab-25/); `.pkt` pending |
| 26 | [OSPF ASBR & Default Routes](Labs/Lab-26-OSPF-ASBR-Default-Route-and-Passive-Interfaces.md) | Area 0, passive interfaces, external defaults, equal-cost multipath | ASBR and R2/R4 defaults verified; final configuration and connectivity checks pending | [Screenshots](Photos/Lab-26/); `.pkt` pending |
| 27 | [OSPF Reference Bandwidth & Route Selection](Labs/Lab-27-OSPF-Reference-Bandwidth-and-Default-Route-Selection.md) | Interface costs, ASBR defaults, E2 path selection, Hello fields | R1/R4 bandwidth changes and R4 default verified; gateway and Hello checks pending | [Screenshots](Photos/Lab-27/); `.pkt` pending |
| 28 | [OSPF Troubleshooting](Labs/Lab-28-OSPF-Troubleshooting-Serial-Links-Neighbors-and-Routes.md) | Serial links, neighbor diagnosis, LAN routes, ASBR defaults, LSDB analysis | LAN route, R5 neighbors, and both PC pings verified; repair details pending | [Screenshots](Photos/Lab-28/); `.pkt` pending |
| 29 | [OSPF Bandwidth, ASBR & Hello Review](Labs/Lab-29-OSPF-Reference-Bandwidth-ASBR-and-Hello-Review.md) | Consistent reference bandwidth, adjacencies, E2 path selection, evidence review | All-router bandwidth and R4 default verified; host and Hello checks pending | [Screenshots](Photos/Lab-29/); `.pkt` pending |
| 30 | [HSRP Gateway Redundancy](Labs/Lab-30-HSRP-Gateway-Redundancy-Preemption-and-Virtual-IPs.md) | Virtual gateways, priorities, preemption, ARP, recovery verification | Roles, VIP mapping, and R1 recovery verified; direct R2 takeover capture pending | [Screenshots](Photos/Lab-30/); `.pkt` pending |
| 31 | [IPv6 Dual-Stack Configuration](Labs/Lab-31-IPv6-Dual-Stack-Multi-LAN-Configuration.md) | IPv4/IPv6 addressing, interface configuration, host gateways | Addresses and PC2/PC3 gateways verified; PC1 gateways, forwarding, and ping checks pending | [Screenshots](Photos/Lab-31/); `.pkt` pending |
| 32 | [IPv6 EUI-64, Link-Local & Static Routes](Labs/Lab-32-IPv6-EUI-64-Link-Local-and-Static-Routes.md) | Interface ID calculation, link-local transit, IPv6 next hops, ping verification | LAN/transit addresses and PC1-to-PC2 ping verified; exact route configuration pending | [Screenshots](Photos/Lab-32/); `.pkt` pending |
| 33 | [IPv6 Static Routes, SLAAC & Backup Paths](Labs/Lab-33-IPv6-Static-Routes-SLAAC-and-Backup-Paths.md) | Prefix specificity, route-table analysis, floating-route design, SLAAC diagnosis | Static addresses and routes captured; SLAAC, backup preference, and connectivity checks pending | [Screenshots](Photos/Lab-33/); `.pkt` pending |
| 34 | [OSPF & Standard ACL Policies](Labs/Lab-34-OSPF-and-Standard-ACL-Policy-Enforcement.md) | OSPF adjacency, numbered ACLs, source filtering, interface direction | FULL adjacency and R1 ACL contents verified; LAN routes, R2 ACLs, and traffic tests pending | [Screenshots](Photos/Lab-34/); `.pkt` pending |
| 35 | [Extended ACLs & Service Filtering](Labs/Lab-35-Extended-ACLs-Destination-and-Port-Filtering.md) | Destination/port matching, ACL replacement, interface directions, DNS coverage | ACLs and key bindings captured; final placement, TCP DNS, and traffic checks pending | [Screenshots](Photos/Lab-35/); `.pkt` pending |
| 36 | [Network Discovery: CDP & LLDP](Labs/Lab-36-Network-Discovery-CDP-and-LLDP.md) | Neighbor discovery, interface mapping, CDP removal, LLDP transmit/receive | Router discovery and PC-port settings captured; switch-wide settings and full neighbor checks pending | [Screenshots](Photos/Lab-36/); `.pkt` pending |
| 37 | [NTP: Network Time Synchronization](Labs/Lab-37-NTP-Network-Time-Synchronization.md) | Software clocks, time zones, NTP hierarchy, authentication, calendar updates | Selected associations captured; authentication, R3 time zone, and calendar verification pending | [Screenshots](Photos/Lab-37/); `.pkt` pending |
| 38 | [DNS Configuration & Name Resolution](Labs/Lab-38-DNS-Configuration-and-Name-Resolution.md) | Client DNS, local host entries, default routing, name-based ping | PC DNS and name resolution captured; R1 resolver/self entry and packet analysis pending | [Screenshots](Photos/Lab-38/); `.pkt` pending |
| 39 | [DHCP Server, Client & Relay](Labs/Lab-39-DHCP-Server-Client-and-Relay.md) | DHCP pools, exclusions, router client, relay, lease troubleshooting | Leases captured; POOL1, helper, and PC2 gateway discrepancies documented; final checks pending | [Screenshots](Photos/Lab-39/); `.pkt` pending |
| 40 | [SNMP MIB Queries & Remote Management](Labs/Lab-40-SNMP-MIB-Queries-and-Remote-Management.md) | Communities, Get/Set, uptime, interface inventory, hostname change | Core queries and Router1 hostname confirmed; advanced settings and saved persistence unverified | [Screenshots](Photos/Lab-40/); `.pkt` pending |

## Skills Demonstrated So Far

- Navigate Packet Tracer's logical workspace and device catalog.
- Place and identify routers, switches, firewalls, PCs, servers, and a laptop.
- Arrange and label a two-branch network topology.
- Connect devices using automatic connection selection.
- Analyze simulated traffic and relate DHCP encapsulation to the OSI model.
- Configure privileged access and verify saved IOS settings.
- Configure IPv4 router interfaces and host gateways, then verify communication across subnets.
- Configure static routes between remote LANs and verify the return path with ping.
- Allocate VLSM subnets based on host requirements and verify subnet boundaries.
- Manage switch uplinks, label connections, and disable unused interfaces.
- Assign switch ports to VLANs and verify routing between VLAN subnets.
- Configure multilayer-switch SVIs, routed uplinks, and a default route.
- Analyze STP root elections, cumulative path costs, and port-ID tie-breakers.
- Configure per-VLAN STP roots and verify PortFast and BPDU Guard settings.
- Configure dual-stack router interfaces and inspect separate IPv4 and IPv6 host gateways.
- Document visible results and distinguish a constructed topology from verified connectivity.

## Planned Learning

Upcoming work will cover Cisco IOS, Ethernet switching, IPv4 addressing and subnetting, routing, VLANs, STP, EtherChannel, OSPF, IPv6, ACLs, DHCP, NAT/PAT, security, and troubleshooting. These are planned topics; completed work appears in the lab progress table as evidence becomes available.

## Repository Structure

```text
ccna-network-engineering-labs/
├── README.md
├── Photos/
│   ├── Day-01/
│   │   └── 01-completed-network-topology.png
│   ├── Day-02/
│   │   └── 01-completed-network-topology.png
│   ├── Day-03/
│   │   ├── 01-simulation-mode-traffic-analysis.png
│   │   ├── 02-pc1-dhcp-release-renew.png
│   │   └── 03-ospf-hello-osi-layers.png
│   ├── Day-04/
│   │   ├── 01-r1-password-configuration.png
│   │   └── reference-examples/
│   ├── Day-06/  (six screenshots)
│   ├── Lab-08/  (eleven screenshots)
│   ├── Lab-09/  (thirteen screenshots)
│   ├── Lab-11.1/  (ten screenshots)
│   ├── Lab-11.2/  (nine screenshots)
│   ├── Lab-15/  (twelve screenshots)
│   ├── Lab-16/  (ten screenshots)
│   ├── Lab-17/  (ten screenshots)
│   ├── Lab-18/  (eight screenshots)
│   ├── Lab-19/  (sixteen screenshots)
│   ├── Lab-20/  (six screenshots)
│   ├── Lab-21/  (ten screenshots)
│   ├── Lab-22/  (ten screenshots)
│   ├── Lab-23/  (twelve screenshots)
│   ├── Lab-24/  (eight screenshots)
│   ├── Lab-25/  (twelve screenshots)
│   ├── Lab-26/  (eleven screenshots)
│   ├── Lab-27/  (ten screenshots)
│   ├── Lab-28/  (eight screenshots)
│   ├── Lab-29/  (twenty screenshots)
│   ├── Lab-30/  (nine screenshots)
│   ├── Lab-31/  (six screenshots)
│   ├── Lab-32/  (seven screenshots)
│   ├── Lab-33/  (nine screenshots)
│   ├── Lab-34/  (four screenshots)
│   ├── Lab-35/  (eight screenshots)
│   ├── Lab-36/  (eleven screenshots)
│   ├── Lab-37/  (ten screenshots)
│   ├── Lab-38/  (seven screenshots)
│   ├── Lab-39/  (six screenshots)
│   └── Lab-40/  (eight screenshots)
└── Labs/
    ├── Lab-01-Packet-Tracer-Introduction.md
    ├── Lab-02-Connecting-Devices.md
    ├── Lab-03-OSI-Model-DHCP-Packet-Analysis.md
    ├── Lab-04-Basic-Device-Security.md
    ├── Lab-06-Ethernet-LAN-Switching-1.md
    ├── Lab-08-IPv4-Address-Configuration.md
    ├── Lab-09-Interface-Configuration-and-Device-Management.md
    ├── Lab-11.1-Configuring-Static-Routes.md
    ├── Lab-11.2-Troubleshooting-Static-Routes.md
    ├── Lab-15-VLSM-and-Static-Routing.md
    ├── Lab-16-VLANs-Part-1-Inter-VLAN-Routing.md
    ├── Lab-17-VLANs-Part-2-Trunks-and-Router-on-a-Stick.md
    ├── Lab-18-Multilayer-Switching-SVIs-and-Inter-VLAN-Routing.md
    ├── Lab-19-VTP-Trunking-and-VLAN-Management.md
    ├── Lab-20-Analyzing-STP-Port-Roles.md
    ├── Lab-21-Configuring-Spanning-Tree.md
    ├── Lab-22-RSTP-Root-Bridge-and-Link-Types.md
    ├── Lab-23-EtherChannel-LACP-PAgP-and-Load-Balancing.md
    ├── Lab-24-Floating-Static-Routes-and-Failover-Testing.md
    ├── Lab-25-EIGRP-Neighbors-Auto-Summary-and-Load-Balancing.md
    ├── Lab-26-OSPF-ASBR-Default-Route-and-Passive-Interfaces.md
    ├── Lab-27-OSPF-Reference-Bandwidth-and-Default-Route-Selection.md
    ├── Lab-28-OSPF-Troubleshooting-Serial-Links-Neighbors-and-Routes.md
    ├── Lab-29-OSPF-Reference-Bandwidth-ASBR-and-Hello-Review.md
    ├── Lab-30-HSRP-Gateway-Redundancy-Preemption-and-Virtual-IPs.md
    ├── Lab-31-IPv6-Dual-Stack-Multi-LAN-Configuration.md
    ├── Lab-32-IPv6-EUI-64-Link-Local-and-Static-Routes.md
    ├── Lab-33-IPv6-Static-Routes-SLAAC-and-Backup-Paths.md
    ├── Lab-34-OSPF-and-Standard-ACL-Policy-Enforcement.md
    ├── Lab-35-Extended-ACLs-Destination-and-Port-Filtering.md
    ├── Lab-36-Network-Discovery-CDP-and-LLDP.md
    ├── Lab-37-NTP-Network-Time-Synchronization.md
    ├── Lab-38-DNS-Configuration-and-Name-Resolution.md
    ├── Lab-39-DHCP-Server-Client-and-Relay.md
    └── Lab-40-SNMP-MIB-Queries-and-Remote-Management.md
```

**[Labs](Labs/)** contains the writeups, named by lab number and topic. **[Photos](Photos/)** contains the original lab screenshots, grouped by lab.

New writeups appear directly under `Labs` by lab number and topic. Labs 05 and 07 have not been documented; numbering reflects the portfolio sequence rather than implying every preceding lab is complete. The saved Lab 01 Packet Tracer file will be added to `Labs` when supplied.

## Documentation Approach

Each lab presents an overview, topology image, objectives, device inventory, completed tasks, verification, and lessons learned. Configuration labs will also include addressing tables, relevant commands, and troubleshooting results.

## Learning Resources and Credits

- **Course:** Jeremy's IT Lab, Day 1 — Packet Tracer Introduction.
- **Portfolio organization inspiration:** [TushanDorsey's Network Engineering Labs](https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026). All lab writeups describe my own completed work.
- **GitHub:** [Abdulaziz998](https://github.com/Abdulaziz998)
