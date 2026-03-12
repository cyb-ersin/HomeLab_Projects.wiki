# Wireshark Display Filters — Quick Reference

Filters used and learned during Lab 1.

---

## Protocol Filters

| Filter | Shows |
|:-------|:------|
| `icmp` | Ping traffic (Echo Request / Reply) |
| `dns` | DNS queries and responses |
| `http` | Unencrypted web traffic |
| `arp` | ARP requests and replies (MAC resolution) |
| `tls.handshake` | TLS/SSL handshake packets |
| `quic` | QUIC protocol traffic (Google/Spotify) |

## TCP Flag Filters

| Filter | Shows |
|:-------|:------|
| `tcp.flags.syn == 1` | All TCP connection initiations (SYN packets) |
| `tcp.flags.fin == 1` | All TCP connection terminations |
| `tcp.flags.rst == 1` | All TCP resets (aborted connections) |
| `tcp.flags.ack == 1` | All TCP acknowledgments |

## IP Filters

| Filter | Shows |
|:-------|:------|
| `ip.addr == 192.168.178.1` | All traffic to/from specific IP |
| `ip.src == 192.168.178.111` | Traffic FROM specific IP only |
| `ip.dst == 140.82.121.3` | Traffic TO specific IP only |

## Stream Filters

| Filter | Shows |
|:-------|:------|
| `tcp.stream eq 0` | All packets in TCP stream #0 |
| `tcp.stream eq 24` | All packets in TCP stream #24 |

## Combination Filters

| Filter | Shows |
|:-------|:------|
| `http and ip.addr == 104.18.27.120` | HTTP traffic to/from specific IP |
| `dns and ip.src == 192.168.178.111` | DNS queries from MacBook only |
| `tcp.flags.syn == 1 and tcp.flags.ack == 0` | Only SYN (no SYN-ACK) — pure connection requests |
| `tls.handshake.type == 1` | Client Hello packets only |
| `tls.handshake.type == 2` | Server Hello packets only |

## Useful Tips

- Filters are **case sensitive** — `HTTP` won't work, use `http`
- Use `&&` or `and` for combining: `http && ip.addr == 1.2.3.4`
- Use `||` or `or` for alternatives: `http || dns`
- Use `!` or `not` for exclusion: `!arp` (everything except ARP)
- Green filter bar = valid filter, Red = invalid syntax