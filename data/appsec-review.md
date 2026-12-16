# AppSec CVE Review

**Date:** 2026-12-16  
**Reviewer:** Robert Flores, CISSP  
**CVEs Reviewed:** 2  
**Pipeline Run:** Automated (AppSec CVE Reviewer schedule)

---

## Severity Breakdown

| Priority | Count | CVEs |
|----------|-------|------|
| Critical | 2 | CVE-2026-142119, CVE-2026-123903 |
| High | 0 | — |
| Medium | 0 | — |
| Low | 0 | — |

---

## CVE Summary

| CVE ID | Vendor | Product | Priority | Vulnerability Class |
|--------|--------|---------|----------|---------------------|
| CVE-2026-142119 | ONLYOFFICE | Workspace | Critical | ViewState deserialization / Insufficient data integrity verification (CWE-345, CWE-502) |
| CVE-2026-123903 | Broadcom | VMware vCenter Server | Critical | Authentication bypass / Improper authentication in vmdir (CWE-287) |

---

## Detailed Analysis

### CVE-2026-142119 — ONLYOFFICE Workspace (CVSS 9.8)
Insufficient ViewState integrity verification in Linux/Mono deployments allows an unauthenticated remote attacker to tamper with serialized .NET state and achieve RCE with the privileges of the ONLYOFFICE service account. The root CWEs (CWE-345 insufficient verification, CWE-502 deserialization of untrusted data) indicate a classic .NET ViewState MAC bypass pattern. Active exploitation per CISA KEV; patched in ONLYOFFICE Workspace 12.9.

### CVE-2026-123903 — Broadcom VMware vCenter Server (CVSS 9.8)
Authentication bypass in VMware Directory Service (vmdir) allows an unauthenticated network-adjacent attacker to perform privileged directory operations — including administrator account creation and exfiltration of vCenter SSO credentials. vCenter's role as the central management plane for VMware infrastructure means compromise here is effectively full data-center takeover. CWE-287 (Improper Authentication) is straightforward in impact but severe given the product's trust level.

---

## Trend Analysis

Both CVEs added to CISA KEV on 2026-12-15 share a common pattern: **unauthenticated remote exploitation of infrastructure management platforms** (collaboration/workspace and virtualization management, respectively). The 3-day remediation due date (by 2026-12-18 under BOD 26-04) underscores CISA's assessment that active exploitation is underway. The pairing of a .NET deserialization vector in ONLYOFFICE and an authentication bypass in vCenter highlights two persistent themes in enterprise AppSec: legacy serialization handling in multi-runtime deployments and trust boundaries in directory services. Organizations running either product in internet-exposed or widely accessible configurations should treat these as P0 incidents requiring immediate emergency patching, not standard change-window patching.

---

## Blog Post Candidates

1. **"ViewState MAC Bypass in 2026: Why .NET Deserialization Keeps Biting Enterprise Apps"** — Deep dive into CWE-502/345 in Mono-hosted .NET applications, the history of ViewState exploits, and how to audit your own deployments.

2. **"vCenter as a Crown Jewel: Why Authentication Bypasses on VMware Are Instant Game-Overs"** — Analysis of CVE-2026-123903 in the context of virtualization attack chains, lateral movement from vCenter compromise, and hardening vmdir.

3. **"CISA BOD 26-04 and the 72-Hour Patch Window: What It Means for Enterprise Security Teams"** — Practical guide to operationalizing the new CISA directive, triaging KEV entries by asset exposure, and building a rapid-response patching workflow.

---

## Newsletter Snippet

This week CISA added two critical (CVSS 9.8) vulnerabilities to the Known Exploited Vulnerabilities catalog with an unusually tight 3-day remediation window under BOD 26-04. CVE-2026-142119 affects ONLYOFFICE Workspace on Linux/Mono deployments — attackers can forge ViewState data to run arbitrary commands without authentication, effectively handing over the server. CVE-2026-123903 targets VMware vCenter Server's directory service, allowing full authentication bypass that enables admin account creation and SSO credential theft.

If you run either product, patch immediately — these are not theoretical risks. For ONLYOFFICE, upgrade to version 12.9. For vCenter, apply Broadcom's advisory SA-39626. If immediate patching isn't possible, isolate the management interfaces from internet exposure and apply network-layer controls as a temporary measure. As always, check asset inventory against the full CISA KEV list at fixthevuln.com/cve/ to track your exposure across all actively exploited vulnerabilities.
