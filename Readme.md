# Red Team Playbook

This repository contains my personal penetration testing and red team methodology, focusing on real-world attack workflows used in offensive security engagements.

The goal of this project is to simulate how attackers think, identify vulnerabilities, and exploit them in controlled environments.

---

## 🔴 Red Team Methodology

### 1. Reconnaissance
- Subdomain enumeration
- Port scanning
- Technology fingerprinting

### 2. Enumeration
- Directory brute forcing
- Service and version detection
- User and endpoint discovery

### 3. Exploitation
- SQL Injection (SQLi)
- Cross-Site Scripting (XSS)
- Authentication bypass
- File inclusion vulnerabilities

### 4. Post-Exploitation
- Privilege escalation
- Credential harvesting
- Persistence techniques

---

## 🛠 Tools Used
- Nmap
- Burp Suite
- Gobuster
- SQLmap
- Netcat

---

## 💥 Example Commands

```bash
# Nmap Scan
nmap -sC -sV -oN scan.txt target.com

# Directory Bruteforce
gobuster dir -u http://target.com -w /usr/share/wordlists/dirb/common.txt

# SQL Injection Testing
sqlmap -u "http://target.com?id=1" --dbs