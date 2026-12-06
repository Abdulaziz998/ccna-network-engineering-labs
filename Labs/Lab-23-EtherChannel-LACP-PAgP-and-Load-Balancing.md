# Lab 23 — EtherChannel: LACP, PAgP, Static, and Load Balancing

## Overview

This lab combined Layer 2 EtherChannel, a routed distribution link, static routes, and EtherChannel hashing. The captures verify an LACP bundle, successful PC2-to-server communication, and source/destination IP hashing on all four switches. They also record a PAgP bundling failure and inconsistent port-channel numbering during routed-link setup.

## Objectives

- Bundle the ASW1–DSW1 uplinks with LACP and configure a trunk.
- Bundle the ASW2–DSW2 uplinks with PAgP and configure a trunk.
- Build a static Layer 3 EtherChannel between DSW1 and DSW2.
- Configure routes between the PC and server networks.
- Inspect the initial hash method and change it to source/destination IP.

## Network Topology

![network topology](../Photos/Lab-23/01-network-topology.png)

| Devices | Model | Role |
| --- | --- | --- |
| ASW1, ASW2 | 2960-24TT | Layer 2 access switches |
| DSW1, DSW2 | 3650-24PS | Multilayer distribution switches |
| PC1, PC2 | PC-PT | Clients on 172.16.1.0/24 |
| SRV1 | Server-PT | Server on 172.16.2.0/24 |

| Connection | Member interfaces | Intended channel |
| --- | --- | --- |
| ASW1–DSW1 | ASW1 Gi0/1–2 ↔ DSW1 Gi1/0/3–4 | Layer 2 LACP, Po1 |
| ASW2–DSW2 | ASW2 Gi0/1–2 ↔ DSW2 Gi1/0/3–4 | Layer 2 PAgP, Po1 |
| DSW1–DSW2 | Gi1/0/1–2 on each switch | Layer 3 static, Po2 in the later CLI evidence |

| Endpoint | Address | Gateway or purpose |
| --- | --- | --- |
| PC1 | 172.16.1.1/24 | DSW1 VLAN 1 SVI, 172.16.1.254 |
| PC2 | 172.16.1.2/24 | DSW1 VLAN 1 SVI, 172.16.1.254 |
| SRV1 | 172.16.2.1/24 | DSW2 VLAN 1 SVI, 172.16.2.254 |
| DSW1 routed channel | 10.0.0.1/30 | Transit to DSW2 |
| DSW2 routed channel | 10.0.0.2/30 | Transit to DSW1 |

Host and SVI addresses are preconfigured according to the topology. The two VLAN 1 LANs are separated by the routed transit link; they are different IP networks despite sharing a VLAN number locally.

## Step 1 — Verify the LACP Bundle

ASW1 and DSW1 both show `Po1(SU)` with protocol `LACP` and two `(P)` members. This confirms a Layer 2 channel in use with both links bundled.

![asw1 lacp summary](../Photos/Lab-23/02-asw1-lacp-summary.png)
![dsw1 lacp summary](../Photos/Lab-23/03-dsw1-lacp-summary.png)

The configuration pattern uses ASW1’s actual Gi0/1–2 ports and DSW1’s Gi1/0/3–4 ports:

```text
! ASW1
interface range GigabitEthernet0/1 - 2
 switchport mode trunk
 channel-group 1 mode active
interface Port-channel1
 switchport mode trunk

! DSW1
interface range GigabitEthernet1/0/3 - 4
 switchport mode trunk
 switchport trunk allowed vlan 1
 channel-group 1 mode active
interface Port-channel1
 switchport mode trunk
 switchport trunk allowed vlan 1
```

This is a normalized configuration example, not a complete captured command transcript. A later DSW1 running-config excerpt confirms trunk mode, VLAN 1 allowed, and `channel-group 1 mode active` on its access-facing members. The summary alone does not verify operational trunk status on both ends; `show interfaces trunk` would complete that check.

## Step 2 — Record the PAgP Failure

ASW2 reports a member compatibility error: Gi0/1 has DTP on while Gi0/2 has DTP off. The following summary shows `Po1(SD)` with protocol PAgP and both members marked `(I)`.

![asw2 pagp mismatch](../Photos/Lab-23/04-asw2-pagp-mismatch.png)

DSW2 likewise shows `Po1(SD)` and Gi1/0/3–4 as stand-alone `(I)` members.

![dsw2 pagp summary](../Photos/Lab-23/05-dsw2-pagp-summary.png)

| Flag | Meaning |
| --- | --- |
| S | Layer 2 |
| R | Layer 3 |
| U | In use |
| D | Down |
| P | Bundled in the port-channel |
| I | Stand-alone |
| s | Suspended |

`SD` means **Layer 2 and down**, not “suspended.” The error message mentions suspension during the mismatch, but the captured summary specifically shows stand-alone members. The observed error concerns DTP consistency between local member ports; it does not establish an LACP/PAgP mismatch between peers.

For the intended PAgP channel, the member ports should have consistent trunk/DTP settings and use compatible PAgP modes, such as `desirable` on both ends. LACP uses `active`/`passive`; PAgP uses `desirable`/`auto`. These are different negotiation protocols.

A corrected configuration and a later `Po1(SU)` summary with two `(P)` members are still needed to verify PAgP completion. Successful traffic later in the lab does not prove that both PAgP links bundled.

## Step 3 — Review the Routed EtherChannel

The first interface snapshot shows **Port-channel1** with `10.0.0.1` and status `up/up`. Since Po1 was previously the access-facing LACP channel, this snapshot does not demonstrate a clean final separation between Layer 2 Po1 and the routed channel.

![dsw1 interface address](../Photos/Lab-23/06-dsw1-interface-address.png)

