# Lab 40 — SNMP Fundamentals, MIB Queries, and Remote Device Management

## Overview

This Packet Tracer lab uses PC1 as an SNMP manager and R1 as the managed agent. The MIB Browser retrieves uptime, hostname, interface count, and interface descriptions. A Set operation changes the router's name from R1 to Router1, with the changed name subsequently visible in the CLI.

**Evidence status:** The supplied screenshots support the core Get and hostname-change objectives and confirm both configured communities. They do not show the browser's advanced community/version settings, a separate post-change Get, or persistence after saving and rebooting. No live device tests were run for this publication.

## Topology and Objectives

![Network topology](../Photos/Lab-40/01-network-topology.png)

| Device | Interface / connection | Address | Role |
|---|---|---|---|
| R1 | G0/0 to SW1 | 192.168.1.254/24 | Cisco 2911; SNMP agent |
| PC1 | LAN connection through SW1 | 192.168.1.1/24 | SNMP manager using MIB Browser |
| SW1 | Layer 2 switching | Management address not shown | Cisco 2960-24TT; connects PC1 and R1 |

The exercise asks for read-only and read/write communities, Get queries for uptime/name/interface inventory, exploration of available MIB objects, and a Set operation to change the hostname. The topology explicitly notes limited SNMP functionality in Packet Tracer.

## Community Configuration

The router's running-configuration excerpt confirms:

```text
snmp-server community Cisco1 RO
snmp-server community Cisco2 RW
```

| Community | Configured permission | Intended use |
|---|---|---|
| Cisco1 | Read-only | Retrieve supported information |
| Cisco2 | Read/write | Retrieve information and modify writable objects |

These are the supplied demonstration community strings. The draft identifies Cisco2 for the Set operation, but the browser's Advanced settings are not captured. Successful operations and the router configuration are visible; the exact browser version/community selections and rejection of a Set using the read-only community are not independently demonstrated.

The final CLI screenshot, included below, contains both the community configuration and the new hostname.

## Get Queries and Captured Results

All browser captures target **192.168.1.254**.

| Object | OID | Captured result | Displayed type |
|---|---|---|---|
| sysUpTime.0 | 1.3.6.1.2.1.1.3.0 | 10 hours 28 minutes 13 seconds | TimeTicks |
| sysName.0 | 1.3.6.1.2.1.1.5.0 | R1 | OctetString |
| ifNumber.0 | 1.3.6.1.2.1.2.1.0 | 4 | Integer |
| ifDescr instances | 1.3.6.1.2.1.2.2.1.2.1 through .2.4 | Four interface descriptions | OctetString |

### Uptime

The sysUpTime Get returns **10 hours, 28 minutes, 13 seconds**. This object measures time since the network-management portion of the system was last reinitialized; it should not automatically be treated as proof of the physical device's last power-on time.

![Sysuptime get](../Photos/Lab-40/02-sysuptime-get.png)

![Sysuptime annotated](../Photos/Lab-40/03-sysuptime-annotated.png)

Both supplied uptime images show the same value. They document the displayed result, not two measured intervals.

### Hostname

The sysName Get returns **R1**.

![Sysname get](../Photos/Lab-40/04-sysname-get.png)

The caption embedded above this screenshot discusses four interfaces, but the actual result is the hostname. Interface count is established by the next capture.

### Interface count

The ifNumber Get returns **4**.

![Ifnumber get](../Photos/Lab-40/05-ifnumber-get.png)

This counts interfaces represented by the agent, including logical interfaces. It does not mean four physical ports are connected or operational.

### Interface descriptions

The result table lists:

| Instance OID | Interface description |
|---|---|
| 1.3.6.1.2.1.2.2.1.2.1 | Vlan1 |
| 1.3.6.1.2.1.2.2.1.2.2 | GigabitEthernet0/0 |
| 1.3.6.1.2.1.2.2.1.2.3 | GigabitEthernet0/1 |
| 1.3.6.1.2.1.2.2.1.2.4 | GigabitEthernet0/2 |

![Interface description results](../Photos/Lab-40/06-interface-description-results.png)

The four descriptions agree with ifNumber. Although the selected tree node and input field show **ifType** (`1.3.6.1.2.1.2.2.1.3`), the displayed result rows are **ifDescr** instances (`...2.2.1.2.<index>`) containing strings. This capture supports the interface names, not a successful interface-type query. It does not reveal why the selected node and result table differ.

The tree also exposes system, interfaces, IP, OSPF, and RIP2 categories. Their presence in the browser is not proof that every object is supported or was successfully queried.

## Set Operation: R1 to Router1

The supplied Set dialog uses:

| Field | Value |
|---|---|
| Target address | 192.168.1.254 |
| Object | sysName.0 |
| OID | 1.3.6.1.2.1.1.5.0 |
| Operation | Set |
| Data type | OctetString |
| New value | Router1 |

![Sysname set router1](../Photos/Lab-40/07-sysname-set-router1.png)

The result table also displays Router1. The next screenshot independently shows `Router1 con0 is now available` and a `Router1>` prompt, supporting the hostname change on the device.

![Communities and cli hostname](../Photos/Lab-40/08-communities-and-cli-hostname.png)

The draft reports a separate follow-up Get, but no separate Get capture showing Router1 is supplied. The visible Set result and changed CLI prompt are the evidence used here. Saving the change to startup configuration and retaining it after reboot were not demonstrated.

## Concepts Practiced

- **Manager:** PC1 initiates management requests through the MIB Browser.
- **Agent:** R1 responds with supported management information and accepts permitted changes.
- **MIB:** Defines managed objects and their organization, syntax, and meaning.
- **OID:** Identifies an object or instance, such as the scalar sysName.0 or an indexed ifDescr row.
- **Get:** Retrieves a value.
- **Set:** Changes a supported writable value when access permits it.

Read/write permission does not make every MIB object writable. The demonstrated change is specifically sysName. Traps, Informs, and SNMPv3 configuration were not part of the captured work.

## Verification Summary

| Objective | Evidence-based result |
|---|---|
| Configure Cisco1 RO and Cisco2 RW | Confirmed in running-configuration excerpt |
| Retrieve uptime | Confirmed: 10h 28m 13s |
| Retrieve original hostname | Confirmed: R1 |
| Count interfaces | Confirmed: 4 |
| Identify interfaces | Confirmed: Vlan1 and G0/0–G0/2 |
| Query interface types or other additional values | Not demonstrated by the supplied result rows |
| Change hostname using Set | Set capture and subsequent Router1 CLI prompt support completion |
| Verify browser credentials/version and RO write denial | Pending; settings and negative test not supplied |
| Separate post-change Get and saved persistence | Pending evidence |
| Saved Packet Tracer project | `.pkt` not supplied |

Useful reference checks include reviewing `show running-config | section snmp`, querying sysName.0 again, and inspecting `show running-config | include hostname`. These checks were not newly executed for this publication.

## Lessons Learned

- Match the result OID and data type to the claimed query, rather than relying only on the highlighted MIB node or screenshot caption.
- Interface inventory can include logical interfaces and does not establish link status.
- An SNMP Set can modify device configuration; access permissions matter separately from basic reachability.
- A changed CLI prompt corroborates a hostname change, while saved persistence needs separate evidence.
- Simulator support and browser settings should be documented without assuming unshown operations succeeded.

## Files

- [All eight original screenshots](../Photos/Lab-40/)
- Packet Tracer project: pending
