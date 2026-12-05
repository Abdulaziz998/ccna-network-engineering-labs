# Lab 15 - VLSM and Static Routing

## Overview

This lab divides `192.168.5.0/24` into four LANs and a router-to-router link using Variable Length Subnet Masking (VLSM). It combines subnet calculations, router interface configuration, PC addressing, static routes, and connectivity testing.

The screenshots document the interface settings, routing tables, configuration saves, and a successful PC2-to-PC4 ping. One PC2 gateway discrepancy remains to be verified, as described below.

## Network Topology

Two Cisco 2911 routers connect four LANs through four switches. R1 serves LANs 1 and 2, while R2 serves LANs 3 and 4. The routers connect through G0/0/0.

![Lab 15 topology and host requirements](../Photos/Lab-15/01-network-topology.png)

## 1. Calculate the Subnet Sizes

For the conventional IPv4 subnets used here, usable host capacity is:

```text
Usable addresses = 2^(host bits) - 2
Prefix length = 32 - host bits
```

Start with the largest requirement and work downward. A /26 contains 64 total addresses but only 62 usable addresses, so the LAN requiring 64 hosts needs a /25.

| Allocation order | Segment | Required usable addresses | Host bits | Prefix | Usable capacity |
| --- | --- | --- | --- | --- | --- |
| 1 | LAN 2 | 64 | 7 | /25 | 126 |
| 2 | LAN 1 | 45 | 6 | /26 | 62 |
| 3 | LAN 3 | 14 | 4 | /28 | 14 |
| 4 | LAN 4 | 9 | 4 | /28 | 14 |
| 5 | R1–R2 link | 2 | 2 | /30 | 2 |

For this plan, each LAN requirement includes its router interface. If LAN 3 instead needs 14 end devices **plus** a gateway, it needs 15 usable addresses and must be increased to a /27.

## 2. Allocate the Address Block

The allocations below do not overlap and all fit within the original /24.

| Segment | Network | Subnet mask | First usable | Last usable | Broadcast |
| --- | --- | --- | --- | --- | --- |
| LAN 2 | 192.168.5.0/25 | 255.255.255.128 | 192.168.5.1 | 192.168.5.126 | 192.168.5.127 |
| LAN 1 | 192.168.5.128/26 | 255.255.255.192 | 192.168.5.129 | 192.168.5.190 | 192.168.5.191 |
| LAN 3 | 192.168.5.192/28 | 255.255.255.240 | 192.168.5.193 | 192.168.5.206 | 192.168.5.207 |
| LAN 4 | 192.168.5.208/28 | 255.255.255.240 | 192.168.5.209 | 192.168.5.222 | 192.168.5.223 |
| R1–R2 | 192.168.5.224/30 | 255.255.255.252 | 192.168.5.225 | 192.168.5.226 | 192.168.5.227 |

These subnets reserve 228 of the 256 addresses. The remaining range, `192.168.5.228` through `192.168.5.255`, contains 28 addresses and can be represented by `192.168.5.228/30`, `192.168.5.232/29`, and `192.168.5.240/28`.

## 3. Configure Router Interfaces

### R1 — LANs 1 and 2

R1's G0/0 interface uses `192.168.5.190/26`, and G0/1 uses `192.168.5.126/25`. Both LAN interfaces are shown as `up/up` after `no shutdown`.

![R1 LAN interface configuration and status](../Photos/Lab-15/02-r1-lan-interfaces.png)

### R2 — LANs 3 and 4

R2's G0/0 interface uses `192.168.5.206/28`, and G0/1 uses `192.168.5.222/28`. Both LAN interfaces are shown as `up/up`.

![R2 LAN interface configuration and status](../Photos/Lab-15/03-r2-lan-interfaces.png)

The early interface screenshots show G0/0/0 still unassigned. The later routing tables confirm the transit network `192.168.5.224/30`, with R1 using `.225` and R2 using `.226`.

| Router | Interface | Role | Address |
| --- | --- | --- | --- |
| R1 | G0/0 | LAN 1 gateway | 192.168.5.190/26 |
| R1 | G0/1 | LAN 2 gateway | 192.168.5.126/25 |
| R1 | G0/0/0 | Transit to R2 | 192.168.5.225/30 |
| R2 | G0/0 | LAN 3 gateway | 192.168.5.206/28 |
| R2 | G0/1 | LAN 4 gateway | 192.168.5.222/28 |
| R2 | G0/0/0 | Transit to R1 | 192.168.5.226/30 |

## 4. Configure PC Addressing

The intended host settings assign the first usable address to each PC and the last usable LAN address to its gateway.

| PC | IPv4 address | Subnet mask | Expected gateway |
| --- | --- | --- | --- |
| PC1 | 192.168.5.129 | 255.255.255.192 | 192.168.5.190 |
| PC2 | 192.168.5.1 | 255.255.255.128 | 192.168.5.126 |
| PC3 | 192.168.5.193 | 255.255.255.240 | 192.168.5.206 |
| PC4 | 192.168.5.209 | 255.255.255.240 | 192.168.5.222 |

