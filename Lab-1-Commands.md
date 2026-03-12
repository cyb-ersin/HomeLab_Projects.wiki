# Lab 1: Wireshark Traffic Analysis — Command Reference

All commands executed during Lab 1, in order of use.

---

## Traffic Generation Commands

### 1. Ping — ICMP traffic generation
```
ping -c 4 192.168.178.1
```
**Purpose:** Generate ICMP traffic to Fritz!Box for Wireshark capture.
**Protocol produced:** ICMP Echo Request / Echo Reply
**What we learned:** TTL=64 on local network (no router hops)
```
ping -c 4 192.168.178.78
```
**Purpose:** Generate ICMP traffic to iMac.
**Protocol produced:** ICMP
**What we learned:** iMac reachable, reply MAC shows repeater address
```
ping -c 4 google.com
```
**Purpose:** Generate ICMP traffic to external host.
**Protocol produced:** DNS (to resolve google.com) + ICMP
**What we learned:** Reply TTL=119, meaning 9 router hops (128-119). Google likely runs Linux/Windows (starting TTL 128). OS fingerprinting via TTL.

---

### 2. DNS lookup
```
nslookup google.com
```
**Purpose:** Generate DNS query traffic for Wireshark capture.
**Protocol produced:** DNS (UDP port 53)
**What we learned:** Fritz!Box (192.168.178.1) is the local DNS resolver. Response returned 142.251.140.174 for google.com.

---

### 3. HTTP HEAD request
```
curl -I http://example.com
```
**Purpose:** Generate HTTP traffic with headers only (no body).
**Protocol produced:** DNS + TCP + HTTP
**What we learned:**
- TCP 3-way handshake: SYN → SYN-ACK → ACK
- HTTP HEAD request visible in packet (method, Host, User-Agent: curl/8.7.1)
- Response: 200 OK, Server: cloudflare, CF-RAY: TXL (Berlin datacenter)
- TCP teardown: FIN-ACK → FIN-ACK → ACK
- Full TCP lifecycle in 10 packets

---

### 4. HTTP file download
```
curl -O http://info.cern.ch/hypertext/WWW/TheProject.html
```
**Purpose:** Download a file over HTTP to observe full content in Wireshark.
**Protocol produced:** DNS + TCP + HTTP
**What we learned:**
- GET request (vs HEAD) transfers actual file content
- Entire HTML source code readable in Wireshark packet (HTTP is unencrypted)
- TCP segmentation observed: 2,450 bytes split into 2 segments (MSS=1,460)
- File name visible in URL but save location NOT visible in network traffic

---

### 5. Public IP check
```
curl ifconfig.me
```
**Purpose:** Discover public IP address (post-NAT).
**What we learned:** Wireshark captures show private IP (pre-NAT). This command reveals the public IP that external servers see.

---

### 6. Find downloaded file
```
ls -la ~/TheProject.html
find ~ -name "TheProject.html" 2>/dev/null
```
**Purpose:** Locate where curl saved the downloaded file.
**Note:** This information is NOT available in Wireshark — network capture shows what was transferred, not where it was saved.

---

## Wireshark Filters Used (in order)

### 7. ICMP filter
```
icmp
```
**Purpose:** Isolate ping traffic from 2,173 total packets.
**Result:** 16 ICMP packets (8 to Fritz!Box + 8 to iMac) + 8 to Google

---

### 8. DNS filter
```
dns
```
**Purpose:** View all DNS queries and responses.
**Result:** Our queries (google.com, example.com) + background app traffic (Spotify, GitHub)

---

### 9. HTTP filter
```
http
```
**Purpose:** View unencrypted web traffic.
**Result:** curl requests + unexpected UPnP traffic to Amazon Fire Stick (192.168.178.97)

---

### 10. ARP filter
```
arp
```
**Purpose:** View Layer 2 MAC address resolution traffic.
**Result:** Normal ARP + suspicious repeated queries from Fire Stick looking for non-existent host (192.168.178.65)

---

### 11. TLS handshake filter
```
tls.handshake
```
**Purpose:** View encrypted connection setup (HTTPS).
**Result:** TLSv1.3 Client/Server Hello packets with SNI revealing destination domains (GitHub, Spotify)

---

### 12. TCP SYN filter
```
tcp.flags.syn == 1
```
**Purpose:** View all TCP connection initiations.
**What `== 1` means:** SYN flag is a single bit — 1 = set (active), 0 = not set. This filter shows all packets where the SYN bit is on.

---

### 13. IP address filter
```
ip.addr == 104.18.27.120
```
**Purpose:** View all traffic to/from example.com's IP.
**Result:** Complete TCP lifecycle — handshake, HTTP request/response, teardown
```
ip.addr == 140.82.121.3
```
**Purpose:** View all traffic to/from GitHub's IP.
**Result:** Multiple parallel TCP connections + TLS handshakes + encrypted Application Data

---

## HTTPS Analysis Commands (GitHub)

### 14. Cipher Suite inspection
No command — clicked Client Hello packet (No. 9615) in Wireshark.
**Location in packet:** TLSv1.3 > Handshake Protocol > Client Hello > Cipher Suites
**Result:** 16 cipher suites offered, ordered strongest to weakest.

### 15. Server cipher selection
No command — clicked Server Hello packet (No. 9646) in Wireshark.
**Location in packet:** TLSv1.3 > Handshake Protocol > Server Hello > Cipher Suite
**Result:** `TLS_AES_128_GCM_SHA256` selected — strong TLS 1.3 cipher.

### 16. JA3 fingerprint
**Found in:** Server Hello packet details
- **JA3 Fullstring:** 771,4865,43-51
- **JA3S Hash:** f4febc55ea12b31ae17cfb7e614afda8
**Purpose:** Unique TLS fingerprint for client/server identification. SOC teams match against known malware JA3 databases.

---

## Key Comparisons Learned

### curl flags
| Flag | Method | What it does |
|:-----|:-------|:-------------|
| (none) | GET | Display content in terminal |
| -I | HEAD | Show only response headers |
| -O | GET | Download with original filename |
| -o name | GET | Download with custom filename |

### HTTP vs HTTPS in Wireshark
| | HTTP | HTTPS |
|:--|:-----|:------|
| Content | Fully readable | "Application Data" — encrypted |
| Headers | Visible (Host, User-Agent) | Hidden after handshake |
| Target site | In Host header | Only in SNI (Client Hello) |
| File contents | Readable in hex dump | Encrypted |

### What Wireshark sees vs doesn't see
| Visible | Not visible |
|:--------|:------------|
| Source/destination IP | File save location |
| File content (HTTP only) | Post-download activity |
| File name (from URL) | Whether file was opened |
| Transfer size and timing | Endpoint processes |