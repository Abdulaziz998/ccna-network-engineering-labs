# Lab 11.2 - Troubleshooting Static Routes

## Overview

This exercise started with an existing network where PC1 could not reach PC2. The lab identified one original misconfiguration on each of the three routers. I compared interface addresses and routing-table entries with the topology, worked through the discrepancies, and repeated the connectivity test.

The final capture shows four replies from PC2 with 0% packet loss. The walkthrough also records intermediate configuration states, including an incorrect route still present on R1 after another route was added.

## Network Topology

![Static-routing troubleshooting topology](../Photos/Lab-11.2/01-network-topology.png)

Three Cisco 2911 routers connect two LANs through two transit subnets. Two Cisco 2960 switches connect the PCs to their local routers.

```text
PC1 → SW1 → R1 → R2 → R3 → SW2 → PC2
```

### Intended Addressing

All networks use a /24 mask (`255.255.255.0`).

| Device | Interface | Intended IPv4 address |
| --- | --- | --- |
| PC1 | FastEthernet0 | 192.168.1.1 |
| R1 | G0/1 | 192.168.1.254 |
| R1 | G0/0 | 192.168.12.1 |
| R2 | G0/0 | 192.168.12.2 |
| R2 | G0/1 | 192.168.13.2 |
| R3 | G0/0 | 192.168.13.3 |
| R3 | G0/1 | 192.168.3.254 |
| PC2 | FastEthernet0 | 192.168.3.1 |

The intended gateways are `192.168.1.254` for PC1 and `192.168.3.254` for PC2.

## 1. Confirm the Connectivity Problem

From PC1, I tested the remote host:

```text
ping 192.168.3.1
```

![Initial ping timeouts](../Photos/Lab-11.2/02-initial-ping-failures.png)

The initial attempts show timeouts and 100% packet loss. A failed ping confirms a reachability problem, but does not by itself identify which device or network layer caused it. I next checked the router interfaces and routes.

## 2. Inspect R1's Route Toward PC2

```text
show ip interface brief
show ip route
```

![R1 interfaces and incorrect next hop](../Photos/Lab-11.2/03-r1-incorrect-next-hop.png)

R1's active interfaces had the expected addresses and showed `up/up`. Its static route for `192.168.3.0/24`, however, pointed to `192.168.12.3`. The neighboring R2 interface is `192.168.12.2`.

The fault was the **next-hop address**, rather than the destination network.

### Intermediate Change Shown

The next screenshot shows an interface-based route being added:

```text
ip route 192.168.3.0 255.255.255.0 gigabitEthernet0/0
```

![R1 additional route and remaining incorrect entry](../Photos/Lab-11.2/04-r1-added-route.png)

The resulting table still lists the original next hop `192.168.12.3` alongside the new G0/0 route. Adding a second route did not remove the faulty entry.

For a configuration using the correct next hop, the following is a cleanup example based on the addressing plan, not a command sequence verified in the screenshots:

```text
configure terminal
no ip route 192.168.3.0 255.255.255.0 192.168.12.3
no ip route 192.168.3.0 255.255.255.0 gigabitEthernet0/0
ip route 192.168.3.0 255.255.255.0 192.168.12.2
end
show ip route
```

The final ping demonstrates successful communication for that test, but a later R1 routing-table capture is needed to confirm the incorrect entry was removed.

## 3. Correct R2's Exit Interface

![R2 route pointing back toward R1](../Photos/Lab-11.2/05-r2-incorrect-exit-interface.png)

R2's interfaces used the correct addresses and were operational. Its route for `192.168.3.0/24` incorrectly selected G0/0, which connects back to R1. Traffic for PC2 needs to leave through G0/1 toward R3.

The correction involved retaining the G0/1 route and removing the G0/0 route. The command sequence corresponding to the before-and-after tables is:

```text
configure terminal
ip route 192.168.3.0 255.255.255.0 gigabitEthernet0/1
no ip route 192.168.3.0 255.255.255.0 gigabitEthernet0/0
do show ip route
```

