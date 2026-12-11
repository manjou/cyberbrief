# 🛡️ CyberBrief — GRC — Friday, 11 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: breaches, regulation, and compliance impact.*

## 🔥 Top stories

### 1. Microsoft Issues Emergency Patch for Another Actively Exploited IIS RCE Vulnerability
*The Hacker News* — [read more](https://thehackernews.com/2026/12/microsoft-releases-emergency-patch-for.html)

Microsoft has released an out-of-band security update for a critical vulnerability affecting Internet Information Services (IIS) that has been exploited in the wild. The vulnerability, CVE-2026-105519 (CVSS score: 8.1), is a case of remote code execution arising from improper resolution of path equivalence. "Successful exploitation requires an affected application to use ASP.NET Forms

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 2. Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation
*The Hacker News* — [read more](https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html)

A critical vulnerability impacting Fortinet FortiManager and FortiAnalyzer has come under active exploitation in the wild, the company has disclosed. Tracked as CVE-2026-147577 (CVSS score: 9.6), the flaw refers to a case of authentication bypass in the administrative interface. "An improper authentication [CWE-287] vulnerability in FortiManager and FortiAnalyzer may allow an unauthenticated

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.17 Authentication information

### 3. The Best Gift You Can Give This Holiday Season: A Secure Network, (Thu, Dec 10th)
*SANS ISC* — [read more](https://isc.sans.edu/diary/rss/33604)

Back in January 2025, I wrote a diary about a 12-year-old Netgear router vulnerability being actively exploited in the wild to install a Monero cryptocurrency miner &#x5b;1&#x5d;. The vulnerability was first disclosed in May 2013, but its CVE entry (CVE-2024-12847, CVSS 3.1 score 9.8) was formally assigned only on 10 January 2025. I wrapped up that diary by reminding everyone to take a moment to ensure their routers are up to date.&#xd;

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.8.20 Networks security

### 4. SharePoint 0-Day Exploited 2 Months Pre-Patch, NetScaler Hit With Firmware-Resistant Bootkit
*The Hacker News* — [read more](https://thehackernews.com/2026/12/sharepoint-0-day-exploited-2-months-pre.html)

A security flaw impacting Microsoft SharePoint Server was exploited as a zero-day by a suspected China-nexus cyber espionage cluster dubbed Plume Castle (formerly UNC6851) two months before it was patched by Microsoft. That's according to new findings from Google Threat Intelligence Group (GTIG) and Mandiant, which attributed the group to multiple months-long intrusions targeting

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 5. Microsoft releases emergency patch for new IIS zero-day exploited in attacks
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/microsoft-releases-emergency-patch-for-new-iis-zero-day-exploited-in-attacks/)

Microsoft has released emergency out-of-band security updates to patch a new critical Internet Information Services (IIS) vulnerability that attackers exploited in zero-day attacks.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 6. Exposed ransomware server reveals 238 compromised FortiGate firewalls
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/exposed-ransomware-server-reveals-238-compromised-fortigate-firewalls/)

An exposed ransomware staging server has revealed a threat actor's compromise of 238 Fortinet FortiGate firewalls across 27 countries as part of a campaign to steal credentials and breach corporate networks in ransomware attacks.

> 📋 **ISO 27001:** A.8.13 Information backup, A.5.34 Privacy and protection of PII

### 7. Ryanair data breach at payment provider impacts 500,000 passengers
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/ryanair-data-breach-at-payment-provider-impacts-500-000-passengers/)

Irish airline Ryanair has disclosed that a data breach at its third-party payment service provider, APEXX, exposed the personal information of approximately 500,000 passengers.

> 📋 **ISO 27001:** A.5.19 Supplier relationships, A.5.34 Privacy and protection of PII

### 8. Avant Data Breach Impacts Close to 11 Million People
*SecurityWeek* — [read more](https://www.securityweek.com/avant-data-breach-impacts-close-to-11-million-people/)

With nearly 11 million people affected, the incident ranks among the largest data breaches disclosed in 2026.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII, A.5.24 Incident management planning

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2026-142748** | Microsoft .NET Framework Code Injection Vulnerability | – | 100% | ⚠️ YES (KEV) · ransomware |
| **CVE-2026-61500** | Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability | – | 55% | ⚠️ YES (KEV) |
| **CVE-2026-136716** | Drupal Core Improper Check for Unusual or Exceptional Conditions Vulnerability | – | 55% | ⚠️ YES (KEV) |
| **CVE-2026-147577** | Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability | 9.8 | 4% | ⚠️ YES (KEV) |
| **CVE-2026-105519** | Microsoft Windows Improper Resolution of Path Equivalence Vulnerability | 8.1 | 9% | ⚠️ YES (KEV) |

## 📖 Jargon decoder

- **CVSS** — Common Vulnerability Scoring System — rates how bad a vulnerability *could* be (0-10). High CVSS does not mean anyone is actually exploiting it.
- **CVE** — Common Vulnerabilities and Exposures — the global ID system for security flaws, e.g. CVE-2026-12345.
- **RCE** — Remote Code Execution — the worst-case flaw: an attacker runs their own code on your system over the network.
- **zero-day** — A vulnerability attackers exploit before the vendor has released a patch — defenders start at zero days of warning.
- **ransomware** — Malware that encrypts your files and demands payment. Modern gangs also steal data first and threaten to publish it (double extortion).
- **KEV** — CISA's Known Exploited Vulnerabilities catalog — CVEs confirmed to be abused by attackers in the real world. If it's in KEV, patching it jumps to the top of the list.
- **EPSS** — Exploit Prediction Scoring System — a 0-100% probability that a CVE will be exploited in the next 30 days. Better prioritization signal than CVSS alone.

<sub>Sources unavailable this run: AI explanations (HTTPError)</sub>

---
*Generated by [CyberBrief](https://github.com/manjou/cyberbrief) — free, open source, no AI required.*