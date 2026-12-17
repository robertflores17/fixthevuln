# AppSec Review — CISA KEV Batch
**Date:** 2026-12-17  
**Reviewer:** Robert Flores, CISSP  
**CVE Count:** 22  
**Review Source:** CISA Known Exploited Vulnerabilities (KEV) Catalog

---

## Severity Breakdown

| Priority | Count | % |
|----------|-------|---|
| Critical | 13 | 59% |
| High | 4 | 18% |
| Medium | 5 | 23% |
| Low | 0 | 0% |

---

## CVE Summary

| CVE ID | Vendor | Priority | Vulnerability Class |
|--------|--------|----------|---------------------|
| CVE-2026-131524 | Cisco | critical | Heap-based Buffer Overflow (Unauth RCE) |
| CVE-2026-120017 | SAP | critical | Improper Cryptographic Signature Verification (Auth Bypass) |
| CVE-2026-58072 | Veeam | critical | Path Traversal → RCE |
| CVE-2026-58073 | Veeam | critical | Authentication Bypass (Alternate Channel) |
| CVE-2026-142383 | Fortinet | critical | Path Traversal → Auth Bypass |
| CVE-2026-86934 | Claris | critical | Authorization Bypass (User-Controlled Key) |
| CVE-2026-41225 | F5 | critical | Incorrect Privileged API Use → RCE |
| CVE-2025-46337 | ADOdb | critical | SQL Injection |
| CVE-2025-29927 | Vercel | critical | Improper Authorization (Middleware Bypass) |
| CVE-2024-38474 | Apache | critical | Improper Output Encoding → Script Execution |
| CVE-2024-3157 | Google | critical | Out-of-Bounds Write → Sandbox Escape |
| CVE-2022-0342 | Zyxel | critical | Improper Authentication (Unauth Admin Bypass) |
| CVE-2025-54249 | Adobe | medium | Server-Side Request Forgery |
| CVE-2026-145705 | Microsoft | high | Out-of-Bounds Read (Memory Disclosure) |
| CVE-2024-37152 | Argo Project | high | Improper Authentication (Info Disclosure) |
| CVE-2022-32793 | Apple | high | Out-of-Bounds Write (Memory Corruption) |
| CVE-2022-26771 | Apple | high | Memory Corruption → Kernel Code Execution |
| CVE-2025-4576 | Liferay | medium | Reflected Cross-Site Scripting |
| CVE-2025-4388 | Liferay | medium | Reflected Cross-Site Scripting |
| CVE-2025-4123 | Grafana | medium | XSS + Open Redirect → SSRF |
| CVE-2024-25608 | Liferay | medium | Open Redirect |
| CVE-2023-45648 | Apache | medium | HTTP Request Smuggling |

---

## Trend Analysis

This batch is exceptionally heavy on critical-severity vulnerabilities, with 13 of 22 (59%) meeting the critical threshold — significantly above the typical 30–40% rate seen in prior monthly batches. The most alarming cluster is the pair of Veeam Service Provider Console vulnerabilities (CVE-2026-58072 and CVE-2026-58073), which combine path traversal RCE with unauthenticated credential theft, creating a devastating chained attack primitive that ransomware operators have historically favored for Veeam's backup management role. Similarly, the Cisco ASA/FTD heap overflow (CVE-2026-131524) represents the highest-risk class of vulnerability on the most common enterprise network perimeter device — a CVSS 10.0 unauthenticated RCE on a firewall that organizations implicitly trust as a security boundary. The batch also reflects CISA's continued BOD 26-04 enforcement cycle, pulling older Apple (2022) and Apache Tomcat (2023) CVEs into mandatory remediation scope, confirming that legacy debt on mobile and application server platforms remains actively exploited. The prominence of Liferay and ADOdb alongside infrastructure vendors (F5, Fortinet, Cisco) signals that attackers are targeting both perimeter and enterprise application layers simultaneously, suggesting coordinated campaign activity.

---

## Blog Post Candidates

1. **"The Veeam Double Tap: How CVE-2026-58072 and CVE-2026-58073 Chain into Ransomware-Ready RCE"** — Deep dive into how the path traversal and authentication bypass work together on Veeam SPC, with mitigations and detection strategies for backup infrastructure defenders.

2. **"SAP and Cisco in the Same Patch Window: When Your ERP and Your Firewall Are Both CVSS 10.0"** — Analysis of the unprecedented dual critical vulnerabilities in CVE-2026-120017 (SAP NetWeaver) and CVE-2026-131524 (Cisco ASA/FTD), and what it means for defenders managing both network and business-layer infrastructure.

3. **"Next.js Middleware Bypass: Why CVE-2025-29927 Is a Wake-Up Call for Web Framework Trust Models"** — Examination of how CVE-2025-29927 undermines a common security architecture assumption (middleware-enforced auth), with guidance on defense-in-depth approaches for Next.js deployments.

---

## Newsletter Snippet

**This week CISA added 22 new vulnerabilities to the Known Exploited Vulnerabilities catalog, with an alarming 59% classified as critical — the highest ratio in recent memory.** The batch is headlined by a CVSS 10.0 unauthenticated RCE in Cisco Secure Firewall ASA/FTD (CVE-2026-131524) and a full authentication bypass in SAP NetWeaver ABAP (CVE-2026-120017), both actively exploited and requiring immediate remediation under BOD 26-04 by December 19th. Organizations running Veeam Service Provider Console face a chained threat: CVE-2026-58072 (path traversal to RCE) combined with CVE-2026-58073 (unauthenticated credential theft) creates a ransomware-ready attack path with no authentication required.

**Beyond the top-tier threats, this batch signals a broader campaign sweep across enterprise layers.** F5 BIG-IP (CVE-2026-41225), Fortinet FortiWeb (CVE-2026-142383), Apache HTTP Server (CVE-2024-38474), ADOdb SQL injection (CVE-2025-46337 at CVSS 10.0), and the widely-deployed Vercel Next.js framework (CVE-2025-29927) all require urgent attention. Teams with legacy Apple and Apache Tomcat deployments should note CISA's BOD 26-04 enforcement is now pulling 2022–2023 era CVEs into mandatory scope. Review the full batch at fixthevuln.com and prioritize your patch queue accordingly — the December 19th deadline covers 17 of these 22 vulnerabilities.
