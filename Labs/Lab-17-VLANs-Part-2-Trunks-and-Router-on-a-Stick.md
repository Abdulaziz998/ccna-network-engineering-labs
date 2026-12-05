# Lab 17 - VLANs Part 2: Trunks, Native VLANs, and Router-on-a-Stick

## Overview

This lab extends VLANs across two switches and connects them to R1 through a single physical router link. The work focuses on access-port membership, 802.1Q trunks, allowed VLAN lists, native VLAN consistency, and router subinterfaces.

The screenshots show working VLAN 10 communication across the switches and to its gateway. They also reveal remaining verification work: SW2 does not list VLAN 30 as active, and full inter-VLAN host connectivity is not demonstrated by the supplied broadcast tests.

## Network Topology

The topology contains R1, two 2960 switches, and seven PCs. SW1 G0/1 connects to SW2 G0/1. SW2 G0/2 connects to R1 G0/0 for router-on-a-stick routing.

![Lab 17 topology with seven PCs and three VLANs](../Photos/Lab-17/01-network-topology.png)

| VLAN | Subnet | Intended gateway | PCs and topology addresses |
| --- | --- | --- | --- |
| 10 | 10.0.0.0/26 | 10.0.0.62 | PC1 .1, PC2 .2, PC7 .3, PC6 .4 |
| 20 | 10.0.0.64/26 | 10.0.0.126 | PC5 .65 |
| 30 | 10.0.0.128/26 | 10.0.0.190 | PC3 .129, PC4 .130 |

All addresses in the final column begin with `10.0.0`. The subnet mask is `255.255.255.192`. The switch captures use default names such as `VLAN0010`; custom department names are not verified here.

## 1. Verify Access-Port Membership

### SW1

`show vlan brief` places Fa0/1 and Fa0/2 in VLAN 10, and Fa0/3 and Fa0/4 in VLAN 30.

![SW1 VLAN membership and active PC-facing interfaces](../Photos/Lab-17/02-sw1-access-ports.png)

### SW2

The command history assigns Fa0/1 to VLAN 20. The VLAN table places Fa0/2 and Fa0/3 in VLAN 10. All three PC-facing ports are shown as `up/up`.

![SW2 access-port assignments and interface status](../Photos/Lab-17/03-sw2-access-ports.png)

| Switch | Port | Connected PC | VLAN |
| --- | --- | --- | --- |
| SW1 | Fa0/1 | PC1 | 10 |
| SW1 | Fa0/2 | PC2 | 10 |
| SW1 | Fa0/3 | PC3 | 30 |
| SW1 | Fa0/4 | PC4 | 30 |
| SW2 | Fa0/1 | PC5 | 20 |
| SW2 | Fa0/2 | PC6 | 10 |
| SW2 | Fa0/3 | PC7 | 10 |

The additional SW1 capture confirms Fa0/1 through Fa0/4 are `up/up`. Although the surrounding screenshot text mentions SW2, the device window and output are from SW1.

![Additional SW1 interface-status verification](../Photos/Lab-17/04-sw1-port-status.png)

## 2. Inspect the SW1 Trunk

```text
show interfaces trunk
```

![SW1 G0/1 trunk state and VLAN lists](../Photos/Lab-17/05-sw1-trunk-baseline.png)

The captured SW1 G0/1 output shows:

| Field | Value |
| --- | --- |
| Mode | on |
| Encapsulation | 802.1q |
| Status | trunking |
| Native VLAN | 1001 |
| Allowed VLANs | 1–1005 |
| Allowed and active VLANs | 1,10,30 |
| Forwarding and not pruned | 1,10,30 |

An allowed list and an active VLAN list describe different conditions. This trunk still allows the full displayed range; it has not yet been restricted to only the required VLANs.

## 3. Recognize the Native VLAN Mismatch

![CDP native VLAN mismatch warning on the inter-switch link](../Photos/Lab-17/06-native-vlan-mismatch.png)

CDP reports SW1 G0/1 using native VLAN 1001 while the connected SW2 G0/1 uses native VLAN 1. The same capture still shows the SW1 port as `trunking`: an operational trunk status alone does not prove that both ends agree on their native VLAN.

Later SW2 output shows G0/1 using native VLAN 1001, matching the captured SW1 value. This supports an apparent alignment of the two ends, although a final paired verification and cleared warning history are not supplied.

## 4. Compare SW2 Allowed and Active VLANs

![SW2 trunk allowed lists and active VLAN lists](../Photos/Lab-17/07-sw2-allowed-and-active-vlans.png)

The later SW2 output shows two trunks:

| SW2 port | Connection | Native VLAN | Allowed VLANs | Allowed and active | Forwarding and not pruned |
| --- | --- | --- | --- | --- | --- |
| G0/1 | SW1 | 1001 | 1–1005 | 1,10,20 | 1,10,20 |
| G0/2 | R1 | 1 | 10,20,30 | 10,20 | 10,20 |

