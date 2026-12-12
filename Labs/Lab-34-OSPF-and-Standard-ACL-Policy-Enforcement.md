# Lab 34 — OSPF Routing and Standard ACL Policy Enforcement

## Overview

This IPv4 lab uses OSPF to connect two PC LANs and two server LANs, then applies standard access control lists to restrict traffic between them. R1 uses numbered ACLs for PC-LAN isolation; R2 needs named ACLs for the server policies.

The screenshots confirm an OSPF FULL adjacency over the serial link and the contents of R1's two numbered ACLs. They do not show R2's named ACLs, learned LAN routes, or host traffic tests. Those parts remain pending verification.

## Topology and Addressing

![Two routers connecting four LANs with OSPF and access policies](../Photos/Lab-34/01-network-topology.png)

The topology contains two Cisco 2911 routers, four Cisco 2960-24TT switches, four PCs, and two servers. The following addresses come from the diagram; endpoint configuration screens were not supplied.

| Device / interface | IPv4 address | Purpose |
| --- | --- | --- |
| R1 G0/0 | 172.16.1.254/24 | PC1/PC2 gateway |
| R1 G0/1 | 172.16.2.254/24 | PC3/PC4 gateway |
| R1 S0/0/0 | 203.0.113.1/30 | Transit to R2 |
| R2 S0/0/0 | 203.0.113.2/30 | Transit to R1 |
| R2 G0/0 | 192.168.1.254/24 | SRV1 gateway |
| R2 G0/1 | 192.168.2.254/24 | SRV2 gateway |
| PC1 / PC2 | 172.16.1.1 / 172.16.1.2 | First PC LAN, /24 |
| PC3 / PC4 | 172.16.2.1 / 172.16.2.2 | Second PC LAN, /24 |
| SRV1 | 192.168.1.100/24 | First server LAN |
| SRV2 | 192.168.2.100/24 | Second server LAN |

The transit subnet is **203.0.113.0/30**, as shown in both the topology and OSPF output.

## Required Policies

| Destination network | Required source policy | Intended enforcement point |
| --- | --- | --- |
| 192.168.1.0/24 | Permit only PC1 and PC3 | R2 G0/0 outbound, named ACL |
| 192.168.2.0/24 | Deny 172.16.2.0/24; permit other sources | R2 G0/1 outbound, named ACL |
| 172.16.1.0/24 | Deny 172.16.2.0/24; permit other sources | R1 G0/0 outbound, numbered ACL 1 |
| 172.16.2.0/24 | Deny 172.16.1.0/24; permit other sources | R1 G0/1 outbound, numbered ACL 2 |

