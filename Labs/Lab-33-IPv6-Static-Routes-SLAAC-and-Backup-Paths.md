# Lab 33 — IPv6 Static Routes, SLAAC, and Backup Paths

## Overview

This Packet Tracer lab connects two IPv6 LANs through three routers. R1 and R3 have a direct Ethernet connection, while two serial links through R2 provide an alternate path. The objectives are to enable IPv6 forwarding, use SLAAC on the PCs, and make the serial path a backup using floating static routes.

The supplied screenshots show router configuration, static PC addresses, and installed static-route entries. They also reveal unfinished requirements: both PCs are set to **Static**, all displayed routes have administrative distance **1**, and no end-to-end ping or controlled failover result is captured. This writeup records those findings and provides a reference correction plan without treating it as completed configuration.

## Network Topology

![Three routers with direct and serial paths between the LANs](../Photos/Lab-33/01-network-topology.png)

| Devices | Role |
| --- | --- |
| R1 and R3 — Cisco 2911 | LAN gateways and endpoints of the preferred Ethernet path |
| R2 — Cisco 2911 | Intermediate router on the intended serial backup path |
| SW1 and SW2 — Cisco 2960-24TT | LAN switching |
| PC1 and PC2 | Host addressing and connectivity tests |

| Segment | Interfaces | Addressing |
| --- | --- | --- |
| PC1 LAN | R1 G0/0 | 2001:DB8:0:1::1/64 |
| Direct R1–R3 link | R1 G0/1 ↔ R3 G0/1 | 2001:DB8:0:13::1/64 ↔ 2001:DB8:0:13::2/64 |
| PC2 LAN | R3 G0/0 | 2001:DB8:0:3::1/64 |
| R1–R2 serial link | R1 S0/0/0 ↔ R2 S0/0/0 | Link-local only, per lab topology |
| R2–R3 serial link | R2 S0/0/1 ↔ R3 S0/0/0 | Link-local only, per lab topology |

The serial cable color alone is not an interface-state test. Use interface output to verify operational status. The screenshots do not provide every router link-local address or identify both ends' DCE/DTE roles.

## 1. IPv6 Forwarding and Router Configuration

The required global command on **each router** is:

```ios
configure terminal
ipv6 unicast-routing
end
```

The global configuration section containing this command is not shown. Confirm it on R1, R2, and R3 rather than inferring it from interface addressing:

```ios
show running-config | include ipv6 unicast-routing
show ipv6 interface brief
```

### R1

R1's configuration shows the LAN and direct-link addresses. G0/1 also has `ipv6 address autoconfig`; S0/0/0 has both `ipv6 address autoconfig` and `ipv6 enable`.

![R1 LAN, direct-link, and serial configuration](../Photos/Lab-33/02-r1-interface-configuration.png)

### R2

Both serial interfaces have `ipv6 enable`, `ipv6 address autoconfig`, and `clock rate 64000`. The configuration also shows routes to the two LANs through the respective serial interfaces.

![R2 serial interface configuration and LAN routes](../Photos/Lab-33/03-r2-serial-configuration-and-routes.png)

### R3

R3 G0/0 is configured as `2001:DB8:0:3::1/64`, and G0/1 as `2001:DB8:0:13::2/64`. G0/1 additionally has `ipv6 address autoconfig`. S0/0/0 has `ipv6 enable`.

![R3 LAN, direct-link, and serial configuration](../Photos/Lab-33/04-r3-interface-configuration.png)

`ipv6 enable` enables IPv6 processing and automatic link-local addressing. `ipv6 address autoconfig` requests address autoconfiguration from Router Advertisements; it does not independently create a global prefix or prove that a global address was learned. Its presence on router interfaces also does not demonstrate SLAAC on the PCs.

## 2. Host Addressing: Static Settings Captured

| PC | Captured IPv6 address | Prefix | Captured link-local address | Selected mode |
| --- | --- | --- | --- | --- |
| PC1 | 2001:DB8:0:1::2 | /64 | FE80::20A:41FF:FE4D:1BBC | Static |
| PC2 | 2001:DB8:0:3::2 | /64 | FE80::240:BFF:FE69:9B18 | Static |

The **Static** radio button is selected in both captures. These addresses are verified manual settings, not verified SLAAC results. Neither view displays the default gateway.

![PC1 with Static selected and address 2001:DB8:0:1::2](../Photos/Lab-33/05-pc1-static-ipv6-address.png)

![PC2 with Static selected and address 2001:DB8:0:3::2](../Photos/Lab-33/06-pc2-static-ipv6-address.png)

To complete the SLAAC objective, select **Automatic** under each PC's IPv6 configuration after confirming Router Advertisements on R1/R3's LAN interfaces. Then capture the resulting address, /64 prefix, and learned default gateway. SLAAC uses advertised prefix information; default-router discovery normally identifies the advertising router by its link-local address. Do not assume the new addresses will still end in `::2`.

The visible MACs are `000A.414D.1BBC` and `0040.0B69.9B18`. If Packet Tracer uses modified EUI-64 for the SLAAC interface IDs, the predicted global addresses are `2001:DB8:0:1:20A:41FF:FE4D:1BBC` and `2001:DB8:0:3:240:BFF:FE69:9B18`. These are calculated expectations, not captured assignments.

## 3. Inspect the Captured Static Routes

The displayed command output is the **IPv6 Static routes Table**, corresponding to `show ipv6 static`. Its legend defines `*` as installed in the routing information base. It is distinct from `show ipv6 route static`, which displays installed static routes in the IPv6 routing table.

### R1: different prefix lengths, both distance 1

