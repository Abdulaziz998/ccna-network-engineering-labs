# Lab 35 — Extended ACLs: Destination and Port-Based Filtering

## Overview

This lab uses extended IPv4 ACLs to restrict a particular destination host and selected server services while permitting other traffic. The topology is the same as Lab 34, but the policies are different: the rules now match source, destination, and protocol or destination port.

The eight screenshots document three ACLs and changes to their interface bindings on R1. They do not contain traffic tests, service results, or ACL hit counts. The DNS rule shown blocks UDP port 53 only; a TCP port 53 deny is still needed to cover conventional DNS over both transports.

## Topology and Policies

![Two PC LANs and two server LANs connected through R1 and R2](../Photos/Lab-35/01-network-topology.png)

| Segment | Devices / addresses | Gateway |
| --- | --- | --- |
| 172.16.1.0/24 | PC1: 172.16.1.1; PC2: 172.16.1.2 | R1 G0/0: 172.16.1.254 |
| 172.16.2.0/24 | PC3: 172.16.2.1; PC4: 172.16.2.2 | R1 G0/1: 172.16.2.254 |
| 192.168.1.0/24 | SRV1: 192.168.1.100 | R2 G0/0: 192.168.1.254 |
| 192.168.2.0/24 | SRV2: 192.168.2.100 | R2 G0/1: 192.168.2.254 |
| 203.0.113.0/30 | R1 S0/0/0: .1; R2 S0/0/0: .2 | Router transit link |

The diagram supplies these addressing values. Routing and service availability must be verified before evaluating ACL behavior; this screenshot set does not establish current OSPF state or server service configuration. Do not assume Lab 34's broader restrictions remain appropriate for these new policies.

| Source | Destination | Required restriction |
| --- | --- | --- |
| 172.16.2.0/24 | PC1 — 172.16.1.1 | Block IPv4 packets |
| 172.16.1.0/24 | SRV1 — 192.168.1.100 | Block DNS |
| 172.16.2.0/24 | SRV2 — 192.168.2.100 | Block HTTP and HTTPS, TCP 80/443 in this lab |

## 1. Block LAN 2 Traffic to PC1

The captured ACL is:

```ios
ip access-list extended block_pc1
 10 deny ip 172.16.2.0 0.0.0.255 host 172.16.1.1
 20 permit ip any any
```

It blocks packets from the second PC LAN specifically to PC1, rather than blocking that LAN from every routed destination. The first capture applies it **inbound on G0/1**, where traffic from PC3/PC4 enters R1.

![PC1 destination ACL initially applied inbound on G0/1](../Photos/Lab-35/02-pc1-block-acl-and-inbound-binding.png)

The next interface output confirms G0/1 is up/up at `172.16.2.254/24`, with `block_pc1` inbound and no outbound ACL.

![G0/1 confirms block_pc1 as its inbound ACL](../Photos/Lab-35/03-g01-inbound-pc1-block.png)

The ACL is stateless. Although it does not directly deny packets sent from PC1 to LAN 2, replies from LAN 2 to PC1 match the deny. It therefore does not guarantee working PC1-initiated sessions in the reverse direction.

## 2. Block DNS to SRV1

The captured name and entries are:

```ios
ip access-list extended Block_DNS_SRV1
 10 deny udp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq domain
 20 permit ip any any
```

![DNS ACL denies UDP destination port 53](../Photos/Lab-35/04-dns-udp-acl.png)

`domain` is the port-53 alias. Because the port condition follows the destination host, it matches the **destination** port. The rule leaves other protocols and ports to the later permit.

The command history applies `Block_DNS_SRV1` inbound on G0/0. The following output confirms that binding and shows G0/0 up/up at `172.16.1.254/24`, with no outbound ACL at this stage.

![G0/0 confirms Block_DNS_SRV1 inbound](../Photos/Lab-35/05-g00-inbound-dns-binding.png)

