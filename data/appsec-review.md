# AppSec Review — 2026-11-28

**Reviewer:** Robert Flores, CISSP  
**Review Date:** 2026-11-28  
**CVEs Reviewed:** 3  
**All Approved:** Yes (CISA KEV = confirmed actively exploited)

---

## Severity Breakdown

| Priority | Count | CVEs |
|----------|-------|------|
| Critical | 3 | CVE-2026-120705, CVE-2026-129243, CVE-2026-136716 |
| High | 0 | — |
| Medium | 0 | — |
| Low | 0 | — |

---

## CVE Summary

| CVE ID | Vendor | Product | Priority | Vulnerability Class |
|--------|--------|---------|----------|---------------------|
| CVE-2026-120705 | OSGeo | GeoServer | critical | XML Injection / SSRF → RCE chain |
| CVE-2026-129243 | OSGeo | GeoServer | critical | Incorrect Authorization / Auth Bypass → RCE chain |
| CVE-2026-136716 | Drupal | Core | critical | Improper Exceptional Conditions Check / Site Takeover |

---

## Individual Assessments

**CVE-2026-120705 — OSGeo GeoServer XML Injection**  
XML injection/SSRF via crafted ID parameter in the WFS 2.0 GetFeatureById stored query allows unauthenticated remote reading of local files or fetching attacker-controlled URLs. Chainable with four sibling GeoServer CVEs (CVE-2026-129244, CVE-2026-129243, CVE-2026-129245, CVE-2026-129242) to achieve full unauthenticated RCE. CISA due date of 2026-11-30 reflects urgency; GeoServer is widely deployed in government GIS infrastructure.

**CVE-2026-129243 — OSGeo GeoServer Incorrect Authorization**  
Unauthenticated bypass of service-level role checks via a prefixed service parameter, allowing invocation of protected operations without credentials. Serves as the authorization-bypass link in the same five-CVE GeoServer RCE chain. Organizations running GeoServer with remote access exposed should treat this as a P0 emergency patch.

**CVE-2026-136716 — Drupal Core Improper Check for Exceptional Conditions**  
CVSS 9.8 (v3.1); unauthenticated attacker can fully take over a Drupal site when the site is in an unusual or incomplete installation state (e.g., incomplete migrations, reinstallation workflows). Drupal powers millions of sites including US federal agencies; CWE-754 (Improper Check for Unusual Conditions). CISA BOD 26-04 applies with a 3-day remediation window.

---

## Trend Analysis

This batch is dominated by a coordinated GeoServer vulnerability disclosure cluster — five interdependent CVEs forming a complete unauthenticated RCE kill chain. This pattern of multi-CVE coordinated disclosure targeting open-source geospatial infrastructure is becoming more common as threat actors specifically target government and critical infrastructure GIS systems. The Drupal vulnerability follows the classic "installer exposure" class of flaws that recur across web CMS platforms; it is particularly dangerous in environments where sites are regularly spun up from templates or migrated, leaving transient installer exposure. All three CVEs received same-day CISA KEV inclusion with a 72-hour remediation deadline under BOD 26-04, underscoring their active exploitation status and the operational urgency organizations face.

---

## Blog Post Candidates

1. **"Breaking GeoServer: How Five CVEs Chain Into Unauthenticated RCE"** — Deep dive into the CVE-2026-120705 / CVE-2026-129243 attack chain, walking through the XML injection → auth bypass → RCE progression with mitigations for GIS admins.

2. **"Drupal's Installer Problem: Why CVE-2026-136716 Keeps Happening"** — Analysis of CWE-754 recurrence in CMS installers and practical guidance on disabling installer access in production Drupal environments.

3. **"CISA's 72-Hour Clock: What BOD 26-04 Means for Your Patch SLA"** — Practical explainer on the new BOD 26-04 directive and how security teams should operationalize the accelerated patching requirements for internet-exposed assets.

---

## Newsletter Snippet

**Three Critical CISA KEV Vulnerabilities Published — Patch by November 30**

This week's CISA Known Exploited Vulnerabilities catalog added three critical-severity flaws with an unusually tight 72-hour remediation deadline under BOD 26-04. Two affect OSGeo GeoServer (CVE-2026-120705 and CVE-2026-129243) and together form part of a five-CVE chain enabling unauthenticated remote code execution on any exposed GeoServer instance — a serious concern for government agencies and enterprises running GIS infrastructure. The third (CVE-2026-136716, CVSS 9.8) allows unauthenticated full site takeover of Drupal installations left in an incomplete installation state.

If your organization runs GeoServer or Drupal, treat these as P0 emergency patches. Apply vendor mitigations immediately, verify no GeoServer WFS endpoints are publicly exposed without authentication, and audit all Drupal instances to ensure the installer is inaccessible. CISA's BOD 26-04 requires federal agencies to remediate by 2026-11-30 — private sector organizations should use the same deadline as a forcing function for their own patch cycles.
