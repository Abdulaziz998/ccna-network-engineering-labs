# Lab 24 — Floating Static Routes and Failover Testing

## Overview

This lab examines OSPF routes between two enterprise LANs and static backup routes through ISP A. The screenshots show the primary adjacency going down and remote-LAN static routes appearing in the routing tables. A separate PC1 capture confirms connectivity over the direct R1–R2 link; an end-to-end test over the ISP A backup path remains pending.

## Network Topology

![Network topology](../Photos/Lab-24/01-network-topology.png)

## Objectives

- Identify the enterprise routing protocol and explain route selection.
- Use administrative distance 120 for static backups to OSPF routes.
- Observe routing changes when the direct R1–R2 link fails.
- Check transit and return routes through ISP A.
- Distinguish route installation from verified end-to-end failover.

## Device Inventory and Addressing

R1 and R2 are enterprise Cisco 2911 routers. SPR1 and SPR2 form the ISP A transit path; ISPBR1 and ISPBR2 provide separate default-route exits. SW1 and SW2 are 2960-24TT access switches connecting PC1 and SRV1.

| Segment | Endpoint addresses |
| --- | --- |
| PC LAN — 10.0.1.0/24 | PC1: 10.0.1.1; R1 G0/1: 10.0.1.254 |
| Server LAN — 10.0.2.0/24 | SRV1: 10.0.2.1; R2 G0/1: 10.0.2.254 |
| Direct enterprise link — 10.0.0.0/30 | R1 G0/2/0: 10.0.0.1; R2 G0/2/0: 10.0.0.2 |
| R1–SPR1 — 203.0.113.0/30 | R1 G0/0/0: 203.0.113.2; SPR1 G0/0/0: 203.0.113.1 |
| SPR1–SPR2 — 192.168.1.0/30 | SPR1 G0/1/0: 192.168.1.1; SPR2 G0/1/0: 192.168.1.2 |
| SPR2–R2 — 203.0.113.4/30 | SPR2 G0/0/0: 203.0.113.5; R2 G0/0/0: 203.0.113.6 |
| R1–ISPBR1 — 203.0.113.8/30 | R1 G0/1/0: 203.0.113.10; ISPBR1: 203.0.113.9 |
| R2–ISPBR2 — 203.0.113.12/30 | R2 G0/1/0: 203.0.113.14; ISPBR2: 203.0.113.13 |

PC1 and SRV1 use their respective router LAN address as their default gateway.

## 1. Identify the Primary Routes

R1 shows `O 10.0.2.0/24 [110/2] via 10.0.0.2`; R2 shows `O 10.0.1.0/24 [110/2] via 10.0.0.1`. The `O` identifies OSPF, and the adjacency messages identify process 1. In `[110/2]`, 110 is administrative distance and 2 is the metric.

![R1 OSPF and default routes](../Photos/Lab-24/02-r1-ospf-route.png)

![R2 OSPF and default routes](../Photos/Lab-24/03-r2-ospf-route.png)

For PC1 traffic to SRV1, R1 selects the matching /24 route through R2. The /24 is more specific than the default /0, so it wins even though the static default has a lower administrative distance. Administrative distance selects between route sources for the same prefix.

For destination 1.1.1.1, the displayed R1 table selects the default route through **203.0.113.9**, toward ISPBR1. R2 has its own default through **203.0.113.13**. These tables establish the outbound next hops; the supplied evidence does not verify Internet connectivity or its return path.

## 2. Define the Intended Floating Static Routes

The backups target the remote enterprise /24 networks through ISP A. Their intended distance of 120 is higher than OSPF's 110. These are remote-LAN backups, separate from the existing Internet defaults.

The following are normalized configuration examples using directly reachable next-hop addresses, rather than a transcript of commands executed in the screenshots:

```text
! R1: remote server LAN through SPR1
ip route 10.0.2.0 255.255.255.0 203.0.113.1 120

! R2: remote PC LAN through SPR2
ip route 10.0.1.0 255.255.255.0 203.0.113.5 120
```

Using 10.0.0.2 as R1's backup next hop would still depend on the direct link being tested. The alternate path must remain reachable when that link fails. The screenshots use exit-interface-only static routes on Ethernet; explicit next hops avoid depending on proxy ARP for remote destinations.

## 3. Observe R1 After the Direct Link Is Shut Down

The capture shows `shutdown` on G0/2/0, the interface becoming administratively down, and the OSPF neighbor changing from FULL to DOWN.

![R1 shutdown and static route](../Photos/Lab-24/04-r1-shutdown-static-route.png)

The remote route now appears as:

```text
S 10.0.2.0/24 is directly connected, GigabitEthernet0/0/0
```

The `S` identifies a static route. The wording “is directly connected” here reflects an exit-interface static route; it does not turn the remote network into a connected `C` route. The default via 203.0.113.9 remains present.

