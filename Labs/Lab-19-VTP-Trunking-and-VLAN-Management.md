# Lab 19 - VTP, Trunking, and VLAN Management

## Overview

This lab uses three switches to examine VLAN Trunking Protocol (VTP) version 1, static trunks, Dynamic Trunking Protocol (DTP), and access-port assignments. VLANs 10, 20, and 30 are created on SW1 and appear on the other switches. SW2 then changes to transparent mode to create a local VLAN 40, while SW3 changes to client mode and rejects an attempt to create VLAN 50.

The walkthrough follows the actual command output, including the initial server roles of SW2 and SW3 and their later mode changes.

## Network Topology

![Three-switch topology with four VLANs and nine PCs](../Photos/Lab-19/01-network-topology.png)

Three Cisco 2960-24TT switches form a chain: SW1 G0/1 connects to SW2 G0/1, and SW2 G0/2 connects to SW3 G0/1. Nine PCs occupy four /26 subnets.

| VLAN | Subnet | Hosts and addresses |
| --- | --- | --- |
| 10 | 10.0.0.0/26 | PC1 .1, PC2 .2, PC5 .3 |
| 20 | 10.0.0.64/26 | PC8 .65, PC9 .66 |
| 30 | 10.0.0.128/26 | PC6 .129, PC7 .130 |
| 40 | 10.0.0.192/26 | PC3 .193, PC4 .194 |

All host address suffixes begin with `10.0.0`. This topology contains no router; the exercise documents Layer 2 VLAN management rather than inter-VLAN routing.

## 1. Configure Static Trunks and Disable DTP

Each inter-switch port is configured as a trunk with negotiation disabled:

```text
interface <inter-switch-port>
 switchport mode trunk
 switchport nonegotiate
```

Verification uses `show interfaces <port> switchport`. All four captured trunk endpoints show administrative and operational mode `trunk`, encapsulation `dot1q`, native VLAN 1, and `Negotiation of Trunking: Off`.

### SW1 G0/1

![SW1 G0/1 trunk with negotiation off](../Photos/Lab-19/02-sw1-trunk-dtp-off.png)

### SW2 G0/1

![SW2 G0/1 trunk with negotiation off](../Photos/Lab-19/03-sw2-g01-trunk.png)

### SW2 G0/2

![SW2 G0/2 trunk with negotiation off](../Photos/Lab-19/04-sw2-g02-trunk.png)

### SW3 G0/1

![SW3 G0/1 trunk with negotiation off](../Photos/Lab-19/05-sw3-trunk.png)

Static trunk mode sets the intended port behavior; `switchport nonegotiate` suppresses DTP negotiation. The captured trunks permit all VLANs.

## 2. Set the VTP Domain and Create VLANs on SW1

SW1 initially shows VTP version 1, server mode, revision 0, and no domain name. The following commands set the domain and create the three VLANs:

```text
vtp domain CCNA
vlan 10
vlan 20
vlan 30
```

![SW1 VTP domain CCNA and revision 3 after VLAN creation](../Photos/Lab-19/06-sw1-vtp-domain.png)

After the changes, SW1 shows domain `CCNA`, server mode, revision **3**, and eight existing VLANs. That count includes the five default VLANs plus VLANs 10, 20, and 30. The screenshots retain default names such as `VLAN0010`; custom VLAN names are not shown.

### Verify SW2

![SW2 receives VLANs 10, 20, and 30](../Photos/Lab-19/07-sw2-vlan-synchronization.png)

### Verify SW3

![SW3 receives VLANs 10, 20, and 30](../Photos/Lab-19/08-sw3-vlan-synchronization.png)

Both switches show domain `CCNA`, revision 3, and VLANs 10, 20, and 30 active in their databases. At this stage, **SW2 and SW3 are still VTP servers**. These captures document synchronization before the later transparent/client changes.

## 3. Change SW2 to Transparent Mode

```text
vtp mode transparent
vlan 40
```

![SW2 transparent mode and locally created VLAN 40](../Photos/Lab-19/09-sw2-transparent-vlan40.png)

SW2 shows transparent mode, domain `CCNA`, and revision 0. The status output with eight VLANs was captured before VLAN 40 was added; the subsequent VLAN table includes VLAN 40 as active alongside VLANs 10, 20, and 30.

### Check SW1 and SW3

![SW1 VLAN database without VLAN 40](../Photos/Lab-19/10-sw1-no-vlan40.png)

![SW3 VLAN database without VLAN 40](../Photos/Lab-19/11-sw3-no-vlan40.png)

