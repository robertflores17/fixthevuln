# Daily KEV Review — 2026-12-16

**CVEs to review:** 2

---

## CVE-2026-142119: ONLYOFFICE Workspace

**CVSS:** 9.8
**Description:** ONLYOFFICE Workspace contains an insufficient verification of data authenticity vulnerability in Linux deployments running on Mono. The affected authentication page does not validate the integrity of ViewState data, allowing an unauthenticated remote attacker to execute arbitrary commands with the privileges of the ONLYOFFICE service account.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2026-12-18
**CISA Notes:** https://www.onlyoffice.com/blog/2026/11/onlyoffice-workspace-12-9 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-142119

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-142119)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-142119)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-142119)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-142119)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-142119)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-142119)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-123903: Broadcom VMware vCenter Server

**CVSS:** 9.8
**Description:** Broadcom VMware vCenter Server contains an improper authentication vulnerability in VMware Directory Service (vmdir). An unauthenticated remote attacker with network access to the affected service can bypass authentication and perform unauthorized privileged directory operations, potentially allowing administrator account creation and access to sensitive vCenter SSO information.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2026-12-18
**CISA Notes:** https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-123903

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-123903)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-123903)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-123903)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-123903)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-123903)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-123903)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## Publish to Site

After setting `include_on_site: true`, run:
```bash
python scripts/generate_html.py
```