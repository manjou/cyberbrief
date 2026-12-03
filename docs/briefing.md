# 🛡️ CyberBrief — SOC — Thursday, 03 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: active exploitation, incident response, and threat activity.*

## 🕔 5pm recap

*Didn't get through this morning? Here's the quick version — full detail is still below.*

- **New Django4Shell Vulnerability Enables Django RCE via GeoDjango Form Validation** — The maintainers of Django have released versions 6.1.4, 6.0.11, and 5.2.20 to address seven security vulnerabilities, including a critical security flaw that could potentially enable remote code execution. [read more](https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html)
- **Lawmakers Probe Data Security at ID Verification Firms** — Lawmakers in the House and Senate are investigating the data security and privacy practices of leading ID verification companies, following the recent data breach at IDScan.net that exposed digital scans of more than 153 million drivers licenses from people in the United States and Canada. [read more](https://krebsonsecurity.com/2026/12/lawmakers-probe-data-security-at-id-verification-firms/)
- **Osaic Wealth data breach impacts personal info of 3.3 million people** — Independent broker-dealer and investment adviser Osaic Wealth is notifying customers about a security breach that exposed sensitive personal information. [read more](https://www.bleepingcomputer.com/news/security/osaic-wealth-data-breach-impacts-personal-info-of-33-million-people/)
- **Fake 2FA and AI apps on Microsoft Store hide backdoors** — Fake Windows applications disguised as two-factor authentication tools and an AI image upscaler were available on the Microsoft Store between September and November. [read more](https://www.bleepingcomputer.com/news/security/fake-2fa-and-ai-apps-on-microsoft-store-hide-backdoors/)
- **Google Fixes Android Video Decoder and IMS Flaws That Could Allow RCE Without User Interaction** — Three security flaws fixed in Android 17 QPR2 could let an attacker run code on a device without any action from its user, according to the CVE descriptions Google wrote for them. [read more](https://thehackernews.com/2026/12/google-fixes-android-video-decoder-and.html)
- **When a "significant" cryptographic weakness is not a critical cyber security issue, (Tue, Dec 1st)** — Over the past couple of months, we&#x27ve seen quite a few examples of AI-assisted research yielding results, which had previously eluded human researchers &#xe2;&#x80;&#x93; whether in the form of identification of vulnerabilities in the Linux kernel&#x5b;1&#x5d;, discovery of new exploitation vectors for vulnerabilities in PHP&#x5b;2&#x5d;, or &#xe2;&#x80;&#x93; somewhat outside of the realm of cyber security, though not entirely unrelated to it &#xe2;&#x80;&#x93; the recent proof of the…. [read more](https://isc.sans.edu/diary/rss/33562)
- **Microsoft Details AI-Assisted ISP Attack That Compromised Three Peer Servers in 13 Minutes** — Microsoft has disclosed details of a "rapid, adaptive intrusion" at an unspecified internet service provider (ISP) that involved the use of an artificial intelligence (AI)-native security testing platform called CyberStrikeAI. [read more](https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html)
- **Proliance Surgeons, Omni Insurance Data Breaches Each Affect Over 1 Million** — A breach at Proliance Surgeons claimed by Payouts King affects 1.69 million people, and Omni Insurance reports 1.49 million impacted. [read more](https://www.securityweek.com/proliance-surgeons-omni-insurance-data-breaches-each-affect-over-1-million/)
- 5 CVEs flagged today (5 in active-exploitation KEV) — top: CVE-2026-129243 (– CVSS, 71% EPSS)

## 🔥 Top stories

### 1. New Django4Shell Vulnerability Enables Django RCE via GeoDjango Form Validation
*The Hacker News* — [read more](https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html)

The maintainers of Django have released versions 6.1.4, 6.0.11, and 5.2.20 to address seven security vulnerabilities, including a critical security flaw that could potentially enable remote code execution. The vulnerability, tracked as CVE-2026-124827 (CVSS score: 9.0), has been codenamed Django4shell by Mohamed K. Fathy, head of cybersecurity at Robusta Technology Group. It's an incomplete fix

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 2. Lawmakers Probe Data Security at ID Verification Firms
*Krebs on Security* — [read more](https://krebsonsecurity.com/2026/12/lawmakers-probe-data-security-at-id-verification-firms/)

Lawmakers in the House and Senate are investigating the data security and privacy practices of leading ID verification companies, following the recent data breach at IDScan.net that exposed digital scans of more than 153 million drivers licenses from people in the United States and Canada.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

### 3. Osaic Wealth data breach impacts personal info of 3.3 million people
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/osaic-wealth-data-breach-impacts-personal-info-of-33-million-people/)

Independent broker-dealer and investment adviser Osaic Wealth is notifying customers about a security breach that exposed sensitive personal information.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

### 4. Fake 2FA and AI apps on Microsoft Store hide backdoors
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/fake-2fa-and-ai-apps-on-microsoft-store-hide-backdoors/)

Fake Windows applications disguised as two-factor authentication tools and an AI image upscaler were available on the Microsoft Store between September and November.

> 📋 **ISO 27001:** A.8.7 Protection against malware, A.5.17 Authentication information

### 5. Google Fixes Android Video Decoder and IMS Flaws That Could Allow RCE Without User Interaction
*The Hacker News* — [read more](https://thehackernews.com/2026/12/google-fixes-android-video-decoder-and.html)

Three security flaws fixed in Android 17 QPR2 could let an attacker run code on a device without any action from its user, according to the CVE descriptions Google wrote for them. They sit among 85 flaws the company disclosed yesterday in the quarterly release's security notes, and a device is protected once it runs QPR2 with a security patch level of 2026-12-01 or later. Two of them could be

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 6. When a "significant" cryptographic weakness is not a critical cyber security issue, (Tue, Dec 1st)
*SANS ISC* — [read more](https://isc.sans.edu/diary/rss/33562)

Over the past couple of months, we&#x27ve seen quite a few examples of AI-assisted research yielding results, which had previously eluded human researchers &#xe2;&#x80;&#x93; whether in the form of identification of vulnerabilities in the Linux kernel&#x5b;1&#x5d;, discovery of new exploitation vectors for vulnerabilities in PHP&#x5b;2&#x5d;, or &#xe2;&#x80;&#x93; somewhat outside of the realm of cyber security, though not entirely unrelated to it &#xe2;&#x80;&#x93; the recent proof of the…

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.8.24 Use of cryptography

### 7. Microsoft Details AI-Assisted ISP Attack That Compromised Three Peer Servers in 13 Minutes
*The Hacker News* — [read more](https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html)

Microsoft has disclosed details of a "rapid, adaptive intrusion" at an unspecified internet service provider (ISP) that involved the use of an artificial intelligence (AI)-native security testing platform called CyberStrikeAI. "The techniques were largely familiar, but the operation placed PHP shells on three peer servers within 13 minutes and repeatedly adjusted credentials, tools, and routes

> 📋 **ISO 27001:** A.5.17 Authentication information

### 8. Proliance Surgeons, Omni Insurance Data Breaches Each Affect Over 1 Million
*SecurityWeek* — [read more](https://www.securityweek.com/proliance-surgeons-omni-insurance-data-breaches-each-affect-over-1-million/)

A breach at Proliance Surgeons claimed by Payouts King affects 1.69 million people, and Omni Insurance reports 1.49 million impacted.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2026-129243** | OSGeo GeoServer Incorrect Authorization Vulnerability | – | 71% | ⚠️ YES (KEV) |
| **CVE-2026-133968** | Project MONAI MONAI Label Path Traversal Vulnerability | – | 63% | ⚠️ YES (KEV) |
| **CVE-2026-129448** | Apache Roller Deserialization of Untrusted Data Vulnerability | – | 52% | ⚠️ YES (KEV) |
| **CVE-2026-133469** | Vates Xen Orchestra Improper Validation of Specified Type of Input Vulnerability | – | 33% | ⚠️ YES (KEV) |
| **CVE-2026-120705** | OSGeo GeoServer XML Injection Vulnerability | – | 23% | ⚠️ YES (KEV) |

## 📖 Jargon decoder

- **CVSS** — Common Vulnerability Scoring System — rates how bad a vulnerability *could* be (0-10). High CVSS does not mean anyone is actually exploiting it.
- **CVE** — Common Vulnerabilities and Exposures — the global ID system for security flaws, e.g. CVE-2026-12345.
- **RCE** — Remote Code Execution — the worst-case flaw: an attacker runs their own code on your system over the network.
- **KEV** — CISA's Known Exploited Vulnerabilities catalog — CVEs confirmed to be abused by attackers in the real world. If it's in KEV, patching it jumps to the top of the list.
- **EPSS** — Exploit Prediction Scoring System — a 0-100% probability that a CVE will be exploited in the next 30 days. Better prioritization signal than CVSS alone.

<sub>Sources unavailable this run: AI explanations (HTTPError)</sub>

---
*Generated by [CyberBrief](https://github.com/manjou/cyberbrief) — free, open source, no AI required.*