Neither switch lists VLAN 40. This demonstrates that SW2's local VLAN creation in transparent mode was not advertised as a database change to the other switches. It does not mean transparent mode blocks all transit VLAN traffic or all VTP advertisements.

## 4. Change SW3 to Client Mode

```text
vtp mode client
vlan 50
```

![SW3 client mode rejects local VLAN 50 creation](../Photos/Lab-19/12-sw3-client-vlan50-rejected.png)

SW3 verifies client mode in domain `CCNA`, with revision 3. Its attempt to create VLAN 50 returns:

```text
VTP VLAN configuration not allowed when device is in CLIENT mode.
```

The rejected command demonstrates the local VLAN-database restriction in this VTP version 1 client. Assigning existing VLANs to access ports remains possible, as shown in the next step.

## 5. Assign Host-Facing Access Ports

VTP distributes VLAN database information; the host-facing port assignments are configured separately on each switch. The final tables show the following mappings:

| Switch | Port | Host | Access VLAN |
| --- | --- | --- | --- |
| SW1 | Fa0/1 | PC1 | 10 |
| SW1 | Fa0/2 | PC2 | 10 |
| SW1 | Fa0/3 | PC8 | 20 |
| SW2 | Fa0/1 | PC3 | 40 |
| SW2 | Fa0/2 | PC4 | 40 |
| SW3 | Fa0/1 | PC5 | 10 |
| SW3 | Fa0/2 | PC6 | 30 |
| SW3 | Fa0/3 | PC7 | 30 |
| SW3 | Fa0/4 | PC9 | 20 |

### SW1

![SW1 access assignments for VLANs 10 and 20](../Photos/Lab-19/13-sw1-access-ports.png)

### SW2

![SW2 Fa0/1 and Fa0/2 assigned to VLAN 40](../Photos/Lab-19/14-sw2-access-ports.png)

### SW3

![SW3 access assignments for VLANs 10, 20, and 30](../Photos/Lab-19/15-sw3-access-ports.png)

The configuration pattern is:

```text
interface <host-facing-port>
 switchport mode access
 switchport access vlan <vlan-id>
```

For example, SW2 uses Fa0/1 and Fa0/2 for VLAN 40. These assignments follow the screenshot output and topology, correcting the different port mappings in the supplied draft notes.

## 6. Verify Access Mode and Negotiation

```text
show interfaces fastEthernet0/1 switchport
```

![SW2 Fa0/1 static access mode, VLAN 40, and negotiation off](../Photos/Lab-19/16-sw2-access-dtp-verification.png)

The captured SW2 Fa0/1 output shows:

| Field | Result |
| --- | --- |
| Administrative Mode | static access |
| Operational Mode | static access |
| Negotiation of Trunking | Off |
| Access Mode VLAN | 40 (VLAN0040) |

This verifies the negotiation state of the displayed port. Equivalent detailed switchport output is not supplied for every host-facing port, so the same DTP result is not claimed for all of them.

## Verification Summary

| Check | Result |
| --- | --- |
| Four inter-switch port endpoints | Trunk mode, dot1q, negotiation off |
| SW1 domain and VLAN creation | CCNA, server, revision 3; VLANs 10/20/30 |
| Initial SW2 and SW3 synchronization | Same domain/revision; VLANs 10/20/30 active |
| SW2 transparent mode | Verified; VLAN 40 created locally |
| VLAN 40 on SW1/SW3 | Absent from both captured databases |
| SW3 client restriction | VLAN 50 creation rejected |
| Host VLAN membership | All nine host ports match the topology |
| Access-port negotiation | Off on captured SW2 Fa0/1 |

## Commands Practiced

```text
switchport mode trunk
switchport nonegotiate
vtp domain CCNA
vtp mode transparent
vtp mode client
vlan <vlan-id>
interface range <port-range>
switchport mode access
switchport access vlan <vlan-id>
show vtp status
show vlan brief
show interfaces <interface-id> switchport
```

## Key Takeaways

- VTP mode controls how a switch participates in VLAN-database management.
- The captures demonstrate server synchronization, local VLAN creation in transparent mode, and rejected local creation in client mode.
- VLAN database synchronization does not configure host access-port membership.
- Administrative mode, operational mode, and negotiation state are separate fields worth checking.
- Revision numbers and domain names help explain which stage of configuration a screenshot represents.

## Lab Status

**Trunk configuration, VTP mode behavior, and final host VLAN assignments documented with 16 screenshots.**

The captures verify the configuration exercises, including the expected rejection of VLAN 50 on the client. Host ping results and a saved Packet Tracer `.pkt` file are not supplied. Detailed access-port DTP verification is shown for SW2 Fa0/1 only.
