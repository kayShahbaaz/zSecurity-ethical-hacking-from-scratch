# Course Introduction

## Teaser - Hacking Windows 11 & Accessing the Webcam

This is the opening demo of what the course builds toward. By the end, you'll be able to gain full access to a Windows 11 machine — including activating its webcam remotely — without physical access to the machine.

The point isn't just to show off. It's to make clear what ethical hacking actually looks like in practice. This isn't movie-style hacking with flashy terminals. It's methodical, tooled, and reproducible.

The demo uses a backdoor payload delivered to a target machine. Once executed, it opens a reverse shell back to the attacker's machine via Metasploit's Meterpreter. From there, full control — file system, webcam, keylogger, everything.

---

## Course Introduction & Overview

The course covers three main domains:

- **Network Hacking** — intercepting traffic, cracking Wi-Fi, MITM attacks
- **Gaining Access** — server-side exploits, client-side attacks, social engineering
- **Website Hacking** — SQL injection, XSS, file inclusion, vulnerability scanning

Everything is done inside a controlled lab environment using virtual machines. No attacking real systems. The goal is to understand how attackers think, then apply that defensively.

Tools used throughout:

- Kali Linux (attacker machine)
- Metasploitable (intentionally vulnerable target)
- Windows VM (target for client-side attacks)
- VirtualBox or VMware (virtualization)

---

## What Is Hacking & Why Learn It?

Hacking, in the ethical sense, means finding weaknesses in systems before malicious actors do. The job title is usually penetration tester or red teamer.

### Three types of hackers

| Type | Description |
|---|---|
| Black Hat | Malicious. Attacks systems without permission. Illegal. |
| White Hat | Ethical hacker. Has permission. Works to improve security. |
| Grey Hat | Somewhere in between. May find vulnerabilities without permission but doesn't cause damage. |

### Why learn it?

The security industry has a massive talent gap. Companies pay well for people who can think like attackers. Beyond jobs, understanding how attacks work makes you better at building and defending systems — whether that's hardening a server, writing safer code, or just being less likely to get phished.

> You can't defend what you don't understand. That's the whole premise of this course.

---


_@kayShahbaaz (kayn0x)_
