# Lab 22 — RSTP: Root Bridge Behavior and Link Types

## Overview

I examined RSTP in a four-switch topology with two hubs and six PCs. The central finding was a backup port on the root bridge: two ports from the same switch connect to one shared segment, so only one forwards. I also verified the other switches’ port roles and the host-facing PortFast and BPDU Guard settings.

## Objectives

- Identify the VLAN 1 root bridge and explain its backup port.
- Predict and verify root, designated, alternate, and backup roles.
- Distinguish shared and point-to-point links from edge-port status.
- Review the appropriate interface settings against the supplied CLI evidence.

## Network Topology

![network topology](../Photos/Lab-22/01-network-topology.png)

The topology uses four Cisco 2960 switches, Hub0 and Hub1, and PC1–PC6. All displayed bridge priorities are 32769: base priority 32768 plus VLAN ID 1.

| Switch | MAC address | VLAN 1 role |
| --- | --- | --- |
| SW1 | 0005.5E4E.714B | Root bridge |
| SW2 | 00D0.5882.4834 | Non-root |
| SW3 | 000C.8519.6EBA | Non-root |
| SW4 | 00E0.A381.AD46 | Non-root |

| Segment | Connections |
| --- | --- |
| SW1–SW2 | Fa0/1 on both switches |
| Hub1 shared segment | SW1 Fa0/2, SW1 Fa0/3, and SW3 Fa0/2 |
| SW2–SW3 | Gi0/1 on both switches |
| SW2–SW4 | Fa0/2 on both switches |
| SW3–SW4 | Fa0/1 on both switches |
| Hub0 host segment | SW1 Fa0/24, PC1, and PC2 |
| Direct host links | SW2 Fa0/23 to PC4, SW2 Fa0/24 to PC5, SW3 Fa0/24 to PC3, SW4 Fa0/24 to PC6 |

## Step 1 — Identify the Root and Explain the Backup Port

SW1 wins the root election because its MAC address is lowest among switches with equal priority. Its CLI explicitly reports `This bridge is the root` and `Spanning tree enabled protocol rstp`.

![sw1 root bridge](../Photos/Lab-22/02-sw1-root-bridge.png)

SW1 Fa0/3 is `Back BLK`, while Fa0/2 is designated forwarding. Both attach to **Hub1**, the same shared segment. SW1 receives its own bridge’s BPDUs through that hub; the lower port ID on Fa0/2 (128.2 versus 128.3) wins designated-port selection. Fa0/3 becomes a backup to that designated port.

The hub alone is not enough to create a backup role: the key is **two ports from the same switch on the same segment**. Hub0 has only one SW1 connection and does not cause this backup port.

![sw1 backup port](../Photos/Lab-22/03-sw1-backup-port.png)

A backup port provides redundancy for the same segment’s designated port. An alternate port provides another path toward the root through another bridge. Both discard ordinary data traffic while retaining their STP function. The CLI displays `BLK`; RSTP calls the non-forwarding state **discarding**. Roles and states remain separate concepts.

## Step 2 — Verify All Participating Ports

This table records the VLAN 1 output before the later edge-port configuration captures. `P2p` and `Shr` are the displayed link types; they do not, by themselves, establish edge status.

| Switch | Port | Role | CLI state | Local cost | Link type |
| --- | --- | --- | --- | --- | --- |
| SW1 | Fa0/1 | Designated | FWD | 19 | P2p |
| SW1 | Fa0/2 | Designated | FWD | 19 | Shr |
| SW1 | Fa0/3 | Backup | BLK | 19 | Shr |
| SW1 | Fa0/24 | Designated | FWD | 19 | Shr |
| SW2 | Fa0/1 | Root | FWD | 19 | P2p |
| SW2 | Fa0/2 | Designated | FWD | 19 | P2p |
| SW2 | Gi0/1 | Alternate | BLK | 4 | P2p |
| SW2 | Fa0/23 | Designated | FWD | 19 | P2p |
| SW2 | Fa0/24 | Designated | FWD | 19 | P2p |
| SW3 | Fa0/1 | Designated | FWD | 19 | P2p |
| SW3 | Fa0/2 | Root | FWD | 19 | Shr |
| SW3 | Gi0/1 | Designated | FWD | 4 | P2p |
| SW3 | Fa0/24 | Designated | FWD | 19 | P2p |
| SW4 | Fa0/1 | Root | FWD | 19 | P2p |
| SW4 | Fa0/2 | Alternate | BLK | 19 | P2p |
| SW4 | Fa0/24 | Designated | FWD | 19 | P2p |

### SW2

