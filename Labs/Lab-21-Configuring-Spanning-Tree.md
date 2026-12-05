# Lab 21 — Configuring Spanning Tree

## Overview

I used a four-switch Packet Tracer topology to configure separate STP roots for VLANs 1 and 2, examine interface costs and port priorities, and enable PortFast and BPDU Guard on host-facing ports. The evidence shows successful root assignments and edge-port configuration, along with a cost-versus-priority discrepancy that needs a follow-up check.

## Objectives

- Inspect the initial per-VLAN root bridges and port roles.
- Set SW1 as primary root for VLAN 1 and secondary for VLAN 2, with complementary roles on SW2.
- Examine how path cost and port priority affect root-port selection.
- Configure PortFast and BPDU Guard on SW3 and SW4 Fa0/3.

## Network Topology

![network topology](../Photos/Lab-21/01-network-topology.png)

| Device | Model | Connection or purpose |
| --- | --- | --- |
| SW1, SW2 | 2960-24TT | Primary and secondary root candidates |
| SW3 | 2960-24TT | PC1 access switch |
| SW4 | 2960-24TT | PC2 access switch |
| PC1 | PC-PT | VLAN 1, subnet 172.16.0.0/25, SW3 Fa0/3 |
| PC2 | PC-PT | VLAN 2, subnet 172.16.0.128/25, SW4 Fa0/3 |

The five switch links connect SW1 Fa0/1–SW3 Fa0/1, SW1 Fa0/2–SW4 Fa0/2, SW1 Fa0/3–SW2 Fa0/3, SW2 Fa0/1–SW4 Fa0/1, and SW2 Fa0/2–SW3 Fa0/2. The running configurations identify PVST mode and trunk uplinks.

## Step 1 — Inspect the Initial STP State

The initial CLI captures identify **SW2 as root for both VLANs**, with MAC address `0001.4301.4B81`. All switches initially have base priority 32768; the displayed values include the VLAN ID, giving 32769 for VLAN 1 and 32770 for VLAN 2. SW2 has the lowest MAC address among these switches.

| Switch | MAC address | Fa0/1 | Fa0/2 | Fa0/3 |
| --- | --- | --- | --- | --- |
| SW1 | 0060.2F90.D14A | Alternate / blocking | Designated / forwarding | Root / forwarding |
| SW2 | 0001.4301.4B81 | Designated / forwarding | Designated / forwarding | Designated / forwarding |
| SW3 | 0040.0B50.AA56 | Designated / forwarding | Root / forwarding | Designated / forwarding in VLAN 1 only |
| SW4 | 0090.0C03.2D70 | Root / forwarding | Alternate / blocking | Designated / forwarding in VLAN 2 only |

The uplink roles in this table match both VLAN instances in the initial captures. Each non-root switch has a direct root path with cost 19. SW3 Fa0/3 is absent from VLAN 2, and SW4 Fa0/3 is absent from VLAN 1, matching their access VLANs.

### SW1 initial verification

![sw1 initial stp](../Photos/Lab-21/02-sw1-initial-stp.png)

### SW2 initial verification

![sw2 initial root](../Photos/Lab-21/03-sw2-initial-root.png)

### SW3 initial verification

![sw3 initial stp](../Photos/Lab-21/04-sw3-initial-stp.png)

### SW4 initial verification

![sw4 initial stp](../Photos/Lab-21/05-sw4-initial-stp.png)

## Step 2 — Assign Primary and Secondary Roots

The configuration sequence for the intended root placement is:

```text
! SW1, global configuration
spanning-tree vlan 1 root primary
spanning-tree vlan 2 root secondary

! SW2, global configuration
spanning-tree vlan 2 root primary
spanning-tree vlan 1 root secondary
```

| Switch | VLAN 1 effective priority | VLAN 2 effective priority | Intended role |
| --- | --- | --- | --- |
| SW1 | 24577 | 28674 | VLAN 1 primary, VLAN 2 secondary |
| SW2 | 28673 | 24578 | VLAN 1 secondary, VLAN 2 primary |

In this lab, primary roots have base priority 24576 and secondary candidates have base priority 28672. The primary macro can choose a lower priority when necessary to beat an existing root; it is not an unconditional fixed-priority setting. “Secondary” configures a priority rather than a separate operational STP port or bridge role.

The first SW1 capture is an intermediate state: it reports itself as root for **both** VLANs, including VLAN 2 at 28674. That snapshot alone does not establish the final split-root result.

![sw1 root priorities](../Photos/Lab-21/06-sw1-root-priorities.png)

The later SW2 capture identifies SW1 as the VLAN 1 root and SW2 as the VLAN 2 root. SW2 Fa0/3 is root forwarding for VLAN 1, while its Fa0/1 and Fa0/2 are designated forwarding. The later SW1 capture in Step 4 also confirms that VLAN 2 reaches SW2 through SW1 Fa0/3.

![sw2 root priorities](../Photos/Lab-21/07-sw2-root-priorities.png)

With default costs before the cost exercise, the expected uplink roles after convergence are:

