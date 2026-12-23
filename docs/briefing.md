# 🛡️ CyberBrief — Net+ — Wednesday, 23 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: network infrastructure — a lighter refresh day.*

## 🕔 5pm recap

*Didn't get through this morning? Here's the quick version — full detail is still below.*

- **ServiceNow warns of AI Platform zero-day exploited in attacks** — ServiceNow warned customers to patch a critical-severity zero-day vulnerability in its AI Platform that threat actors have been exploiting in the wild. [read more](https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/)
- **Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created** — Attackers who gained access to customers' Microsoft environments using credentials stolen from Ivanti's cloud service desk created their own secrets for other applications there and signed in with them, Microsoft said. [read more](https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html)
- **CISA Calls for Urgent Patching of ServiceNow Flaw Exploited as Zero-Day** — The sandbox escape could allow remote, unauthenticated attackers to execute arbitrary code on affected instances. [read more](https://www.securityweek.com/cisa-calls-for-urgent-patching-of-servicenow-flaw-exploited-as-zero-day/)
- **Critical Trellix Vulnerabilities Linked to Zero-Day Attacks** — The cybersecurity firm has patched three HX appliance flaws, but it’s unclear how many of them were exploited before fixes arrived. [read more](https://www.securityweek.com/critical-trellix-vulnerabilities-linked-to-zero-day-attacks/)
- **OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access** — OpenWrt released version 25.12.7 this week to fix a critical flaw that lets anyone able to reach a router's web interface run commands as root without logging in, the project said. [read more](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html)
- **Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials** — Cybersecurity researchers have disclosed a software supply chain attack targeting PyMilvus, the official Python SDK for Zilliz's open-source Milvus vector database. [read more](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html)
- **Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password Hashes** — The World Wide Web Consortium (W3C), the web standards organization, has reset every account password after an attacker broke into its network through its public HTML validator and copied its store of hashed account passwords, the organization said yesterday. [read more](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html)
- **Financial services giant Voya discloses data breach affecting advisors** — American financial services company Voya Financial disclosed a data breach after attackers breached its online portals and stole the personal information of thousands of financial advisors. [read more](https://www.bleepingcomputer.com/news/security/voya-financial-discloses-data-breach-exposing-financial-advisors-info/)
- 5 CVEs flagged today (5 in active-exploitation KEV) — top: CVE-2026-142748 (– CVSS, 100% EPSS)

## 🔥 Top stories

### 1. ServiceNow warns of AI Platform zero-day exploited in attacks
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/)

ServiceNow warned customers to patch a critical-severity zero-day vulnerability in its AI Platform that threat actors have been exploiting in the wild.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 2. Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created
*The Hacker News* — [read more](https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html)

Attackers who gained access to customers' Microsoft environments using credentials stolen from Ivanti's cloud service desk created their own secrets for other applications there and signed in with them, Microsoft said. That means replacing the stolen credentials alone can leave the attackers a way back in. The company matched key IDs recorded in later successful sign-ins to client secrets that

> 📋 **ISO 27001:** A.5.23 Cloud services security, A.5.17 Authentication information

### 3. CISA Calls for Urgent Patching of ServiceNow Flaw Exploited as Zero-Day
*SecurityWeek* — [read more](https://www.securityweek.com/cisa-calls-for-urgent-patching-of-servicenow-flaw-exploited-as-zero-day/)

The sandbox escape could allow remote, unauthenticated attackers to execute arbitrary code on affected instances.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 4. Critical Trellix Vulnerabilities Linked to Zero-Day Attacks
*SecurityWeek* — [read more](https://www.securityweek.com/critical-trellix-vulnerabilities-linked-to-zero-day-attacks/)

The cybersecurity firm has patched three HX appliance flaws, but it’s unclear how many of them were exploited before fixes arrived.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 5. OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access
*The Hacker News* — [read more](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html)

OpenWrt released version 25.12.7 this week to fix a critical flaw that lets anyone able to reach a router's web interface run commands as root without logging in, the project said. The flaw is in uhttpd, the web server enabled by default alongside LuCI, the browser interface for managing OpenWrt routers. The default firewall blocks access to the web server from the internet, so with standard

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.8.20 Networks security

### 6. Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials
*The Hacker News* — [read more](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html)

Cybersecurity researchers have disclosed a software supply chain attack targeting PyMilvus, the official Python SDK for Zilliz's open-source Milvus vector database. According to reports from Aikido, Endor Labs, JFrog, OX Security, SafeDep, Socket, and StepSecurity, version 3.0.6 of the PyPI package has been found to ship with a buggy credential stealer through the project's own release

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.19 Supplier relationships

### 7. Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password Hashes
*The Hacker News* — [read more](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html)

The World Wide Web Consortium (W3C), the web standards organization, has reset every account password after an attacker broke into its network through its public HTML validator and copied its store of hashed account passwords, the organization said yesterday. The attacker got in late last week and moved through internal systems for 32 hours before being cut off. The attacker also read or

> 📋 **ISO 27001:** A.5.17 Authentication information

### 8. Financial services giant Voya discloses data breach affecting advisors
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/voya-financial-discloses-data-breach-exposing-financial-advisors-info/)

American financial services company Voya Financial disclosed a data breach after attackers breached its online portals and stole the personal information of thousands of financial advisors.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2026-142748** | Microsoft .NET Framework Code Injection Vulnerability | – | 100% | ⚠️ YES (KEV) · ransomware |
| **CVE-2026-123903** | Broadcom VMware vCenter Server Improper Authentication Vulnerability | – | 86% | ⚠️ YES (KEV) |
| **CVE-2026-142383** | Fortinet FortiWeb Path Traversal Vulnerability | – | 76% | ⚠️ YES (KEV) |
| **CVE-2025-29927** | Vercel Next.js Improper Authorization Vulnerability | – | 100% | ⚠️ YES (KEV) |
| **CVE-2022-0342** | Zyxel Multiple Firewalls Improper Authentication Vulnerability | – | 100% | ⚠️ YES (KEV) |

## 📖 Jargon decoder

- **RCE** — Remote Code Execution — the worst-case flaw: an attacker runs their own code on your system over the network.
- **zero-day** — A vulnerability attackers exploit before the vendor has released a patch — defenders start at zero days of warning.
- **KEV** — CISA's Known Exploited Vulnerabilities catalog — CVEs confirmed to be abused by attackers in the real world. If it's in KEV, patching it jumps to the top of the list.
- **EPSS** — Exploit Prediction Scoring System — a 0-100% probability that a CVE will be exploited in the next 30 days. Better prioritization signal than CVSS alone.
- **CVSS** — Common Vulnerability Scoring System — rates how bad a vulnerability *could* be (0-10). High CVSS does not mean anyone is actually exploiting it.

<sub>Sources unavailable this run: AI explanations (HTTPError)</sub>

---
*Generated by [CyberBrief](https://github.com/manjou/cyberbrief) — free, open source, no AI required.*