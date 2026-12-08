# 🛡️ CyberBrief — GRC — Tuesday, 08 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: breaches, regulation, and compliance impact.*

## 🔥 Top stories

### 1. CISA orders feds to mitigate exploited Exchange flaw by Thursday
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/)

The US Cybersecurity and Infrastructure Security Agency (CISA) ordered government agencies on Monday to mitigate an actively exploited Exchange Server flaw.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 2. Australia Post discloses data breach affecting 5 million customers
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/australia-post-discloses-data-breach-affecting-5-million-customers/)

Australia Post has disclosed a data breach after attackers stole the data of 5 million customers and 335,000 current and former employees.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII, A.8.2 Privileged access rights

### 3. 274 Million Emails Potentially Impacted by DoorDash Data Breach
*SecurityWeek* — [read more](https://www.securityweek.com/274-million-emails-potentially-impacted-by-doordash-data-breach/)

A threat actor has published a sample of 6.9 million records allegedly stolen from DoorDash.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

### 4. NRG Energy discloses data breach exposing customer information
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/nrg-energy-discloses-data-breach-exposing-customer-information/)

Fortune 500 company NRG Energy has disclosed a data breach after attackers stole the personal information of an unknown number of customers.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

### 5. 5 AI Attacks of 2026: What to Test on Your Website Now
*The Hacker News* — [read more](https://thehackernews.com/2026/12/5-ai-attacks-of-2026-what-to-test-on.html)

TL;DR AI agents did real operational work in 2026. They scanned applications, exploited weaknesses, and helped steal data. Human involvement varied across campaigns. Several campaigns repurposed open-source pentesting tools built for defenders and pointed them at real organizations. See what your web app exposes. Start your 30-day free trial → The systems in these attacks were familiar:

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 6. CISA Warns of Critical Microsoft Exchange Flaw Hackers Are Exploiting to Target Email Accounts
*The Hacker News* — [read more](https://thehackernews.com/2026/12/cisa-warns-of-critical-microsoft.html)

The U.S. Cybersecurity and Infrastructure Security Agency (CISA) on Monday added a critical security flaw impacting Microsoft Exchange to its Known Exploited Vulnerabilities (KEV) catalog, citing evidence of active exploitation. The vulnerability, tracked as CVE-2026-145693 (CVSS score: 9.3), has been described as a spoofing vulnerability impacting Exchange Server. "Microsoft Exchange Server

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 7. New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available
*The Hacker News* — [read more](https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html)

Attackers are exploiting a previously unknown vulnerability in Outlook Web Access, the webmail interface of on-premises Microsoft Exchange Server, Microsoft said on Sunday. A specially crafted email can run malicious JavaScript in the reader's webmail session when it is opened and certain other interaction conditions are met. The flaw, tracked as CVE-2026-145693 (CVSS score: 9.3), affects

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 8. DoorDash hack allegedly exposed 274 million email addresses
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/doordash-hack-allegedly-exposed-274-million-email-addresses/)

Breach notification service Have I Been Pwned (HIBP) received 274 million unique email addresses allegedly obtained from the DoorDash hack disclosed last week.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2026-61500** | Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability | – | 55% | ⚠️ YES (KEV) |
| **CVE-2026-136716** | Drupal Core Improper Check for Unusual or Exceptional Conditions Vulnerability | – | 55% | ⚠️ YES (KEV) |
| **CVE-2026-145693** | Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability | 9.3 | 3% | ⚠️ YES (KEV) |
| **CVE-2026-120705** | OSGeo GeoServer XML Injection Vulnerability | – | 40% | ⚠️ YES (KEV) |
| **CVE-2026-129243** | OSGeo GeoServer Incorrect Authorization Vulnerability | – | 39% | ⚠️ YES (KEV) |

## 📖 Jargon decoder

- **KEV** — CISA's Known Exploited Vulnerabilities catalog — CVEs confirmed to be abused by attackers in the real world. If it's in KEV, patching it jumps to the top of the list.
- **CVSS** — Common Vulnerability Scoring System — rates how bad a vulnerability *could* be (0-10). High CVSS does not mean anyone is actually exploiting it.
- **CVE** — Common Vulnerabilities and Exposures — the global ID system for security flaws, e.g. CVE-2026-12345.
- **RCE** — Remote Code Execution — the worst-case flaw: an attacker runs their own code on your system over the network.
- **zero-day** — A vulnerability attackers exploit before the vendor has released a patch — defenders start at zero days of warning.
- **EPSS** — Exploit Prediction Scoring System — a 0-100% probability that a CVE will be exploited in the next 30 days. Better prioritization signal than CVSS alone.

<sub>Sources unavailable this run: AI explanations (HTTPError)</sub>

---
*Generated by [CyberBrief](https://github.com/manjou/cyberbrief) — free, open source, no AI required.*