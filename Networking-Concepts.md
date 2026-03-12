# Networking Concepts

Key networking concepts encountered during HomeLab projects.
Mapped to CompTIA Net+ exam objectives where applicable.

---

## OSI Model — Observed in Practice

During Lab 1, we observed real packets containing multiple OSI layers simultaneously:

| Layer | Name | What We Saw | Lab |
|:---:|:-----|:------------|:---:|
| 7 | Application | HTTP headers, DNS queries, TLS handshake | Lab 1 |
| 6 | Presentation | TLS encryption/decryption | Lab 1 |
| 5 | Session | TCP connection establishment and teardown | Lab 1 |
| 4 | Transport | TCP ports, SYN/ACK flags, sequence numbers | Lab 1 |
| 3 | Network | IP addresses, TTL, ICMP | Lab 0, Lab 1 |
| 2 | Data Link | MAC addresses, ARP, Ethernet frames | Lab 0, Lab 1 |
| 1 | Physical | Wi-Fi signal (not visible in Wireshark) | — |

**Key insight:** A single Wireshark packet shows layers 2–7 simultaneously. 
Clicking through Frame → Ethernet → IP → TCP → HTTP shows the full stack.

---

## IP Addressing

### Private vs Public IP
| Type | Range | Example | Where We Saw It |
|:-----|:------|:--------|:---------------|
| Private (RFC 1918) | 192.168.0.0/16 | 192.168.178.111 (MacBook) | Lab 0, Lab 1 |
| Private (RFC 1918) | 10.0.0.0/8 | — | — |
| Private (RFC 1918) | 172.16.0.0/12 | — | — |
| Public | Everything else | 142.251.140.174 (Google) | Lab 1 |

Private IPs are not routable on the internet. NAT translates them to a public IP.

### Subnet Mask
- Our network: 192.168.178.0/24
- Subnet mask: 255.255.255.0 (hex: 0xffffff00)
- Usable hosts: 192.168.178.1 — 192.168.178.254 (254 devices)
- Network address: 192.168.178.0
- Broadcast address: 192.168.178.255

**Observed in:** Lab 0 (ifconfig output showed `netmask 0xffffff00`)

### CIDR Notation
`/24` means the first 24 bits are the network portion.
Used in: `sudo nmap -sn 192.168.178.0/24` — "scan all hosts in this /24 network"

---

## MAC Addresses

### Structure
A MAC address is 48 bits, written as 6 hex pairs: `38:10:D5:xx:xx:xx`

| Part | Bytes | Example | Meaning |
|:-----|:------|:--------|:--------|
| OUI (Vendor) | First 3 | 38:10:D5 | Manufacturer identifier (AVM GmbH) |
| Device ID | Last 3 | D8:33:B7 | Unique device identifier |

### OUI Lookup
Nmap automatically identified Fritz!Box manufacturer from MAC:
`38:10:D5:xx:xx:xx → AVM Audiovisuelles Marketing und Computersysteme GmbH`

### MAC Randomization
Modern devices (phones, tablets) randomize their MAC address for privacy.
This can make device tracking difficult on a network.

**Observed in:** Lab 0 — iPad appeared with different MAC on different scans.

---

## ARP (Address Resolution Protocol)

### How It Works
ARP resolves IP addresses to MAC addresses on a local network.

| Message | Type | Example |
|:--------|:-----|:--------|
| ARP Request | Broadcast | "Who has 192.168.178.111? Tell 192.168.178.1" |
| ARP Reply | Unicast | "192.168.178.111 is at 7a:7d:0f:xx:xx:xx" |

**Why it's needed:** IP addresses work at Layer 3, but actual frame delivery 
happens at Layer 2 using MAC addresses. Before sending data, a device must 
know the destination's MAC address.

### ARP and Repeaters
A Wi-Fi repeater forwards frames using its own MAC address. 
All devices behind a repeater appear to have the same MAC in ARP tables.

**Observed in:** Lab 0 — all devices behind TP-Link RE190 shared MAC `9A:03:8E:xx:xx:xx`

### Suspicious ARP Patterns
Repeated unanswered ARP requests for non-existent hosts can indicate:
- A device searching for a previously connected device
- Network reconnaissance (scanning for hosts)
- ARP spoofing attempt

**Observed in:** Lab 1 — Amazon Fire Stick repeatedly queried for 192.168.178.65 (no device at that IP)

---

## DNS (Domain Name System)

### How It Works
DNS translates human-readable domain names to IP addresses.
```
MacBook: "What is the IP of google.com?"
    → Fritz!Box (DNS resolver): forwards query upstream
    → Response: "142.251.140.174"
```

### DNS Record Types Observed
| Type | Purpose | Example |
|:-----|:--------|:--------|
| A | Domain → IPv4 address | google.com → 142.251.140.174 |
| CNAME | Domain → another domain (alias) | spotifycdn.com → edge-web.dual-gslb.spotify.com |