The visible command for `10.0.1.0/24` through G0/1 targets R1's own LAN and is redundant while that connected route exists. It does not establish the remote backup's distance. The remote static is visible, but its numeric distance is not printed in this capture; verifying R1's intended AD 120 requires the running configuration or detailed route output.

## 4. Check ISP A Transit Routing

SPR1 shows a static route to 10.0.1.0/24 through 203.0.113.2 with `[1/0]`, and an interface-only static route to 10.0.2.0/24 through G0/1/0. Its ping to PC1 returns four of five replies (80%). This tests SPR1-to-PC1 reachability, not PC1-to-SRV1 failover.

![SPR1 routes and PC1 ping](../Photos/Lab-24/05-spr1-routes-and-ping.png)

SPR2 shows a static route to 10.0.2.0/24 through 203.0.113.6 with `[1/0]`, and an interface-only static route to 10.0.1.0/24 through G0/1/0.

![SPR2 transit routes](../Photos/Lab-24/06-spr2-routes.png)

Both captures show AD 120 interface-route commands. However, the existing AD 1 next-hop route remains selected for SPR1's PC-side network and SPR2's server-side network. There is no evidence of OSPF running on these transit routers. Their relevant role is to provide routes in both directions through ISP A.

## 5. Observe R2's Remote-LAN Backup

R2 reports G0/2/0 down and loss of its OSPF adjacency. The screenshot explicitly shows:

```text
ip route 10.0.1.0 255.255.255.0 g0/0/0 120
```

Its routing table then contains the static 10.0.1.0/24 route through G0/0/0, while 10.0.2.0/24 remains connected and the default remains through 203.0.113.13.

![R2 remote-LAN static route](../Photos/Lab-24/07-r2-backup-route.png)

The route command is shown after the link-down messages. This supports route installation after failure, but does not demonstrate that every backup was preconfigured and took over without manual intervention. The captures also do not establish convergence time.

From the topology and displayed routes, the intended backup path is:

```text
PC1 → SW1 → R1 → SPR1 → SPR2 → R2 → SW2 → SRV1
```

This path is inferred from the routing evidence; a traceroute during the failure is still needed to confirm actual forwarding.

## 6. Interpret the PC1 Connectivity Test

![PC1 traceroute and successful ping](../Photos/Lab-24/08-pc1-traceroute-and-ping.png)

The captured `tracert 10.0.2.1` reports:

```text
1  10.0.1.254
2  10.0.0.2
3  10.0.2.1
```

PC1's ping receives four replies with 0% loss and TTL 126. The second hop is R2's direct-link address, so this capture verifies the **primary R1–R2 path**. It does not prove forwarding through SPR1 and SPR2. Whether it was captured before failure or after restoration is not established by the image.

## Verification Summary

| Check | Evidence and result |
| --- | --- |
| Enterprise OSPF | Remote /24 routes marked `O`, distance 110, process 1 adjacency logs |
| Primary-link failure | G0/2/0 down and OSPF FULL-to-DOWN messages |
| Remote static routes | Present on R1 and R2 through G0/0/0 |
| R2 backup distance | AD 120 explicitly shown in the remote-route command |
| R1 backup distance | Intended AD 120; detailed verification pending |
| ISP A transit routes | Routes toward both enterprise LANs visible on SPR1 and SPR2 |
| SPR1-to-PC1 ping | 4/5 replies |
| PC1-to-SRV1 primary path | Direct-link traceroute and 4/4 ping replies |
| End-to-end backup path | Failure-state PC1 traceroute and ping pending |
| Internet destination 1.1.1.1 | Default-route selection identified; connectivity not demonstrated |

## Follow-Up Verification

For a complete failover demonstration, configure and verify the backups before disabling the primary link. Capture detailed route output to confirm their distances. Then shut R1 G0/2/0, confirm the remote static routes on both enterprise routers, and run `tracert 10.0.2.1` and `ping 10.0.2.1` from PC1 while the link remains down. Finally, restore the interface with `no shutdown` and confirm the OSPF routes return.

Useful router checks:

```text
show ip route
show ip ospf neighbor
show running-config
! R1
show ip route 10.0.2.0
! R2
show ip route 10.0.1.0
```

## Lessons Learned

- A floating static route uses a higher administrative distance than the preferred route for the same prefix.
- Longest-prefix matching explains why a specific OSPF route wins over a static default for LAN traffic.
- Backup next hops and transit return routes must remain usable after the tested failure.
- A static route appearing in the table does not by itself prove end-to-end connectivity.
- Traceroute evidence must show the alternate path to substantiate a failover claim.

## Lab Status

OSPF operation, link-down events, and remote static-route installation are documented with all eight screenshots. Primary-path connectivity is verified. R1's backup distance, preconfigured automatic takeover, backup-path connectivity, and restoration verification remain pending. The Packet Tracer `.pkt` file has not been supplied.

[Back to the lab index](../README.md)
