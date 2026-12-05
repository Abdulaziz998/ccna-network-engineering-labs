# Lab 11.1 - Configuring Static Routes

## Overview

In this Packet Tracer lab, I connected two LANs through three routers and configured static routes so that PC1 could reach PC2. The exercise built on interface addressing by adding routes for networks beyond each router's directly connected links.

I checked the interface addresses, reviewed the routing tables, and used ping to verify the path between the two PCs. The final PC1-to-PC2 test returned four replies with no packet loss.

## Network Topology

![Two LANs connected through R1, R2, and R3](../Photos/Lab-11.1/01-network-topology.png)

The topology contains three Cisco 2911 routers, two Cisco 2960 switches, and two PCs. There are **four IPv4 subnets**: two LANs and two links between routers.

Traffic between the PCs follows this path:

```text
PC1 → SW1 → R1 → R2 → R3 → SW2 → PC2
```

The switches provide local Ethernet connectivity. R1, R2, and R3 forward packets between networks.

## Lab Objectives

- Assign router hostnames and configure IPv4 interfaces.
- Set the PC addresses, subnet masks, and default gateways.
- Add static routes for the remote LANs.
- Identify connected, local, and static routing-table entries.
- Verify active interfaces and test communication across multiple routers.

## Addressing Plan

All interfaces and PCs in this exercise use the subnet mask `255.255.255.0` (/24).

| Network | Device | Interface | IPv4 address | Default gateway |
| --- | --- | --- | --- | --- |
| 192.168.1.0/24 | PC1 | FastEthernet0 | 192.168.1.1 | 192.168.1.254 |
| 192.168.1.0/24 | R1 | G0/1 | 192.168.1.254 | — |
| 192.168.12.0/24 | R1 | G0/0 | 192.168.12.1 | — |
| 192.168.12.0/24 | R2 | G0/0 | 192.168.12.2 | — |
| 192.168.13.0/24 | R2 | G0/1 | 192.168.13.2 | — |
| 192.168.13.0/24 | R3 | G0/0 | 192.168.13.3 | — |
| 192.168.3.0/24 | R3 | G0/1 | 192.168.3.254 | — |
| 192.168.3.0/24 | PC2 | FastEthernet0 | 192.168.3.1 | 192.168.3.254 |

## 1. Configure and Check the Router Interfaces

Each router needs an address on both of its active connections. The following command sequence illustrates the configuration for R1's link to R2:

```text
enable
configure terminal
hostname R1
interface gigabitEthernet0/0
 ip address 192.168.12.1 255.255.255.0
 no shutdown
end
show ip interface brief
```

The remaining interfaces use the addresses listed in the table above. The screenshots show the resulting interface summaries.

### R1

![R1 interface addresses and status](../Photos/Lab-11.1/02-r1-interface-status.png)

G0/0 connects to R2 using `192.168.12.1`, while G0/1 serves LAN 1 using `192.168.1.254`.

### R2

![R2 interface addresses and status](../Photos/Lab-11.1/03-r2-interface-status.png)

G0/0 connects to R1 using `192.168.12.2`. G0/1 connects to R3 using `192.168.13.2`.

### R3

![R3 interface addresses and status](../Photos/Lab-11.1/04-r3-interface-status.png)

G0/0 connects to R2 using `192.168.13.3`, and G0/1 serves LAN 2 using `192.168.3.254`.

The six interfaces used by the topology show `up/up`. Unused interfaces are not part of the forwarding path.

## 2. Configure the PCs and Test Local Access

I configured each PC with its assigned address and the router interface on its LAN as the default gateway. I then checked the settings with `ipconfig`.

### PC1

```text
ipconfig
ping 192.168.1.254
```

![PC1 addressing and local gateway replies](../Photos/Lab-11.1/05-pc1-address-and-gateway.png)

PC1 uses `192.168.1.1/24` and gateway `192.168.1.254`. Its gateway test returned four replies with 0% packet loss.

### PC2

```text
ipconfig
ping 192.168.3.254
```

![PC2 addressing and local gateway replies](../Photos/Lab-11.1/06-pc2-address-and-gateway.png)

PC2 uses `192.168.3.1/24` and gateway `192.168.3.254`. Its gateway test also returned four replies with 0% packet loss.

These checks verified each PC's local connection before testing the complete routed path.

## 3. Add Routes for the Remote LANs

