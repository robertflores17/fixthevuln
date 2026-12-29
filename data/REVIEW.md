# Daily KEV Review — 2026-12-29

**CVEs to review:** 4

---

## CVE-2026-161211: Validator Nu.Validator

**CVSS:** 9.8
**Description:** Validator Nu.Validator contains an improper control of generation of code vulnerability which can allow an unauthenticated remote attacker to supply a malicious schema to an affected checker web service, which can result in arbitrary command execution in the context of the user running the checker service.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2027-01-01
**CISA Notes:** https://github.com/validator/validator/releases/tag/26.12.22 ; https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-161211

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-161211)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-161211)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-161211)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-161211)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-161211)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-161211)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-52728: pluginsGLPI GenericObject

**CVSS:** 7.2
**Description:** pluginsGLPI GenericObject contains an improper control of generation of code vulnerability in object-type name handling. An authenticated user with permission to update GenericObject object types can inject PHP code into generated locale files, leading to arbitrary code execution in the web-server context. The vulnerability has been observed chained with a separate authorization weakness to achieve unauthenticated remote code execution.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2027-01-01
**CISA Notes:** https://github.com/pluginsGLPI/genericobject/security/advisories/GHSA-6r3j-74pf-v7q5 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-52728

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-52728)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-52728)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-52728)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-52728)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-52728)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-52728)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2020-15175: GLPI Project / Teclib GLPI

**CVSS:** 9.1
**Description:** Teclib GLPI contains a files or directories accessible to external parties vulnerability in the pluginimage.send.php endpoint. An unauthenticated remote attacker can submit crafted parameters that remove the .htaccess file protecting GLPI's files directory, potentially exposing sensitive files including logs and user sessions and enabling theft of administrator session credentials.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2027-01-01
**CISA Notes:** https://github.com/glpi-project/glpi/security/advisories/GHSA-rm52-jx9h-rwcp ; https://www.glpi-project.org/en/glpi-9-5-2; https://github.com/glpi-project/glpi/security ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2020-15175

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2020-15175)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2020-15175)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2020-15175)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2020-15175)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2020-15175)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2020-15175)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-149358: CAREL boss Supervisors

**CVSS:** 
**Description:** CAREL boss supervisors contain a use of weak credentials vulnerability that allows a remote attacker with access to the web management interface to use predictable credentials for a built-in privileged account. Successful exploitation can provide administrative access, expose supervision data, and allow changes to settings such as set points, schedules, and alarms, potentially disrupting refrigeration and HVAC supervision.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2027-01-01
**CISA Notes:** https://cmslr.carel.com/documents/d/global/202673_security_advisory ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-149358

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-149358)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-149358)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-149358)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-149358)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-149358)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-149358)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## Publish to Site

After setting `include_on_site: true`, run:
```bash
python scripts/generate_html.py
```