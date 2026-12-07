# 🛡️ CyberBrief — SOC — Monday, 07 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: active exploitation, incident response, and threat activity.*

## 🔥 Top stories

### 1. Microsoft Warns of Exploited Exchange Zero-Day
*SecurityWeek* — [read more](https://www.securityweek.com/microsoft-warns-of-exploited-exchange-zero-day/)

The flaw allows an unauthenticated attacker to read a recipient’s emails or send mail on their behalf.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 2. CISA warns of actively exploited Microsoft Azure vulnerability
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/cisa-warns-of-actively-exploited-microsoft-azure-vulnerability/)

The US Cybersecurity and Infrastructure Security Agency (CISA) ordered government agencies to mitigate a Microsoft Azure API Management (APIM) flaw (tracked as CVE-2026-139934) that has been exploited to steal API credentials.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 3. New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available
*The Hacker News* — [read more](https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html)

Attackers are exploiting a previously unknown vulnerability in Outlook Web Access, the webmail interface of on-premises Microsoft Exchange Server, Microsoft said on Sunday. A specially crafted email can run malicious JavaScript in the reader's webmail session when it is opened and certain other interaction conditions are met. The flaw, tracked as CVE-2026-145693 (CVSS score: 9.3), affects

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 4. ⚡ Recap: Exchange 0-Day, iPhone Exploit Kits, AI-Powered Attacks, Fake MCP Servers and More
*The Hacker News* — [read more](https://thehackernews.com/2026/12/weekly-recap-exchange-0-day-iphone.html)

How much can go wrong while you're doing everything you're supposed to? Reading your work email, installing a tool with good reviews, visiting a familiar website, or paying for a newspaper subscription. All fairly boring activities. All feature in this week's security news. What's worth paying attention to is how little some of these attacks need from the victim. Even the software we use to get

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 5. Patchwork Hackers Target 123 Organizations in Espionage Campaigns Using BADNEWS Backdoor
*The Hacker News* — [read more](https://thehackernews.com/2026/12/patchwork-hackers-target-123.html)

Cybersecurity researchers have disclosed multiple cyber espionage campaigns orchestrated by an India-nexus threat actor dubbed Patchwork (aka Chinastrats, Dropping Elephant, Louse, Operation Hangover, Quilted Tiger, and Zinc Emerson) targeting various organizations in Pakistan, China, and Sri Lanka. Targets of the spear-phishing attacks primarily include government entities, telecommunications

> 📋 **ISO 27001:** A.8.7 Protection against malware, A.6.3 Awareness, education and training

### 6. TeamViewer Warns of Critical CVSS 10.0 Flaw That Could Allow Remote Code Execution
*The Hacker News* — [read more](https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html)

TeamViewer on Monday released security updates for all supported platforms, including a fix for a critical vulnerability chain that could allow an attacker to execute code over a network. The vulnerability, tracked as CVE-2026-125690, carries a CVSS score of 10.0, indicating maximum severity. "Successful exploitation could allow an attacker to execute code on affected devices over a network.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 7. Liberty Mutual investigates data breach after hackers email customers
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/)

Liberty Mutual is investigating a data breach involving a third-party vendor after a new data extortion group known as Redwire began emailing customers, claiming to have stolen and leaked their personal information.

> 📋 **ISO 27001:** A.5.19 Supplier relationships, A.5.34 Privacy and protection of PII

### 8. Mixpanel Resets Credentials in Response to Cyberattack
*SecurityWeek* — [read more](https://www.securityweek.com/mixpanel-resets-credentials-in-response-to-cyberattack/)

Hackers exploited a vulnerability in third-party, open source software to access its systems.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.19 Supplier relationships

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2026-133968** | Project MONAI MONAI Label Path Traversal Vulnerability | – | 63% | ⚠️ YES (KEV) |
| **CVE-2026-61500** | Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability | – | 55% | ⚠️ YES (KEV) |
| **CVE-2026-120705** | OSGeo GeoServer XML Injection Vulnerability | – | 40% | ⚠️ YES (KEV) |
| **CVE-2026-129243** | OSGeo GeoServer Incorrect Authorization Vulnerability | – | 39% | ⚠️ YES (KEV) |
| **CVE-2026-133469** | Vates Xen Orchestra Improper Validation of Specified Type of Input Vulnerability | – | 33% | ⚠️ YES (KEV) |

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