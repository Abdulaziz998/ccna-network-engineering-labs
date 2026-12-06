# Lab 29 — OSPF Reference Bandwidth, ASBR Defaults, and Hello Review

## Overview

This lab builds a four-router OSPF area 0 topology and changes the reference bandwidth to distinguish FastEthernet from GigabitEthernet. All four routers have captured `auto-cost reference-bandwidth 10000` commands. R1 is confirmed as an ASBR, and R4 installs one external default through R2.

The supplied evidence expands on the topology explored in [Lab 27](Lab-27-OSPF-Reference-Bandwidth-and-Default-Route-Selection.md). This writeup retains all twenty screenshots and records the remaining gateway, advertisement, and Hello-inspection checks separately from verified results.

## Network Topology

![OSPF area 0 topology and objectives](../Photos/Lab-29/01-topology.png)

R1 connects to the ISP and to R2/R3. R4 reaches R1 through either R2 or R3 and provides the gateway for PC1 through SW1. The router models shown are Router-PT-Empty, with a 2960-24TT switch and a PC-PT host. ISPR1 is outside the internal OSPF domain.

## Objectives

1. Configure hostnames, interface addresses, and active links.
2. Create a /32 loopback on each router.
3. Enable OSPF directly on internal interfaces and choose passive interfaces appropriately.
4. Set a reference bandwidth that gives FastEthernet a cost of 100.
5. Originate a default from R1 and examine R4's selected path.
6. Inspect OSPF Hello packets in Simulation mode.

## Addressing Plan

| Router | Interface | Address | Connection |
| --- | --- | --- | --- |
| R1 | G0/0 | 10.0.12.1/30 | R2 |
| R1 | F1/0 | 10.0.13.1/30 | R3 |
| R1 | G3/0 | 203.0.113.1/30 | ISP at 203.0.113.2 |
| R1 | Loopback0 | 1.1.1.1/32 | Local loopback |
| R2 | G0/0 | 10.0.12.2/30 | R1 |
| R2 | F1/0 | 10.0.24.1/30 | R4 |
| R2 | Loopback0 | 2.2.2.2/32 | Local loopback |
| R3 | F1/0 | 10.0.13.2/30 | R1 |
| R3 | F2/0 | 10.0.34.1/30 | R4 |
| R3 | Loopback0 | 3.3.3.3/32 | Local loopback |
| R4 | F1/0 | 10.0.24.2/30 | R2 |
| R4 | F2/0 | 10.0.34.2/30 | R3 |
| R4 | G0/0 | 192.168.4.254/24 | PC1 LAN |
| R4 | Loopback0 | 4.4.4.4/32 | Local loopback |

PC1 is configured as `192.168.4.1/24`. Its captured default gateway is **192.168.4.2**, while the topology and R4 interface output identify **192.168.4.254** as the intended gateway. A corrected host configuration and ping test are still needed.

![PC1 address and gateway mismatch](../Photos/Lab-29/02-pc1-addressing.png)

## Interface Configuration and Loopbacks

R1's final physical-interface summary shows G0/0, F1/0, and G3/0 up/up. R2 and R3 initially show up/down transit interfaces, and R4 initially has only its LAN configured. These are intermediate states; later adjacency logs and learned routes demonstrate subsequent progress.

![R1 physical interfaces up/up](../Photos/Lab-29/03-r1-interfaces.png)
![R2 initial interface configuration](../Photos/Lab-29/04-r2-interfaces.png)
![R3 interface addressing and save](../Photos/Lab-29/05-r3-interfaces.png)
![R4 LAN and hostname configuration](../Photos/Lab-29/06-r4-lan-and-hostname.png)

All four loopbacks are shown up/up with /32 addresses. R3 first attempts `3.3.3.3/30`, which IOS rejects because that address is the broadcast address of its /30 subnet. The corrected mask is `255.255.255.255`.

![R1 loopback](../Photos/Lab-29/07-r1-loopback.png)
![R2 loopback](../Photos/Lab-29/08-r2-loopback.png)
![R3 /32 mask correction](../Photos/Lab-29/09-r3-loopback-correction.png)
![R4 loopback](../Photos/Lab-29/10-r4-loopback.png)