**VLAN 30 is allowed on G0/2 but is absent from SW2's active and forwarding lists.** The earlier SW2 VLAN table also lacks VLAN 30. Its presence and active state on SW2 must be corrected and verified before claiming a working VLAN 30 path to R1.

The command history adds VLANs to G0/2's existing allowed list:

```text
interface g0/2
 switchport mode trunk
 switchport trunk allowed vlan add 10
 switchport trunk allowed vlan add 20
 switchport trunk allowed vlan add 30
```

![SW2 trunk configuration command history](../Photos/Lab-17/08-sw2-trunk-command-history.png)

The `add` keyword preserves the existing list. Adding 10 and 20 to an already unrestricted G0/1 list does not restrict that port to those VLANs; its output remains `1–1005`.

For this topology, VLANs 10 and 30 need to cross the SW1–SW2 link to reach R1. VLAN 20 is local to SW2 and must reach R1 through G0/2. A restricted configuration should be checked against those actual traffic paths.

## 5. Verify Router Subinterfaces

![R1 subinterface IP addresses and up/up states](../Photos/Lab-17/09-r1-subinterface-status.png)

`show ip interface brief` confirms the following:

| R1 interface | Address | Status / protocol |
| --- | --- | --- |
| G0/0 | Unassigned | up/up |
| G0/0.10 | 10.0.0.62 | up/up |
| G0/0.20 | 10.0.0.126 | up/up |
| G0/0.30 | 10.0.0.190 | up/up |

The capture also contains unassigned subinterfaces .11–.19 and .21–.29. They are not needed for the three-VLAN plan and should be reviewed before retaining them.

Router-on-a-stick requires each VLAN subinterface to use the corresponding 802.1Q VLAN ID. The supplied interface summary does not show the encapsulation commands or subnet masks. Those settings require a running-configuration check; `up/up` alone does not verify them or prove end-to-end routing.

## 6. Interpret the Captured Ping Tests

![PC1 broadcast pings and returned replies](../Photos/Lab-17/10-pc1-broadcast-ping-tests.png)

The ping window belongs to **PC1**, not R1.

### VLAN 10 Broadcast Test

```text
ping 10.0.0.63
```

The replies come from `10.0.0.62` (R1), `.2` (PC2), `.3` (PC7), and `.4` (PC6). Packet Tracer reports four requests sent and sixteen replies received, with zero loss. Multiple devices respond to the broadcast destination, so this is not a conventional four-request unicast test.

These replies demonstrate VLAN 10 connectivity across both switches and reachability of the VLAN 10 gateway.

### Second Broadcast Destination

The lower part of the capture shows a ping to `10.0.0.127`, VLAN 20's broadcast address. The visible replies are from `10.0.0.62`, not PC5 at `10.0.0.65`. This capture does not establish a successful PC1-to-PC5 unicast test or full inter-VLAN connectivity.

## Verification Summary

| Check | Evidence and result |
| --- | --- |
| Access-port membership | SW1 and SW2 VLAN tables match the topology |
| SW1 trunk | G0/1 trunking with 802.1Q; allowed list remains 1–1005 |
| Native VLAN | Initial 1001/1 mismatch; later SW2 shows 1001 on G0/1 |
| SW2 router-facing trunk | G0/2 allows 10,20,30; only 10,20 active and forwarding |
| Router subinterfaces | .10, .20, and .30 have expected addresses and are up/up |
| VLAN 10 reachability | Broadcast replies from hosts on both switches and R1 |
| Inter-VLAN unicast | Not demonstrated by the supplied screenshots |

## Follow-Up Checks

- Create or restore VLAN 30 on SW2 and verify it appears in the active and forwarding lists on both trunks.
- Restrict the inter-switch allowed lists to the required VLANs and verify both ends use native VLAN 1001.
- Inspect R1's subinterface masks and 802.1Q VLAN IDs; review the extra unassigned subinterfaces.
- From PC1, test PC5 at `10.0.0.65` and PC3 at `10.0.0.129`, then test the return direction and remaining hosts.
- Save the verified configurations and Packet Tracer project.

## Commands Practiced

```text
show vlan brief
show ip interface brief
show interfaces trunk
interface <interface-id>
switchport access vlan <vlan-id>
switchport mode trunk
switchport trunk allowed vlan add <vlan-list>
no shutdown
ping <destination-address>
```

## Key Takeaways

- Trunk verification requires checking allowed, active, and forwarding VLAN lists separately.
- An allowed VLAN must also exist and be active on the switch to carry traffic.
- A trunk can remain operational while CDP reports a native VLAN mismatch.
- Subinterface status and broadcast replies are useful checks, but inter-VLAN unicast tests are needed to verify routing between hosts.

## Lab Status

**Access ports, trunk behavior, router subinterface states, and VLAN 10 broadcast reachability documented with 10 screenshots.**

VLAN 30 activation on SW2, restricted inter-switch allowed lists, final native VLAN verification, and inter-VLAN unicast tests remain to be documented. The saved `.pkt` file is pending.
