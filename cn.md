# 🌐 Computer Networks — Placement Interview Guide

> A revision guide covering all four modules, with diagrams (Mermaid + ASCII), tables, formulas, and interview Q&A.
> Diagrams marked `mermaid` render automatically on GitHub. Topics marked **➕ Added** were not in the syllabus list but are frequently asked in interviews.

---

## 📑 Table of Contents

- [Module I – Basics of Network Models](#module-i--basics-of-network-models)
- [Module II – Data Link Layer](#module-ii--data-link-layer)
- [Module III – Network Layer](#module-iii--network-layer)
- [Module IV – Transport & Application Layer](#module-iv--transport--application-layer)
- [Bonus: Security Basics (➕ Added)](#bonus-security-basics--added)
- [Famous Interview Questions](#famous-interview-questions)
- [Quick Reference Tables](#quick-reference-tables)

---

# Module I – Basics of Network Models

## 1.1 What is a Computer Network?

A set of devices (hosts, routers, switches) connected by links to **share data and resources**.

**Key performance metrics**

| Metric | Meaning |
|---|---|
| Bandwidth | Maximum capacity of a link (bits/sec) |
| Throughput | Actual data rate achieved |
| Latency | Total delay = propagation + transmission + queuing + processing |
| Jitter | Variation in packet delay (important for voice/video) |
| Bandwidth-Delay Product | `Bandwidth × RTT` = bits "in flight" on a link |

```
Transmission delay = Packet size / Bandwidth
Propagation delay  = Distance / Propagation speed
```

## 1.2 Types of Networks

| Type | Full Form | Range | Example |
|---|---|---|---|
| PAN | Personal Area Network | ~1–10 m | Bluetooth earphones |
| LAN | Local Area Network | Building / campus | College lab, Ethernet/Wi-Fi |
| MAN | Metropolitan Area Network | City | Cable TV network, city Wi-Fi |
| WAN | Wide Area Network | Country / world | The Internet |

```
PAN  ⊂  LAN  ⊂  MAN  ⊂  WAN
(smallest)                (largest)
```

**Other classifications:** Client–Server vs Peer-to-Peer, Wired vs Wireless, Intranet / Extranet / Internet.

## 1.3 Switching Techniques (➕ Added)

```mermaid
flowchart TD
    A[Switching] --> B[Circuit Switching]
    A --> C[Packet Switching]
    A --> D[Message Switching]
    C --> C1[Datagram - connectionless, e.g. IP]
    C --> C2[Virtual Circuit - connection oriented, e.g. ATM, MPLS]
```

| Feature | Circuit | Packet (Datagram) |
|---|---|---|
| Path setup | Dedicated before data | None |
| Resource use | Reserved (wasteful) | Shared (efficient) |
| Delay | Constant | Variable |
| Example | Old telephone | Internet |

## 1.4 Connecting Devices

| Device | OSI Layer | Function | Collision domain / Broadcast domain |
|---|---|---|---|
| Repeater | 1 (Physical) | Regenerates signal | Same as input |
| Hub | 1 | Multi-port repeater; broadcasts to all ports | 1 collision, 1 broadcast |
| Bridge | 2 (Data Link) | Connects 2 LANs, filters by MAC | Splits collision domains |
| Switch | 2 | Multi-port bridge, MAC table, full-duplex | Each port = own collision domain |
| Router | 3 (Network) | Forwards by IP, connects different networks | Each port = own broadcast domain |
| Gateway | 4–7 | Protocol translation between different architectures | — |
| Access Point | 1–2 | Wireless clients ↔ wired LAN | — |
| Modem | 1 | Modulates/demodulates digital ↔ analog | — |

```
 [PC1]──┐                    ┌──[PC3]
 [PC2]──┼──[Switch]──[Router]──[Internet]
        │                    └──[Server]
```

## 1.5 Standards and Protocols

**Protocol** = set of rules for communication. Three elements:

1. **Syntax** – format/structure of data
2. **Semantics** – meaning of each field
3. **Timing** – when to send and how fast

**Standards organisations**

| Body | Role |
|---|---|
| ISO | OSI model |
| IEEE | LAN standards (802.3 Ethernet, 802.11 Wi-Fi, 802.15 Bluetooth) |
| IETF | Internet standards (RFCs: TCP, IP, HTTP…) |
| ITU-T | Telecom standards |
| ANSI, EIA/TIA | Cabling & signalling |

## 1.6 Network Topologies

```
BUS                 STAR                RING                MESH (full)
                                                           
─┬──┬──┬──┬─         A                  A ── B              A ─── B
 A  B  C  D       B  │  C              │    │              │ ╲ ╱ │
 (backbone)         [Hub]              D ── C              │ ╱ ╲ │
                    │   │                                  D ─── C
                    D   E
```

| Topology | Pros | Cons | Cables for n nodes |
|---|---|---|---|
| Bus | Cheap, simple | Backbone failure kills all; collisions | 1 backbone |
| Star | Easy to add/diagnose; one link fails = only that node | Central hub is single point of failure | n |
| Ring | Orderly access (token) | One break can break ring (fixed by dual ring) | n |
| Mesh | Very reliable, no traffic issue | Expensive, complex | n(n−1)/2 links, n−1 ports/node |
| Tree | Hierarchical, scalable | Root dependency | — |
| Hybrid | Flexible | Complex design | — |

## 1.7 ISO-OSI Reference Model

```
 Sender                                           Receiver
┌─────────────────┐                          ┌─────────────────┐
│ 7 Application   │◄────── Data ────────────►│ 7 Application   │
│ 6 Presentation  │◄────── Data ────────────►│ 6 Presentation  │
│ 5 Session       │◄────── Data ────────────►│ 5 Session       │
│ 4 Transport     │◄──── Segment ───────────►│ 4 Transport     │
│ 3 Network       │◄──── Packet ────────────►│ 3 Network       │
│ 2 Data Link     │◄──── Frame ─────────────►│ 2 Data Link     │
│ 1 Physical      │◄──── Bits ──────────────►│ 1 Physical      │
└─────────────────┘                          └─────────────────┘
```

Mnemonic (top→bottom): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

| Layer | PDU | Functions | Protocols / Devices |
|---|---|---|---|
| 7 Application | Data | User services: mail, web, file transfer | HTTP, FTP, SMTP, DNS |
| 6 Presentation | Data | Translation, encryption, compression | SSL/TLS, JPEG, ASCII |
| 5 Session | Data | Dialog control, sync/checkpoints | NetBIOS, RPC |
| 4 Transport | Segment / Datagram | End-to-end delivery, port addressing, flow & error control | TCP, UDP, SCTP |
| 3 Network | Packet | Logical addressing, routing | IP, ICMP, OSPF; Router |
| 2 Data Link | Frame | Framing, MAC addressing, error/flow control, media access | Ethernet, PPP, HDLC; Switch |
| 1 Physical | Bits | Signal encoding, topology, transmission mode | Cables, hubs, repeaters |

**Physical layer transmission modes:** Simplex, Half-duplex, Full-duplex.

## 1.8 TCP/IP Protocol Suite

```
   OSI                        TCP/IP
┌────────────┐
│Application │
│Presentation│          ┌──────────────────┐   HTTP FTP SMTP DNS DHCP SNMP
│Session     │   ═══►   │   Application    │
├────────────┤          ├──────────────────┤
│Transport   │   ═══►   │   Transport      │   TCP  UDP  SCTP
├────────────┤          ├──────────────────┤
│Network     │   ═══►   │   Internet       │   IP ICMP IGMP ARP
├────────────┤          ├──────────────────┤
│Data Link   │          │  Network Access  │   Ethernet, Wi-Fi, PPP
│Physical    │   ═══►   │  (Link + Phys.)  │
└────────────┘          └──────────────────┘
```

**OSI vs TCP/IP**

| OSI | TCP/IP |
|---|---|
| 7 layers | 4 layers (5 in the textbook "hybrid" model) |
| Theoretical, protocol independent | Practical, built around protocols |
| Strict layering | Flexible |
| Transport guarantees delivery only in connection-oriented mode | TCP reliable, UDP unreliable |

### Encapsulation

```mermaid
flowchart LR
    A[Data] --> B["TCP Hdr + Data = Segment"]
    B --> C["IP Hdr + Segment = Packet"]
    C --> D["Eth Hdr + Packet + Trailer = Frame"]
    D --> E["Bits on wire"]
```

## 1.9 Addressing in Internetworks

Four levels of addresses in TCP/IP:

```
 Application  ──►  Specific address (email: a@b.com, URL)
 Transport    ──►  Port address        (16-bit)
 Network      ──►  Logical (IP) address (32-bit IPv4 / 128-bit IPv6)
 Data Link    ──►  Physical (MAC) address (48-bit)
```

| Address | Size | Scope | Changes hop-by-hop? |
|---|---|---|---|
| MAC | 48 bit (e.g. `00:1A:2B:3C:4D:5E`) | Local link | **Yes** |
| IP | 32 / 128 bit | End-to-end (global) | No (except NAT) |
| Port | 16 bit (0–65535) | Process on a host | No |

**Types of addressing by communication**

| Type | Meaning | Example |
|---|---|---|
| Unicast | One → One | Browsing a website |
| Broadcast | One → All in network | ARP request (`FF:FF:FF:FF:FF:FF`) |
| Multicast | One → Group | IPTV, 224.0.0.0/4 |
| Anycast | One → Nearest of a group | DNS root servers, CDN |

**Port ranges:** Well-known 0–1023, Registered 1024–49151, Dynamic/Ephemeral 49152–65535.

**Socket address** = `IP address : Port number`.

---

# Module II – Data Link Layer

Two sublayers: **LLC** (Logical Link Control – flow/error control) and **MAC** (Media Access Control).
Responsibilities: framing, physical addressing, flow control, error control, access control.

## 2.1 Framing

Breaks the bit stream into frames so receiver can detect boundaries.

### a) Fixed-size framing
No delimiters needed (e.g. ATM cells = 53 bytes).

### b) Variable-size framing

**Character (byte)-oriented → Byte stuffing**

```
 Flag | Header | ... Data ... | Trailer | Flag

 If data contains FLAG or ESC byte, insert an ESC before it.
 Data:    A  FLAG  B  ESC  C
 Stuffed: A  ESC FLAG B ESC ESC C
```

**Bit-oriented → Bit stuffing** (flag = `01111110`)

```
 After five consecutive 1s in data, sender inserts a 0.
 Data:    0110111111101
 Stuffed: 01101111101101      (0 inserted after 11111)
 Receiver removes the 0 after five 1s.
```

## 2.2 Error Control

**Types of errors:** single-bit, burst error.

**Detection / correction techniques**

| Technique | Detects | Notes |
|---|---|---|
| Simple Parity | Odd number of bit errors | 1 extra bit; misses even errors |
| 2-D Parity | Single-bit correction, most bursts | Row + column parity |
| Checksum | Multiple errors | 1's complement sum (used in IP, TCP, UDP) |
| CRC | Burst errors very well | Polynomial division, used in Ethernet (CRC-32) |
| Hamming Code | Detects 2 bits, **corrects 1 bit** | `2^r ≥ m + r + 1` |

**CRC steps:** append `n` zeros (n = degree of generator) → divide (XOR) by generator → remainder is CRC → append to data. Receiver divides; remainder 0 ⇒ no error.

```
Data = 1101011011, Generator = 10011 (x⁴+x+1)
Append 4 zeros: 11010110110000
Remainder (by mod-2 division) = 1110  → Transmit 11010110111110
```

## 2.3 Flow Control

Prevents a fast sender from overwhelming a slow receiver.

- **Stop-and-Wait** – send 1 frame, wait for ACK
- **Sliding Window** – send multiple frames before ACK

```
Sender window (m=3 bits, seq 0–7):  
 [0 1 2 3] 4 5 6 7  → after ACK of 0 window slides → 0 [1 2 3 4] 5 6 7
```

## 2.4 Noiseless Channel Protocols (no errors, no loss)

| Protocol | Flow control? | Idea |
|---|---|---|
| **Simplest** | No | Receiver is assumed infinitely fast |
| **Stop-and-Wait** | Yes | Sender waits for ACK after each frame |

```mermaid
sequenceDiagram
    Sender->>Receiver: Frame 0
    Receiver-->>Sender: ACK
    Sender->>Receiver: Frame 1
    Receiver-->>Sender: ACK
```

## 2.5 Noisy Channel Protocols (ARQ – Automatic Repeat reQuest)

### Stop-and-Wait ARQ
- Sequence numbers 0/1, **timer**, retransmit on timeout.
- Utilization: `U = 1 / (1 + 2a)`, where `a = Tp / Tt`.

### Go-Back-N ARQ
- Sender window = `2^m − 1`, **receiver window = 1** (accepts only in order).
- On loss/error, sender retransmits that frame **and all following**.
- Uses cumulative ACKs.

```mermaid
sequenceDiagram
    Sender->>Receiver: F0
    Sender->>Receiver: F1 (lost)
    Sender->>Receiver: F2
    Receiver-->>Sender: ACK 1 (discards F2, expects F1)
    Note over Sender: Timeout on F1
    Sender->>Receiver: F1
    Sender->>Receiver: F2
    Sender->>Receiver: F3
```

### Selective Repeat ARQ
- Sender window = receiver window = `2^(m−1)`.
- Only the **damaged frame** is retransmitted; receiver buffers out-of-order frames; uses NAK.

| Feature | Stop & Wait | Go-Back-N | Selective Repeat |
|---|---|---|---|
| Sender window | 1 | 2^m − 1 | 2^(m−1) |
| Receiver window | 1 | 1 | 2^(m−1) |
| Retransmission | 1 frame | N frames | Only lost frame |
| Complexity | Low | Medium | High (buffering/sorting) |
| Efficiency | Lowest | Medium | Highest |

**Piggybacking:** ACK is attached to outgoing data frame to save bandwidth.

## 2.6 HDLC – High-level Data Link Control

Bit-oriented, synchronous, point-to-point and multipoint.

```
┌────────┬─────────┬─────────┬──────────────┬─────┬────────┐
│ Flag   │ Address │ Control │ Information  │ FCS │ Flag   │
│01111110│ 8 bits  │ 8/16 b  │ (variable)   │16/32│01111110│
└────────┴─────────┴─────────┴──────────────┴─────┴────────┘
```

**Three frame types** (decided by control field):

| Frame | Control begins with | Purpose |
|---|---|---|
| **I-frame** (Information) | 0 | User data + piggyback ACK |
| **S-frame** (Supervisory) | 10 | Flow/error control (RR, RNR, REJ, SREJ), no data |
| **U-frame** (Unnumbered) | 11 | Link management (SABM, UA, DISC) |

Modes: **NRM** (Normal Response), **ABM** (Asynchronous Balanced).
Uses **bit stuffing**.

## 2.7 PPP – Point-to-Point Protocol

Byte-oriented, used for dial-up, DSL, and links between routers. No flow control, error *detection* only (via FCS).

```
┌──────┬────────┬─────────┬──────────┬──────┬─────┬──────┐
│ Flag │Address │ Control │ Protocol │ Data │ FCS │ Flag │
│ 7E   │  FF    │   03    │  2 bytes │      │2/4 B│  7E  │
└──────┴────────┴─────────┴──────────┴──────┴─────┴──────┘
```

**Phase diagram**

```mermaid
stateDiagram-v2
    [*] --> Dead
    Dead --> Establish: Carrier detected
    Establish --> Authenticate: LCP options agreed
    Authenticate --> Network: PAP / CHAP success
    Network --> Open: NCP (IPCP) configured
    Open --> Terminate: Done / failure
    Terminate --> Dead
```

- **LCP** – establish, configure, terminate link
- **NCP** – configure network-layer protocols (IPCP for IP)
- **PAP** – 2-way handshake, password in plaintext
- **CHAP** – 3-way handshake, hashed challenge (secure)

## 2.8 Multiple Access Protocols (MAC sublayer)

```mermaid
flowchart TD
    MA[Multiple Access] --> R[Random Access]
    MA --> C[Controlled Access]
    MA --> CH[Channelization]
    R --> R1[ALOHA: Pure, Slotted]
    R --> R2[CSMA]
    R --> R3[CSMA/CD]
    R --> R4[CSMA/CA]
    C --> C1[Reservation]
    C --> C2[Polling]
    C --> C3[Token Passing]
    CH --> CH1[FDMA]
    CH --> CH2[TDMA]
    CH --> CH3[CDMA]
```

### A. Random Access

| Protocol | Idea | Max efficiency |
|---|---|---|
| **Pure ALOHA** | Send whenever ready; if no ACK → wait random time, resend. Vulnerable time = 2·Tfr | **18.4 %** (1/2e) |
| **Slotted ALOHA** | Send only at slot start. Vulnerable time = Tfr | **36.8 %** (1/e) |
| **CSMA** | Listen before send (1-persistent, non-persistent, p-persistent) | Higher |
| **CSMA/CD** | CSMA + detect collision while sending, stop & send jam signal, **binary exponential backoff** — wired Ethernet | — |
| **CSMA/CA** | Collision *avoidance*: IFS + contention window + RTS/CTS + ACK — Wi-Fi (802.11) | — |

```
CSMA/CD condition:   Tt ≥ 2 × Tp    →   Min frame size = 2 × Tp × Bandwidth
(Ethernet min frame = 64 bytes)
```

**Why CA for wireless?** A station cannot hear collisions while transmitting; also *hidden-terminal* problem.

### B. Controlled Access

| Method | How it works |
|---|---|
| **Reservation** | Time divided into intervals; reservation frame announces who sends |
| **Polling** | Primary station polls secondaries one by one (select/poll) |
| **Token passing** | Token circulates in logical ring (Token Ring, FDDI); only holder transmits |

### C. Channelization

| Method | Shares by | Idea |
|---|---|---|
| **FDMA** | Frequency | Each station has a frequency band (guard bands) |
| **TDMA** | Time | Each station has a time slot |
| **CDMA** | Code | All send at once with orthogonal chip codes (used in 3G) |

## 2.9 Ethernet Frame & Switching (➕ Added)

```
┌──────────┬─────┬──────┬──────┬──────┬───────────────┬─────┐
│ Preamble │ SFD │ Dest │ Src  │ Type │     Data      │ FCS │
│  7 B     │ 1 B │ MAC  │ MAC  │ 2 B  │  46–1500 B    │ 4 B │
│          │     │ 6 B  │ 6 B  │      │               │     │
└──────────┴─────┴──────┴──────┴──────┴───────────────┴─────┘
 Min frame = 64 B, Max = 1518 B (MTU = 1500)
```

**Switch operation:** *learn* (source MAC → port), *flood* unknown destination, *forward/filter* known.

**VLAN (802.1Q)** – logical broadcast domains on one physical switch (4-byte tag, 12-bit VLAN ID).
**STP (Spanning Tree Protocol)** – prevents loops in switched networks by blocking redundant links.

---

# Module III – Network Layer

Main jobs: **logical addressing, routing, forwarding, fragmentation**, host-to-host delivery.

## 3.1 IPv4 Addressing

32-bit, written in dotted decimal (e.g. `192.168.1.10`).

### Classful addressing

| Class | First octet | Leading bits | Default mask | Networks | Hosts/net | Use |
|---|---|---|---|---|---|---|
| A | 1–126 | 0 | 255.0.0.0 (/8) | 2⁷ | 2²⁴−2 | Large orgs |
| B | 128–191 | 10 | 255.255.0.0 (/16) | 2¹⁴ | 2¹⁶−2 | Medium |
| C | 192–223 | 110 | 255.255.255.0 (/24) | 2²¹ | 254 | Small |
| D | 224–239 | 1110 | — | — | — | Multicast |
| E | 240–255 | 1111 | — | — | — | Reserved |

`127.x.x.x` = loopback. `0.0.0.0` = this host. `255.255.255.255` = limited broadcast.

**Private ranges (RFC 1918):** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. **APIPA:** `169.254.0.0/16`.

### Subnetting & CIDR

**CIDR** = classless addressing, `a.b.c.d/n`.  
Hosts per subnet = `2^(32−n) − 2`.

**Worked example:** `192.168.10.0/26`

```
Mask  = 255.255.255.192      (26 ones)
Block size = 256 − 192 = 64
Subnets: 192.168.10.0 | .64 | .128 | .192
Subnet 1:  Network .0   Hosts .1–.62   Broadcast .63
Usable hosts = 2^6 − 2 = 62
```

**VLSM** – subnets of different sizes from one block. **Supernetting / route aggregation** – combine routes, e.g. `192.168.0.0/24 + 192.168.1.0/24 → 192.168.0.0/23`.

### NAT (➕ Added)

Maps private IP:port ↔ public IP:port (PAT/NAPT). Saves IPv4 addresses.

```
 192.168.1.5:5001 ──► [NAT Router] ──► 203.0.113.9:40001 ──► Internet
 192.168.1.6:5002 ──►               ──► 203.0.113.9:40002 ──►
```

### IPv4 Header (20–60 bytes)

```
 0       4       8              16      19                    31
┌───────┬───────┬──────────────┬────────────────────────────────┐
│Version│ IHL   │ Type of Svc  │         Total Length           │
├───────┴───────┴──────────────┼───┬────────────────────────────┤
│       Identification         │Flg│       Fragment Offset      │
├──────────────┬───────────────┼───┴────────────────────────────┤
│     TTL      │   Protocol    │       Header Checksum          │
├──────────────┴───────────────┴────────────────────────────────┤
│                     Source IP Address                         │
├───────────────────────────────────────────────────────────────┤
│                  Destination IP Address                       │
├───────────────────────────────────────────────────────────────┤
│                  Options (if any) + Padding                   │
└───────────────────────────────────────────────────────────────┘
```

- **TTL** – decremented at each hop, packet dropped at 0 (prevents loops)
- **Protocol** – 6 = TCP, 17 = UDP, 1 = ICMP
- **Fragmentation:** if packet > MTU, router splits; **MF** flag + **offset** (in 8-byte units); reassembled only at destination.

## 3.2 IPv6

128-bit, hexadecimal, 8 groups of 16 bits: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`
Shortening: drop leading zeros and use `::` once → `2001:db8:85a3::8a2e:370:7334`.

**Address types:** Unicast (global `2000::/3`, link-local `fe80::/10`, unique-local `fc00::/7`), Multicast (`ff00::/8`), Anycast. **No broadcast.**

**IPv6 header: fixed 40 bytes**

```
┌───────┬─────────────┬────────────────────┐
│Ver(4) │Traffic Class│ Flow Label (20)    │
├───────┴──────┬──────┴────────┬───────────┤
│Payload Length│ Next Header   │ Hop Limit │
├──────────────┴───────────────┴───────────┤
│          Source Address (128)            │
├──────────────────────────────────────────┤
│        Destination Address (128)         │
└──────────────────────────────────────────┘
```

| IPv4 | IPv6 |
|---|---|
| 32-bit | 128-bit |
| Header checksum present | No checksum (faster) |
| Routers may fragment | Only source fragments |
| Broadcast supported | Replaced by multicast |
| NAT commonly needed | Not needed |
| IPsec optional | IPsec built-in |
| ARP | NDP (Neighbor Discovery) |

## 3.3 Transition from IPv4 to IPv6

```mermaid
flowchart LR
    A[Transition Strategies] --> B[Dual Stack: node runs both IPv4 + IPv6]
    A --> C[Tunneling: IPv6 packet wrapped inside IPv4 packet]
    A --> D[Header Translation: NAT64 converts IPv6 ⇄ IPv4 headers]
```

## 3.4 Forwarding of IP Packets

Router looks up destination IP in **forwarding table** using **longest prefix match**.

| Network/Mask | Next hop | Interface |
|---|---|---|
| 10.1.0.0/16 | 10.0.0.2 | eth0 |
| 10.1.5.0/24 | 10.0.0.3 | eth1 |
| 0.0.0.0/0 | 10.0.0.1 | eth2 (default) |

Packet to `10.1.5.9` matches both first two → picks `/24` (longest). 

Methods: next-hop, network-specific, host-specific, default routes.

## 3.5 Address Mapping Protocols

### ARP – Address Resolution Protocol (IP → MAC)

```mermaid
sequenceDiagram
    participant A as Host A (10.0.0.1)
    participant LAN as All hosts (broadcast)
    participant B as Host B (10.0.0.2)
    A->>LAN: ARP Request: Who has 10.0.0.2? (dest MAC FF:FF:FF:FF:FF:FF)
    B-->>A: ARP Reply (unicast): 10.0.0.2 is at MAC BB:BB
    Note over A: Caches result in ARP table
```

Related: **Proxy ARP**, **Gratuitous ARP**, ARP spoofing (attack).

### RARP – Reverse ARP (MAC → IP)
Diskless host knows its MAC, asks RARP server for IP. **Obsolete** (replaced by BOOTP/DHCP). Needs a server on every physical network since it's a broadcast.

### BOOTP
Client–server (UDP ports 67 server / 68 client) providing IP, subnet mask, gateway, and boot-file name. **Static** mapping (admin pre-configures MAC→IP table); works across networks via relay agent.

### DHCP – Dynamic Host Configuration Protocol
Extension of BOOTP, with **dynamic** allocation and **leases**.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as DHCP Server
    C->>S: 1. DISCOVER (broadcast)
    S-->>C: 2. OFFER (IP, mask, gateway, DNS, lease)
    C->>S: 3. REQUEST (accepts offer)
    S-->>C: 4. ACK
```
Remember **D-O-R-A**. Allocation: manual, automatic, dynamic. Runs on UDP 67/68. Lease renewal at 50 % (T1) and 87.5 % (T2).

## 3.6 ICMP – Internet Control Message Protocol

Error reporting & diagnostics for IP (no data transport). Carried inside IP (protocol = 1).

| Type | Message |
|---|---|
| 0 / 8 | Echo reply / Echo request (**ping**) |
| 3 | Destination unreachable |
| 11 | Time exceeded (TTL=0) — used by **traceroute** |
| 5 | Redirect |
| 4 | Source quench (deprecated) |

**Traceroute trick:** send packets with TTL = 1, 2, 3 … each router returns "Time Exceeded", revealing the path.

## 3.7 IGMP – Internet Group Management Protocol

Lets hosts tell the local router which **multicast groups** they want to join/leave.

- Messages: **Membership Query** (general/specific), **Membership Report**, **Leave Group** (v2)
- Versions: v1, v2, v3 (source filtering). IPv6 uses **MLD** instead.

## 3.8 Routing — Concepts

```mermaid
flowchart TD
    R[Routing Protocols] --> I["Intra-domain (IGP) — inside an Autonomous System"]
    R --> E["Inter-domain (EGP) — between Autonomous Systems"]
    I --> RIP["RIP (Distance Vector)"]
    I --> OSPF["OSPF (Link State)"]
    E --> BGP["BGP (Path Vector)"]
```

**Autonomous System (AS)** = group of networks under one administrative control, identified by AS number.

### Distance Vector Routing (Bellman–Ford)
- Each router sends its **entire table** to **neighbours** periodically.
- `d_x(y) = min over neighbours v { c(x,v) + d_v(y) }`
- "Routing by rumour".

**Problems & fixes**

| Problem | Fix |
|---|---|
| Count-to-infinity (slow convergence) | Define infinity (RIP = 16) |
| Routing loops | **Split horizon** – don't advertise route back where learned |
| | **Poison reverse** – advertise with infinite metric |
| | Hold-down timers, triggered updates |

### Link State Routing (Dijkstra)
1. Discover neighbours (Hello)
2. Measure cost
3. Build **Link State Packet (LSP)**
4. **Flood** LSP to *all* routers
5. Each router builds identical topology map → runs **Dijkstra** shortest path

| Distance Vector | Link State |
|---|---|
| Shares with neighbours, whole table | Shares with everyone, only neighbour info |
| Bellman-Ford | Dijkstra |
| Slow convergence, loops possible | Fast convergence, loop-free |
| Low CPU/memory | High CPU/memory |
| RIP | OSPF, IS-IS |

### Path Vector Routing
Keeps the **full path (list of ASes)** to each destination; loops detected if own AS appears in path. Supports **policy-based** routing. Used by BGP.

## 3.9 Unicast Routing Protocols

### RIP – Routing Information Protocol
- Distance vector, metric = **hop count** (max 15; 16 = unreachable)
- Updates every **30 s** (broadcast/multicast 224.0.0.9 for RIPv2), runs over **UDP 520**
- RIPv1 classful; RIPv2 classless (supports VLSM, auth)
- Timers: update 30 s, invalid 180 s, flush 240 s

### OSPF – Open Shortest Path First
- Link state, metric = **cost** (based on bandwidth), runs **directly over IP (protocol 89)**
- Hierarchical: **Areas** (Area 0 = backbone). Router types: Internal, ABR, ASBR, Backbone
- Packets: Hello, DBD, LSR, LSU, LSAck
- Elects **DR/BDR** on broadcast networks to reduce flooding
- Multicast addresses 224.0.0.5 (all OSPF), 224.0.0.6 (DR/BDR)

### BGP – Border Gateway Protocol
- Path vector, the routing protocol of the Internet, runs over **TCP port 179**
- **eBGP** (between ASes) vs **iBGP** (inside an AS)
- Message types: **OPEN, UPDATE, KEEPALIVE, NOTIFICATION**
- Uses **path attributes** (AS-PATH, NEXT-HOP, LOCAL-PREF, MED) for policy-based selection

| Feature | RIP | OSPF | BGP |
|---|---|---|---|
| Type | Distance Vector | Link State | Path Vector |
| Scope | Intra-AS (small) | Intra-AS (large) | Inter-AS |
| Metric | Hop count | Cost | Policy / AS-path |
| Transport | UDP 520 | IP 89 | TCP 179 |
| Convergence | Slow | Fast | Slow-ish |

## 3.10 Multicast Routing Protocols

Goal: deliver from one source to many receivers using a **multicast tree** (avoid duplicates).

| Protocol | Notes |
|---|---|
| **DVMRP** | Distance-vector multicast; flood & prune (RPF) |
| **MOSPF** | Multicast extension of OSPF |
| **PIM-DM** | Protocol-Independent Multicast, Dense mode (flood & prune) |
| **PIM-SM** | Sparse mode; uses a **Rendezvous Point (RP)**, shared tree |
| **CBT** | Core-Based Trees |

Techniques: **Reverse Path Forwarding (RPF)**, source-based tree vs group-shared tree.

---

# Module IV – Transport and Application Layer

## 4.1 Transport Layer Basics

Provides **process-to-process** delivery using **port numbers**; **multiplexing/demultiplexing**; segmentation.

| IP (network) | Transport |
|---|---|
| Host-to-host | Process-to-process |

## 4.2 UDP – User Datagram Protocol

Connectionless, unreliable, no flow/congestion control. Fast, low overhead.

```
 0                16                  31
┌─────────────────┬──────────────────┐
│  Source Port    │ Destination Port │
├─────────────────┼──────────────────┤
│  Length         │ Checksum         │   → 8-byte header
└─────────────────┴──────────────────┘
│              Data                   │
```

**Uses:** DNS, DHCP, SNMP, VoIP, video streaming, online games, TFTP, QUIC (HTTP/3).

## 4.3 TCP – Transmission Control Protocol

Connection-oriented, reliable, byte-stream, full-duplex, flow + congestion control. (RFC 793)

```
 0                16                  31
┌─────────────────┬──────────────────┐
│  Source Port    │ Destination Port │
├─────────────────┴──────────────────┤
│        Sequence Number (32)        │
├────────────────────────────────────┤
│     Acknowledgement Number (32)    │
├────┬──────┬────────────────────────┤
│HLEN│Rsrvd │U A P R S F│ Window Size│
├────┴──────┴────────────────────────┤
│  Checksum       │  Urgent Pointer  │
├─────────────────┴──────────────────┤
│  Options (MSS, SACK, timestamps)   │   → 20–60 byte header
└────────────────────────────────────┘
Flags: URG ACK PSH RST SYN FIN
```

### Connection establishment — 3-way handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN (seq = x)
    S-->>C: SYN + ACK (seq = y, ack = x+1)
    C->>S: ACK (ack = y+1)
    Note over C,S: ESTABLISHED
```
*Why 3-way?* To synchronise initial sequence numbers both ways and avoid old duplicate connections. **SYN flood** attack exploits half-open connections (mitigated by SYN cookies).

### Connection termination — 4-way

```mermaid
sequenceDiagram
    Client->>Server: FIN
    Server-->>Client: ACK
    Server->>Client: FIN
    Client-->>Server: ACK
    Note over Client: TIME_WAIT (2×MSL)
```

### TCP Features

| Feature | How |
|---|---|
| Reliability | Sequence numbers + ACK + retransmission timer (RTO from RTT estimate) |
| Flow control | **Receiver window (rwnd)** – sliding window; zero-window → persist timer |
| Error control | Checksum, retransmission, fast retransmit (3 duplicate ACKs) |
| Congestion control | **cwnd** (see below) |
| Nagle's algorithm | Batches small segments |
| Silly window syndrome | Avoided by Clark's / Nagle's solutions |

`Send window = min(rwnd, cwnd)`

### TCP Congestion Control Policy

```
cwnd
 ▲
 │                   ✕ timeout / loss (Tahoe: cwnd→1)
 │                  ╱│
 │      ssthresh   ╱ │        Congestion avoidance
 │ - - - - - - - -╱- │- - - - - - ╱ (linear +1 MSS/RTT)
 │             ╱╱    │          ╱
 │   Slow    ╱       │        ╱
 │  Start  ╱         ╰──╮   ╱
 │ (exponential)        ╰─╯
 └──────────────────────────────────► time (RTTs)
```

1. **Slow Start** – cwnd starts at 1 MSS, **doubles every RTT** until `ssthresh`.
2. **Congestion Avoidance (AIMD)** – cwnd += 1 MSS per RTT (additive increase).
3. **On congestion**
   - **Timeout** → `ssthresh = cwnd/2`, `cwnd = 1`, slow start.
   - **3 duplicate ACKs** → *Fast Retransmit*; **Reno**: *Fast Recovery* → `cwnd = ssthresh = cwnd/2`, continue linear.

| Variant | Behaviour |
|---|---|
| Tahoe | Any loss → cwnd = 1 |
| Reno | 3 dup-ACK → halve (fast recovery); timeout → 1 |
| NewReno / SACK | Better multi-loss recovery |
| CUBIC | Default on Linux |
| BBR | Model-based (Google) |

### TCP vs UDP

| | TCP | UDP |
|---|---|---|
| Connection | Oriented | Connectionless |
| Reliability | Yes | No |
| Ordering | Guaranteed | No |
| Header | 20–60 B | 8 B |
| Speed | Slower | Faster |
| Use | Web, email, file transfer | DNS, streaming, gaming, VoIP |

## 4.4 SCTP – Stream Control Transmission Protocol

Message-oriented, reliable, combines UDP's message boundaries with TCP's reliability.

- **Multi-streaming** – several independent streams in one association (no head-of-line blocking across streams)
- **Multi-homing** – a host can have multiple IPs; failover to alternate path
- **4-way handshake with cookie** (INIT, INIT-ACK, COOKIE-ECHO, COOKIE-ACK) → resists SYN-flood
- Packet = common header + **chunks**. Used in telephony signalling (SS7 over IP), 4G/5G core.

## 4.5 Congestion Control and QoS

**Congestion** = too many packets for network capacity → delay & loss.

```
Open-loop (prevention): retransmission policy, window policy, admission control, traffic shaping
Closed-loop (removal):  backpressure, choke packet, implicit signalling (TCP), explicit signalling (ECN)
```

### Traffic shaping

| Algorithm | Idea |
|---|---|
| **Leaky Bucket** | Bursty input → constant output rate (smooths) |
| **Token Bucket** | Tokens accumulate at rate r; bursts allowed up to bucket size |

```
Leaky bucket:      Token bucket:
 bursty ─►│ │       tokens ─►┌───┐
          │ │ (buffer)       │ ● │──► packet needs a token to leave
          └┬┘                └───┘
           ▼ constant rate         
```

### Quality of Service (QoS)
Flow characteristics: **reliability, delay, jitter, bandwidth**.

| Model | Approach |
|---|---|
| **IntServ** | Per-flow reservation using **RSVP**; doesn't scale |
| **DiffServ** | Per-class marking (DSCP field), scalable |
| Others | Scheduling (FIFO, priority queue, weighted fair queuing), RED (random early detection) |

## 4.6 Socket Programming

A **socket** = endpoint (IP + port) used by an application to talk over the network. Berkeley/BSD sockets API.

```mermaid
sequenceDiagram
    participant S as Server (TCP)
    participant C as Client (TCP)
    Note over S: socket() → bind() → listen()
    Note over C: socket()
    C->>S: connect()
    Note over S: accept()
    C->>S: send()
    S-->>C: recv()/send()
    C->>S: close()
```

**TCP echo server (Python)**

```python
# server.py
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)   # TCP
s.bind(("0.0.0.0", 5000))
s.listen(5)
conn, addr = s.accept()
data = conn.recv(1024)
conn.sendall(data)          # echo
conn.close()
```

```python
# client.py
import socket
c = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
c.connect(("127.0.0.1", 5000))
c.sendall(b"Hello")
print(c.recv(1024))
c.close()
```

**UDP:** use `SOCK_DGRAM` with `sendto()` / `recvfrom()` (no `listen/accept/connect`).

## 4.7 DNS – Domain Name System

Translates **domain names → IP addresses** (distributed hierarchical database). Uses **UDP 53** (queries), **TCP 53** (zone transfers / large responses).

```
                 . (Root)
        ┌─────────┼─────────┐
       com       org        in          ← TLD servers
      ┌─┴─┐       │         │
  google  amazon  wikipedia  co
     │
    www   → www.google.com.
```

```mermaid
sequenceDiagram
    participant U as Browser / Stub resolver
    participant R as Recursive Resolver (ISP)
    participant Root as Root Server
    participant TLD as .com TLD Server
    participant Auth as Authoritative NS
    U->>R: www.example.com ?
    R->>Root: www.example.com ?
    Root-->>R: Ask .com TLD
    R->>TLD: www.example.com ?
    TLD-->>R: Ask example.com NS
    R->>Auth: www.example.com ?
    Auth-->>R: 93.184.216.34
    R-->>U: 93.184.216.34 (cached, TTL)
```

| Record | Purpose |
|---|---|
| A / AAAA | Name → IPv4 / IPv6 |
| CNAME | Alias to another name |
| MX | Mail exchanger |
| NS | Authoritative name server |
| PTR | Reverse lookup (IP → name) |
| TXT | Arbitrary text (SPF, verification) |
| SOA | Zone authority info |

**Iterative vs Recursive queries; caching with TTL.** DNS also: DNSSEC, DoH/DoT.

## 4.8 Remote Logging — TELNET (and SSH ➕)

- **TELNET** – TCP **port 23**; remote terminal using **NVT (Network Virtual Terminal)**; options negotiation (DO/DONT/WILL/WONT). **Plain text → insecure.**
- **SSH** – TCP **port 22**; encrypted replacement, supports key-based auth, port forwarding, SFTP/SCP.

## 4.9 Electronic Mail

```mermaid
flowchart LR
    UA1[Sender's Mail Client] -- SMTP --> MTA1[Sender's Mail Server]
    MTA1 -- SMTP --> MTA2[Receiver's Mail Server]
    MTA2 --- MB[(Mailbox)]
    MB -- POP3 / IMAP --> UA2[Receiver's Mail Client]
```

| Protocol | Port | Role |
|---|---|---|
| **SMTP** | 25 (587 submission, 465 SMTPS) | **Push**: send mail client→server, server→server |
| **POP3** | 110 (995 secure) | **Pull**: download mail, usually deletes from server |
| **IMAP** | 143 (993 secure) | Pull: mail stays on server, sync across devices, folders |
| **MIME** | — | Extends SMTP to send attachments / non-ASCII |

SMTP commands: `HELO/EHLO, MAIL FROM, RCPT TO, DATA, QUIT`. SMTP is text-based, uses TCP.

**POP3 vs IMAP:** POP3 – offline, single device; IMAP – online, multi-device, server-side storage.

## 4.10 FTP – File Transfer Protocol

Uses **two TCP connections**:

```
 Client                                   Server
  │ ── Control connection (port 21) ──────►│   commands: USER, PASS, LIST, RETR, STOR
  │ ◄─ Data connection (port 20) ──────────│   actual file bytes
```

- **Out-of-band control** (separate channels)
- **Active mode:** server initiates data connection from port 20 to client. **Passive mode:** client initiates (firewall/NAT friendly).
- Modes: ASCII / binary; stream / block / compressed.
- Insecure (plaintext) → use **SFTP** (over SSH) or **FTPS** (TLS). **TFTP** uses UDP 69.

## 4.11 World Wide Web & HTTP

**URL:** `scheme://host:port/path?query#fragment`

HTTP – stateless, application-layer, request–response over **TCP port 80** (HTTPS: 443).

```mermaid
sequenceDiagram
    Browser->>Server: GET /index.html HTTP/1.1 (Host: example.com)
    Server-->>Browser: 200 OK + HTML
```

**Methods**

| Method | Use | Idempotent? |
|---|---|---|
| GET | Retrieve | Yes |
| POST | Submit/create | No |
| PUT | Replace/create | Yes |
| PATCH | Partial update | No |
| DELETE | Remove | Yes |
| HEAD | Headers only | Yes |
| OPTIONS | Supported methods | Yes |

**Status codes**

| Range | Meaning | Examples |
|---|---|---|
| 1xx | Informational | 100 Continue |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirection | 301 Moved Permanently, 302 Found, 304 Not Modified |
| 4xx | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests |
| 5xx | Server error | 500 Internal Error, 502 Bad Gateway, 503 Service Unavailable |

**Versions**

| Version | Highlights |
|---|---|
| HTTP/1.0 | New TCP connection per request (non-persistent) |
| HTTP/1.1 | **Persistent connections**, pipelining, Host header, chunked transfer |
| HTTP/2 | Binary, **multiplexing** over one TCP connection, header compression (HPACK), server push |
| HTTP/3 | Runs over **QUIC (UDP)**, removes TCP head-of-line blocking, faster setup |

**Cookies** add state; **Caching** with `Cache-Control`, `ETag`, `Last-Modified`; **Proxy servers**, **CDNs**.

## 4.12 SNMP – Simple Network Management Protocol

Manages devices (routers, switches, servers).

```mermaid
flowchart LR
    M[Manager - NMS] -- "GetRequest / SetRequest" --> A[Agent on device]
    A -- "GetResponse" --> M
    A -- "Trap (unsolicited alert)" --> M
    A --- MIB[(MIB: Management Information Base)]
```

- **SMI** – rules for naming objects; **MIB** – database of objects identified by **OID**; **BER** encoding.
- Messages: GetRequest, GetNextRequest, GetBulkRequest, SetRequest, Response, Trap, InformRequest.
- UDP ports **161** (agent) and **162** (traps). Versions v1, v2c, **v3 (adds security)**.

---

# Bonus: Security Basics (➕ Added)

Not in the syllabus list but commonly asked.

## TLS/HTTPS handshake (simplified)

```mermaid
sequenceDiagram
    Client->>Server: ClientHello (versions, ciphers)
    Server-->>Client: ServerHello + Certificate
    Client->>Server: Key exchange (verify cert, derive session key)
    Note over Client,Server: Encrypted application data (symmetric key)
```

## Other quick topics

| Topic | One-liner |
|---|---|
| **Firewall** | Filters traffic by rules (packet filter, stateful, application/proxy) |
| **VPN** | Encrypted tunnel over the Internet (IPsec, OpenVPN, WireGuard) |
| **IPsec** | AH (integrity) + ESP (encryption+integrity); transport vs tunnel mode |
| **Symmetric vs Asymmetric** | Same key (AES) vs key pair (RSA); TLS uses asymmetric to exchange a symmetric key |
| **Digital certificate** | Binds public key to identity, signed by a CA |
| **Common attacks** | DoS/DDoS, SYN flood, ARP spoofing, DNS spoofing, MITM, sniffing, IP spoofing |
| **Load balancer** | Distributes requests across servers (L4 / L7) |
| **WebSocket** | Full-duplex over a single TCP connection (after HTTP upgrade) |
| **Wi-Fi security** | WEP (broken) → WPA → WPA2 (AES-CCMP) → WPA3 |

---

# Famous Interview Questions

### 1. What happens when you type `www.google.com` in the browser and press Enter?

```mermaid
flowchart TD
    A[Browser checks cache / hosts file] --> B[DNS lookup → IP address]
    B --> C{Same subnet?}
    C -- No --> D[ARP for default gateway MAC]
    C -- Yes --> D2[ARP for host MAC]
    D --> E[TCP 3-way handshake to port 443]
    D2 --> E
    E --> F[TLS handshake]
    F --> G[HTTP GET request]
    G --> H[Server response 200 + HTML]
    H --> I[Browser renders page, fetches CSS/JS/images]
```

### 2. Difference between Hub, Switch and Router?
Hub broadcasts to all ports (L1); switch forwards by MAC to the specific port (L2); router forwards between networks by IP (L3).

### 3. MAC address vs IP address?
MAC: 48-bit physical, burned in NIC, local (L2), changes at every hop. IP: logical, hierarchical, assigned by network, end-to-end (L3).

### 4. Why do we need both MAC and IP?
IP identifies the host/network globally for routing; MAC identifies the NIC on a single link for final delivery.

### 5. TCP vs UDP — when to use which?
TCP for reliability (web, email, files); UDP for low latency tolerating loss (video calls, gaming, DNS).

### 6. What is the 3-way handshake, and why not 2-way?
SYN, SYN-ACK, ACK. Needed so both sides confirm they can send and receive and agree on initial sequence numbers; 2-way can't protect against stale duplicate SYNs.

### 7. What is TIME_WAIT?
State after active close lasting 2×MSL so late packets expire and last ACK can be retransmitted.

### 8. Flow control vs congestion control?
Flow control = sender vs **receiver** capacity (rwnd). Congestion control = sender vs **network** capacity (cwnd).

### 9. What is MTU and fragmentation? What is Path MTU Discovery?
MTU = max payload per frame (1500 B for Ethernet). Packets larger than MTU are fragmented (IPv4). PMTUD sets the DF bit and uses ICMP "Fragmentation needed" to find the smallest MTU on the path.

### 10. How does a switch learn MAC addresses?
Records the source MAC of each incoming frame against the ingress port; floods when destination unknown.

### 11. Difference between broadcast domain and collision domain?
Collision domain: devices that can collide (split by switches/bridges). Broadcast domain: devices that receive broadcasts (split by routers/VLANs).

### 12. What is subnetting and why is it used?
Splitting a network into smaller ones — better address use, less broadcast traffic, better security/management.

### 13. How many hosts in a /27?
2^(32−27) − 2 = **30**.

### 14. What is NAT? Limitations?
Translates private to public IPs; breaks end-to-end connectivity, complicates P2P and some protocols.

### 15. Distance Vector vs Link State?
See §3.8 table. DV: neighbour-based, Bellman-Ford, RIP; LS: global topology, Dijkstra, OSPF.

### 16. What is the count-to-infinity problem?
Bad news travels slowly in DV: routers keep increasing metric for an unreachable network. Solved via split horizon, poison reverse, max metric of 16.

### 17. How does BGP prevent loops?
AS-PATH attribute — reject routes containing its own AS number.

### 18. What is the difference between HTTP and HTTPS?
HTTPS = HTTP over TLS: encryption, integrity, server authentication; port 443.

### 19. GET vs POST?
GET: data in URL, idempotent, cacheable, for retrieval. POST: data in body, not idempotent, for submission.

### 20. What is a CDN?
Network of edge servers caching content close to users to reduce latency and load.

### 21. How does `ping` / `traceroute` work?
Ping: ICMP Echo request/reply. Traceroute: increasing TTL values; routers reply with ICMP Time Exceeded.

### 22. Difference between ARP and RARP / DHCP?
ARP: IP→MAC. RARP: MAC→IP (obsolete). DHCP: dynamically assigns IP and config.

### 23. Persistent vs non-persistent HTTP?
Non-persistent: one TCP connection per object (HTTP/1.0). Persistent: reuse for many objects (HTTP/1.1 default).

### 24. What is a socket and a port?
Port: 16-bit number identifying a process/service. Socket: IP + port endpoint.

### 25. Which layer is responsible for … ?

| Question | Layer |
|---|---|
| Routing | Network |
| Encryption / compression | Presentation |
| Port numbers | Transport |
| Framing, MAC | Data Link |
| Bits & cables | Physical |
| Session establishment | Session |

---

# Quick Reference Tables

## Well-known Ports

| Port | Protocol | Transport |
|---|---|---|
| 20 / 21 | FTP data / control | TCP |
| 22 | SSH / SFTP | TCP |
| 23 | Telnet | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | UDP (TCP for zone transfer) |
| 67 / 68 | DHCP / BOOTP server / client | UDP |
| 69 | TFTP | UDP |
| 80 | HTTP | TCP |
| 110 | POP3 | TCP |
| 123 | NTP | UDP |
| 143 | IMAP | TCP |
| 161 / 162 | SNMP / Trap | UDP |
| 179 | BGP | TCP |
| 443 | HTTPS | TCP (UDP for QUIC) |
| 520 | RIP | UDP |
| 587 | SMTP submission | TCP |
| 993 / 995 | IMAPS / POP3S | TCP |
| 3389 | RDP | TCP |

## Protocol → Layer cheat sheet

| Layer | Protocols |
|---|---|
| Application | HTTP, HTTPS, FTP, SMTP, POP3, IMAP, DNS, DHCP, Telnet, SSH, SNMP |
| Transport | TCP, UDP, SCTP, QUIC |
| Network | IPv4, IPv6, ICMP, IGMP, ARP*, RIP, OSPF, BGP |
| Data Link | Ethernet, PPP, HDLC, 802.11, VLAN, STP |
| Physical | RJ-45, fibre, Bluetooth radio, DSL |

\* ARP sits between L2 and L3.

## Important Formulas

```
Transmission delay      Tt = L / B
Propagation delay       Tp = d / v
Stop-and-Wait util.     U  = 1 / (1 + 2a),   a = Tp / Tt
Sliding window util.    U  = N / (1 + 2a)    (max 1)
Go-Back-N window        = 2^m − 1
Selective Repeat window = 2^(m−1) each side
Pure ALOHA max          = 18.4 %    Slotted ALOHA = 36.8 %
CSMA/CD min frame size  = 2 · Tp · B
Hosts per subnet        = 2^(32−n) − 2
Hamming parity bits     : 2^r ≥ m + r + 1
Bandwidth-Delay Product = B × RTT
TCP send window         = min(rwnd, cwnd)
```

---

### ✅ Last-minute checklist

- [ ] Can draw OSI & TCP/IP stacks with protocols and PDUs
- [ ] Can solve a subnetting problem in < 2 minutes
- [ ] Know TCP handshake, teardown, congestion graph
- [ ] Know DV vs LS vs PV and RIP/OSPF/BGP differences
- [ ] Can explain "what happens when you type a URL"
- [ ] Know ports of common protocols
- [ ] Understand ARP, DHCP (DORA), DNS resolution flow
- [ ] Can compare Go-Back-N vs Selective Repeat and compute efficiency

*Good luck with your placements! 🚀*
