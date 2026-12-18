# Lab 38 — DNS Configuration and Name Resolution

## Overview

This Packet Tracer lab connects a three-PC LAN to a simulated external network and practices two forms of name resolution: local host entries on R1 and client DNS resolution through 1.1.1.1. DNS supplies an address; routing forwards packets toward that address.

**Evidence status:** All three PCs show the intended DNS settings. R1 has permanent PC host entries and successfully pings PC1 by name. PC1 resolves `youtube.com` to 172.217.6.78 and receives two replies out of four requests. R1's own DNS server setting and its required self host entry remain pending evidence, and packet-level DNS analysis is not visible. No live tests were performed for this writeup.

## Topology and Objectives

![Network topology](../Photos/Lab-38/01-network-topology.png)

The topology contains a Cisco 2911 gateway (R1), a 2960-24TT switch (SW1), three PCs, a simulated Internet router, a DNS server labeled 1.1.1.1, and a server representing youtube.com. These names and addresses describe the simulation, not a test against public Internet services.

| Device | Interface | IPv4 address | Default gateway | DNS server |
|---|---|---|---|---|
| R1 | G0/0 | 203.0.113.1/30 | Default route toward 203.0.113.2 | Intended 1.1.1.1; not confirmed |
| R1 | G0/1 | 192.168.0.254/24 | — | Same router setting |
| Internet router | R1-facing interface | 203.0.113.2/30 | Not shown | Not shown |
| PC1 | FastEthernet0 | 192.168.0.1/24 | 192.168.0.254 | 1.1.1.1 |
| PC2 | FastEthernet0 | 192.168.0.2/24 | 192.168.0.254 | 1.1.1.1 |
| PC3 | FastEthernet0 | 192.168.0.3/24 | 192.168.0.254 | 1.1.1.1 |
| DNS server | Not shown | 1.1.1.1, per lab | Not shown | — |
| Simulated youtube.com | Not shown | Resolves to 172.217.6.78 | Not shown | — |

The objectives are to configure R1's default route, configure DNS on the PCs and R1, create local entries for R1 and all PCs, ping PC1 by name from R1, and inspect a PC1 domain-name ping in Simulation Mode.

## Default Route on R1

The first routing table shows a static default through the Internet router:

```text
S* 0.0.0.0/0 [1/0] via 203.0.113.2
```

The draft supplies the corresponding next-hop configuration:

