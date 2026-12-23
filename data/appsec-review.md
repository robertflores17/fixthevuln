# AppSec Review — 2026-12-23

**Reviewer:** FixTheVuln AppSec Reviewer (for Robert Flores, CISSP)
**CVEs reviewed:** 2

| Priority | Count |
|---|---|
| Critical | 1 |
| High | 1 |
| Medium | 0 |
| Low | 0 |

- CVE-2026-138442 — ServiceNow — critical — unsafe reflection / sandbox escape, unauthenticated RCE (CVSS 10.0)
- CVE-2026-145459 — Apple — high — SQL injection in MobileBackup leading to code execution (CVSS 7.0)

## Trend analysis
Both entries were added 2026-12-22 with a three-day remediation due date under CISA's BOD 26-04, which signals a tighter timeline and forensic triage expectations. The ServiceNow flaw continues the pattern of unauthenticated attacks on enterprise workflow platforms, where a single exposed instance gives broad access to internal data and integrations. The Apple flaw shows that parsing untrusted databases in backup and restore paths remains a viable route to code execution on mobile devices.

## Blog post candidates
1. ServiceNow AI Platform unsafe reflection: why script sandboxes fail and how to triage an instance
2. BOD 26-04 explained: faster KEV deadlines and forensic triage requirements
3. SQL injection beyond the web: SQLite parsing bugs in mobile backup

## Newsletter snippet
CISA added two actively exploited vulnerabilities this week. The ServiceNow AI Platform bug (CVE-2026-138442, CVSS 10.0) lets an unauthenticated attacker escape the script sandbox and run code on an instance. Patch per the vendor KB right away and review instance logs for signs of compromise.

Apple also shipped a fix for CVE-2026-145459, a SQL injection in MobileBackup that can lead to code execution when a crafted SQLite database is processed. Update iOS and iPadOS devices, prioritizing managed fleets. Both items fall under BOD 26-04 with a December 25 due date.