| VLAN | Switch | Fa0/1 | Fa0/2 | Fa0/3 |
| --- | --- | --- | --- | --- |
| 1 | SW1 | Designated | Designated | Designated |
| 1 | SW2 | Designated | Designated | Root |
| 1 | SW3 | Root | Alternate | Designated, host |
| 1 | SW4 | Alternate | Root | Not in VLAN 1 |
| 2 | SW1 | Designated | Designated | Root |
| 2 | SW2 | Designated | Designated | Designated |
| 2 | SW3 | Alternate | Root | Not in VLAN 2 |
| 2 | SW4 | Root | Alternate | Designated, host |

This is the expected topology derived from the configured roots and equal FastEthernet costs. Final per-VLAN CLI captures from SW3 and SW4 were not supplied, so those derived roles are not presented as measured results. Root and designated ports forward after convergence; alternate ports block.

## Step 3 — Increase SW4 Fa0/2 Cost

The requested VLAN-specific change is:

```text
interface FastEthernet0/2
 spanning-tree vlan 1 cost 100
```

For VLAN 1, SW4’s direct path to root SW1 would then cost 100. The alternative through SW2 costs 19 + 19 = 38, so **SW4 should select Fa0/1 toward SW2** instead of Fa0/2 toward SW1.

The SW4 running configuration in Step 5 actually shows `spanning-tree cost 100` on Fa0/2, without a VLAN qualifier. This applies an interface cost across its STP VLAN instances rather than limiting the override to VLAN 1. VLAN 2 should continue to prefer Fa0/1 directly to its root, SW2. A post-change STP role table from SW4 is still needed to verify the operational result.

## Step 4 — Distinguish Port Priority from Path Cost

The requested priority exercise uses:

```text
interface FastEthernet0/1
 spanning-tree vlan 1 port-priority 240
```

With SW1 as VLAN 1 root and normal receiving-port costs on SW3, SW3’s direct path through Fa0/1 costs 19, compared with 38 through SW2. Raising the sending port priority to 240 should **not** change that choice: the lower total path cost is evaluated before port-ID tie-breakers.

However, the supplied SW1 output shows **Cost 240** on Fa0/1 while `Prio.Nbr` remains **128.1**. This demonstrates a cost override, not successful verification of port priority 240. A successful priority change would show `240.1` in that field. Increasing a root switch’s own outgoing port cost also does not add that cost to the neighbor’s received path calculation; SW3 adds its own receiving-port cost to the root’s advertised cost of zero.

![sw1 cost versus priority](../Photos/Lab-21/08-sw1-cost-versus-priority.png)

Follow-up verification should check SW1’s Fa0/1 configuration and VLAN 1 port ID, then inspect SW3’s VLAN 1 root port. The supplied screenshot does not establish that the requested priority change was completed.

## Step 5 — Configure PortFast and BPDU Guard

SW3 Fa0/3 is an access port for PC1 in VLAN 1. Its running configuration confirms:

```text
interface FastEthernet0/3
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
```

![sw3 portfast bpduguard](../Photos/Lab-21/09-sw3-portfast-bpduguard.png)

SW4 Fa0/3 connects PC2 in VLAN 2. Its running configuration confirms:

```text
interface FastEthernet0/3
 switchport access vlan 2
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
```

![sw4 portfast bpduguard](../Photos/Lab-21/10-sw4-portfast-bpduguard.png)

PortFast lets these host-facing ports enter forwarding without the usual listening and learning delay. BPDU Guard places a port into an error-disabled state if it receives a BPDU. The screenshots verify the settings; they do not show a BPDU-triggered shutdown test.

## Verification and Remaining Checks

| Item | Evidence-based result |
| --- | --- |
| Initial root election | SW2 is root for VLANs 1 and 2 |
| Final root assignments | SW1 is VLAN 1 root; SW2 is VLAN 2 root |
| Secondary priorities | SW1 VLAN 2 and SW2 VLAN 1 use base priority 28672 |
| SW4 Fa0/2 cost | Interface-wide cost 100 appears in running configuration; final role check pending |
| SW1 Fa0/1 priority exercise | Cost 240 is shown, but port priority remains 128; correction/verification pending |
| PortFast and BPDU Guard | Configured on SW3 and SW4 Fa0/3 |
| Packet Tracer file | `.pkt` pending |

Useful follow-up commands are:

```text
show spanning-tree vlan 1
show spanning-tree vlan 2
show spanning-tree active
show running-config
```

## Lessons Learned

- PVST allows different VLANs to use different root bridges.
- A secondary-root priority does not make a switch the current root while a better bridge ID exists.
- Root-port selection compares total path cost before port-ID tie-breakers.
- Cost and port priority occupy different output fields and must be verified separately.
- Interface-wide and per-VLAN cost commands have different scopes.
- CLI output is stronger evidence than topology annotations, which can represent an earlier state.

## Lab Status

**Root placement and edge-port configuration verified.** All ten original screenshots are included. The cost-scope and port-priority discrepancies are documented, with operational path verification still pending. No failover, BPDU Guard trigger, or host connectivity test is claimed.