| Destination | Path | Distance |
| --- | --- | --- |
| 2001:DB8:0:3::/64 | Serial0/0/0 | 1 |
| 2001:DB8:0:3::2/128 | 2001:DB8:0:13::2, GigabitEthernet0/1 | 1 |

![R1 serial subnet route and direct host route](../Photos/Lab-33/07-r1-static-route-table.png)

Both entries are starred. Traffic to PC2's captured `::2` address matches the /128 direct route because it is more specific than the /64 serial route. Other addresses in that remote /64 match the serial route. This does not implement a preferred direct route and floating backup for the entire LAN. A new SLAAC address would not match the existing /128 host route.

### R2: routes to both LANs

| Destination | Outgoing interface | Distance |
| --- | --- | --- |
| 2001:DB8:0:1::/64 | Serial0/0/0 | 1 |
| 2001:DB8:0:3::/64 | Serial0/0/1 | 1 |

![R2 installed routes toward both LANs](../Photos/Lab-33/08-r2-static-route-table.png)

These entries match R2's role as the intermediate router. R2's own routes can remain distance 1; preference between the direct and serial paths must be established on R1 and R3.

### R3: same-prefix routes at equal distance

| Destination | Path | Distance |
| --- | --- | --- |
| 2001:DB8:0:1::/64 | 2001:DB8:0:13::1, GigabitEthernet0/1 | 1 |
| 2001:DB8:0:1::2/128 | 2001:DB8:0:13::1, GigabitEthernet0/1 | 1 |
| 2001:DB8:0:1::/64 | FE80::20B:BEFF:FED7:4901, Serial0/0/0 | 1 |

![R3 direct and serial routes, all at distance 1](../Photos/Lab-33/09-r3-static-route-table.png)

The final output stars all three entries. The two /64 routes have equal distance, so the serial route is not a less-preferred floating backup. Both paths are installed for that prefix; the more-specific /128 still selects the direct path for PC1's captured address. The visible serial next hop is `FE80::20B:BEFF:FED7:4901` — note **FED7**, not FE7D.

The serial down/up messages show a link-state change, but no accompanying ping or path trace proves failover. Also, the capture corrects `do show` at an `R3#` prompt to a plain `show` command: `do` is used to run EXEC commands from configuration mode.

## 4. Reference Correction: Preferred Direct Path and Floating Backup

Use the **same /64 destination** for each primary/backup pair. A primary static route defaults to distance 1; distance 100 is one suitable backup value here. It is not a mandatory minimum for backups. A floating route needs a higher distance than the route it backs up. See [Cisco's IPv6 static routing guide](https://www.cisco.com/en/US/docs/ios-xml/ios/ipv6/configuration/15-0sy/ip6-stat-routes.html).

The following is the intended final route set, **not a record of changes applied to Packet Tracer**. First inspect the running configuration and remove or replace the old distance-1 serial entries and the two /128 host routes using their exact `no ipv6 route ...` forms. Merely adding higher-distance entries would leave conflicting old routes in place.

**R1:**

```ios
ipv6 route 2001:DB8:0:3::/64 GigabitEthernet0/1 2001:DB8:0:13::2
ipv6 route 2001:DB8:0:3::/64 Serial0/0/0 100
```

**R2:**

```ios
ipv6 route 2001:DB8:0:1::/64 Serial0/0/0
ipv6 route 2001:DB8:0:3::/64 Serial0/0/1
```

**R3:**

```ios
ipv6 route 2001:DB8:0:1::/64 GigabitEthernet0/1 2001:DB8:0:13::1
ipv6 route 2001:DB8:0:1::/64 Serial0/0/0 FE80::20B:BEFF:FED7:4901 100
```

An interface-only static route is appropriate for these point-to-point serial links. When specifying a link-local next hop, include the outgoing interface to identify its link. The R3 example uses the serial next hop actually visible in its table; R1's adjacent link-local address is not supplied, so its example uses the serial interface alone.

With the primary route usable, expect only the distance-1 route for the remote /64 in the installed routing table. The distance-100 route remains configured and should become active when the primary is withdrawn. Static routing does not guarantee detection of every remote failure while the local link remains up.

## 5. Verification Still Required

1. Confirm `ipv6 unicast-routing` and operational interfaces on all routers.
2. Set both PCs to Automatic and record their actual addresses and default gateways.
3. Inspect `show running-config`, `show ipv6 static`, and `show ipv6 route static`; confirm matching /64 prefixes, distances 1/100, and removal of the old host routes.
4. Ping each PC's newly recorded IPv6 address from the other PC and trace the path. Verify the direct R1–R3 path is used.
5. In the lab, disable R1's direct-link G0/1, inspect route replacement, and repeat the pings and path checks through R2.
6. Restore G0/1 with `no shutdown` and confirm the direct routes return. Save the corrected configuration after verification.

No ping results, SLAAC-generated host settings, or complete failover/recovery checks appear in the supplied screenshots. They remain pending.

## Lessons Learned

- The configuration mode selected on a PC matters: a valid IPv6 address alone does not prove SLAAC.
- Longest-prefix matching selects a /128 over a /64. Administrative distance compares route sources for the same prefix; it does not override prefix specificity.
- Equal-distance serial and Ethernet routes are not a primary/backup design.
- Routes for the whole LAN continue to cover hosts whose addresses change after SLAAC; fixed /128 routes do not.
- A configured or installed route is evidence of routing state, not a substitute for host connectivity and failover tests.

## Lab Status

**Documented:** all nine original screenshots, router interface configuration, static PC addresses, R2's LAN routes, and the route-selection issues on R1/R3.

**Pending:** verified global IPv6 forwarding, actual SLAAC host configuration, corrected floating routes, and end-to-end ping plus failover/recovery results. The saved Packet Tracer `.pkt` file has not been supplied.
