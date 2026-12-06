# Lab 26 — OSPF ASBR Default Route and Passive Interfaces

## Overview

This lab configures an OSPF area 0 topology with an ISP-facing router, R1, providing a default route to the internal domain. The screenshots verify R1's ASBR status, an external default on R2, and two installed default next hops on R4. They also capture intermediate addressing and network-selection issues that still need final configuration verification.

## Network Topology

![OSPF area 0 topology](../Photos/Lab-26/01-network-topology.png)

R1–R4 form a ring with paths through R2 and R3. R1 connects to ISPR1, and R4 connects through SW1 to PC1. The routers are labeled `Router-PT-Empty`; SW1 is a 2960-24TT and PC1 is a PC-PT. ISPR1 is supplied as part of the exercise and is outside the internal OSPF domain.

## Objectives

- Configure interface addresses and /32 loopbacks on R1–R4.
- Enable OSPF process 1 in area 0 on internal links, loopbacks, and the LAN.
- Exclude R1's ISP link from OSPF and make appropriate internal interfaces passive.
- Originate a default route from R1 as an ASBR.
- Verify downstream external defaults and R4's multiple next hops.

## Addressing

| Link or interface | Addresses |
| --- | --- |
| R1 G3/0–ISPR1, 203.0.113.0/30 | R1: 203.0.113.1; ISPR1: 203.0.113.2 |
| R1 G0/0–R2 G0/0, 10.0.12.0/30 | R1: 10.0.12.1; R2: 10.0.12.2 |
| R1 F1/0–R3 F1/0, 10.0.13.0/30 | R1: 10.0.13.1; R3: 10.0.13.2 |
| R2 F1/0–R4 F1/0, 10.0.24.0/30 | R2: 10.0.24.1; R4: 10.0.24.2 |
| R3 F2/0–R4 F2/0, 10.0.34.0/30 | R3: 10.0.34.1; R4: 10.0.34.2 |
| R4 G0/0 LAN, 192.168.4.0/24 | R4: 192.168.4.254; PC1: 192.168.4.1 |
| R1 Loopback0 | 1.1.1.1; /30 entered, /32 requested |
| R2 Loopback0 | 2.2.2.2; /30 entered, /32 requested |
| R3 Loopback0 | 3.3.3.3/32 |
| R4 Loopback0 | 4.4.4.4/32 |

PC1 uses 192.168.4.254 as its gateway. No switch management address is demonstrated; 192.168.4.1 belongs to PC1. IOS prompts remain `Router`, so hostname completion is not established by the device-window labels.

## 1. Configure and Inspect Physical Interfaces

The R1 capture shows G0/0, F1/0, and G3/0 up/up with their intended addresses. R2 configures G0/0 and F1/0; its early summary shows G0/0 up/down and F1/0 up/up.

![R1 and R2 interface addressing](../Photos/Lab-26/02-r1-r2-interface-addressing.png)

R3 configures F2/0 as 10.0.34.1/30 and F1/0 as 10.0.13.2/30. R4 configures its LAN and two transit interfaces. An attempted 10.0.34.0/30 interface address is rejected because it is the subnet address, then corrected to 10.0.34.2/30. R4's early summary shows its LAN up/up while both transit line protocols remain down.

![R3 and R4 interface addressing](../Photos/Lab-26/03-r3-r4-interface-addressing.png)

Later loopback captures show the used transit interfaces up/up. These are progressive configuration states, not evidence that the initial line-protocol problems persisted.

PC1's `ipconfig` verifies 192.168.4.1, mask 255.255.255.0, and gateway 192.168.4.254.

![PC1 address and gateway](../Photos/Lab-26/04-pc1-addressing.png)

## 2. Create Loopbacks and Check the Masks

R1 and R2 create Loopback0 and show it up/up. However, the visible address commands use **255.255.255.252 (/30)** for 1.1.1.1 and 2.2.2.2. This differs from the /32 objective. R2's later routing table also groups its connected loopback under a /30 heading. `show ip interface brief` alone cannot verify a mask because it does not display one.

![R1 and R2 loopback configuration](../Photos/Lab-26/05-r1-r2-loopbacks.png)