DNS uses both UDP and TCP. The displayed UDP deny does not block TCP DNS, which matches `permit ip any any`. A complete conventional DNS restriction to this server should deny both destination UDP/53 and TCP/53. See [RFC 7766: DNS Transport over TCP](https://www.rfc-editor.org/rfc/rfc7766.html).

## 3. Block HTTP and HTTPS to SRV2

The ACL's actual captured name is **`Bock_HTTP_HTTPS_SRV2`**, missing the letter “l” in “Block.” The name is used consistently in the visible definition and binding; spelling alone does not invalidate the ACL.

```ios
ip access-list extended Bock_HTTP_HTTPS_SRV2
 10 deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq www
 20 deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq 443
 30 permit ip any any
```

![Web ACL and its application inbound on G0/1](../Photos/Lab-35/06-web-acl-and-g01-replacement.png)

`www` means TCP port 80. The second entry matches TCP port 443. These rules implement the lab's conventional HTTP/HTTPS port policy, not inspection of application contents or every possible web transport.

The command `ip access-group Bock_HTTP_HTTPS_SRV2 in` replaces the earlier `block_pc1` inbound binding on G0/1. IOS permits one IPv4 interface ACL per direction, so two separate inbound access-group commands do not stack the ACLs. See [Cisco's IP ACL overview](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec-access-list-ov-0.html).

![G0/1 confirms the web ACL is now inbound](../Photos/Lab-35/07-g01-inbound-web-binding.png)

The previous `block_pc1` ACL still exists, but existence alone does not mean it filters traffic at its former location.

## 4. Later Binding: PC1 Filter Outbound

The last capture shows:

```text
Outgoing access list is block_pc1
Inbound access list is Block_DNS_SRV1
```

![Later output showing outbound PC1 filtering and inbound DNS filtering](../Photos/Lab-35/08-outbound-pc1-and-inbound-dns-bindings.png)

This is consistent with moving `block_pc1` to **G0/0 outbound**, toward PC1's LAN, while keeping the DNS ACL inbound on G0/0. However, the interface heading and command are cropped, so the image does not independently identify that interface. A complete G0/0 interface capture is needed to confirm the final placement.

The intended final bindings are compatible:

| Interface | Inbound ACL | Outbound ACL |
| --- | --- | --- |
| R1 G0/0 | Block_DNS_SRV1 | block_pc1 |
| R1 G0/1 | Bock_HTTP_HTTPS_SRV2 | None required by these policies |

Traffic from LAN 2 to PC1 enters G0/1, passes the web ACL's final permit, then is denied by `block_pc1` as it leaves G0/0. Traffic from LAN 2 to SRV2's TCP 80/443 is denied immediately on entry to G0/1.

This split placement preserves separate ACLs without competing for the same interface direction. Combining LAN 2's host and web restrictions into one inbound G0/1 ACL would also be valid, but is not the arrangement indicated by the final capture.

## 5. Reference Completion Commands

These commands are a proposed completion of the captured setup, not changes applied to Packet Tracer. Preserve the ACL names exactly. Insert the TCP DNS deny **before** the existing sequence-20 permit:

```ios
configure terminal
ip access-list extended Block_DNS_SRV1
 15 deny tcp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq 53
exit
interface GigabitEthernet0/0
 ip access-group Block_DNS_SRV1 in
 ip access-group block_pc1 out
exit
interface GigabitEthernet0/1
 ip access-group Bock_HTTP_HTTPS_SRV2 in
end
```

If ACLs from a previous exercise remain attached elsewhere, review their effects against this lab's requirements. A new permissive entry in these ACLs cannot override a deny encountered on another interface.

## 6. Verification Plan

Run these checks on R1:

```ios
show ip access-lists
show ip interface GigabitEthernet0/0
show ip interface GigabitEthernet0/1
show ip route
```

Use complete interface output to confirm the final bindings. Compare ACL counters before and after tests where supported. The supplied screenshots contain no traffic results or visible matching-packet counts.

| Test | Expected result from the completed ACL design |
| --- | --- |
| PC3/PC4 → PC1, ping | Deny |
| PC3/PC4 → PC2, ping | Permit |
| PC1/PC2 → SRV1, UDP and TCP DNS | Deny |
| PC1/PC2 → SRV1, ping | Permit |
| PC3/PC4 → SRV1, DNS | Permit |
| PC3/PC4 → SRV2, HTTP and HTTPS | Deny |
| PC3/PC4 → SRV2, ping | Permit |
| PC1/PC2 → SRV2, HTTP and HTTPS | Permit |

These are expected ACL decisions, not verified end-to-end outcomes. First establish routing, correct gateways, and active server services. For DNS, query an existing lab record using **SRV1 as the resolver**; merely running `nslookup 192.168.1.100` does not select that address as the DNS server. Verify the resolver configuration or use the simulator's supported explicit-server syntax. Test TCP DNS separately where the simulator supports it.

For web tests, use `http://192.168.2.100` and `https://192.168.2.100` so a DNS failure does not obscure the web policy. Ping tests ICMP, so successful ping does not prove DNS or web access. Failed service access alone also does not prove ACL enforcement; pair it with permitted-source controls and matching counters or simulation evidence.

## Lessons Learned

- Extended ACLs can match a subnet source, a single destination, and a protocol or port in the same rule.
- One ACL per interface direction means a new binding replaces the old binding rather than adding another filter in that direction.
- Inbound filtering near the source is useful, but an outbound destination-facing filter can also implement a specific policy correctly.
- ACLs process entries in order. A deny added after `permit ip any any` will never match.
- `host` means an exact address match; `0.0.0.255` is a /24 wildcard; `any` corresponds to address `0.0.0.0` with wildcard `255.255.255.255`.
- Configuration evidence and service-level verification are separate. This lab captures the former, with the latter still pending.

## Lab Status

**Verified:** all three ACL definitions, the initial G0/1 PC1-filter binding, G0/0 inbound DNS filtering, and the replacement G0/1 inbound web binding. The final cropped output also shows an outbound PC1 ACL alongside the inbound DNS ACL.

**Pending:** full confirmation of the final G0/0 binding, a TCP DNS deny, routing/service checks, and permitted/denied traffic tests. All eight original screenshots are included; the saved Packet Tracer `.pkt` file has not been supplied.
