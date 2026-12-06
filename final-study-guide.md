# NET-150 Final Exam Study Guide

## OSI Model (Layers 1–4)

Memory trick (top to bottom): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

| # | Layer | PDU | Address used | Job | Devices / examples |
|---|---|---|---|---|---|
| 7 | Application | Data | — | Services the user's apps talk to | HTTP, DNS, DHCP |
| 6 | Presentation | Data | — | Formatting, encryption, compression | TLS, JPEG |
| 5 | Session | Data | — | Opens, manages and closes sessions | NetBIOS, RPC |
| 4 | **Transport** | **Segment** | **Port number** | End-to-end delivery, reliability | TCP, UDP |
| 3 | **Network** | **Packet** | **IP address** | Logical addressing, routing between networks | Router, multilayer switch |
| 2 | **Data Link** | **Frame** | **MAC address** | Delivery inside one network (LAN) | Switch, NIC, bridge, AP |
| 1 | **Physical** | **Bits** | — | Signals on the wire or in the air | Hub, cables, repeater |

**TCP vs UDP (Layer 4)**
- **TCP**: connection-oriented, reliable, 3-way handshake (SYN → SYN-ACK → ACK), resends lost data. Web, email, SSH.
- **UDP**: connectionless, no guarantee, faster. DNS lookups, DHCP, streaming, VoIP.

---

## Network Devices

| Device | OSI layer | What it does | Configuration needed |
|---|---|---|---|
| **Hub** | 1 | Repeats every bit out every port. One collision domain, one broadcast domain. | None (no intelligence) |
| **Switch** | 2 | Forwards frames by MAC address using a MAC address table. Each port is its own collision domain. | Works out of the box. Optional: VLANs, trunk/access ports, port security, management IP |
| **Multilayer switch** | 2 and 3 | Switches frames *and* routes between VLANs in hardware (SVIs). | VLANs, `ip routing`, SVI IP addresses (`interface vlan 10`) |
| **Router** | 3 | Forwards packets between different networks using a routing table. Each interface is its own broadcast domain. | Interface IP + subnet mask, `no shutdown`, routes (static or a routing protocol) |

**Key differences**
- Hub = dumb, sends to everyone. Switch = smart, sends to the one MAC. Router = connects *different* networks.
- **Switches break up collision domains. Routers break up broadcast domains.**
- Router interfaces are **shut down by default**; switch ports are **up by default**.

---

## Addressing

### MAC address (Layer 2)
- **48 bits**, written as **12 hex digits**
- Formats: `00:1A:2B:3C:4D:5E`, `00-1A-2B-3C-4D-5E`, or `001A.2B3C.4D5E` (Cisco)
- Burned into the NIC, meant to be unique worldwide

**Reading a MAC address**

```
00:1A:2B : 3C:4D:5E
 \______/   \______/
   OUI        UID
```

