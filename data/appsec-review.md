# AppSec Review — 2027-01-01

**Reviewer:** FixTheVuln AppSec Reviewer (for Robert Flores, CISSP)
**CVEs reviewed:** 1

| Priority | Count |
|---|---|
| Critical | 1 |
| High | 0 |
| Medium | 0 |
| Low | 0 |

- CVE-2026-160777 | Halo Service Solutions (HaloPSA) | critical | Authentication bypass (CWE-288) leading to unauthenticated SQL execution. CVSS 9.8; added 2026-12-31, due 2027-01-03 under BOD 26-04 with forensic triage requirements.

## Trend analysis
The sole addition is an unauthenticated auth bypass in an ITSM/PSA platform. Such tools hold privileged customer data and admin credentials, making them attractive pivots. The attacker chain (create admin API app, reset admin passwords, delete tickets) enables takeover and evidence destruction. CISA's short deadline and forensic-triage requirement under BOD 26-04 signal active exploitation and a presumption of compromise.

## Blog post candidates
1. Why PSA/ITSM platforms are high-value targets: the HaloPSA /api/Tickets bypass
2. Forensic triage under CISA BOD 26-04: what to check after an auth-bypass KEV
3. CWE-288 alternate-path auth bypass: how to find it in your own APIs

## Newsletter snippet
CISA added a critical HaloPSA authentication bypass (CVE-2026-160777, CVSS 9.8) to the KEV catalog. An unauthenticated attacker can reach trusted ticket-import functionality via /api/Tickets and run SQL as the application's database login, creating admin API apps, resetting administrator passwords and deleting tickets.

If you run HaloPSA, apply the vendor's mitigations now, review for rogue admin API applications and unexpected password resets, and follow the vendor's exploit-check guidance. Treat the system as potentially compromised until forensic triage is complete; the federal due date is January 3, 2027.
