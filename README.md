# zSecurity - Ethical Hacking From Scratch

Personal study notes for the zSecurity "Learn Ethical Hacking From Scratch" course. As I go through each section — commands, concepts, examples, and reminders to myself.

> These notes are for learning and ethical/authorized security testing only.

---

## Repo Structure

```
zSecurity-ethical-hacking-from-scratch/
│
├── README.md
│
├── course-introduction/
│   └── course-introduction.md
│
├── setting-up-a-hacking-lab/
│   └── setting-up-a-hacking-lab.md
│
├── linux-basics/
│   └── linux-basics.md
│
├── network-hacking/
│   ├── network-hacking-basics.md
│   ├── pre-connection-attacks.md
│   ├── gaining-access-wep-cracking.md
│   ├── gaining-access-wpa-wpa2-cracking.md
│   ├── gaining-access-security.md
│   ├── post-connection-attacks-intro.md
│   ├── post-connection-information-gathering.md
│   ├── post-connection-mitm-attacks.md
│   └── detection-and-security.md
│
├── gaining-access-to-computers/
│   ├── gaining-access-intro.md
│   ├── server-side-attacks.md
│   ├── client-side-attacks.md
│   ├── social-engineering.md
│   └── hacking-outside-local-network.md
│
├── post-exploitation/
│   └── post-exploitation.md
│
└── website-hacking/
    ├── website-hacking-intro-and-info-gathering.md
    ├── file-upload-code-execution-file-inclusion.md
    ├── sql-injection-vulnerabilities.md
    ├── xss-vulnerabilities.md
    └── discovering-vulnerabilities-automatically.md
    
```

---

## Brief Overview

### Course Introduction
- [Course Introduction](./course-introduction/course-introduction.md)
  - Teaser — Hacking Windows 11 & Accessing the Webcam
  - Course Introduction & Overview
  - What Is Hacking & Why Learn It?

---

### Setting Up a Hacking Lab
- [Setting Up a Hacking Lab](./setting-up-a-hacking-lab/setting-up-a-hacking-lab.md)
  - Lab Overview
  - Initial Preparation
  - Installing Kali Linux on Windows, macOS (Intel & Silicon), Linux

---

### Linux Basics
- [Linux Basics](./linux-basics/linux-basics.md)
  - Kali Basics
  - The Terminal & Linux Commands

---

### Network Hacking
- [Network Hacking Basics](./network-hacking/network-hacking-basics.md)
  - Introduction to Network Hacking / Penetration Testing
  - Network Basics
  - Connecting a Wireless Adapter to Kali
  - What is MAC Address & How to Change It
  - Wireless Modes (Managed & Monitor)

- [Pre Connection Attacks](./network-hacking/pre-connection-attacks.md)
  - Packet Sniffing Basics
  - WiFi Bands — 2.4GHz & 5GHz Frequencies
  - Targeted Packet Sniffing
  - Deauthentication Attack

- [Gaining Access — WEP Cracking](./network-hacking/gaining-access-wep-cracking.md)
  - Gaining Access Introduction
  - Theory Behind Cracking WEP Encryption
  - WEP Cracking Basics
  - Fake Authentication Attack
  - ARP Request Replay Attack

- [Gaining Access — WPA / WPA2 Cracking](./network-hacking/gaining-access-wpa-wpa2-cracking.md)
  - Introduction to WPA and WPA2 Cracking
  - Hacking WPA & WPA2 Without a Wordlist (PMKID)
  - Capturing the Handshake
  - Creating a Wordlist
  - Cracking WPA & WPA2 Using a Wordlist Attack

- [Gaining Access — Security](./network-hacking/gaining-access-security.md)
  - Securing Your Network From Hackers
  - Configuring Wireless Settings for Maximum Security

- [Post Connection Attacks — Intro](./network-hacking/post-connection-attacks-intro.md)
  - Introduction to Post-Connection Attacks

- [Post Connection Attacks — Information Gathering](./network-hacking/post-connection-information-gathering.md)
  - Installing Windows as a Virtual Machine
  - Discovering Devices Connected to the Same Network
  - Gathering Sensitive Info About Connected Devices
  - Gathering More Sensitive Info (Running Services, OS)

- [Post Connection Attacks — MITM Attacks](./network-hacking/post-connection-mitm-attacks.md)
  - What is ARP Poisoning?
  - Intercepting Network Traffic
  - Bettercap Basics
  - ARP Spoofing Using Bettercap
  - Spying on Network Devices
  - Creating a Custom Spoofing Script
  - Bypassing HTTPS
  - DNS Spoofing
  - Injecting Javascript Code
  - Graphical Interface (Bettercap Web UI)
  - Wireshark Overview, Sniffing, Filters, Password Capture
  - Creating a Fake Access Point (Honeypot)

