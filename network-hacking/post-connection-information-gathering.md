# Network Hacking - Post Connection Attacks

## Introduction to Post-Connection Attacks

Once I'm on a network — whether I cracked the password or I'm already a legitimate user — I can do a lot more than just browse the internet.

Post-connection attacks target other devices on the same network. The main categories:

- **Information gathering** — discover what devices are on the network and what they're running
- **MITM attacks** — position myself between devices and intercept/modify their traffic

Everything in this section assumes I'm already connected to the target network.

---

# Network Hacking - Post Connection Attacks - Information Gathering

## Installing Windows as a Virtual Machine

For client-side and post-connection attack demos, a Windows VM acts as the target. Windows is the most common OS in real corporate environments, so it's the most relevant target.

### On VirtualBox (Intel/AMD)

```bash
# No command-line install — all GUI
# 1. Download Windows 10/11 ISO from Microsoft
# 2. VirtualBox → New → Windows 10 (64-bit)
# 3. RAM: 2–4GB, Storage: 50GB dynamic
# 4. Attach ISO → boot → install
```

### On Apple Silicon

```bash
# Use UTM with the ARM version of Windows
# Microsoft provides a free ARM64 Windows image for virtual use
# Download from: https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewarm64
```

Keep the Windows VM on the same virtual network as Kali so they can communicate.

---

## Discovering Devices Connected to the Same Network

### Using netdiscover

`netdiscover` sends ARP requests and listens for replies to map out live hosts.

```bash
sudo netdiscover -r 192.168.1.0/24
```

Output shows IP addresses, MAC addresses, and the vendor/manufacturer of each device.

### Using nmap

Nmap is more powerful and gives more detail:

```bash
# Quick ping sweep — find live hosts
sudo nmap -sn 192.168.1.0/24

# Scan a specific host for open ports
sudo nmap 192.168.1.10

# Faster scan
sudo nmap -T4 192.168.1.0/24
```

The `/24` means scan all 256 addresses in that subnet (192.168.1.1 to 192.168.1.254).

---

## Gathering Sensitive Info About Connected Devices (Device Name, Ports, etc.)

### Port scanning with nmap

```bash
# Default scan (top 1000 ports, SYN scan)
sudo nmap -sS 192.168.1.10

# Scan all 65535 ports
sudo nmap -p- 192.168.1.10

# Detect services and versions on open ports
sudo nmap -sV 192.168.1.10

# Detect OS
sudo nmap -O 192.168.1.10

# All of the above together
sudo nmap -sV -O -p- 192.168.1.10
```

### Reading nmap output

```
PORT     STATE  SERVICE  VERSION
22/tcp   open   ssh      OpenSSH 7.9
80/tcp   open   http     Apache httpd 2.4.38
443/tcp  open   https    Apache httpd 2.4.38
3306/tcp open   mysql    MySQL 5.7.26
```

This tells me what software is running and what version. That's directly searchable in vulnerability databases.

---

## Gathering More Sensitive Info (Running Services, Operating System, etc.)

### Aggressive nmap scan

```bash
# -A enables OS detection, version detection, script scanning, and traceroute
sudo nmap -A 192.168.1.10
```

### NSE scripts (Nmap Scripting Engine)

NSE scripts let nmap do specific checks — vulnerability detection, brute-forcing services, enumerating SMB shares, etc.

```bash
# List available scripts
ls /usr/share/nmap/scripts/ | grep smb

# Run a specific script
sudo nmap --script smb-enum-shares 192.168.1.10

# Run all scripts in a category
sudo nmap --script vuln 192.168.1.10
```

### Useful script categories

| Category | What it does |
|---|---|
| `vuln` | Checks for known vulnerabilities |
| `auth` | Tests default/empty credentials |
| `brute` | Brute-forces login services |
| `discovery` | Gathers extra information |
| `safe` | Scripts that won't crash the target |

```bash
# Example: check if SMB is vulnerable to EternalBlue (MS17-010)
sudo nmap --script smb-vuln-ms17-010 192.168.1.10
```

---


_@kayShahbaaz (kayn0x)_
