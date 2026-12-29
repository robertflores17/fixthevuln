# AppSec Review — 2026-12-29

**Reviewer:** FixTheVuln AppSec Reviewer (for Robert Flores, CISSP)
**CVEs reviewed:** 3 (all approved)

| Priority | Count |
|---|---|
| Critical | 2 |
| High | 1 |
| Medium | 0 |
| Low | 0 |

- CVE-2026-152654 — SonicWall — critical — Authentication bypass (alternate path) in SMA1000 management REST API; possible OS takeover via SSH
- CVE-2026-139968 — Six Apart — critical — Code injection (unauthenticated remote Perl code execution) in Movable Type
- CVE-2026-155261 — Rocket Software — high — Missing authentication; WebSocket TCP proxy/SSRF-style pivot in RTE Web

## Trend analysis
Edge and management-plane exposure dominates this batch: an auth bypass on a SonicWall remote-access appliance, unauthenticated code execution in a widely deployed CMS, and a missing-auth proxy in a web terminal emulator. All three are remotely reachable without credentials, and CISA's three-day due dates reflect active exploitation. Network appliances and legacy-adjacent web apps continue to be favored initial-access targets, so restricting management interfaces and fast patching remain the main controls.

## Blog post candidates
1. Locking down appliance management interfaces: lessons from the SonicWall SMA1000 auth bypass
2. Why unauthenticated code injection in CMS platforms (Movable Type) keeps recurring
3. Missing authentication as a pivot: abusing web terminal emulators as TCP proxies

## Newsletter snippet
CISA added three actively exploited vulnerabilities this week. The most urgent are a SonicWall SMA1000 management-console authentication bypass, which can expose appliance configuration and even OS-level access, and an unauthenticated Perl code injection in Six Apart Movable Type. Both are rated critical; patch and restrict management access immediately.

A third entry, Rocket Terminal Emulator Web Edition, lacks authentication on a WebSocket function that lets attackers proxy TCP connections into internal networks. Treat it as a high-priority pivot risk: apply vendor fixes, and keep these services off the internet and segmented from sensitive hosts.
