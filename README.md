# 📡 Network Scanner Tool

A browser-based network scanning simulator that demonstrates host discovery, port enumeration, and security alerting — core skills for IT and networking roles.

## Features

- 🖥️ **Host Discovery** — simulates ping sweep across a subnet (e.g. 192.168.1.0/24)
- 🔌 **Port Scanning** — enumerates open TCP ports per host
- ⚠️ **Security Alerts** — flags risky open ports (Telnet, FTP, RDP exposure, SMB, etc.)
- 📊 **Live stats dashboard** — hosts up/down, open ports, warning count
- 📖 **Port Reference Table** — common ports with security notes
- 🖥️ **Animated scan log** — simulates real terminal output

## Simulated Network

The tool scans a demo `192.168.1.0/24` subnet and discovers:

| Host | Device | Key Ports |
|------|--------|-----------|
| 192.168.1.1 | Cisco Router / Gateway | 80, 443, 22 |
| 192.168.1.10 | Dell Windows Server | 80, 443, 3389, 445, 135 |
| 192.168.1.20/21 | Lenovo Workstations | 3389, 445 |
| 192.168.1.30 | HP Network Printer | 80, 443, 9100 |
| 192.168.1.50 | Synology NAS | 22, 80, 443, 5000 |
| 192.168.1.100 | Raspberry Pi (unknown) | 22, 80 |
| 192.168.1.200 | Axis IP Camera | 80, 443, 554 |

## How to Use

1. Clone the repository
2. Open `index.html` in any browser
3. Set your desired IP range and scan type
4. Click **▶ Start Scan**
5. Review discovered hosts, open ports, and security alerts

## Scan Types

| Mode | Description |
|------|-------------|
| Ping Sweep | Discovers live hosts only (no port data) |
| Port Scan | Returns open ports per host |
| Full Scan | Complete host + port enumeration |

## Technologies

- HTML5, CSS3, Vanilla JavaScript
- No dependencies, no server required
- Simulated scanning — no actual network traffic generated

> **Note:** This is a demonstration/educational tool. Real network scanning requires tools such as Nmap and appropriate authorization to scan any network.

## Real-World Equivalent

This project demonstrates understanding of tools like:
- `nmap -sn 192.168.1.0/24` (ping sweep)
- `nmap -p 1-1024 192.168.1.0/24` (port scan)
- `nmap -A 192.168.1.10` (full OS/service detection)

---
*Part of my IT portfolio — also see: [PC Troubleshooting Knowledge Base](#) and [IT Asset Management System](#)*
