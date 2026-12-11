# Daily KEV Review — 2026-12-11

**CVEs to review:** 4

---

## CVE-2026-136858: JetBrains TeamCity

**CVSS:** 9.1
**Description:** JetBrains TeamCity On-Premises contains an authorization bypass through user-controlled key vulnerability in build-agent registration that allows an unauthenticated remote attacker to impersonate and take over an authorized build agent. Successful exploitation may allow an attacker to intercept builds, access build secrets, and tamper with build results and artifacts.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2026-12-13
**CISA Notes:** https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-136858

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-136858)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-136858)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-136858)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-136858)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-136858)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-136858)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-147577: Fortinet FortiAnalyzer and FortiManager

**CVSS:** 9.8
**Description:** Fortinet FortiAnalyzer and FortiManager contain an improper authentication vulnerability that allows an unauthenticated attacker to execute administrative commands on the affected device via crafted HTTP or HTTPS requests.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2026-12-13
**CISA Notes:** https://www.fortiguard.com/psirt/FG-IR-26-290 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-147577

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-147577)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-147577)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-147577)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-147577)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-147577)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-147577)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-0342: Palo Alto Networks PAN-OS

**CVSS:** 7.5
**Description:** Palo Alto Networks PAN-OS contains an improper verification of cryptographic signature vulnerability in SAML authentication that allows an unauthenticated attacker to cause a denial of service or cause the affected firewall to make unauthorized requests to internal services.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2026-12-24
**CISA Notes:** https://security.paloaltonetworks.com/CVE-2026-0342 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-0342

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-0342)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-0342)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-0342)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-0342)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-0342)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-0342)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-105519: Microsoft Windows

**CVSS:** 8.1
**Description:** Microsoft Windows Internet Information Services (IIS) contains an improper resolution of path equivalence vulnerability that allows an unauthenticated attacker to execute code over a network. Successful exploitation requires an affected application to use ASP.NET Forms authentication and configuration-based access restrictions on a protected endpoint.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2026-12-13
**CISA Notes:** https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519 ; https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519 ;  BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-105519

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-105519)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-105519)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-105519)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-105519)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-105519)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-105519)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## Publish to Site

After setting `include_on_site: true`, run:
```bash
python scripts/generate_html.py
```