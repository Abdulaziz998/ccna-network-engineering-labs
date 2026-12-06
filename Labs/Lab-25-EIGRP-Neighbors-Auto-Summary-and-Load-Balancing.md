# Lab 25 — EIGRP Neighbors, Auto-Summary, and Load-Balancing Preparation

## Overview

This lab builds a four-router EIGRP topology with two paths from R1 to the LAN behind R4. The screenshots document interface addressing, two loopbacks, EIGRP adjacency messages, and differences in auto-summary settings. Unequal-cost load balancing is an objective, but the supplied protocol outputs still show variance 1 and do not include routing or topology tables demonstrating multiple installed paths.

The diagram labels the domain **AS 100**, while the actual CLI consistently shows **EIGRP AS 1**. This writeup uses AS 1 when describing the observed configuration. Multiple routers in one EIGRP domain do not constitute a multi-autonomous-system deployment; no second AS or inter-AS redistribution is demonstrated.

## Network Topology

![Four-router topology](../Photos/Lab-25/01-network-topology.png)

R1 connects to R2 and R3, which each connect to R4. R4 connects through SW1 to PC1. The routers are labeled `Router-PT-Empty` in Packet Tracer; SW1 is a 2960-24TT, and PC1 is a PC-PT.

## Objectives

- Assign router interface addresses and enable the links.
- Create /32 loopbacks and include them in EIGRP.
- Establish neighbors within a consistent EIGRP AS.
- Disable automatic summarization and configure appropriate passive interfaces.
- Advertise 192.168.4.0/24 and verify its routes from R1.
- Evaluate feasible alternate paths before configuring unequal-cost load balancing.

## Addressing Plan

| Device | Interface | Address | Evidence |
| --- | --- | --- | --- |
| R1 | G0/0 | 10.0.12.1/30 | Configuration and status shown |
| R1 | F1/0 | 10.0.13.1/30 | Configuration and status shown |
| R1 | Loopback0 | 1.1.1.1/32 | Configuration and up/up status shown |
| R2 | G0/0 | 10.0.12.2/30 | Configuration and status shown |
| R2 | F1/0 | 10.0.24.1/30 | Configuration and status shown |
| R2 | Loopback0 | 2.2.2.2/32 | Configuration and up/up status shown |
| R3 | F1/0 | 10.0.13.2/30 | Configuration and status shown |
| R3 | F2/0 | 10.0.34.1/30 | Configuration and status shown |
| R3 | Loopback0 | 3.3.3.3/32 | Planned; configuration not shown |
| R4 | F1/0 | 10.0.24.2/30 | Topology and interface address shown |
| R4 | F2/0 | 10.0.34.2/30 | Topology and interface address shown |
| R4 | G0/0 | 192.168.4.254/24 | Topology and interface address shown |
| R4 | Loopback0 | 4.4.4.4/32 | Planned; configuration not shown |
| PC1 | FastEthernet0 | 192.168.4.1/24 | `ipconfig` shown; gateway 192.168.4.254 |

R4's R2-facing address is **10.0.24.2**, as shown in the CLI. The draft's 10.0.24.254 would fall outside the 10.0.24.0/30 link subnet. Device window labels identify R1–R4, but the CLI prompts still read `Router`; completed IOS hostname changes are not demonstrated.

## 1. Verify PC1 and Enable Router Interfaces

PC1's `ipconfig` confirms its /24 address and R4 as its gateway.

![PC1 addressing](../Photos/Lab-25/02-pc1-addressing.png)

R4's interface-range command enables F1/0, F2/0, and G0/0. At this capture, G0/0 is up/up, while both FastEthernet interfaces are up/down. Administrative enablement alone does not establish a working link protocol. The attempted ping targets 192.168.4.0, the /24 network address, and provides no successful host-connectivity evidence; PC1's host address is 192.168.4.1.

![R4 interface status](../Photos/Lab-25/03-r4-interface-status.png)

R3 configures 10.0.34.1/30 on F2/0 and 10.0.13.2/30 on F1/0. Its snapshot shows F2/0 up/up and F1/0 up/down.