- **OUI (Organizationally Unique Identifier)**: first 24 bits / 6 hex digits. Identifies the **vendor/manufacturer** (assigned by the IEEE).
- **UID / NIC-specific part**: last 24 bits / 6 hex digits. Assigned by the vendor to that one device.
- Look up a vendor: paste the first 6 digits into an OUI lookup site (e.g. [Wireshark OUI lookup](https://www.wireshark.org/tools/oui-lookup.html)).
- Broadcast MAC: `FF:FF:FF:FF:FF:FF`

### IPv4 address (Layer 3)
- **32 bits**, written as **4 octets in dotted decimal**, each 0–255: `192.168.1.10`
- In binary: `11000000.10101000.00000001.00001010`
- Always paired with a **subnet mask** (e.g. `255.255.255.0` or `/24`)

### Network ID vs Host ID
The subnet mask decides the split. **1s in the mask = network bits, 0s = host bits.**

Example: `192.168.10.75 /26` (mask `255.255.255.192`)

| | Value |
|---|---|
| Block size | 256 − 192 = **64** |
| Network ID | **192.168.10.64** (first address, host bits all 0) |
| First usable host | 192.168.10.65 |
| Last usable host | 192.168.10.126 |
| Broadcast | **192.168.10.127** (last address, host bits all 1) |
| Usable hosts | 2⁶ − 2 = **62** |

How to do it fast:
1. Find the "interesting" octet (the one that isn't 255 or 0).
2. Block size = 256 − that octet.
3. The network ID is the multiple of the block size at or below your number (75 → 64).
4. Broadcast = next network − 1 (128 − 1 = 127).

Bitwise version: **IP AND mask = network ID.**

### Address classes (old system, still asked about)

| Class | First octet | Default mask | Use |
|---|---|---|---|
| A | 1–126 | 255.0.0.0 (/8) | Large networks |
| B | 128–191 | 255.255.0.0 (/16) | Medium networks |
| C | 192–223 | 255.255.255.0 (/24) | Small networks |
| D | 224–239 | — | Multicast |
| E | 240–255 | — | Experimental |

### Reserved and private ranges

| Range | Purpose |
|---|---|
| **10.0.0.0 – 10.255.255.255** (10.0.0.0/8) | Private (Class A) |
| **172.16.0.0 – 172.31.255.255** (172.16.0.0/12) | Private (Class B) |
| **192.168.0.0 – 192.168.255.255** (192.168.0.0/16) | Private (Class C) |
| 127.0.0.0/8 | Loopback (`127.0.0.1` = this computer) |
| 169.254.0.0/16 | APIPA: the host couldn't reach a DHCP server |
| 0.0.0.0 | "This network" / default route |
| 255.255.255.255 | Limited broadcast |

Private addresses are not routed on the internet; NAT translates them to a public IP.

---

## Subnetting and VLSM

### Subnet table (/8 to /32)

Usable hosts = 2^(host bits) − 2. Wildcard = 255.255.255.255 − subnet mask.

| CIDR | Subnet mask | Wildcard mask | Total addresses | Usable hosts |
|---|---|---|---|---|
| /8 | 255.0.0.0 | 0.255.255.255 | 16,777,216 | 16,777,214 |
| /9 | 255.128.0.0 | 0.127.255.255 | 8,388,608 | 8,388,606 |
| /10 | 255.192.0.0 | 0.63.255.255 | 4,194,304 | 4,194,302 |
| /11 | 255.224.0.0 | 0.31.255.255 | 2,097,152 | 2,097,150 |
| /12 | 255.240.0.0 | 0.15.255.255 | 1,048,576 | 1,048,574 |
| /13 | 255.248.0.0 | 0.7.255.255 | 524,288 | 524,286 |
| /14 | 255.252.0.0 | 0.3.255.255 | 262,144 | 262,142 |
| /15 | 255.254.0.0 | 0.1.255.255 | 131,072 | 131,070 |
| /16 | 255.255.0.0 | 0.0.255.255 | 65,536 | 65,534 |
| /17 | 255.255.128.0 | 0.0.127.255 | 32,768 | 32,766 |
| /18 | 255.255.192.0 | 0.0.63.255 | 16,384 | 16,382 |
| /19 | 255.255.224.0 | 0.0.31.255 | 8,192 | 8,190 |
| /20 | 255.255.240.0 | 0.0.15.255 | 4,096 | 4,094 |
| /21 | 255.255.248.0 | 0.0.7.255 | 2,048 | 2,046 |
| /22 | 255.255.252.0 | 0.0.3.255 | 1,024 | 1,022 |
| /23 | 255.255.254.0 | 0.0.1.255 | 512 | 510 |
| /24 | 255.255.255.0 | 0.0.0.255 | 256 | 254 |
| /25 | 255.255.255.128 | 0.0.0.127 | 128 | 126 |
| /26 | 255.255.255.192 | 0.0.0.63 | 64 | 62 |
| /27 | 255.255.255.224 | 0.0.0.31 | 32 | 30 |
| /28 | 255.255.255.240 | 0.0.0.15 | 16 | 14 |
| /29 | 255.255.255.248 | 0.0.0.7 | 8 | 6 |
| /30 | 255.255.255.252 | 0.0.0.3 | 4 | 2 |
| /31 | 255.255.255.254 | 0.0.0.1 | 2 | 2 (point-to-point links only) |
| /32 | 255.255.255.255 | 0.0.0.0 | 1 | 1 (single host) |

### Last-octet cheat sheet (the one you'll use most)

| Mask octet | 128 | 192 | 224 | 240 | 248 | 252 | 254 | 255 |
|---|---|---|---|---|---|---|---|---|
| CIDR (in 4th octet) | /25 | /26 | /27 | /28 | /29 | /30 | /31 | /32 |
| Block size | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| Usable hosts | 126 | 62 | 30 | 14 | 6 | 2 | — | — |
| Subnets in a /24 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 |

### Powers of 2

| 2¹ | 2² | 2³ | 2⁴ | 2⁵ | 2⁶ | 2⁷ | 2⁸ | 2⁹ | 2¹⁰ |
|---|---|---|---|---|---|---|---|---|---|
| 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 1024 |

### Picking a mask for a number of hosts

| Hosts needed | Smallest subnet | Mask |
|---|---|---|
| 2 (router link) | /30 | 255.255.255.252 |
| 3–6 | /29 | 255.255.255.248 |
| 7–14 | /28 | 255.255.255.240 |
| 15–30 | /27 | 255.255.255.224 |
| 31–62 | /26 | 255.255.255.192 |
| 63–126 | /25 | 255.255.255.128 |
| 127–254 | /24 | 255.255.255.0 |
| 255–510 | /23 | 255.255.254.0 |
| 511–1022 | /22 | 255.255.252.0 |

Rule: find the smallest power of 2 that is **at least hosts + 2** (network ID and broadcast).

### VLSM (Variable Length Subnet Masking)
VLSM gives each subnet only the size it needs instead of making them all the same size, so fewer addresses are wasted.

**Steps**
1. List the subnets by size, **largest first**.
2. Give each one the smallest block that fits (table above).
3. Start the next subnet right after the previous broadcast address.
4. Use /30s for router-to-router links last.

**Example: 192.168.1.0/24** with LANs of 100, 50, 25 and 10 hosts, plus 2 router links

| Subnet | Hosts needed | CIDR | Network ID | Usable range | Broadcast |
|---|---|---|---|---|---|
| LAN A | 100 | /25 | 192.168.1.0 | .1 – .126 | .127 |
| LAN B | 50 | /26 | 192.168.1.128 | .129 – .190 | .191 |
| LAN C | 25 | /27 | 192.168.1.192 | .193 – .222 | .223 |
| LAN D | 10 | /28 | 192.168.1.224 | .225 – .238 | .239 |
| Link 1 | 2 | /30 | 192.168.1.240 | .241 – .242 | .243 |
| Link 2 | 2 | /30 | 192.168.1.244 | .245 – .246 | .247 |

Free space left: 192.168.1.248 – 192.168.1.255.

### Wildcard mask
- The **inverse of the subnet mask**: 255.255.255.255 − mask.
- `255.255.255.0` → `0.0.0.255`, `255.255.255.192` → `0.0.0.63`
- **0 = must match, 1 = don't care** (the opposite of a subnet mask).
- Used in **OSPF network statements** and **ACLs**:

```
router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
```

---

## Switches and Routers

### Network topologies

| Topology | Layout | Pros | Cons |
|---|---|---|---|
| **Star** | All devices connect to a central switch | Easy to add devices and troubleshoot; one cable failing affects one device | Central switch is a single point of failure |
| **Bus** | All devices share one backbone cable | Cheap, little cable | One break takes the network down; collisions |
| **Ring** | Each device connects to two neighbors in a loop | Predictable traffic | One break can stop the ring (unless dual ring) |
| **Mesh** (full/partial) | Devices have multiple paths to each other | Very redundant | Expensive, lots of cabling |
| **Hybrid** | Mix of the above (e.g. star of stars) | Flexible, how most real networks look | More complex |

Physical topology = how cables actually run. Logical topology = how data flows.

### MAC address table (switch, Layer 2)
- Maps **MAC address → switch port** (and VLAN).
- **Learns** by reading the *source* MAC of incoming frames.
- **Forwards** by looking up the *destination* MAC.
- Unknown destination or broadcast → **floods** out every port in that VLAN (except the one it came in on).
- Entries age out (300 seconds by default on Cisco).

```
Switch# show mac address-table
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  10    0001.4290.1a2b    DYNAMIC     Fa0/1
  10    0060.5c33.8d1e    DYNAMIC     Fa0/2
  20    00d0.ba44.7f01    DYNAMIC     Fa0/5
```

### Routing table (router, Layer 3)
- Maps **destination network → next hop or exit interface**.
- Router picks the **most specific match** (longest prefix).
- Codes: **C** = directly connected, **L** = local (the router's own IP), **S** = static, **R** = RIP, **O** = OSPF, **S\*** = default route.

```
Router# show ip route
Gateway of last resort is 10.0.0.2 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.0.0.0/30 is directly connected, Serial0/0/0
L       10.0.0.1/32 is directly connected, Serial0/0/0
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0
L       192.168.1.1/32 is directly connected, GigabitEthernet0/0
S    192.168.2.0/24 [1/0] via 10.0.0.2
O    192.168.3.0/24 [110/65] via 10.0.0.2, 00:01:12, Serial0/0/0
S*   0.0.0.0/0 [1/0] via 10.0.0.2
```

`[110/65]` = **[administrative distance / metric]**. Lower AD wins between protocols.

| Route source | Administrative distance |
|---|---|
| Directly connected | 0 |
| Static | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

### Default gateway
- The **router interface IP** a host sends traffic to when the destination is **not on its own network**.
- Must be in the **same subnet** as the host.
- Wrong or missing gateway = the host can ping local devices but **nothing outside its network**.
- On a router, the "gateway of last resort" is the default route: `ip route 0.0.0.0 0.0.0.0 <next-hop>`.

### Static vs dynamic routing

| | Static | Dynamic |
|---|---|---|
| Setup | Admin types every route | Routers learn routes from each other with a protocol (RIP, OSPF) |
| Changes | Doesn't adapt; must be updated by hand | Adapts automatically when links go down |
| Overhead | None (no updates sent) | Uses bandwidth and CPU for updates |
| Best for | Small/stub networks, default routes | Larger or changing networks |
| Security | More predictable | Routing updates can be spoofed without authentication |

Static route syntax:
```
Router(config)# ip route 192.168.2.0 255.255.255.0 10.0.0.2
                         [destination] [mask]       [next hop]
```

### VLANs (Virtual LANs)
- Split **one physical switch into multiple logical networks**. Each VLAN = its own **broadcast domain** and its own subnet.
- Benefits: security (separates departments), less broadcast traffic, easier management.
- Devices in different VLANs **need a router or multilayer switch** to talk (inter-VLAN routing / router-on-a-stick).
- **VLAN 1** is the default VLAN; best practice is not to use it for users.

| Port type | Carries | Used for | Tagging |
|---|---|---|---|
| **Access** | **One** VLAN | Connecting end devices (PCs, printers) | Untagged |
| **Trunk** | **Many** VLANs | Switch-to-switch and switch-to-router links | 802.1Q tags (native VLAN is untagged) |

---

## Wireless Networking

### Wireless routing
A home "wireless router" is really several devices in one box: **router + switch + access point + DHCP server + firewall/NAT**. The internet port is the WAN side; the LAN ports and Wi-Fi share one internal network.

### Wireless terms

| Term | Meaning |
|---|---|
| **SSID** | The network's name that clients see and join (e.g. `Champlain-Guest`). Hiding it isn't real security. |
| **Access Point (AP)** | Device that connects wireless clients to the wired network (Layer 2). |
| **Channel** | The frequency slot the AP uses. **2.4 GHz**: use non-overlapping channels **1, 6, 11**; longer range, more interference. **5 GHz**: more channels, faster, shorter range. Neighbor APs on the same channel cause interference. |
| **WPA2** | Wi-Fi security standard using **AES** encryption. **WPA2-Personal (PSK)** uses one shared password; **WPA2-Enterprise** logs each user in through a RADIUS server (802.1X). WPA3 is newer; WEP and WPA are broken. |
| **DHCP** | Hands out IP address, subnet mask, default gateway and DNS server to clients automatically. |

Wi-Fi standards: 802.11a/b/g/n (Wi-Fi 4)/ac (Wi-Fi 5)/ax (Wi-Fi 6).

---

## Commands

### `ipconfig`
**Function:** shows the computer's basic IP settings.

```
C:\> ipconfig

Ethernet adapter Ethernet:
   Connection-specific DNS Suffix  . : champlain.edu
   IPv4 Address. . . . . . . . . . . : 192.168.1.25
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.1.1
```

### `ipconfig /all`
**Function:** shows everything: MAC address, DHCP status, DHCP server, lease times, DNS servers.

```
C:\> ipconfig /all

Ethernet adapter Ethernet:
   Description . . . . . . . . . . . : Intel(R) Ethernet Connection
   Physical Address. . . . . . . . . : 00-1A-2B-3C-4D-5E
   DHCP Enabled. . . . . . . . . . . : Yes
   IPv4 Address. . . . . . . . . . . : 192.168.1.25(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Sunday, December 6, 2026 9:00:12 AM
   Lease Expires . . . . . . . . . . : Monday, December 7, 2026 9:00:12 AM
   Default Gateway . . . . . . . . . : 192.168.1.1
   DHCP Server . . . . . . . . . . . : 192.168.1.1
   DNS Servers . . . . . . . . . . . : 8.8.8.8
```

Related: `ipconfig /release` (give up the DHCP address), `ipconfig /renew` (get a new one), `ipconfig /flushdns` (clear the DNS cache).
A `169.254.x.x` address here means DHCP failed (APIPA).

### `ping`
**Function:** tests whether a host is reachable and measures round-trip time, using **ICMP Echo Request / Echo Reply**.

```
C:\> ping 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:
Reply from 8.8.8.8: bytes=32 time=14ms TTL=117
Reply from 8.8.8.8: bytes=32 time=13ms TTL=117
Reply from 8.8.8.8: bytes=32 time=15ms TTL=117
Reply from 8.8.8.8: bytes=32 time=13ms TTL=117

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 13ms, Maximum = 15ms, Average = 13ms
```

Failure messages:
- `Request timed out.`: no reply came back (host down, firewall blocking ICMP, or no return route).
- `Destination host unreachable.`: no route to it, or ARP failed on the local network.
- In Packet Tracer the **first ping often loses one packet** because ARP has to resolve first.

Options: `ping -t` (continuous), `ping -n 10` (send 10).

### `tracert`
**Function:** shows **every router (hop)** on the path to a destination. Uses ICMP with increasing **TTL** values; each router that drops the packet sends back "Time Exceeded," revealing itself. Linux/Cisco version: `traceroute`.

```
C:\> tracert google.com

Tracing route to google.com [142.250.80.46]
over a maximum of 30 hops:

  1     1 ms    <1 ms    <1 ms  192.168.1.1
  2    10 ms     9 ms    11 ms  10.20.0.1
  3    12 ms    13 ms    12 ms  72.14.215.85
  4     *        *        *     Request timed out.
  5    14 ms    13 ms    14 ms  142.250.80.46

Trace complete.
```

Hop 1 is your default gateway. `*` = that router didn't answer (often normal). Use it to find **where** a connection dies.

### `nslookup`
**Function:** queries **DNS** to turn a name into an IP address (or the reverse). Shows which DNS server answered.

```
C:\> nslookup champlain.edu

Server:  dns.google
Address:  8.8.8.8

Non-authoritative answer:
Name:    champlain.edu
Address:  104.18.12.34
```

"Non-authoritative" = the answer came from a cache, not the domain's own DNS server.
Tip: if `ping 8.8.8.8` works but `ping google.com` fails, it's a **DNS problem**; check it with `nslookup`.

---

## Protocols

| Protocol | Layer | Port / type | What it does |
|---|---|---|---|
| **ICMP** | 3 | IP protocol 1 (no port) | Error and diagnostic messages: Echo Request/Reply (ping), Time Exceeded (tracert), Destination Unreachable |
| **ARP** | 2/3 | — | Finds the **MAC address for a known IP** on the local network. Broadcast "Who has 192.168.1.1?" → unicast reply with the MAC. Results cached (`arp -a`). Weak spot: ARP spoofing. |
| **DHCP** | 7 | UDP 67 (server) / 68 (client) | Hands out IP settings automatically. Steps: **DORA** = **D**iscover → **O**ffer → **R**equest → **A**cknowledge. Needs `ip helper-address` on the router if the server is on another subnet. |
| **HTTP** | 7 | TCP 80 (HTTPS = TCP 443) | Transfers web pages. HTTPS adds TLS encryption. |
| **RIPv2** | 7 (runs over UDP 520) | Distance vector IGP | Metric = **hop count**, max **15** hops (16 = unreachable). Updates every 30 sec. Classless (sends subnet masks), multicast 224.0.0.9. AD 120. Simple but slow to converge. |
| **OSPF** | 3 (IP protocol 89) | Link state IGP | Metric = **cost** (based on bandwidth). Every router builds a full map, then runs Dijkstra's SPF algorithm. Uses **areas** (Area 0 = backbone), wildcard masks, multicast 224.0.0.5/6. AD 110. Fast convergence, scales well. |

### IGP vs EGP

| | IGP (Interior Gateway Protocol) | EGP (Exterior Gateway Protocol) |
|---|---|---|
| Used | **Inside** one organization / autonomous system (AS) | **Between** autonomous systems (e.g. ISP to ISP) |
| Examples | RIP, OSPF, EIGRP, IS-IS | **BGP** (the protocol that runs the internet) |
| Focus | Fastest/best path | Policy and control between organizations |

### RIPv2 vs OSPF

| | RIPv2 | OSPF |
|---|---|---|
| Type | Distance vector | Link state |
| Metric | Hop count | Cost (bandwidth) |
| Max size | 15 hops | No hop limit |
| Convergence | Slow | Fast |
| Config | `network 192.168.1.0` | `network 192.168.1.0 0.0.0.255 area 0` |
| Best for | Small networks | Medium to large networks |

---

## Security

### CIA Triad

| Principle | Meaning | Protected by | Attack example |
|---|---|---|---|
| **Confidentiality** | Only authorized people can see the data | Encryption, access control, passwords, MFA | Eavesdropping, data breach |
| **Integrity** | Data isn't altered without permission | Hashing, digital signatures, checksums | Man-in-the-middle tampering |
| **Availability** | Systems and data are up when needed | Backups, redundancy, UPS, DDoS protection | DDoS, ransomware |

### Firewall
- Filters traffic **based on rules** (allow/deny by IP, port, protocol), usually between a trusted and an untrusted network.
- Types: **packet filtering** (Layer 3/4, checks headers), **stateful** (tracks connections, allows replies to traffic you started), **next-generation / application** (Layer 7, inspects content).
- **Host-based** (Windows Defender Firewall on one PC) vs **network-based** (a device protecting the whole network).
- Best practice: **implicit deny**, block everything not explicitly allowed.
- On Cisco routers, ACLs act as basic packet filters.

### IDS vs IPS

| | IDS (Intrusion Detection System) | IPS (Intrusion Prevention System) |
|---|---|---|
| Action | **Detects and alerts** only | **Detects and blocks** |
| Placement | **Out of band**: watches a copy of traffic (SPAN port/tap) | **Inline**: traffic passes through it |
| If it fails | Network keeps running | Can block traffic (fail-open vs fail-closed choice) |
| Risk | Attack still gets through | False positive blocks real users |

Both detect with **signatures** (known attack patterns) or **anomalies** (behavior that differs from a baseline).
Example tools: Snort, Suricata.

---

## Packet Tracer

### Cables

| Connection | Cable |
|---|---|
| PC → switch | **Copper straight-through** |
| Switch → router | **Copper straight-through** |
| Router → router (Ethernet) | **Copper cross-over** |
| Router → router (serial) | **Serial DCE/DTE** (the DCE side sets the clock rate) |
| Switch → switch | Cross-over (auto-MDIX usually fixes it) |
| PC → router (directly) | Cross-over |
| PC → device console | Console (rollover) cable |

Rule of thumb: **like devices = cross-over, unlike devices = straight-through.** The lightning bolt picks automatically if you're stuck.

Link lights: **green** = up, **orange/amber** = still negotiating (STP), **red** = down (usually a router port not turned on).

### Basic router setup

```
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface gigabitEthernet0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface serial0/0/0
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# clock rate 64000          ! only on the DCE end
R1(config-if)# no shutdown
R1(config-if)# end
R1# copy running-config startup-config
```

Check it: `show ip interface brief` (both Status and Protocol should be **up**).

```
R1# show ip interface brief
Interface              IP-Address      OK? Method Status   Protocol
GigabitEthernet0/0     192.168.1.1     YES manual up       up
Serial0/0/0            10.0.0.1        YES manual up       up
GigabitEthernet0/1     unassigned      YES unset  administratively down down
```

`administratively down` = you forgot `no shutdown`.

### Routing between routers

Static:
```
R1(config)# ip route 192.168.2.0 255.255.255.0 10.0.0.2
```

RIPv2:
```
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# no auto-summary
R1(config-router)# network 192.168.1.0
R1(config-router)# network 10.0.0.0
```

OSPF:
```
R1(config)# router ospf 1
R1(config-router)# network 192.168.1.0 0.0.0.255 area 0
R1(config-router)# network 10.0.0.0 0.0.0.3 area 0
```

### Configure a PC
Desktop tab → **IP Configuration** → Static:
- IP address: `192.168.1.10`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.1.1` (the router interface on that LAN)
- DNS server (if needed)

Or pick **DHCP** if a DHCP server is set up. Test from Desktop → Command Prompt with `ping` and `ipconfig`.

### PDU vs ping

| | Simple PDU (envelope icon) | `ping` (Command Prompt) |
|---|---|---|
| How | Click the envelope, click source, click destination | Type `ping <IP>` on the PC |
| Result | Shows **Successful/Failed** in the PDU list; can be watched hop by hop in **Simulation mode** | Shows replies, times, TTL and loss |
| Good for | Quick connectivity checks and **seeing where a packet dies** | Real-world-style testing |

Both send ICMP echo requests. Simulation mode lets you click a PDU and see what each OSI layer did with it.

### VLANs on a switch

```
Switch(config)# vlan 10
Switch(config-vlan)# name Sales
Switch(config-vlan)# vlan 20
Switch(config-vlan)# name IT
Switch(config-vlan)# exit

! Access ports (end devices)
Switch(config)# interface fastEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10

Switch(config)# interface range fastEthernet0/5 - 8
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20

! Trunk port (to another switch or router)
Switch(config)# interface gigabitEthernet0/1
Switch(config-if)# switchport mode trunk
```

Verify: `show vlan brief` (access ports per VLAN) and `show interfaces trunk`.

Router-on-a-stick (inter-VLAN routing on one router port):
```
R1(config)# interface g0/0
R1(config-if)# no shutdown
R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0
R1(config)# interface g0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0
```

### Wireless router and laptop
1. Add a wireless router (e.g. WRT300N). Click it → **GUI** tab.
2. **Setup**: set the router's LAN IP and turn on/configure the DHCP range.
3. **Wireless → Basic Wireless Settings**: set the **SSID** and channel → **Save Settings**.
4. **Wireless Security**: choose **WPA2 Personal**, AES, and set a passphrase → **Save Settings**.
5. Laptop: power it off, **drag out the wired NIC**, drag in a **wireless NIC (WPC300N)**, power it on.
6. Laptop → Desktop → **PC Wireless** → Connect tab → pick the SSID → enter the passphrase → Connect.
7. Laptop IP Configuration → **DHCP**. Check it got an address, then ping the router.

---

## Troubleshooting

### Methodology (CompTIA 7 steps)
1. **Identify the problem**: gather info, ask questions, find what changed.
2. **Establish a theory** of probable cause (question the obvious).
3. **Test the theory**; if it's wrong, make a new theory.
4. **Plan of action** to fix it, and think about side effects.
5. **Implement** the fix (or escalate).
6. **Verify** full functionality and add preventive measures.
7. **Document** findings, actions and outcomes.

### Approaches

| Approach | How | When |
|---|---|---|
| **Bottom-up** | Start at Layer 1 (cables, lights) and work up | Suspect a physical/hardware problem |
| **Top-down** | Start at Layer 7 (the app) and work down | Suspect an application problem |
| **Divide and conquer** | Start in the middle (e.g. `ping` at Layer 3), then go up or down based on the result | Most common, fastest |
| **Follow the path** | Trace the route the traffic takes (`tracert`) | Multi-hop/routing problems |
| **Swap components** | Replace a cable or device with a known-good one | Hardware suspected |

### Quick checklist
1. **Layer 1**: Cables connected? Right cable type? Link lights green? Router port `no shutdown`?
2. **Layer 2**: Port in the right VLAN? Trunk set up between switches?
3. **Layer 3**: Correct IP, subnet mask and **default gateway**? Same subnet as the gateway? Routes on every router (both directions)?
4. **Test**: `ping` own gateway → `ping` the far router → `ping` the far host → `tracert` to see where it stops.
5. **DNS**: IP works but names don't → `nslookup`.
6. **Use**: `ipconfig /all`, `show ip interface brief`, `show ip route`, `show vlan brief`, `show running-config`.