Standard ACLs match source IPv4 addresses. Applying them outbound on the destination LAN interface limits each rule to traffic routed toward that LAN. Inbound and outbound are relative to the router: packets heading from the router to a LAN leave that interface. See [Cisco's ACL configuration guide](https://www.cisco.com/en/US/docs/ios-xml/ios/sec_data_acl/configuration/15-2mt/sec-create-ip-apply.html).

## 1. OSPF Adjacency: Verified

R1 shows OSPF process 1, router ID `1.1.1.1`, area 0, and passive G0/0 and G0/1 interfaces. Its log reports neighbor `2.2.2.2` on Serial0/0/0 transitioning from LOADING to FULL.

![R1 OSPF settings and FULL adjacency message](../Photos/Lab-34/02-r1-ospf-protocols-and-adjacency.png)

R2 shows router ID `2.2.2.2` and a `FULL/-` neighbor entry for R1 at `203.0.113.1` on Serial0/0/0. Its G0/0 and G0/1 interfaces are also passive.

![R2 confirms R1 as a FULL OSPF neighbor](../Photos/Lab-34/03-r2-ospf-full-neighbor.png)

Both protocol summaries list only `203.0.113.0 0.0.0.3 area 0` under Routing for Networks. The captures do not demonstrate advertisements for the four LANs. Marking an interface passive does not, by itself, enable OSPF on that interface. Check for interface-level OSPF configuration and verify the learned routes before claiming full connectivity.

### Reference OSPF Configuration

These are complete reference OSPF stanzas for the topology, not transcripts of all settings shown in the captures. The LAN network statements supply the missing verification target; passive interfaces suppress neighbor formation on the host-facing LANs while allowing their OSPF-enabled prefixes to be advertised.

**R1:**

```ios
router ospf 1
 router-id 1.1.1.1
 network 172.16.1.0 0.0.0.255 area 0
 network 172.16.2.0 0.0.0.255 area 0
 network 203.0.113.0 0.0.0.3 area 0
 passive-interface GigabitEthernet0/0
 passive-interface GigabitEthernet0/1
```

**R2:**

```ios
router ospf 1
 router-id 2.2.2.2
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
 network 203.0.113.0 0.0.0.3 area 0
 passive-interface GigabitEthernet0/0
 passive-interface GigabitEthernet0/1
```

Verify `show ip ospf neighbor`, `show ip ospf interface brief`, and `show ip route ospf`. R1 should learn both server LANs, and R2 should learn both PC LANs. Establish working PC-to-server communication before testing ACL denies.

## 2. R1 Numbered Standard ACLs

The final screenshot confirms these ACL contents:

```ios
access-list 1 deny 172.16.2.0 0.0.0.255
access-list 1 permit any
access-list 2 deny 172.16.1.0 0.0.0.255
access-list 2 permit any
```

![R1 numbered ACL entries and outbound application commands](../Photos/Lab-34/04-r1-numbered-standard-acls.png)

The history shows `ip access-group 1 out`, but its interface-selection command is outside the visible portion. Later, `interface g0/1` is visible, while the application line below it is partly covered by the annotation. The ACL listing proves the rules exist; it does not fully verify both interface bindings.

The intended bindings are:

```ios
interface GigabitEthernet0/0
 ip access-group 1 out
interface GigabitEthernet0/1
 ip access-group 2 out
```

For example, a packet from PC3 to PC1 leaves R1 G0/0 and matches ACL 1's deny. A packet from PC1 to PC3 leaves G0/1 and matches ACL 2's deny. Traffic returning from either server LAN has a different source and matches `permit any`.

Confirm the applied direction using `show ip interface GigabitEthernet0/0` and `show ip interface GigabitEthernet0/1`. No ACL match counts or host tests are visible in the supplied evidence.

## 3. R2 Named Standard ACLs: Reference Configuration

No R2 ACL screenshot was supplied. The following names and commands are a proposed implementation of the two server policies, not captured configuration.

```ios
ip access-list standard SRV1-ALLOWED-SOURCES
 permit host 172.16.1.1
 permit host 172.16.2.1
 deny any
exit
ip access-list standard SRV2-BLOCK-LAN2
 deny 172.16.2.0 0.0.0.255
 permit any
exit
interface GigabitEthernet0/0
 ip access-group SRV1-ALLOWED-SOURCES out
exit
interface GigabitEthernet0/1
 ip access-group SRV2-BLOCK-LAN2 out
```

The SRV1 ACL intentionally permits only PC1 and PC3; adding `permit any` would defeat that policy. The SRV2 ACL permits other sources after denying the second PC LAN. All ACLs have an implicit deny at the end; the explicit `deny any` in the SRV1 example makes the allowlist's final action visible.

Placing the SRV1 allowlist on R1's serial output instead would also block PC2 from reaching SRV2, although that access should remain permitted. Filtering on R2's separate server-facing interfaces avoids that unintended restriction. These standard ACLs filter all matching routed IPv4 packets, not only ping or a particular application, and they do not track connection state.

## 4. Policy Verification Plan

The following are **expected results after routing and all four ACL bindings are correct**. No test outcomes are supplied.

| Source | SRV1 — 192.168.1.100 | SRV2 — 192.168.2.100 |
| --- | --- | --- |
| PC1 — 172.16.1.1 | Permit | Permit |
| PC2 — 172.16.1.2 | Deny | Permit |
| PC3 — 172.16.2.1 | Permit | Deny |
| PC4 — 172.16.2.2 | Deny | Deny |

Also test PC1 → PC3 and PC3 → PC1: both should be denied. Same-LAN tests such as PC1 → PC2 do not traverse R1 and should remain unaffected by these routed-interface ACLs.

1. Verify endpoint addresses and default gateways, OSPF adjacency, and learned LAN routes.
2. Verify each ACL's contents with `show ip access-lists` and its interface/direction with `show ip interface`.
3. Run the permit and deny tests, checking ACL counters before and after where supported.
4. Confirm OSPF remains FULL after applying the ACLs. The screenshots establish adjacency during setup, not after a fully verified final policy configuration.

A failed ping alone does not prove an ACL worked: missing routes, incorrect gateways, and unreachable hosts can cause the same symptom. Pair deny tests with successful permitted tests and matching ACL counters. Ping validates ICMP behavior, not application-service availability.

## Lessons Learned

- OSPF FULL adjacency proves neighbor synchronization, not that every required LAN is advertised or reachable.
- Standard ACL placement supplies the destination context that the source-only rule lacks.
- Outbound on a LAN interface means traffic leaving the router toward that LAN.
- An allowlist needs a final deny; a rule that blocks one source subnet while allowing others needs a later permit.
- ACL contents, interface bindings, and traffic outcomes are separate pieces of evidence.

## Lab Status

**Verified:** OSPF process/router IDs, passive LAN settings, the serial FULL adjacency, and R1 ACL 1/2 contents.

**Pending:** LAN advertisements and baseline connectivity, complete R1 ACL binding checks, R2 named ACL configuration, and permitted/denied traffic tests. All four original screenshots are included. The saved Packet Tracer `.pkt` file has not been supplied.
