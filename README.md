# osint-toolkit
OSINT scripts and techniques for username enumeration, email investigation, domain recon and leak detection.
# OSINT Toolkit

> Scripts and techniques for username enumeration, email investigation, domain recon and leak detection.  
> For authorized investigations and security research only.

---

## Table of Contents
- [Username Enumeration](#username-enumeration)
- [Email Investigation](#email-investigation)
- [Domain Recon](#domain-recon)
- [IP & Infrastructure](#ip--infrastructure)
- [Leak Detection](#leak-detection)
- [Google Dorks](#google-dorks)
- [Scripts](#scripts)

---

## Username Enumeration

```bash
# Sherlock — check username across 400+ platforms
pip install sherlock-project
sherlock username

# Maigret — advanced (phone, email, social links)
pip install maigret
maigret username --all-sites

# WhatsMyName (web)
# https://whatsmyname.app/
```

---

## Email Investigation

```bash
# holehe — check if email is registered on services
pip install holehe
holehe target@email.com

# h8mail — check email in data breaches
pip install h8mail
h8mail -t target@email.com

# theHarvester — find emails from domain
theHarvester -d target.com -b google,bing,linkedin

# GHunt — Google account OSINT
pip install ghunt
ghunt email target@gmail.com
```

---

## Domain Recon

```bash
# Passive subdomain enum
subfinder -d target.com -o subs.txt
amass enum -passive -d target.com -o subs.txt

# Certificate transparency
curl -s "https://crt.sh/?q=%.target.com&output=json" | \
  python3 -c "import sys,json; [print(x['name_value']) for x in json.load(sys.stdin)]" | \
  sort -u

# DNS records
dig target.com ANY
dig target.com MX
dig target.com TXT  # SPF, DKIM, DMARC

# Zone transfer attempt
dig axfr @ns1.target.com target.com

# WHOIS history
whois target.com
# https://whoishistory.com/

# Web archive
curl "http://web.archive.org/cdx/search/cdx?url=*.target.com&output=text&fl=original&collapse=urlkey"
```

---

## IP & Infrastructure

```bash
# Reverse IP — find all domains on same IP
# https://viewdns.info/reverseip/

# Shodan CLI
pip install shodan
shodan host <IP>
shodan search 'org:"Target Company" port:22'
shodan search 'ssl.cert.subject.cn:"target.com"'

# Censys (web)
# https://search.censys.io/

# ASN lookup
curl https://ipinfo.io/<IP>/json

# Find origin IP behind CDN/Cloudflare
# 1. Check historical DNS: securitytrails.com
# 2. Check MX records (often not behind CDN)
# 3. Check subdomains: mail., ftp., dev., staging.
```

---

## Leak Detection

```bash
# HaveIBeenPwned API
curl -H "hibp-api-key: YOUR_KEY" \
  "https://haveibeenpwned.com/api/v3/breachedaccount/target@email.com"

# h8mail with custom breach databases
h8mail -t target@email.com -bc /path/to/breach/files/

# Dehashed (requires account)
# https://dehashed.com/

# Paste sites monitoring
# https://psbdmp.ws/
# https://pastebin.com/search
```

---

## Google Dorks

```bash
# Find login pages
site:target.com inurl:login
site:target.com inurl:admin
site:target.com intitle:"Login"

# Find sensitive files
site:target.com filetype:pdf "confidential"
site:target.com filetype:xlsx
site:target.com filetype:sql

# Find exposed credentials
site:target.com "password" filetype:txt
site:github.com "target.com" password
site:pastebin.com "target.com"

# Find subdomains
site:*.target.com -www

# Cameras / IoT
inurl:"/view/index.shtml"
intitle:"webcamXP 5"

# Exposed panels
intitle:"phpMyAdmin" site:target.com
inurl:":8080/manager/html"
```

---

## Scripts

### batch_email_check.py
```python
#!/usr/bin/env python3
"""Check multiple emails against HaveIBeenPwned API"""
import requests, time, sys

API_KEY = "YOUR_HIBP_API_KEY"
HEADERS = {"hibp-api-key": API_KEY, "User-Agent": "osint-toolkit"}

def check_email(email):
    url = f"https://haveibeenpwned.com/api/v3/breachedaccount/{email}"
    r = requests.get(url, headers=HEADERS)
    if r.status_code == 200:
        breaches = [b['Name'] for b in r.json()]
        return breaches
    elif r.status_code == 404:
        return []
    else:
        return None

emails = sys.argv[1:]  # python3 script.py email1 email2 ...
for email in emails:
    result = check_email(email)
    if result:
        print(f"[PWNED] {email}: {', '.join(result)}")
    elif result == []:
        print(f"[CLEAN] {email}")
    else:
        print(f"[ERROR] {email}: API error")
    time.sleep(1.5)  # API rate limit
```

### subdomain_recon.sh
```bash
#!/bin/bash
# Full passive subdomain recon
DOMAIN=$1
OUTPUT="recon_${DOMAIN}"
mkdir -p $OUTPUT

echo "[*] Subfinder..."
subfinder -d $DOMAIN -silent -o $OUTPUT/subfinder.txt

echo "[*] Amass passive..."
amass enum -passive -d $DOMAIN -o $OUTPUT/amass.txt 2>/dev/null

echo "[*] crt.sh..."
curl -s "https://crt.sh/?q=%.${DOMAIN}&output=json" | \
  python3 -c "import sys,json; [print(x['name_value']) for x in json.load(sys.stdin)]" \
  2>/dev/null | sort -u > $OUTPUT/crtsh.txt

echo "[*] Merging results..."
cat $OUTPUT/*.txt | sort -u > $OUTPUT/all_subs.txt
echo "[+] Total unique subdomains: $(wc -l < $OUTPUT/all_subs.txt)"
echo "[+] Results saved to: $OUTPUT/all_subs.txt"
```

### username_recon.sh
```bash
#!/bin/bash
# Run multiple OSINT tools on a username
USERNAME=$1

echo "[*] Sherlock..."
sherlock $USERNAME --output sherlock_${USERNAME}.txt

echo "[*] Maigret..."
maigunt $USERNAME --all-sites --report maigret_${USERNAME}.html 2>/dev/null

echo "[+] Done. Check sherlock_${USERNAME}.txt and maigret_${USERNAME}.html"
```

---

## Useful Resources

- [OSINT Framework](https://osintframework.com/) — visual map of OSINT tools
- [Shodan](https://shodan.io/) — internet-connected devices search
- [Censys](https://search.censys.io/) — infrastructure search
- [SecurityTrails](https://securitytrails.com/) — DNS history
- [BuiltWith](https://builtwith.com/) — tech stack of websites
- [Wayback Machine](https://web.archive.org/) — website history
- [IntelX](https://intelx.io/) — dark web + paste search

---

> **Legal disclaimer:** Use these tools only for authorized security research and investigations. Unauthorized use may violate laws.

*More content → [t.me/oxnull_security](https://t.me/oxnull_security) · [dev.to/0xnull](https://dev.to/0xnull)*
