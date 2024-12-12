# Website Hacking - Discovering Vulnerabilities Automatically

## Automatically Scanning Target Website For Vulnerabilities

Manual testing finds a lot but it's slow. Automated scanners run hundreds of checks quickly and catch things I might miss. The trade-off: they generate noise, sometimes false positives, and might miss logic flaws or context-dependent vulnerabilities.

The main tool here is **ZAP** (ZEND Attack Proxy, now just Zaproxy) — an open-source DAST (Dynamic Application Security Testing) tool from OWASP.

### Installing and starting ZAP

```bash
sudo apt install zaproxy
zaproxy &
```

Or download directly from `https://www.zaproxy.org`

### Automated scan

1. Open ZAP
2. **Automated Scan** → enter the target URL
3. Choose between:
   - **Standard Scan** — crawls the site then attacks
   - **Ajax Spider** — for JavaScript-heavy apps (uses a browser to discover content)
4. Click **Attack**

ZAP crawls the site, discovers all pages/endpoints, then runs its active scanner against each one.

### Manual scan (using ZAP as a proxy)

1. Set browser proxy to `127.0.0.1:8080`
2. Browse the site manually — ZAP records everything in the Sites tree
3. Right-click any request → **Active Scan**
4. ZAP fuzzes just that specific endpoint

This is the more focused approach — I control what gets tested.

---

## Analysing Scan Results

ZAP organizes findings by risk level:

| Risk | Color | Examples |
|---|---|---|
| High | Red | SQL injection, command injection, RFI |
| Medium | Orange | XSS, CSRF, insecure headers |
| Low | Yellow | Missing security headers, verbose errors |
| Informational | Blue | Technologies detected, interesting files |

### Reviewing each alert

For each alert, ZAP shows:
- **URL** — where it was found
- **Parameter** — which input is vulnerable
- **Evidence** — what ZAP sent and what the response was
- **Solution** — remediation advice
- **CWE ID** — Common Weakness Enumeration reference

### False positives

Not every alert is a real vulnerability. ZAP sometimes flags things that look vulnerable but aren't exploitable in context. Always manually verify high-risk findings before reporting them.

---

## Website Hacking / Penetration Testing Conclusion

The full web application testing flow I've built through this section:

1. **Passive recon** — Whois, DNS, technology detection, subdomain discovery
2. **Active recon** — directory brute-forcing, file discovery, spidering
3. **Vulnerability scanning** — ZAP automated scan
4. **Manual testing** — focus on injection points, auth, file handling
5. **Exploitation** — exploit confirmed vulnerabilities in the lab
6. **Documentation** — note everything for the report

Real pentest engagements have a defined scope (which domains/IPs I'm allowed to test), time constraints, and rules of engagement. Everything outside scope is off limits.

---

## Writing a Pentest Report

A pentest without a report is basically useless to the client. The report is the deliverable.

### Structure

**1. Executive Summary**
- Written for non-technical management
- High-level overview: what was tested, what was found, overall risk rating
- No technical jargon
- 1–2 pages

**2. Scope**
- What was included and excluded from testing
- Testing dates and times
- Testing methodology

**3. Findings**
Each finding gets its own section:
- **Title** — short descriptive name
- **Severity** — Critical / High / Medium / Low / Informational
- **CVSS Score** — standardized severity metric
- **Description** — what the vulnerability is and why it's a problem
- **Evidence** — screenshots, request/response data, proof of exploitation
- **Affected URLs/Systems**
- **Remediation** — specific, actionable fix

**4. Remediation Summary**
- Table of all findings with severity and recommended fix

**5. Appendix**
- Tools used
- Raw scan output
- Technical references

### Severity ratings

| Severity | CVSS Range | Example |
|---|---|---|
| Critical | 9.0–10.0 | RCE with no authentication |
| High | 7.0–8.9 | SQL injection, authenticated RCE |
| Medium | 4.0–6.9 | XSS, CSRF |
| Low | 0.1–3.9 | Missing headers, verbose errors |
| Informational | 0 | Technology disclosure |

---

## 4 Ways to Secure Websites & Apps

### 1. Input validation and output encoding

Never trust user input. Validate on the server side (not just client side — JavaScript checks are trivially bypassed). Encode output appropriate to context (HTML encoding for HTML, JavaScript encoding for JS contexts, parameterized queries for SQL).

### 2. Use security headers

```
# Minimal security header set
Content-Security-Policy: default-src 'self'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Strict-Transport-Security: max-age=31536000; includeSubDomains
Referrer-Policy: no-referrer-when-downgrade
```

Check current header configuration:
```bash
curl -I https://mysite.com
# Or use: https://securityheaders.com
```

### 3. Keep software updated

Most exploits target known vulnerabilities. Patch the CMS, plugins, server software, and libraries. Set up automated updates where possible and monitor for security advisories on key components.

```bash
# Check for outdated packages on a Debian-based server
apt list --upgradable

# WordPress-specific
wp plugin list --update=available --format=table
```

### 4. Principle of least privilege

- Database user for the web app should only have SELECT/INSERT/UPDATE/DELETE — not FILE, not GRANT
- Web server process should not run as root
- File permissions should be restrictive — web app files shouldn't be world-writable
- Don't expose admin panels to the internet without additional authentication

```bash
# Check file permissions
find /var/www/html -perm -o+w   # find world-writable files
ls -la /var/www/html/

# Web server usually runs as www-data
ps aux | grep apache
```

---

_@kayShahbaaz (kayn0x)_
