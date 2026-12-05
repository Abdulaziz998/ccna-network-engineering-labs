# Lab 20 — Analyzing STP: Port Roles Across Four Switches

## Overview

In this lab, I analyzed an existing four-switch topology to determine how Spanning Tree Protocol (STP) prevents Layer 2 loops. I identified the root bridge, calculated paths toward it, and compared the predicted port roles with the switches’ CLI output for VLAN 1.

This exercise focused on interpreting STP behavior rather than changing the configuration.

## Objectives

- Identify the root bridge using bridge IDs.
- Determine root, designated, and alternate ports.
- Explain cumulative path costs and the tie-breaker between parallel links.
- Verify the results with `show spanning-tree detail`.

## Network Topology

![Four-switch topology with bridge priorities, MAC addresses, and redundant links](../Photos/Lab-20/01-network-topology.png)

All four devices are Cisco 2960-24TT switches. The priorities below include the VLAN 1 extended system ID.

| Switch | Effective priority | MAC address | Role |
| --- | --- | --- | --- |
| SW1 | 32769 | 0001.4338.79D8 | Non-root bridge |
| SW2 | 28673 | 0002.16D6.D0B8 | Non-root bridge |
| SW3 | 24577 | 00E0.F9E6.44A5 | Root bridge |
| SW4 | 32769 | 0090.0C01.9587 | Non-root bridge |

| Link | First endpoint | Second endpoint |
| --- | --- | --- |
| 1 | SW1 Fa0/1 | SW2 Fa0/1 |
| 2 | SW1 Fa0/2 | SW2 Fa0/2 |
| 3 | SW1 Fa0/3 | SW3 Fa0/2 |
| 4 | SW1 Fa0/4 | SW3 Fa0/1 |
| 5 | SW2 Fa0/3 | SW3 Fa0/3 |
| 6 | SW2 Gi0/1 | SW4 Gi0/1 |
| 7 | SW3 Gi0/1 | SW4 Gi0/2 |

## Step 1 — Identify the Root Bridge

SW3 has the lowest effective bridge priority, 24577, so it wins the root election. No MAC-address tie-breaker is needed. Although SW1 has a lower MAC address, bridge priority takes precedence.

![SW3 identified as the root bridge](../Photos/Lab-20/02-root-bridge-analysis.png)

The configured base priorities are 32768, 28672, 24576, and 32768 for SW1 through SW4 respectively; adding VLAN ID 1 produces the displayed values.

## Step 2 — Calculate the Root Paths

The captured interface costs are 19 for FastEthernet and 4 for GigabitEthernet. Root-port selection compares the total cost to the root.

| Switch | Selected path to SW3 | Total root path cost |
| --- | --- | --- |
| SW3 | Root bridge itself | 0 |
| SW4 | Gi0/2 directly to SW3 | 4 |
| SW2 | Gi0/1 through SW4 to SW3 | 4 + 4 = 8 |
| SW1 | Fa0/4 directly to SW3 | 19 |

SW2 chooses the two-hop GigabitEthernet path through SW4 because its cost of 8 is lower than the direct FastEthernet path’s cost of 19. The local port cost of 4 on SW2 Gi0/1 is only one component of that total.

SW1 has two equal-cost direct links to SW3. Both receive information from the same root bridge, so the sending port ID breaks the tie: SW3 Fa0/1 (128.1) wins over SW3 Fa0/2 (128.2). Because SW3 Fa0/1 connects to **SW1 Fa0/4**, Fa0/4 becomes SW1’s root port. The lowest local interface number does not decide this tie. A path through SW2 would cost 19 + 8 = 27.

## Step 3 — Verify SW3

The detailed STP output shows all four participating SW3 interfaces as designated forwarding ports. As the root bridge, SW3 has no root port.

![SW3 Fa0/1, Fa0/2, Fa0/3, and Gi0/1 designated forwarding](../Photos/Lab-20/03-sw3-designated-ports.png)

## Step 4 — Verify SW1

SW1 Fa0/4 is root forwarding. Fa0/3 is alternate blocking because it loses the parallel-link tie-breaker. Fa0/1 and Fa0/2 are also alternate blocking: on both links to SW2, SW2 has the lower root path cost (8 versus 19), so SW2 supplies the designated ports.

![SW1 Fa0/4 root forwarding and Fa0/1 through Fa0/3 alternate blocking](../Photos/Lab-20/04-sw1-root-and-alternate-ports.png)

## Step 5 — Verify SW2

SW2 Gi0/1 is root forwarding through SW4. Fa0/3, the direct FastEthernet link to SW3, is alternate blocking. Fa0/1 and Fa0/2 are designated forwarding toward SW1.

![SW2 designated FastEthernet ports, alternate Fa0/3, and root Gi0/1](../Photos/Lab-20/05-sw2-port-roles.png)

## Step 6 — Verify SW4

SW4 Gi0/2 is root forwarding directly to SW3, with a root path cost of 4. Gi0/1 is designated forwarding toward SW2 because SW4 has the lower root path cost on that segment (4 versus 8).

![SW4 Gi0/2 root forwarding and Gi0/1 designated forwarding](../Photos/Lab-20/06-sw4-root-and-designated-ports.png)

## Verified Port Roles

The screenshots use “alternate blocking” for the ports labeled “non-designated” in the topology annotations. Roles below apply to VLAN 1.

| Switch | Interface | Local port cost | Role | State |
| --- | --- | --- | --- | --- |
| SW1 | Fa0/1 | 19 | Alternate | Blocking |
| SW1 | Fa0/2 | 19 | Alternate | Blocking |
| SW1 | Fa0/3 | 19 | Alternate | Blocking |
| SW1 | Fa0/4 | 19 | Root | Forwarding |
| SW2 | Fa0/1 | 19 | Designated | Forwarding |
| SW2 | Fa0/2 | 19 | Designated | Forwarding |
| SW2 | Fa0/3 | 19 | Alternate | Blocking |
| SW2 | Gi0/1 | 4 | Root | Forwarding |
| SW3 | Fa0/1 | 19 | Designated | Forwarding |
| SW3 | Fa0/2 | 19 | Designated | Forwarding |
| SW3 | Fa0/3 | 19 | Designated | Forwarding |
| SW3 | Gi0/1 | 4 | Designated | Forwarding |
| SW4 | Gi0/1 | 4 | Designated | Forwarding |
| SW4 | Gi0/2 | 4 | Root | Forwarding |

The resulting forwarding tree uses three links:

- SW1 Fa0/4 ↔ SW3 Fa0/1
- SW3 Gi0/1 ↔ SW4 Gi0/2
- SW4 Gi0/1 ↔ SW2 Gi0/1

The remaining physical links stay present, with an alternate port blocking each redundant path.

## Verification Command

The supplied captures show detailed STP results for all four switches:

```text
show spanning-tree detail
```

The output identifies each interface’s role and state, local path cost, port ID, designated bridge, and root information. These fields support the role table above.

## Lessons Learned

- Bridge priority takes precedence over the MAC address during root election.
- The preferred root path depends on cumulative cost, so two faster links can beat one slower link.
- Equal-cost parallel links can be decided by the upstream sending port ID.
- Each segment has a designated port, and alternate ports block redundant forwarding paths.
- Local port cost and total root path cost describe different quantities.

## Lab Status

**STP analysis complete:** root election and all 14 participating port roles are supported by the four switch captures. Six original screenshots are included. Link-failure and reconvergence testing are not shown in this evidence. The saved Packet Tracer `.pkt` file is pending.