![R3 interface configuration](../Photos/Lab-25/04-r3-interface-addressing.png)

R2 configures 10.0.24.1/30 on F1/0 and 10.0.12.2/30 on G0/0. Its initial snapshot shows F1/0 up/up and G0/0 up/down.

![R2 interface configuration](../Photos/Lab-25/05-r2-interface-addressing.png)

R1 configures 10.0.13.1/30 on F1/0 and 10.0.12.1/30 on G0/0. Both appear up/up. The unused F2/0 remains administratively down. The capture also demonstrates using `do show ip interface brief` from configuration mode.

![R1 interface configuration](../Photos/Lab-25/06-r1-interface-addressing.png)

These captures show intermediate configuration states. Later neighbor messages provide evidence that the relevant transit links became operational; the early up/down states should not be presented as final failures.

## 2. Create Loopback Interfaces

R1 creates Loopback0 with 1.1.1.1/32; R2 creates Loopback0 with 2.2.2.2/32. Both are shown up/up. R2's later interface summary also shows both transit interfaces up/up.

![R1 loopback](../Photos/Lab-25/07-r1-loopback.png)

![R2 loopback](../Photos/Lab-25/08-r2-loopback.png)

Creating a loopback does not automatically advertise it through EIGRP. A matching EIGRP network statement is required. The displayed 10.0.0.0 network selection does not include these loopback addresses. Creation and advertisement of R3's and R4's planned loopbacks remain unverified.

## 3. Establish EIGRP Neighbors and Inspect Auto-Summary

The captured configuration uses:

```text
router eigrp 1
 network 10.0.0.0 0.255.255.255
```

The wildcard matches local interfaces in 10.0.0.0/8. It selects interfaces on which EIGRP operates; it does not by itself require advertising a single /8 summary. The mask is a wildcard, not a subnet mask: `0.0.0.0` matches an exact address, while `255.255.255.255` ignores all address bits.

### R1

R1 logs new adjacencies with 10.0.12.2 on G0/0 and 10.0.13.2 on F1/0. After `no auto-summary`, neighbor resynchronization messages appear and `show ip protocols` states that automatic network summarization is not in effect. The output shows variance 1, maximum paths 4, and internal/external administrative distances 90/170.

![R1 EIGRP protocol verification](../Photos/Lab-25/09-r1-eigrp-protocols.png)

### R2

R2 explicitly enters `router eigrp 1` and logs a new adjacency with R4 at 10.0.24.2. Its displayed protocol output still says automatic network summarization **is in effect**, with variance 1.

![R2 EIGRP protocol verification](../Photos/Lab-25/10-r2-eigrp-protocols.png)

### R3

R3 also uses AS 1 and logs an adjacency with R4 at 10.0.34.2. Automatic summarization remains **in effect** in its capture, and variance is 1.

![R3 EIGRP protocol verification](../Photos/Lab-25/11-r3-eigrp-protocols.png)

### R4

R4's protocol output shows auto-summary disabled and G0/0 listed as passive. A redundant `network 10.0.0.0 0.0.0.3` statement is removed, leaving the broad 10.0.0.0 selection. The narrow statement would match 10.0.0.0/30, not the actual 10.0.24.0/30 or 10.0.34.0/30 transit links.

![R4 passive interface and network selection](../Photos/Lab-25/12-r4-eigrp-passive-interface.png)

R4's LAN address is 192.168.4.254, so the remaining 10.0.0.0 selection does not include it. Listing G0/0 as passive does not add the LAN to EIGRP. The screenshot's routing-information-source section is empty; it is not a substitute for a current neighbor table. The R2 and R3 logs separately establish that adjacencies with R4 formed at their capture times.

## 4. Configuration Needed to Meet the Remaining Objectives

The following is a proposed completion configuration, not a transcript of work verified by the screenshots. It preserves the observed AS 1. If the exercise must use AS 100, the domain should be changed consistently on all four routers and adjacencies rechecked.

On each router, disable auto-summary and match its own loopback address. For example, on R1:

```text
router eigrp 1
 no auto-summary
 network 1.1.1.1 0.0.0.0
 passive-interface Loopback0
```

Use 2.2.2.2, 3.3.3.3, or 4.4.4.4 on the corresponding router, creating the planned /32 loopbacks where needed. Retain the existing transit-network statement. R2 and R3 specifically need verification that `no auto-summary` has been applied.

On R4, include the LAN while keeping it passive:

```text
router eigrp 1
 network 192.168.4.0 0.0.0.255
 passive-interface GigabitEthernet0/0
```

A matched passive interface can contribute its connected network to EIGRP advertisements through other interfaces without forming neighbors on that interface. Passive loopbacks are appropriate for this exercise; the provided captures do not demonstrate their configuration.

## 5. Unequal-Cost Load Balancing: Verification Still Needed

The available evidence does not include `variance 2`, a route to 192.168.4.0/24, or EIGRP topology metrics. Every displayed protocol output shows variance 1. The surrounding draft's metric 2681856, second metric 5363712, and traffic-share ratio are not supported by the captured CLI and are not treated as measured results.

Variance permits additional eligible paths within a metric multiplier, but an alternate must also satisfy EIGRP's feasibility condition: the neighbor's reported distance must be lower than the local feasible distance. Increasing variance does not make an otherwise ineligible path feasible. Cisco documents both requirements in its [EIGRP troubleshooting guide](https://www.cisco.com/c/en/us/support/docs/ip/enhanced-interior-gateway-routing-protocol-eigrp/118974-technote-eigrp-00.html).

Before selecting a variance value, collect these outputs on R1:

```text
show ip eigrp neighbors
show ip eigrp topology
show ip route 192.168.4.0
show ip protocols
```

Once the LAN is advertised, compare the paths through 10.0.12.2 and 10.0.13.2, check their reported distances and total metrics, and choose an appropriate multiplier. A conditional example is:

```text
router eigrp 1
 variance 2
```

That command is only suitable if the measured alternate meets the required conditions. It does not itself change path metrics, guarantee two installed paths, or prove a particular traffic split. Capture the resulting route descriptors and test reachability to **192.168.4.1**. If the measured paths are equal-cost, multiple next hops demonstrate equal-cost rather than unequal-cost load balancing.

## Verification Summary

| Objective | Evidence and status |
| --- | --- |
| PC addressing | 192.168.4.1/24, gateway 192.168.4.254 verified |
| Router transit addressing | Addresses and progressive interface activation captured |
| IOS hostnames | Not verified; prompts remain `Router` |
| Loopback creation | R1 and R2 verified; R3 and R4 pending |
| EIGRP AS | AS 1 observed; diagram's AS 100 label differs |
| Adjacency formation | R1–R2, R1–R3, R2–R4, and R3–R4 supported by logs |
| Auto-summary disabled | Verified on R1 and R4; still enabled in R2 and R3 captures |
| Passive LAN interface | R4 G0/0 listed as passive |
| LAN and loopback advertisement | Matching network statements and learned routes not demonstrated |
| Unequal-cost load balancing | Pending; captured variance remains 1 |
| End-to-end connectivity | No successful host ping or traceroute supplied |

## Lessons Learned

- Read the CLI to distinguish the configured AS from a diagram label.
- Check both interface status and line protocol; `no shutdown` alone is insufficient verification.
- A network statement must match each intended LAN or loopback interface.
- Auto-summary settings must be checked on every router; disabling it on one router does not change its peers.
- Neighbor formation is a separate milestone from destination-route installation and successful forwarding.
- Unequal-cost load balancing requires measured metrics, feasibility checks, and verification of installed routes.

## Lab Status

All twelve screenshots are preserved. Addressing, R1/R2 loopbacks, adjacency formation, and selected EIGRP settings are documented. Full advertisement coverage, consistent auto-summary settings, unequal-cost load balancing, and end-to-end connectivity remain pending verification. The Packet Tracer `.pkt` file has not been supplied.

[Back to the lab index](../README.md)
