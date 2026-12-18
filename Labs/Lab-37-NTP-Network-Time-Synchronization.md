# Lab 37 — NTP: Network Time Synchronization

## Overview

This Packet Tracer lab configures software clocks, local time display, and a hierarchy of NTP servers and clients. R1 selects the simulated upstream server at 1.1.1.1; R2 and R3 select R1 through its physical interface addresses. The exercise also introduces a local master fallback, shared-key authentication, and hardware calendar updates.

**Evidence status:** The screenshots show selected NTP associations on all three routers and explicitly identify NTP as R3's time source. R1/R2 use EST; R3 still displays UTC. Authentication enforcement, some device configurations, and hardware calendar behavior remain pending verification. This writeup uses the supplied material only; no live tests were performed.

## Topology and Objectives

![Network topology](../Photos/Lab-37/01-network-topology.png)

The lab states that routing is preconfigured: a default route on R1 and OSPF on the routers. Routing operation is not separately tested in the supplied captures. Devices include R1–R3, an Internet router, and SRV1.

| Link | First endpoint | Second endpoint | Network |
|---|---|---|---|
| R1–Internet | R1 G0/0: 203.0.113.1 | Internet router: 203.0.113.2 | 203.0.113.0/30 |
| R1–R2 | R1 G0/1: 192.168.12.1 | R2 G0/0: 192.168.12.2 | 192.168.12.0/30 |
| R1–R3 | R1 G0/2: 192.168.13.1 | R3 G0/0: 192.168.13.2 | 192.168.13.0/30 |
| R2–R3 | R2 G0/1: 192.168.23.1 | R3 G0/1: 192.168.23.2 | 192.168.23.0/30 |

The exercise assigns **1.1.1.1 as a simulated NTP server**. This is not evidence of a real public NTP service or its reference-clock hardware.

Objectives:

1. Set the three software clocks to 12:00:00 UTC on December 30, 2020.
2. Configure the local time zone.
3. Synchronize R1 to 1.1.1.1 and identify the stratum levels.
4. Configure `ntp master 8` on R1 and synchronize R2/R3 to R1 with authentication.
5. Configure NTP hardware calendar updates.

## Software Clock and Time Zone

`clock set` is a privileged EXEC command. The successful R3 sequence is:

```text
R3#clock set 12:00:00 Dec 30 2020
R3#show clock
```

R1 displays `12:00:16.967 UTC Wed Dec 30 2020`; R3 shows approximately 12:00:04 UTC after its manual setting. An initial R2 UTC clock capture was not supplied.

![R1 utc clock](../Photos/Lab-37/02-r1-utc-clock.png)

![R3 manual clock](../Photos/Lab-37/03-r3-manual-clock.png)

R1 and R2 visibly configure the following fixed offset:

```text
configure terminal
clock timezone EST -5
end
show clock
```

![R1 est timezone](../Photos/Lab-37/04-r1-est-timezone.png)

![R2 est timezone](../Photos/Lab-37/05-r2-est-timezone.png)

This documents the lab's chosen EST setting, not a verified match to the operator's location. Time-zone configuration changes local display; it does not change the NTP time reference. A fixed offset alone does not configure daylight-saving transitions.

R3's later output remains UTC. Its attempt to run `clock set` directly at the configuration prompt fails, and `show cl` is ambiguous. Use the correct command mode and the full `show clock` command.

![R3 utc and command mode](../Photos/Lab-37/06-r3-utc-and-command-mode.png)

## R1 Upstream Synchronization and Local Master

The draft identifies this upstream configuration, and the association output confirms a configured, selected server at 1.1.1.1:

```text
ntp server 1.1.1.1
ntp master 8
```

`ntp master 8` is visibly entered. The resulting association table contains both the upstream server and a local reference:

| Association | Reference | Peer stratum | Selection | Reach |
|---|---|---|---|---|
| 1.1.1.1 | 127.127.1.1 | 1 | `*~`: system peer, configured | 377 |
| 127.127.1.1 | .LOCL. | 7 | `~`: configured, not system peer | 3 |

![R1 upstream and local master](../Photos/Lab-37/07-r1-upstream-and-local-master.png)

![R1 association detail capture](../Photos/Lab-37/08-r1-association-detail-capture.png)

The `st` column describes the **peer**, not the observing router. The upstream server is stratum 1, so synchronized R1 is stratum 2; the downstream captures also show R1 advertising stratum 2. Configuring a local master does not force R1 to abandon the selected upstream server.

The local reference entry at stratum 7 supports the configured master level of 8 when that reference is selected. It does not mean R1 is currently serving stratum 7 or 8. An upstream-loss test was not supplied, so fallback operation remains unverified.