### DNS Resolver Chain
```
MacBook → Fritz!Box (192.168.178.1) → ISP DNS / Public DNS → Authoritative DNS
```
Wireshark on MacBook only shows the first hop (MacBook → Fritz!Box).

**Observed in:** Lab 1 — all DNS queries went to Fritz!Box as the local resolver.

---

## TCP (Transmission Control Protocol)

### 3-Way Handshake (Connection Setup)
| Step | Flag | Meaning |
|:-----|:-----|:--------|
| 1 | SYN | "I want to connect" |
| 2 | SYN-ACK | "OK, I accept" |
| 3 | ACK | "Agreed, let's start" |

### 4-Way Teardown (Connection Close)
| Step | Flag | Meaning |
|:-----|:-----|:--------|
| 1 | FIN-ACK | "I'm done, closing" |
| 2 | ACK | "Got it" |
| 3 | FIN-ACK | "Me too, closing" |
| 4 | ACK | "Confirmed, goodbye" |

### Key TCP Fields
| Field | Purpose | Example |
|:------|:--------|:--------|
| Sequence Number | Track data order | Seq=0 (first packet) |
| Window Size | Flow control — how much data receiver can accept | Win=65535 |
| MSS | Maximum Segment Size — max data per packet | MSS=1460 |
| SACK_PERM | Selective ACK — efficient loss recovery | Enabled |

### TCP Segmentation
When data exceeds MSS, TCP splits it into segments.
**Observed in:** Lab 1 — CERN page (2,450 bytes) split into 2 segments (1,440 + 1,010 bytes)

**Observed in:** Lab 1 — full TCP lifecycle captured for example.com connection (10 packets)

---

## Port Numbers

### Categories
| Range | Name | Purpose |
|:------|:-----|:--------|
| 0–1023 | Well-known ports | Standard services (HTTP, DNS, SSH) |
| 1024–49151 | Registered ports | Application-specific |
| 49152–65535 | Ephemeral ports | Temporary client-side ports |

### Ports Observed in Labs
| Port | Protocol | Service | Where Seen |
|:-----|:---------|:--------|:-----------|
| 21 | TCP | FTP | Lab 0 — Fritz!Box (open, insecure) |
| 53 | TCP/UDP | DNS | Lab 0, Lab 1 — Fritz!Box DNS resolver |
| 80 | TCP | HTTP | Lab 0, Lab 1 — unencrypted web |
| 139 | TCP | NetBIOS | Lab 0 — Fritz!Box (legacy, risky) |
| 443 | TCP | HTTPS | Lab 0, Lab 1 — encrypted web |
| 445 | TCP | SMB | Lab 0 — Fritz!Box (risky, EternalBlue) |
| 5060 | TCP | SIP | Lab 0 — Fritz!Box VoIP |
| 50552 | TCP | Ephemeral | Lab 1 — MacBook's temporary client port |

---

## DHCP (Dynamic Host Configuration Protocol)

### How It Works
Fritz!Box automatically assigns IP addresses to devices joining the network.

### DHCP Behavior Observed
- iPad's IP changed between scans (.57 → .106) — DHCP lease renewal
- All devices in 192.168.178.x range — DHCP scope

**Observed in:** Lab 0

---

## NAT (Network Address Translation)

### How It Works
```
MacBook (192.168.178.111)     ← private IP
    → Fritz!Box
    → [NAT translation happens here]
    → Internet (public IP)    ← Fritz!Box's public IP
    → Google (142.251.140.174)
```

### Capture Point Matters
Wireshark on MacBook captures **before NAT** — shows private IP.
External servers see the **public IP** (after NAT).

**Observed in:** Lab 1 — outbound packets showed 192.168.178.111, not the public IP.

---

## TTL (Time to Live)

### How It Works
Every IP packet has a TTL value. Each router decreases it by 1.
When TTL reaches 0, the packet is dropped (prevents infinite loops).

### OS Fingerprinting via TTL
| Starting TTL | Typical OS |
|:---:|:---|
| 64 | Linux / macOS |
| 128 | Windows |
| 255 | Network devices |

### Hop Count Calculation
`Starting TTL - Received TTL = Number of hops (routers)`

**Observed in:** Lab 1
- Local ping (Fritz!Box): TTL=64 → 0 hops (same network)
- Google ping reply: TTL=119 → 128-119 = 9 hops

---

## Network Topology Types

### Our Home Lab Topology
```
Star topology: Fritz!Box at center, all devices connect to it
Extended star: Repeater creates a second star off the main one
```

**Observed in:** Lab 0 — mapped entire topology using arp, ping, and nmap.

---

## Layer 2 Concepts

### Broadcast Domain
All devices in 192.168.178.0/24 share one broadcast domain.
A broadcast frame (ff:ff:ff:ff:ff:ff) reaches all devices.

### Repeater (Layer 1/2 device)
The TP-Link RE190 operates at Layer 2 — it forwards frames 
but replaces the source MAC with its own. This is why all devices 
behind it appear to have the same MAC address.

**Observed in:** Lab 0 and Lab 1