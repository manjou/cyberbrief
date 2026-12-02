# 🛡️ CyberBrief — Net+ — Wednesday, 02 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: network infrastructure — a lighter refresh day.*

## 🕔 5pm recap

*Didn't get through this morning? Here's the quick version — full detail is still below.*

- **CISA orders federal agencies to patch HFS servers by Thursday** — The US Cybersecurity and Infrastructure Security Agency (CISA) ordered government agencies on Monday to patch a critical Rejetto HFS (HTTP File Server) flaw that hackers are exploiting in the wild. [read more](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-patch-critical-hfs-flaw-exploited-in-attacks-by-thursday/)
- **Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution** — Threat actors are actively exploiting a newly patched critical security flaw in the WP Rocket caching plugin for WordPress. [read more](https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html)
- **easyDNS Data Breach Impacts Customer Information** — The exposed information includes AWS keys, names, contact details, limited billing data, and email password hashes. [read more](https://www.securityweek.com/easydns-data-breach-impacts-customer-information/)
- **Fake 2FA and AI apps on Microsoft Store hide backdoors** — Fake Windows applications disguised as two-factor authentication tools and an AI image upscaler were available on the Microsoft Store between September and November. [read more](https://www.bleepingcomputer.com/news/security/fake-2fa-and-ai-apps-on-microsoft-store-hide-backdoors/)
- **Japan's largest power company JERA hacked, operations unaffected** — JERA, Japan's largest power generation company, disclosed a data breach over the weekend after attackers breached its systems and stole data. [read more](https://www.bleepingcomputer.com/news/security/japans-largest-power-company-jera-confirms-breach-operations-unaffected/)
- **Critical WordPress WP Rocket Vulnerability Exploited Days After Patching** — Insufficient validation allows attackers to cause a website to download a malicious payload, leading to unauthenticated code execution. [read more](https://www.securityweek.com/critical-wordpress-wp-rocket-vulnerability-exploited-days-after-patching/)
- **Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot** — AI models at Google and Anthropic independently found a critical flaw in EDK II's network-boot code months before its October disclosure, the two companies said in accounts published last week and on Monday. [read more](https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html)
- **Backdoored PHP Obfuscator, (Sun, Nov 29th)** — There are many reasons why someone would obfuscate backdoors. [read more](https://isc.sans.edu/diary/rss/33556)
- 5 CVEs flagged today (5 in active-exploitation KEV) — top: CVE-2026-129243 (8.8 CVSS, 71% EPSS)

## 🔥 Top stories

### 1. CISA orders federal agencies to patch HFS servers by Thursday
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-patch-critical-hfs-flaw-exploited-in-attacks-by-thursday/)

The US Cybersecurity and Infrastructure Security Agency (CISA) ordered government agencies on Monday to patch a critical Rejetto HFS (HTTP File Server) flaw that hackers are exploiting in the wild.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 2. Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution
*The Hacker News* — [read more](https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html)

Threat actors are actively exploiting a newly patched critical security flaw in the WP Rocket caching plugin for WordPress. The vulnerability, tracked as CVE-2026-125812, is rated 9.8 on the CVSS scoring system. It affects all versions of the plugin prior to version 3.24.2, which was released on November 19, 2026. According to WP Rocket's website, the premium caching plugin is used by more

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 3. easyDNS Data Breach Impacts Customer Information
*SecurityWeek* — [read more](https://www.securityweek.com/easydns-data-breach-impacts-customer-information/)

The exposed information includes AWS keys, names, contact details, limited billing data, and email password hashes.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII, A.5.23 Cloud services security

### 4. Fake 2FA and AI apps on Microsoft Store hide backdoors
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/fake-2fa-and-ai-apps-on-microsoft-store-hide-backdoors/)

Fake Windows applications disguised as two-factor authentication tools and an AI image upscaler were available on the Microsoft Store between September and November.

> 📋 **ISO 27001:** A.8.7 Protection against malware, A.5.17 Authentication information

### 5. Japan's largest power company JERA hacked, operations unaffected
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/japans-largest-power-company-jera-confirms-breach-operations-unaffected/)

JERA, Japan's largest power generation company, disclosed a data breach over the weekend after attackers breached its systems and stole data.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

### 6. Critical WordPress WP Rocket Vulnerability Exploited Days After Patching
*SecurityWeek* — [read more](https://www.securityweek.com/critical-wordpress-wp-rocket-vulnerability-exploited-days-after-patching/)

Insufficient validation allows attackers to cause a website to download a malicious payload, leading to unauthenticated code execution.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 7. Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot
*The Hacker News* — [read more](https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html)

AI models at Google and Anthropic independently found a critical flaw in EDK II's network-boot code months before its October disclosure, the two companies said in accounts published last week and on Monday. The 18-year-old bug, tracked as CVE-2026-97631, allows an attacker who can reach a machine over the network while it boots to run code on it before the operating system loads. In lab

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 8. Backdoored PHP Obfuscator, (Sun, Nov 29th)
*SANS ISC* — [read more](https://isc.sans.edu/diary/rss/33556)

There are many reasons why someone would obfuscate backdoors. Few of them are "good". Many websites offer easy-to-use web-based tools to obfuscate PHP code. One of our readers, Patrick Scholing from DNSBunker.org, spotted an interesting one that does a bit more than simply obfuscate code: obfuscator&#x5b;.&#x5d;tools.&#xd;

> 📋 **ISO 27001:** A.8.7 Protection against malware

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2026-129243** | OSGeo GeoServer Incorrect Authorization Vulnerability | 8.8 | 71% | ⚠️ YES (KEV) |
| **CVE-2026-40217** | BerriAI LiteLLM Unprotected Alternate Channel Vulnerability | – | 83% | ⚠️ YES (KEV) |
| **CVE-2026-120705** | OSGeo GeoServer XML Injection Vulnerability | 8.6 | 21% | ⚠️ YES (KEV) |
| **CVE-2026-133968** | Project MONAI MONAI Label Path Traversal Vulnerability | – | 63% | ⚠️ YES (KEV) |
| **CVE-2026-90436** | Apache Axis Unsafe Reflection Vulnerability | – | 60% | ⚠️ YES (KEV) |

## 📖 Jargon decoder

- **CVSS** — Common Vulnerability Scoring System — rates how bad a vulnerability *could* be (0-10). High CVSS does not mean anyone is actually exploiting it.
- **CVE** — Common Vulnerabilities and Exposures — the global ID system for security flaws, e.g. CVE-2026-12345.
- **RCE** — Remote Code Execution — the worst-case flaw: an attacker runs their own code on your system over the network.
- **KEV** — CISA's Known Exploited Vulnerabilities catalog — CVEs confirmed to be abused by attackers in the real world. If it's in KEV, patching it jumps to the top of the list.
- **EPSS** — Exploit Prediction Scoring System — a 0-100% probability that a CVE will be exploited in the next 30 days. Better prioritization signal than CVSS alone.

<sub>Sources unavailable this run: AI explanations (HTTPError)</sub>

---
*Generated by [CyberBrief](https://github.com/manjou/cyberbrief) — free, open source, no AI required.*