SW2 reaches SW1 directly through Fa0/1 with root path cost 19. Going through SW3 over Gi0/1 would cost 4 + 19 = 23, so the faster local interface does not win root-port selection. On the SW2–SW3 segment, both bridges advertise root cost 19; SW3’s lower bridge ID makes its Gi0/1 designated and SW2’s Gi0/1 alternate.

![sw2 port roles](../Photos/Lab-22/04-sw2-port-roles.png)

### SW3

SW3 reaches SW1 through Hub1 on Fa0/2 with cost 19. Its alternative through SW2 would cost 23. Fa0/1, Gi0/1, and the PC3-facing Fa0/24 are designated forwarding.

![sw3 port roles](../Photos/Lab-22/05-sw3-port-roles.png)

### SW4

SW4 has equal-cost paths through SW2 and SW3: 19 + 19 = 38. SW3 has the lower bridge ID, so SW4 selects Fa0/1 toward SW3 as its root port. Fa0/2 toward SW2 is alternate. This tie is resolved by the upstream bridge ID before comparing upstream port IDs.

![sw4 port roles](../Photos/Lab-22/06-sw4-port-roles.png)

Some topology annotations call blocked ports “Back.” The CLI distinguishes them: SW1 Fa0/3 is backup; SW2 Gi0/1 and SW4 Fa0/2 are alternate.

## Step 3 — Classify Link Types and Edge Status

Point-to-point and shared describe the link. Edge describes whether a port is expected to lead only to end hosts. These properties are distinct: enabling PortFast does not turn a hub into a point-to-point medium.

| Interfaces | Appropriate classification |
| --- | --- |
| Direct switch-to-switch links | Point-to-point; not edge |
| SW1 Fa0/2 and Fa0/3, SW3 Fa0/2 through Hub1 | Shared; not edge, because switches share the segment |
| SW1 Fa0/24 through Hub0 | Shared; edge configuration is appropriate for this host-only segment |
| Direct PC-facing ports | Point-to-point physical links; edge via PortFast |

**SW1 Fa0/24 correctly shows `Shr`.** It connects to Hub0 and two PCs, not directly to a single PC. The supplied configuration enables PortFast on this host-only segment. That can coexist with a shared link type; forcing `point-to-point` would misdescribe the topology.

The manual link-type commands for the relevant interface contexts are:

```text
! Direct switch-to-switch interface
spanning-tree link-type point-to-point

! Hub-connected interface
spanning-tree link-type shared
```

These are the settings appropriate to the topology. The screenshots show operational `P2p`/`Shr` types, but do not show explicit manual link-type overrides on every interface. Those types can also be derived automatically from duplex. Manual override completion is therefore not verified by the supplied captures.

## Step 4 — Verify Edge-Port Configuration

The running-configuration excerpts show this configuration on SW1 Fa0/24, SW2 Fa0/23 and Fa0/24, SW3 Fa0/24, and SW4 Fa0/24:

```text
switchport mode access
spanning-tree portfast
spanning-tree bpduguard enable
```

PortFast enables edge behavior and avoids the normal forwarding delay for host connections. BPDU Guard error-disables the port if a BPDU is received. The screenshots confirm configuration, not a BPDU-triggered shutdown test.

### SW1 — Hub0 and PCs 1–2

![sw1 edge configuration](../Photos/Lab-22/07-sw1-edge-configuration.png)

### SW2 — PCs 4–5

![sw2 edge configuration](../Photos/Lab-22/08-sw2-edge-configuration.png)

### SW3 — PC3

![sw3 edge configuration](../Photos/Lab-22/09-sw3-edge-configuration.png)

### SW4 — PC6

![sw4 edge configuration](../Photos/Lab-22/10-sw4-edge-configuration.png)

## Verification Commands

The supplied evidence uses STP output and running-configuration excerpts:

```text
show spanning-tree active
show running-config
```

A final `show spanning-tree vlan 1` or detailed interface check after configuration would confirm operational edge status and link types alongside the saved settings.

## Lessons Learned

- A root bridge can have a backup port when two of its ports share one segment.
- Backup and alternate are different roles, even though both discard data traffic.
- Total path cost determines the preferred path; a GigabitEthernet port is not automatically the root port.
- Equal-cost paths can be decided by the upstream bridge ID.
- Shared link type and edge status can coexist on a host-only hub segment.
- Operational link types do not prove that manual overrides were configured.

## Lab Status

**Root election, all 16 participating port roles, and five host-facing PortFast/BPDU Guard configurations are documented with ten original screenshots.** Explicit manual link-type overrides and final operational edge verification remain unconfirmed. No convergence timing, failover, host ping, or BPDU Guard trigger test is claimed. The saved Packet Tracer `.pkt` file is pending.
