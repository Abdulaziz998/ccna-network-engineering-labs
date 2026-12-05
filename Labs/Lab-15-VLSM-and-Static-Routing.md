# Lab 15 - VLSM and Static Routing

## Overview

This lab brings subnet planning and routing together. The starting address block is `192.168.5.0/24`, with four LAN requirements of 45, 64, 14, and 9 hosts, plus a two-address link between R1 and R2. PCs receive the first usable address in their subnet, and LAN router interfaces receive the last usable address.

This document provides a calculated addressing plan and configuration guide. Device output and connectivity results will be recorded after the configuration is tested in Packet Tracer.

## 1. Calculate the Subnet Sizes

For the conventional IPv4 subnets used here, usable host capacity is:

```text
Usable addresses = 2^(host bits) - 2
Prefix length = 32 - host bits
```

Start with the largest requirement and work downward. A /26 contains 64 total addresses but only 62 usable addresses, so the LAN requiring 64 hosts needs a /25.

| Allocation order | Segment | Required usable addresses | Host bits | Prefix | Usable capacity |
| --- | --- | --- | --- | --- | --- |
| 1 | LAN 2 | 64 | 7 | /25 | 126 |
| 2 | LAN 1 | 45 | 6 | /26 | 62 |
| 3 | LAN 3 | 14 | 4 | /28 | 14 |
| 4 | LAN 4 | 9 | 4 | /28 | 14 |
| 5 | R1–R2 link | 2 | 2 | /30 | 2 |

For this plan, each LAN requirement includes its router interface. If LAN 3 instead needs 14 end devices **plus** a gateway, it needs 15 usable addresses and must be increased to a /27.

## 2. Allocate the Address Block

The allocations below do not overlap and all fit within the original /24.

| Segment | Network | Subnet mask | First usable | Last usable | Broadcast |
| --- | --- | --- | --- | --- | --- |
| LAN 2 | 192.168.5.0/25 | 255.255.255.128 | 192.168.5.1 | 192.168.5.126 | 192.168.5.127 |
| LAN 1 | 192.168.5.128/26 | 255.255.255.192 | 192.168.5.129 | 192.168.5.190 | 192.168.5.191 |
| LAN 3 | 192.168.5.192/28 | 255.255.255.240 | 192.168.5.193 | 192.168.5.206 | 192.168.5.207 |
| LAN 4 | 192.168.5.208/28 | 255.255.255.240 | 192.168.5.209 | 192.168.5.222 | 192.168.5.223 |
| R1–R2 | 192.168.5.224/30 | 255.255.255.252 | 192.168.5.225 | 192.168.5.226 | 192.168.5.227 |

These subnets reserve 228 of the 256 addresses. The remaining range, `192.168.5.228` through `192.168.5.255`, contains 28 addresses and can be represented by `192.168.5.228/30`, `192.168.5.232/29`, and `192.168.5.240/28`.

## 3. Map Addresses to Devices

The configuration example uses R1 for LANs 1 and 2, and R2 for LANs 3 and 4. G0/0 and G0/1 serve the LANs; G0/0/0 is the transit port. Match these interface names to the router model in the Packet Tracer file before entering commands.

```mermaid
flowchart LR
    P1["PC1 — LAN 1 /26"] --- S1[SW1]
    P2["PC2 — LAN 2 /25"] --- S2[SW2]
    S1 --- R1[R1]
    S2 --- R1
    R1 ---|192.168.5.224/30| R2[R2]
    R2 --- S3[SW3]
    R2 --- S4[SW4]
    S3 --- P3["PC3 — LAN 3 /28"]
    S4 --- P4["PC4 — LAN 4 /28"]
```

*Planning diagram for the configuration below; this is not a captured simulation result.*

| Device | Interface or role | Address | Mask / prefix |
| --- | --- | --- | --- |
| R1 | G0/0 — LAN 1 gateway | 192.168.5.190 | /26 |
| R1 | G0/1 — LAN 2 gateway | 192.168.5.126 | /25 |
| R1 | G0/0/0 — toward R2 | 192.168.5.225 | /30 |
| R2 | G0/0 — LAN 3 gateway | 192.168.5.206 | /28 |
| R2 | G0/1 — LAN 4 gateway | 192.168.5.222 | /28 |
| R2 | G0/0/0 — toward R1 | 192.168.5.226 | /30 |

### PC Settings