R3 removes an initially created Loopback1, creates Loopback0, and assigns 3.3.3.3/32. R4 assigns 4.4.4.4/32 to Loopback0. Both summaries show the loopbacks and used physical links up/up.

![R3 and R4 loopback configuration](../Photos/Lab-26/06-r3-r4-loopbacks.png)

The later OSPF outputs identify router IDs 1.1.1.1 through 4.4.4.4. A router ID identifies the OSPF speaker; its presence does not prove that the corresponding loopback prefix is advertised. Correcting R1/R2 to the requested /32 masks and verifying all loopback advertisements remains a follow-up task.

## 3. Inspect OSPF Network Selection and Passive Interfaces

The protocol outputs show OSPF process 1, one normal area, area 0 network statements, and administrative distance 110. The following table records the displayed configuration, rather than replacing it with the intended configuration.

| Router | Displayed network selections | Displayed passive interfaces |
| --- | --- | --- |
| R1, after cleanup | 10.0.12.0/30; 10.0.13.0/30 | G3/0; Loopback0 |
| R2 | 10.0.12.0/30; 10.0.24.0/30 | Loopback0 |
| R3 | 10.0.13.0/30; 10.0.34.0/30 | Loopback0 |
| R4 | 10.0.24.0/30; 10.0.12.0/30 | Loopback0 |

![R4 and R3 OSPF protocol output](../Photos/Lab-26/07-r4-r3-ospf-protocols.png)

R4's displayed 10.0.12.0/30 statement does not match a local interface in this topology. It is a configured selection, not a learned route. The expected R3-facing selection is 10.0.34.0/30. Its LAN and loopback selections are also absent from this output, and G0/0 is not listed as passive. Later R4 routing evidence shows forwarding through F2/0, so the earlier protocol capture cannot be assumed to represent the complete final configuration.

![R2 and R1 OSPF protocol output](../Photos/Lab-26/08-r2-r1-ospf-protocols.png)

R1 removes unnecessary selections for 10.0.24.0/30 and 10.0.34.0/30, retaining its two local transit networks. Its ISP link is outside these displayed selections. Making an interface passive suppresses OSPF neighbor formation; it does **not** mean the interface is excluded from OSPF if it is otherwise enabled. Likewise, marking Loopback0 passive does not itself enable its advertisement.

The displayed routing-information-source lists contain router IDs. They are not neighbor tables and do not establish each directly adjacent neighbor's current state.

## 4. Verify R1's ASBR Status

R1's `show ip ospf` reports process 1 with router ID 1.1.1.1 and explicitly states that it is an autonomous system boundary router. It also reports one external LSA and two interfaces in area 0.

![R1 ASBR status](../Photos/Lab-26/09-r1-asbr-status.png)

The external-LSA count alone does not identify the advertised prefix. Together with the downstream default routes, it supports the default-origination result; detailed external-LSA output would directly confirm the prefix and advertising router.

A standard configuration for the intended behavior is shown below as a reference, **not as a captured command transcript**:

```text
! R1: upstream next hop on the ISP link
ip route 0.0.0.0 0.0.0.0 203.0.113.2
router ospf 1
 default-information originate
```

In this basic form, default origination requires a default route in R1's routing table. The `always` option removes that requirement. Cisco explains these conditions in its [normal-area default injection guide](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/47868-ospfdb9.html). The supplied screenshots do not show R1's default-route entry or the exact origination command, so they do not establish whether `always` or other options were used.

With the reference static configuration, R1 would retain its static default; the receiving routers learn the OSPF external default. R1 should not be described as learning its own originated default as `O*E2` from ISPR1.

## 5. Verify the Downstream Defaults

### R2

The captured route is:

```text
O*E2 0.0.0.0/0 [110/1] via 10.0.12.1, GigabitEthernet0/0
```

R2's gateway of last resort is R1 at 10.0.12.1. Its table also contains OSPF routes to the remote transit networks.

![R2 external default route](../Photos/Lab-26/10-r2-external-default-route.png)

### R4

R4 has one default prefix with two next hops:

