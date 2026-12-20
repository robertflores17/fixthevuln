# AppSec Review — 2026-12-20

**Reviewer:** FixTheVuln AppSec Reviewer (for Robert Flores, CISSP)
**CVEs reviewed:** 10 (all approved; CISA KEV added 2026-12-18)

| Priority | Count |
|---|---|
| Critical | 2 |
| High | 4 |
| Medium | 1 |
| Low | 3 |

## CVEs
- CVE-2026-146888 — Mitel — critical — unauthenticated OS command injection (CVSS 9.0)
- CVE-2026-146868 — Mitel — critical — unrestricted file upload to RCE (CVSS 9.9, authenticated)
- CVE-2026-146859 — Mitel — high — OS command injection (admin-authenticated)
- CVE-2026-146857 — Mitel — high — SQL injection leading to OS command execution (admin-authenticated)
- CVE-2026-155111 — Mitel — high — insecure default web server config, pre-staged content execution (unauthenticated)
- CVE-2026-155112 — Mitel — high — OS command injection (authenticated)
- CVE-2026-146879 — Mitel — medium — hard-coded credentials in AWV (conferencing abuse, metadata exposure)
- CVE-2026-155117 — Mitel — low — untrusted search path, local privilege escalation
- CVE-2026-152070 — Acronis — low — improper authorization, local privilege escalation
- CVE-2026-152079 — Acronis — low — OS command injection, local privilege escalation

## Trend analysis
Eight of ten entries are a single Mitel MiCollab advisory (MISA-2026-0015), added together with a very short federal due date of 2026-12-21. That points to a chained or campaign-style exploitation of the AWV component: unauthenticated entry (command injection, hard-coded credentials, insecure defaults) followed by authenticated RCE and local privilege escalation. The Acronis cPanel/WHM plugin pair are local privilege escalations, relevant mainly to shared hosting where an attacker already has a foothold. Collaboration and backup tooling on the network edge remain favored targets.

## Blog post candidates
1. Mitel MiCollab MISA-2026-0015: how eight KEV entries chain into full compromise
2. Hard-coded credentials and insecure defaults: why "low severity" findings matter in chains
3. Securing cPanel/WHM plugins: Acronis Backup local privilege escalation lessons

## Newsletter snippet
CISA added ten vulnerabilities to the KEV catalog on December 18, eight of them in Mitel MiCollab. They include an unauthenticated OS command injection (CVSS 9.0) and an authenticated file upload leading to code execution (CVSS 9.9). The due date is only three days out (2026-12-21), so Mitel customers should apply the patches in advisory MISA-2026-0015 now. They should also check for signs of compromise in the AWV conferencing component.

The other two entries are Acronis Backup plugin flaws for cPanel & WHM, a local privilege escalation through improper authorization and a command injection. They need local access, so they are lower priority, but hosting providers should patch them before the January 1 deadline. Defenders should treat these as a chain: minor entry points such as hard-coded credentials and insecure defaults can lead to full system takeover.
