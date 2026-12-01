# AppSec Review — 2026-12-01

**Reviewer:** Robert Flores, CISSP  
**Pipeline Run:** 2026-12-01  
**CVEs Reviewed:** 2  
**Total Database:** 324 vulnerabilities (315 active, 9 archived)

---

## Severity Breakdown

| Priority | Count |
|----------|-------|
| Critical | 1     |
| High     | 0     |
| Medium   | 1     |
| Low      | 0     |
| **Total**| **2** |

---

## CVE Summary

| CVE ID | Vendor | Product | Priority | Vuln Class |
|--------|--------|---------|----------|------------|
| CVE-2026-125160 | TYPO3 | TYPO3 CMS | Medium | Information Disclosure (CWE-209) + XSS |
| CVE-2026-61500 | Rejetto | HTTP File Server (HFS) | Critical | Weak PRNG → Auth Bypass → RCE (CWE-338) |

---

## Trend Analysis

This batch highlights a continuing CISA pattern of adding high-impact open-source and niche server software to the KEV catalog. CVE-2026-61500 against Rejetto HFS is the standout — a full unauthenticated RCE chain driven by a predictable PRNG in session cookie signing, achieving CVSS 9.8. Rejetto HFS has historically attracted opportunistic threat actors due to its prevalence in SMB and self-hosted environments, and the 3-day remediation window (due 2026-12-03) signals CISA's assessment of active, high-tempo exploitation already underway. CVE-2026-125160 in TYPO3 CMS is comparatively lower severity at CVSS 6.3, but its information-disclosure-to-XSS pivot path under misconfigured installations means organizations using TYPO3's file upload features should treat it as exploitable rather than theoretical, especially in content-heavy enterprise CMS deployments.

---

## Blog Post Candidates

1. **"Rejetto HFS Is Back on CISA's Radar: Why Weak PRNGs Lead to Full RCE"** — Deep-dive into the CWE-338 chain: how predictable PRNG values in login responses allow session cookie key recovery, cookie forgery, and code execution via `server_code`. Practical detection and mitigations for self-hosted HFS deployments.

2. **"TYPO3 CMS Error Messages Are Leaking — And That's a Bigger Deal Than It Looks"** — Explains the CWE-209 class, how upload path disclosure enables attacker-controlled XSS, and why CMS information leakage vulnerabilities consistently make the KEV list under the right conditions.

3. **"3-Day Patch Windows: What CISA's Expedited Due Dates Tell You About Threat Actor Tempo"** — Analysis of the growing trend of sub-7-day remediation requirements in KEV, what it signals about active exploitation campaigns, and how defenders should operationalize emergency patch SLAs.

---

## Newsletter Snippet

**This week in CISA KEV:** Two new vulnerabilities hit the catalog on November 30th, with one demanding immediate attention. CVE-2026-61500 in Rejetto HTTP File Server (HFS) is a full unauthenticated remote code execution chain: a weak PRNG (CWE-338) lets attackers recover the session-cookie signing key from predictable login-response values, forge administrator cookies, and execute arbitrary code — all without credentials. CVSS 9.8, remediation due December 3rd. If you're running any version of Rejetto HFS prior to 3.2.1, patch now. The second entry, CVE-2026-125160 in TYPO3 CMS (CVSS 6.3), exposes upload storage paths and file URLs through verbose error messages (CWE-209), creating an XSS pivot path in affected configurations.

For defenders: prioritize CVE-2026-61500 as an emergency patch — the 3-day window is CISA's signal that exploitation is already active and moving fast. For CVE-2026-125160, audit your TYPO3 error-reporting configuration and restrict upload path visibility. Both vulnerabilities are covered in full on [FixTheVuln](https://fixthevuln.com), with vendor advisories, threat-intelligence links, and remediation guidance.
