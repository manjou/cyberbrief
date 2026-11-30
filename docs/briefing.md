# 🛡️ CyberBrief — SOC — Monday, 30 November 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: active exploitation, incident response, and threat activity.*

## 🔥 Top stories

### 1. ⚡ Weekly Recap: 1Password Breach, iPhone Attacks, Drupal Exploits, and the Encryption Backdoor Battle
*The Hacker News* — [read more](https://thehackernews.com/2026/11/weekly-recap-1password-breach-iphone.html)

A job interview, a payment email, a software update. It's getting harder to tell which parts of a normal workday need a second look. Even a real login page can be part of a scam, and a trusted developer account can become a way into production systems. Some of this week's security holes have been around for years. Others survived previous fixes. Criminals are selling access to corporate

> 📋 **ISO 27001:** A.8.7 Protection against malware, A.8.8 Management of technical vulnerabilities

### 2. Critical Erlang/OTP TLS Flaw Could Let Attackers Impersonate Servers and Intercept Encrypted Traffic
*The Hacker News* — [read more](https://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html)

A critical security flaw has been disclosed in the Erlang/Open Telecom Platform (OTP) TLS client implementation that an attacker could exploit to impersonate a legitimate HTTPS/TLS server and intercept encrypted communication. The vulnerability, tracked as CVE-2026-124286, carries a CVSS score of 9.1 out of 10.0. "An Erlang/OTP TLS client configured with full server authentication completes a

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.17 Authentication information

### 3. Boston Scientific Data Breach Exposes 177,000 People
*SecurityWeek* — [read more](https://www.securityweek.com/boston-scientific-data-breach-exposes-177000-people/)

The data breach was discovered on May 12 and was the result of a voice phishing (vishing) attack.

> 📋 **ISO 27001:** A.6.3 Awareness, education and training, A.5.34 Privacy and protection of PII

### 4. Critical RubyGems Flaw Could Have Let Any Gem Publisher Run Code on the Registry
*The Hacker News* — [read more](https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html)

RubyGems.org, the central registry for the Ruby community's gems, has fixed a critical flaw that let any account with a push-capable API key feed an attacker-controlled regular expression into the metadata of a gem upload. In local testing, the registry's maintainers chained the flaw with a memory corruption bug in Ruby's regexp compiler and reached remote code execution, they said in an

### 5. Hackers Got Into the Air Force Cloud Computing System but Critical Parts Not Impacted
*SecurityWeek* — [read more](https://www.securityweek.com/hackers-got-into-the-air-force-cloud-computing-system-but-critical-parts-not-impacted/)

The incident is under investigation with the White House’s National Security Council and Homeland Security Council.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 6. Hackers exploit critical WordPress WP Rocket flaw to breach sites
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/)

Hackers are actively exploiting a critical flaw, tracked as CVE-2026-125812, in the WP Rocket caching plugin that allows executing arbitrary PHP code on WordPress sites.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 7. ThreatBook Kills Open-Source Version of CyberStrikeAI After Hackers Use It to Automate Attacks
*The Hacker News* — [read more](https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html)

China-based cybersecurity company ThreatBook, which acquired open-source artificial intelligence (AI) penetration testing platform CyberStrikeAI toward the end of September 2026, said it's immediately discontinuing the tool following its abuse by threat actors. "The platform and related projects have been permanently removed from open source communities such as GitHub," ThreatBook said in a

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 8. Backdoored PHP Obfuscator, (Sun, Nov 29th)
*SANS ISC* — [read more](https://isc.sans.edu/diary/rss/33556)

There are many reasons why someone would obfuscate backdoors. Few of them are "good". Many websites offer easy-to-use web-based tools to obfuscate PHP code. One of our readers, Patrick Scholing from DNSBunker.org, spotted an interesting one that does a bit more than simply obfuscate code: obfuscator&#x5b;.&#x5d;tools.&#xd;

> 📋 **ISO 27001:** A.8.7 Protection against malware

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2026-133968** | Project MONAI MONAI Label Path Traversal Vulnerability | – | 63% | ⚠️ YES (KEV) |
| **CVE-2024-10441** | Synology DiskStation Manager (DSM) Improper Encoding or Escaping of Output Vulnerability | – | 3% | ⚠️ YES (KEV) · ransomware |
| **CVE-2026-90817** | Vanderbilt University Research Electronic Data Capture (REDCap) Code Injection Vulnerability | – | 38% | ⚠️ YES (KEV) |
| **CVE-2026-133469** | Vates Xen Orchestra Improper Validation of Specified Type of Input Vulnerability | – | 33% | ⚠️ YES (KEV) |
| **CVE-2026-129448** | Apache Roller Deserialization of Untrusted Data Vulnerability | – | 24% | ⚠️ YES (KEV) |

## 📖 Jargon decoder

- **CVSS** — Common Vulnerability Scoring System — rates how bad a vulnerability *could* be (0-10). High CVSS does not mean anyone is actually exploiting it.
- **CVE** — Common Vulnerabilities and Exposures — the global ID system for security flaws, e.g. CVE-2026-12345.
- **RCE** — Remote Code Execution — the worst-case flaw: an attacker runs their own code on your system over the network.
- **KEV** — CISA's Known Exploited Vulnerabilities catalog — CVEs confirmed to be abused by attackers in the real world. If it's in KEV, patching it jumps to the top of the list.
- **EPSS** — Exploit Prediction Scoring System — a 0-100% probability that a CVE will be exploited in the next 30 days. Better prioritization signal than CVSS alone.

<sub>Sources unavailable this run: AI explanations (HTTPError)</sub>

---
*Generated by [CyberBrief](https://github.com/manjou/cyberbrief) — free, open source, no AI required.*