- [Network Hacking — Detection & Security](./network-hacking/detection-and-security.md)
  - Detecting ARP Poisoning Attacks
  - Detecting Suspicious Activities In The Network
  - Preventing MITM Attacks — Methods 1 & 2

---

### Gaining Access To Computers
- [Gaining Access Introduction](./gaining-access-to-computers/gaining-access-intro.md)

- [Server Side Attacks](./gaining-access-to-computers/server-side-attacks.md)
  - Installing Metasploitable as a Virtual Machine
  - Introduction to Server-Side Attacks
  - Basic Information Gathering & Exploitation
  - Hacking a Remote Server Using a Basic Metasploit Exploit
  - Exploiting a Code Execution Vulnerability
  - Nexpose — Installing, Scanning, Analysing Results & Reports
  - Server-Side Attacks Conclusion

- [Client Side Attacks](./gaining-access-to-computers/client-side-attacks.md)
  - Introduction to Client-Side Attacks
  - Backdoors and Payloads Basics
  - Creating Your Own Backdoor
  - Listening for Backdoor Connections
  - Hacking Windows 11 Using Your Own Backdoor
  - How to Bypass Anti-Virus Programs

- [Social Engineering](./gaining-access-to-computers/social-engineering.md)
  - Introduction to Social Engineering
  - Maltego Basics
  - Discovering Websites, Links & Social Accounts
  - Discovering Twitter Friends & Associated Accounts
  - Discovering Emails of the Target's Friends
  - Analysing Info & Building an Attack Strategy
  - Intro to Trojans
  - Compiling & Changing Trojan's Icon
  - Spoofing .exe Extension
  - Email Spoofing (SMTP Setup, Sender Spoofing, Methods)
  - BeEF — Overview, Hooking, Commands, Password Theft, Fake Prompts
  - Detecting Trojans (Manually & Sandbox)

- [Hacking Outside The Local Network](./gaining-access-to-computers/hacking-outside-local-network.md)
  - Overview of the Setup
  - Generating a Backdoor That Works Outside the Network
  - Configuring The Router To Forward Connections To Kali
  - Using BeEF Outside The Network

---

### Post Exploitation
- [Post Exploitation](./post-exploitation/post-exploitation.md)
  - Introduction to Post Exploitation
  - Meterpreter Basics
  - Accessing the System Commands
  - Maintaining Access (Persistence)
  - Spying — Key Strikes & Screenshots
  - Pivoting — Theory
  - Pivoting — Using a Hacked System to Hack Into Other Systems

---

### Website Hacking
- [Website Hacking Intro & Information Gathering](./website-hacking/website-hacking-intro-and-info-gathering.md)
  - Introduction — What Is A Website?
  - How To Hack a Website?
  - Gathering Basic Information Using Whois Lookup
  - Discovering Technologies Used On The Website
  - Gathering Comprehensive DNS Information
  - Discovering Websites On The Same Server
  - Discovering Subdomains
  - Discovering Sensitive Files
  - Analysing Discovered Files

- [File Upload, Code Execution & File Inclusion Vulnerabilities](./website-hacking/file-upload-code-execution-file-inclusion.md)
  - Discovering & Exploiting File Upload Vulnerabilities
  - Discovering & Exploiting Code Execution Vulnerabilities
  - Discovering & Exploiting Local File Inclusion (LFI)
  - Remote File Inclusion (RFI) — PHP Config
  - Remote File Inclusion — Discovery & Exploitation
  - Preventing The Above Vulnerabilities

- [SQL Injection Vulnerabilities](./website-hacking/sql-injection-vulnerabilities.md)
  - What is SQL?
  - Dangers of SQL Injection
  - Discovering SQL Injections in POST
  - Bypassing Login Pages Using SQL Injection
  - Discovering SQL Injections in GET
  - Reading Database Information
  - Discovering Database Tables
  - Extracting Sensitive Data
  - Reading & Writing Files Using SQL Injection
  - Using SQLmap
  - Preventing SQL Injection

- [Cross Site Scripting (XSS) Vulnerabilities](./website-hacking/xss-vulnerabilities.md)
  - Introduction to Cross Site Scripting
  - Discovering Reflected XSS
  - Discovering Stored XSS
  - Exploiting XSS — Hooking Visitors To BeEF
  - Preventing XSS Vulnerabilities

- [Discovering Vulnerabilities Automatically](./website-hacking/discovering-vulnerabilities-automatically.md)
  - Automatically Scanning Target Website (ZAP)
  - Analysing Scan Results
  - Website Hacking / Penetration Testing Conclusion
  - Writing a Pentest Report
  - 4 Ways to Secure Websites & Apps

---

**@kayShahbaaz (kayn0x)**
