# AppSec Review — 2026-12-24

**Reviewer:** FixTheVuln AppSec Reviewer (for Robert Flores, CISSP)
**CVEs reviewed:** 4 (all approved)

| Priority | Count |
|---|---|
| Critical | 2 |
| High | 1 |
| Medium | 1 |
| Low | 0 |

- CVE-2026-156441 — Quantum — critical — Missing authentication (unauth admin account creation)
- CVE-2026-125615 — Six Apart — critical — Unauthenticated OS command injection (RCE) in mt-wizard.cgi
- CVE-2026-144980 — Six Apart — high — Observable discrepancy / information disclosure in Data API
- CVE-2026-156442 — Quantum — medium — SQL injection (requires high privileges)

## Trend analysis
Both vendors contributed two entries each, and in each pair the flaws chain together. Quantum CatDV's unauthenticated admin creation gives an attacker the privileged access the SQL injection needs. Movable Type's unauthenticated RCE sits next to a Data API information leak. Media-asset and CMS platforms are being targeted as internet-exposed, often under-patched, high-privilege systems. The 3-day due dates under BOD 26-04 show how urgent CISA considers these.

## Blog post candidates
1. Chained flaws in Quantum CatDV: from unauthenticated admin creation to SQL injection.
2. Movable Type mt-wizard.cgi RCE: why installer scripts should never stay exposed.
3. Triage under BOD 26-04: handling 3-day KEV deadlines.

## Newsletter snippet
CISA added four actively exploited vulnerabilities to the KEV catalog on Dec 23, affecting Quantum CatDV Server and Six Apart Movable Type. The most serious are an unauthenticated admin-account creation flaw in CatDV and an unauthenticated OS command injection in Movable Type's mt-wizard.cgi. Both give remote attackers full control of the application.

Patch now: federal deadlines are Dec 26. Update CatDV and Movable Type to the vendor-fixed releases, remove or block installer endpoints such as mt-wizard.cgi, restrict management interfaces from the internet, and review the systems for unexpected admin accounts or new files.
