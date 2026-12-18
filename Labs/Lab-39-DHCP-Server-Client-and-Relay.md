# Lab 39 — DHCP Server, DHCP Client, and DHCP Relay

## Overview

This Packet Tracer lab assigns three roles: R2 provides centralized DHCP pools, R1 G0/0 obtains its own address through DHCP, and R1 G0/1 is intended to relay requests from a remote client LAN. PC1 and PC2 request addresses from their command prompts.

**Evidence status:** R1 obtains 203.0.113.2/30, PC1 eventually obtains 192.168.1.12/24, and PC2 obtains 192.168.2.11/24. However, the screenshots show an incorrect POOL1 network, a helper address pointing to R1 itself, and an incorrect gateway delivered to PC2. The final corrected configuration and end-to-end connectivity are not supplied. This documentation records the observed results without treating the entire lab as verified complete.

## Topology and Addressing Plan

![Network topology](../Photos/Lab-39/01-network-topology.png)

The network contains two Cisco 2911 routers, two 2960-24TT switches, and two PCs. R1 and R2 connect through 203.0.113.0/30; each router connects to a separate /24 LAN.

| Device | Interface | Address | Role |
|---|---|---|---|
| R2 | G0/0 | 203.0.113.1/30 | DHCP server reachable over the transit link |
| R2 | G0/1 | 192.168.2.1/24 | PC2 gateway and local server interface |
| R1 | G0/0 | 203.0.113.2/30, learned by DHCP | Router DHCP client |
| R1 | G0/1 | 192.168.1.1/24 | PC1 gateway and intended relay interface |
| PC1 | Client LAN interface | Captured lease: 192.168.1.12/24 | Remote DHCP client |
| PC2 | Client LAN interface | Captured lease: 192.168.2.11/24 | Local DHCP client |

### Intended pools on R2

| Pool | Network | Excluded addresses | Gateway option | DNS / domain |
|---|---|---|---|---|
| POOL1 | 192.168.1.0/24 | 192.168.1.1–192.168.1.10 | 192.168.1.1 | 8.8.8.8 / jeremysitlab.com |
| POOL2 | 192.168.2.0/24 | 192.168.2.1–192.168.2.10 | 192.168.2.1 | 8.8.8.8 / jeremysitlab.com |
| POOL3 | 203.0.113.0/30 | 203.0.113.1 | Not specified by the exercise | Not specified |

Exclusions keep infrastructure addresses out of dynamic allocation; they are not client-specific reservations. The first eligible LAN address is .11, but a particular client is not guaranteed to receive that address. POOL3 has only .2 available after excluding .1.

## R2 DHCP Pool Configuration

The capture shows these exclusions:

```text
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp excluded-address 192.168.2.1 192.168.2.10
ip dhcp excluded-address 203.0.113.1
```

It also shows removal of an unintended pool named `POOL23`. In the final visible configuration, POOL1 still has a significant mismatch:

```text
ip dhcp pool POOL1
 network 192.168.2.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
 domain-name jeremysitlab.com
```

POOL1 should serve **192.168.1.0/24**. Instead, the capture places both POOL1 and POOL2 on 192.168.2.0/24, with different gateway options. POOL2 visibly uses gateway 192.168.2.1; POOL3 uses network 203.0.113.0/30. The draft's corrected POOL1 commands describe the intended configuration, not the configuration shown here.

![R2 pools and exclusions](../Photos/Lab-39/02-r2-pools-and-exclusions.png)

## R1 as a DHCP Client

R1 G0/0 is configured with:

```text
interface gigabitEthernet 0/0
 ip address dhcp
 no shutdown
```

Initially the interface is administratively down and unassigned. After `no shutdown`, the log reports a DHCP assignment of **203.0.113.2**, mask **255.255.255.252**. The final `show ip interface brief` displays DHCP as the method and up/up status. R1 G0/1 remains 192.168.1.1, also up/up.

![R1 dhcp client address](../Photos/Lab-39/03-r1-dhcp-client-address.png)

This directly answers the exercise's router-client question: **R1 receives 203.0.113.2/30.**

## R1 as a DHCP Relay: Captured Mismatch

The relay belongs on G0/1, where PC1's local broadcasts arrive. The captured command is:

```text
interface gigabitEthernet 0/1
 ip helper-address 192.168.1.1
```

That destination is **R1's own LAN address**, not R2's DHCP server address. The later running-configuration excerpt confirms the same helper value. The draft instead describes a helper of 192.168.2.1; no screenshot verifies that replacement.

![R1 captured helper address](../Photos/Lab-39/04-r1-captured-helper-address.png)