```text
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

The screenshot then shows an additional command:

```text
ip route 0.0.0.0 0.0.0.0 g0/0
```

The final table includes both the next-hop path and an interface-only path through G0/0 for the default prefix. This is not evidence of a single cleaned-up default route. For this Ethernet link, the next-hop form identifies the adjacent router explicitly; the redundant interface-only route warrants review. No removal is claimed.

![R1 default routes](../Photos/Lab-38/02-r1-default-routes.png)

## Client DNS Configuration

Each PC's `ipconfig /all` output confirms its FastEthernet0 address, /24 mask, gateway 192.168.0.254, and DNS server 1.1.1.1. The zero addresses shown for other adapter entries are not the active FastEthernet0 configuration.

![Pc1 dns settings](../Photos/Lab-38/03-pc1-dns-settings.png)

![Pc2 dns settings](../Photos/Lab-38/04-pc2-dns-settings.png)

![Pc3 dns settings](../Photos/Lab-38/05-pc3-dns-settings.png)

These captures establish configured DNS settings on all three PCs. Only PC1 has a supplied external name-resolution test.

## Local Host Entries and Name-Based Ping on R1

R1's `show hosts` lists the following permanent entries:

| Name | Address | Captured flags |
|---|---|---|
| PC1 | 192.168.0.1 | perm, OK |
| PC2 | 192.168.0.2 | perm, OK |
| PC3 | 192.168.0.3 | perm, OK |

The corresponding commands from the draft are consistent with this table:

```text
ip host PC1 192.168.0.1
ip host PC2 192.168.0.2
ip host PC3 192.168.0.3
```

The first captured `ping PC1` succeeds on 4/5 requests. Subsequent captures show 5/5 replies, with a reported 7/8/9 ms minimum/average/maximum. R1 translates PC1 to 192.168.0.1 using the local mapping; this does not test external DNS.

![R1 host table and ping](../Photos/Lab-38/06-r1-host-table-and-ping.png)

Two objective gaps are visible:

- The host table contains PC1–PC3 but no R1 entry.
- `show hosts` reports **Name servers are 255.255.255.255**, not 1.1.1.1. Although the draft reports `ip name-server 1.1.1.1`, the supplied output does not verify that setting at the captured moment.

A reference completion sequence, not an observed configuration change, is:

```text
configure terminal
ip name-server 1.1.1.1
ip host R1 192.168.0.254
end
show hosts
```

## External Name Resolution from PC1

PC1 runs:

```text
ping youtube.com
```

The command resolves the name to **172.217.6.78**. The visible result is:

| Measurement | Captured result |
|---|---|
| Requests sent | 4 |
| Replies received | 2 |
| Requests lost | 2 (50% loss) |
| Reply times | 13 ms and 17 ms |
| Reply TTL | 126 |
| Minimum / average / maximum | 13 / 15 / 17 ms |

![Pc1 domain resolution and ping](../Photos/Lab-38/07-pc1-domain-resolution-and-ping.png)

This confirms name resolution and some ICMP connectivity within the simulation. It does not establish a loss-free final test or successful web access. A further ping command is partly visible, but its result is not supplied.

The supplied annotation attributes initial timeouts to ARP and DNS processing. That is a reported explanation, not a confirmed cause: no detailed event list or packet headers establish why those requests timed out.

## DNS and ICMP Flow

For an uncached lookup, the expected sequence is:

1. PC1 sends a DNS query to its configured resolver at 1.1.1.1 through its gateway.
2. R1 forwards the query toward the simulated Internet router using a matching route.
3. The DNS response supplies the address associated with youtube.com.
4. PC1 sends ICMP Echo Requests to that address and receives replies when the destination and return path are reachable.

This describes the expected process. The screenshot's arrows and ping output do not independently demonstrate the exact DNS query, response contents, cache state, transport ports, or ARP sequence. Packet-level Simulation Mode analysis remains pending evidence.

Local `ip host` entries on R1 are a separate mechanism. They resolve names for R1; creating them does not automatically publish DNS records to the PCs or make R1 their DNS server.

## Verification Summary

| Objective | Evidence-based status |
|---|---|
| Default route toward the Internet | Captured; final table also contains an interface-only default path |
| DNS server on PC1–PC3 | Confirmed as 1.1.1.1 on all three |
| DNS server on R1 | Draft reports it; captured host output does not confirm it |
| Local entries for R1 and PCs | PC1–PC3 confirmed; R1 entry pending |
| R1 pings PC1 by name | Confirmed, including 5/5 replies |
| PC1 resolves and pings youtube.com | Name resolves; 2/4 replies captured |
| Analyze DNS/ICMP packets in Simulation Mode | Annotated topology supplied; packet details pending |
| Saved project | `.pkt` not supplied |

Remaining checks are to confirm R1's resolver and self entry, review the extra default path, and capture DNS query/response details with a completed follow-up ping. These checks were not run for this publication.

## Lessons Learned

- Name resolution and IP connectivity require separate verification.
- A successful local hostname ping does not validate a router's external DNS settings.
- Client configuration confirms the intended resolver, while a name-based test demonstrates actual resolution.
- Partial ping success should be reported accurately; timeout causes need packet evidence.
- Routing-table output can reveal extra paths that a simplified configuration summary misses.

## Files

- [All seven original screenshots](../Photos/Lab-38/)
- Packet Tracer project: pending
