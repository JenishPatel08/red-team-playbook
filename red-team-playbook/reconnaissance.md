# Reconnaissance Phase (Full Guide)

Reconnaissance is the first phase of penetration testing where the goal is to gather maximum possible information about a target without interacting aggressively with it.

This phase builds the foundation for all later exploitation steps.

---

# 🎯 Objective

- Identify target infrastructure
- Discover subdomains and hidden assets
- Map open ports and services
- Gather technology stack information
- Build attack surface intelligence

---

# 🌐 1. Target Identification

Basic domain resolution and validation:

```bash
nslookup target.com
dig target.com
ping target.com

--- 

# 🔍 2. Passive Reconnaissance

Collect information without directly interacting with the target.

Subdomain Enumeration (Passive)
subfinder -d target.com
amass enum -passive -d target.com
assetfinder target.com
OSINT Sources
Google Dorking
WHOIS lookup
Shodan search
SecurityTrails

Example:
whois target.com


🚪 3. Active Reconnaissance

Direct interaction with target systems.

Port Scanning
nmap -sC -sV target.com
nmap -p- target.com
Explanation:
-sC → default scripts
-sV → service version detection
-p- → scan all ports
Service Enumeration
nmap -p 22,80,443 -sV target.com
🌐 4. Web Reconnaissance
Directory Bruteforcing
gobuster dir -u http://target.com -w /usr/share/wordlists/dirb/common.txt
dirsearch -u http://target.com
Technology Fingerprinting
whatweb target.com
wappalyzer (browser extension)
Source Code Inspection
View page source
Inspect JavaScript files
Look for API endpoints
Search for hidden directories


🧠 5. Subdomain Takeover Checks
subzy run --target target.com


📡 6. DNS Recon
dig A target.com
dig MX target.com
dig TXT target.com


🧾 7. Information Gathering Checklist
 Subdomains identified
 Open ports discovered
 Services mapped
 Tech stack identified
 Hidden directories found
 DNS records analyzed