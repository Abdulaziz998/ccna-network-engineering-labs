# Lab 31 — IPv6 Dual-Stack Configuration on a Multi-LAN Router

## Overview

This Packet Tracer exercise adds IPv6 to three existing IPv4 LANs connected to R1. Each router interface and PC has an address for each protocol. The goal is to route between the LANs over both IPv4 and IPv6 without replacing the existing IPv4 addressing.

The screenshots verify R1's interface addresses and all three PCs' addresses. PC2 and PC3 also show both default gateways. PC1 still shows unset gateways, and the supplied captures do not include global IPv6 forwarding configuration or ping results. Those checks remain pending.

## Topology and Objectives

![Three LANs connected to R1](../Photos/Lab-31/01-network-topology.png)

| Device | Role |
| --- | --- |
| R1 — Cisco 2911 | Gateway for all three LANs |
| SW1, SW2, SW3 — Cisco 2960-24TT | Layer 2 connectivity within each LAN |
| PC1, PC2, PC3 | Hosts used for addressing and connectivity checks |

The objectives are to enable IPv6 forwarding, address R1's LAN interfaces, inspect IPv6 addresses, configure host addresses and gateways, and test communication between PCs over both protocols. All three LANs connect directly to R1; this topology does not require a dynamic routing protocol.

## Addressing Plan

| Device / interface | IPv4 address | IPv6 address |
| --- | --- | --- |
| R1 G0/0 | 192.168.1.1/24 | 2001:DB8:0:1::1/64 |
| R1 G0/1 | 192.168.2.1/24 | 2001:DB8:0:2::1/64 |
| R1 G0/2 | 192.168.3.1/24 | 2001:DB8:0:3::1/64 |
| PC1 | 192.168.1.2/24 | 2001:DB8:0:1::2/64 |
| PC2 | 192.168.2.2/24 | 2001:DB8:0:2::2/64 |
| PC3 | 192.168.3.2/24 | 2001:DB8:0:3::2/64 |

The router configuration explicitly shows the /64 prefixes. The PC `ipconfig` captures show their IPv6 addresses, but not their configured IPv6 prefix lengths; /64 is the required host setting from the topology.

## 1. Enable IPv6 Routing

The required global command is:

```ios
configure terminal
ipv6 unicast-routing
```