## R2 and R3 Synchronization

R2 selects **192.168.12.1**, R1's interface facing R2. The captured association shows reference 1.1.1.1, peer stratum 2, `*~`, and reach 377. R2's displayed time is `20:30:55.742 EST Tue Dec 29 2020` at that capture.

![R2 selected ntp server](../Photos/Lab-37/09-r2-selected-ntp-server.png)

R3 selects **192.168.13.1**, R1's interface facing R3. The screenshot shows these configuration commands:

```text
ntp authentication-key 1 md5 CCNA
ntp trusted-key 1
ntp server 192.168.13.1 key 1
ntp update-calendar
```

`CCNA` is the supplied lab demonstration key. These lines are an excerpt of captured configuration, not proof of a complete authentication setup on every router.

R3's association progresses from a configured entry without `*` to `*~`, with peer stratum 2 and reach 37. The final clock detail states **Time source is NTP**, while the display remains UTC.

![R3 key configuration and ntp clock](../Photos/Lab-37/10-r3-key-configuration-and-ntp-clock.png)

### Stratum interpretation

| Device or condition | Stratum | Evidence |
|---|---|---|
| Simulated server 1.1.1.1 | 1 | R1 association table |
| R1 using that server | 2 | R2/R3 association tables show R1 at stratum 2 |
| R2/R3 using R1 | Expected 3 | Derived from selected peer stratum 2; local `show ntp status` not supplied |
| R1 using its configured local master fallback | Intended 8 | `ntp master 8` captured; fallback not tested |
| Clients using R1 during that fallback | Expected 9 | Conditional expectation, not an observed result |

Stratum represents distance from a reference clock, not authentication strength or a guarantee of accuracy. The captures were taken at different times; they are not a simultaneous comparison of clock accuracy.

## Authentication and Calendar Verification Limits

The draft reports shared-key configuration across R1–R3, but only R3's key, trusted-key, and keyed server commands are visible. The supplied screenshots do not show `ntp authenticate` or the matching configuration on R1/R2. A selected association alone does not prove that authentication is enforced.

For a complete authentication review, confirm matching key definitions, trusted keys, `ntp authenticate`, and keyed client server associations in the relevant running configurations. Verification of authenticated acceptance and rejection of an incorrect key is pending; no such result is claimed here.

R3 visibly enters `ntp update-calendar`. Equivalent configuration on R1/R2 is reported in the draft but lacks screenshot evidence. The lab explicitly notes that the hardware calendar cannot be viewed in Packet Tracer. Configuration acceptance is therefore distinct from verified calendar updates or persistence after reboot.

The lab also states that `ntp source` is unavailable in this Packet Tracer exercise, so clients use R1's physical interface addresses.

## Reading the Association Table

| Field | Interpretation |
|---|---|
| `*` | Current system peer |
| `~` | Configured association; alone, it does not prove synchronization |
| `st` | Remote peer's stratum |
| `poll` | Poll interval displayed in seconds in these IOS tables, such as 16 or 32 |
| `reach` | Octal register of recent successful exchanges; 377 indicates eight successes |
| `offset` | Estimated clock difference; a displayed zero is not proof of real-world precision |

R3's reach 37 indicates a partially populated success history rather than eight successful exchanges. A reach value of zero would require investigation; it does not by itself identify the cause.

## Verification Summary

| Requirement | Status from supplied evidence |
|---|---|
| Initial manual clocks | R1 UTC display and R3 setting captured; R2 initial setting pending evidence |
| Time zones | EST confirmed on R1/R2; R3 still UTC |
| R1 upstream NTP | Selected stratum-1 server confirmed |
| Local master | Configuration confirmed; fallback test pending |
| R2/R3 use R1 | Selected associations confirmed; R3 explicitly reports NTP time source |
| Authentication | R3 key configuration captured; complete enforcement verification pending |
| Calendar updates | R3 command captured; R1/R2 evidence and actual calendar behavior pending |
| Saved project | `.pkt` not supplied |

Useful follow-up commands are `show clock detail`, `show ntp associations`, `show ntp status` where supported, and `show running-config`. These are reference checks, not additional tests performed for this publication.

## Lessons Learned

- Manual clock setting, time-zone display, and NTP synchronization are separate operations.
- A configured server becomes an observed time source when the selection and clock-status evidence support it.
- The association table reports the server's stratum; clients normally operate one level below that source.
- Local-master configuration can coexist with an upstream association; the selected source determines the active hierarchy.
- Authentication configuration and successful synchronization must be verified separately.
- Simulator limitations should be recorded without claiming hardware behavior that was not tested.

## Files

- [All ten original screenshots](../Photos/Lab-37/)
- Packet Tracer project: pending
