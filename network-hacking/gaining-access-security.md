# Network Hacking - Gaining Access - Security

## Securing Your Network From Hackers

Now that I understand how these attacks work, I can explain what actually protects against them.

### What doesn't help

| "Security" measure | Why it fails |
|---|---|
| Hiding the SSID | Airodump-ng reveals hidden SSIDs the moment a client connects |
| MAC filtering | MAC addresses are visible in plaintext even on encrypted networks — trivial to spoof |
| WEP encryption | Cryptographically broken. Crackable in minutes. Never use it. |

### What actually helps

**Use WPA2 with a strong passphrase**

A wordlist attack only works if the password is in the list or is weak enough to brute-force. A random 15+ character password makes this computationally infeasible.

```
# Weak — in every wordlist
password123

# Strong — not in any list, brute-force would take centuries
X9!kLm#2vP@qR7nZ
```

**Use WPA3 if the router and devices support it**

WPA3 uses SAE (Simultaneous Authentication of Equals) instead of the pre-shared key handshake. This eliminates the offline dictionary attack entirely — there's no handshake to capture and crack.

WPA3 also uses Protected Management Frames (PMF) by default, which blocks deauthentication attacks.

**Network segmentation**

Put IoT devices, guest devices, and main devices on separate VLANs or SSIDs. If someone gains access to the guest network, they can't reach the main network.

---

## Configuring Wireless Settings for Maximum Security

### Router-level hardening

1. **Disable WPS** — WPS PIN attacks are fast and reliable. There's no reason to have WPS enabled.
2. **Use WPA2-AES or WPA3** — avoid TKIP (older, weaker)
3. **Set a strong admin password** — default router credentials are publicly known
4. **Disable remote management** — no reason to expose the admin panel to the internet
5. **Keep firmware updated** — router vulnerabilities get patched in updates

### WPA2 settings

In the router admin panel (usually `192.168.1.1` or `192.168.0.1`):

- Security mode: **WPA2-Personal** (or WPA3 if available)
- Encryption: **AES** (not TKIP, not TKIP+AES mixed)
- Password: at least 12 characters, mix of upper/lowercase, numbers, and symbols

### Checking what I'm broadcasting

From Kali, I can verify what my own network looks like to an attacker:

```bash
sudo airodump-ng wlan0mon
# Check ENC column — should show WPA2 or WPA3
# Should NOT show WEP or OPN (open)
```

---


_@kayShahbaaz (kayn0x)_
