# Lab 27 — OSPF Reference Bandwidth and Default-Route Selection

## Overview

This lab revisits the four-router area 0 topology to distinguish FastEthernet and GigabitEthernet paths using OSPF reference bandwidth. The screenshots show a reference bandwidth of 10000 Mbps configured on R1 and R4, R1 acting as an ASBR with a static default, and R4 installing one external default through R2.

Hello-message inspection is an exercise objective, but no Simulation-mode packet details were supplied. The Hello discussion below is a study reference, not a record of captured field values.

## Network Topology

![OSPF topology and objectives](../Photos/Lab-27/01-network-topology.png)

R1–R4 are Packet Tracer `Router-PT-Empty` devices. R1 connects to ISPR1, while R4 serves PC1 through a 2960-24TT switch. Internal paths run R1–R2–R4 and R1–R3–R4. ISPR1 is outside the internal OSPF domain.

## Objectives

- Configure addresses, hostnames, and /32 loopbacks.
- Enable OSPF directly on internal interfaces and apply passive settings where appropriate.
- Set reference bandwidth so a 100 Mbps interface has cost 100.
- Originate a default route at R1 and inspect R4's selected next hop.
- Examine OSPF Hello fields in Simulation mode.

## Addressing Plan and Observed State

| Segment | Endpoints |
| --- | --- |
| 203.0.113.0/30 | R1 G3/0: 203.0.113.1; ISPR1: 203.0.113.2 |
| 10.0.12.0/30 | R1 G0/0: 10.0.12.1; R2 G0/0: 10.0.12.2 |
| 10.0.13.0/30 | R1 F1/0: 10.0.13.1; R3 F1/0: 10.0.13.2 |
| 10.0.24.0/30 | R2 F1/0: 10.0.24.1; R4 F1/0: 10.0.24.2 |
| 10.0.34.0/30 | R3 F2/0: 10.0.34.1; R4 F2/0: 10.0.34.2 |
| 192.168.4.0/24 | R4 G0/0: 192.168.4.254; PC1: 192.168.4.1 |
| Loopback0 on R1–R4 | 1.1.1.1/32, 2.2.2.2/32, 3.3.3.3/32, 4.4.4.4/32 |

The table gives the topology's intended addressing. R4's early interface summary has both transit interfaces unassigned and administratively down; its later routing table confirms both transit subnets are connected. CLI prompts identify R1, R2, r3, and R4, demonstrating configured router names.

## 1. Check PC1's Gateway

PC1's `ipconfig` confirms 192.168.4.1/24, but its displayed gateway is **192.168.4.2**. The intended gateway is **192.168.4.254**, R4's LAN address. No router using 192.168.4.2 is shown in the topology.

![PC1 gateway discrepancy](../Photos/Lab-27/02-pc1-gateway-discrepancy.png)

This discrepancy must be corrected and retested before claiming off-subnet PC1 connectivity. No later gateway correction or successful PC1 ping appears in the supplied evidence.

## 2. Configure and Verify Loopbacks

R1 assigns 203.0.113.1/30 to G3/0 and 1.1.1.1/32 to Loopback0. Its G0/0, F1/0, G3/0, and Loopback0 are shown up/up; unused F2/0 remains administratively down.

![R1 interfaces and loopback](../Photos/Lab-27/03-r1-addressing-and-loopback.png)

R2 assigns 2.2.2.2/32 to Loopback0. Its summary shows G0/0 and Loopback0 up/up, but F1/0 still up/down at this intermediate stage.

![R2 loopback and interface status](../Photos/Lab-27/04-r2-loopback.png)

R3 first tries 3.3.3.3 with a /30 mask. IOS rejects it because 3.3.3.3 is the broadcast address of 3.3.3.0/30. The command is corrected to 255.255.255.255, and Loopback0 appears up/up. F1/0 is up/up and F2/0 is up/down in this capture.

![R3 corrects the loopback mask](../Photos/Lab-27/05-r3-loopback-mask-correction.png)

R4 configures 4.4.4.4/32. Its LAN and loopback are up/up, while the transit ports are still unconfigured in this early image. Later learned routes show that configuration progressed beyond this state.

