# 🛡️ CyberBrief — GRC — Tuesday, 29 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: breaches, regulation, and compliance impact.*

## 🕔 5pm recap

*Didn't get through this morning? Here's the quick version — full detail is still below.*

- **Hackers Exploit CVSS 10.0 ByteDance UI-TARS Flaw Still Unpatched in 3 npm Packages** — A maximum-severity security flaw impacting ByteDance UI-TARS, an open-source artificial intelligence (AI) agent, has come under active exploitation in the wild. [read more](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html)
- **Halo Confirms Hackers Are Exploiting Halo2Shell on Unpatched Self-Hosted HaloPSA Servers** — Halo has disclosed that it's seeing limited exploitation associated with a newly disclosed critical security flaw in the HaloPSA Professional Services Automation (PSA) platform. [read more](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html)
- **Laravel Livewire Patches Critical Flaw That Could Let Unauthenticated Attackers Execute PHP Code** — Livewire, a full-stack framework for Laravel, has released patches for a critical security flaw that, if successfully exploited, could result in remote code execution. [read more](https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html)
- **Critical Apache ActiveMQ Flaw Allows Unauthenticated RCE on Brokers with WebSockets Enabled** — A critical flaw in the Apache ActiveMQ Classic message broker can allow an attacker to run code without logging in on any installation that keeps a WebSocket connector enabled and reachable. [read more](https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html)
- **⚡ Recap: iPhone 0-Day, Halo2Shell, Uncensored AI Models, W3C Breach, Coinbase Exploit, and More** — Cover up the first half of a few stories this week and try to guess how the attackers got in. [read more](https://thehackernews.com/2026/12/recap-iphone-0-day-halo2shell.html)
- **PaperCut Rolls Out Patches for Exploited Zero-Days** — PaperCut has fixed 7 flaws, warning that attackers have been chaining up to 4 to achieve remote code execution. [read more](https://www.securityweek.com/papercut-rolls-out-patches-for-exploited-zero-days/)
- **Citrix discloses breach, urges customers to rotate credentials** — Citrix warned customers that attackers who breached its Endpoint Management cloud service on Christmas Eve stole sensitive data, including credentials and API keys. [read more](https://www.bleepingcomputer.com/news/security/citrix-urges-customers-to-rotate-api-keys-access-tokens-after-cloud-breach/)
- **HaloPSA urges self-hosted users to go offline amid zero-day attacks** — Hackers are exploiting a critical vulnerability in unpatched, self-hosted HaloPSA platforms used by IT service providers, after the exploit code became publicly available. [read more](https://www.bleepingcomputer.com/news/security/halopsa-urges-self-hosted-users-to-go-offline-amid-zero-day-attacks/)
- 5 CVEs flagged today (5 in active-exploitation KEV) — top: CVE-2022-0342 (– CVSS, 100% EPSS)

## 🔥 Top stories

### 1. Hackers Exploit CVSS 10.0 ByteDance UI-TARS Flaw Still Unpatched in 3 npm Packages
*The Hacker News* — [read more](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html)

A maximum-severity security flaw impacting ByteDance UI-TARS, an open-source artificial intelligence (AI) agent, has come under active exploitation in the wild. The vulnerability, tracked as CVE-2026-81735 (CVSS score: 10.0), is a case of missing authentication for a critical function that could allow arbitrary command execution as the user running the server. According to Pluto Security,

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.19 Supplier relationships

### 2. Halo Confirms Hackers Are Exploiting Halo2Shell on Unpatched Self-Hosted HaloPSA Servers
*The Hacker News* — [read more](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html)

Halo has disclosed that it's seeing limited exploitation associated with a newly disclosed critical security flaw in the HaloPSA Professional Services Automation (PSA) platform. "Exploitation of the zero-day vulnerability published yesterday has now been observed in some unpatched self-hosted instances," the company said in an update. "Hosted instances are all patched and show no evidence of

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 3. Laravel Livewire Patches Critical Flaw That Could Let Unauthenticated Attackers Execute PHP Code
*The Hacker News* — [read more](https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html)

Livewire, a full-stack framework for Laravel, has released patches for a critical security flaw that, if successfully exploited, could result in remote code execution. The vulnerability, which does not have a CVE identifier, is tracked by the GitHub Security Advisories (GHSA) identifier GHSA-cj62-77f8-5j8p. It has been described as a shortcoming arising from the use of unvalidated external

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 4. Critical Apache ActiveMQ Flaw Allows Unauthenticated RCE on Brokers with WebSockets Enabled
*The Hacker News* — [read more](https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html)

A critical flaw in the Apache ActiveMQ Classic message broker can allow an attacker to run code without logging in on any installation that keeps a WebSocket connector enabled and reachable. The fixed releases, 5.19.13 and 6.4.1, were already out when Apache disclosed the flaw over the weekend, alongside 11 advisories for Apache Airflow provider packages. The vulnerability, tracked as

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 5. ⚡ Recap: iPhone 0-Day, Halo2Shell, Uncensored AI Models, W3C Breach, Coinbase Exploit, and More
*The Hacker News* — [read more](https://thehackernews.com/2026/12/recap-iphone-0-day-halo2shell.html)

Cover up the first half of a few stories this week and try to guess how the attackers got in. Someone's been digging through the board's emails for bank details. Would you have guessed a bug in the tool that checks the code on web pages? Or that a break-in that reached customers' databases started with a tool developers use to keep an eye on software builds? It works the other way around, too.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 6. PaperCut Rolls Out Patches for Exploited Zero-Days
*SecurityWeek* — [read more](https://www.securityweek.com/papercut-rolls-out-patches-for-exploited-zero-days/)

PaperCut has fixed 7 flaws, warning that attackers have been chaining up to 4 to achieve remote code execution.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 7. Citrix discloses breach, urges customers to rotate credentials
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/citrix-urges-customers-to-rotate-api-keys-access-tokens-after-cloud-breach/)

Citrix warned customers that attackers who breached its Endpoint Management cloud service on Christmas Eve stole sensitive data, including credentials and API keys.

> 📋 **ISO 27001:** A.5.23 Cloud services security, A.5.17 Authentication information

### 8. HaloPSA urges self-hosted users to go offline amid zero-day attacks
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/halopsa-urges-self-hosted-users-to-go-offline-amid-zero-day-attacks/)

Hackers are exploiting a critical vulnerability in unpatched, self-hosted HaloPSA platforms used by IT service providers, after the exploit code became publicly available.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2022-0342** | Zyxel Multiple Firewalls Improper Authentication Vulnerability | – | 100% | ⚠️ YES (KEV) |
| **CVE-2025-29927** | Vercel Next.js Improper Authorization Vulnerability | – | 99% | ⚠️ YES (KEV) |
| **CVE-2025-4123** | Grafana Cross-Site Scripting and Open Redirect Vulnerability | – | 99% | ⚠️ YES (KEV) |
| **CVE-2026-123903** | Broadcom VMware vCenter Server Improper Authentication Vulnerability | – | 83% | ⚠️ YES (KEV) |
| **CVE-2026-125615** | Six Apart Movable Type OS Command Injection Vulnerability | – | 82% | ⚠️ YES (KEV) |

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