### PC2

![PC2 IP configuration and successful ping to R1](../Photos/Lab-15/04-pc2-address-and-router-ping.png)

**Gateway discrepancy:** PC2's displayed default gateway is `192.168.5.128`, but it should be `192.168.5.126`. The displayed value is outside PC2's `/25` subnet and is LAN 1's network address. The successful ping to `.126` confirms local reachability; it does not validate the configured gateway because the destination is in PC2's own subnet. A later remote ping succeeds, but no updated `ipconfig` output is supplied to confirm the gateway correction.

### PC1

![PC1 address, mask, gateway, and successful local ping](../Photos/Lab-15/05-pc1-address-and-gateway.png)

### PC3

![PC3 address, mask, gateway, and successful local ping](../Photos/Lab-15/06-pc3-address-and-gateway.png)

### PC4

![PC4 address, mask, gateway, and successful local ping](../Photos/Lab-15/07-pc4-address-and-gateway.png)

## 5. Verify Local Connectivity

All four PCs show four replies with zero packet loss when pinging their respective router LAN addresses. For PC2, this verifies access to the intended gateway address, with the configuration discrepancy noted above.

![PC1 local gateway connectivity verification](../Photos/Lab-15/08-local-gateway-test.png)

## 6. Configure Static Routes

The captured configuration uses exit-interface static routes through G0/0/0. The following commands represent the final static routes shown in the routing tables.

### R1 — Routes to LANs 3 and 4

```text
ip route 192.168.5.192 255.255.255.240 g0/0/0
ip route 192.168.5.208 255.255.255.240 g0/0/0
```

The screenshot also records removal of a broader `/27` route, leaving the two specific `/28` routes:

```text
no ip route 192.168.5.192 255.255.255.224 g0/0/0
```

![R1 final static routes and successful configuration save](../Photos/Lab-15/09-r1-static-routes-and-save.png)

### R2 — Routes to LANs 1 and 2

```text
ip route 192.168.5.0 255.255.255.128 g0/0/0
ip route 192.168.5.128 255.255.255.192 g0/0/0
```

![R2 static route commands and successful configuration save](../Photos/Lab-15/10-r2-static-routes-and-save.png)

Both routers show successful configuration saves with `do write` or its abbreviation `do wr`, followed by `[OK]`.

## 7. Verify Routing Tables

```text
show ip route
```

![R2 routing table with remote LAN routes and connected subnets](../Photos/Lab-15/11-routing-table-verification.png)

The final tables contain two remote LAN routes on each router, the local LAN networks, and the transit subnet.

- `S` identifies a static route.
- `C` identifies a connected network.
- `L` identifies a router's own interface address.

The exit-interface static routes are labeled `S` even when their output says “is directly connected.” That wording does not make the remote LAN physically attached to the router.

## 8. Test End-to-End Connectivity

PC2 tested PC4 at `192.168.5.209`. The first captured attempt received two replies out of four. The repeated test received all four replies with **0% packet loss**.

![PC2 to PC4 ping succeeds with zero packet loss on the repeated test](../Photos/Lab-15/12-pc2-to-pc4-ping.png)

| Test shown | Result |
| --- | --- |
| PC1 → 192.168.5.190 | 4/4 replies; 0% loss |
| PC2 → 192.168.5.126 | 4/4 replies; 0% loss |
| PC3 → 192.168.5.206 | 4/4 replies; 0% loss |
| PC4 → 192.168.5.222 | 4/4 replies; 0% loss |
| PC2 → PC4 (192.168.5.209), repeated test | 4/4 replies; 0% loss |

The final test demonstrates communication across the two routers between PC2 and PC4. Tests for every PC pair are not shown, so full all-pairs connectivity is not claimed.

## Commands Used

```text
enable
configure terminal
interface g0/0
interface g0/1
ip address <address> <subnet-mask>
no shutdown
show ip interface brief
show ip route
ip route <destination-network> <subnet-mask> <exit-interface>
no ip route <destination-network> <subnet-mask> <exit-interface>
do write
ipconfig
ping <destination-address>
```

## Key Takeaways

- Allocate the largest subnet first and check both usable capacity and subnet boundaries.
- Different masks allow LANs with different host requirements to share one address block efficiently.
- A successful local ping does not prove that a PC's default gateway is configured correctly.
- Static routes need matching destination masks and a working return path.
- Verify actual interface states, routing entries, and ping results after configuration.

## Lab Status

**VLSM addressing, router configuration, routing tables, configuration saves, and PC2-to-PC4 connectivity are documented with 12 screenshots.**

Remaining verification: confirm PC2's gateway is `192.168.5.126` with fresh `ipconfig` output and test the remaining PC pairs. The saved Packet Tracer `.pkt` file is pending.
