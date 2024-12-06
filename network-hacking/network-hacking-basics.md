# Network Hacking - Basics

## Introduction to Network Hacking / Penetration Testing

Network hacking in the ethical sense means testing Wi-Fi networks and connected devices for weaknesses. The process follows a general flow:

1. **Pre-connection** — before associating with any network, gather info and run passive/active attacks
2. **Gaining access** — crack the network key or exploit the authentication
3. **Post-connection** — once on the network, intercept traffic and gather information

Everything in this section assumes I'm using a wireless adapter that supports monitor mode and packet injection. Not all adapters do — built-in laptop Wi-Fi usually doesn't work for this.

---

## Network Basics

### How wireless networks work

Devices communicate wirelessly using radio frequencies. A router (access point) broadcasts a network name (SSID) and devices connect to it using a shared key (WPA2 password, for example).

Data travels in **packets**. Each packet has a source MAC, destination MAC, and payload. In a wireless environment, these packets travel through the air — anyone nearby with the right hardware can capture them.

### Key terms

| Term | Meaning |
|---|---|
| SSID | Network name (e.g. "HomeWifi") |
| BSSID | MAC address of the access point |
| Channel | Frequency sub-band the network uses (1–13 for 2.4GHz) |
| Beacon frame | Broadcast packet an AP sends to announce itself |
| Station | Any device connected to the network |

### Frequency bands

| Band | Channels | Range | Speed |
|---|---|---|---|
| 2.4 GHz | 1–13 | Longer | Slower |
| 5 GHz | 36–165 | Shorter | Faster |

---

## Connecting a Wireless Adapter to Kali

Most built-in Wi-Fi cards don't support monitor mode or packet injection. I need an external USB wireless adapter that does.

Popular adapters that work well with Kali:
- Alfa AWUS036ACH
- Alfa AWUS036NHA
- TP-Link TL-WN722N (v1 only — v2/v3 use a different chipset)

### Connecting to VirtualBox

```bash
# 1. Plug in the USB adapter
# 2. In VirtualBox: Devices → USB → select the adapter
# 3. Verify it appears in Kali:
ifconfig
# or
ip a
# Should see a new interface like wlan0 or wlan1
```

### Installing drivers if needed

```bash
sudo apt update
sudo apt install realtek-rtl88xxau-dkms  # for Alfa AWUS036ACH and similar
```

---

## What is MAC Address & How to Change It

### What is a MAC address?

A MAC (Media Access Control) address is a hardware identifier assigned to every network interface. It looks like this: `aa:bb:cc:dd:ee:ff` — 6 pairs of hex digits.

It operates at Layer 2 (Data Link layer) of the OSI model. Routers and switches use MAC addresses to direct traffic on a local network.

The first 3 bytes identify the manufacturer (OUI). The last 3 bytes are device-specific.

### Why change it?

- Anonymity — my real MAC won't appear in router logs
- Bypass MAC filtering — if a network only allows specific MACs, spoofing one gets around that

### How to change it

```bash
# Bring the interface down
sudo ifconfig wlan0 down

# Change the MAC address
sudo ifconfig wlan0 hw ether 00:11:22:33:44:55

# Bring it back up
sudo ifconfig wlan0 up

# Verify
ifconfig wlan0
```

Using `macchanger`:

```bash
sudo apt install macchanger

sudo ifconfig wlan0 down
sudo macchanger -r wlan0        # assign a random MAC
sudo macchanger -m 00:11:22:33:44:55 wlan0  # assign a specific MAC
sudo ifconfig wlan0 up
```

> The MAC change is temporary. It resets after a reboot.

---

## Wireless Modes (Managed & Monitor)

### Managed mode

The default mode. The adapter connects to a specific access point and only processes packets addressed to it.

```bash
iwconfig wlan0
# Mode: Managed
```

### Monitor mode

The adapter captures all wireless packets in range, regardless of destination. This is required for sniffing and injection attacks.

```bash
# Method 1 — using airmon-ng
sudo airmon-ng start wlan0
# Creates a new interface, usually wlan0mon

# Verify
iwconfig wlan0mon
# Mode: Monitor

# To stop monitor mode
sudo airmon-ng stop wlan0mon
```

```bash
# Method 2 — manual
sudo ifconfig wlan0 down
sudo iwconfig wlan0 mode monitor
sudo ifconfig wlan0 up

# Verify
iwconfig wlan0
# Mode: Monitor
```

> Some processes interfere with monitor mode. Kill them first:
> `sudo airmon-ng check kill`

---


_@kayShahbaaz (kayn0x)_
