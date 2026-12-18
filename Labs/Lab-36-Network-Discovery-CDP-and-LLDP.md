# Lab 36 — Network Discovery with CDP and LLDP

## Overview

This Packet Tracer lab explores neighbor discovery across three Cisco 2911 routers, three 2960-24TT switches, and three PCs. The exercise uses CDP to help document the topology, disables discovery on PC-facing ports, and transitions network-device links to LLDP.

**Evidence status:** The supplied screenshots confirm CDP disabled on the three PC-facing switch ports and globally on all three routers. They also show LLDP active on R1 and R2, LLDP configuration on R3, and selected router neighbors. Switch-wide settings and complete neighbor discovery remain pending. No live device tests were performed for this writeup, and no Packet Tracer file was supplied.

## Topology and Objectives

![Initial topology](../Photos/Lab-36/01-initial-topology.png)

1. Identify device addresses and interface connections using CDP and supporting commands.
2. Disable CDP on switch ports connected to PCs.
3. Disable CDP globally on all six network devices.
4. Enable LLDP globally and enable transmit/receive on links between network devices. The lab begins with LLDP transmit/receive disabled on all interfaces.

![Labeled topology](../Photos/Lab-36/02-labeled-topology.png)

### Connections visible in the annotated topology

| Link | First endpoint | Second endpoint | Network |
|---|---|---|---|
| R1–R2 | R1 G0/1: 10.0.12.1 | R2 G0/0: 10.0.12.2 | 10.0.12.0/30 |
| R1–R3 | R1 G0/0: 10.0.13.1 | R3 G0/1: 10.0.13.2 | 10.0.13.0/30 |
| R2–R3 | R2 G0/2: 10.0.23.1 | R3 G0/2: 10.0.23.2 | 10.0.23.0/30 |
| R1–SW1 | R1 G0/2: 192.168.1.254 | SW1 G0/1 | 192.168.1.0/24; PC1 .1 |
| R2–SW2 | Router address suffix .254 | Uplink interface not labeled | Subnet not visible; PC2 .1 |
| R3–SW3 | R3 G0/0: address suffix .254 | SW3 G0/1 | Label 192.168.3.0; mask not shown; PC3 .1 |

The annotated diagram is the source for this inventory. Original CDP neighbor/detail output was not supplied, so the discovery process itself is not independently demonstrated. R2's LAN subnet and interface IDs, the third LAN's mask, and complete host addressing still need confirmation.

## Disable Discovery on PC-Facing Ports

The running configurations identify these ports:

| Switch | PC-facing port | Captured settings |
|---|---|---|
| SW1 | FastEthernet0/10 | CDP off; LLDP receive/transmit off |
| SW2 | FastEthernet0/1 | CDP off; LLDP receive/transmit off |
| SW3 | FastEthernet0/24 | CDP off; LLDP receive/transmit off |

The relevant interface configuration is:

```text
no cdp enable
no lldp receive
no lldp transmit
```

![Sw1 pc port cdp disabled](../Photos/Lab-36/03-sw1-pc-port-cdp-disabled.png)

![Sw2 pc port cdp disabled](../Photos/Lab-36/04-sw2-pc-port-cdp-disabled.png)

![Sw3 pc port cdp disabled](../Photos/Lab-36/05-sw3-pc-port-cdp-disabled.png)

These captures show interface-level settings. They do not establish that CDP was disabled globally on the switches.

## Disable CDP Globally

The router captures show the global command and the resulting status:

```text
configure terminal
no cdp run
end
show cdp
```

R1, R2, and R3 each report `% CDP is not enabled`. R2 and R3 also show their earlier CDP advertisement interval of 60 seconds and hold time of 180 seconds.

![R1 cdp disabled](../Photos/Lab-36/06-r1-cdp-disabled.png)

![R2 cdp disabled](../Photos/Lab-36/07-r2-cdp-disabled.png)

![R3 cdp disabled](../Photos/Lab-36/08-r3-cdp-disabled.png)

Global CDP removal on SW1, SW2, and SW3 is still pending evidence.

## Enable LLDP and Inspect Neighbors

Global LLDP activation and interface participation are separate settings:

```text
configure terminal
lldp run
interface <confirmed-network-facing-interface>
 lldp receive
 lldp transmit
end
```

This is a reference sequence, not a claim that every interface was configured. Transmit advertises the local device to its neighbor; receive learns the neighbor's advertisements. Both ends need appropriate transmit/receive settings for discovery in both directions.

R1 and R2 report LLDP **ACTIVE**, advertisements every **30 seconds**, advertised hold time **120 seconds**, and reinitialization delay **2 seconds**.

![R1 lldp active](../Photos/Lab-36/09-r1-lldp-active.png)

![R2 lldp neighbor and status](../Photos/Lab-36/10-r2-lldp-neighbor-and-status.png)

R3 explicitly enables LLDP and configures receive/transmit on G0/1–G0/2. Its G0/0 link to SW3 is not included in the captured range.

```text
lldp run
interface range gigabitEthernet 0/1 - 2
 lldp receive
 lldp transmit
```

![R3 lldp neighbors](../Photos/Lab-36/11-r3-lldp-neighbors.png)

### LLDP neighbors actually captured

| Observing router | Neighbor | Local interface | Neighbor port ID | Hold time |
|---|---|---|---|---|
| R2 | R1 | G0/0 | G0/1 | 120 seconds |
| R3 | R1 | G0/1 | G0/0 | 120 seconds |
| R3 | R2 | G0/2 | G0/2 | 120 seconds |

These are LLDP results, not CDP results. R2 displays one neighbor and R3 displays two at the captured moments. This demonstrates received router advertisements, but does not prove complete discovery in both directions or any router-to-switch LLDP adjacency.

## Verification and Remaining Work

| Requirement | Evidence-based result |
|---|---|
| Label missing addresses and interfaces | Partially documented in the annotated topology; complete inventory and original CDP output pending |
| Disable CDP on PC-facing ports | Confirmed in all three switch port configurations |
| Disable CDP globally on every device | Confirmed on R1–R3; switch-wide verification pending |
| Enable LLDP globally on every device | R1/R2 active status and R3 activation captured; switches pending |
| Enable LLDP Tx/Rx on all interdevice links | R3 G0/1–G0/2 configuration and selected router neighbor entries captured; remaining links pending |
| Complete neighbor verification | Pending, especially router-to-switch links and reverse-direction observations |
| Downloadable lab file | Pending; `.pkt` not supplied |

For the remaining checks, inspect each device's running configuration, `show lldp`, and `show lldp neighbors`. Confirm LLDP participation on every router-to-switch link, including R3 G0/0 and the switch uplinks. SW1 and SW3 uplinks are labeled G0/1; identify SW2's uplink before configuring it. Keep the PC-facing ports excluded.

Some attempted commands in the screenshots return invalid-input errors. In this simulator, `show lldp ?` exposes the supported options; the successful status and neighbor commands provide the usable evidence. A rejected interface-specific command does not establish a limitation of every IOS platform.

## Lessons Learned

- Discovery protocols describe directly connected neighbors; they do not replace a complete address inventory or connectivity test.
- A discovered management address is not necessarily the address of every interface on that device.
- Global protocol activation does not prove interface participation or successful neighbor exchange.
- CDP and LLDP both expose device metadata. Restrict discovery to links where it is needed.
- Interface IDs and neighbor port IDs must be read from the correct columns; the local and remote ports can differ.

## Files

- [All eleven original screenshots](../Photos/Lab-36/)
- Packet Tracer project: pending
