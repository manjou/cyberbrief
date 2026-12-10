# 🛡️ CyberBrief — SOC — Thursday, 10 December 2026

*Your daily security briefing, ranked by real-world urgency (KEV → EPSS → CVSS), explained for humans.*

*Today's focus: active exploitation, incident response, and threat activity.*

## 🔥 Top stories

### 1. Critical ASP.NET NemesIIS Flaw Draws Exploitation Attempts Just Hours After Disclosure
*The Hacker News* — [read more](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html)

A newly patched critical security flaw impacting classic ASP.NET is already witnessing active exploitation efforts in the wild, less than 24 hours of public disclosure. The vulnerability in question is CVE-2026-142748 (CVSS score: 9.8), a case of unauthenticated remote code execution affecting Microsoft Internet Information Services (IIS) servers that have ASP.NET enabled. .NET 5+ and .NET Core

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 2. Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation
*The Hacker News* — [read more](https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html)

A critical vulnerability impacting Fortinet FortiManager and FortiAnalyzer has come under active exploitation in the wild, the company has disclosed. Tracked as CVE-2026-147577 (CVSS score: 9.6), the flaw refers to a case of authentication bypass in the administrative interface. "An improper authentication [CWE-287] vulnerability in FortiManager and FortiAnalyzer may allow an unauthenticated

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.17 Authentication information

### 3. Microsoft releases emergency patch for new IIS zero-day exploited in attacks
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/microsoft-releases-emergency-patch-for-new-iis-zero-day-exploited-in-attacks/)

Microsoft has released emergency out-of-band security updates to patch a new critical Internet Information Services (IIS) vulnerability that attackers exploited in zero-day attacks.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 4. F5 Warns of Two Actively Exploited Flaws, Including Critical BIG-IP RCE Vulnerability
*The Hacker News* — [read more](https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html)

Two security vulnerabilities impacting F5 BIG-IP Access Policy Manager (APM), AI Guardrails, and AI Red Team have come under active exploitation, F5 said Wednesday. The first of the two flaws is CVE-2026-144435 (CVSS v3 score: 6.5/CVSS v4 score: 8.5), which affects the Web Interface of F5 AI Guardrails and F5 AI Red Team. "When the CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL configuration is set

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.5.23 Cloud services security

### 5. Cisco warns of new Secure Email Gateway zero-day exploited in attacks
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/cisco-warns-of-new-secure-email-gateway-zero-day-exploited-in-attacks/)

Cisco warned customers to patch an actively exploited AsyncOS zero-day flaw that lets attackers gain root-level command execution on Secure Email Gateways.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.8.20 Networks security

### 6. Hackers Exploit Cisco Secure Email Gateway Flaw That Can Grant Full Root Access
*The Hacker News* — [read more](https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html)

Cisco has released security updates for a Critical-severity security flaw impacting Secure Email Gateway that has come under active exploitation in the wild. The vulnerability, tracked as CVE-2026-131530 (CVSS score: 6.5), is a case of code injection impacting the Anti-Spam engine of Cisco AsyncOS Software for Cisco Secure Email Gateway that could allow an unauthenticated, remote attacker to

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities, A.8.20 Networks security

### 7. Windows IIS2Bleed flaw lets hackers steal ASP.NET keys, gain RCE
*BleepingComputer* — [read more](https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/)

A new vulnerability dubbed IIS2Bleed (CVE-2026-145705) in Microsoft Windows allows unauthenticated remote attackers to read server memory and steal sensitive data, potentially leading to remote code execution (RCE) under certain IIS/ASP.NET configurations.

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

### 8. NemesIIS - patch your Microsoft IIS servers immediately, (Wed, Dec 9th)
*SANS ISC* — [read more](https://isc.sans.edu/diary/rss/33592)

EDIT: since the full RCE exploit is out, and this can be easily made wormable, we are raising Infocon to YELLOW.&#xd;

> 📋 **ISO 27001:** A.8.8 Management of technical vulnerabilities

## 🚨 CVEs that matter today

| CVE | Why it ranks | CVSS | EPSS | Exploited? |
|-----|--------------|------|------|------------|
| **CVE-2026-142748** | Microsoft .NET Framework Code Injection Vulnerability | – | 99% | ⚠️ YES (KEV) · ransomware |
| **CVE-2026-61500** | Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability | – | 55% | ⚠️ YES (KEV) |
| **CVE-2026-136716** | Drupal Core Improper Check for Unusual or Exceptional Conditions Vulnerability | – | 55% | ⚠️ YES (KEV) |
| **CVE-2026-145717** | F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') Vulnerability | 9.8 | 4% | ⚠️ YES (KEV) |
| **CVE-2026-147577** | Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability | 9.8 | 1% | ⚠️ YES (KEV) |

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