![R2 incorrect route removed](../Photos/Lab-11.2/06-r2-route-correction.png)

The screenshot explicitly shows the removal command. The lower routing table lists only G0/1 for the remote LAN. R2's return route to `192.168.1.0/24` remains via `192.168.12.1`.

## 4. Correct R3's Transit Address

![R3 incorrect transit address](../Photos/Lab-11.2/07-r3-incorrect-ip-address.png)

R3's G0/0 interface was configured as `192.168.23.3`, while the topology requires `192.168.13.3`. Even though the interface showed `up/up`, its IPv4 address placed it in the wrong subnet for the link to R2.

The correction shown is:

```text
interface gigabitEthernet0/0
ip address 192.168.13.3 255.255.255.0
do show ip interface brief
```

![R3 corrected interface address](../Photos/Lab-11.2/08-r3-address-correction.png)

The updated summary confirms G0/0 as `192.168.13.3` with an `up/up` state. G0/1 remains `192.168.3.254` for PC2's LAN.

The capture also shows this return route being added:

```text
ip route 192.168.1.0 255.255.255.0 gigabitEthernet0/0
```

This provides an interface-based path toward PC1's LAN. The earlier failed CLI attempts also reinforce the need to enter route commands in global configuration mode and use an unambiguous command name.

## 5. Repeat the End-to-End Test

After the changes, I repeated the ping from PC1:

```text
ping 192.168.3.1
```

![Final ping with four replies and zero loss](../Photos/Lab-11.2/09-final-successful-ping.png)

The capture includes earlier tests with 50% and 25% loss, followed by a final test with these results:

| Result | Final test |
| --- | --- |
| Destination | 192.168.3.1 (PC2) |
| Packets sent | 4 |
| Replies received | 4 |
| Packets lost | 0 |
| Packet loss | 0% |

The final test verifies that PC1's requests reached PC2 and that replies returned. It does not establish the cause of every earlier timeout or prove that all incorrect configuration entries were removed. A separate ping initiated from PC2 is not shown.

## Findings at a Glance

| Router | Fault identified | Evidence of change |
| --- | --- | --- |
| R1 | Wrong next hop: 192.168.12.3 instead of 192.168.12.2 | G0/0 route added; original incorrect entry remains in the shown table |
| R2 | Route to PC2's LAN used G0/0 toward R1 | Incorrect route removed; G0/1 route remains |
| R3 | G0/0 used 192.168.23.3 instead of 192.168.13.3 | Correct address verified in interface summary |

## Commands Practiced

| Command | Purpose |
| --- | --- |
| `show ip interface brief` | Compare addresses and interface states with the topology |
| `show ip route` | Inspect destination networks, next hops, and exit interfaces |
| `configure terminal` | Enter global configuration mode |
| `interface` | Select the interface requiring a change |
| `ip address` | Correct interface addressing |
| `ip route` | Add a static route |
| `no ip route` | Remove an incorrect route |
| `ping` | Verify reachability before and after changes |

## What I Learned

Working through this network helped me separate link state from correct addressing and routing. An interface can be operational while its IP address is wrong, and a route can appear in the table while pointing in the wrong direction.

I also learned to check the table after making a change. Adding a valid route does not automatically replace an existing incorrect route. Comparing the full before-and-after output is part of verifying a repair.

My troubleshooting sequence was to reproduce the failure, compare interfaces with the diagram, inspect routes in both directions, correct the identified discrepancies, and repeat the original test.

## Lab Status

**Connectivity restored in the final documented test:** PC1 received four replies from PC2 with 0% loss.

**Verification follow-up:** capture R1's routing table after removing the incorrect next-hop entry to confirm configuration cleanup.

All nine screenshots are included. The Packet Tracer `.pkt` file is pending.

**Skills practiced:** static-route troubleshooting, interface verification, routing-table analysis, Cisco IOS navigation, and ICMP testing.

**Next:** continue with Lab 12.