## OSPF Participation and Passive Interfaces

The task requests interface-level activation, but the captured commands use `network ... area 0` under `router ospf 1`. These statements enable OSPF on matching interfaces; they do not demonstrate completion of the requested interface-level method.

| Router | Network matches shown, all area 0 | Passive interfaces shown |
| --- | --- | --- |
| R1 | 10.0.12.0/30, 10.0.13.0/30 | G3/0, Loopback0 |
| R2 | 10.0.12.0/30, 10.0.24.0/30 | Loopback0 |
| R3 | 10.0.13.0/30, 10.0.34.0/30 | Loopback0 |
| R4 | 10.0.24.0/30, 10.0.34.0/30 | G0/0, Loopback0 |

The loopback addresses are the router IDs in the protocol summaries. A router ID and a passive-interface entry do not prove that the loopback subnet is advertised. The displayed network matches omit the loopbacks and R4's LAN; no captured remote route proves those advertisements. Check interface-level OSPF configuration before concluding they are absent.

![R1 OSPF networks and passive interfaces](../Photos/Lab-29/11-r1-ospf-protocols.png)
![R2 OSPF networks](../Photos/Lab-29/12-r2-ospf-protocols.png)
![R3 OSPF networks and FULL adjacency to R1](../Photos/Lab-29/13-r3-ospf-protocols.png)
![R4 transit configuration and OSPF summary](../Photos/Lab-29/14-r4-ospf-protocols.png)

R3 logs a FULL adjacency with R1 on F1/0. R4 logs a FULL adjacency with R3 on F2/0. R2's later capture shows R1 as `FULL/DR` on G0/0 and logs R4 transitioning to FULL on F1/0. These are Ethernet links; the DR role shown is valid even though each cable connects only two routers.

For the interface-level objective, a reference example is:

```text
! R4 — reference completion example, not captured execution
interface FastEthernet1/0
 ip ospf 1 area 0
interface FastEthernet2/0
 ip ospf 1 area 0
interface GigabitEthernet0/0
 ip ospf 1 area 0
interface Loopback0
 ip ospf 1 area 0
router ospf 1
 passive-interface GigabitEthernet0/0
 passive-interface Loopback0
```

Apply the equivalent activation to the internal interfaces and loopback on each router. Keep R1's ISP interface outside OSPF. Passive mode suppresses neighbor formation while allowing an OSPF-enabled interface's subnet to be advertised; simply marking an interface passive does not enable OSPF on it.

## Reference Bandwidth on All Four Routers

The captured command is the same on R1, R2, R3, and R4:

```text
router ospf 1
 auto-cost reference-bandwidth 10000
```

The value is in Mbps. With ordinary interface bandwidth values and no manual cost override:

| Interface | Bandwidth | Cost with 100 Mbps reference | Cost with 10000 Mbps reference |
| --- | --- | --- | --- |
| FastEthernet | 100 Mbps | 1 | 100 |
| GigabitEthernet | 1000 Mbps | 1 | 10 |
| 10-GigabitEthernet | 10000 Mbps | 1 | 1 |

The calculation is reference bandwidth divided by interface bandwidth, with a minimum cost of 1. Using 10000 meets this lab's requirement because `10000 / 100 = 100`. It is a design choice for this topology, not a universal recommended value for every network.

![R1 reference bandwidth set to 10000](../Photos/Lab-29/15-r1-reference-bandwidth.png)
![R2 neighbors and reference bandwidth set to 10000](../Photos/Lab-29/16-r2-neighbors-and-reference-bandwidth.png)
![R3 reference bandwidth set to 10000](../Photos/Lab-29/17-r3-reference-bandwidth.png)
![R4 reference bandwidth set to 10000](../Photos/Lab-29/18-r4-reference-bandwidth.png)

IOS advises consistent reference bandwidth across routers. Different values can produce unintended asymmetric costs; the setting is not an OSPF adjacency-matching requirement. Direct `show ip ospf interface` cost output is not supplied, but R4's final route costs agree with the expected calculation.

## R1 as an ASBR

R1's captured route table contains an interface-based static default:

```text
S* 0.0.0.0/0 is directly connected, GigabitEthernet3/0
```

