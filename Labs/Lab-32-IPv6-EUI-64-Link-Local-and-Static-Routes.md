# Lab 32 — IPv6 Addressing: EUI-64, Link-Local, and Static Routes

## Overview

This exercise adds IPv6 to two LANs connected through R1 and R2. The LAN interfaces use addresses consistent with modified EUI-64 interface IDs, while the router-to-router link uses only link-local IPv6 addresses. Static routing is the lab's intended method for connecting the two LANs.

The screenshots verify both LAN interfaces, link-local addressing on the transit link, successful local-router pings, and a successful PC1-to-PC2 IPv6 ping. The exact static-route configuration and routing tables were not captured; the route commands below are a corrected reference configuration rather than a transcript of the completed setup.

## Topology and Objectives

![Two IPv6 LANs joined by R1 and R2](../Photos/Lab-32/01-network-topology.png)

| Devices | Role |
| --- | --- |
| R1 and R2 — Cisco 2911 | Route between the LANs using their G0/0 transit connection |
| SW1 and SW2 — Cisco 2960-24TT | Provide Layer 2 connectivity on each LAN |
| PC1 and PC2 | Verify local and remote IPv6 reachability |

The lab starts with interfaces enabled and IPv4 configured. Its IPv6 objectives are to calculate EUI-64 interface IDs, configure LAN addresses and host gateways, enable IPv6 on the transit interfaces without assigning global addresses, and add routes for communication between the PCs. The supplied evidence does not establish the existing IPv4 addressing values.

## Addressing Plan and Captured Results

| Device / interface | Unicast address / prefix | Link-local address | Evidence |
| --- | --- | --- | --- |
| R1 G0/1 — PC1 LAN | 2001:DB8::230:F2FF:FE36:4502/64 | FE80::230:F2FF:FE36:4502 | Addresses and up/up state shown |
| R1 G0/0 — transit | No global address shown | FE80::230:F2FF:FE36:4501 | Final interface output shows up/up |
| R2 G0/1 — PC2 LAN | 2001:DB8:0:1:201:63FF:FE80:B802/64 | FE80::201:63FF:FE80:B802 | Addresses and up/up state shown |
| R2 G0/0 — transit | No global address shown | FE80::201:63FF:FE80:B801 | Final interface output shows up/up |
| PC1 | 2001:DB8::2/64 | Not captured | Host address is the topology's intended setting |
| PC2 | 2001:DB8:0:1::2/64 | Not captured | Address is also the successful remote ping target |

The /64 prefixes come from the topology and configuration plan; the interface-brief output does not display prefix lengths. No PC IP Configuration or `ipconfig` capture was supplied, so exact host settings and gateway entries are not independently verified.

## 1. Calculate and Configure Modified EUI-64 Addresses