A relay destination must identify a reachable DHCP server. R2's transit address, 203.0.113.1, is directly connected to R1 and is a suitable intended destination in this topology. R2 also needs a return route to the relay's 192.168.1.0/24 subnet. No routing-table capture establishes that return path.

## Client Lease Results

### PC2: address received, wrong gateway

After `ipconfig /renew`, PC2 receives:

| Option | Captured value | Assessment |
|---|---|---|
| IPv4 address | 192.168.2.11 | In PC2's intended subnet |
| Mask | 255.255.255.0 | Expected /24 |
| Default gateway | **192.168.1.1** | Incorrect for the 192.168.2.0/24 LAN; expected 192.168.2.1 |
| DNS server | 8.8.8.8 | Matches the intended option |

![Pc2 lease wrong gateway](../Photos/Lab-39/05-pc2-lease-wrong-gateway.png)

The draft reports the correct PC2 gateway, but the screenshot shows 192.168.1.1. This result is consistent with the incorrectly overlapping POOL1 configuration, although no binding table or packet capture proves which pool served the lease. Receiving an address alone does not establish usable off-subnet connectivity.

### PC1: repeated failures followed by a lease

PC1 shows several `DHCP request failed` results, followed by a successful renewal:

| Option | Captured value |
|---|---|
| IPv4 address | 192.168.1.12 |
| Mask | 255.255.255.0 |
| Default gateway | 192.168.1.1 |
| DNS server | 8.8.8.8 |

![Pc1 failures and final lease](../Photos/Lab-39/06-pc1-failures-and-final-lease.png)

This is evidence that PC1 eventually received configuration matching its intended LAN. It does not reveal the intervening corrections, the serving pool, or the final relay configuration. The earlier POOL1/helper captures cannot be presented as the verified configuration that produced this result. The reason .12 was allocated rather than .11 is not shown.

## Proposed Corrections — Not Applied or Tested Here

The following targeted reference changes address the visible mismatches. They are documentation guidance, not captured device changes.

On R2, correct POOL1's network while retaining its intended options:

```text
configure terminal
ip dhcp pool POOL1
 no network 192.168.2.0 255.255.255.0
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
 domain-name jeremysitlab.com
exit
end
```

On R1, replace the self-directed helper with R2's transit address:

```text
configure terminal
interface gigabitEthernet 0/1
 no ip helper-address 192.168.1.1
 ip helper-address 203.0.113.1
end
```

Confirm R2 has a route to 192.168.1.0/24 through R1. If no suitable route already exists, the topology supports this reference static route on R2:

```text
ip route 192.168.1.0 255.255.255.0 203.0.113.2
```

After correcting the server and relay, renew the clients and confirm PC2 receives gateway 192.168.2.1. Final pool, binding, route, and connectivity verification remains pending.

## How the Three DHCP Roles Fit Together

- **Server:** R2 maintains address pools and supplies options.
- **Client:** R1 G0/0, PC1, and PC2 request their own configuration.
- **Relay:** R1 G0/1 forwards remote client requests to the server and relays responses back.

A typical initial allocation follows Discover → Offer → Request → Acknowledgment. PC2 can contact the local server without a relay. For PC1, the relay supplies subnet information that allows the server to select the appropriate remote pool. Ordinary client broadcasts do not cross the router automatically.

This describes the expected process; the supplied screenshots do not contain a DORA packet trace. A renewal command also does not by itself prove that a full initial DORA exchange occurred.

## Verification Summary

| Requirement | Evidence-based status |
|---|---|
| Exclude infrastructure addresses | Captured on R2 |
| Three correctly scoped pools | POOL2/POOL3 settings captured; POOL1 network incorrect in capture |
| R1 obtains a transit address by DHCP | Confirmed: 203.0.113.2/30, up/up |
| Correct relay configuration | Pending; captured helper points to R1 itself |
| PC1 receives intended LAN configuration | Confirmed in final renewal output; final server/relay state not shown |
| PC2 receives correct configuration | Address and DNS received; gateway is incorrect |
| Domain option received by clients | Configured in LAN pools; client receipt not shown |
| Bindings, return routing, and end-to-end connectivity | Pending; no corresponding outputs supplied |
| Saved project | `.pkt` not supplied |

Useful follow-up checks are `show running-config`, `show ip dhcp pool`, `show ip dhcp binding`, `show ip route`, and client `ipconfig /all`. No additional device checks were run for this publication.

## Lessons Learned

- Validate every DHCP option, not just the assigned address.
- Pool networks must match the client subnets; duplicate scopes with conflicting gateways can produce misleading partial success.
- Configure the helper on the client-facing interface and point it at the server.
- A relay requires both server reachability and a return path.
- A later successful lease does not prove that earlier incorrect configurations were valid.

## Files

- [All six original screenshots](../Photos/Lab-39/)
- Packet Tracer project: pending
