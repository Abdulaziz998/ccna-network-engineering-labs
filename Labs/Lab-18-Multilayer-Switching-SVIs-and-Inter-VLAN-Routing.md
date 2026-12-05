# Lab 18 - Multilayer Switching: SVIs and Inter-VLAN Routing

## Overview

This lab moves the VLAN gateways from router subinterfaces to switched virtual interfaces (SVIs) on a multilayer switch. SW2 handles local Layer 3 forwarding and uses a routed point-to-point link to R1 for destinations outside the local networks.

The screenshots document removal of the router-on-a-stick configuration, routed-port addressing, routing enablement, a default route, and three active SVIs. Ping results confirm connectivity within VLAN 10 and from PC1 to the simulated internet destination `1.1.1.1`.

## Network Topology

![Multilayer switching topology with VLAN gateways on SW2](../Photos/Lab-18/01-network-topology.png)

| Device | Model | Role |
| --- | --- | --- |
| R1 | 2911 | Edge router toward the simulated internet |
| SW1 | 2960-24TT | Layer 2 access switch |
| SW2 | 3650-24PS | Multilayer switch and VLAN gateway |
| PC1–PC7 | PC-PT | End hosts in VLANs 10, 20, and 30 |
| INTERNET | 2911 | Simulated external network router |

The lab starts with preconfigured host VLAN assignments, the SW1–SW2 trunk, and routes on R1 and the INTERNET router. Those starting conditions are stated in the topology instructions; their complete configurations are not captured here.

### Links

| Link | Interfaces | Purpose |
| --- | --- | --- |
| SW1–SW2 | SW1 G0/1 ↔ SW2 G1/0/1 | Layer 2 trunk |
| SW2–R1 | SW2 G1/0/2 ↔ R1 G0/0 | Routed link, 10.0.0.192/30 |
| R1–INTERNET | R1 G0/0/0, shown with 1.1.1.2 | Simulated external path |

### VLAN and Transit Addressing

| Segment | Subnet | Gateway or endpoints | Hosts |
| --- | --- | --- | --- |
| VLAN 10 | 10.0.0.0/26 | SW2 Vlan10: 10.0.0.62 | PC1 .1, PC2 .2, PC7 .3, PC6 .4 |
| VLAN 20 | 10.0.0.64/26 | SW2 Vlan20: 10.0.0.126 | PC5 .65 |
| VLAN 30 | 10.0.0.128/26 | SW2 Vlan30: 10.0.0.190 | PC3 .129, PC4 .130 |
| Transit | 10.0.0.192/30 | SW2 .193; R1 .194 | Two routed interfaces |

Host address suffixes above begin with `10.0.0`. The VLANs use mask `255.255.255.192`, while the transit link uses `255.255.255.252`. Each SVI retains the last usable address of its VLAN subnet.

## 1. Replace Router-on-a-Stick on R1

The router capture records removal of the VLAN subinterfaces and assignment of the transit address to physical interface G0/0. The configuration is summarized below:

```text
no interface g0/0.10
no interface g0/0.20
no interface g0/0.30
interface g0/0
 ip address 10.0.0.194 255.255.255.252
```

![R1 subinterface removal and physical G0/0 addressing](../Photos/Lab-18/02-r1-routed-interface.png)

The final interface summary shows G0/0 at `10.0.0.194`, with status and protocol both `up`. The external interface G0/0/0 remains at `1.1.1.2`, also `up/up`.

## 2. Convert SW2's Uplink to a Routed Port

```text
interface g1/0/2
 no switchport
 ip address 10.0.0.193 255.255.255.252
```

![SW2 G1/0/2 converted to a routed port](../Photos/Lab-18/03-sw2-routed-port.png)

`no switchport` changes G1/0/2 from a Layer 2 switch port into a Layer 3 interface. The displayed interface summary confirms `10.0.0.193` and an `up/up` state. This port now belongs to the transit subnet rather than carrying the VLANs as a trunk.

## 3. Enable Routing and Add the Default Route

SW2's command history includes routing enablement and a default route toward R1. In global configuration mode, the relevant commands are:

```text
ip routing
ip route 0.0.0.0 0.0.0.0 10.0.0.194
```

![SW2 routing enablement and default route configuration](../Photos/Lab-18/04-sw2-routing-and-default-route.png)

### Verify the Routing Table

```text
show ip route
```

