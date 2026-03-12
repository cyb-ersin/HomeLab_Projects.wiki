# Tools Reference

Overview of all tools used across HomeLab projects.

---

## Network Analysis Tools

### Wireshark
| | |
|:--|:--|
| **Type** | GUI packet analyzer |
| **OS** | macOS, Linux, Windows |
| **Install** | `brew install --cask wireshark` |
| **Used in** | Lab 1 |
| **Purpose** | Capture and analyze live network traffic at packet level |

**What it shows you:**
- Every packet entering/leaving your network interface
- Protocol details (Ethernet, IP, TCP, UDP, HTTP, DNS, TLS)
- Packet contents (readable for unencrypted protocols)
- Connection patterns and timing

**What it cannot show:**
- Where downloaded files are saved on disk
- What happens after data reaches the endpoint
- Content of encrypted (HTTPS/TLS) traffic

**SOC role:** Primary tool for network forensics, incident investigation, and traffic analysis.

---

### Nmap
| | |
|:--|:--|
| **Type** | Command-line network scanner |
| **OS** | macOS, Linux, Windows |
| **Install** | `brew install nmap` |
| **Used in** | Lab 0 |
| **Purpose** | Host discovery, port scanning, service detection, OS fingerprinting |

**Key scan types:**
| Scan | Flag | What it does |
|:-----|:-----|:-------------|
| Ping scan | -sn | Find active hosts without port scanning |
| Service scan | -sV | Detect service versions on open ports |
| TCP connect | -sT | Full TCP handshake (no sudo needed) |
| SYN scan | -sS | Half-open scan, stealthier (sudo required) |
| OS detection | -O | Guess target operating system |

**SOC role:** Reconnaissance tool — used by both attackers (to find targets) and defenders (to audit their own network).

---

### tcpdump / tshark
| | |
|:--|:--|
| **Type** | Command-line packet capture |
| **OS** | macOS, Linux |
| **Purpose** | Lightweight packet capture without GUI |

**tshark** is Wireshark's terminal version. Useful for:
- Capturing on remote servers (no GUI available)
- Scripted/automated packet analysis
- Extracting specific fields (like JA3 hashes)
```
tshark -r capture.pcapng -Y "tls.handshake.type == 1" -T fields -e ip.src -e tls.handshake.ja3
```

---

### curl
| | |
|:--|:--|
| **Type** | Command-line HTTP client |
| **OS** | macOS, Linux (pre-installed) |
| **Used in** | Lab 1 |
| **Purpose** | Make HTTP/HTTPS requests from terminal |

**SOC role:** Used for testing web services, downloading samples, and API interaction. Also commonly seen in attack tools — its User-Agent string is a SOC detection indicator.

---

## System Tools

### Homebrew
| | |
|:--|:--|
| **Type** | Package manager for macOS |
| **Purpose** | Install, update, and manage software from terminal |
| **Used in** | Lab 0, Lab 1 |

macOS equivalent of `apt` (Ubuntu) or `yum` (CentOS).

### UFW (Uncomplicated Firewall)
| | |
|:--|:--|
| **Type** | Linux firewall management tool |
| **OS** | Ubuntu / Debian |
| **Used in** | Lab 0 |
| **Purpose** | Simple interface for managing iptables firewall rules |

---

## SOC Tool Ecosystem (Context)

Tools used in this lab are part of a larger SOC toolkit:

| Layer | Tool Type | Examples | What It Monitors |
|:------|:----------|:---------|:----------------|
| Network | Packet capture | Wireshark, tcpdump | Raw network traffic |
| Network | IDS/IPS | Snort, Suricata | Known attack patterns |
| Network | Scanner | Nmap | Host/port discovery |
| Endpoint | EDR | CrowdStrike, SentinelOne | File activity, processes, behavior |
| Correlation | SIEM | Splunk, Wazuh, Graylog | Combines all data sources for alerting |
| Intelligence | Threat Intel | MISP, VirusTotal | Known malicious IPs, domains, hashes |

> Wireshark answers "what crossed the network."
> EDR answers "what happened on the machine."  
> SIEM combines both to answer "is this an attack?"