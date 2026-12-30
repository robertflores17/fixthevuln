# Daily KEV Review — 2026-12-30

**CVEs to review:** 8

---

## CVE-2026-107105: Trellix Trellix HX Console

**CVSS:** 9.1
**Description:** Trellix HX Console contains an authentication bypass using an alternate path or channel vulnerability. An unauthenticated remote attacker with network access to an affected HX Console may send specially crafted data to bypass application authorization controls and upload arbitrary files to the security-content update directory. This vulnerability can be chained with CVE-2026-107101 and CVE-2026-13403.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2027-01-02
**CISA Notes:** https://www.trellix.com/trust/information-security/security-advisory/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-107105

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-107105)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-107105)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-107105)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-107105)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-107105)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-107105)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-149566: Broadcom VMware vCenter

**CVSS:** 7.2
**Description:** Broadcom VMware vCenter contains an OS command injection vulnerability in the sendmail workflow that allows an authenticated attacker with administrative privileges and network access to execute arbitrary commands on vCenter.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2027-01-02
**CISA Notes:** https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-149566

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-149566)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-149566)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-149566)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-149566)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-149566)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-149566)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-13403: Trellix Trellix HX Console

**CVSS:** 9.8
**Description:** Trellix HX Console contains a server-side request forgery vulnerability in an unauthenticated PDF generation endpoint. An unauthenticated remote attacker can supply an arbitrary code query parameter that causes server-side requests and permits arbitrary command execution. This vulnerability can be chained with CVE-2026-107101 and CVE-2026-107105.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2027-01-02
**CISA Notes:** https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-13403

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-13403)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-13403)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-13403)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-13403)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-13403)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-13403)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-107101: Trellix Trellix HX Console

**CVSS:** 10.0
**Description:** Trellix HX Console contains an authentication bypass by spoofing vulnerability caused by improper Host header validation. An unauthenticated remote attacker can inject a crafted Host header to bypass authentication and gain access to protected information. This vulnerability can be chained with CVE-2026-107105 and CVE-2026-13403.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2027-01-02
**CISA Notes:** https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-107101

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-107101)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-107101)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-107101)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-107101)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-107101)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-107101)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-94182: PaperCut PaperCut NG/MF

**CVSS:** 9.8
**Description:** PaperCut NG/MF contains a weak authentication vulnerability in its Release Station XML-RPC functionality that can allow an unauthenticated remote attacker to obtain a valid authentication token and access protected application functionality.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2027-01-02
**CISA Notes:** https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-94182

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-94182)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-94182)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-94182)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-94182)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-94182)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-94182)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-160616: PaperCut PaperCut NG/MF

**CVSS:** 6.5
**Description:** PaperCut NG/MF contains an insufficient granularity of access control vulnerability in an external API that allows an authenticated nonprivileged attacker to modify restricted configuration and security settings.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2027-01-13
**CISA Notes:** https://www.papercut.com/kb/Main/security-bulletin-dec-2026/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-160616

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-160616)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-160616)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-160616)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-160616)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-160616)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-160616)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-160618: PaperCut NG/MF

**CVSS:** 4.9
**Description:** PaperCut MF contains an external control of file name or path vulnerability that can allow a privileged attacker to write attacker-controlled content to locations writable by the Application Server account.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2027-01-13
**CISA Notes:** https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-160618

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-160618)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-160618)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-160618)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-160618)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-160618)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-160618)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-160619: PaperCut MF

**CVSS:** 9.8
**Description:** PaperCut MF contains a deserialization of untrusted data vulnerability that can allow an attacker able to place a crafted file in a sensitive location to execute arbitrary code with Application Server privileges.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2027-01-02
**CISA Notes:** https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-160619

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-160619)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-160619)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-160619)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-160619)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-160619)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-160619)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## Publish to Site

After setting `include_on_site: true`, run:
```bash
python scripts/generate_html.py
```