![R4 loopback and initial transit-port state](../Photos/Lab-27/06-r4-loopback-and-interface-status.png)

All four /32 loopback address commands are demonstrated. That verifies creation, not their advertisement throughout OSPF.

## 3. Distinguish the Requested OSPF Method from the Captured Method

The exercise asks for interface-level OSPF configuration. The supplied R1 CLI instead demonstrates router-mode `network` statements selecting 10.0.12.0/30 and 10.0.13.0/30 in area 0. It lists G3/0 and Loopback0 as passive and identifies router ID 1.1.1.1.

![R1 OSPF network selections and passive interfaces](../Photos/Lab-27/07-r1-ospf-network-statements.png)

The entered host-based statement `network 10.0.12.1 0.0.0.3 area 0` matches the same /30 range as 10.0.12.0 with that wildcard; the output displays the normalized network. No matching loopback network statement or interface-level enablement is shown. Passive status alone does not enable OSPF or advertise a prefix. R4's passive LAN/loopback settings are also not captured.

For comparison, the requested interface-level method would use the following on each intended internal interface, including Loopback0, with the appropriate passive settings under the routing process:

```text
! Example only: interface-level OSPF on R1
interface GigabitEthernet0/0
 ip ospf 1 area 0
interface FastEthernet1/0
 ip ospf 1 area 0
interface Loopback0
 ip ospf 1 area 0
router ospf 1
 passive-interface Loopback0
```

Keep the ISP link outside the internal OSPF domain. A passive interface can still be OSPF-enabled; passive status and exclusion are different settings. The example is a completion reference, not a claim that these commands were executed.

## 4. Set Reference Bandwidth to 10000 Mbps

R1 explicitly accepts:

```text
router ospf 1
 auto-cost reference-bandwidth 10000
```

IOS confirms the change and asks that reference bandwidth be consistent across routers.

![R1 reference-bandwidth change](../Photos/Lab-27/08-r1-reference-bandwidth.png)

For automatically calculated costs, divide reference bandwidth by the interface bandwidth using the same units, with a minimum cost of 1. The interface bandwidth value and any explicit cost override must be checked when interpreting actual costs. Cisco describes this calculation and the default 100 Mbps reference in its [OSPF FAQ](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/9237-9.html).

| Interface bandwidth | Cost with 100 Mbps reference | Expected cost with 10000 Mbps reference |
| --- | --- | --- |
| 100 Mbps FastEthernet | 1 | 100 |
| 1000 Mbps GigabitEthernet | 1 | 10 |
| 10000 Mbps Ethernet | 1 | 1 |

Thus, `10000 / 100 = 100` meets the FastEthernet objective. These are calculated values assuming those interface bandwidths and no manual override; no `show ip ospf interface` cost capture was supplied.

R4's final screenshot also shows the 10000 command. R2/R3 reference-bandwidth commands are not captured, so consistency across all four routers remains to be checked. A mismatch can create unintended asymmetric costs; it does not by itself prevent adjacency or establish that routing loops occurred.

## 5. Verify R1's Static Default and ASBR Status

R1's table shows an exit-interface static default:

```text
S* 0.0.0.0/0 is directly connected, GigabitEthernet3/0
```

Its protocol output explicitly identifies it as an autonomous system boundary router.

![R1 static default and ASBR status](../Photos/Lab-27/09-r1-static-default-and-asbr.png)

The `S*` route is static even though the output says “is directly connected.” R1 is not shown learning an OSPF external default from ISPR1. A next-hop static route through 203.0.113.2 would be a different configuration from the interface-only route captured here.

The standard origination command is `default-information originate` under `router ospf 1`. In its basic form, it requires a default in the local routing table; `always` removes that requirement. The actual origination command is not visible, so its options remain unverified. The ASBR output and R4's external default substantiate the result. See Cisco's [default-route injection guide](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/47868-ospfdb9.html).

## 6. Interpret R4's Selected Default Route

R4 configures reference bandwidth 10000 and displays:

```text
O 10.0.12.0 [110/110] via 10.0.24.1, FastEthernet1/0
O 10.0.13.0 [110/200] via 10.0.34.1, FastEthernet2/0
O*E2 0.0.0.0/0 [110/1] via 10.0.24.1, FastEthernet1/0
```

