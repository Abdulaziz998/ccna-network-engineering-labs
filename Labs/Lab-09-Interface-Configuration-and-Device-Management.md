# Lab 09 - Interface Configuration & Device Management

## Overview

This Packet Tracer lab focused on managing router and switch interfaces in a single LAN. I configured device names and IPv4 addresses, practiced setting uplink speed and duplex, added connection labels, and disabled ports that were not in use.

The exercise helped me look beyond whether a cable was connected: I checked interface state, documented what each port connects to, and verified host communication with the router.

## Network Layout

The network uses one Cisco 2911 router, two Cisco 2960 switches, and four PCs in `172.16.0.0/16`.

```text
R1 G0/0 ── G0/1 SW1 G0/2 ── G0/1 SW2
                 │                  │
             PC1, PC2           PC3, PC4
```

| Connection | Port on first device | Port on second device |
| --- | --- | --- |
| R1 → SW1 | G0/0 | G0/1 |
| SW1 → SW2 | G0/2 | G0/1 |
| SW1 → PC1 | F0/1 | FastEthernet0 |
| SW1 → PC2 | F0/2 | FastEthernet0 |
| SW2 → PC3 | F0/1 | FastEthernet0 |
| SW2 → PC4 | F0/2 | FastEthernet0 |

The supplied screenshots below show the topology alongside the configuration work.

## Objectives

- Identify R1, SW1, and SW2 with hostnames.
- Configure the router address and host IPv4 settings.
- Practice manual speed and duplex configuration on infrastructure links.
- Label switch interfaces with the devices they connect to.
- Verify interface state and disable unused ports.
- Check host connectivity using ping.

## Addressing Plan

All devices listed below use subnet mask `255.255.0.0` (/16). The PCs use `172.16.255.254` as their default gateway.

| Device | Interface | IPv4 address |
| --- | --- | --- |
| R1 | G0/0 | 172.16.255.254 |
| PC1 | FastEthernet0 | 172.16.0.1 |
| PC2 | FastEthernet0 | 172.16.0.2 |
| PC3 | FastEthernet0 | 172.16.0.3 |
| PC4 | FastEthernet0 | 172.16.0.4 |

## 1. Assign Device Names

I entered global configuration mode and set the hostname on each network device. For R1:

```text
enable
configure terminal
hostname R1
```

The corresponding hostname commands on the switches were `hostname SW1` and `hostname SW2`.

![R1 hostname configuration](../Photos/Lab-09/01-r1-hostname.png)

![SW1 hostname configuration](../Photos/Lab-09/02-sw1-hostname.png)

![SW2 hostname configuration](../Photos/Lab-09/03-sw2-hostname.png)

The device name in the prompt helps keep track of which router or switch is being changed.

## 2. Configure the Router's LAN Interface

R1's G0/0 interface provides the gateway address for the LAN.

```text
interface gigabitEthernet0/0
 ip address 172.16.255.254 255.255.0.0
 no shutdown
 do show ip interface brief
```

![R1 IPv4 configuration and interface summary](../Photos/Lab-09/04-router-ip-configuration.png)

The summary shows G0/0 with the correct address and an `up/up` state. R1's unused G0/1 and G0/2 interfaces remain unassigned and administratively down.

## 3. Configure and Check the PCs

I assigned the addresses from the plan and checked them with `ipconfig`.

### PC1

![PC1 IPv4 settings and replies from LAN devices](../Photos/Lab-09/05-pc1-address-and-replies.png)

PC1 shows `172.16.0.1/16` and gateway `172.16.255.254`. Its screenshot contains a ping to `172.16.0.0`, followed by replies from several LAN devices, including R1.

`172.16.0.0` is the subnet's network address, not the gateway's host address. These are the replies shown by Packet Tracer in this capture; a targeted gateway check uses:

```text
ping 172.16.255.254
```

### PC2

![PC2 address and gateway ping](../Photos/Lab-09/06-pc2-gateway-test.png)

PC2 uses `172.16.0.2/16`. Its ping to `172.16.255.254` returned four replies with 0% packet loss.

### PC3

![PC3 address and gateway ping](../Photos/Lab-09/07-pc3-gateway-test.png)

PC3 uses `172.16.0.3/16`. Its gateway test returned four replies with 0% packet loss.

### PC4

![PC4 address and gateway ping](../Photos/Lab-09/08-pc4-gateway-test.png)

PC4 uses `172.16.0.4/16`. Its gateway test also returned four replies with 0% packet loss.

## 4. Use the Correct Interface Verification Commands

On R1, I used:

```text
show ip interface brief
```

![Router verification and corrected commands](../Photos/Lab-09/09-router-interface-verification.png)

The screenshot includes unsuccessful attempts to use `show interfaces status` and `ip int br` on this router. The successful command was `show ip int br`, an abbreviation of `show ip interface brief`.

