# Security Concepts

Security concepts and SOC techniques encountered during HomeLab projects.
Mapped to CompTIA Security+ and SOC Analyst skills.

---

## Encryption & TLS

### TLS 1.3 Handshake
| Step | Message | What Happens |
|:-----|:--------|:-------------|
| 1 | Client Hello | Client sends: supported TLS versions, cipher suites, SNI (target hostname) |
| 2 | Server Hello | Server selects cipher suite, sends certificate, encryption begins |

After handshake, all data appears as "Application Data" in Wireshark — unreadable.

### Cipher Suite Structure
Example: `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`

| Component | Meaning |
|:----------|:--------|
| TLS | Protocol |
| ECDHE | Key exchange — Elliptic Curve Diffie-Hellman Ephemeral |
| RSA | Authentication method |
| AES_256 | Encryption algorithm — 256-bit AES |
| GCM | Encryption mode — Galois/Counter Mode |
| SHA384 | Hash algorithm — integrity verification |

### Strong vs Weak Ciphers
| | Strong | Weak |
|:--|:-------|:-----|
| Mode | GCM (modern) | CBC (known vulnerabilities — POODLE, BEAST) |
| Hash | SHA-256 / SHA-384 | SHA-1 (considered broken) |
| Key exchange | ECDHE (forward secrecy) | RSA static (no forward secrecy) |

**Observed in:** Lab 1 — GitHub selected `TLS_AES_128_GCM_SHA256` (strong). 
Weak cipher `AES_128_CBC_SHA` was offered but not selected.

### QUIC Protocol
- Developed by Google
- Runs over UDP instead of TCP
- Combines transport + encryption in one protocol
- Faster than TCP + TLS (zero round-trip handshake possible)
- Growing challenge for SOC teams — harder to inspect

**Observed in:** Lab 1 — Spotify and Google services using QUIC alongside TLSv1.3

---

## SNI (Server Name Indication)

### What It Is
SNI is a field inside the TLS Client Hello that contains the target hostname.
It is sent **before encryption begins**, so it's readable in Wireshark.

### Why SOC Teams Care
Even when all content is encrypted, SNI reveals where the connection is going.

**Example from Lab 1:**
| SNI | Indicates |
|:----|:----------|
| api.github.com | GitHub API connection |
| spclient.wg.spotify.com | Spotify client activity |
| evil-c2-server.xyz | 🚨 Potential malware C2 communication |

### Limitation
Some modern protocols (QUIC, ECH) can encrypt SNI too — 
making network-level monitoring increasingly difficult.

---

## JA3 / JA3S Fingerprinting

### What It Is
JA3 creates an MD5 hash from five fields in the TLS Client Hello:
1. TLS version
2. Cipher suites
3. Extensions
4. Elliptic curves
5. EC point formats

This hash is a unique "fingerprint" for the TLS client.

### SOC Application
Different software produces different JA3 hashes:
| Software | JA3 Hash | Risk |
|:---------|:---------|:-----|
| Chrome browser | abc123... | Normal |
| Firefox browser | def456... | Normal |
| Cobalt Strike (attack tool) | xyz789... | 🚨 Known malware |
| Custom Python script | ghi012... | ⚠️ Suspicious |

SOC teams maintain JA3 blacklists — if a known malware hash appears on the network, alert triggers.

**JA3S** is the same concept for Server Hello — fingerprints the server.

**Observed in:** Lab 1 — JA3S hash `f4febc55ea12b31ae17cfb7e614afda8` for GitHub.

---

## C2 (Command & Control)

### What It Is
When malware infects a device, it needs to receive instructions from the attacker.
The server it communicates with is the **C2 (Command & Control) server**.

### How It Works
```
[Attacker] → [C2 Server] ← → [Infected Device]
                               Malware "phones home"
                               to check for new commands
```

### Beaconing
Malware connects to C2 at regular intervals (e.g., every 60 seconds).
This regular pattern is called **beaconing** and is a key detection method.

### Detection Techniques
| Method | What SOC Looks For |
|:-------|:-------------------|
| DNS monitoring | Queries to suspicious/random domains |
| SNI inspection | Known malicious domains in TLS Client Hello |
| JA3 matching | Known malware TLS fingerprints |
| Beacon detection | Regular-interval connections to same IP |
| Traffic volume | Unusual data transfers (exfiltration) |
| User-Agent | Non-browser tools in HTTP headers |

### Connection to Lab 1
All traffic we observed was legitimate. But the same techniques we used 
(DNS analysis, SNI inspection, ARP monitoring, HTTP header review) are 
exactly what SOC analysts use to find C2 traffic hiding in normal network activity.