```text
O*E2 0.0.0.0/0 [110/1] via 10.0.24.1, FastEthernet1/0
              [110/1] via 10.0.34.1, FastEthernet2/0
```

![R4 default route with two next hops](../Photos/Lab-26/11-r4-default-route-multipath.png)

This verifies installed equal-cost multipath toward R2 and R3. It does not measure traffic distribution or prove ISP reachability. The gateway-of-last-resort line names 10.0.24.1, but both routing entries must be read to see the two usable next hops.

`O` denotes OSPF, `*` denotes a candidate default, and `E2` denotes an external Type 2 route. In `[110/1]`, 110 is administrative distance and 1 is the external metric. The observed metric is 1, not the draft's claimed 20.

An E2 route's displayed external metric does not accumulate the internal path cost. Internal cost can still distinguish otherwise equal external paths; equal E2 metrics alone do not guarantee multipath. E1 includes internal cost in the total metric, so changing to E1 would not automatically make two equal internal paths unequal. See Cisco's [external path-selection explanation](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/212608-ospf-external-path-selection-external-t.html).

### R3

No R3 routing-table screenshot is supplied. A default through R1 at 10.0.13.1 is expected from the topology, but its installation remains unverified. The draft's R3 output is not presented as measured evidence.

## Remaining Configuration and Verification

These steps describe follow-up work; they have not been performed against a live Packet Tracer file here.

1. Correct R1 and R2 Loopback0 masks to 255.255.255.255 and verify them with interface or running-configuration output.
2. Enable each loopback in area 0 using an exact-address network statement, while keeping it passive.
3. Verify R4's final transit selection includes 10.0.34.0/30, and advertise 192.168.4.0/24 with G0/0 passive.
4. Confirm R1 G3/0 is not OSPF-enabled, and capture R1's upstream default and exact origination configuration.
5. Capture current neighbors, the external default LSA, and R3's routing table; then test PC1 connectivity with a verified return path.

For example, the intended R4 router configuration is:

```text
router ospf 1
 no network 10.0.12.0 0.0.0.3 area 0
 network 10.0.24.0 0.0.0.3 area 0
 network 10.0.34.0 0.0.0.3 area 0
 network 192.168.4.0 0.0.0.255 area 0
 network 4.4.4.4 0.0.0.0 area 0
 passive-interface Loopback0
 passive-interface GigabitEthernet0/0
```

Useful verification commands:

```text
show ip interface brief
show running-config
show ip protocols
show ip ospf interface
show ip ospf neighbor
show ip ospf
show ip ospf database external 0.0.0.0
show ip route 0.0.0.0
```

## Verification Summary

| Check | Result |
| --- | --- |
| Physical interface addressing | Captured; later summaries show used links up/up |
| PC1 addressing | Address, /24 mask, and gateway verified |
| Loopback creation | All four shown up/up; R1/R2 masks differ from objective |
| OSPF process and router IDs | Process 1; IDs 1.1.1.1 through 4.4.4.4 shown |
| Passive loopbacks | Listed on all four routers |
| LAN/loopback advertisement coverage | Not fully demonstrated; final configuration review needed |
| R1 ASBR | Explicitly verified by `show ip ospf` |
| R2 default | OSPF E2 via 10.0.12.1 verified |
| R4 default | OSPF E2 via both 10.0.24.1 and 10.0.34.1 verified |
| R3 default | Routing-table capture pending |
| PC1-to-ISP connectivity | No successful ping or traceroute evidence supplied |

## Lessons Learned

- ASBR status, external-LSA details, and receiving routing tables provide different parts of the verification.
- Excluding an interface from OSPF and making it passive are different actions.
- A loopback's router-ID use does not prove its prefix is advertised.
- Check address masks separately from `show ip interface brief`.
- Read all default-route descriptors to identify multipath, then test forwarding and the return route separately.

## Lab Status

All eleven screenshots are preserved. R1's ASBR status and downstream default-route installation on R2 and R4 are verified, including R4's two next hops. Loopback-mask corrections, final advertisement/passive-interface coverage, R3's default route, and end-to-end connectivity remain pending verification. The Packet Tracer `.pkt` file has not been supplied.

[Back to the lab index](../README.md)
