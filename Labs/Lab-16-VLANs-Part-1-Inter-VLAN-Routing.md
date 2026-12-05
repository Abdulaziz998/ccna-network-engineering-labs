# Lab 16 - VLANs Part 1: Configuration and Inter-VLAN Routing

## Overview

This lab separates six PCs into Engineering, HR, and Sales VLANs on SW1. R1 provides communication between the three subnets using a dedicated physical interface for each VLAN. Each PC uses the last usable address in its subnet as its default gateway.

The walkthrough documents host addressing, router interfaces, switch VLAN membership, inter-VLAN ping replies, and a local broadcast test in Packet Tracer.

## Network Topology

The network contains one Cisco 2911 router, one modular Switch-PT-Empty switch, and six PCs. Three physical links connect R1 to SW1, with one link assigned to each VLAN.

![Three-VLAN topology with R1, SW1, and six PCs](../Photos/Lab-16/01-network-topology.png)

## Addressing Plan

All three subnets use mask `255.255.255.192` (/26), providing 62 usable addresses each.

| VLAN | Name | Subnet | Gateway | Broadcast | PCs |
| --- | --- | --- | --- | --- | --- |
| 10 | Engineering | 10.0.0.0/26 | 10.0.0.62 | 10.0.0.63 | PC1, PC2 |
| 20 | HR | 10.0.0.64/26 | 10.0.0.126 | 10.0.0.127 | PC3, PC4 |
| 30 | Sales | 10.0.0.128/26 | 10.0.0.190 | 10.0.0.191 | PC5, PC6 |

Using the last usable address for a gateway is this lab's convention; a gateway can use another available host address in the same subnet.

## 1. Configure PC Addresses and Gateways

| PC | VLAN | IPv4 address | Default gateway | Evidence |
| --- | --- | --- | --- | --- |
| PC1 | 10 | 10.0.0.1/26 | 10.0.0.62 | ipconfig shown |
| PC2 | 10 | 10.0.0.2/26 | 10.0.0.62 | ipconfig shown |
| PC3 | 20 | 10.0.0.65/26 | 10.0.0.126 | ipconfig shown |
| PC4 | 20 | 10.0.0.66/26 | 10.0.0.126 | Planned settings; separate ipconfig capture not supplied |
| PC5 | 30 | 10.0.0.129/26 | 10.0.0.190 | ipconfig shown |
| PC6 | 30 | 10.0.0.130/26 | 10.0.0.190 | ipconfig shown |

The five supplied host captures confirm the displayed addresses, masks, and gateways.

### PC1

![PC1 IP configuration](../Photos/Lab-16/02-pc1-addressing.png)

### PC2

![PC2 IP configuration](../Photos/Lab-16/03-pc2-addressing.png)

### PC3

![PC3 IP configuration](../Photos/Lab-16/04-pc3-addressing.png)

### PC5

![PC5 IP configuration](../Photos/Lab-16/05-pc5-addressing.png)

### PC6

![PC6 IP configuration](../Photos/Lab-16/06-pc6-addressing.png)

## 2. Configure R1 Interfaces

Each router interface is assigned the gateway address for one VLAN. The final configuration is summarized below:

```text
interface gigabitEthernet0/0
 ip address 10.0.0.62 255.255.255.192
 no shutdown
interface gigabitEthernet0/1
 ip address 10.0.0.126 255.255.255.192
 no shutdown
interface gigabitEthernet0/2
 ip address 10.0.0.190 255.255.255.192
 no shutdown
```

![R1 final interface addresses and up/up status](../Photos/Lab-16/07-r1-interface-verification.png)

The command history shows an initial address correction: G0/1 briefly used `.190`, then changed to `.126`, while `.190` was assigned to G0/2. After enabling G0/2, the final `show ip interface brief` output confirms all three interfaces are `up/up` with the intended addresses.

All three networks attach directly to R1, so this topology does not require static routes between them.

## 3. Create VLANs and Assign SW1 Ports

The VLAN database shows VLANs 10, 20, and 30 active with their department names and the following members:

| VLAN | PC-facing ports | Router-facing switch port | R1 interface |
| --- | --- | --- | --- |
| 10 — Engineering | Fa3/1 (PC1), Fa4/1 (PC2) | Gi0/1 | G0/0 |
| 20 — HR | Fa5/1 (PC3), Fa6/1 (PC4) | Gi1/1 | G0/1 |
| 30 — Sales | Fa7/1 (PC5), Fa8/1 (PC6) | Gi2/1 | G0/2 |

![SW1 show vlan brief with VLAN names and port assignments](../Photos/Lab-16/08-sw1-vlan-membership.png)

The router-facing switch ports belong to the same VLANs as their corresponding PCs. This design uses separate access links for the VLANs.

The following commands illustrate VLAN creation and one access-port assignment; the screenshot verifies the resulting VLAN membership rather than showing the complete command history.

```text
vlan 10
 name Engineering
vlan 20
 name HR
vlan 30
 name Sales
interface fastEthernet3/1
 switchport mode access
 switchport access vlan 10
```

Apply the appropriate VLAN to each port in the table. Verify the membership with:

```text
show vlan brief
```

## 4. Verify Inter-VLAN Connectivity

From PC1 in VLAN 10, the captured tests reach PC6 in VLAN 30 and PC3 in VLAN 20.

![PC1 ping results to Sales and HR hosts](../Photos/Lab-16/09-inter-vlan-ping-tests.png)

| Source | Destination | Captured result |
| --- | --- | --- |
| PC1 | 10.0.0.189 | 0/3 replies; 100% loss before interruption |
| PC1 | PC6 — 10.0.0.130 | 3/4 replies; 25% loss |
| PC1 | PC3 — 10.0.0.65 | 3/4 replies; 25% loss |

The successful replies demonstrate inter-VLAN forwarding. Each successful destination test begins with a timeout, so these captures do not establish zero-loss connectivity. The screenshots do not establish the cause of those initial timeouts.

Address `10.0.0.189` is not assigned to any device in the documented addressing plan. Its failed ping alone does not demonstrate an inter-VLAN routing failure.

Replies from PC3 and PC6 have TTL 127, consistent with an initial TTL of 128 passing through one router.

## 5. Examine the VLAN 10 Broadcast Domain

PC1 sends a ping to its subnet broadcast address:

```text
ping 10.0.0.63
```

![VLAN 10 broadcast ping with replies from R1 and PC2](../Photos/Lab-16/10-vlan10-broadcast-test.png)

The visible replies come from `10.0.0.62` (R1's VLAN 10 interface) and `10.0.0.2` (PC2). No reply from a VLAN 20 or VLAN 30 host is displayed. This is consistent with VLAN 10 forming its own broadcast domain.

SW1 confines Layer 2 broadcasts to the originating VLAN. R1 routes traffic between the subnets without extending that Layer 2 broadcast domain. The captured replies support the local broadcast observation; the full simulation event list is not visible.

## Commands Practiced

```text
ipconfig
interface gigabitEthernet <number>
ip address <address> <mask>
no shutdown
vlan <id>
name <name>
interface <type> <number>
switchport mode access
switchport access vlan <id>
show vlan brief
show ip interface brief
ping <destination>
```

## Key Takeaways

- VLANs divide a switch into separate Layer 2 broadcast domains.
- Host addresses, masks, gateways, and switch VLAN membership must agree.
- A dedicated router interface per VLAN can provide inter-VLAN routing without a trunk link.
- Router-facing access ports need the correct VLAN assignment as well as PC-facing ports.
- Successful ping replies demonstrate reachability, while packet-loss statistics describe the limits of the captured test.

## Lab Status

**VLAN membership and router interfaces verified; inter-VLAN replies and a VLAN 10 broadcast test documented with 10 screenshots.**

Follow-up evidence would include PC4's IP configuration, repeated zero-loss pings, and tests covering the remaining PCs. The saved Packet Tracer `.pkt` file is pending.
