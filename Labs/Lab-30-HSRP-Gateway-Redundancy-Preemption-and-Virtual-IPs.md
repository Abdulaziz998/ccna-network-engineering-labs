# Lab 30 — HSRP Gateway Redundancy, Preemption, and Virtual IPs

## Overview

This lab adds HSRPv2 to a network with two possible LAN gateways. R1 and R2 share virtual IP `10.0.1.254`, allowing the PCs to use one gateway address while the routers maintain active and standby roles.

The captures confirm R1 Active at priority 120, R2 Standby at priority 50, preemption enabled on both routers, and both PCs configured with the virtual gateway. PC2 resolves the VIP to `0000.0c9f.f001`. The recovery capture shows R1 becoming Active again; the outage capture provides partial connectivity evidence but does not directly show R2 in Active state.

## Network Topology

![HSRP topology and lab tasks](../Photos/Lab-30/01-topology.png)

The topology contains three Cisco 2911 routers, four 2960-24TT switches, and two PC-PT endpoints. R1 and R2 connect to the shared `10.0.1.0/24` LAN through SW1 and SW2. SW3 and SW4 connect the PCs through redundant switch paths. R3 provides the upstream connection toward the simulated external destination `8.8.8.8` and is not a member of the HSRP group.

## Objectives

1. Verify baseline connectivity and identify the PCs' original gateway.
2. Configure HSRPv2 group 1, different priorities, and preemption.
3. Change both PCs to the VIP and inspect ARP resolution.
4. Test connectivity while R1 is unavailable.
5. Verify R1 returns to the Active role after recovery.

## Addressing

| Device / role | Interface or segment | Address |
| --- | --- | --- |
| R1 physical LAN gateway | G0/0 | 10.0.1.253/24 |
| R2 physical LAN gateway | G0/0 | 10.0.1.252/24 |
| HSRP group 1 | Shared LAN VIP | 10.0.1.254 |
| PC1 | LAN | 10.0.1.1/24 |
| PC2 | LAN | 10.0.1.2/24 |
| R1 upstream | G0/1 | 203.0.113.1/30 |
| R3 toward R1 | 203.0.113.0/30 link | 203.0.113.2/30 |
| R2 upstream | G0/1 | 203.0.113.5/30 |
| R3 toward R2 | 203.0.113.4/30 link | 203.0.113.6/30 |

Router addresses follow the topology labels and HSRP peer output. Switch management addresses and R3 interface names are not supplied.

## Task 1 — Baseline Connectivity

Both PCs initially use R1's physical LAN address, `10.0.1.253`, as their default gateway. Both receive four replies from `8.8.8.8`, with 0% loss. This establishes connectivity through the original gateway but does not provide first-hop redundancy for the hosts.

![PC1 baseline ping and physical default gateway](../Photos/Lab-30/02-pc1-baseline.png)
![PC2 baseline ping and physical default gateway](../Photos/Lab-30/03-pc2-baseline.png)

## Task 2 — HSRPv2 Roles and Preemption

The captured `show standby` results establish these settings:

| Setting | R1 | R2 |
| --- | --- | --- |
| Interface | GigabitEthernet0/0 | GigabitEthernet0/0 |
| Version / group | 2 / 1 | 2 / 1 |
| State | Active | Standby |
| Priority | 120 | 50 |
| Preemption | Enabled | Enabled |
| VIP | 10.0.1.254 | 10.0.1.254 |
| Virtual MAC | 0000.0c9f.f001 | 0000.0c9f.f001 |
| Hello / hold timers | 3 / 10 seconds | 3 / 10 seconds |

R1's first displayed output has preemption disabled. After `standby 1 preempt`, the next output confirms it is enabled. R1 initially lists the standby as unknown; the final recovery capture identifies R2 at `10.0.1.252`.

![R1 enables preemption and remains Active](../Photos/Lab-30/04-r1-active-and-preemption.png)

R2 initially shows Listen, then logs Speak → Standby. Its final output identifies R1 at `10.0.1.253` as Active and the local router as Standby. It explicitly shows **preemption enabled**, correcting the draft's statement that R2 lacks preemption.

![R2 reaches Standby with preemption enabled](../Photos/Lab-30/05-r2-standby-and-preemption.png)

The following normalized configuration reproduces the observed settings. Not every line is visible as an entered command in the screenshots:

```text
! R1
interface GigabitEthernet0/0
 standby version 2
 standby 1 ip 10.0.1.254
 standby 1 priority 120
 standby 1 preempt

! R2
interface GigabitEthernet0/0
 standby version 2
 standby 1 ip 10.0.1.254
 standby 1 priority 50
 standby 1 preempt
```

