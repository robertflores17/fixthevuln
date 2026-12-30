# AppSec Review — 2026-12-30

**Reviewer:** FixTheVuln AppSec Reviewer (for Robert Flores, CISSP)
**CVEs reviewed:** 4 (all approved; CISA KEV = confirmed exploited)

| Priority | Count |
|---|---|
| Critical | 1 |
| High | 3 |
| Medium | 0 |
| Low | 0 |

## CVEs
- CVE-2026-161211 — Validator (Nu.Validator) — critical — Unauthenticated RCE via malicious schema (code generation control, CVSS 9.8)
- CVE-2026-52728 — pluginsGLPI GenericObject — high — Authenticated PHP code injection into locale files; chained with an authorization flaw for unauth RCE (CVSS 7.2)
- CVE-2020-15175 — GLPI Project / Teclib — high — Unauthenticated .htaccess removal exposing files/sessions (CVSS 9.1; legacy CVE, likely re-added because it is being chained with the GLPI plugin flaw)
- CVE-2026-149358 — CAREL — high — Weak/predictable default credentials on boss supervisors (OT/HVAC/refrigeration)

## Trend analysis
Two of four entries target the GLPI ITSM ecosystem, including a 2020 core flaw resurfacing alongside a new plugin RCE, which indicates attackers chaining old and new weaknesses against unpatched, internet-exposed GLPI instances. The remaining entries show continued exploitation of code-generation/injection flaws in web-facing tooling (Nu.Validator) and weak default credentials in building-management/OT supervisors (CAREL). The common thread is exposed management interfaces and slow patching; the 2027-01-01 due date is very short.

## Blog post candidates
1. Chained GLPI exploitation: how a 2020 file-exposure bug and a 2026 plugin flaw combine to unauthenticated RCE.
2. Why legacy CVEs get added to KEV: patch-lag and exploit chaining.
3. Default credentials in OT/HVAC supervisors: hardening and isolating building-management interfaces.

## Newsletter snippet
This week CISA added four actively exploited vulnerabilities to KEV. The headline is the GLPI ecosystem: a 2020 core flaw (CVE-2020-15175) that exposes files and sessions, and a new GenericObject plugin code-injection bug (CVE-2026-52728) that has been chained for unauthenticated RCE. If you run GLPI, update the core and plugins, and keep it off the public internet.

Also added: an unauthenticated RCE in Nu.Validator checker services (CVE-2026-161211, upgrade to 26.12.22) and weak built-in credentials on CAREL boss supervisors (CVE-2026-149358). Isolate OT management interfaces, rotate credentials and restrict access. Federal due date is 2027-01-01.
