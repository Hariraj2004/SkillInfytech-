# 🔐 Cybersecurity & Ethical Hacking Internship Portfolio

<div align="center">

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity%20%26%20Ethical%20Hacking-blue?style=for-the-badge&logo=shield&logoColor=white)
![Kali Linux](https://img.shields.io/badge/OS-Kali%20Linux-557C94?style=for-the-badge&logo=kali-linux&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed%20✅-brightgreen?style=for-the-badge)
![Projects](https://img.shields.io/badge/Projects-6%20of%206-orange?style=for-the-badge)

**SkillInfyTech IT Solutions Pvt. Ltd. — Cybersecurity & Ethical Hacking Internship**

*Intern: Harisravanan | May 2026*

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Projects Overview](#-projects-overview)
- [P1 — Network Scanning & Information Gathering](#-p1--network-scanning--information-gathering)
- [P2 — Vulnerability Assessment](#-p2--vulnerability-assessment)
- [P3 — Web Application Penetration Testing](#-p3--web-application-penetration-testing)
- [P4 — Password & Hash Cracking](#-p4--password--hash-cracking)
- [P5 — Wireless Network Security Testing](#-p5--wireless-network-security-testing)
- [P6 — Social Engineering Awareness Simulation](#-p6--social-engineering-awareness-simulation)
- [Tools & Technologies](#-tools--technologies)
- [Key Learnings](#-key-learnings)
- [Disclaimer](#-disclaimer)

---

## 🎯 About

This repository documents all **6 hands-on cybersecurity projects** completed during my internship at **SkillInfyTech IT Solutions Pvt. Ltd.** Each project covers a core domain of ethical hacking and penetration testing — from reconnaissance and vulnerability assessment through to wireless attacks and social engineering simulations.

All activities were performed in a **controlled Kali Linux lab environment** on authorised targets only. No real systems were compromised.

---

## 📊 Projects Overview

| # | Project | Tools Used | Key Result |
|---|---------|------------|------------|
| P1 | Network Scanning & Information Gathering | Nmap 7.98, Argus, Kali Linux | 13+ live hosts, 9 open ports, 150+ CVEs on target |
| P2 | Vulnerability Assessment | OpenVAS/GVM, Nmap Vulners NSE, DVWA | 14 Critical CVEs (CVSS 9.8) on Apache 2.4.25 |
| P3 | Web App Penetration Testing | OWASP ZAP 2.17, Burp Suite, DVWA | 16 alerts — CSP missing, error disclosure, auth flaws |
| P4 | Password & Hash Cracking | John the Ripper, md5sum, rockyou.txt | 4/5 MD5 hashes cracked in under 1 second |
| P5 | Wireless Network Security | airmon-ng, airodump-ng, aireplay-ng, aircrack-ng | WPA2 KEY FOUND: 5432154321 |
| P6 | Social Engineering Simulation | zphisher v2.3.5, Kali Linux | Credentials captured: email + password harvested |

---

## 🔍 P1 — Network Scanning & Information Gathering

### Objective
Perform network reconnaissance to discover live hosts, open ports, running services, and gather OSINT — simulating pre-attack intelligence gathering.

### Tools
![Nmap](https://img.shields.io/badge/Nmap-7.98-4B8BBE?style=flat-square)
![Argus](https://img.shields.io/badge/Argus-OSINT-orange?style=flat-square)
![Kali](https://img.shields.io/badge/Kali-Linux-557C94?style=flat-square)

### Commands Used
```bash
# Ping sweep — live host discovery
nmap -sn 192.168.1.0/24

# TCP SYN port scan
nmap -sS -p 1-1000 35.213.179.255

# Service & OS detection
nmap -sV -O 192.168.1.1

# NSE vulnerability scripts
nmap --script vuln 192.168.1.1

# Save output in all formats
nmap -oA scan_results 192.168.1.1
```

### Key Findings
- ✅ **13+ live hosts** discovered on 192.168.1.0/24
- ✅ **9 open ports** on external target — FTP (21), HTTP (80), POP3 (110), IMAP (143), HTTPS (443), SMTPS (465), Submission (587), IMAPS (993), POP3S (995)
- ⚠️ **Port 21 (FTP) open** — unencrypted file transfer — HIGH risk
- ⚠️ **Ports 110/143** — unencrypted email protocols — HIGH risk
- ✅ **OSINT on dsce.ac.in** — DNS records, DNSSEC missing, IP geolocation (Google Cloud Singapore), reputation: LOW RISK
- ✅ **TLSv1.3 + AES-256-GCM** — strong HTTPS configuration confirmed

---

## 🛡 P2 — Vulnerability Assessment

### Objective
Scan DVWA (Damn Vulnerable Web Application) using OpenVAS/GVM and Nmap Vulners NSE to identify known CVEs and security weaknesses.

### Tools
![OpenVAS](https://img.shields.io/badge/OpenVAS-GVM-green?style=flat-square)
![Nmap](https://img.shields.io/badge/Nmap-Vulners%20NSE-4B8BBE?style=flat-square)
![Docker](https://img.shields.io/badge/DVWA-Docker-2496ED?style=flat-square)

### Commands Used
```bash
# Launch DVWA target
docker run -p 80:80 vulnerables/web-dvwa

# Setup OpenVAS/GVM
sudo gvm-setup && sudo gvm-start

# Nmap vulnerability scan
nmap --privileged -sV -sN --script vuln -oN sky.txt 127.0.0.1
```

### Key Findings

| Severity | Count | Example CVEs |
|----------|-------|-------------|
| 🔴 Critical (CVSS 9.8) | 14 | CVE-2023-25690, CVE-2022-23943, CVE-2021-44790 |
| 🟠 High (CVSS 9.0–9.1) | 6 | CVE-2021-40438 (SSRF), CVE-2022-36760 |
| 🟡 High (CVSS 7.5–8.x) | 10+ | CVE-2024-27316, CVE-2020-9490 |
| 🟡 Medium | 25+ | Missing HttpOnly cookie, directory listing |

- ⚠️ **Apache 2.4.25** (2016) — 8 years out of date — **150+ known CVEs**
- ⚠️ **Missing HttpOnly flag** on PHPSESSID cookie
- ⚠️ **/config/ directory listing enabled**
- ⚠️ **PostgreSQL exposed** on port 5432

---

## 🌐 P3 — Web Application Penetration Testing

### Objective
Perform manual and automated web application penetration testing on DVWA using OWASP ZAP and Burp Suite, targeting OWASP Top 10 vulnerabilities.

### Tools
![ZAP](https://img.shields.io/badge/OWASP%20ZAP-2.17.0-blue?style=flat-square)
![Burp](https://img.shields.io/badge/Burp%20Suite-Community%202026.2.4-orange?style=flat-square)
![DVWA](https://img.shields.io/badge/DVWA-v1.10-red?style=flat-square)

### Attack Vectors Tested
```
✅ SQL Injection          → ' OR 1=1 -- tested on login form
✅ Cross-Site Scripting   → <script>alert('XSS')</script>
✅ Broken Authentication  → Brute force via Burp Intruder
✅ Directory Browsing     → /config/, /docs/, /external/
✅ CSP Header Missing     → All pages — no Content-Security-Policy
✅ Cookie No HttpOnly     → PHPSESSID flag missing
✅ Application Error Disc → HTTP 500 on /dvwa/includes/DBMS/MySQL.php
```

### ZAP Scan Results — 16 Alerts Found

| Risk | Alert | Affected URLs |
|------|-------|---------------|
| 🟡 Medium | Application Error Disclosure | 14 instances |
| 🟡 Medium | CSP Header Not Set | All pages |
| 🟡 Medium | Directory Browsing | /config/, /docs/ |
| 🟡 Medium | Cookie No HttpOnly Flag | 2 cookies |
| 🟡 Medium | Cookie without SameSite | 2 instances |
| 🔵 Info | Authentication Request Identified | /login.php |
| 🔵 Info | Information Disclosure — Suspicious Comments | /setup.php |
| ⚙️ System | Missing Anti-clickjacking Header | Systemic |
| ⚙️ System | HTTP Only Site | Systemic |

### Burp Suite Findings
- HTTP history captured — 179+ requests intercepted
- DVWA `/about.php` — PHPSESSID cookie visible in headers
- Login form POST parameters: `username`, `password`, `Login`, `user_token`
- Google CSP policy enforced on external requests (contrast to DVWA's missing CSP)

---

## 🔐 P4 — Password & Hash Cracking

### Objective
Generate MD5 password hashes from a simulated database dump and crack them using John the Ripper with the rockyou.txt wordlist.

### Tools
![John](https://img.shields.io/badge/John%20the%20Ripper-Raw--MD5-red?style=flat-square)
![rockyou](https://img.shields.io/badge/Wordlist-rockyou.txt-black?style=flat-square)

### Commands Used
```bash
# Generate MD5 hashes (simulated DB dump)
echo "user1:$(echo -n 'password123' | md5sum | cut -d' ' -f1)" > hello.txt
echo "user2:$(echo -n 'hello'       | md5sum | cut -d' ' -f1)" >> hello.txt
echo "user3:$(echo -n 'admin'       | md5sum | cut -d' ' -f1)" >> hello.txt
echo "user4:$(echo -n 'letmein'     | md5sum | cut -d' ' -f1)" >> hello.txt
echo "user5:$(echo -n 'qwerty'      | md5sum | cut -d' ' -f1)" >> hello.txt

# Crack with John the Ripper
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hello.txt

# Show results
john --show --format=raw-md5 hello.txt
```

### Results

| User | MD5 Hash | Password | Cracked | Time |
|------|----------|----------|---------|------|
| user1 | 482c811d... | password123 | ✅ YES | < 1 sec |
| user2 | 5d41402a... | hello | ✅ YES | < 1 sec |
| user3 | 21232f29... | admin | ✅ YES | < 1 sec |
| user4 | 0d107d09... | letmein | ❌ Format error | N/A |
| user5 | d8578edf... | qwerty | ✅ YES | < 1 sec |

**4/5 hashes cracked (80%) — all in under 1 second using AVX2 hardware acceleration**

> 💡 **Key lesson:** MD5 with no salt = passwords stored in plaintext. Use **bcrypt** or **Argon2id** in production.

---

## 📡 P5 — Wireless Network Security Testing

### Objective
Capture a WPA2 4-way handshake from a real access point and crack the passphrase using aircrack-ng — demonstrating wireless network vulnerability assessment.

### Tools
![aircrack](https://img.shields.io/badge/aircrack--ng-1.7-blue?style=flat-square)
![Kali](https://img.shields.io/badge/Kali-Linux-557C94?style=flat-square)
![Realtek](https://img.shields.io/badge/Adapter-RTL8852BE%20802.11ax-green?style=flat-square)

### Commands Used
```bash
# Check wireless interface
iwconfig
ip link show

# Enable monitor mode
sudo airmon-ng start wlan0

# Scan for networks
sudo airodump-ng wlan0mon

# Target network & capture handshake
sudo airodump-ng -c 4 --bssid 92:01:F8:0E:CF:A7 -w capture wlan0mon

# Force handshake via deauth
sudo aireplay-ng --deauth 5 -a 92:01:F8:0E:CF:A7 wlan0mon

# Crack the handshake
aircrack-ng capture-01.cap -w /usr/share/wordlists/rockyou.txt
aircrack-ng capture-01.cap -w /usr/share/wordlists/infinix.txt
```

### Results

```
Target   : Infinix GT 10 Pro (own device)
BSSID    : 92:01:F8:0E:CF:A7
Channel  : 4 | Encryption: WPA2 CCMP PSK
Packets  : 3442 captured | 1 handshake

┌─────────────────────────────────────────┐
│  KEY FOUND! [ 5432154321 ]              │
│  Keys tested: 4/5 (140.89 k/s)         │
│  Master Key : 49 FC 0F 76 F3 0A D3...  │
└─────────────────────────────────────────┘
```

> 💡 **Key lesson:** WPA2 with a weak numeric passphrase is crackable in seconds. Use **WPA3 + 20-character random passphrase + Management Frame Protection**.

---

## 🎣 P6 — Social Engineering Awareness Simulation

### Objective
Deploy a fake PayPal login page using zphisher to demonstrate credential harvesting — and design a user awareness campaign to protect against payment phishing.

### Tools
![zphisher](https://img.shields.io/badge/zphisher-v2.3.5-red?style=flat-square)
![Kali](https://img.shields.io/badge/Kali-Linux-557C94?style=flat-square)

### Commands Used
```bash
# Launch zphisher
cd ~/Desktop/Tools/zphisher
bash zphisher.sh

# Selected: [06] PayPal
# Tunnel:   [01] Localhost
# Hosted:   http://127.0.0.1:1999
```

### Attack Flow

```
[1] zphisher clones PayPal login page
        ↓
[2] Hosted at 127.0.0.1:1999 in seconds
        ↓
[3] Victim visits URL — sees real-looking PayPal
        ↓
[4] Victim enters email + password
        ↓
[5] Credentials captured instantly ──→ auth/usernames.dat
        ↓
[6] Victim redirected to real PayPal — attack invisible
```

### Captured Credentials
```
[-] Victim IP Found!
[-] Victim's IP   : 127.0.0.1
[-] Saved in      : auth/ip.txt

[-] Login info Found !!
[-] Account  : skillinfindian@gmail.com
[-] Password : 1223555
[-] Saved in : auth/usernames.dat
```

### Awareness Framework — STOP → LOOK → VERIFY → REPORT

| Step | Action |
|------|--------|
| 🛑 STOP | Never act on urgent payment alerts immediately |
| 👀 LOOK | Check URL — must be exactly paypal.com with HTTPS |
| ✅ VERIFY | Open a new tab and go to paypal.com yourself |
| 📢 REPORT | Forward to phishing@paypal.com — mark as spam |

> 💡 **Key lesson:** A phishing page deploys in 60 seconds. **Enable MFA** — even stolen credentials are useless without the OTP.

---

## 🛠 Tools & Technologies

<div align="center">

| Category | Tools |
|----------|-------|
| **OS** | Kali Linux |
| **Scanning** | Nmap 7.98, Argus OSINT Framework |
| **Vulnerability** | OpenVAS / GVM, Nmap Vulners NSE |
| **Web Testing** | OWASP ZAP 2.17, Burp Suite Community 2026.2.4 |
| **Target App** | DVWA (Docker — vulnerables/web-dvwa) |
| **Hash Cracking** | John the Ripper, md5sum, rockyou.txt |
| **Wireless** | airmon-ng, airodump-ng, aireplay-ng, aircrack-ng 1.7 |
| **Phishing** | zphisher v2.3.5 |
| **Adapter** | Realtek RTL8852BE PCIe 802.11ax [1T1R] |

</div>

---

## 💡 Key Learnings

```
P1 → Attackers gather intelligence BEFORE attacking. Defenders must detect the scan.
P2 → Running 8-year-old software = 150+ known vulnerabilities. Patch everything.
P3 → Most web vulnerabilities are misconfigurations, not exotic exploits.
P4 → MD5 with no salt = plaintext. Use bcrypt/Argon2id. Enable account lockout.
P5 → WPA2 + weak password = crackable in seconds. Use WPA3 + strong passphrase.
P6 → A phishing page deploys in 60 seconds. The best firewall is an educated user.
```

---

## ⚠️ Disclaimer

> All activities documented in this repository were performed **exclusively in a controlled lab environment** on **authorised targets only**:
> - Network scans — performed on my own home network (192.168.1.0/24)
> - Vulnerability scans — performed on DVWA running on localhost
> - Web app testing — performed on DVWA running on localhost
> - Hash cracking — performed on hashes I generated myself
> - Wireless testing — performed on my own personal hotspot (Infinix GT 10 Pro)
> - Phishing simulation — performed on localhost only, no real users targeted
>
> **Performing these techniques on systems without explicit written permission is illegal.** This repository is for educational purposes only.

---

<div align="center">

**Made with ❤️ during SkillInfyTech Cybersecurity Internship — May 2026**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://linkedin.com)
[![SkillInfyTech](https://img.shields.io/badge/SkillInfyTech-IT%20Solutions-blue?style=for-the-badge)](https://skillinfytech.com)

*"The best way to defend a system is to understand how it gets attacked."*

</div>
