# 🛡️ CyberBrief — Net+ — Wednesday, 09 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: network infrastructure — a lighter refresh day.*

## 🔥 Top stories

### 1. Critical ASP.NET NemesIIS Flaw Draws Exploitation Attempts Just Hours After Disclosure
*The Hacker News* — [read more](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html)

A newly patched critical security flaw impacting classic ASP.NET is already witnessing active exploitation efforts in the wild, less than 24 hours of public disclosure. The vulnerability in question is CVE-2026-142748 (CVSS score: 9.8), a case of unauthenticated remote code execution affecting Microsoft Internet Information Services (IIS) servers that have ASP.NET enabled. .NET 5+ and .NET Core

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 2. NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/)

A critical vulnerability dubbed NemesIIS (CVE-2026-142748) in Microsoft's Internet Information Services (IIS) web server and ASP.NET can be exploited with a single unauthenticated HTTP request to breach corporate applications built on them, from Exchange email to RD Web Access and Citrix remote access portals.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 3. Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login
*The Hacker News* — [read more](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html)

Ivanti, SAP, and WatchGuard released patches yesterday for critical flaws in their enterprise software and firewalls, including three rated a maximum 10.0 on the CVSS scale that need no login to exploit. The most severe allows a remote attacker to run code on Ivanti IT Service Management (ITSM) servers, while the other two allow outsiders to read and change protected data in SAP Commerce Cloud

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 4. Microsoft Patches 1,300+ Flaws, Warns of Exchange Zero-Day
*Krebs on Security* — [read more](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/)

Microsoft today released updates to plug more than 1,300 security holes in Windows and related software, the second-largest Patch Tuesday ever for Redmond. The software giant also warned that attackers are exploiting a critical, as-yet unpatched bug in Outlook Web Access to read or send email from vulnerable Exchange Server mailboxes.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 5. Windows IIS2Bleed flaw lets hackers steal ASP.NET keys, gain RCE
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/)

A new vulnerability dubbed IIS2Bleed (CVE-2026-145705) in Microsoft Windows allows unauthenticated remote attackers to read server memory and steal sensitive data, potentially leading to remote code execution (RCE) under certain IIS/ASP.NET configurations.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 6. IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers
*The Hacker News* — [read more](https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html)

A flaw in HTTP.sys, the Windows driver that answers web requests for IIS, can leak a server's memory to anyone who can reach it over the network. Researchers at the security companies HWG Sababa and Equixly demonstrated in a lab that the leak can expose an ASP.NET application's cryptographic keys, allowing an attacker to run commands without logging in. Microsoft fixed the flaw, tracked as

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.34 Privacy and protection of PII

### 7. NemesIIS - patch your Microsoft IIS servers immediately, (Wed, Dec 9th)
*SANS ISC* — [read more](https://isc.sans.edu/diary/rss/33592)

EDIT: since the full RCE exploit is out, and this can be easily made wormable, we are raising Infocon to YELLOW.&#xd;

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 8. Microsoft Patches Critical ASP.NET Flaw (9.8) Enabling Unauthenticated RCE via One HTTP Request
*The Hacker News* — [read more](https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html)

A critical vulnerability in classic ASP.NET, the web framework that runs on the .NET Framework, allows attackers to run code without logging in on unpatched Internet Information Services (IIS) servers that have ASP.NET enabled. Microsoft fixed the flaw, tracked as CVE-2026-142748 and called NemesIIS, in yesterday's monthly security updates. The researchers have since published full technical

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2026-61500** | Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability | – | 55% | ⚠️ YES (KEV) |
| **CVE-2026-136716** | Drupal Core Improper Check for Unusual or Exceptional Conditions Vulnerability | – | 55% | ⚠️ YES (KEV) |
| **CVE-2026-145693** | Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability | 9.3 | 3% | ⚠️ YES (KEV) |
| **CVE-2026-120705** | OSGeo GeoServer XML Injection Vulnerability | – | 40% | ⚠️ YES (KEV) |
| **CVE-2026-103406** | Hewlett Packard Enterprise (HPE) Juniper Session Smart Conductor and Session Smart Router OS Command Injection Vulnerability | – | 2% | ⚠️ YES (KEV) |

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