![SW2 connected transit network and installed default route](../Photos/Lab-18/05-default-route-verification.png)

The output identifies `10.0.0.194` as the gateway of last resort and includes:

```text
C    10.0.0.192/30 is directly connected, GigabitEthernet1/0/2
S*   0.0.0.0/0 [1/0] via 10.0.0.194
```

This routing-table capture precedes the SVI configuration. A later table containing all three connected VLAN networks is not supplied.

## 4. Configure the VLAN SVIs

An SVI provides the Layer 3 gateway for its VLAN on SW2. The intended configuration matching the documented addresses is:

```text
interface vlan 10
 ip address 10.0.0.62 255.255.255.192
 no shutdown
interface vlan 20
 ip address 10.0.0.126 255.255.255.192
 no shutdown
interface vlan 30
 ip address 10.0.0.190 255.255.255.192
 no shutdown
```

![SW2 VLAN 10, 20, and 30 SVIs with up/up status](../Photos/Lab-18/06-svi-status.png)

The final `show ip interface brief` output verifies:

| SVI | Address | Status | Protocol |
| --- | --- | --- | --- |
| Vlan10 | 10.0.0.62 | up | up |
| Vlan20 | 10.0.0.126 | up | up |
| Vlan30 | 10.0.0.190 | up | up |

The gateway addresses now reside on SW2 instead of R1's subinterfaces. Traffic between local VLANs can be routed by SW2, while traffic using the default route is sent to R1.

## 5. Verify Same-VLAN Connectivity

From PC1:

```text
ping 10.0.0.4
```

![PC1 successfully pings PC6 within VLAN 10](../Photos/Lab-18/07-same-vlan-ping.png)

Both captured attempts receive four replies with **0% loss** and TTL 128. According to the topology, `10.0.0.4` belongs to PC6. PC1 and PC6 are both in VLAN 10, so this verifies connectivity across the switches within the same VLAN. It does not test routing between VLANs, despite the heading embedded in the screenshot.

To verify the remaining inter-VLAN paths, test PC1 to PC5 (`10.0.0.65`) and PC3 (`10.0.0.129`), and record replies in the return direction.

## 6. Verify the Simulated Internet Path

From PC1:

```text
ping 1.1.1.1
```

![PC1 repeated ping to the simulated internet destination succeeds](../Photos/Lab-18/08-simulated-internet-ping.png)

The first attempt receives one reply out of four, with 75% loss. The repeated attempt receives all four replies, with **0% loss**, TTL 253, and a maximum round-trip time of 2 ms.

The repeated test demonstrates a working routed path from PC1 through SW2 and R1 to the lab's simulated external destination, including a working return path. It is a Packet Tracer simulation result, not evidence of access to the public internet. The cause of the initial timeouts is not established by the capture.

## Verification Summary

| Check | Captured result |
| --- | --- |
| R1 G0/0 transit interface | 10.0.0.194, up/up |
| SW2 G1/0/2 routed port | 10.0.0.193, up/up |
| SW2 default route | Installed via 10.0.0.194 |
| VLAN 10/20/30 SVIs | Expected gateway addresses, all up/up |
| PC1 → PC6, same VLAN | 4/4 replies in both attempts |
| PC1 → 1.1.1.1, repeated test | 4/4 replies; 0% loss |
| Host-to-host inter-VLAN tests | Not shown |

## Commands Practiced

```text
no interface <subinterface>
interface <physical-interface>
no switchport
ip address <address> <mask>
ip routing
ip route 0.0.0.0 0.0.0.0 <next-hop>
interface vlan <vlan-id>
no shutdown
show ip interface brief
show ip route
ping <destination-address>
```

## Key Takeaways

- SVIs allow a multilayer switch to provide gateways for multiple VLANs.
- A routed port carries a Layer 3 subnet; a trunk carries multiple Layer 2 VLANs.
- Routing enablement, interface state, and route selection all matter when moving gateways to a switch.
- A default route handles destinations without a more specific matching route.
- Choose test destinations from different subnets to verify inter-VLAN routing explicitly.

## Lab Status

**Routed uplink, default route, and three active SVIs documented with eight screenshots. Same-VLAN connectivity and the repeated simulated internet ping are verified.**

Host-to-host inter-VLAN tests and a final routing-table capture remain to be documented. The saved Packet Tracer `.pkt` file is pending.
