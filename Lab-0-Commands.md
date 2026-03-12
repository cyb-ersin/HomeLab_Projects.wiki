# Lab 0 — Commands Reference
📅 March 12, 2026 | Network Discovery & Port Analysis

## 🔍 Network Information

| Command | What it does |
|---------|-------------|
| `ifconfig en0` | Shows IP, MAC, subnet on macOS |
| `ip addr show | grep "inet "` | Shows IP address on Linux |
| `netstat -nr | grep default` | Shows default gateway |

## 📡 Device Discovery

| Command | What it does |
|---------|-------------|
| `arp -a` | Lists all known devices (IP + MAC) |
| `ping [IP]` | Tests if a device is reachable |
| `ping [broadcast IP]` | Forces all devices to respond |

## 🖥️ System Information (Linux)

| Command | What it does |
|---------|-------------|
| `sudo dmidecode -s system-product-name` | Shows machine model |
| `cat /sys/class/dmi/id/product_name` | Alternative model check |
| `lsblk -o NAME,SIZE,TYPE,MODEL` | Shows disk info |
| `lsb_release -a` | Shows OS version |
| `free -h` | Shows RAM info |
| `df -h` | Shows disk space |
| `hostnamectl` | Shows system overview |

## 🔎 Nmap Scanning

| Command | What it does |
|---------|-------------|
| `sudo nmap -sn [network/CIDR]` | Host discovery — finds active devices |
| `sudo nmap -sV [IP]` | Port scan + service version detection |

## 🔒 Security

| Command | What it does |
|---------|-------------|
| `sudo ufw status` | Checks firewall status (Ubuntu) |

## 🛠️ Tool Management (macOS)

| Command | What it does |
|---------|-------------|
| `brew --version` | Checks if Homebrew is installed |
| `brew install [tool]` | Installs a tool via Homebrew |
| `nmap --version` | Checks nmap version |

## 💡 Key Lessons
- `arp -a` shows cached entries only — broadcast ping first for complete results
- `sudo` required for nmap to see MAC addresses
- FTP (21), SMB (139/445) are high-risk ports on home routers
- "filtered" in nmap means firewall is blocking — this is good
- Private IPs (192.168.x.x) are not routable from internet