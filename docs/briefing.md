# 🛡️ CyberBrief — SOC — Thursday, 17 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: active exploitation, incident response, and threat activity.*

## 🕔 5pm recap

*Didn't get through this morning? Here's the quick version — full detail is still below.*

- **Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in ASA and FTD Firewalls** — A critical flaw in Cisco Secure Firewall ASA and FTD software has been exploited in the wild, Cisco warned yesterday. [read more](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html)
- **Hackers Exploit Critical FortiWeb Flaw to Plant Admin Backdoors that Survive Patching** — A newly patched critical security flaw impacting Fortinet FortiWeb has come under active exploitation in the wild. [read more](https://thehackernews.com/2026/12/hackers-exploit-critical-fortiweb-flaw.html)
- **Cisco warns of max severity ASA, FTD firewall flaw exploited in attacks** — Cisco is warning of a maximum-severity remote code execution vulnerability in its Secure Firewall ASA and FTD software that is being actively exploited and could allow hackers to take complete control of affected devices. [read more](https://www.bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks/)
- **AI Attack Tools are Making Margin Calls on Tech Debt** — The recent proliferation of easy to use AI-based cyberattack platforms has unleashed a torrent of data breaches and tech outages across corporate America and the U.S. [read more](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/)
- **US Justice Department confirms cyberattack amid AI hacking wave** — The U.S. [read more](https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/)
- **24-year-old Oracle24Shell database flaw lets remote hackers run commands** — A critical pre-authentication remote code execution (RCE) vulnerability hidden for 24 years in Oracle Database's default configuration could allow attackers to execute commands with system privileges. [read more](https://www.bleepingcomputer.com/news/security/24-year-old-oracle24shell-database-flaw-lets-remote-hackers-run-commands/)
- **Drupal Warns of Actively Exploited Critical JSON:API Flaw That Can Expose Restricted Data** — Attackers are exploiting a critical vulnerability in Drupal's core JSON:API module that can expose restricted site data, the Drupal security team said yesterday. [read more](https://thehackernews.com/2026/12/drupal-warns-of-actively-exploited.html)
- **CISA warns of critical VMware vCenter Server flaw exploited in attacks** — The U.S. [read more](https://www.bleepingcomputer.com/news/security/cisa-warns-of-critical-vmware-vcenter-server-flaw-exploited-in-attacks/)
- 5 CVEs flagged today (5 in active-exploitation KEV) — top: CVE-2026-142748 (– CVSS, 100% EPSS)

## 🔥 Top stories

### 1. Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in ASA and FTD Firewalls
*The Hacker News* — [read more](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html)

A critical flaw in Cisco Secure Firewall ASA and FTD software has been exploited in the wild, Cisco warned yesterday. Tracked as CVE-2026-131524 (CVSS score: 10.0), the bug could allow a remote attacker with no login access to run code as root or crash the device. It sits in the VPN web server, which runs when remote-access VPN is turned on. The company said it learned of the attacks in

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.8.20 Networks security

### 2. Hackers Exploit Critical FortiWeb Flaw to Plant Admin Backdoors that Survive Patching
*The Hacker News* — [read more](https://thehackernews.com/2026/12/hackers-exploit-critical-fortiweb-flaw.html)

A newly patched critical security flaw impacting Fortinet FortiWeb has come under active exploitation in the wild. The vulnerability, tracked as CVE-2026-142383 (CVSS score: 9.8), refers to a path traversal flaw in the GUI component of FortiWeb that could allow a remote unauthenticated attacker to bypass authentication and execute any requests as an administrator. Patches for the vulnerability

> 📋 **ISO 27001:** A.8.7 Protection against malware, A.8.8 Management of technical vulnerabilities

### 3. Cisco warns of max severity ASA, FTD firewall flaw exploited in attacks
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks/)

Cisco is warning of a maximum-severity remote code execution vulnerability in its Secure Firewall ASA and FTD software that is being actively exploited and could allow hackers to take complete control of affected devices.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.8.20 Networks security

### 4. AI Attack Tools are Making Margin Calls on Tech Debt
*Krebs on Security* — [read more](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/)

The recent proliferation of easy to use AI-based cyberattack platforms has unleashed a torrent of data breaches and tech outages across corporate America and the U.S. government in recent weeks. Security experts warn these attack platforms help to streamline and speed up intrusions, and that cybercriminals are finding rampant success with them not by exploiting novel "zero-day" vulnerabilities but by rapidly pinpointing where organizations have buried their infosec skeletons.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.34 Privacy and protection of PII

### 5. US Justice Department confirms cyberattack amid AI hacking wave
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/)

The U.S. Department of Justice (DOJ) is investigating a data breach after hackers compromised its emergency communications system in an AI-powered cyberattack exploiting the critical NemesIIS vulnerability.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.34 Privacy and protection of PII

### 6. 24-year-old Oracle24Shell database flaw lets remote hackers run commands
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/24-year-old-oracle24shell-database-flaw-lets-remote-hackers-run-commands/)

A critical pre-authentication remote code execution (RCE) vulnerability hidden for 24 years in Oracle Database's default configuration could allow attackers to execute commands with system privileges.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.17 Authentication information

### 7. Drupal Warns of Actively Exploited Critical JSON:API Flaw That Can Expose Restricted Data
*The Hacker News* — [read more](https://thehackernews.com/2026/12/drupal-warns-of-actively-exploited.html)

Attackers are exploiting a critical vulnerability in Drupal's core JSON:API module that can expose restricted site data, the Drupal security team said yesterday. The module gives applications a web interface to site content, and only sites with it installed are affected. Fixed versions were released yesterday for the three supported branches and, as an exception, for Drupal 10, which reached

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 8. CISA warns of critical VMware vCenter Server flaw exploited in attacks
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/cisa-warns-of-critical-vmware-vcenter-server-flaw-exploited-in-attacks/)

The U.S. Cybersecurity and Infrastructure Security Agency (CISA) is warning that attackers are exploiting two critical vulnerabilities in VMware vCenter Server and ONLYOFFICE Workspace to gain unauthenticated access and execute arbitrary commands.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2026-142748** | Microsoft .NET Framework Code Injection Vulnerability | – | 100% | ⚠️ YES (KEV) · ransomware |
| **CVE-2025-29927** | Vercel Next.js Improper Authorization Vulnerability | – | 99% | ⚠️ YES (KEV) |
| **CVE-2025-4123** | Grafana Cross-Site Scripting and Open Redirect Vulnerability | – | 97% | ⚠️ YES (KEV) |
| **CVE-2026-105519** | Microsoft Windows Improper Resolution of Path Equivalence Vulnerability | – | 96% | ⚠️ YES (KEV) |
| **CVE-2022-0342** | Zyxel Multiple Firewalls Improper Authentication Vulnerability | – | 95% | ⚠️ YES (KEV) |

## 📖 Jargon decoder

- **CVSS** — Common Vulnerability Scoring System — rates how bad a vulnerability *could* be (0-10). High CVSS does not mean anyone is actually exploiting it.
- **CVE** — Common Vulnerabilities and Exposures — the global ID system for security flaws, e.g. CVE-2026-12345.
- **RCE** — Remote Code Execution — the worst-case flaw: an attacker runs their own code on your system over the network.
- **zero-day** — A vulnerability attackers exploit before the vendor has released a patch — defenders start at zero days of warning.
- **KEV** — CISA's Known Exploited Vulnerabilities catalog — CVEs confirmed to be abused by attackers in the real world. If it's in KEV, patching it jumps to the top of the list.
- **EPSS** — Exploit Prediction Scoring System — a 0-100% probability that a CVE will be exploited in the next 30 days. Better prioritization signal than CVSS alone.

<sub>Sources unavailable this run: AI explanations (HTTPError)</sub>

---
*Generated by [CyberBrief](https://github.com/manjou/cyberbrief) — free, open source, no AI required.*