# 🛡️ CyberBrief — SOC — Monday, 28 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: active exploitation, incident response, and threat activity.*

## 🔥 Top stories

### 1. Critical Apache ActiveMQ Flaw Allows Unauthenticated RCE on Brokers with WebSockets Enabled
*The Hacker News* — [read more](https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html)

A critical flaw in the Apache ActiveMQ Classic message broker can allow an attacker to run code without logging in on any installation that keeps a WebSocket connector enabled and reachable. The fixed releases, 5.19.13 and 6.4.1, were already out when Apache disclosed the flaw over the weekend, alongside 11 advisories for Apache Airflow provider packages. The vulnerability, tracked as

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 2. PaperCut NG/MF Zero-Days Exploited in AI-Assisted Attacks
*SecurityWeek* — [read more](https://www.securityweek.com/papercut-ng-mf-zero-days-exploited-in-ai-assisted-attacks/)

PaperCut recommends disconnecting servers from the internet until patches are released on December 28.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 3. Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved
*The Hacker News* — [read more](https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html)

An unidentified intruder accessed a limited number of Vibe sandboxes in early November, the French company Mistral AI told affected customers in an email last week. The sandboxes are temporary cloud workspaces where its Vibe assistant runs coding and office tasks. Depending on the task, an affected sandbox may have held a customer's source code from GitHub repositories, files uploaded to Vibe,

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 4. Mistral AI Discloses Security Breach Affecting Vibe Users
*SecurityWeek* — [read more](https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/)

An intruder accessed some Vibe sandboxes in early November, potentially exposing customer source code, files and session histories.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 5. Backdoor in Debian Linux
*Schneier on Security* — [read more](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html)

Google just discovered a backdoor in Debian Linux: During an audit of Debian packages, we discovered a backdoor in anacron affecting versions 2.3-46 through 2.3-53. This backdoor allows an attacker to run a 4KB payload matching a specific sha256 hash as root. The specific payload is unknown, but presumably is a stager that runs additional code.

> 📋 **ISO 27001:** A.8.7 Protection against malware

### 6. Canadian Telecom Giant Rogers Discloses Second Data Breach of 2026
*SecurityWeek* — [read more](https://www.securityweek.com/canadian-telecom-giant-rogers-discloses-second-data-breach-of-2026/)

Hackers gained access to an internal Rogers system that stores data on some internet and TV customers in three Canadian provinces.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

### 7. [UPDATE] [mittel] Linux Kernel: Mehrere Schwachstellen
*CERT-Bund (DE)* — [read more](https://wid.cert-bund.de/portal/wid/securityadvisory?name=WID-SEC-2026-3588)

Ein Angreifer kann mehrere Schwachstellen im Linux Kernel ausnutzen, um Informationen offenzulegen, Ressourcen- oder Speicherverwaltungsfehler zu verursachen, Denial-of-Service-Zustände auszulösen oder andere, nicht näher spezifizierte Angriffe durchzuführen.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 8. Vodafone data breach exposes banking details of some UK customers
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/vodafone-data-breach-exposes-banking-details-of-some-uk-customers/)

Vodafone has confirmed a data breach affecting fewer than 25,000 UK customers, potentially exposing personal information, bank account details, and partial payment card information.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2022-0342** | Zyxel Multiple Firewalls Improper Authentication Vulnerability | – | 100% | ⚠️ YES (KEV) |
| **CVE-2025-29927** | Vercel Next.js Improper Authorization Vulnerability | – | 99% | ⚠️ YES (KEV) |
| **CVE-2025-4123** | Grafana Cross-Site Scripting and Open Redirect Vulnerability | – | 99% | ⚠️ YES (KEV) |
| **CVE-2026-123903** | Broadcom VMware vCenter Server Improper Authentication Vulnerability | – | 83% | ⚠️ YES (KEV) |
| **CVE-2026-125615** | Six Apart Movable Type OS Command Injection Vulnerability | – | 82% | ⚠️ YES (KEV) |

## 📖 Jargon decoder

- **RCE** — Remote Code Execution — the worst-case flaw: an attacker runs their own code on your system over the network.
- **zero-day** — A vulnerability attackers exploit before the vendor has released a patch — defenders start at zero days of warning.
- **KEV** — CISA's Known Exploited Vulnerabilities catalog — CVEs confirmed to be abused by attackers in the real world. If it's in KEV, patching it jumps to the top of the list.
- **EPSS** — Exploit Prediction Scoring System — a 0-100% probability that a CVE will be exploited in the next 30 days. Better prioritization signal than CVSS alone.
- **CVSS** — Common Vulnerability Scoring System — rates how bad a vulnerability *could* be (0-10). High CVSS does not mean anyone is actually exploiting it.

<sub>Sources unavailable this run: AI explanations (HTTPError)</sub>

---
*Generated by [CyberBrief](https://github.com/manjou/cyberbrief) — free, open source, no AI required.*