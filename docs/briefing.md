# 🛡️ CyberBrief — SOC — Monday, 21 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: active exploitation, incident response, and threat activity.*

## 🕔 5pm recap

*Didn't get through this morning? Here's the quick version — full detail is still below.*

- **Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests** — Pull requests that nobody merged ran attacker code in the builds of Gemini CLI, Genesis, tRPC, and other open-source projects late last week, researchers found, and a near-identical wave followed yesterday. [read more](https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html)
- **Nearly 5,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer** — Thousands of fake skills for AI coding agents have flooded skills.sh, a skill directory credited to Vercel, software supply chain security company JFrog said today. [read more](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)
- **Guitar Center Data Breach Hits Nearly 4.4 Million People** — Guitar Center told Oregon regulators that nearly 4.4 million people were affected by an incident that exposed payment card data. [read more](https://www.securityweek.com/guitar-center-data-breach-hits-nearly-4-4-million-people/)
- **Konami Data Breach May Affect 2.2 Million Records** — Hackers compromised the Konami Style online service and potentially leaked account data, including personal information. [read more](https://www.securityweek.com/konami-data-breach-may-affect-2-2-million-records/)
- **Critical Keycloak flaw reportedly exploited to hijack accounts** — A critical Keycloak authentication bypass vulnerability is reportedly being exploited in attacks, allowing threat actors to take over user accounts, including administrators' accounts, without knowing their passwords or completing multi-factor authentication (MFA). [read more](https://www.bleepingcomputer.com/news/security/critical-keycloak-flaw-reportedly-exploited-to-hijack-accounts/)
- **Nestlé data breach exposed information of 1 million accounts** — Breach notification service Have I Been Pwned (HIBP) says attackers who breached the systems of Swiss food and beverage giant Nestlé stole the email addresses and other personal information of more than 1 million accounts. [read more](https://www.bleepingcomputer.com/news/security/nestl-data-breach-exposed-information-of-1-million-accounts/)
- **European railway operator Eurostar discloses data breach** — Eurostar, the operator of the largest high-speed rail network in Western Europe, disclosed a data breach after hackers stole the information of an undisclosed number of customers. [read more](https://www.bleepingcomputer.com/news/security/european-railway-operator-eurostar-discloses-data-breach/)
- **British Tax Agency Data Breach Impacts 8.5 Million** — HM Revenue and Customs was hacked in 2023 via an Oracle WebLogic vulnerability it was aware of but did not patch. [read more](https://www.securityweek.com/british-tax-agency-data-breach-impacts-8-5-million/)
- 5 CVEs flagged today (5 in active-exploitation KEV) — top: CVE-2026-142748 (– CVSS, 100% EPSS)

## 🔥 Top stories

### 1. Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests
*The Hacker News* — [read more](https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html)

Pull requests that nobody merged ran attacker code in the builds of Gemini CLI, Genesis, tRPC, and other open-source projects late last week, researchers found, and a near-identical wave followed yesterday. The clearest exposure is the API key that the Gemini CLI's test jobs use, which one script captured in an encrypted file that anyone could download. No stolen secret has been confirmed from

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 2. Nearly 5,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer
*The Hacker News* — [read more](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)

Thousands of fake skills for AI coding agents have flooded skills.sh, a skill directory credited to Vercel, software supply chain security company JFrog said today. The campaign is built to install an information stealer on Windows machines, and it pushed the site's rankings up based on install counts that the researchers say look artificial. A coding agent that installs one of the skills is

> 📋 **ISO 27001:** A.8.7 Protection against malware, A.8.8 Management of technical vulnerabilities

### 3. Guitar Center Data Breach Hits Nearly 4.4 Million People
*SecurityWeek* — [read more](https://www.securityweek.com/guitar-center-data-breach-hits-nearly-4-4-million-people/)

Guitar Center told Oregon regulators that nearly 4.4 million people were affected by an incident that exposed payment card data.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII, A.5.24 Incident management planning

### 4. Konami Data Breach May Affect 2.2 Million Records
*SecurityWeek* — [read more](https://www.securityweek.com/konami-data-breach-may-affect-2-2-million-records/)

Hackers compromised the Konami Style online service and potentially leaked account data, including personal information.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

### 5. Critical Keycloak flaw reportedly exploited to hijack accounts
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/critical-keycloak-flaw-reportedly-exploited-to-hijack-accounts/)

A critical Keycloak authentication bypass vulnerability is reportedly being exploited in attacks, allowing threat actors to take over user accounts, including administrators' accounts, without knowing their passwords or completing multi-factor authentication (MFA).

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.17 Authentication information

### 6. Nestlé data breach exposed information of 1 million accounts
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/nestl-data-breach-exposed-information-of-1-million-accounts/)

Breach notification service Have I Been Pwned (HIBP) says attackers who breached the systems of Swiss food and beverage giant Nestlé stole the email addresses and other personal information of more than 1 million accounts.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

### 7. European railway operator Eurostar discloses data breach
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/european-railway-operator-eurostar-discloses-data-breach/)

Eurostar, the operator of the largest high-speed rail network in Western Europe, disclosed a data breach after hackers stole the information of an undisclosed number of customers.

> 📋 **ISO 27001:** A.5.34 Privacy and protection of PII

### 8. British Tax Agency Data Breach Impacts 8.5 Million
*SecurityWeek* — [read more](https://www.securityweek.com/british-tax-agency-data-breach-impacts-8-5-million/)

HM Revenue and Customs was hacked in 2023 via an Oracle WebLogic vulnerability it was aware of but did not patch.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.34 Privacy and protection of PII

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2026-142748** | Microsoft .NET Framework Code Injection Vulnerability | – | 100% | ⚠️ YES (KEV) · ransomware |
| **CVE-2025-29927** | Vercel Next.js Improper Authorization Vulnerability | – | 100% | ⚠️ YES (KEV) |
| **CVE-2022-0342** | Zyxel Multiple Firewalls Improper Authentication Vulnerability | – | 100% | ⚠️ YES (KEV) |
| **CVE-2026-105519** | Microsoft Windows Improper Resolution of Path Equivalence Vulnerability | – | 99% | ⚠️ YES (KEV) |
| **CVE-2025-4123** | Grafana Cross-Site Scripting and Open Redirect Vulnerability | – | 99% | ⚠️ YES (KEV) |

## 📖 Jargon decoder

- **RCE** — Remote Code Execution — the worst-case flaw: an attacker runs their own code on your system over the network.
- **KEV** — CISA's Known Exploited Vulnerabilities catalog — CVEs confirmed to be abused by attackers in the real world. If it's in KEV, patching it jumps to the top of the list.
- **EPSS** — Exploit Prediction Scoring System — a 0-100% probability that a CVE will be exploited in the next 30 days. Better prioritization signal than CVSS alone.
- **CVSS** — Common Vulnerability Scoring System — rates how bad a vulnerability *could* be (0-10). High CVSS does not mean anyone is actually exploiting it.

<sub>Sources unavailable this run: AI explanations (HTTPError)</sub>

---
*Generated by [CyberBrief](https://github.com/manjou/cyberbrief) — free, open source, no AI required.*