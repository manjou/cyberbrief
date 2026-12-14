# 🛡️ CyberBrief — SOC — Monday, 14 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: active exploitation, incident response, and threat activity.*

## 🔥 Top stories

### 1. Critical Vite Vulnerability Exploited Before CVE Publication
*SecurityWeek* — [read more](https://www.securityweek.com/critical-vite-vulnerability-exploited-before-cve-publication/)

Tracked as CVE-2026-140097, the flaw allows unauthenticated attackers to achieve remote code execution.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 2. Police Seize Over 300 Servers and Domains, €3 Million in Akira Ransomware Takedown
*The Hacker News* — [read more](https://thehackernews.com/2026/12/police-seize-over-300-servers-and.html)

An international law enforcement operation dubbed Dystopia has announced the takedown of infrastructure operated by Akira, a notorious ransomware group responsible for hundreds of victims globally and hundreds of millions of dollars in extorted funds. The effort, carried out on December 9, 2026, also led to the arrest of a 25-year-old Ukrainian citizen in Romania in connection with operating a

> 📋 **ISO 27001:** A.8.13 Information backup, A.8.8 Management of technical vulnerabilities

### 3. Akira ransomware disrupted in global takedown of 300 servers, domains
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/akira-ransomware-disrupted-in-global-takedown-of-300-servers-domains/)

An international law enforcement operation targeting the Akira ransomware gang has led to the arrest of a suspected member in Romania, the seizure or disruption of more than 300 servers and domains, and the seizure of more than €3 million in cryptocurrency and fiat currency.

> 📋 **ISO 27001:** A.8.13 Information backup, A.8.8 Management of technical vulnerabilities

### 4. Attackers Exploit Critical Vite Bug to Plant Backdoor Targeting Claude Code and Codex
*The Hacker News* — [read more](https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html)

Threat actors are exploiting a recently patched security flaw impacting Vite to deliver a new implant designed to steal credentials and tokens associated with artificial intelligence (AI) coding tools like Anthropic Claude Code, OpenAI Codex, Google Antigravity, and Gemini CLI. The activity has been found to weaponize CVE-2026-140097 (CVSS score: 9.1), a critical improper escaping vulnerability

> 📋 **ISO 27001:** A.8.7 Protection against malware, A.8.8 Management of technical vulnerabilities

### 5. Researchers Identify Kryptos Logic as Supplier of Zero-Days Used in Predator Spyware Attacks
*The Hacker News* — [read more](https://thehackernews.com/2026/12/researchers-identify-kryptos-logic-as.html)

Kryptos Logic, a U.S. security company, supplied the zero-day exploits that Intellexa's Predator spyware used to break into phones from at least 2021 to 2024, Amnesty International's Security Lab and the investigative newsroom Lighthouse Reports reported today. The company confirms it worked with Intellexa and says it stopped after learning of U.S. Treasury sanctions on Intellexa, the first of

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 6. ⚡ Recap: Microsoft IIS 0-Day, iPhone Spyware, Crypto Wallet Implants, Fake AI Tools and More
*The Hacker News* — [read more](https://thehackernews.com/2026/12/recap-microsoft-iis-0-day-iphone.html)

A lot of security advice boils down to checking who sent you something. This week, that wouldn't have helped much. Attackers used a plugin’s own notice board to spread malicious code. A cloud service asked an AI assistant to send over private data from a user’s computer. Some hardware wallets had been tampered with before buyers even opened the box. And attackers used a company’s own bots to

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 7. Mitel Issues Revised MiCollab Hardening Script for Actively Exploited Flaws Ahead of Patches
*The Hacker News* — [read more](https://thehackernews.com/2026/12/mitel-issues-revised-micollab-hardening.html)

Mitel has released an updated version of a hardening script to assist customers with reducing their exposure following the disclosure of security flaws in MiCollab and MiVoice Business Solution Virtual Instance (MiVB SVI) that it said are being actively exploited. "Partners and customers with MiCollab and MiVB SVI systems, particularly for systems accessible from untrusted networks, should

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 8. US Government Servers Hacked via NemesIIS Flaw in AI-Driven Attacks
*SecurityWeek* — [read more](https://www.securityweek.com/us-government-servers-hacked-via-nemesiis-flaw-in-ai-driven-attacks/)

A Chinese-speaking actor likely leveraged Artex to plant webshells as ransomware groups started exploiting NemesIIS.

> 📋 **ISO 27001:** A.8.13 Information backup, A.8.8 Management of technical vulnerabilities

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2026-142748** | Microsoft .NET Framework Code Injection Vulnerability | – | 100% | ⚠️ YES (KEV) · ransomware |
| **CVE-2026-105519** | Microsoft Windows Improper Resolution of Path Equivalence Vulnerability | – | 55% | ⚠️ YES (KEV) |
| **CVE-2026-61500** | Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability | – | 53% | ⚠️ YES (KEV) |
| **CVE-2026-80325** | Ping Identity PingIDM Incorrect Permission Assignment for Critical Resource Vulnerability | – | 32% | ⚠️ YES (KEV) |
| **CVE-2026-145693** | Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability | – | 24% | ⚠️ YES (KEV) |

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