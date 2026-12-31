# AppSec Review — 2026-12-31

**Reviewer:** FixTheVuln AppSec Reviewer (for Robert Flores, CISSP)
**CVEs reviewed and approved:** 8 (all added to CISA KEV 2026-12-30)

| Priority | Count |
|---|---|
| Critical | 4 |
| High | 2 |
| Medium | 2 |
| Low | 0 |

## CVEs
- CVE-2026-107101 — Trellix — critical — Auth bypass (Host header spoofing), unauthenticated
- CVE-2026-107105 — Trellix — critical — Auth bypass via alternate path; arbitrary file upload
- CVE-2026-13403 — Trellix — critical — SSRF leading to command execution, unauthenticated
- CVE-2026-94182 — PaperCut — critical — Weak authentication (Release Station XML-RPC token disclosure), unauthenticated
- CVE-2026-149566 — Broadcom — high — OS command injection in vCenter sendmail workflow (admin required)
- CVE-2026-160619 — PaperCut — high — Insecure deserialization leading to code execution
- CVE-2026-160616 — PaperCut — medium — Broken access control (authenticated low-priv modifies security settings)
- CVE-2026-160618 — PaperCut — medium — Path control / arbitrary file write (privileged)

## Trend analysis
This batch is dominated by exploit chains against two security and management products. The three Trellix HX Console flaws (auth bypass, file upload, SSRF to command execution) are explicitly chainable into unauthenticated remote code execution on a security appliance. PaperCut contributed four flaws that can combine into the same pattern: an unauthenticated token grab, then file write, then deserialization. Management-plane software is again the favoured target, because compromising it gives attackers trusted, privileged positions. The short KEV due dates (2027-01-02) reflect the severity.

## Blog post candidates
1. Chained to compromise: how the Trellix HX Console trio becomes unauthenticated RCE
2. PaperCut's December 2026 bulletin: weak auth to deserialization RCE, and how to hunt for it
3. Securing management planes: patching and isolating vCenter, EDR consoles and print servers

## Newsletter snippet
CISA added eight vulnerabilities to KEV on December 30, led by a chain of three Trellix HX Console bugs (CVE-2026-107101, CVE-2026-107105, CVE-2026-13403). Together they let an unauthenticated attacker bypass authentication, upload files into the security-content directory and execute commands. Patch immediately and restrict console access to management networks.

PaperCut NG/MF has four entries, including an unauthenticated weak-authentication flaw (CVE-2026-94182) and a deserialization bug (CVE-2026-160619), alongside a vCenter command injection (CVE-2026-149566). Federal deadlines start January 2, so apply vendor fixes, restrict exposure of these services, and review logs for unexpected file writes or new tokens.
