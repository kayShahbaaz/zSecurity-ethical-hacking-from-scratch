# Website Hacking

## Introduction - What Is A Website?

A website is a collection of files served by a web server over HTTP/HTTPS. When I visit a URL, my browser sends an HTTP request to the server, which responds with HTML, CSS, JavaScript, and other resources.

The stack:
- **Frontend** — HTML, CSS, JavaScript (runs in the browser)
- **Backend** — server-side code (PHP, Python, Node.js, Ruby, etc.)
- **Database** — stores data (MySQL, PostgreSQL, MongoDB, etc.)
- **Web server** — handles requests (Apache, Nginx, IIS)

Each layer is a potential attack surface.

---

## How To Hack a Website?

The general approach:

1. **Reconnaissance** — gather info about the target (technologies, domains, subdomains, files)
2. **Scanning** — identify vulnerabilities (file upload flaws, injection points, outdated software)
3. **Exploitation** — exploit the vulnerability to gain access or extract data
4. **Post-exploitation** — maintain access, escalate privileges, exfiltrate data

For website hacking, the main vulnerability categories are:
- File upload and code execution
- SQL injection
- Cross-Site Scripting (XSS)
- File inclusion (LFI/RFI)
- Misconfiguration

---

# Website Hacking - Information Gathering

## Gathering Basic Information Using Whois Lookup

Whois returns registration data for a domain — registrant name, email, organization, nameservers, registration and expiry dates.

```bash
whois targetsite.com
```

### What I look for

- **Registrant email** — useful for social engineering or further OSINT
- **Nameservers** — hints at hosting provider
- **Registrar** — sometimes reveals if domains are grouped under the same owner
- **Expiry date** — close to expiry? Potential domain hijacking opportunity in some cases

Online tools: `who.is`, `whois.domaintools.com`

---

## Discovering Technologies Used On The Website

Knowing what software the site runs lets me look for known vulnerabilities in those specific versions.

### Wappalyzer (browser extension)

Install Wappalyzer in Firefox or Chrome. When I visit a site, it shows the detected technologies: CMS, frameworks, server software, CDN, analytics, etc.

### BuiltWith

```
https://builtwith.com/targetsite.com
```

### whatweb (CLI)

```bash
whatweb targetsite.com
# Shows server software, CMS, frameworks, plugins, etc.
```

### Checking HTTP response headers manually

```bash
curl -I https://targetsite.com
```

Headers like `Server: Apache/2.4.18`, `X-Powered-By: PHP/7.2.1` directly reveal the software and version.

---

## Gathering Comprehensive DNS Information

DNS records reveal infrastructure details — servers, mail servers, subdomains, IP addresses.

### Using dnsdumpster

```
https://dnsdumpster.com
```

Paste the domain. It shows A records, MX records, NS records, TXT records, and a visual map of the infrastructure.

### Using dig

```bash
# Get all DNS records
dig targetsite.com ANY

# Specific record types
dig targetsite.com A       # IP address
dig targetsite.com MX      # mail servers
dig targetsite.com NS      # nameservers
dig targetsite.com TXT     # text records (often SPF, DKIM, verification codes)
dig targetsite.com CNAME   # canonical name (aliases)

# Zone transfer (if misconfigured — dumps all DNS records)
dig axfr targetsite.com @ns1.targetsite.com
```

A zone transfer (`AXFR`) only works if the nameserver is misconfigured to allow it. When it does work, it reveals all subdomains and infrastructure at once.

### Using fierce

```bash
fierce --domain targetsite.com
```

---

## Discovering Websites On The Same Server

Shared hosting means multiple sites run on the same IP. If one site on the server has a vulnerability, it might be possible to pivot to others.

```bash
# Reverse IP lookup — find all domains on the same IP
# Use online tools:
# https://viewdns.info/reverseip/
# https://bing.com → search: ip:TARGET_IP

# Nmap scan of the IP for virtual host enumeration
nmap -p 80,443 --script http-vhosts TARGET_IP
```

---

## Discovering Subdomains

Subdomains are often separate applications — dev environments, admin panels, APIs, staging servers. They're frequently less maintained and more vulnerable.

### Using sublist3r

```bash
sublist3r -d targetsite.com

# With bruteforce
sublist3r -d targetsite.com -b -w /usr/share/wordlists/subdomains.txt
```

### Using amass

```bash
amass enum -d targetsite.com
```

### Using gobuster (DNS mode)

```bash
gobuster dns -d targetsite.com \
             -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```

### Certificate transparency logs

TLS certificates are publicly logged. I can search for all certs ever issued to a domain to find subdomains:

```
https://crt.sh/?q=%.targetsite.com
```

---

## Discovering Sensitive Files

Web servers sometimes expose files that shouldn't be public — config files, backup files, old code, admin pages.

### Using dirb

```bash
dirb https://targetsite.com
```

### Using gobuster (directory mode)

```bash
gobuster dir -u https://targetsite.com \
             -w /usr/share/wordlists/dirb/common.txt \
             -x php,html,txt,bak,zip
```

`-x` adds file extensions to try for each word in the list.

### Using ffuf

```bash
ffuf -u https://targetsite.com/FUZZ \
     -w /usr/share/wordlists/seclists/Discovery/Web-Content/common.txt \
     -mc 200,301,302
```

Common targets:
- `/admin`, `/administrator`, `/wp-admin`
- `/backup`, `/backup.zip`, `/db.sql`
- `/.git` — if exposed, I can download the full source code
- `/config.php.bak`, `/wp-config.php`
- `/robots.txt` — sometimes lists paths the site wants to hide from search engines

---

## Analysing Discovered Files

### robots.txt

```bash
curl https://targetsite.com/robots.txt
```

This file tells search engines what not to index. Ironically, it often lists the most sensitive paths — `/admin`, `/backup`, `/internal`.

### .git exposure

If `/. git` is accessible:

```bash
# Download the git repo
git-dumper https://targetsite.com/.git/ ./source_code

# Browse the source
ls ./source_code
cat ./source_code/config.php  # might contain database credentials
```

### Backup files

If I find `config.php.bak` or `db.sql`, download and inspect them:

```bash
curl https://targetsite.com/config.php.bak -o config.php.bak
cat config.php.bak
# Look for: DB_HOST, DB_USER, DB_PASS, API keys, secrets
```

---


_@kayShahbaaz (kayn0x)_