The later captures use `interface po 2` and identify **Port-channel2** as the connected interface for 10.0.0.0/30. The draft’s reference to Port-channel12 does not match these later CLI results.

A consistent configuration pattern for the intended static routed bundle is shown below. It assigns the IP only to the logical interface; physical members remain unnumbered. This is a reference for the intended final configuration, not proof of the captured member assignments.

```text
! DSW1
ip routing
interface range GigabitEthernet1/0/1 - 2
 no switchport
 channel-group 2 mode on
 no shutdown
interface Port-channel2
 no switchport
 ip address 10.0.0.1 255.255.255.252
 no shutdown

! DSW2
ip routing
interface range GigabitEthernet1/0/1 - 2
 no switchport
 channel-group 2 mode on
 no shutdown
interface Port-channel2
 no switchport
 ip address 10.0.0.2 255.255.255.252
 no shutdown
```

Static `mode on` does not negotiate and requires compatible configuration at both ends. It is not interchangeable with an LACP or PAgP peer. Final summaries showing a routed channel in use, such as `Po2(RU)` with both physical members `(P)`, were not supplied.

## Step 4 — Verify Routes and PC2-to-Server Connectivity

DSW1 logs duplicate-address messages for `10.0.0.2` on Port-channel2, then shows the address being corrected to `10.0.0.1/30`. Its routing table contains:

```text
C  10.0.0.0/30 is directly connected, Port-channel2
C  172.16.1.0/24 is directly connected, Vlan1
S  172.16.2.0/24 [1/0] via 10.0.0.2
```

![dsw1 route and address correction](../Photos/Lab-23/07-dsw1-route-and-address-correction.png)

DSW2’s table provides the return path:

```text
C  10.0.0.0/30 is directly connected, Port-channel2
S  172.16.1.0/24 [1/0] via 10.0.0.1
C  172.16.2.0/24 is directly connected, Vlan1
```

The corresponding static-route commands are:

```text
! DSW1
ip route 172.16.2.0 255.255.255.0 10.0.0.2

! DSW2
ip route 172.16.1.0 255.255.255.0 10.0.0.1
```

PC2’s first ping to 172.16.2.1 times out four times. Two subsequent attempts each receive four replies with 0% loss; the last reports 17–21 ms round-trip times and TTL 126. This verifies PC2-to-SRV1 connectivity at that point. The captures do not establish the cause of the initial loss or provide a separate PC1 test.

![dsw2 route and pc2 ping](../Photos/Lab-23/08-dsw2-route-and-pc2-ping.png)

The later successful ping supports a working routed path after the address correction. A final interface/configuration check would still be needed to confirm Po1 cleanup and both members of the static bundle; ping alone cannot establish aggregation or failover.

## Step 5 — Inspect the Initial Hash Method

All four switches show `src-mac` in the supplied initial load-balancing captures. This records the starting state of these Packet Tracer devices rather than asserting a universal default for every Catalyst platform.

![asw1 dsw1 initial hash](../Photos/Lab-23/09-asw1-dsw1-initial-hash.png)
![asw2 dsw2 initial hash](../Photos/Lab-23/10-asw2-dsw2-initial-hash.png)

## Step 6 — Configure Source/Destination IP Hashing

The final output on every switch confirms the global setting:

```text
port-channel load-balance src-dst-ip
```

Verification uses:

```text
show etherchannel load-balance
```

The displayed mapping is:

```text
Non-IP: Source XOR Destination MAC address
IPv4:   Source XOR Destination IP address
IPv6:   Source XOR Destination IP address
```

### ASW1 and DSW1

![asw1 dsw1 ip hash](../Photos/Lab-23/11-asw1-dsw1-ip-hash.png)

### ASW2 and DSW2

![asw2 dsw2 ip hash](../Photos/Lab-23/12-asw2-dsw2-ip-hash.png)

Intermediate experiments include source-only and destination-only IP hashing, but the last displayed setting on all four switches is `src-dst-ip`.

The hash selects an outgoing member based on the configured fields. A single source/destination IP pair is not guaranteed to use both links, and the setting does not guarantee equal traffic distribution. Each switch chooses its egress member independently; matching hash algorithms on opposite ends is not required for channel formation. This lab sets them alike to meet its stated objective. No per-member utilization measurements are supplied.

## Verification Summary

| Objective | Result supported by screenshots |
| --- | --- |
| ASW1–DSW1 LACP | Po1(SU), two bundled members on both switches |
| Layer 2 trunks | DSW1 member configuration shown; complete operational trunk check pending |
| ASW2–DSW2 PAgP | Po1(SD), stand-alone members; successful bundling unverified |
| Routed distribution link | Later route tables use Port-channel2; final static member summary pending |
| Address correction | DSW1 Po2 changed to 10.0.0.1 after duplicate 10.0.0.2 messages |
| Reachability | PC2-to-SRV1 repeated pings succeed after initial loss |
| Hashing | Initial src-mac and final src-dst-ip verified on all four switches |
| Saved topology | `.pkt` pending |

## Lessons Learned

- Read the channel and member flags separately: an interface being up is not proof it is bundled.
- Keep DTP and trunk settings consistent across members, and distinguish those settings from EtherChannel negotiation.
- Assign a routed channel’s IP address to the logical interface, with unique addresses at the two ends.
- Verify both forward and return routes before judging connectivity.
- Successful pings, successful bundling, and successful failover are separate outcomes.
- Hash configuration controls traffic selection; it does not prove even distribution.

## Lab Status

**Documentation complete with twelve original screenshots.** LACP, PC2-to-server connectivity, and the final hashing setting are verified. PAgP recovery, final routed-bundle membership, and full trunk verification remain pending. No bandwidth or link-failure test is claimed.
