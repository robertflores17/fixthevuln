# AppSec Review — 2026-12-10

**Reviewer:** Robert Flores, CISSP  
**Run Date:** 2026-12-10  
**CVEs Reviewed:** 6  
**All Approved:** Yes (CISA KEV = confirmed actively exploited)

---

## Severity Breakdown

| Priority  | Count | CVEs |
|-----------|-------|------|
| Critical  | 2     | CVE-2026-142748, CVE-2026-145717 |
| High      | 2     | CVE-2026-52910, CVE-2026-131530 |
| Medium    | 2     | CVE-2026-23871, CVE-2026-144435 |
| Low       | 0     | — |

---

## CVE Summary

| CVE ID | Vendor | Priority | Vulnerability Class |
|--------|--------|----------|---------------------|
| CVE-2026-23871 | Meta Platforms (WhatsApp) | medium | SSRF / IP Disclosure (CWE-918) |
| CVE-2026-52910 | Linux (Kernel) | high | Use-After-Free / LPE (CWE-416, CWE-362) |
| CVE-2026-142748 | Microsoft (.NET Framework) | critical | Code Injection / Unauthenticated RCE (CWE-94) |
| CVE-2026-145717 | F5 (BIG-IP APM) | critical | Eval Injection / Unauthenticated RCE (CWE-95) |
| CVE-2026-144435 | F5 (AI Guardrails) | medium | SSRF / Internal Network Access (CWE-918) |
| CVE-2026-131530 | Cisco (Secure Email Gateway) | high | Eval Injection / Unauthenticated RCE (CWE-95) |

---

## Trend Analysis

This batch is dominated by **eval injection and code injection in internet-facing infrastructure**, with two critical unauthenticated RCEs affecting Microsoft .NET Framework and F5 BIG-IP APM — both perimeter-exposed components in enterprise networks. The Linux Kernel BPF use-after-free continues a pattern of kernel-level local privilege escalation entries that often trail threat actor toolchains used post-initial-access, suggesting active campaigns where kernel exploits are chained after initial footholds. Notably, both F5 and Cisco entries in this batch affect security infrastructure itself (email gateways, network access controllers, AI guardrails), which represents an adversarial trend of targeting the defensive stack rather than workloads directly — a tactic that maximizes dwell time and complicates forensic triage.

---

## Blog Post Candidates

1. **"When Your Security Stack Becomes the Attack Surface"** — The F5 BIG-IP APM and Cisco Secure Email Gateway entries both represent unauthenticated RCE on devices that sit in-line with enterprise traffic. A deep-dive on how threat actors increasingly target network security appliances to bypass detection.

2. **"BPF and the Kernel Attack Surface: Why Linux UAF Bugs Keep Showing Up in KEV"** — CVE-2026-52910 continues a trend of BPF subsystem vulnerabilities being weaponized for privilege escalation. Covers the BPF reuseport race condition and what defenders should watch for in container/cloud Linux environments.

3. **"Understanding Eval Injection Beyond the OWASP Top 10"** — Both CVE-2026-145717 and CVE-2026-131530 are CWE-95 (eval injection) on enterprise appliances. A practitioner piece explaining why eval injection in vendor appliances is harder to patch than in web apps, and what detection looks like.

---

## Newsletter Snippet

**This week's CISA KEV additions include two critical unauthenticated remote code execution vulnerabilities** that security teams should prioritize immediately: Microsoft .NET Framework (CVE-2026-142748, CVSS 9.8) exposes ASP.NET dynamic compilation to unauthenticated HTTP-based code injection, and F5 BIG-IP APM (CVE-2026-145717, CVSS 9.8) allows attackers to execute arbitrary code in the Traffic Management Microkernel via eval injection when VDI profiles are configured. Both have confirmed active exploitation — patch or mitigate before the BOD 26-04 deadline of December 12.

Also worth noting: Cisco Secure Email Gateway (CVE-2026-131530) enables unauthenticated root-level OS execution via crafted SMTP headers — a high-severity entry whose CVSS score (6.5) understates the real-world impact on perimeter email infrastructure. The Linux Kernel BPF use-after-free (CVE-2026-52910) and two SSRF findings round out the batch. As always, all six are confirmed exploited in the wild — treat KEV addition as your patch trigger.
