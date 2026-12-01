# Daily KEV Review — 2026-12-01

**CVEs to review:** 2

---

## CVE-2026-125160: TYPO3 TYPO3 CMS

**CVSS:** 6.3
**Description:** TYPO3 CMS contains a generation of error message containing sensitive information vulnerability that could allow an unauthenticated remote attacker to disclose upload storage paths and determine the public URL of attacker-uploaded files, potentially enabling cross-site scripting under affected configurations.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2026-12-14
**CISA Notes:** https://news.typo3.com/security/advisory/typo3-core-sa-2026-029 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-125160

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-125160)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-125160)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-125160)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-125160)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-125160)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-125160)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## CVE-2026-61500: Rejetto HTTP File Server (HFS)

**CVSS:** 9.8
**Description:** Rejetto HTTP File Server (HFS) contains a use of cryptographically weak pseudo-random number generator vulnerability that allows an unauthenticated remote attacker to recover the session-cookie signing key from predictable values in login responses, forge an administrator session cookie, and execute arbitrary code via the server_code configuration feature.
**Fix:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
**Due Date:** 2026-12-03
**CISA Notes:** This vulnerability affects an open-source component, third-party library, protocol, or proprietary implementation that could be used by different products. For more information, please see: https://github.com/rejetto/hfs/releases/tag/v3.2.1 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-61500

### Expert Reviews (click to check):
- [NVD - Official Details](https://nvd.nist.gov/vuln/detail/CVE-2026-61500)
- [AttackerKB - Exploitability Rating](https://attackerkb.com/topics/CVE-2026-61500)
- [BleepingComputer - News Coverage](https://www.bleepingcomputer.com/search/?q=CVE-2026-61500)
- [GreyNoise - Active Scanning](https://viz.greynoise.io/query?gnql=cve%3ACVE-2026-61500)
- [Rapid7 - Technical Analysis](https://www.rapid7.com/db/?q=CVE-2026-61500)
- [The Record - Threat Intel](https://therecord.media/?s=CVE-2026-61500)

### Your Review:
Fields are auto-filled. Edit in pending_review.json if needed,
then set `include_on_site` to `true`.

---

## Publish to Site

After setting `include_on_site: true`, run:
```bash
python scripts/generate_html.py
```