A router needs a matching route to forward packets to a remote destination. This lab also needs routes in the return direction so that PC2's replies can reach PC1.

The routing-table screenshots show static routes that specify an **exit interface**. The commands below reconstruct those entries; the original command-entry screens are not included.

### R1 — Reach PC2's LAN through R2

```text
ip route 192.168.3.0 255.255.255.0 gigabitEthernet0/0
```

### R2 — Reach Both LANs

```text
ip route 192.168.1.0 255.255.255.0 gigabitEthernet0/0
ip route 192.168.3.0 255.255.255.0 gigabitEthernet0/1
```

### R3 — Return Traffic to PC1's LAN

```text
ip route 192.168.1.0 255.255.255.0 gigabitEthernet0/0
```

These commands are entered in global configuration mode. Another static-route format specifies a next-hop IP address:

```text
ip route <destination-network> <subnet-mask> <next-hop-address>
```

For example, R1's next hop toward LAN 2 is `192.168.12.2`. This next-hop format is an alternative example, rather than the interface-only format displayed in the screenshots.

## 4. Read the Routing Tables

I used the following command on each router:

```text
show ip route
```

| Code | Meaning | What it identifies |
| --- | --- | --- |
| C | Connected | A subnet attached to an operational router interface |
| L | Local | The router's own interface address, shown as a /32 route |
| S | Static | A manually configured route |

### R1 Routing Table

![R1 static route to LAN 2](../Photos/Lab-11.1/07-r1-routing-table.png)

R1 lists its connected LAN and R1–R2 link, along with an `S` route for `192.168.3.0/24` through G0/0.

### R2 Routing Table

![R2 static routes to both LANs](../Photos/Lab-11.1/08-r2-routing-table.png)

R2 has connected routes for the two router links. Its static routes point toward `192.168.1.0/24` through G0/0 and `192.168.3.0/24` through G0/1.

### R3 Routing Table

![R3 static return route to LAN 1](../Photos/Lab-11.1/09-r3-routing-table.png)

R3 lists its local LAN and its link to R2 as connected networks. The static route for `192.168.1.0/24` exits G0/0.

The interface-only static entries display the words `is directly connected`, but their **S** code still identifies them as static routes. They should not be confused with the **C** entries for the actual attached subnets.

## 5. Verify Communication Between the LANs

From PC1, I tested PC2's address:

```text
ping 192.168.3.1
```

![Successful PC1-to-PC2 ping across three routers](../Photos/Lab-11.1/10-pc1-to-pc2-ping.png)

| Test shown | Packets sent | Replies received | Packet loss |
| --- | --- | --- | --- |
| PC1 → 192.168.1.254 | 4 | 4 | 0% |
| PC2 → 192.168.3.254 | 4 | 4 | 0% |
| PC1 → PC2 (192.168.3.1) | 4 | 4 | 0% |

The PC1-to-PC2 test verifies that the request and reply can travel across the routed path. The supplied screenshots do not show a separate router-originated ping test.

## Commands Practiced

| Command | Purpose |
| --- | --- |
| `hostname` | Identify each router in the CLI |
| `interface` | Select the interface to configure |
| `ip address` | Assign an IPv4 address and mask |
| `no shutdown` | Enable an interface |
| `ip route` | Define a static route |
| `show ip interface brief` | Check addressing and interface state |
| `show ip route` | Inspect the routes available for forwarding |
| `ipconfig` | Verify PC addressing and gateway settings |
| `ping` | Test reachability and reply traffic |

## What I Learned

This lab helped me understand why working interfaces alone are not enough to connect remote LANs. Each router along the path needs routing information for the destination, and the reply needs a route back to the source.

Reading the routing tables alongside the topology made the forwarding decisions easier to follow. R1 sends traffic for PC2's subnet toward R2, R2 forwards it toward R3, and R3 delivers it to the destination LAN.

I also practiced a useful verification sequence: check interface status, confirm host addresses and gateways, inspect the routes, and then test the full path. This provides a clear starting point for troubleshooting when connectivity fails.

## Lab Status

✅ **Lab 11.1 complete — static routes documented and PC1-to-PC2 connectivity verified.**

All 10 screenshots are included. The Packet Tracer `.pkt` file is pending.

**Skills practiced:** IPv4 addressing, static routing, routing-table interpretation, packet forwarding, Cisco IOS navigation, and connectivity verification.

**Next topic:** Dynamic routing with RIP.
