# 🛡️ CyberBrief — GRC — Friday, 18 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: breaches, regulation, and compliance impact.*

## 🕔 5pm recap

*Didn't get through this morning? Here's the quick version — full detail is still below.*

- **Hackers Exploit Critical FortiWeb Flaw to Plant Admin Backdoors that Survive Patching** — A newly patched critical security flaw impacting Fortinet FortiWeb has come under active exploitation in the wild. [read more](https://thehackernews.com/2026/12/hackers-exploit-critical-fortiweb-flaw.html)
- **US Justice Department confirms cyberattack amid AI hacking wave** — The U.S. [read more](https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/)
- **Critical Node.js 26 JSON.parse Flaw Could Allow Unauthenticated Remote Code Execution** — A critical flaw in the JSON.parse() function built into Node.js 26 lets a remote attacker who can send JSON to an application crash it, no login needed. [read more](https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html)
- **Deloitte data breach exposed info of nearly 390,000 employees** — Deloitte, one of the world's largest accounting firms, revealed earlier this week that attackers stole the payroll data of nearly 390,000 employees in a September hack. [read more](https://www.bleepingcomputer.com/news/security/deloitte-breach-exposed-payroll-data-of-nearly-390-000-employees/)
- **Booking.com warns of third-party breach exposing ID verification data** — Booking.com is warning about a data breach at a third-party identity verification service provider that exposed potentially sensitive personal information, including identification document data. [read more](https://www.bleepingcomputer.com/news/security/bookingcom-warns-of-third-party-breach-exposing-id-verification-data/)
- **PHP fixes two critical RCE flaws in Apache mod_php** — The PHP development team has released security updates for multiple vulnerabilities, including two critical flaws that could allow unauthenticated attackers to remotely execute code on Apache web servers. [read more](https://www.bleepingcomputer.com/news/security/php-fixes-two-critical-rce-flaws-in-apache-mod-php/)
- **Abbott Data Breach Reportedly Impacts 14.5 Million People** — Abbott has started notifying people affected by the cyberattack on its Cancer Diagnostics business, formerly Exact Sciences. [read more](https://www.securityweek.com/abbott-data-breach-reportedly-impacts-14-5-million-people/)
- **SonicWall Warns of Suspected Exploitation Attempts Targeting Critical SMA 1000 Vulnerability** — SonicWall has released security fixes to address a critical vulnerability impacting SMA 1000 Series appliances that's believed to have witnessed exploitation attempts in the wild. [read more](https://thehackernews.com/2026/12/sonicwall-warns-of-suspected.html)
- 5 CVEs flagged today (5 in active-exploitation KEV) — top: CVE-2026-142748 (– CVSS, 100% EPSS)

## 🔥 Top stories

### 1. Hackers Exploit Critical FortiWeb Flaw to Plant Admin Backdoors that Survive Patching
*The Hacker News* — [read more](https://thehackernews.com/2026/12/hackers-exploit-critical-fortiweb-flaw.html)

A newly patched critical security flaw impacting Fortinet FortiWeb has come under active exploitation in the wild. The vulnerability, tracked as CVE-2026-142383 (CVSS score: 9.8), refers to a path traversal flaw in the GUI component of FortiWeb that could allow a remote unauthenticated attacker to bypass authentication and execute any requests as an administrator. Patches for the vulnerability

> 📋 **ISO 27001:** A.8.7 Protection against malware, A.8.8 Management of technical vulnerabilities

### 2. US Justice Department confirms cyberattack amid AI hacking wave
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/)

The U.S. Department of Justice (DOJ) is investigating a data breach after hackers compromised its emergency communications system in an AI-powered cyberattack exploiting the critical NemesIIS vulnerability.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.34 Privacy and protection of PII

### 3. Critical Node.js 26 JSON.parse Flaw Could Allow Unauthenticated Remote Code Execution
*The Hacker News* — [read more](https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html)

A critical flaw in the JSON.parse() function built into Node.js 26 lets a remote attacker who can send JSON to an application crash it, no login needed. One privately reported exploit, reproduced by the Node.js project's security team, went further and ran code on the server. The project disclosed the flaw yesterday and urges everyone on the 26 line to upgrade to version 26.15.1 and restart

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 4. Deloitte data breach exposed info of nearly 390,000 employees
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/deloitte-breach-exposed-payroll-data-of-nearly-390-000-employees/)

Deloitte, one of the world's largest accounting firms, revealed earlier this week that attackers stole the payroll data of nearly 390,000 employees in a September hack.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII, A.8.2 Privileged access rights

### 5. Booking.com warns of third-party breach exposing ID verification data
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/bookingcom-warns-of-third-party-breach-exposing-id-verification-data/)

Booking.com is warning about a data breach at a third-party identity verification service provider that exposed potentially sensitive personal information, including identification document data.

> 📋 **ISO 27001:** A.5.19 Supplier relationships, A.5.34 Privacy and protection of PII

### 6. PHP fixes two critical RCE flaws in Apache mod_php
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/php-fixes-two-critical-rce-flaws-in-apache-mod-php/)

The PHP development team has released security updates for multiple vulnerabilities, including two critical flaws that could allow unauthenticated attackers to remotely execute code on Apache web servers.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 7. Abbott Data Breach Reportedly Impacts 14.5 Million People
*SecurityWeek* — [read more](https://www.securityweek.com/abbott-data-breach-reportedly-impacts-14-5-million-people/)

Abbott has started notifying people affected by the cyberattack on its Cancer Diagnostics business, formerly Exact Sciences.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

### 8. SonicWall Warns of Suspected Exploitation Attempts Targeting Critical SMA 1000 Vulnerability
*The Hacker News* — [read more](https://thehackernews.com/2026/12/sonicwall-warns-of-suspected.html)

SonicWall has released security fixes to address a critical vulnerability impacting SMA 1000 Series appliances that's believed to have witnessed exploitation attempts in the wild. The vulnerability, tracked as CVE-2026-152654 (CVSS score: 9.8), has been described as a case of authentication bypass in the management API. "The management console REST API of SonicWall SMA 1000 Series appliances

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.17 Authentication information

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2026-142748** | Microsoft .NET Framework Code Injection Vulnerability | – | 100% | ⚠️ YES (KEV) · ransomware |
| **CVE-2022-0342** | Zyxel Multiple Firewalls Improper Authentication Vulnerability | – | 100% | ⚠️ YES (KEV) |
| **CVE-2025-29927** | Vercel Next.js Improper Authorization Vulnerability | – | 99% | ⚠️ YES (KEV) |
| **CVE-2025-4123** | Grafana Cross-Site Scripting and Open Redirect Vulnerability | – | 99% | ⚠️ YES (KEV) |
| **CVE-2026-105519** | Microsoft Windows Improper Resolution of Path Equivalence Vulnerability | – | 99% | ⚠️ YES (KEV) |

## 📖 Jargon decoder

- **CVSS** — Common Vulnerability Scoring System — rates how bad a vulnerability *could* be (0-10). High CVSS does not mean anyone is actually exploiting it.
- **CVE** — Common Vulnerabilities and Exposures — the global ID system for security flaws, e.g. CVE-2026-12345.
- **RCE** — Remote Code Execution — the worst-case flaw: an attacker runs their own code on your system over the network.
- **KEV** — CISA's Known Exploited Vulnerabilities catalog — CVEs confirmed to be abused by attackers in the real world. If it's in KEV, patching it jumps to the top of the list.
- **EPSS** — Exploit Prediction Scoring System — a 0-100% probability that a CVE will be exploited in the next 30 days. Better prioritization signal than CVSS alone.

<sub>Sources unavailable this run: AI explanations (HTTPError)</sub>

---
*Generated by [CyberBrief](https://github.com/manjou/cyberbrief) — free, open source, no AI required.*