![R4 reference bandwidth and selected default](../Photos/Lab-27/10-r4-reference-bandwidth-and-default.png)

The capture shows **one installed default next hop**, through R2 at 10.0.24.1. It does not show equal-cost default multipath. The internal route metrics are 110 and 200, not 12 and 102. In each bracket, the first number is administrative distance and the second is the route metric.

With consistent 10000 reference bandwidth and the indicated link bandwidths, the expected internal cost from R4 to R1 is:

| Internal path to R1 | Calculated cost |
| --- | --- |
| R4 → R2 → R1 | 100 + 10 = 110 |
| R4 → R3 → R1 | 100 + 100 = 200 |

This calculation is consistent with the displayed internal routes and preference through R2, but does not replace per-interface cost verification. The E2 default retains external metric 1; internal cost can break ties between otherwise equal external paths. Equal external metrics alone do not guarantee two next hops. Cisco discusses this in its [external path-selection guide](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/212608-ospf-external-path-selection-external-t.html).

The route verifies control-plane installation. It does not prove PC1-to-ISP forwarding, a working return route, or correction of PC1's gateway.

## 7. OSPF Hello Inspection — Study Reference

No Simulation-mode Hello screenshot is included. The following fields are defined by [RFC 2328, Appendix A.3.2](https://www.rfc-editor.org/rfc/rfc2328.html#appendix-A.3.2), rather than measured in this lab:

| Part | Fields to inspect |
| --- | --- |
| OSPF header | Version, packet type, packet length, router ID, area ID, checksum, authentication type and data |
| Hello body | Network mask, Hello interval, options, router priority, dead interval, DR address, BDR address, neighbor router IDs |

An OSPFv2 Hello has packet type 1. The neighbor list concerns routers heard on the sending interface's network, not every router in the area. Actual timer values, options, authentication, and DR/BDR addresses must be read from the capture; the draft's values are not established by the supplied screenshots.

To complete this objective, filter Packet Tracer Simulation events for OSPF, capture a periodic Hello on an active transit interface, open its PDU details, and record the fields. Compare its neighbor list with `show ip ospf neighbor` and its timers with `show ip ospf interface`. No Simple PDU needs to be generated to observe periodic Hellos.

## Verification and Follow-Up

| Check | Status |
| --- | --- |
| Router hostnames and /32 loopbacks | Demonstrated in CLI |
| PC1 address/mask | 192.168.4.1/24 verified |
| PC1 gateway | 192.168.4.2 shown; correction to 192.168.4.254 pending |
| OSPF area 0 on R1 transit links | Network-statement configuration verified |
| Requested interface-level OSPF method | Not demonstrated |
| LAN/loopback advertisements and passive coverage | Final configuration verification pending |
| Reference bandwidth 10000 | Commands verified on R1 and R4; R2/R3 pending |
| FastEthernet cost 100 | Calculated; direct interface output pending |
| R1 static default and ASBR status | Verified |
| R4 external default | One next hop via R2 verified |
| Hello-packet inspection | Capture pending |
| End-to-end connectivity | Successful ping/traceroute not supplied |

Useful follow-up commands:

```text
show running-config
show ip ospf
show ip ospf interface
show ip ospf neighbor
show ip protocols
show ip route 0.0.0.0
show ip ospf database external 0.0.0.0
```

After fixing PC1's gateway, test its gateway first and then a known routed destination with a verified return path. Capture the results rather than inferring successful forwarding from the routing table alone.

## Lessons Learned

- Reference bandwidth changes cost calculation, not physical link speed.
- Faster links can become distinguishable without changing the external E2 metric.
- Read actual route descriptors before claiming multipath.
- Verify end-host gateways as well as router configuration.
- Separate calculated costs and protocol reference fields from captured observations.

## Lab Status

All ten screenshots are preserved. /32 loopbacks, R1/R4 reference-bandwidth changes, R1's ASBR/static default, and R4's single external default are documented. PC1 gateway correction, full OSPF configuration coverage, domain-wide cost verification, Hello capture, and end-to-end connectivity remain pending. The Packet Tracer `.pkt` file has not been supplied.

[Back to the lab index](../README.md)