---

## HTTP Security

### Why HTTP Is Insecure
In Lab 1, we downloaded a web page over HTTP and observed:
- Full HTML content readable in Wireshark
- Request headers visible (Host, User-Agent)
- Response headers visible (Server type, technology stack)

**Anyone on the same network running Wireshark can read everything.**

If this were a login page, the username and password would be visible in plain text.

### Information Leakage via Headers
| Header | What It Reveals | Risk |
|:-------|:---------------|:-----|
| Server: cloudflare | Infrastructure provider | Attacker knows what to target |
| CF-RAY: TXL | Geographic location (Berlin) | Physical location inference |
| User-Agent: curl/8.7.1 | Tool used for request | Identifies non-browser activity |

### SOC Detection: User-Agent Analysis
Non-browser User-Agents in HTTP logs are potential indicators of:
- Automated scanning (curl, wget)
- Vulnerability assessment (nikto, sqlmap)
- Malware communication (python-requests, custom tools)

**Observed in:** Lab 1 — `User-Agent: curl/8.7.1` visible in HTTP request.

---

## Network Security Concepts

### Default Deny vs Default Allow
| Approach | Meaning | Example |
|:---------|:--------|:--------|
| Default deny | Block everything, allow only what's needed | iMac (UFW active, 0 open ports) |
| Default allow | Allow everything, block known threats | Fritz!Box (9 ports open by default) |

**Best practice:** Default deny. Only open ports when a service requires it.

**Observed in:** Lab 0 — iMac had 0 open ports (default deny), Fritz!Box had 9 (default allow).

### Attack Surface
The number of potential entry points an attacker can target.
More open ports = larger attack surface.

| Device | Open Ports | Attack Surface |
|:-------|:-----------|:---------------|
| Fritz!Box | 9 (FTP, SMB, HTTP, SIP...) | Large |
| iMac | 0 (UFW active) | Minimal |

### Risky Protocols Found in Lab 0
| Protocol | Port | Risk |
|:---------|:-----|:-----|
| FTP | 21 | Sends credentials in clear text |
| SMB | 445 | Historically exploited (EternalBlue / WannaCry) |
| HTTP | 80 | Unencrypted management access |
| NetBIOS | 139 | Legacy protocol, unnecessary attack surface |

---

## Passive vs Active Techniques

### Active (generates traffic — detectable)
| Technique | Tool | Example |
|:----------|:-----|:--------|
| Port scanning | nmap | Sends packets to discover services |
| Ping sweep | nmap -sn | ICMP requests to find hosts |
| Vulnerability scan | Nessus, OpenVAS | Tests for known weaknesses |

### Passive (observes only — stealthy)
| Technique | Tool | Example |
|:----------|:-----|:--------|
| Traffic capture | Wireshark | Observe packets without generating traffic |
| Device identification | Wireshark | Identify devices by their traffic patterns |
| OS fingerprinting | TTL analysis | Determine OS from TTL values |

**Observed in:** Lab 0 used active techniques (nmap). 
Lab 1 used passive techniques (Wireshark) and identified the Amazon Fire Stick 
without sending a single packet to it.

---

## SOC Tool Layers

| Layer | What It Monitors | Tools | Analogy |
|:------|:----------------|:------|:--------|
| Network | Traffic between devices | Wireshark, Snort, Suricata | Security cameras on the road |
| Endpoint | Activity on individual devices | CrowdStrike, SentinelOne, Defender | Security cameras inside the building |
| Correlation | Combines all data for alerting | Splunk, Wazuh, Graylog (SIEM) | Security guard watching all cameras |
| Intelligence | Known threat indicators | MISP, VirusTotal, Recorded Future | Most wanted list |

> **Wireshark** answers "what crossed the network"
> **EDR** answers "what happened on the machine"
> **SIEM** combines both to answer "is this an attack?"

---

## Capture Point Principle

Where you capture traffic determines what you see.
```
[MacBook] ← Wireshark captures here (pre-NAT, private IP visible)
    |
[Fritz!Box] ← NAT happens here
    |
[Internet] ← External servers see public IP only
```

In a SOC environment, sensor placement is critical:
- **Before firewall:** See all traffic including blocked attempts
- **After firewall:** See only allowed traffic
- **On endpoint:** See decrypted content but not other devices

**Observed in:** Lab 1 — Wireshark showed private IP (192.168.178.111) 
in packets to Google, not the public IP.