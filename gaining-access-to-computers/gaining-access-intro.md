# Gaining Access To Computers

## Gaining Access To Computers Introduction

Network hacking gets me on the network. This section goes further — actually compromising individual machines on that network (or anywhere on the internet).

Two paths:

### Server-side attacks
The target machine is running a service with a vulnerability. I exploit it remotely without any user interaction. The target doesn't have to do anything — they just have to be running the vulnerable software.

Tools: Metasploit, nmap, Nexpose

See `server-side-attacks.md`

### Client-side attacks
The target's services are patched. Nothing is directly exploitable. Instead, I get the user to do something — run a file, click a link, open an attachment. Once they do, my payload executes on their machine.

Tools: msfvenom, Metasploit, BeEF, social engineering

See `client-side-attacks.md` and `social-engineering.md`

---

### The underlying tool: Metasploit

Metasploit is the framework everything runs through. It has:
- An exploit database (modules for thousands of vulnerabilities)
- Payload generation and handling
- Post-exploitation tools via Meterpreter
- A consistent interface across different attack types

```bash
# Start Metasploit
msfconsole

# Basic workflow
search <vulnerability or service>
use exploit/<module>
show options
set RHOSTS <target IP>
set PAYLOAD <payload>
run
```

---


_@kayShahbaaz (kayn0x)_