For a 48-bit Ethernet MAC address, insert `FF:FE` between its two three-byte halves and invert the U/L bit in the first byte using XOR `0x02`. Regroup the resulting eight bytes into four IPv6 hextets. The `eui-64` keyword asks IOS to generate this interface ID from the interface MAC. See [Cisco's IPv6 addressing guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6_basic/configuration/15-sy/ip6b-15-sy-book/ip6-add-basic-conn.html).

The MAC addresses below are **reconstructed from the captured interface IDs assuming modified EUI-64**. No interface MAC output or original `eui-64` configuration command is visible, so the calculations demonstrate consistency rather than independently proving how the addresses were assigned.

| Step | R1 G0/1 | R2 G0/1 |
| --- | --- | --- |
| Reconstructed MAC | 00:30:F2:36:45:02 | 00:01:63:80:B8:02 |
| Insert FF:FE | 00:30:F2:FF:FE:36:45:02 | 00:01:63:FF:FE:80:B8:02 |
| Invert U/L bit | 02:30:F2:FF:FE:36:45:02 | 02:01:63:FF:FE:80:B8:02 |
| Interface ID | 0230:F2FF:FE36:4502 | 0201:63FF:FE80:B802 |
| Compressed interface ID | 230:F2FF:FE36:4502 | 201:63FF:FE80:B802 |

R2's `0201` hextet corresponds to a first MAC pair of `00:01`, not `00:21`. Those are different values, not alternative zero compression.

Reference configuration on R1:

```ios
configure terminal
ipv6 unicast-routing
interface gigabitEthernet0/1
 ipv6 address 2001:DB8::/64 eui-64
end
```

Reference configuration on R2:

```ios
configure terminal
ipv6 unicast-routing
interface gigabitEthernet0/1
 ipv6 address 2001:DB8:0:1::/64 eui-64
end
```

The global forwarding command is included because the routers must forward IPv6 traffic between interfaces. Its configuration line is not shown in the captures. Entering the complete generated address manually would produce the same address, but would not demonstrate use of the `eui-64` command.

### R1 LAN verification

R1 G0/1 is up/up with its link-local and LAN unicast addresses. At this earlier stage, G0/0 is up/up but still shows IPv6 as unassigned.

![R1 LAN addresses before transit IPv6 enablement](../Photos/Lab-32/02-r1-lan-ipv6-addresses.png)

### R2 LAN verification

R2 G0/1 is also up/up with its expected addresses. Its G0/0 is likewise unassigned in this earlier capture.

![R2 LAN addresses before transit IPv6 enablement](../Photos/Lab-32/03-r2-lan-ipv6-addresses.png)

## 2. Configure Hosts and Test Their Local Routers

Use **Desktop → IP Configuration** on each PC. The following settings match the topology and the routers' captured LAN addresses:

| PC | IPv6 address | Prefix length | IPv6 default gateway |
| --- | --- | --- | --- |
| PC1 | 2001:DB8::2 | 64 | 2001:DB8::230:F2FF:FE36:4502 |
| PC2 | 2001:DB8:0:1::2 | 64 | 2001:DB8:0:1:201:63FF:FE80:B802 |

These are reference host settings. Successful pings to a router on the same LAN do not, by themselves, verify a PC's default gateway.

PC1 first shows failed tests to `2001:DB8::1` and `::2`, each with 100% loss. Neither is the captured R1 LAN address. In particular, `::2` is a complete IPv6 address; it does not mean “append 2 to my LAN prefix.” Pinging R1's actual address then succeeds with four replies and 0% loss.

![PC1 failed address guesses followed by successful local-router ping](../Photos/Lab-32/04-pc1-local-router-ping.png)

PC2 successfully pings R2's LAN address, `2001:DB8:0:1:201:63FF:FE80:B802`, with four replies and 0% loss. This destination belongs to R2, not PC2 itself.

![PC2 successfully pings its local router](../Photos/Lab-32/05-pc2-local-router-ping.png)

## 3. Enable Link-Local IPv6 on the Transit Link

Both router windows show the following command sequence on G0/0:

```ios
configure terminal
interface gigabitEthernet0/0
 ipv6 enable
```

The final interface output now lists `FE80::230:F2FF:FE36:4501` on R1 G0/0 and `FE80::201:63FF:FE80:B801` on R2 G0/0. Both interfaces are up/up, with no global IPv6 address listed. The earlier `unassigned` output precedes this change.

![Both routers after enabling IPv6 on G0/0](../Photos/Lab-32/06-router-transit-link-local-addresses.png)

The transit addresses end in `4501` and `B801`; the LAN addresses end in `4502` and `B802`. Static routes must use the neighboring router's address on the shared transit link.

A link-local next hop can carry forwarded traffic whose source and destination are the PCs' LAN addresses. The link-local address identifies the adjacent router; it is not forwarded across routers as the packet's remote destination. No dynamic routing exchange is required for these static routes.

## 4. Add Static Routes for Both LANs

The corrected reference commands use the local outgoing interface plus the adjacent router's G0/0 link-local address:

**R1 — route to PC2's LAN:**

```ios
configure terminal
ipv6 route 2001:DB8:0:1::/64 gigabitEthernet0/0 FE80::201:63FF:FE80:B801
end
```

**R2 — return route to PC1's LAN:**

```ios
configure terminal
ipv6 route 2001:DB8::/64 gigabitEthernet0/0 FE80::230:F2FF:FE36:4501
end
```

Link-local addresses are scoped to an individual link, so IOS requires the outgoing interface when a static route uses a link-local next hop. See [Cisco's IPv6 routing configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9600/software/release/17-17/configuration_guide/rtng/b_1717_rtng_9600_cg/configuring_ipv6_unicast_routing.html).

To inspect the actual configuration and installed routes:

```ios
show running-config | include ipv6 route
show ipv6 route static
show ipv6 interface brief
```

These outputs were not supplied. The final ping proves working communication at the time of the test, but does not identify the exact route commands used or prove that these particular static entries were installed.

## 5. Verify PC1-to-PC2 Connectivity

PC1 runs:

```text
ping 2001:DB8:0:1::2
```

The final screenshot contains two complete successful runs to PC2, each showing four packets sent, four received, and zero lost. The highlighted run reports a minimum of 0 ms, maximum of 83 ms, and average of 21 ms. Packet Tracer displays `TTL=126` for the replies; for IPv6, the corresponding header field is the Hop Limit.

![Successful PC1-to-PC2 IPv6 pings](../Photos/Lab-32/07-pc1-to-pc2-successful-ping.png)

| Test | Captured result |
| --- | --- |
| PC1 → R1 LAN address | 4/4 replies, 0% loss |
| PC2 → R2 LAN address | 4/4 replies, 0% loss |
| PC1 → PC2 | Two complete runs, each 4/4 replies and 0% loss |
| PC2-initiated ping → PC1 | Not captured |

The PC1-to-PC2 echo exchange verifies a working outbound and reply path. A separate PC2-initiated test would provide additional evidence, but is not necessary to establish the captured exchange's success.

## Lessons Learned

- Modified EUI-64 builds an interface ID; the configured prefix determines the address's network. The U/L-bit transformation does not make an address globally reachable.
- The exact generated router address matters. An assumed `::1` gateway is not a substitute for checking the interface output.
- Link-local-only transit interfaces can support routing between addressed IPv6 LANs.
- A link-local static next hop needs both the correct adjacent-interface address and the local outgoing interface.
- Local-router reachability and remote-host reachability are separate checks. Both are documented here.

## Lab Status

**Verified:** LAN interface addresses and up/up states, G0/0 link-local enablement on both routers, local-router pings, and PC1-to-PC2 IPv6 communication.

**Evidence still to capture:** original interface MACs and EUI-64 configuration lines, host address/gateway settings, global forwarding configuration, and installed static routes. The saved Packet Tracer `.pkt` file has not been supplied.