On the switches, `show interfaces status` provides a port summary with connection state, descriptions, VLAN, duplex, and speed. From configuration mode, I used the `do` prefix to run show commands.

## 5. Practice Speed and Duplex Settings

The lab called for manual settings on links between network devices. The visible switch commands set the uplink speed to 1000 Mbps and duplex to full.

On SW1:

```text
interface gigabitEthernet0/1
 speed 1000
 duplex full
interface gigabitEthernet0/2
 speed 1000
 duplex full
```

![SW1 speed and duplex commands](../Photos/Lab-09/10-sw1-speed-and-duplex.png)

SW1 first rejected `interface g0/0`; its GigabitEthernet ports are G0/1 and G0/2. The capture also shows G0/2 going down during the changes.

On SW2:

```text
interface gigabitEthernet0/1
 speed 1000
 duplex full
 do show interfaces status
```

![SW2 settings and subsequent connected uplink states](../Photos/Lab-09/11-uplink-verification.png)

The later summaries show the uplinks connected, and SW2 reports its G0/1 link returning to `up`. The screenshots document manual commands on both switches; a corresponding speed/duplex command on R1 is not shown.

## 6. Label the Switch Connections

Interface descriptions record what is attached to each port. The final switch summaries show these labels:

| Switch | Interface | Connected device |
| --- | --- | --- |
| SW1 | F0/1 | PC1 |
| SW1 | F0/2 | PC2 |
| SW1 | G0/1 | R1 |
| SW1 | G0/2 | SW2 |
| SW2 | F0/1 | PC3 |
| SW2 | F0/2 | PC4 |
| SW2 | G0/1 | SW1 |

For example, SW1's link to SW2 is labeled with:

```text
interface gigabitEthernet0/2
 description SW2
```

![Switch descriptions matched to the connected devices](../Photos/Lab-09/12-interface-descriptions.png)

An earlier capture labeled SW1 G0/2 as `pc2`; the later output shows it corrected to `SW2`. Checking labels against the topology helps avoid confusing an uplink with a host port.

## 7. Disable Unused Ports

The final switch output shows unused interfaces in the `disabled` state while the ports used by the topology remain connected.

![Unused ports disabled on SW1 and SW2](../Photos/Lab-09/13-unused-ports-disabled.png)

| Device | Unused interfaces shown disabled |
| --- | --- |
| SW1 | F0/3–F0/24 |
| SW2 | F0/3–F0/24 and G0/2 |

The following example applies `shutdown` to the unused FastEthernet ports on either switch:

```text
interface range fastEthernet0/3 - 24
 shutdown
```

SW2's additional unused port can be disabled with:

```text
interface gigabitEthernet0/2
 shutdown
```

These command examples correspond to the disabled states in the screenshots; the captures show the verification output rather than the original shutdown commands. Disabling an unused port prevents it from carrying traffic until it is enabled again.

## Verification Summary

- R1 G0/0 has the intended IPv4 address and shows `up/up`.
- All four PCs display the planned addresses and gateway.
- PC2, PC3, and PC4 each show four successful gateway replies with no loss.
- PC1 shows replies from LAN devices, including the router, during the network-address ping described above.
- The later switch summaries show connected uplinks, connection descriptions, and disabled unused ports.

The gateway ping captures precede the speed/duplex screenshots in this writeup. A separate final ping after all interface changes is not included.

## Commands Practiced

| Command | Purpose |
| --- | --- |
| `hostname` | Set the device name |
| `interface` | Select a port |
| `ip address` | Assign the router's address and subnet mask |
| `no shutdown` | Enable an interface |
| `speed 1000` | Set the interface speed in this lab |
| `duplex full` | Set full-duplex operation |
| `description` | Label a connection |
| `show interfaces status` | Review switch ports |
| `show ip interface brief` | Check IP addresses and interface state |
| `shutdown` | Disable an interface administratively |
| `ipconfig` | Inspect PC addressing |
| `ping` | Check IP reachability |

## What I Learned

This exercise showed me how interface management supports everyday troubleshooting. A useful port description identifies the connection, a status check shows whether the link is working, and disabling unused ports makes the intended layout clearer.

I also learned to check the device and interface numbering before entering commands. The router and switches did not accept every command in the same way, and correcting the interface name or adding the missing `show` keyword resolved the errors shown in the captures.

## Lab Status

✅ **Lab 09 documented — interface configuration, port management, and the shown connectivity checks completed.**

All 13 screenshots are included. The Packet Tracer `.pkt` file is pending.

**Skills practiced:** Cisco IOS navigation, IPv4 addressing, interface descriptions, speed and duplex settings, port shutdown, and interface verification.

**Next topic:** Ethernet LAN switching fundamentals.
