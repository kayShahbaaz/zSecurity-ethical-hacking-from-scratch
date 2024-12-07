# Network Hacking - Detection & Security

## Detecting ARP Poisoning Attacks

ARP poisoning leaves traces. The main indicator is seeing two different IP addresses mapped to the same MAC, or a MAC address that suddenly appears for the gateway.

### Manual check

```bash
# View the ARP table
arp -a
# or
ip neigh show
```

Look for:
- Two entries with the same MAC but different IPs
- The gateway IP mapped to an unfamiliar MAC

### Using XArp

XArp is a GUI tool that monitors ARP activity and alerts on suspicious changes. It's available for Windows and Linux.

### Using arpwatch

`arpwatch` runs as a daemon and monitors the ARP table. It sends an alert when a MAC/IP mapping changes.

```bash
sudo apt install arpwatch
sudo systemctl start arpwatch
# Logs to /var/log/syslog
tail -f /var/log/syslog | grep arpwatch
```

---

## Detecting Suspicious Activities In The Network

### Signs of a MITM attack in progress

- Unusually high latency (traffic is routing through an extra hop)
- ARP table entries changing unexpectedly
- SSL certificate warnings (SSLstrip attempts cause cert mismatch warnings)
- Unknown devices appearing in the network

### Network-level detection

```bash
# On Linux — check for ARP anomalies in real time
sudo arpwatch -i eth0

# Scan for hosts with multiple IPs or suspicious MACs
sudo nmap -sn 192.168.1.0/24
```

### Intrusion Detection Systems (IDS)

Tools like **Snort** and **Suricata** can detect MITM patterns, ARP floods, and other anomalies automatically.

```bash
sudo apt install snort
```

---

## Preventing MITM Attacks - Method 1

### Static ARP entries

The cleanest fix for a small network: set static ARP entries. This tells the OS "this IP always maps to this MAC — ignore any ARP updates."

```bash
# Add a static ARP entry on Linux
sudo arp -s 192.168.1.1 AA:BB:CC:DD:EE:FF

# On Windows (admin CMD)
netsh interface ip add neighbors "Ethernet" 192.168.1.1 AA-BB-CC-DD-EE-FF
```

The downside: it's a manual process and doesn't scale to large networks.

### Dynamic ARP Inspection (DAI)

On managed switches, DAI validates ARP packets against a DHCP snooping binding table. Any ARP packet that doesn't match a known IP/MAC binding gets dropped.

This is the enterprise solution — configure it on the switch, not individual hosts.

---

## Preventing MITM Attacks - Method 2

### Encrypt everything end-to-end

Even if someone runs a MITM, if all traffic is encrypted, they can only see ciphertext.

- **Use HTTPS everywhere** — browser extensions like "HTTPS Everywhere" or use a browser that defaults to HTTPS
- **Use a VPN** — all traffic between me and the VPN server is encrypted, including DNS queries
- **Use SSH for remote access** — not Telnet, not FTP
- **Use encrypted messaging apps** — Signal, not SMS

### VPN for network-level protection

When connected to a VPN, even a successful MITM on the local network only captures encrypted VPN tunnel traffic. The attacker can see I'm using a VPN and who I'm connected to, but not what I'm doing.

```bash
# Check if VPN is working — my traffic should exit from the VPN's IP
curl ifconfig.me
# Should show VPN server's IP, not my local network's public IP
```

### Summary of defenses

| Attack | Defense |
|---|---|
| ARP poisoning | Static ARP entries, DAI on switches, arpwatch |
| DNS spoofing | DNSSEC, DNS-over-HTTPS |
| SSL stripping | HSTS preloading, modern browsers |
| Traffic sniffing | End-to-end encryption (HTTPS, VPN, SSH) |
| Fake AP | VPN (encrypts traffic even on rogue APs) |

---


_@kayShahbaaz (kayn0x)_