This enables IPv6 packet forwarding between interfaces. Interface-level `ipv6 enable` is a different setting: it enables IPv6 processing on that interface, not routing between LANs. Assigning an IPv6 address also enables interface IPv6 processing and automatic link-local addressing. See [Cisco's IPv6 unicast routing guide](https://www.cisco.com/en/US/docs/ios-xml/ios/ipv6_basic/configuration/15-2s/ip6-uni-routing.html).

The screenshots show interface sections of R1's configuration, not the global section. They therefore do not establish whether `ipv6 unicast-routing` is present or absent. Confirm it with:

```ios
show running-config | include ipv6 unicast-routing
```

## 2. Configure R1's LAN Addresses

The following reference commands match the IPv6 addressing plan. They are a configuration guide, not a transcript of captured command execution:

```ios
configure terminal
interface gigabitEthernet0/0
 ipv6 address 2001:DB8:0:1::1/64
 no shutdown
exit
interface gigabitEthernet0/1
 ipv6 address 2001:DB8:0:2::1/64
 no shutdown
exit
interface gigabitEthernet0/2
 ipv6 address 2001:DB8:0:3::1/64
 no shutdown
end
```

R1's running configuration shows the expected IPv4 and IPv6 addresses on all three interfaces. G0/0 additionally has an explicit `ipv6 enable` line. That line is not required on every interface once an IPv6 address has been assigned.

![R1 interface configuration with explicit IPv6 enable on G0/0](../Photos/Lab-31/02-r1-ipv6-interface-configuration.png)

The second capture retains the full three-interface view, including the existing IPv4 addresses:

![R1 IPv4 and IPv6 addresses across all three LAN interfaces](../Photos/Lab-31/03-r1-dual-stack-configuration.png)

## 3. Confirm Interface Addresses and Routes

Use these commands to inspect operational state, link-local addresses, and routes:

```ios
show ipv6 interface brief
show ipv6 interface gigabitEthernet0/0
show ipv6 route
show ip route
```

Each IPv6-enabled LAN interface should have its configured unicast address and a link-local address. The exact router link-local values are not visible in the supplied screenshots and should be read from the interface output rather than inferred from the PCs.

With the interfaces operational, expect connected IPv6 routes for the three /64 LAN prefixes and local /128 routes for R1's own addresses. No routing-table or IPv6 interface-status output was supplied, so these are expected checks rather than verified results.

## 4. Configure PC Addresses and Gateways

In each PC's **Desktop → IP Configuration**, use the addresses above, an IPv4 mask of `255.255.255.0`, an IPv6 prefix length of `64`, and the following gateways. The `ipconfig` command displays settings; it does not configure them.

| PC | Required IPv4 gateway | Required IPv6 gateway | Screenshot finding |
| --- | --- | --- | --- |
| PC1 | 192.168.1.1 | 2001:DB8:0:1::1 | Both unset: `0.0.0.0` and `::` |
| PC2 | 192.168.2.1 | 2001:DB8:0:2::1 | Both displayed correctly |
| PC3 | 192.168.3.1 | 2001:DB8:0:3::1 | Both displayed correctly |

### PC1: addresses present, gateways missing

PC1 shows the expected host addresses, but neither gateway is configured in this capture. Set both gateways before attempting inter-LAN connectivity tests.

![PC1 addresses with both default gateways unset](../Photos/Lab-31/04-pc1-addresses-and-missing-gateways.png)

### PC2: both gateways verified

PC2 shows `2001:DB8:0:2::2` and `192.168.2.2`, with the matching IPv6 and IPv4 gateways on consecutive lines.

![PC2 addresses and both default gateways](../Photos/Lab-31/05-pc2-dual-stack-gateways.png)

### PC3: both gateways verified

PC3 shows `2001:DB8:0:3::2` and `192.168.3.2`, with the matching IPv6 and IPv4 gateways.

![PC3 addresses and both default gateways](../Photos/Lab-31/06-pc3-dual-stack-gateways.png)

All three PC captures also show link-local IPv6 addresses. These addresses are scoped to the local link; they do not replace the configured unicast addresses for communication between these LANs.

## 5. Test Inter-LAN Connectivity

After correcting PC1's gateways and confirming IPv6 forwarding and interface state on R1, run the following tests. **No ping results were supplied, so success is not yet verified.**

| Source | IPv4 test | IPv6 test |
| --- | --- | --- |
| PC1 → PC2 | `ping 192.168.2.2` | `ping 2001:DB8:0:2::2` |
| PC1 → PC3 | `ping 192.168.3.2` | `ping 2001:DB8:0:3::2` |
| PC2 → PC3 | `ping 192.168.3.2` | `ping 2001:DB8:0:3::2` |

Record replies and packet loss for each test. If a test fails, check the source and destination addresses, prefix lengths, both hosts' gateways, R1's interface state, and the routing table for the affected protocol. IPv4 ping uses ICMP; IPv6 ping uses ICMPv6. A successful IPv4 test alone does not prove IPv6 connectivity.

## Lessons Learned

- Dual-stack runs IPv4 and IPv6 independently on the same interfaces. Each protocol needs appropriate addressing and forwarding settings.
- Interface IPv6 enablement and global IPv6 forwarding are separate configuration tasks.
- Choosing the `::1` host suffix for each router interface is an addressing convention in this lab, not a reserved gateway requirement. The standalone address `::1` is IPv6 loopback.
- Link-local addresses can be generated automatically or configured manually; their scope is limited to the local link.
- An address in a configuration screenshot is not proof of working inter-LAN communication. Gateway, forwarding, and ping evidence must be checked separately.

## Lab Status

**Documented:** six original screenshots, R1's dual-stack interface configuration, all PC addresses, and PC2/PC3's gateways.

**Pending:** correct and recapture PC1's gateways; verify global IPv6 forwarding, host /64 settings, router link-local addresses and routes; capture IPv4/IPv6 inter-LAN ping results. The saved Packet Tracer `.pkt` file has not been supplied.
