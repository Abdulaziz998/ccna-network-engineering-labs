# Lab 28 — OSPF Troubleshooting: Serial Links, Neighbors, and Routes

## Overview

This Packet Tracer exercise extends and troubleshoots a preconfigured OSPF area 0 network. The work covers a new serial link, a missing LAN route, failed adjacencies to the edge router, external connectivity, and inspection of the link-state database (LSDB).

The final captures show both PCs reaching the simulated external server at `8.8.8.8`, R5 reaching FULL adjacency with R2 and R4, and a default-route LSA originated by R5. Some intermediate configuration changes are absent from the screenshots; the successful outcomes are documented separately from the reference repair commands below.

## Network Topology

![Lab 28 topology and five tasks](../Photos/Lab-28/01-network-topology.png)

R1 reaches R2 over serial. R2, R4, and R5 share an Ethernet segment through SW3. R3 connects to R4 over GigabitEthernet, and R5 connects to ISPR1. All internal router links belong to area 0.

## Objectives

1. Configure the R1–R2 serial connection with a clock rate of 128000 on the DCE end and enable OSPF.
2. Restore propagation of R3's `10.0.2.0/24` LAN.
3. Restore R5's OSPF adjacencies with R2 and R4.
4. Verify PC1 and PC2 can reach the simulated external server.
5. Identify the LSAs present in the final database.

## Devices and Addressing

The topology uses five internal Cisco 2911 routers, an ISP router, three 2960-24TT switches, and two PC-PT endpoints. Switch management addresses are not shown.

| Device | Interface / connection | Address |
| --- | --- | --- |
| R1 | G0/0 — PC1 LAN | 10.0.1.254/24 |
| R1 | S0/0/0 — R2 | 192.168.12.1/30 |
| R2 | S0/0/0 — R1 | 192.168.12.2/30 |
| R2 | G0/0 — SW3 | 192.168.245.1/29 |
| R3 | G0/0 — PC2 LAN | 10.0.2.254/24 |
| R3 | G0/1 — R4 | 192.168.34.1/30 |
| R4 | G0/1 — R3 | 192.168.34.2/30 |
| R4 | G0/0 — SW3 | 192.168.245.2/29 |
| R5 | G0/0 — SW3 | 192.168.245.3/29 |
| R5 | G0/0/0 — ISPR1, as labeled | 203.0.113.1/30 |
| ISPR1 | Link to R5 | 203.0.113.2/30 |
| PC1 | SW1 / LAN | 10.0.1.1/24; intended gateway 10.0.1.254 |
| PC2 | SW2 / LAN | 10.0.2.1/24; intended gateway 10.0.2.254 |

Host addresses follow the topology labels; no host IP configuration capture was supplied. No loopback interfaces are established by this evidence.

## Task 1 — Serial Link and OSPF Participation

R1's interface summary shows `Serial0/0/0` at `192.168.12.1`, up/up. The configuration excerpt includes `clock rate 128000`. The later `clock rate 2000000` belongs to unused, shut-down `Serial0/0/1`; it is not the active link's setting. A controller capture would explicitly identify the DCE cable end.

![R1 serial status and clock configuration](../Photos/Lab-28/02-r1-serial-clock-and-status.png)

R2's OSPF interface summary shows the following:

| Interface | OSPF process / area | Address | Cost | State |
| --- | --- | --- | --- | --- |
| G0/0 | 1 / 0 | 192.168.245.1/29 | 1 | BDR |
| S0/0/0 | 1 / 0 | 192.168.12.2/30 | 64 | POINT |

This confirms OSPF participation on the serial interface. It does not, by itself, establish a FULL serial adjacency; that neighbor table was not captured. The displayed serial network type is point-to-point, so a DR/BDR role should not be assigned to that adjacency.

![R2 OSPF interfaces](../Photos/Lab-28/03-r2-ospf-interface-status.png)

The following is a reference configuration for the new link, not a verbatim record of all commands executed. Apply `clock rate 128000` only at the DCE end identified with `show controllers serial 0/0/0`.

```text
! R1
interface Serial0/0/0
 ip address 192.168.12.1 255.255.255.252
 no shutdown
 ip ospf 1 area 0

! R2
interface Serial0/0/0
 ip address 192.168.12.2 255.255.255.252
 no shutdown
 ip ospf 1 area 0
```

## Task 2 — Restore the Missing LAN Route

The captured verification is on **R4**. Its routing table contains:

```text
O 10.0.2.0/24 [110/2] via 192.168.34.1, GigabitEthernet0/1
O 192.168.12.0/30 [110/65] via 192.168.245.1, GigabitEthernet0/0
```

R4 has learned the PC2 LAN through R3. The original R3 configuration and exact repair command are not captured, so a missing network statement or incorrect wildcard remains a possible diagnosis rather than a demonstrated root cause.

![R4 learns the PC2 LAN](../Photos/Lab-28/04-r4-learned-lan-route.png)

A suitable diagnostic sequence is to check R3's connected route, verify G0/0 participates in area 0, and inspect the R3–R4 adjacency. If the LAN is excluded from OSPF, this reference configuration includes it:

```text
router ospf 1
 network 10.0.2.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/0
```

A passive OSPF LAN interface can still advertise its subnet; it suppresses Hellos and neighbor formation on that interface. This is appropriate for the PC-facing LAN. See [Cisco's OSPF configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr3-fwd/ospf/ospf-configuration-guide/ospf.html).

## Task 3 — Restore Neighbors on the Shared Segment

R5 records LOADING-to-FULL transitions and then shows both neighbors on G0/0:

| Neighbor | Router ID | Interface address | State seen from R5 |
| --- | --- | --- | --- |
| R2 | 192.168.245.1 | 192.168.245.1 | FULL/BDR |
| R4 | 192.168.245.2 | 192.168.245.2 | FULL/DROTHER |

![R5 FULL adjacencies with R2 and R4](../Photos/Lab-28/05-r5-full-neighbors.png)

These results establish restored adjacencies. The screenshots do not identify the original mismatch or show the correction. For this failure, compare VLAN connectivity, addressing/masks, OSPF area, passive-interface settings, Hello/dead timers, authentication, and network type. Inspect MTU if adjacency stalls during database exchange. An area mismatch should not be reported as the confirmed cause without the before-and-after configuration.

## Task 4 — External Connectivity

Both PCs eventually receive four replies from the simulated server at `8.8.8.8`.

| Source | Destination | Captured results |
| --- | --- | --- |
| PC1 | PC2, 10.0.2.1 | 4 sent, 4 received, 0 lost |
| PC1 | 8.8.8.8 | First run: 2/4 replies; repeat: 4/4, 0% loss |
| PC2 | 8.8.8.8 | First run: 3/4 replies; repeat: 4/4, 0% loss |

The initial losses are recorded, but their cause is not established. The repeated tests demonstrate working connectivity at capture time.

![PC1 internal and external ping results](../Photos/Lab-28/06-pc1-ping-verification.png)

![PC2 repeated external ping succeeds](../Photos/Lab-28/07-pc2-ping-verification.png)

R5 is the edge router. The final LSDB confirms it originates the external default, but the upstream route and origination commands are not captured. A standard reference configuration for this topology is:

```text
! R5 — reference only
ip route 0.0.0.0 0.0.0.0 203.0.113.2
router ospf 1
 default-information originate
```

With this plain form of `default-information originate`, R5 needs a default route in its routing table to originate the OSPF default. See [Cisco's default-route injection explanation](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/47868-ospfdb9.html).

R1's route toward the edge would traverse R2 over S0/0/0. No captured evidence supports a default on R1 via ISP address `203.0.113.2` on its unused S0/0/1.

## Task 5 — Examine the LSDB

R5's `show ip ospf database` identifies process 1 and router ID `203.0.113.1`.

![R5 final OSPF database](../Photos/Lab-28/08-r5-link-state-database.png)

| LSA type | Entries shown | Meaning in this capture |
| --- | --- | --- |
| Type 1 — Router | 5 | One entry for each internal router in area 0 |
| Type 2 — Network | 1 | Shared SW3 transit segment; Link ID 192.168.245.3, advertising router 203.0.113.1 |
| Type 5 — AS External | 1 | Default route, Link ID 0.0.0.0, originated by R5 / 203.0.113.1 |

The five router IDs are `192.168.12.1` (R1), `192.168.245.1` (R2), `192.168.34.1` (R3), `192.168.245.2` (R4), and `203.0.113.1` (R5).

Seven entries are visible. R5's Type 2 entry identifies it as the DR on the shared LAN, while its Type 5 entry establishes its ASBR role. The Type 2 Link ID is R5's LAN interface address, which differs from its router ID. No Type 3 or Type 4 entries appear in the captured single-area database. The Type 5 table's `Tag 1` is a route tag, not proof of external metric 1.

## Verification Commands

These commands provide a repeatable follow-up checklist; not every command below appears in the captures.

```text
show ip interface brief
show controllers serial 0/0/0
show ip ospf interface brief
show ip ospf interface
show ip ospf neighbor
show ip protocols
show ip route 10.0.2.0
show ip route 0.0.0.0
show ip ospf database
show ip ospf database external 0.0.0.0
```

## Lessons Learned

- Separate interface status, OSPF participation, neighbor state, route installation, and end-to-end reachability when diagnosing a failure.
- Match command output to the device window: the learned LAN route is shown on R4, and the neighbor table is shown on R5.
- Keep PC-facing LANs passive while enabling neighbor formation on transit links.
- Use actual router IDs from the LSDB instead of assuming loopback addresses.
- A successful final test verifies recovery; identifying the original fault requires the earlier configuration or diagnostic output.

## Lab Status

**Verified:** R1 serial up/up; R2 serial OSPF participation; R4's learned PC2 LAN route; R5's FULL adjacencies; successful repeated external pings from both PCs; five Type 1, one Type 2, and one Type 5 LSA.

**Documentation pending:** exact before-and-after repair configurations, a direct serial-neighbor verification capture, and the saved Packet Tracer `.pkt` file. All eight supplied screenshots are retained unchanged.