Preemption lets an eligible higher-priority router replace the current active router. R2's enabled preemption does not override R1's higher priority. The priority default is 100; these configured values deliberately place R1 above and R2 below it. See [Cisco's HSRP configuration guide](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-hsrp-0.html).

## Task 3 — Virtual Gateway and ARP Mapping

PC1's later `ipconfig` confirms gateway `10.0.1.254`. Its ARP capture still contains only the physical gateway entry `10.0.1.253 → 00d0.585b.7501`; this image does not show PC1 resolving the VIP.

![PC1 uses the virtual gateway; ARP shows the old physical entry](../Photos/Lab-30/06-pc1-virtual-gateway.png)

PC2's capture shows the virtual gateway, a successful four-reply ping, and both ARP entries:

```text
Internet Address    Physical Address    Type
10.0.1.253          00d0.585b.7501       dynamic
10.0.1.254          0000.0c9f.f001       dynamic
```

![PC2 virtual gateway, ping, and virtual MAC resolution](../Photos/Lab-30/07-pc2-virtual-mac.png)

The VIP maps to the HSRP virtual MAC, not either router's physical interface MAC. HSRPv2 uses `0000.0c9f.fXXX`, where the last three hexadecimal digits encode the group number. Group 1 therefore uses `0000.0c9f.f001`. HSRPv2 supports groups 0–4095, compared with 0–255 for HSRPv1. See [Cisco's HSRPv2 reference](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-hsrp-v2.html).

The old physical entry can coexist with the VIP entry. During a successful HSRP role change, hosts continue addressing the same virtual gateway and virtual MAC; the active router serving them changes. These captures do not show a before-and-after PC ARP comparison across the outage.

## Task 4 — Outage Test and Connectivity Evidence

The lab asks for R1 to be powered off after saving its configuration. The supplied outage image shows the R1–R3 link down and PC1 ping results. It does not show the power action, a save confirmation, an interface shutdown command, or R2's Active-state output.

![Outage test with a complete successful ping and a partial subsequent run](../Photos/Lab-30/08-outage-ping-test.png)

One complete displayed run receives four replies with 0% loss and an average of 17 ms. The next run shows a timeout followed by a reply at 21 ms, but its remaining replies and statistics are outside the capture. Therefore the evidence does not establish a complete 3/4 result or exactly 25% loss for that run.

The screenshot supports connectivity during the test sequence, but it cannot independently establish which router forwarded each packet or precisely when HSRP changed roles. A down upstream link alone also does not prove HSRP takeover: if R1's LAN interface remains operational, upstream failure detection requires appropriate tracking or another routing mechanism. No tracking configuration is captured. Cisco describes priority tracking in its [HSRP preemption and tracking guide](https://www.cisco.com/c/en/us/support/docs/ip/hot-standby-router-protocol-hsrp/13780-6.html).

HSRP failover is not guaranteed to be instantaneous or lossless. The observed hello and hold settings are 3 and 10 seconds; the hold timer is not exactly three times the hello interval. Actual interruption depends on failure detection, switching, and routing convergence.

## Task 5 — R1 Returns to Active

The final R1 capture logs:

```text
GigabitEthernet0/0 Grp 1 state Speak -> Standby
GigabitEthernet0/0 Grp 1 state Standby -> Active
```

The following `show standby` confirms:

```text
GigabitEthernet0/0 - Group 1 (version 2)
  State is Active
  Virtual IP address is 10.0.1.254
  Preemption enabled
  Active router is local
  Standby router is 10.0.1.252
  Priority 120 (configured 120)
```

![R1 returns to Active and identifies R2 as Standby](../Photos/Lab-30/09-r1-active-after-recovery.png)

R1's return to Active is directly verified. Its higher priority and enabled preemption are consistent with reclaiming the role from lower-priority R2. Preemption replaces a lower-priority active router; it does not wait for that router to become Standby first. The screenshot does not measure the exact recovery duration.

## Verification Summary

| Check | Evidence |
| --- | --- |
| Baseline pings from PC1 and PC2 | Both 4/4 replies |
| HSRPv2 group, VIP, priorities | Verified on both routers |
| Preemption | Enabled on both routers |
| Host gateway migration | Both PCs show 10.0.1.254 |
| VIP-to-MAC mapping | Verified on PC2 |
| Outage connectivity | Complete 4/4 run plus a later partial run with timeout/reply |
| R2 Active during outage | Direct state capture pending |
| R1 recovery | Standby → Active log and final Active state verified |

Useful commands for a repeat test:

```text
! Routers, before failure, during failure, and after recovery
show standby
show standby brief
show ip interface brief
show ip route

! Save before a deliberate power cycle
copy running-config startup-config

! PCs
ipconfig
ping 8.8.8.8
arp -a
```

Capture R2's Active state while R1 is unavailable, then save full ping statistics and a fresh VIP ARP entry. After restoring R1, capture both routers' roles and repeat the host test. These are follow-up steps, not additional tests performed for this writeup.

## Lessons Learned

- Use the shared VIP as the host gateway to benefit from first-hop redundancy.
- Distinguish physical interface addresses from the virtual IP and virtual MAC.
- Priority and preemption work together to restore the preferred router's role.
- A successful ping proves reachability, while router state output establishes HSRP ownership.
- Record complete test output before calculating packet loss or claiming uninterrupted failover.

## Lab Status

**Verified:** HSRPv2 settings, initial Active/Standby roles, both VIP gateway settings, PC2 virtual-MAC resolution, successful captured pings, and R1's return to Active.

**Pending:** direct R2 Active-state evidence during the outage, complete transition-loss measurements, PC1 VIP ARP verification, and the saved Packet Tracer `.pkt` file. All nine supplied screenshots are retained unchanged.
