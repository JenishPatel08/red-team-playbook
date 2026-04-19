# Enumeration Phase

Enumeration is the process of actively interacting with discovered services to extract deeper information about systems, users, applications, and potential vulnerabilities.

This phase bridges reconnaissance and exploitation by revealing how systems behave under interaction.

---

# 🎯 Objectives

- Identify running services in detail
- Discover users and shared resources
- Extract application-level information
- Find hidden endpoints and misconfigurations
- Map system structure for exploitation

---

# 🚪 1. Port & Service Enumeration

```bash
nmap -p- target.com
nmap -sC -sV -A target.com

Focus on:

Service versions
Misconfigurations
Default services
Exposed ports


👤 2. User Enumeration
enum4linux target.com
rpcclient -U "" target.com

Look for:

Valid usernames
Domain users
SMB shares


🌐 3. Web Application Enumeration
Directory Discovery
gobuster dir -u http://target.com -w /usr/share/wordlists/dirb/common.txt
dirsearch -u http://target.com
Parameter Discovery
GET/POST parameters
API endpoints
Hidden routes
JavaScript Analysis
API keys
Hidden endpoints
Backend logic leaks


📂 4. SMB Enumeration
smbclient -L //target.com -N
smbmap -H target.com


🔐 5. SSL Enumeration
sslscan target.com

Check:

Certificate validity
Subdomains in cert
Weak encryption


📡 6. DNS Enumeration
dig A target.com
dig MX target.com
dig TXT target.com
dnsrecon -d target.com


🌐 7. API Enumeration
Intercept traffic using Burp Suite
Identify API endpoints
Test authentication mechanisms

Example:

GET /api/v1/users
POST /api/v1/login


🧪 8. Common Findings
Default credentials
Admin panels exposed
Debug endpoints
Misconfigured services
Weak authentication logic


🛠 Tools Used
Nmap
enum4linux
Gobuster
Dirsearch
smbclient
dnsrecon
Burp Suite
sslscan