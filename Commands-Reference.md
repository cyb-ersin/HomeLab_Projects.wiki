# Commands Reference

All commands used across HomeLab projects, organized by category.

---

## Network Information

### ifconfig (macOS)
```
ifconfig en0
```
**What it does:** Shows network configuration for a specific interface.
**Key output:** IP address (inet), MAC address (ether), subnet mask (netmask).
**Used in:** Lab 0
**OS:** macOS

### ip addr show (Linux)
```
ip addr show
ip addr show | grep "inet "
```
**What it does:** Shows IP addresses assigned to all network interfaces.
**Piping with grep:** Filters output to show only IPv4 addresses.
**Used in:** Lab 0
**OS:** Linux (Ubuntu)

### netstat
```
netstat -nr | grep default
```
**What it does:** Shows routing table. Filtering for "default" reveals the default gateway.
**Used in:** Lab 0
**OS:** macOS / Linux

---

## Device Discovery & Scanning

### ping
```
ping -c 4 192.168.178.1          # Ping specific host, 4 packets
ping -c 4 google.com              # Ping by hostname
ping 192.168.178.255              # Broadcast ping — forces all devices to respond
```
**What it does:** Sends ICMP Echo Request packets to test connectivity.
**Key flags:**
| Flag | Meaning |
|:-----|:--------|
| -c 4 | Send exactly 4 packets then stop |

**What you learn from output:**
| Field | Meaning |
|:------|:--------|
| ttl=64 | Time to Live — decreases by 1 per router hop |
| time=10ms | Round-trip latency |
| 0% packet loss | Target is reachable and healthy |

**TTL starting values (OS fingerprinting):**
| Starting TTL | Typical OS |
|:---:|:---|
| 64 | Linux / macOS |
| 128 | Windows |
| 255 | Network devices |

**Used in:** Lab 0, Lab 1

### arp
```
arp -a
```
**What it does:** Shows the ARP table — all known IP-to-MAC address mappings.
**Key insight:** If multiple IPs share one MAC address, a Layer 2 device (repeater, bridge) is between them.
**Used in:** Lab 0, Lab 1

### nmap
```
nmap --version                           # Check installation
sudo nmap -sn 192.168.178.0/24          # Host discovery — find active devices
sudo nmap -sV 192.168.178.1             # Port scan + service version detection
```
**What it does:** Network scanner for host discovery, port scanning, and service detection.
**Key flags:**
| Flag | Meaning |
|:-----|:--------|
| -sn | Ping scan only — no port scan, just find who's online |
| -sV | Service version detection — identify what's running on open ports |
| sudo | Required to see MAC addresses and use raw sockets |
| /24 | CIDR notation — scan all 254 hosts in the subnet |

**Used in:** Lab 0

---

## DNS

### nslookup
```
nslookup google.com
```
**What it does:** Queries DNS to resolve a domain name to an IP address.
**Used in:** Lab 1

---

## HTTP / Web Requests

### curl
```
curl http://site.com                     # GET — display page content in terminal
curl -I http://site.com                  # HEAD — show only response headers
curl -O http://site.com/file.html        # GET + save file with original name
curl -o custom.html http://site.com      # GET + save file with custom name
```
**What it does:** Transfers data to/from a server using various protocols.
**Key flags:**
| Flag | Meaning |
|:-----|:--------|
| -I | HEAD request — headers only, no body |
| -O | Download and save with original filename |
| -o name | Download and save with custom filename |

**SOC relevance:** curl appears in User-Agent headers. SOC analysts flag non-browser User-Agents (curl, wget, python-requests) as potential reconnaissance tools.
**Used in:** Lab 1

---

## System Information (Linux)

### lsb_release
```
lsb_release -a
```
**What it does:** Shows Linux distribution info (name, version, codename).
**Used in:** Lab 0

### dmidecode
```
sudo dmidecode -s system-product-name
```
**What it does:** Reads hardware info from system BIOS — shows machine model.
**Alternative:** `cat /sys/class/dmi/id/product_name`
**Used in:** Lab 0

### lsblk
```
lsblk -o NAME,SIZE,TYPE,MODEL
```
**What it does:** Lists block devices (disks) with size, type, and model name.
**Used in:** Lab 0

### free
```
free -h
```
**What it does:** Shows RAM usage (total, used, free) in human-readable format.

### df
```
df -h
```
**What it does:** Shows disk space usage in human-readable format.

---

## Firewall

### ufw (Linux)
```
sudo ufw status
```
**What it does:** Shows UFW firewall status and active rules.
**Used in:** Lab 0

---

## Package Management

### Homebrew (macOS)
```
brew --version                          # Check if Homebrew is installed
brew install nmap                       # Install terminal tool (formula)
brew install --cask wireshark           # Install GUI application (cask)
brew list --cask | grep wireshark       # Verify cask installation
```
**Formula vs Cask:**
| Type | What it installs | Example |
|:-----|:----------------|:--------|
| Formula | Command-line tools | nmap, wget, git |
| Cask | GUI applications | Wireshark, Firefox, VS Code |

**Used in:** Lab 0, Lab 1

---

## macOS Specific

### open
```
open -a Wireshark                       # Open GUI app from terminal
```
**What it does:** Opens applications or files from the terminal.

### find
```
find ~ -name "TheProject.html" 2>/dev/null
```
**What it does:** Searches for files by name. `2>/dev/null` hides error messages.
**Used in:** Lab 1

### Force Quit
```
Cmd + Option + Esc                      # Force quit menu (like Task Manager)
```

### Spotlight
```
Cmd + Space                             # Quick search / app launcher
```

---

## Public IP Check
```
curl ifconfig.me
```
**What it does:** Returns your public IP address (the IP your router uses on the internet).
**Context:** Wireshark captures show private IP (before NAT). This command shows the public IP (after NAT).