| PC | IPv4 address | Subnet mask | Default gateway |
| --- | --- | --- | --- |
| PC1 | 192.168.5.129 | 255.255.255.192 | 192.168.5.190 |
| PC2 | 192.168.5.1 | 255.255.255.128 | 192.168.5.126 |
| PC3 | 192.168.5.193 | 255.255.255.240 | 192.168.5.206 |
| PC4 | 192.168.5.209 | 255.255.255.240 | 192.168.5.222 |

Enter these values under each PC's **Desktop → IP Configuration**, then use `ipconfig` to check them. Although every address starts with `192.168.5`, the masks place the PCs in different subnets.

## 4. Configure R1

The following is a prepared configuration, not a transcript of executed commands.

```text
enable
configure terminal
hostname R1
interface gigabitEthernet0/0
 description LAN 1
 ip address 192.168.5.190 255.255.255.192
 no shutdown
 exit
interface gigabitEthernet0/1
 description LAN 2
 ip address 192.168.5.126 255.255.255.128
 no shutdown
 exit
interface gigabitEthernet0/0/0
 description Transit to R2
 ip address 192.168.5.225 255.255.255.252
 no shutdown
 exit
ip route 192.168.5.192 255.255.255.240 192.168.5.226
ip route 192.168.5.208 255.255.255.240 192.168.5.226
end
```

R1 sends traffic for LANs 3 and 4 to R2's transit address, `192.168.5.226`.

## 5. Configure R2

```text
enable
configure terminal
hostname R2
interface gigabitEthernet0/0
 description LAN 3
 ip address 192.168.5.206 255.255.255.240
 no shutdown
 exit
interface gigabitEthernet0/1
 description LAN 4
 ip address 192.168.5.222 255.255.255.240
 no shutdown
 exit
interface gigabitEthernet0/0/0
 description Transit to R1
 ip address 192.168.5.226 255.255.255.252
 no shutdown
 exit
ip route 192.168.5.128 255.255.255.192 192.168.5.225
ip route 192.168.5.0 255.255.255.128 192.168.5.225
end
```

R2 sends traffic for LANs 1 and 2 to `192.168.5.225`. These return routes are necessary for replies from the remote PCs.

## 6. Check Interfaces and Routes

Run on each router:

```text
show ip interface brief
show ip route
show running-config
```

Check that all three configured interfaces are `up/up` and that their addresses match the plan. In the routing table, look for:

- `C` entries for the two attached LANs and the transit network.
- `L` entries for the router's own interface addresses.
- `S` entries for the two LANs attached to the other router.

The static-route masks must match their destination subnets. Using /24 for every route would discard the distinctions made by the VLSM plan.

## 7. Test the Network in Stages

First ping each PC's local gateway. Next test the transit link from R1:

```text
ping 192.168.5.226
```

Then test from PC1 to the other PCs:

```text
ping 192.168.5.1
ping 192.168.5.193
ping 192.168.5.209
```

Finally, test from PC4 back to PC1:

```text
ping 192.168.5.129
```

| Test | Purpose | Recorded result |
| --- | --- | --- |
| Each PC → its gateway | Check local addressing and LAN access | Pending |
| R1 → 192.168.5.226 | Check the router-to-router link | Pending |
| PC1 → PC2 | Check routing between R1's attached LANs | Pending |
| PC1 → PC3 and PC4 | Check forwarding through both routers | Pending |
| PC4 → PC1 | Check a test initiated from the remote side | Pending |

If a test fails, compare the host mask and gateway with the addressing table, inspect the relevant interfaces, and check routes in both directions. Record the actual packet-loss results instead of assuming that an accepted command proves connectivity.

## 8. Save the Verified Configuration

After the checks pass, run this on both routers:

```text
copy running-config startup-config
```

Save the Packet Tracer project as well so the topology and host settings can be reopened.

## Key Concepts

- Required host capacity determines the prefix; total addresses and usable addresses are different quantities.
- Allocating larger blocks first makes the boundaries easier to manage.
- Network and broadcast addresses are excluded from host assignments in these subnets.
- Each host's gateway must be reachable within its own subnet.
- A correct subnet plan still needs working interfaces and routes in both directions.

## Lab Status

**Addressing plan complete and calculations checked. Configuration and connectivity testing pending.**

This entry contains an original planning diagram and configuration examples. Packet Tracer screenshots and the saved `.pkt` file have not yet been added.