Its protocol summary explicitly identifies R1 as an autonomous system boundary router. This is a static default on the originating router, not an OSPF-learned default from the ISP.

![R1 static default and ASBR status](../Photos/Lab-29/19-r1-static-default-and-asbr.png)

A reference implementation using the ISP next hop is shown below. It is not a transcription of the captured interface-only static route:

```text
ip route 0.0.0.0 0.0.0.0 203.0.113.2
router ospf 1
 default-information originate
```

The plain origination command requires an installed default route. R4's learned external default corroborates origination, although the exact origination command is not visible in these captures. See [Cisco's default-route injection guide](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/47868-ospfdb9.html).

## R4 Route Selection: One Default Path

The final R4 table shows:

```text
O    10.0.12.0 [110/110] via 10.0.24.1, FastEthernet1/0
O    10.0.13.0 [110/200] via 10.0.34.1, FastEthernet2/0
O*E2 0.0.0.0/0 [110/1] via 10.0.24.1, FastEthernet1/0
```

![R4 selects one external default through R2](../Photos/Lab-29/20-r4-default-route.png)

The bracketed values mean **[administrative distance / metric]**. Thus `[110/110]` means administrative distance 110 and OSPF metric 110. The screenshot does not show metrics 12 or 102, and it does not show a second installed default through R3.

| Internal path from R4 to R1 | Calculation | Total |
| --- | --- | --- |
| R4 → R2 → R1 | FastEthernet 100 + GigabitEthernet 10 | 110 |
| R4 → R3 → R1 | FastEthernet 100 + FastEthernet 100 | 200 |

The route through R2 is cheaper. For E2 routes, the displayed external metric remains 1; internal cost is used when comparing otherwise equal external paths. That explains why the displayed default metric is not 111 and why equal external metrics do not automatically imply equal-cost multipath. See [RFC 2328, external route calculation](https://www.rfc-editor.org/rfc/rfc2328.html#section-16.4).

## Hello Packet Review — Capture Pending

None of the twenty supplied images shows a Simulation-mode Hello PDU. The following is a protocol reference, not observed packet values.

| Part | Fields |
| --- | --- |
| OSPFv2 common header | Version, type, packet length, router ID, area ID, checksum, authentication type, authentication data |
| Hello body | Network mask, Hello interval, options, router priority, dead interval, DR address, BDR address, neighbor router IDs |

Hello is packet type 1. Its neighbor list is specific to the sending interface's attached network, not a list of every router in the area. Actual timers, authentication, options, DR/BDR addresses, and neighbor lists must be read from the captured packet. Field definitions are in [RFC 2328, Hello packet format](https://www.rfc-editor.org/rfc/rfc2328.html#appendix-A.3.2).

To finish verification, enter Simulation mode, filter events for OSPF, advance until a Hello appears, and open its PDU details. Record the sender/interface and compare the Hello fields with `show ip ospf interface`. Save the resulting screenshot.

## Verification and Lessons Learned

- All four routers show the reference-bandwidth change, and R4's route costs support the expected 100-versus-10 interface cost distinction.
- R1's static default and ASBR status differ from R4's learned `O*E2` default.
- Passive-interface settings, router IDs, and advertised subnets are separate checks.
- A successful routing-table check does not verify PC connectivity, especially when the PC gateway differs from the router's LAN address.
- Use the actual route table to determine multipath; the final capture contains one default next hop.

Useful remaining checks:

```text
show ip ospf interface brief
show ip ospf interface FastEthernet1/0
show ip ospf interface GigabitEthernet0/0
show ip ospf neighbor
show ip route 0.0.0.0
show ip route 192.168.4.0
show ip route 1.1.1.1
show ip ospf database external 0.0.0.0
```

## Lab Status

**Verified:** four /32 loopbacks, captured OSPF adjacencies, reference bandwidth 10000 on R1–R4, R1 ASBR status, and R4's single E2 default through R2.

**Pending:** PC1 gateway correction and ping tests; confirmation of loopback/LAN advertisements and interface-level activation; Hello PDU inspection; saved Packet Tracer `.pkt` file. All twenty original screenshots are included unchanged.
