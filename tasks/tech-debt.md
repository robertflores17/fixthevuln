## 2026-12-28 — Weekly Tech-Debt Audit

**Headline:** No P0 — daily CVE pipeline healthy (KEV fetch ~19h old, 0 pending); no JS/CSS modified in the last 7 days (no cache-bust drift possible); the long-open practice-tests timestamp P1 is still unfixed.

**Pipeline pulse:**
- KEV fetch last checked (`data/pending_review.json` last_checked): 2026-12-27T19:16 UTC (~19h ago ✓ — NO P0)
- CVEs pending review (`total_pending`), waiting since (`last_updated`): 0, 2026-12-24T17:06 UTC — NO P0
- Daily CVE trigger last publish (`data/appsec-review.md`): 2026-12-24 (informational; quiet KEV weeks leave it unchanged)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-*.md`): 2026-12-25 (`.published` ✓)

**New this week:**
- P3 SEO/llms — `llms-full.txt` — `knowledge-gaps.html` and `vuln-classifier.html` are on disk but absent from `llms-full.txt` (404/analytics intentionally excluded) — check category lists in `scripts/generate_llms_txt.py` — Effort: XS
- P3 process — audit environment — a privacy plugin refused one large compound Bash command this run (smaller commands worked); store PRICING vs `store/store.js` cross-check and OG/Twitter re-check were not done — split audit commands into small calls — Effort: XS

**Still open from prior audits:** 6
1. P1 — `practice-tests/*.html` (13 pages) still contain `pt-timestamp` (**29 weeks open**) — Effort: XS
2. P2 — 17 scripts >500 LOC — Effort: M
3. P2 — `store/cloudflare-worker.js` at 1,798 LOC (unchanged) — Effort: M
4. P3 — broad `except Exception:` in 2 scripts (`create_hero.py`, `generate_linkedin_posts.py`) — Effort: XS
5. P3 — no `CLAUDE.md` at repo root — Effort: XS
6. P3 — `404.html`, `analytics.html` missing OG/Twitter tags (not re-checked)
(Also open: P1 AI vuln intel `needs_human_review` backlog, issue #132 — not re-checked.)

**Resolved since last audit:** None (Dec 22–23 commits corrected CompTIA prices/exam codes and AIVSS wording — content fixes, not audit items).

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*): 45 (1 cve-*, 1 cert-*, 43 comparisons/) — counting method differs from earlier weeks
- Evergreen pages with timestamps (should be 0): 13 (practice-tests)
- Pages missing from llms.txt: 2 (vs `llms-full.txt`)
- Cache-bust drift count: 0 (no CSS/JS changed in 7 days)
- Scripts >500 LOC: 17
- Store worker LOC: 1,798
- Python scripts with bare except: 0 bare `except:`; 2 broad `except Exception`

---

## 2026-12-21 — Weekly Tech-Debt Audit

**Headline:** No P0 — daily CVE pipeline healthy (KEV fetch ~19h old, 0 pending); prior P1/P2/P3 items unchanged. **Limited-depth audit:** the Bash tool was refused by a privacy plugin this run, so only Read/Grep/Glob checks were possible (no git log, no cache-bust diffing, no LOC counts, no llms.txt/sitemap cross-check, no commit/push from this session).

**Pipeline pulse:**
- KEV fetch last checked (`data/pending_review.json` last_checked): 2026-12-20T18:57 UTC (~19h ago ✓ — NO P0)
- CVEs pending review (`total_pending`), waiting since (`last_updated`): 0, 2026-12-20T17:06 UTC — NO P0
- Daily CVE trigger last publish (`data/appsec-review.md`): not verified this run (file mtime is checkout time; commit log shows "Publish 10 CVEs: Mitel, Acronis" ~Dec 19–20) — informational
- Friday AI trend roundup last file (`drafts/ai-security-roundup-*.md`): 2026-12-19 (unpublished `.md`); 2026-12-18 `.published` ✓

**New this week:**
- P3 process — `tasks/tech-debt.md` — this audit could not run shell checks (Bash blocked by privacy plugin) — allow read-only shell in the routine's environment or adjust the plugin — Effort: XS

**Still open from prior audits:** 6 (unchanged where verifiable)
1. P1 — `practice-tests/*.html` (13 pages) still contain `pt-timestamp` (**28 weeks open**) — Effort: XS
2. P2 — 17 scripts >500 LOC (not re-counted this run)
3. P2 — `store/cloudflare-worker.js` growth (not re-counted this run; no store review done)
4. P3 — bare/broad `except Exception:` in `create_hero.py`, `generate_linkedin_posts.py` (2, confirmed by grep)
5. P3 — no `CLAUDE.md` at repo root (confirmed by glob)
6. P3 — `404.html`, `analytics.html` missing OG/Twitter tags (not re-checked)
(Also open: P1 AI vuln intel `needs_human_review` backlog, issue #132 — not re-checked.)

**Resolved since last audit:** None verified

**Metrics tracked:**
- Total generated pages: not re-counted (517 last week)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests)
- Pages missing from llms.txt: not checked (reconcile commits ran daily)
- Cache-bust drift count: not checked
- Scripts >500 LOC: not re-counted (17 last week)
- Store worker LOC: not re-counted (1,798 last week)
- Python scripts with bare except: 2

---

## 2026-12-14 — Weekly Tech-Debt Audit

**Headline:** 1 new P1 — AI vuln intel `framework_ghsa` publish path is a dead end (19 new GHSA advisories routed to `needs_human_review` Dec 12; 63 total entries blocked; false "published" statuses on live HTML); pipeline otherwise healthy, +12 CVEs this week (341 total).

**Pipeline pulse:**
- KEV fetch last checked (`data/pending_review.json` last_checked): 2026-12-14T05:21:43 UTC (~8.8h ago ✓ — NO P0)
- CVEs pending review (`total_pending`), waiting since (`last_updated`): 0, 2026-12-12T17:01:34 UTC — pipeline healthy, NO P0
- Daily CVE trigger last publish (`data/appsec-review.md`): 2026-12-12 (1 CVE: Vite — informational; not a stall signal)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-12-12.md.published`): 2026-12-12 ✓ (ran over weekend, current)

**New this week:**
- P1 AI vuln intel — `scripts/publish_editorial.py` + `data/ai-vuln-intel.json` — `framework_ghsa` publish path is a dead end: `publish_editorial.py` silently skips any draft whose slug is already published (never re-renders) or has no frontmatter; 19 new vllm-project/vllm GHSA advisories routed to `needs_human_review` on Dec 12 (commit `60de80c`); **63 total entries stuck in `needs_human_review`** (48 published, 77 archived, 63 blocked); earlier `framework_ghsa` entries show false "published" status — their live HTML has no Framework Advisories section. Separate blocker: `atlas_technique_change` path (29 of the 63) blocked because MITRE ATLAS isn't registered in `generate_ai_vuln_pages.py`'s FRAMEWORKS dict. Issue #132 open (since ≈Nov 14). — Fix: (1) Fix `publish_editorial.py` to append to existing published content rather than skip on slug collision; (2) add MITRE ATLAS hub page or strip atlas entries; (3) audit and republish all false-published entries — Effort: M

**Still open from prior audits:** 6
1. P1 content — `practice-tests/*.html` (13 pages) — `<p class="pt-timestamp">Last updated: October 23, 2026</p>` (some pages updated to Nov 1) still present (**27 weeks open**) — Fix: remove `pt-timestamp` block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 generator — **17 scripts >500 LOC** (unchanged): `generate_sprint_kit.py` 2,181 · `fetch_kev.py` 897 · `etsy_to_pinterest.py` 829 · `aggregate_ai_ide_vulns.py` 771 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 711 · `generate_ai_ide_tracker.py` 697 · `audit_pages.py` 662 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 614 · `generate_practice_test_pages.py` 594 · `inject_store_ctas.py` 588 · `generate_roadmaps.py` 544 · `aggregate_ai_security_news.py` 536 · `generate_cve_pages.py` 513 · `generate_cert_blog_posts.py` 503 — Effort: L
3. P2 worker growth — `store/cloudflare-worker.js` — 1,798 LOC (unchanged — 0 commits this week; webhook HMAC-SHA256 `verifyStripeSignature` confirmed ✓; PRICING 999/2499 cents ↔ $9.99/$24.99 frontend ✓) — Effort: M
4. P3 hygiene — `scripts/` (2 instances) — Bare `except Exception:` without logging: `create_hero.py:51`, `generate_linkedin_posts.py:72` — Add `logging.exception()` before each — Effort: XS
5. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
6. P3 SEO (open 5 weeks since Nov 9) — `404.html`, `analytics.html` — both missing `og:title` / Twitter Card meta tags — Add standard OG/Twitter tags to both utility pages — Effort: XS

**Resolved since last audit:** None

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 517 (341 CVE +12 · 66 cert · 43 comparisons · 67 roadmaps)
- AI vuln pages (`ai-vulnerabilities/`): 28 (unchanged)
- Blog pages: 156 (+3 from 153)
- Sitemap entries: 881 (+15 from 866)
- Evergreen pages with timestamps (should be 0): 13 practice-tests (P1 open ×27wk)
- Pages missing from llms.txt: 0 ✓ (reconcile ran multiple times this week)
- Cache-bust drift count: 0 (no key CSS/JS files modified this week; `certificate-decoder.html` and `password-policy.html` content-only edits; CSS version at v=13 ✓)
- Scripts >500 LOC: 17 (unchanged)
- Store worker LOC: 1,798 (unchanged — 0 commits this week)
- Python scripts with bare `except Exception:` without logging: 2 instances (unchanged)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Comparisons last updated: December 9, 2026 (5 days ✓); Roadmaps: September 29, 2026 (76 days ✓ within 90-day threshold); Certs: September 29, 2026 (76 days ✓ within 90-day threshold)
- AI vuln intel `needs_human_review` backlog: 63 entries (P1 new this week — issue #132)

---

## 2026-12-07 — Weekly Tech-Debt Audit

**Headline:** All-clear pipeline — 6 CVEs published (329 total), KEV fetch fresh (~20h ago), 0 pending, Friday roundup draft on schedule; no new findings; 6 prior items still open.

**Pipeline pulse:**
- KEV fetch last checked (`data/pending_review.json` last_checked): 2026-12-06T22:08:56 UTC (~20h ago ✓ — NO P0)
- CVEs pending review (`total_pending`), waiting since (`last_updated`): 0, 2026-12-05T17:01:43 UTC — pipeline healthy, NO P0
- Daily CVE trigger last publish (`data/appsec-review.md`): 2026-12-05 (4 CVEs: Microsoft, Ping Identity, Acronis — informational; not a stall signal)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-12-05.md`): 2026-12-05 ✓ (ran on schedule Friday Dec 5)

**New this week:**
- None. No new P0/P1/P2/P3 findings.
- Notable: 6 CVEs published (Microsoft/Ping Identity/Acronis Dec 5 · TYPO3/Rejetto Dec 1); 2 CISA KEV auto-fetches (Dec 1: 2 new, Dec 4: 4 new); 1 AI vuln intel update (vLLM ReDoS advisory); weekly blog published (weekly-threat-roundup-2026-12-02.html); comparisons updated Dec 2 (43 pages); AI IDE tracker updated ×3; sitemap reconciled multiple times (866 entries, +7 from 859)

**Still open from prior audits:** 6
1. P1 content — `practice-tests/*.html` (13 pages) — `<p class="pt-timestamp">Last updated: October 23, 2026</p>` still present (**26 weeks open**) — Fix: remove `pt-timestamp` block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 generator — **17 scripts >500 LOC** (unchanged): `generate_sprint_kit.py` 2,181 · `fetch_kev.py` 897 · `etsy_to_pinterest.py` 829 · `aggregate_ai_ide_vulns.py` 771 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 711 · `generate_ai_ide_tracker.py` 697 · `audit_pages.py` 662 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 614 · `generate_practice_test_pages.py` 594 · `inject_store_ctas.py` 588 · `generate_roadmaps.py` 544 · `aggregate_ai_security_news.py` 536 · `generate_cve_pages.py` 513 · `generate_cert_blog_posts.py` 503 — Effort: L
3. P2 worker growth — `store/cloudflare-worker.js` — 1,798 LOC (unchanged — 0 commits this week; webhook HMAC-SHA256 token signing confirmed ✓; PRICING cents↔dollars match confirmed ✓) — Effort: M
4. P3 hygiene — `scripts/` (2 instances) — Bare `except Exception:` without logging: `create_hero.py:51`, `generate_linkedin_posts.py:72` — Add `logging.exception()` before each — Effort: XS
5. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
6. P3 SEO (open 4 weeks since Nov 9) — `404.html`, `analytics.html` — both missing `og:title` / Twitter Card meta tags — Add standard OG/Twitter tags to both utility pages — Effort: XS

**Resolved since last audit:** None

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 505 (329 CVE +6 · 66 cert · 43 comparisons · 67 roadmaps)
- AI vuln pages (`ai-vulnerabilities/`): 28 (unchanged)
- Blog pages: 153 (+2 from 151)
- Sitemap entries: 866 (+7 from 859)
- Evergreen pages with timestamps (should be 0): 13 practice-tests (P1 open ×26wk)
- Pages missing from llms.txt: 0 ✓ (reconcile ran multiple times this week)
- Cache-bust drift count: 0 (no key CSS/JS files modified this week)
- Scripts >500 LOC: 17 (unchanged)
- Store worker LOC: 1,798 (unchanged — 0 commits this week)
- Python scripts with bare `except Exception:` without logging: 2 instances (unchanged)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Comparisons last updated: December 2, 2026 (5 days ✓); Roadmaps: September 29, 2026 (69 days ✓ within 90-day threshold)

---

## 2026-11-30 — Weekly Tech-Debt Audit

**Headline:** All-clear pipeline — 18 CVEs published (323 total), KEV fetch fresh, 0 pending, Friday roundup on schedule; no new findings; 6 prior items still open.

**Pipeline pulse:**
- KEV fetch last checked (`data/pending_review.json` last_checked): 2026-11-29T21:57:39 UTC (~16h ago ✓ — NO P0)
- CVEs pending review (`total_pending`), waiting since (`last_updated`): 0, 2026-11-28T17:02:22 UTC — pipeline healthy, NO P0
- Daily CVE trigger last publish (`data/appsec-review.md`): 2026-11-28 (3 CVEs: OSGeo, Drupal — informational; not a stall signal)
- Friday AI trend roundup last file (`blog/ai-security-roundup-2026-11-27.html`): 2026-11-27 ✓ (ran on schedule Friday Nov 27)

**New this week:**
- None. No new P0/P1/P2/P3 findings.
- Notable: 18 CVEs published (OSGeo/Drupal Nov 28 · HPE/Juniper, Vates, Danfoss, Mitel Nov 25 · Optimizely, Idunno, Drupal Nov 24 · Project MONAI, N-able Nov 24); 4 CISA KEV auto-fetches (Nov 24×2, Nov 25, Nov 27); AI IDE tracker updated ×3; sitemap reconciled multiple times (859 entries, +20 from 839); Friday roundup published to blog

**Still open from prior audits:** 6
1. P1 content — `practice-tests/*.html` (13 pages) — `<p class="pt-timestamp">Last updated: October 23, 2026</p>` still present (**25 weeks open**) — Fix: remove `pt-timestamp` block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 generator — **17 scripts >500 LOC** (unchanged): `generate_sprint_kit.py` 2,181 · `fetch_kev.py` 897 · `etsy_to_pinterest.py` 829 · `aggregate_ai_ide_vulns.py` 771 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 711 · `generate_ai_ide_tracker.py` 697 · `audit_pages.py` 662 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 614 · `generate_practice_test_pages.py` 594 · `inject_store_ctas.py` 588 · `generate_roadmaps.py` 544 · `aggregate_ai_security_news.py` 536 · `generate_cve_pages.py` 513 · `generate_cert_blog_posts.py` 503 — Effort: L
3. P2 worker growth — `store/cloudflare-worker.js` — 1,798 LOC (unchanged — 0 commits this week; webhook HMAC-SHA256 token signing confirmed ✓; PRICING cents↔dollars match confirmed ✓) — Effort: M
4. P3 hygiene — `scripts/` (2 instances) — Bare `except Exception:` without logging: `create_hero.py:51`, `generate_linkedin_posts.py:72` — Add `logging.exception()` before each — Effort: XS
5. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
6. P3 SEO (open 3 weeks) — `404.html`, `analytics.html` — both missing `og:title` / Twitter Card meta tags — Add standard OG/Twitter tags to both utility pages — Effort: XS

**Resolved since last audit:** None

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 499 (323 CVE +18 · 66 cert · 43 comparisons · 67 roadmaps)
- AI vuln pages (`ai-vulnerabilities/`): 28 (unchanged)
- Blog pages: 151 (+1 from 150)
- Sitemap entries: 859 (+20 from 839)
- Evergreen pages with timestamps (should be 0): 13 practice-tests (P1 open ×25wk)
- Pages missing from llms.txt: 0 ✓ (reconcile ran multiple times this week)
- Cache-bust drift count: 0 (no key CSS/JS files modified this week)
- Scripts >500 LOC: 17 (unchanged)
- Store worker LOC: 1,798 (unchanged — 0 commits this week)
- Python scripts with bare `except Exception:` without logging: 2 instances (unchanged)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Comparisons last updated: November 24, 2026 (6 days ✓); Roadmaps: September 29, 2026 (62 days ✓ within 90-day threshold)

---

## 2026-11-23 — Weekly Tech-Debt Audit

**Headline:** All-clear week — KEV fetch fresh (Nov 22, ~18h ago), 0 CVEs pending, 9 CVEs published (305 total), 4 CISA fetches this week; pipeline fully healthy; no new P0/P1/P2/P3 findings.

**Pipeline pulse:**
- KEV fetch last checked (`data/pending_review.json` last_checked): 2026-11-22T20:52:20 UTC (~18h ago ✓ — NO P0)
- CVEs pending review (`total_pending`), waiting since (`last_updated`): 0, 2026-11-21T17:01:54 UTC — pipeline healthy, NO P0
- Daily CVE trigger last publish (`data/appsec-review.md`): 2026-11-21 (4 CVEs: Apache, Broadcom, SAP, Cisco — informational; not a stall signal)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-*.md`): 2026-11-21 ✓ (last Friday, running on schedule)

**New this week:**
- None. No new P0/P1/P2/P3 findings.
- Notable: 9 CVEs published (Apache, Broadcom, SAP, Cisco Nov 21 · Synology, BerriAI LiteLLM, Vanderbilt REDCap, Apache Axis Nov 19 · Perforce Nov 18); 4 CISA KEV auto-fetches (Nov 17, 18, 20, 22); AI vuln intel updated (1 vLLM writeup); weekly blog published (+3 blog posts); sitemap reconciled multiple times (839 entries, +11)

**Still open from prior audits:** 6
1. P1 content — `practice-tests/*.html` (13 pages) — `<p class="pt-timestamp">Last updated: October 23, 2026</p>` still present (**24 weeks open**) — Fix: remove `pt-timestamp` block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 generator — **17 scripts >500 LOC** (unchanged): `generate_sprint_kit.py` 2,181 · `fetch_kev.py` 897 · `etsy_to_pinterest.py` 829 · `aggregate_ai_ide_vulns.py` 771 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 711 · `generate_ai_ide_tracker.py` 697 · `audit_pages.py` 662 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 614 · `generate_practice_test_pages.py` 594 · `inject_store_ctas.py` 588 · `generate_roadmaps.py` 544 · `aggregate_ai_security_news.py` 536 · `generate_cve_pages.py` 513 · `generate_cert_blog_posts.py` 503 — Effort: L
3. P2 worker growth — `store/cloudflare-worker.js` — 1,798 LOC (unchanged — 0 commits this week; webhook HMAC-SHA256 token signing confirmed ✓; PRICING cents↔dollars match: worker 999/$9.99 · 2499/$24.99 ✓) — Effort: M
4. P3 hygiene — `scripts/` (2 instances) — Bare `except Exception:` without logging: `create_hero.py:51`, `generate_linkedin_posts.py:72` — Add `logging.exception()` before each — Effort: XS
5. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
6. P3 SEO (open 2 weeks since Nov 9) — `404.html`, `analytics.html` — both missing `og:title` / Twitter Card meta tags — Add standard OG/Twitter tags to both utility pages — Effort: XS

**Resolved since last audit:** None

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 481 (305 CVE +9 · 66 cert · 43 comparisons · 67 roadmaps)
- AI vuln pages (`ai-vulnerabilities/`): 28 (unchanged)
- Blog pages: 150 (+3 from 147)
- Sitemap entries: 839 (+11 from 828)
- Evergreen pages with timestamps (should be 0): 13 practice-tests (P1 open ×24wk)
- Pages missing from llms.txt: 0 ✓ (reconcile ran multiple times this week)
- Cache-bust drift count: 0 (no key CSS/JS files modified this week)
- Scripts >500 LOC: 17 (unchanged)
- Store worker LOC: 1,798 (unchanged — 0 commits this week)
- Python scripts with bare `except Exception:` without logging: 2 instances (unchanged)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Comparisons last updated: November 17, 2026 (6 days ✓); Roadmaps: September 29, 2026 (55 days ✓ within 90-day threshold)

---

## 2026-11-16 — Weekly Tech-Debt Audit

**Headline:** All-clear pipeline — KEV fetch fresh (Nov 15), 0 CVEs pending, Nov 14 review published; +12 CVEs this week; `knowledge-gaps.html` and `vuln-classifier.html` on disk but intentionally excluded from sitemap — no new P0/P1.

**Pipeline pulse:**
- KEV fetch last checked (`data/pending_review.json` last_checked): 2026-11-15T20:00:45 UTC (~18h ago ✓ — NO P0)
- CVEs pending review (`total_pending`), waiting since (`last_updated`): 0, 2026-11-14T17:01:59 UTC — pipeline healthy, NO P0
- Daily CVE trigger last publish (`data/appsec-review.md`): 2026-11-14 (2 CVEs: UnrealIRCd, Check Point — informational; not a stall signal)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-*.md`): 2026-11-13 ✓ (last Friday, running on schedule)

**New this week:**
- P3 SEO/llms — `knowledge-gaps.html`, `vuln-classifier.html` — Both pages added 2026-11-04; both intentionally excluded from `sitemap.xml` via `EXCLUDE_FILES` in `scripts/generate_sitemap.py` (labeled "internal dashboard" / "internal tool") and therefore absent from `llms.txt`. Both have full OG/Twitter meta tags suggesting public use. Confirm whether exclusion is permanent or whether pages should be promoted to `HUB_PAGES`/`TOOL_PAGES` in both scripts. — Effort: XS

**Still open from prior audits:** 6
1. P1 content — `practice-tests/*.html` (13 pages) — `<p class="pt-timestamp">Last updated: October 23, 2026</p>` still present (**23 weeks open**) — Fix: remove `pt-timestamp` block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 generator — **17 scripts >500 LOC** (unchanged): `generate_sprint_kit.py` 2,181 · `fetch_kev.py` 897 · `etsy_to_pinterest.py` 829 · `aggregate_ai_ide_vulns.py` 771 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 711 · `generate_ai_ide_tracker.py` 697 · `audit_pages.py` 662 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 614 · `generate_practice_test_pages.py` 594 · `inject_store_ctas.py` 588 · `generate_roadmaps.py` 544 · `aggregate_ai_security_news.py` 536 · `generate_cve_pages.py` 513 · `generate_cert_blog_posts.py` 503 — Effort: L
3. P2 worker growth — `store/cloudflare-worker.js` — 1,798 LOC (unchanged — 0 commits this week; webhook HMAC-SHA256 signature verification in place ✓; PRICING cents↔dollars match: worker 999/$9.99 · 2499/$24.99 ✓) — Effort: M
4. P3 hygiene — `scripts/` (2 instances) — Bare `except Exception:` without logging: `create_hero.py:51`, `generate_linkedin_posts.py:72` — Add `logging.exception()` before each — Effort: XS
5. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
6. P3 SEO (open 1 week since Nov 9) — `404.html`, `analytics.html` — both missing `og:title` / Twitter Card meta tags — Add standard OG/Twitter tags to both utility pages — Effort: XS

**Resolved since last audit:** None

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 472 (296 CVE · 66 cert · 43 comparisons · 67 roadmaps) — +12 CVE vs last week
- AI vuln pages (`ai-vulnerabilities/`): 28 (unchanged)
- Blog pages: 147 (+2 from 145)
- Sitemap entries: 828 (+14 from 814)
- Evergreen pages with timestamps (should be 0): 13 practice-tests (P1 open ×23wk)
- Pages missing from llms.txt: 0 ✓ (knowledge-gaps.html, vuln-classifier.html intentionally excluded)
- Cache-bust drift count: 0 (no key CSS/JS files modified this week)
- Scripts >500 LOC: 17 (unchanged)
- Store worker LOC: 1,798 (unchanged — 0 commits this week)
- Python scripts with bare `except Exception:` without logging: 2 instances (unchanged)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)

---

## 2026-11-09 — Weekly Tech-Debt Audit

**Headline:** All-clear week — KEV fetch fresh (Nov 8), 0 CVEs pending, Nov 7 review published; worker and script counts stable; 5 prior items still open; 2 utility pages flagged P3 for missing OG tags.

**Pipeline pulse:**
- KEV fetch last checked (`data/pending_review.json` last_checked): 2026-11-08T19:13:52 UTC (~19h ago ✓ — NO P0)
- CVEs pending review (`total_pending`), waiting since (`last_updated`): 0, 2026-11-07T17:01:53 UTC — pipeline healthy, NO P0
- Daily CVE trigger last publish (`data/appsec-review.md`): 2026-11-07 (SonicWall CVE published — informational; not a stall signal)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-*.md`): file `ai-security-roundup-2026-11-13.md` created 2026-11-07 ✓ (running on schedule)

**New this week:**
- P3 SEO — `404.html`, `analytics.html` — both missing `og:title` / Twitter Card meta tags — Add standard OG/Twitter tags to both utility pages — Effort: XS

**Still open from prior audits:** 5
1. P1 content — `practice-tests/*.html:352` (13 pages) — `<p class="pt-timestamp">Last updated: October 23, 2026</p>` still present (**22 weeks open**) — Fix: remove `pt-timestamp` block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 generator — **17 scripts >500 LOC** (unchanged): `generate_sprint_kit.py` 2,181 · `fetch_kev.py` 897 · `etsy_to_pinterest.py` 829 · `aggregate_ai_ide_vulns.py` 771 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 711 · `generate_ai_ide_tracker.py` 697 · `audit_pages.py` 662 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 614 · `generate_practice_test_pages.py` 594 · `inject_store_ctas.py` 588 · `generate_roadmaps.py` 544 · `aggregate_ai_security_news.py` 536 · `generate_cve_pages.py` 513 · `generate_cert_blog_posts.py` 503 — Effort: L
3. P2 worker growth — `store/cloudflare-worker.js` — 1,798 LOC (stable this week — 0 commits; still >1,500-LOC threshold for split into `worker-download.js`, `worker-checkout.js`, `worker-webhook.js`) — Effort: M
4. P3 hygiene — `scripts/` (2 instances) — Bare `except Exception:` without logging: `create_hero.py:51`, `generate_linkedin_posts.py:72` — Add `logging.exception()` before each — Effort: XS
5. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS

**Resolved since last audit:** None

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 460 (284 CVE · 66 cert · 43 comparisons · 67 roadmaps) — +3 CVE vs last week
- AI vuln pages (`ai-vulnerabilities/`): 28 (unchanged)
- Blog pages: 145 (+2 from 143)
- Sitemap entries: 814 (+5 from 809)
- Evergreen pages with timestamps (should be 0): 13 practice-tests (P1 open ×22wk)
- Pages missing from llms.txt: 0 ✓
- Cache-bust drift count: 0 (no key CSS/JS files modified this week)
- Scripts >500 LOC: 17 (unchanged)
- Store worker LOC: 1,798 (unchanged — 0 commits this week)
- Python scripts with bare `except Exception:` without logging: 2 instances (unchanged)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)

---

## 2026-11-02 — Weekly Tech-Debt Audit

**Headline:** All-clear pipeline — KEV fetch fresh (Nov 1), 0 CVEs pending, 2 published Nov 1; store worker surged +234 LOC in 8 commits this week (1,564→1,798) and is approaching the 2,000-LOC refactor threshold.

**Pipeline pulse:**
- KEV fetch last checked (`data/pending_review.json` last_checked): 2026-11-01T19:15:43 UTC (yesterday ✓ — NO P0)
- CVEs pending review (`total_pending`), waiting since (`last_updated`): 0, 2026-11-01T17:02:23 UTC — pipeline healthy, NO P0
- Daily CVE trigger last publish (`data/appsec-review.md`): 2026-11-01 (2 CVEs: Ivanti ×2 ✓)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-*.md`): 2026-10-30 ✓ (on schedule)

**New this week:**
- P2 worker growth (escalation) — `store/cloudflare-worker.js` — **8 commits this week**, 1,564→1,798 LOC (+234, ↑15% in one week); new code paths: zip-download handler, one-click order delivery, webhook email hold, cert/pack overlap guard, Stripe metadata key spanning, MD5/ETag integrity check. Webhook HMAC-SHA256 signature verification still in place ✓; PRICING updated ($5.99/$15.99 → $9.99/$24.99 — both sides consistent ✓). At this rate, file breaches 2,000 LOC within a week. Recommend splitting into `worker-download.js`, `worker-checkout.js`, `worker-webhook.js` modules. — Effort: M

**Still open from prior audits:** 5
1. P1 content — `practice-tests/*.html:352` (13 pages) — `<p class="pt-timestamp">Last updated: October 23, 2026</p>` still present (**21 weeks open**; dates regenerated but block not removed) — Fix: remove `pt-timestamp` block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 generator — **17 scripts >500 LOC** (same count; `generate_sprint_kit.py` grew 1,998→2,181 LOC this week, +183): `generate_sprint_kit.py` 2,181 · `fetch_kev.py` 897 · `etsy_to_pinterest.py` 829 · `aggregate_ai_ide_vulns.py` 771 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 711 · `generate_ai_ide_tracker.py` 697 · `audit_pages.py` 662 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 614 · `generate_practice_test_pages.py` 594 · `inject_store_ctas.py` 588 · `generate_roadmaps.py` 544 · `aggregate_ai_security_news.py` 536 · `generate_cve_pages.py` 513 · `generate_cert_blog_posts.py` 503 — Effort: L
3. P2 worker growth — `store/cloudflare-worker.js` — 1,798 LOC (↑from 1,564; +234 this week alone — see "New this week") — Effort: M
4. P3 hygiene — `scripts/` (2 instances) — Bare `except Exception:` without logging: `create_hero.py:51`, `generate_linkedin_posts.py:72` — Add `logging.exception()` before each — Effort: XS
5. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS

**Resolved since last audit:**
- P2 SEO (open since Oct 19) — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS` now includes `wstg` and `practice-tests` subpages ✓
- P3 generator drift (open 17 weeks since Jul 13) — `scripts/generate_llms_txt.py:90` — `ai-agent-security.html` and `genai-data-security.html` now in GUIDE_PAGES ✓

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 457 (281 CVE · 66 cert · 43 comparisons · 67 roadmaps)
- AI vuln pages (`ai-vulnerabilities/`): 28 (unchanged)
- Blog pages: 143 (+2 from 141)
- Sitemap entries: 809 (+14 from 795)
- Evergreen pages with timestamps (should be 0): 13 practice-tests (P1 open ×21wk) + 1 `ai-ide-mcp-disclosures.html` (intentional tracker freshness date) = 14 total matched by grep; 13 flagged
- Pages missing from llms.txt: 0 ✓
- Cache-bust drift count: 0 (no key CSS/JS files modified this week)
- Scripts >500 LOC: 17 (same as prior)
- Store worker LOC: 1,798 (+234 from 1,564)
- Python scripts with bare `except Exception:` without logging: 2 instances
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)

---

## 2026-10-26 — Weekly Tech-Debt Audit

**Headline:** Near-P0 watch — CVE review stall timer hits 44.7h as of 14:23 UTC (P0 fires at ~17:42 UTC today if auto-publish doesn't run); 1 CVSS 9.2 OS-RCE CVE pending with due date TODAY; generate_guides.py massively refactored (2,751→169 LOC) and requirements.txt added — strong hygiene week offset by stall risk.

**Pipeline pulse:**
- KEV fetch last checked (`data/pending_review.json` last_checked): 2026-10-25T17:57:18 UTC (yesterday ✓ — NO P0)
- CVEs pending review (`total_pending`), waiting since (`last_updated`): 1, 2026-10-24T17:42 UTC — **44.7h elapsed; P0 threshold at ~17:42 UTC TODAY (3.3h from audit time)**
- Daily CVE trigger last publish (`data/appsec-review.md`): 2026-10-24 (informational — not a stall signal per Oct 12 rule update)
- Friday AI trend roundup last file (`blog/ai-security-roundup-2026-10-25.html`): 2026-10-25 ✓ (Oct 25 roundup published directly to blog; last draft `.md.published` file is 2026-10-20, but roundup pipeline is running)

**New this week:**
- P1 pipeline — `data/pending_review.json` — CVE review stall approaching P0: `last_updated` 2026-10-24T17:42 UTC is 44.7h old at audit time 14:23 UTC; P0 rule triggers at 48h (~17:42 UTC today). Pending CVE: CVE-2026-110447 (Collabora OS Command Injection, CVSS 9.2, NextCloud RCE, due **today** 2026-10-26, `include_on_site: false`). Auto-publish workflow has not processed it since Oct 24. — Fix: trigger `auto-publish-cve.yml` via workflow_dispatch immediately, or manually set `include_on_site: true` and run `python scripts/generate_html.py` — Effort: XS
- P2 generator — `scripts/aggregate_ai_security_news.py` (536 LOC) and `scripts/generate_cert_blog_posts.py` (503 LOC) newly crossed 500 LOC threshold this week; overall >500 LOC count: 16→17 (generate_guides.py resolved -1, two new scripts +2). — Effort: M (track at next sprint)
- P2 infra — `style.min.css`, `quiz.css`, `comparison.css`, `practice-tests.css`, `store/store.css` appeared as **new files** (not modifications) in reconcile commit `c3d6ebc` (Oct 23, "Reconcile sitemap & llms.txt"). These were previously untracked or accidentally dropped from git. HTML `?v=` version strings are unchanged (`style.min.css?v=13`, `quiz.css?v=3`, `comparison.css?v=3`). Content appears identical (pure recovery), but should be verified. — Fix: `git show c3d6ebc -- style.min.css | diff - style.min.css` to confirm no content drift; if content differs, bump `?v=` in all referencing HTML — Effort: XS

**Still open from prior audits:** 7
1. P1 content — `practice-tests/*.html:1` (13 pages) — `<p class="pt-timestamp">Last updated: September 29, 2026</p>` still present (**20 weeks open**) — Fix: remove `pt-timestamp` block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 generator — **17 scripts >500 LOC** (+1 net vs prior 16; generate_guides.py resolved ✓, two new scripts joined): `generate_sprint_kit.py` 1,998 · `fetch_kev.py` 897 · `etsy_to_pinterest.py` 829 · `aggregate_ai_ide_vulns.py` 771 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 711 · `generate_ai_ide_tracker.py` 697 · `audit_pages.py` 662 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 614 · `generate_practice_test_pages.py` 593 · `inject_store_ctas.py` 588 · `generate_roadmaps.py` 544 · `aggregate_ai_security_news.py` 536 **[NEW]** · `generate_cve_pages.py` 513 · `generate_cert_blog_posts.py` 503 **[NEW]** — Effort: L
3. P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS` still omits `wstg` (13 HTML files) and `practice-tests` subpages — Fix: add both to `CONTENT_DIRS` — Effort: XS
4. P2 worker growth — `store/cloudflare-worker.js` — 1,532→1,564 LOC (+32); webhook HMAC-SHA256 signature verification in place ✓; PRICING cents↔dollars match ✓ (`599`/`1599` worker ↔ `5.99`/`15.99` frontend) — Effort: M
5. P3 hygiene — `scripts/` (2 remaining instances) — Bare `except Exception:` without logging: `create_hero.py:51`, `generate_linkedin_posts.py:72` — Add `logging.exception()` before each — Effort: XS
6. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
7. P3 generator drift — `scripts/generate_sitemap.py:25` — `GUIDE_PAGES` still missing `ai-agent-security.html` and `genai-data-security.html` (open **16 weeks** since July 13 audit) — Effort: XS

**Resolved since last audit:**
- P2 hygiene (open since Aug) — `requirements.txt` created: `Pillow==13.0.0`, `reportlab==5.1.0`, `requests==2.34.2` — all external deps now declared ✓ (prior item #2 closed)
- P2 generator (partial) — `generate_guides.py` refactored 2,751→169 LOC (↓93.8%) — no longer in >500 LOC list ✓
- P3 hygiene (partial) — bare `except Exception:` reduced 9→2 instances; 7 fixed this week (`fetch_kev.py:63`, `generate_sitemap.py:102`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `health_check.py:127`)

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 446 (270 CVE · 66 cert · 43 comparisons · 67 roadmaps)
- AI vuln pages (`ai-vulnerabilities/`): 28 (unchanged)
- Blog pages: 141 (+5 from 136)
- Sitemap entries: 795 (+39 from 756 — reconcile Oct 23 caught up backlog)
- Evergreen pages with timestamps (should be 0): 13 practice-tests (P1 open ×20wk) + 1 `ai-ide-mcp-disclosures.html` (intentional tracker freshness date, `d-updated` ID, not flagged) = 14 total shown by grep; 13 flagged
- Pages missing from llms.txt: 0 ✓ (reconcile ran Oct 23)
- Cache-bust drift count: 5 CSS files under investigation (recovered as new files in reconcile commit; content likely unchanged)
- Scripts >500 LOC: 17 (+1 net)
- Store worker LOC: 1,564 (+32)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Python scripts with bare `except Exception:` without logging: 2 instances (down from 9)

---

## 2026-10-19 — Weekly Tech-Debt Audit

**Headline:** All-clear week — pipeline fully healthy (last_checked Oct 18, 0 pending CVEs); 9 CVEs published (263 total); AI security roundup draft Oct 16 on schedule (publishes Tuesday Oct 21); no new findings; P1 practice-tests timestamps remain open at **19 weeks**.

**Pipeline pulse:**
- KEV fetch last checked (`data/pending_review.json` last_checked): 2026-10-18T17:39:00 UTC (yesterday ✓ — fresh, NO P0)
- CVEs pending review (`total_pending`), waiting since (`last_updated`): 0, 2026-10-17 ✓ — NO P0
- Daily CVE trigger last publish (`data/appsec-review.md`): 2026-10-17 (2 days ago ✓ — informational; pipeline confirmed healthy via pending_review.json)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-10-16.md`): 2026-10-16 (last Friday ✓ — draft on schedule; publish-blog.yml fires Tuesday Oct 21 at 14:00 UTC)

**New this week:**
- None. No new P0/P1/P2/P3 findings.
- Notable: 9 CVE pages published (BeyondTrust, Fortinet, Ivanti, Microsoft, Atlassian, Ahsay ×2, Cisco, Palo Alto Networks — commits Oct 13–17); +11 sitemap entries (756 total); +2 blog posts (136 total)
- Notable: AI vuln intel updated — 7 writeups for vLLM & LangGraph GHSA advisories published across `ai-vulnerabilities/`; tracker now at 28 pages (vs 20 prior)
- Notable: Sprint kit manifest updated 2026-10-14; AI IDE tracker updated Oct 13–16 (3 commits); sitemap reconciled 3× this week

**Still open from prior audits:** 8
1. P1 content — `practice-tests/*.html:1` (13 pages) — `<p class="pt-timestamp">Last updated: September 29, 2026</p>` still present (**19 weeks open**) — Fix: remove `pt-timestamp` block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`), reportlab (`generate_sprint_kit.py:31–45`), requests (`etsy_to_pinterest.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Effort: XS
3. P2 generator — `scripts/` (**16 files >500 LOC**, unchanged) — `generate_guides.py` 2,751 · `generate_sprint_kit.py` 1,998 · `fetch_kev.py` 896 · `etsy_to_pinterest.py` 829 · `aggregate_ai_ide_vulns.py` 771 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 711 · `generate_ai_ide_tracker.py` 697 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 607 · `generate_practice_test_pages.py` 593 · `inject_store_ctas.py` 588 · `generate_roadmaps.py` 534 · `generate_cve_pages.py` 512 — Effort: L
4. P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS` still omits `wstg` (13 HTML files) and `practice-tests` (13 HTML files) — Fix: add both to `CONTENT_DIRS` — Effort: XS
5. P2 worker growth — `store/cloudflare-worker.js` — 1,532 LOC (unchanged; sprint kit delivery routes stable; no new growth this week; consider extracting sprint-kit module before next growth cycle) — Effort: M
6. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Bare `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:102`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `create_hero.py:51`, `generate_linkedin_posts.py:72`, `inject_error_reporter.py:46`, `health_check.py:127` — Add `logging.exception()` before each — Effort: S
7. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
8. P3 generator drift — `scripts/generate_sitemap.py:76–95` — `GUIDE_PAGES` still missing `ai-agent-security.html` and `genai-data-security.html` (pages in sitemap via reconcile ✓; risk is priority mis-assignment on fresh run; open **15 weeks** since July 13 audit) — Fix: add both filenames to `GUIDE_PAGES` set — Effort: XS

**Resolved since last audit:**
- P0 pipeline (Oct 12) — daily pipeline health special rule updated 2026-10-12: stall now determined by `pending_review.json` last_checked and total_pending, not `appsec-review.md` file age; no false P0 this week per updated rule; issue #156 noted the false positive root cause
- P2 manifest over-commits (Oct 12) — cosmetic; no new over-commits this week

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 439 (263 CVE +9 · 66 cert · 43 comparisons · 67 roadmaps)
- AI vuln pages (`ai-vulnerabilities/`): 28 (+8 vs prior audits' 20)
- Blog pages: 136 (+2 from 134)
- Sitemap entries: 756 (+11 from 745)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html — "September 29, 2026" — P1 open **19 weeks**)
- Pages missing from llms.txt: 0 ✓ (reconcile ran 3× this week)
- Cache-bust drift count: 0 files ✓ (no CSS/JS modified in last 7 days)
- Scripts >500 LOC: 16 (unchanged; no LOC changes this week)
- Store worker LOC: 1,532 (unchanged; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING tiers ✓; webhook HMAC-SHA256 signing confirmed ✓)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)
- Certs last updated: September 29, 2026 (20 days ✓); Comparisons: October 13, 2026 (6 days ✓); Roadmaps: September 29, 2026 (20 days ✓)

---

## 2026-10-12 — Weekly Tech-Debt Audit

**Headline:** P0 auto-triggered — `data/appsec-review.md` is 3 days old (last content: 2026-10-09); likely a false-positive from a genuine CISA quiet period (fetch ran Oct 11, 0 pending CVEs) but strict rule requires flagging; P1 practice-tests timestamps still unresolved at 18 weeks; style.min.css cache-bust and roadmap staleness both resolved this week.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-10-09 (**3 days ago — P0 by rule**; fetch ran Oct 11 with 0 new CVEs — may be genuine quiet period; GitHub issue #156 opened)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-10-09.md`): 2026-10-09 (Friday ✓ — on schedule)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-10-11T19:15:38 UTC ✓)

**New this week:**
- P0 pipeline — `data/appsec-review.md` — Content dated 2026-10-09, 3 days old (>2-day threshold = automatic P0; GitHub issue #156); `data/REVIEW_SUMMARY.md` confirms last KEV batch was 2026-10-08 (5 CVEs); fetch ran 2026-10-11 with 0 new entries — stall is likely a genuine CISA quiet period rather than pipeline failure; however `appsec-review.md` is not written on zero-CVE runs, making freshness signal unreliable — Fix: write a minimal "no new CVEs — pipeline healthy" entry to `appsec-review.md` on every daily run; verify Oct 10–11 Claude session ran — Effort: XS
- P2 worker growth — `store/cloudflare-worker.js` — Grew 1,331→1,532 LOC (+201, +15%) in one week from sprint kit delivery routes (PR #154: POST `/sprint-kit/deliver`, R2 listing, HMAC token signing for kit links, welcome email on kit checkout); webhook HMAC-SHA256 signature verification still present ✓; PRICING cents↔dollars match ✓ — Fix: no immediate action; consider extracting sprint-kit delivery into a separate module before next growth cycle — Effort: M
- P3 manifest over-commits — `data/sprint-kit-manifest.json` — 8 identical "Update sprint kit manifest (2026-10-11)" commits from Oct 11 (likely `workflow_dispatch` test runs for PRs #154 and #155); no functional impact, noisy git history — Fix: cosmetic; squash optional — Effort: XS

**Still open from prior audits:** 7
1. P1 content — `practice-tests/*.html:1` (13 pages) — `<p class="pt-timestamp">Last updated: September 29, 2026</p>` still present (**18 weeks open**) — Fix: remove `pt-timestamp` block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`), reportlab (`generate_sprint_kit.py:31–45`), requests (`etsy_to_pinterest.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Effort: XS
3. P2 generator — `scripts/` (**16 files >500 LOC**, count unchanged; `generate_sprint_kit.py` 1,988→1,998 +10) — `generate_guides.py` 2,751 · `generate_sprint_kit.py` 1,998 · `fetch_kev.py` 896 · `etsy_to_pinterest.py` 829 · `aggregate_ai_ide_vulns.py` 771 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 711 · `generate_ai_ide_tracker.py` 697 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 607 · `generate_practice_test_pages.py` 593 · `inject_store_ctas.py` 588 · `generate_roadmaps.py` 534 · `generate_cve_pages.py` 512 — Effort: L
4. P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS` still omits `wstg` (13 HTML files, 0 in sitemap) and `practice-tests` subpages — Fix: add `"wstg"` and `"practice-tests"` to `CONTENT_DIRS` — Effort: XS
5. P3 hygiene — `scripts/` (9 instances across 8–9 scripts) — Bare `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:102`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `create_hero.py:51`, `generate_linkedin_posts.py:72`, `inject_error_reporter.py:46`, `health_check.py:127` — Add `logging.exception()` before each — Effort: S
6. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
7. P3 generator drift — `scripts/generate_sitemap.py:25` — `GUIDE_PAGES` missing `ai-agent-security.html` and `genai-data-security.html` (pages in sitemap via reconcile ✓; risk is priority mis-assignment on fresh run; open **14 weeks** since July 13 audit) — Fix: add both filenames to `GUIDE_PAGES` set — Effort: XS

**Resolved since last audit:**
- P1 cache-bust (new Oct 5) — `style.min.css` re-minified Oct 4 without version bump → v=12→v=13 properly bumped in commit `ab1095d` (Oct 8, "Apply new FTV logo to favicon, touch icon, and site nav") across all 758 pages ✓
- P2 content — `roadmaps/*.html` staleness (March 30, 2026, 189 days) → Regenerated in Oct 8 commit, now "September 29, 2026" (13 days old, within 90-day threshold) ✓

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 430 (254 CVE +6 · 66 cert · 43 comparisons · 67 roadmaps)
- Blog pages: 134 (+1)
- Sitemap entries: 745 (+8 from 737)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html — "September 29, 2026" — P1 open **18 weeks**)
- Pages missing from llms.txt: 0 ✓ (reconcile ran Oct 12 ✓)
- Cache-bust drift count: **0 files** ✓ (P1 resolved — v=13 confirmed across all HTML)
- Scripts >500 LOC: 16 (unchanged; `generate_sprint_kit.py` +10 LOC to 1,998)
- Store worker LOC: **1,532** (+201 from 1,331; new sprint kit delivery routes)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8–9 scripts (unchanged)
- Certs last updated: October 8, 2026 (4 days — fresh ✓); Comparisons: October 10, 2026 (fresh ✓); Roadmaps: September 29, 2026 (13 days — resolved ✓)

---

## 2026-10-05 — Weekly Tech-Debt Audit

**Headline:** New P1 cache-bust miss — `style.min.css` re-minified (commit `1c3dd2a`) without version bump after v=12 deploy; pipeline fully healthy today; 248 CVEs, 133 blog posts; practice-tests timestamps regenerated to Sep 29 but P1 (evergreen timestamp ban) still open at 17 weeks.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-10-05 (today ✓ — pipeline fully healthy, NOT P0)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-10-02.md.published`): 2026-10-02 (Friday ✓ — published on schedule)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-10-04T18:26:55 UTC ✓)

**New this week:**
- P1 cache-bust — `style.min.css` — Re-minified in commit `1c3dd2a` ("Re-minify style.css with z-index rebasing disabled") after v=12 was deployed across all HTML in `5916f81`; file hash changed (`f0722d69...` → `a2710272...`) but no HTML version bump followed; all 151 HTML pages reference `style.min.css?v=12` against changed CSS content — Fix: `sed -i 's/style\.min\.css?v=12/style.min.css?v=13/g'` across all HTML — Effort: XS
- Notable: ISO 27001 guide added (`iso-27001.html`); in sitemap ✓ and llms.txt ✓
- Notable: OWASP LLM Top 10:2025 numbering corrections applied across `ai-vulnerabilities/` (commits `c3d2e49`, `648c32c`); ai-vulnerabilities added to `CONTENT_DIRS` in `generate_sitemap.py` ✓ (partial fix for P2 #5 below)
- Notable: Practice-tests timestamps regenerated to "September 29, 2026" (was April 2, 2026 — staleness resolved); however, P1 evergreen-timestamp rule remains open — timestamps must be *removed*, not refreshed
- Notable: 7 CVEs published (Zammad GmbH CVE-2026-102489, CVE-2026-102490 + 5 others); 3 blog posts published
- Notable: AI IDE tracker backlog fixes (commit `1951624`); aggregate_ai_ide_vulns.py grew 765→771 LOC; generate_ai_ide_tracker.py grew 693→697 LOC

**Still open from prior audits:** 8
1. P1 content — `practice-tests/*.html:1` (13 pages) — `<p class="pt-timestamp">Last updated: September 29, 2026</p>` present (timestamps regenerated but NOT removed; evergreen pages must have zero timestamps per CLAUDE.md rule; **open 17 weeks**) — Fix: remove `pt-timestamp` block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 content — `roadmaps/*.html` (67 pages) — "Last updated: March 30, 2026" — 189 days old — Fix: re-run `python scripts/generate_roadmaps.py` — Effort: XS
3. P2 generator — `scripts/` (**16 files >500 LOC**, count unchanged) — `generate_guides.py` 2,751 · `generate_sprint_kit.py` 1,988 · `fetch_kev.py` 896 · `etsy_to_pinterest.py` 829 · `aggregate_ai_ide_vulns.py` 771 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 711 · `generate_ai_ide_tracker.py` 697 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 607 · `generate_practice_test_pages.py` 593 · `inject_store_ctas.py` 588 · `generate_roadmaps.py` 534 · `generate_cve_pages.py` 512 — Effort: L
4. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:31–45`) and requests (`etsy_to_pinterest.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Effort: XS
5. P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS` still omits `wstg` and `practice-tests` directories (26 pages excluded from sitemap; `ai-vulnerabilities` was added this week ✓ partial fix) — Fix: add `"wstg"` and `"practice-tests"` to CONTENT_DIRS — Effort: XS
6. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:102`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `create_hero.py:51`, `generate_linkedin_posts.py:72`, `health_check.py:127` — Add `logging.exception()` before each — Effort: S
7. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo (`SKILLS.md` partially mitigates; open **since Aug 2026**) — Effort: XS
8. P3 generator drift — `scripts/generate_sitemap.py:88` — GUIDE_PAGES missing `ai-agent-security.html` and `genai-data-security.html` (pages are in sitemap via reconcile workflow ✓; risk is priority mis-assignment on fresh generate_sitemap.py run; open **13 weeks** since July 13 audit) — Fix: add both filenames to GUIDE_PAGES set — Effort: XS

**Still open from prior audits:** 8
**Resolved since last audit:** None (practice-tests staleness dimension resolved but P1 evergreen-timestamp violation still open)

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 424 (248 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +7 CVE vs last week (417)
- Blog pages: 133 (was 130, +3 ✓)
- Sitemap entries: 737 (was 725, +12 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html — "September 29, 2026" — dates refreshed but timestamps not removed; P1 open **17 weeks**)
- Pages missing from llms.txt: 0 ✓ (reconcile ran Oct 5 ✓)
- Cache-bust drift count: **1 file** — new P1 — `style.min.css` content changed (re-minify commit `1c3dd2a`) without v bump; all 151 HTML pages at stale `?v=12`
- Scripts >500 LOC: 16 (unchanged count; individual LOC shifted: `generate_practice_test_pages.py` 572→593, `publish_editorial.py` 707→711, `aggregate_ai_ide_vulns.py` 765→771, `generate_ai_ide_tracker.py` 693→697)
- Store worker LOC: 1,331 (unchanged; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING tiers ✓; webhook HMAC-SHA256 signing confirmed ✓)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)
- Certs last updated: August 2, 2026 (64 days — below 90-day threshold ✓) · Comparisons: September 2026 (fresh ✓) · Roadmaps: March 30, 2026 (189 days — P2 open)

---

## 2026-09-28 — Weekly Tech-Debt Audit

**Headline:** All-clear week — arXiv 406 error in AI IDE tracker root-caused and resolved (switched to RSS feed, test coverage added); 10 CVEs published (241 total); pipeline fully healthy; P1 practice-tests timestamp **16 weeks unresolved** at 179 days.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-09-27 (1 day ago ✓ — pipeline healthy, NOT P0)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-09-25.md`): 2026-09-25 (Friday ✓ — draft on schedule)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-09-27T18:45:06 UTC ✓)

**New this week:**
- None. No new P0/P1/P2/P3 findings.
- Notable: arXiv 406 error root-caused via live diagnostic dispatch — `export.arxiv.org/api/query` returns 406 for all requests from Actions runner IP regardless of header; fixed in `scripts/aggregate_ai_ide_vulns.py` by switching author-paper query to RSS feed. Regression test coverage added: `tests/test_aggregate_ai_ide_vulns.py`, `tests/test_generate_ai_ide_tracker.py`
- Notable: `aggregate_ai_ide_vulns.py` grew from 611 to 765 LOC (+154) due to RSS parser (`parse_arxiv_rss`) + eviction archive support; `generate_ai_ide_tracker.py` grew from 651 to 693 LOC (+42); scripts >500 LOC count now 16 (+2 vs prior audit's 14)
- Notable: Archive support added for evicted AI IDE disclosures (`data/ai-ide-vulns-archive.json`, lazy-init — file will be created on first eviction; eviction key bug fixed: was `published`, now `detected_at`)
- Notable: 10 CVE pages published (Zyxel Sep 22 · Arista, F5, Check Point×2 Sep 23 · MikroTik, Microsoft, WSO2, Adobe Sep 27 · WordPress Sep 28); all 241 CVE pages at `style.min.css?v=11` ✓
- Notable: Comparisons regenerated (43 pages — fresh Sep 2026 ✓); sitemap reconciled multiple times (725 entries +12 vs 713)

**Still open from prior audits:** 8
1. P1 content — `practice-tests/*.html:1` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` still present (179 days old, **open 16 weeks**) — Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 content — `roadmaps/*.html` (67 pages) — "Last updated: March 30, 2026" — 182 days old — Fix: re-run `python scripts/generate_roadmaps.py` — Effort: XS
3. P2 generator — `scripts/` (**16 files >500 LOC**, +2 vs last week) — `generate_guides.py` 2,753 · `generate_sprint_kit.py` 1,988 · `fetch_kev.py` 896 · `etsy_to_pinterest.py` 829 · `aggregate_ai_ide_vulns.py` 765 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `generate_ai_ide_tracker.py` 693 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 512 — Effort: L
4. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:31–45`) and requests (`etsy_to_pinterest.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Effort: XS
5. P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS` omits `wstg` and `practice-tests` directories; 13+13=26 pages excluded from sitemap.xml entirely — Fix: add `"wstg"` and `"practice-tests"` to CONTENT_DIRS — Effort: XS
6. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:102`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each — Effort: S
7. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo (`SKILLS.md` partially mitigates via role-contracts but not a substitute) — Effort: XS
8. P3 generator drift — `scripts/generate_sitemap.py:76–95` — GUIDE_PAGES missing `ai-agent-security.html` and `genai-data-security.html` (pages ARE in sitemap.xml via reconcile workflow; generate_llms_txt.py already has both ✓; risk is priority mis-assignment on fresh generate_sitemap.py run; open **12 weeks** since July 13 audit) — Fix: add both filenames to generate_sitemap.py GUIDE_PAGES set — Effort: XS

**Resolved since last audit:**
- arXiv 406 error — root-caused (IP/ASN block on `export.arxiv.org/api/query` from Actions runner) and fixed; RSS feed now used for author-paper queries; 3 diagnostic commits + final fix landed Sep 26 ✓

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 417 (241 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +10 CVE vs last week (407)
- Blog pages: 130 (was 128, +2 ✓)
- Sitemap entries: 725 (was 713, +12 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html — April 2, 2026 — 179 days, P1 open **16 weeks**)
- Pages missing from llms.txt: 0 ✓ (reconcile ran Sep 21–28 ✓)
- Cache-bust drift count: **0 files** ✓ (no CSS/JS modified this week; all 241 CVE pages at v=11 ✓)
- Scripts >500 LOC: 16 (+2 vs last week — `aggregate_ai_ide_vulns.py` 611→765, `generate_ai_ide_tracker.py` 651→693)
- Store worker LOC: 1,331 (unchanged; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING tiers ✓; webhook HMAC-SHA256 signing confirmed ✓)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)
- Certs last updated: August 2, 2026 (57 days — below 90-day threshold ✓) · Comparisons: September 2026 (fresh ✓) · Roadmaps: March 30, 2026 (182 days — P2 open)

---

## 2026-09-21 — Weekly Tech-Debt Audit

**Headline:** All-clear week with one resolution — P1 cache-bust drift cleared (4 CVE pages updated v=10→v=11, 0 drifted files remaining); pipeline healthy; 7 CVEs published (231 total); P1 practice-tests timestamp **15 weeks unresolved** at 172 days.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-09-20 (1 day ago ✓ — pipeline healthy, NOT P0)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-09-18.md`): 2026-09-18 (Friday ✓ — draft on schedule, publishes Tue Sep 23)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-09-20T17:46:50 UTC ✓)

**New this week:**
- None. No new P0/P1/P2/P3 findings.
- Notable: `SKILLS.md` added — role-contract subagents (COO, AppSec, Content Editor, Tech Debt Auditor) + mandatory `/pre-push-review` gate; partially addresses P3 no-CLAUDE.md item but the file itself remains absent
- Notable: `.gitleaks.toml` + pre-commit hook configured; `NVD_API_KEY` secret added and verified (was causing rate-limit degradation and arXiv 406 errors)
- Notable: 7 CVE pages published (Linux Kernel ×3 Sep 20 + 4 from bulk sweep); bulk commit also touched 80 existing CVE files for the v=10→v=11 cache-bust fix, resolving last week's P1
- Notable: Sitemap reconciled Sep 21 → 713 entries (+21 vs 692)

**Still open from prior audits:** 8
1. P1 content — `practice-tests/*.html:1` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` still present (172 days old, **open 15 weeks**) — Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 content — `roadmaps/*.html` (67 pages) — "Last updated: March 30, 2026" — 175 days old — Fix: re-run `python scripts/generate_roadmaps.py` — Effort: XS
3. P2 generator — `scripts/` (14 files >500 LOC, count unchanged) — `generate_guides.py` 2,753 · `generate_sprint_kit.py` 1,988 · `fetch_kev.py` 896 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_ai_ide_tracker.py` 651 · `generate_quiz_pages.py` 627 · `aggregate_ai_ide_vulns.py` 611 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 512 — Effort: L
4. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:31–45`) and requests (`etsy_to_pinterest.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Effort: XS
5. P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS` omits `wstg` and `practice-tests` directories; 13+13=26 pages excluded from sitemap.xml entirely — Fix: add `"wstg"` and `"practice-tests"` to CONTENT_DIRS — Effort: XS
6. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each — Effort: S
7. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo (`SKILLS.md` partially mitigates via role-contracts but not a substitute) — Effort: XS
8. P3 generator drift — `scripts/generate_sitemap.py:60–76` — GUIDE_PAGES missing `ai-agent-security.html` and `genai-data-security.html` (pages ARE in sitemap.xml via reconcile workflow; generate_llms_txt.py already has both ✓; risk is priority mis-assignment on fresh generate_sitemap.py run; open **11 weeks** since July 13 audit) — Fix: add both filenames to generate_sitemap.py GUIDE_PAGES set — Effort: XS

**Resolved since last audit:**
- P1 cache-bust — `cve/CVE-2026-42016.html`, `cve/CVE-2026-42018.html`, `cve/CVE-2026-84869.html`, `cve/CVE-2026-85706.html` shipped Sep 13 at `style.min.css?v=10`; bulk CVE publish commit (5f03784) updated all 4 to v=11; `grep -l "style.min.css?v=10" cve/*.html` returns 0 files ✓

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 407 (231 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +7 CVE vs last week (400)
- Blog pages: ~128 (data/blog_metadata.json updated Sep 15 "Weekly blog publish + marketing content"; +2 from 126 ✓)
- Sitemap entries: 713 (was 692, +21 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html — April 2, 2026 — 172 days, P1 open **15 weeks**)
- Pages missing from llms.txt: 0 ✓ (reconcile ran Sep 21 ✓)
- Cache-bust drift count: **0 files** ✓ (was 4 — RESOLVED)
- Scripts >500 LOC: 14 (count unchanged; `generate_guides.py` current LOC 2,753 vs 2,896 in Sep 14 count — likely blank-line counting variance)
- Store worker LOC: 1,331 (unchanged; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING tiers ✓; webhook HMAC-SHA256 signing confirmed ✓)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)
- Certs last updated: August 2, 2026 (49 days — below 90-day threshold ✓) · Comparisons: September 8, 2026 (13 days ✓) · Roadmaps: March 30, 2026 (175 days — P2 open)

---

## 2026-09-14 — Weekly Tech-Debt Audit

**Headline:** Pipeline healthy — 14 CVEs published (224 total), 2 blog posts, ai-vulnerabilities hub (10 OWASP LLM pages) + ai-security.html shipped; 1 new P1 (4 CVE pages at stale cache-bust v=10); P1 practice-tests timestamp **14 weeks unresolved** at 165 days.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-09-13 (review date; file mtime 2026-09-14 ✓ — pipeline healthy, NOT P0)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-09-11.md`): 2026-09-11 (Friday ✓ — draft on schedule)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-09-13T17:46:38 UTC ✓)

**New this week:**
- P1 cache-bust — `cve/CVE-2026-42016.html:1`, `cve/CVE-2026-42018.html:1`, `cve/CVE-2026-84869.html:1`, `cve/CVE-2026-85706.html:1` — 4 CVE pages published Sep 13 reference `style.min.css?v=10`; v=11 rolled out repo-wide the same day but the publish-cve workflow generated pages with the old template version — Fix: `sed -i 's/style\.min\.css?v=10/style.min.css?v=11/g'` on those 4 files — Effort: XS

**Notable this week (no finding):**
- 14 CVE pages published: Adobe, N-able, Microsoft ×2 (Sep 8); Citrix, Fortinet, Google, Cisco (Sep 10); MikroTik ×2 (Sep 11); ConnectWise, JFrog, GitLab ×2 (Sep 13)
- New `ai-vulnerabilities/` hub: 10 OWASP LLM Top 10 technique pages (llm01–llm10) + `ai-security.html` consolidation hub promoted to homepage featured row
- AVID + AI Incident Database added as signal sources to `aggregate_ai_vuln_intel.py` (now 388 LOC, safely under 500)
- Comparisons freshly regenerated Sep 8, 2026 (6 days ago ✓)
- `llms-full.txt` updated to include all 10 ai-vulnerabilities pages ✓

**Still open from prior audits:** 8
1. P1 content — `practice-tests/*.html:1` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` still present (165 days old, **open 14 weeks**) — Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 content — `roadmaps/*.html` (67 pages) — "Last updated: March 30, 2026" — 168 days old — Fix: re-run `python scripts/generate_roadmaps.py` — Effort: XS
3. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Effort: L
4. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:31–45`) and requests (`etsy_to_pinterest.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Effort: XS
5. P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS` omits `wstg` and `practice-tests` directories; 13+13=26 pages excluded from sitemap.xml entirely — Fix: add `"wstg"` and `"practice-tests"` to CONTENT_DIRS — Effort: XS
6. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each — Effort: S
7. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
8. P3 generator drift — `scripts/generate_sitemap.py:60–76` — GUIDE_PAGES missing `ai-agent-security.html` and `genai-data-security.html` (pages ARE in sitemap.xml via reconcile workflow; generate_llms_txt.py GUIDE_PAGES already has both ✓; risk is priority mis-assignment on fresh generate_sitemap.py run; open **10 weeks** unresolved since July 13 audit) — Fix: add both filenames to generate_sitemap.py GUIDE_PAGES set — Effort: XS

**Resolved since last audit:**
- 14 CVE pages published: Adobe, N-able, Microsoft ×2, Citrix, Fortinet, Google, Cisco, MikroTik ×2, ConnectWise, JFrog, GitLab ×2 (Sep 8–13) ✓
- Blog: 2 new pages published (126 total, +2 from 124) ✓
- AI security roundup draft `drafts/ai-security-roundup-2026-09-11.md` generated Friday Sep 11 ✓
- Comparisons regenerated Sep 8, 2026 ✓
- `ai-security.html` hub page added + homepage promotion ✓
- `ai-vulnerabilities/` 10 OWASP LLM technique pages live and in llms-full.txt ✓
- AVID + AI Incident Database sources added to vuln intel pipeline ✓
- Sitemap/llms.txt reconciled (692 entries — +27 vs 665 last week, includes new ai-vulnerabilities pages) ✓

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 400 (224 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +14 CVE vs last week (386)
- Blog pages: 126 (was 124, +2 ✓)
- Sitemap entries: 692 (was 665, +27 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html only — April 2, 2026 — 165 days, P1 open **14 weeks**)
- Pages missing from llms.txt: 0 ✓ (ai-vulnerabilities in llms-full.txt only per hub-links policy ✓)
- Cache-bust drift count: 4 files (new P1 — cve/CVE-2026-42016.html, CVE-2026-42018.html, CVE-2026-84869.html, CVE-2026-85706.html at v=10 vs v=11)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,331 (unchanged; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING 899/1699, 1299/2499, 1699/3499 cents ✓; webhook HMAC signing confirmed ✓)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)
- Certs last updated: August 2, 2026 (43 days — below 90-day threshold ✓) · Comparisons: September 8, 2026 (6 days ✓) · Roadmaps: March 30, 2026 (168 days — P2 open)

---

## 2026-09-07 — Weekly Tech-Debt Audit

**Headline:** Pipeline healthy — 10 CVEs published (210 total), 2 blog posts published, comparisons regenerated Sep 1; `data/appsec-review.md` reviewed Sep 5 (file mtime today ✓); all 8 prior items still open; P1 practice-tests timestamp now **13 weeks unresolved** at 158 days.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-09-05 (review date; file mtime 2026-09-07 ✓ — pipeline healthy, NOT P0)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-09-04.md`): 2026-09-04 (Friday ✓ — draft on schedule)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-09-06T17:23:47 UTC ✓)

**New this week:**
- None. No new P0/P1/P2/P3 findings.
- Notable: 10 CVE pages published this week (Google CVE-2026-85046 · BerriAI · Kludex · Kestra · JFrog · Sangoma · SonicWall + 3 others); comparisons freshly regenerated Sep 1; AI roundup draft Sep 4 on schedule; git log shows active daily reconcile pipeline.

**Still open from prior audits:** 8
1. P1 content — `practice-tests/*.html:1` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` still present (158 days old, **open 13 weeks** — unresolved since June 15 audit) — Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 content — `roadmaps/*.html` (67 pages) — "Last updated: March 30, 2026" — 161 days old — Fix: re-run `python scripts/generate_roadmaps.py` — Effort: XS
3. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Effort: L
4. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:31–45`) and requests (`etsy_to_pinterest.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Effort: XS
5. P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS` omits `wstg` and `practice-tests` directories; 13+13=26 pages excluded from sitemap.xml entirely — Fix: add `"wstg"` and `"practice-tests"` to CONTENT_DIRS — Effort: XS
6. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each — Effort: S
7. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
8. P3 generator drift — `scripts/generate_sitemap.py:60–76` — GUIDE_PAGES missing `ai-agent-security.html` and `genai-data-security.html` (pages ARE in sitemap.xml via reconcile workflow; generate_llms_txt.py GUIDE_PAGES already has both ✓; risk is priority mis-assignment on fresh generate_sitemap.py run; open **9 weeks** unresolved since July 13 audit) — Fix: add both filenames to generate_sitemap.py GUIDE_PAGES set — Effort: XS

**Resolved since last audit:**
- 10 CVE pages published: Google CVE-2026-85046 (Sep 5) · BerriAI, Kludex, Kestra, JFrog, Sangoma, SonicWall + 3 others (Sep 2) ✓
- Blog: 2 new pages published this week (124 total, +2 from 122) ✓
- AI security roundup draft `drafts/ai-security-roundup-2026-09-04.md` generated Friday Sep 4 ✓
- Comparisons regenerated Sep 1, 2026 (now "Last updated: September 1, 2026" ✓)
- Sitemap/llms.txt reconciled daily Aug 31–Sep 7 ✓
- appsec-review.md dated Sep 5; fresh KEV data updated Sep 7 ✓

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 386 (210 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +10 CVE vs last week (376)
- Blog pages: 124 (was 122, +2 ✓)
- Sitemap entries: 665 (was 653, +12 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html only — April 2, 2026 — 158 days, P1 open **13 weeks**)
- Pages missing from llms.txt: 0 ✓
- Cache-bust drift count: 0 (no CSS/JS modified this week ✓)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,331 (unchanged; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING 899/1699, 1299/2499, 1699/3499 cents ✓; webhook HMAC signing confirmed ✓)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)
- Certs last updated: August 2, 2026 (36 days — below 90-day threshold ✓) · Comparisons: September 1, 2026 (6 days ✓) · Roadmaps: March 30, 2026 (161 days — P2 open)

---

## 2026-08-31 — Weekly Tech-Debt Audit

**Headline:** Pipeline healthy — 11 CVEs published (200 total milestone), 2 blog posts published, comparisons regenerated Aug 25; `data/appsec-review.md` current today; all 8 prior items still open; P1 practice-tests timestamp now **12 weeks unresolved** at 151 days.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-08-31 (today ✓ — pipeline fully healthy, NOT P0)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-08-28.md`): 2026-08-28 (Friday ✓ — draft on schedule)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-08-30T18:14:16 UTC ✓)

**New this week:**
- None. No new P0/P1/P2/P3 findings.
- Notable: 200-CVE milestone hit (11 published this week: Oracle Aug 25 + ownCloud/Linux/JFrog/AjaxPro/Red Hat/Citrix/Microsoft/Gitea × 10 on Aug 28); comparisons freshly regenerated Aug 25 (was Aug 18).

**Still open from prior audits:** 8
1. P1 content — `practice-tests/*.html:1` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` still present (151 days old, **open 12 weeks** — unresolved since June 15 audit) — Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 content — `roadmaps/*.html` (67 pages) — "Last updated: March 30, 2026" — 154 days old — Fix: re-run `python scripts/generate_roadmaps.py` — Effort: XS
3. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Effort: L
4. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:31–45`) and requests (`etsy_to_pinterest.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops (`requirements.txt` check always empty) — Effort: XS
5. P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS` omits `wstg` and `practice-tests` directories; 13+13=26 pages excluded from sitemap.xml entirely — Fix: add `"wstg"` and `"practice-tests"` to CONTENT_DIRS — Effort: XS
6. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each — Effort: S
7. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
8. P3 generator drift — `scripts/generate_sitemap.py:60–95` — GUIDE_PAGES missing `ai-agent-security.html` and `genai-data-security.html` (both exist on disk; open **8 weeks** unresolved since July 13 audit) — Fix: add both filenames to GUIDE_PAGES set — Effort: XS

**Resolved since last audit:**
- 11 CVE pages published: Oracle (Aug 25) · ownCloud, Linux, JFrog, AjaxPro, Red Hat, Citrix, Microsoft, Gitea × 10 (Aug 28) ✓
- Blog: `blog/ai-security-roundup-2026-08-21.html` + `blog/weekly-threat-roundup-2026-08-25.html` published ✓
- AI roundup draft `drafts/ai-security-roundup-2026-08-28.md` generated Friday Aug 28 ✓
- Comparisons regenerated Aug 25 (now "Last updated: August 25, 2026" ✓)
- Sprint kit manifest updated Aug 26 ✓
- Sitemap/llms.txt reconciled daily Aug 25–31 ✓

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 376 (200 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +11 CVE vs last week (365)
- Blog pages: 122 (was 120, +2: ai-security-roundup-2026-08-21.html + weekly-threat-roundup-2026-08-25.html ✓)
- Sitemap entries: 653 (was 640, +13 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html only — April 2, 2026 — 151 days, P1 open **12 weeks**)
- Pages missing from llms.txt: 0 ✓
- Cache-bust drift count: 0 (no CSS/JS modified this week ✓)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,331 (unchanged; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING 899/1699, 1299/2499, 1699/3499 cents ✓; webhook HMAC signing confirmed at line 717 ✓)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)
- Certs last updated: August 2, 2026 (29 days — note: prior audit Aug 24 stated "August 18" in error; all 66 cert HTML pages show Aug 2) · Comparisons: August 25, 2026 (6 days ✓) · Roadmaps: March 30, 2026 (154 days — P2 open)

---

## 2026-08-24 — Weekly Tech-Debt Audit

**Headline:** Pipeline healthy — 9 CVEs published (189 total), 2 blog posts published (ai-security-roundup-2026-08-14 + weekly-threat-roundup-2026-08-18), AI roundup draft 2026-08-21 on track; `data/appsec-review.md` 2 days old (pending_review.json last_checked Aug 23 with 0 pending — idle not stalled); XSS playground security fix landed; all 8 prior items still open; P1 practice-tests timestamp now **11 weeks unresolved** at 144 days.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-08-22 (2 days old — `pending_review.json` last_checked: 2026-08-23T15:11 UTC with total_pending: 0; KEV daily fetch running; pipeline idle not stalled — NOT P0 per established precedent)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-08-21.md`): 2026-08-21 (Friday ✓ — draft; blog HTML publication scheduled Tuesday Aug 26 per `publish-blog.yml` cron `0 14 * * 2` ✓)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-08-23T15:11:29 UTC ✓)

**New this week:**
- None. No new P0/P1/P2/P3 findings.
- Notable: `fdab3ac Fix live XSS bypass on xss-playground.html vulnerable-preview demo` — security fix landed ✓

**Still open from prior audits:** 8
1. P1 content — `practice-tests/*.html:1` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` still present (144 days old, **open 11 weeks** — unresolved since June 15 audit) — Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 content — `roadmaps/*.html` (67 pages) — "Last updated: March 30, 2026" — 147 days old — Fix: re-run `python scripts/generate_roadmaps.py` — Effort: XS
3. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Effort: L
4. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:31–45`) and requests (`etsy_to_pinterest.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops (`requirements.txt` check always empty) — Effort: XS
5. P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS` omits `wstg` and `practice-tests` directories; 13+13=26 pages excluded from sitemap.xml entirely — Fix: add `"wstg"` and `"practice-tests"` to CONTENT_DIRS — Effort: XS
6. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each — Effort: S
7. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
8. P3 generator drift — `scripts/generate_sitemap.py:60–76` — GUIDE_PAGES missing `ai-agent-security.html` and `genai-data-security.html` (both exist on disk; open **7 weeks** unresolved since July 13 audit) — Fix: add both filenames to GUIDE_PAGES set — Effort: XS

**Resolved since last audit:**
- `blog/ai-security-roundup-2026-08-14.html` published (from Aug 14 draft via commit `c03d884`) ✓
- `blog/weekly-threat-roundup-2026-08-18.html` published ✓
- Comparisons re-generated Aug 18, 2026 (was Aug 11) ✓
- 9 CVE pages published: Ray-Project Ray (CVE-2026-?) · Microsoft/Broadcom/Apple (4x, Aug 19) · MLflow (Aug 20) · TrueConf (2x, Aug 21) · Synacor Zimbra (CVE-2026-73570, Aug 22) ✓

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 365 (189 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +9 CVE vs last week (356)
- Blog pages: 120 (was 118, +2: ai-security-roundup-2026-08-14.html + weekly-threat-roundup-2026-08-18.html ✓)
- Sitemap entries: 640 (was 629, +11 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html only — April 2, 2026 — 144 days, P1 open **11 weeks**)
- Pages missing from llms.txt: 0 ✓
- Cache-bust drift count: 0 (no CSS/JS modified this week ✓)
- Scripts >500 LOC: 14 (unchanged; no CSS/JS version bumps needed)
- Store worker LOC: 1,331 (unchanged; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; webhook HMAC signing confirmed at line 250 ✓)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)
- Certs last updated: August 18, 2026 (6 days ✓) · Comparisons: August 18, 2026 (6 days ✓) · Roadmaps: March 30, 2026 (147 days — P2 open)

---

## 2026-08-17 — Weekly Tech-Debt Audit

**Headline:** Pipeline healthy — 3 CVEs published (180 total), 2 blog posts published (ai-security-roundup-2026-08-07 + weekly-threat-roundup-2026-08-11), AI roundup draft on track; `data/appsec-review.md` 5 days old (same idle-not-stalled pattern; NOT hard P0 per established precedent); all 8 prior items still open; P1 practice-tests timestamp now **10 weeks unresolved** at 137 days.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-08-12 (5 days old — longest idle gap recorded; `pending_review.json` `last_checked: 2026-08-16T15:10 UTC` with `total_pending: 0` confirms KEV daily fetch IS running; "Update KEV last checked timestamp" commits Aug 12–16 present; no CVEs pending publication, so publish step idle — NOT hard P0 per established precedent; ⚠️ trend: 2-day Aug 3 → 4-day Aug 10 → 5-day Aug 17, watch next week)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-08-14.md`): 2026-08-14 (Friday ✓ — unpublished draft; blog HTML publication scheduled Tuesday Aug 19 per `publish-blog.yml` cron `0 14 * * 2` ✓)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-08-16T15:10:50 UTC ✓)

**New this week:**
- None. No new P0/P1/P2/P3 findings beyond those already tracked.

**Still open from prior audits:** 8
1. P1 content — `practice-tests/*.html:1` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` still present (137 days old, **open 10 weeks** — unresolved since June 15 audit) — Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 content — `roadmaps/*.html` (67 pages) — "Last updated: March 30, 2026" — 140 days old — Fix: re-run `python scripts/generate_roadmaps.py` — Effort: XS
3. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Effort: L
4. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:31–45`) and requests (`etsy_to_pinterest.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops (`requirements.txt` check on line 56 always empty) — Effort: XS
5. P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS` omits `wstg` and `practice-tests` directories; 13+13=26 pages excluded from sitemap.xml entirely — Fix: add `"wstg"` and `"practice-tests"` to CONTENT_DIRS — Effort: XS
6. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each — Effort: S
7. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
8. P3 generator drift — `scripts/generate_sitemap.py:60–95` — GUIDE_PAGES missing `ai-agent-security.html` and `genai-data-security.html` (both exist on disk; open **6 weeks** unresolved since July 13 audit) — Fix: add both filenames to GUIDE_PAGES set — Effort: XS

**Resolved since last audit:**
- 3 CVE pages published: Cisco (CVE-2008-4128) · Microsoft (CVE-2008-4250) · Metabase (CVE-2008-0015) — commit `c483371` Aug 12 ✓
- Blog: `blog/ai-security-roundup-2026-08-07.html` + `blog/weekly-threat-roundup-2026-08-11.html` published ✓
- AI roundup draft `drafts/ai-security-roundup-2026-08-14.md` generated Aug 14 (Friday ✓) via commit `f145297` — blog HTML pending Aug 19 publish cycle ✓
- Sitemap/llms.txt reconciled daily Aug 11–17; llms.txt updated Aug 16 (commit `e851f95`) ✓

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 356 (180 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +3 CVE vs last week (353)
- Blog pages: 118 (was 116, +2: ai-security-roundup-2026-08-07.html + weekly-threat-roundup-2026-08-11.html ✓)
- Sitemap entries: 629 (was 624, +5 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html only — April 2, 2026 — 137 days, P1 open **10 weeks**)
- Pages missing from llms.txt: 0 ✓
- Cache-bust drift count: 0 (no CSS/JS modified this week ✓)
- Scripts >500 LOC: 14 (unchanged; `STYLE_CSS_VERSION=8`, `QUIZ_CSS_VERSION=3`, `COMPARISON_CSS_VERSION=3` — no bumps needed)
- Store worker LOC: 1,331 (unchanged; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING 899/1699, 1299/2499, 1699/3499 cents ✓; webhook HMAC signing confirmed at line 694 ✓)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)
- certs Last updated: August 2, 2026 (15 days ✓) · comparisons Last updated: August 11, 2026 (6 days ✓) · roadmaps: March 30, 2026 (140 days — P2 open)

---

## 2026-08-10 — Weekly Tech-Debt Audit

**Headline:** Pipeline healthy — 6 CVEs published (177 total), 2 blog posts published (ai-security-roundup-2026-07-31 + weekly-threat-roundup-2026-08-04); no new material findings; all 8 prior items remain open; P1 practice-tests timestamp now 9 weeks unresolved at 130 days.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-08-08 (2 days old — at threshold; `pending_review.json` `last_checked: 2026-08-09T15:20 UTC` with `total_pending: 0` confirms KEV daily fetch IS running; "Update KEV last checked timestamp" commit Aug 9 present; pipeline idle not stalled ✓ NOT P0 — same weekend-quiet pattern as prior audits)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-08-07.md`): 2026-08-07 (Thursday — draft only, no .published suffix; scheduled blog publish Tuesday Aug 12 per `publish-blog.yml` cron `0 14 * * 2` ✓)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-08-09T15:20:09 UTC ✓)

**New this week:**
- None. No new P0/P1/P2/P3 findings.

**Still open from prior audits:** 8
1. P1 content — `practice-tests/*.html:1` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` still present (130 days old, open **9 weeks** — unresolved since June 22 audit) — Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 content — `roadmaps/*.html` (67 pages) — "Last updated: March 30, 2026" — 133 days old (unresolved since July 20 audit) — Fix: re-run `python scripts/generate_roadmaps.py` — Effort: XS
3. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Effort: L
4. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:33–45`) and requests (`etsy_to_pinterest.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Effort: XS
5. P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS = ["blog", "certs", "comparisons", "roadmaps", "cve", "store"]` omits `wstg` and `practice-tests` directories; 13+13=26 pages excluded from sitemap.xml entirely — Fix: add `"wstg"` and `"practice-tests"` to CONTENT_DIRS — Effort: XS
6. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each — Effort: S
7. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
8. P3 generator drift — `scripts/generate_sitemap.py:60–95` — GUIDE_PAGES missing `ai-agent-security.html` and `genai-data-security.html` (both exist on disk; open **5 weeks** unresolved since July 13 audit) — Fix: add both filenames to the GUIDE_PAGES set — Effort: XS

**Resolved since last audit:**
- 6 CVE pages published: N-able N-central (Aug 4) · N-able/Apache/IBM Langflow (Aug 5) · JetBrains TeamCity (Aug 7) · Progress LoadMaster (Aug 8) ✓
- Blog: `blog/ai-security-roundup-2026-07-31.html` + `blog/weekly-threat-roundup-2026-08-04.html` published via Aug 5 Tuesday cycle ✓
- Sitemap/llms.txt reconciled daily Aug 4–10 ✓

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 353 (177 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +6 CVE vs last week (347)
- Blog pages: 116 (was 114, +2: ai-security-roundup-2026-07-31.html + weekly-threat-roundup-2026-08-04.html ✓)
- Sitemap entries: 624 (was 616, +8 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html only — April 2, 2026 — 130 days, P1 open 9 weeks)
- Pages missing from llms.txt: 0 ✓
- Cache-bust drift count: 0 (no CSS/JS modified this week ✓)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,331 (unchanged; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING 899/1699, 1299/2499, 1699/3499 cents ✓; webhook HMAC signing confirmed ✓)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)

---

## 2026-08-03 — Weekly Tech-Debt Audit

**Headline:** Pipeline healthy — 3 CVEs published (171 total), cert pages regenerated Aug 2 (P2 resolved), worker grew +180 LOC for quiz-analytics + classifier-feedback routes (commented, auth in place); P1 practice-tests timestamp now 7 weeks unresolved at 124 days; 8 items still open.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-07-30 (4 days old — triggers >2-day P0 rule; mitigating: `pending_review.json` `last_checked: 2026-08-02T15:52 UTC` with `total_pending: 0`; "Update KEV last checked timestamp" commits Aug 1 + Aug 2 confirm daily fetch running; pipeline idle not stalled ✓ NOT hard P0 — same pattern as July 6 and July 20 audits)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-07-31.md`): 2026-07-31 (draft only, no .published suffix — publishes Tuesday Aug 5 per `publish-blog.yml` cron `0 14 * * 2` ✓)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-08-02T15:52:06 UTC ✓)

**New this week:**
- P2 worker growth — `store/cloudflare-worker.js` — LOC grew from 1,151 to 1,331 (+180 lines, 16%) via commit `9c68678` (Aug 1): added `/quiz-analytics` (ADMIN_KEY-protected) and `/classifier-feedback` (rate-limited 10/min/IP) D1 routes. New code paths have section-header comments. `classifier_feedback` table already in `store/migrations/0002_quiz_feedback.sql` ✓. PRICING unchanged (599/1599 cents). No new D1 migrations needed. Effort: monitor growth trajectory — Effort: XS

**Still open from prior audits:** 8
1. P1 content — `practice-tests/*.html:1` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` still present (124 days old, open **7 weeks** — unresolved since June 15 audit) — Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 content — `roadmaps/*.html` (67 pages) — "Last updated: March 30, 2026" — 157 days old (cert pages were fixed Aug 2 but roadmaps were not regenerated) — Fix: re-run `python scripts/generate_roadmaps.py` — Effort: XS
3. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Effort: L
4. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py`) and requests (`etsy_to_pinterest.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Effort: XS
5. P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS = ["blog", "certs", "comparisons", "roadmaps", "cve", "store"]` omits `wstg` and `practice-tests` directories; 13+13=26 pages excluded from sitemap.xml entirely — Fix: add `"wstg"` and `"practice-tests"` to CONTENT_DIRS — Effort: XS
6. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each — Effort: S
7. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
8. P3 generator drift — `scripts/generate_sitemap.py:60–95` — GUIDE_PAGES missing `ai-agent-security.html` and `genai-data-security.html` (both exist on disk; `ai-agent-security-threats.html` was added but is a distinct third page); open **4 weeks** unresolved — Fix: add both filenames to the GUIDE_PAGES set — Effort: XS

**Resolved since last audit:**
- P2 content — `certs/*.html` (66 pages) — "Last updated: August 2, 2026" after commit `e4f3721` (Aug 2); also fixed ISACA member/non-member pricing bug ✓
- 3 CVE pages published: Arista (July 28) · Fortinet (July 28) · Cisco (July 30) ✓
- Blog: `blog/ai-security-roundup-2026-07-24.html` + `blog/weekly-threat-roundup-2026-07-28.html` published ✓
- Store worker: `/quiz-analytics` + `/classifier-feedback` D1 routes implemented (commit `9c68678`, Aug 1) — `analytics.html` and `vuln-classifier.html` 404s resolved ✓
- Sitemap/llms.txt reconciled Aug 1–2 ✓

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 347 (171 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +3 CVE vs last week (344)
- Blog pages: 114 (was 112, +2: ai-security-roundup-2026-07-24.html + weekly-threat-roundup-2026-07-28.html ✓)
- Sitemap entries: 616 (was 611, +5 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html only — April 2, 2026 — 124 days, P1 open 7 weeks)
- Pages missing from llms.txt: 0 (171 CVE ✓ · 114 blog ✓ · 66 cert ✓ · 43 comp ✓ · 67 roadmaps ✓)
- Cache-bust drift count: 0 (no CSS/JS modified this week ✓)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,331 (+180 vs last week 1,151; new /quiz-analytics + /classifier-feedback routes; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING 899/1699, 1299/2499, 1699/3499 cents ✓)
- D1 migrations: 2 (unchanged — classifier_feedback table already in 0002_quiz_feedback.sql ✓)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)

---

## 2026-07-27 — Weekly Tech-Debt Audit

**Headline:** Pipeline healthy — 6 CVEs published this week (168 total), AI roundup on schedule; one new P2 (wstg/ and practice-tests/ absent from `CONTENT_DIRS` in generate_sitemap.py — 26 pages missing from sitemap.xml); 8 items still open; P1 practice-tests timestamp now 6 weeks unresolved.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-07-25 (file modified — exactly 2 days, at threshold; content date 2026-07-23; 2 CVEs published July 24 ✓; `pending_review.json` `last_checked: 2026-07-26T15:53 UTC` with `total_pending: 0` ✓; HEALTHY)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-07-24.md`): 2026-07-24 (draft committed July 25; blog HTML scheduled for Tuesday July 28 per `publish-blog.yml` cron `0 14 * * 2` ✓)
- `data/pending_review.json` pending count: 0 ✓

**New this week:**
- P2 SEO — `scripts/generate_sitemap.py:25` — `CONTENT_DIRS = ["blog", "certs", "comparisons", "roadmaps", "cve", "store"]` omits `wstg` and `practice-tests` directories; 13+13=26 pages excluded from sitemap.xml entirely — Fix: add `"wstg"` and `"practice-tests"` to CONTENT_DIRS (priority 0.7/monthly for both) and re-run reconcile — Effort: XS

**Still open from prior audits:** 8
1. P1 content — `practice-tests/*.html:352` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` — 116 days old, open **6 weeks** (unresolved since June 15 audit) — Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 content — `certs/*.html` (66 pages) — "Last updated: March 31, 2026" — 118 days old (new last week) — Fix: re-run `python scripts/generate_cert_pages.py` — Effort: XS
3. P2 content — `roadmaps/*.html` (67 pages) — "Last updated: March 30, 2026" — 119 days old (new last week) — Fix: re-run `python scripts/generate_roadmaps.py` — Effort: XS
4. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Effort: L
5. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py`) and requests (`etsy_to_pinterest.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Effort: XS
6. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each — Effort: S
7. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Effort: XS
8. P3 generator drift — `scripts/generate_sitemap.py:72` — GUIDE_PAGES missing `ai-agent-security.html` and `genai-data-security.html` (open 3 weeks) — Effort: XS

**Resolved since last audit:**
- 6 CVE pages published: WordPress, Langflow, DD-WRT (July 22) + Check Point, Microsoft SharePoint (July 24) ✓
- `blog/weekly-threat-roundup-2026-07-21.html` published ✓
- `blog/ai-security-roundup-2026-07-17.html` published (was draft-only as of July 20 audit) ✓
- Sitemap/llms.txt reconciled daily July 21–26 ✓

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 344 (168 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +6 CVE vs last week (338)
- Blog pages: 112 (was 110, +2 ✓; ai-security-roundup-2026-07-24.md draft — publishes Tuesday July 28)
- Sitemap entries: 611 (was 603, +8 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html only — April 2, 2026 — 116 days, P1 open 6 weeks)
- Pages missing from llms.txt: 0 (llms.txt page counts verified against disk: 168 CVE · 66 cert · 43 comp · 67 roadmaps · 112 blog ✓)
- Cache-bust drift count: 0 (no CSS/JS modified this week ✓)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,151 (unchanged; HMAC webhook signing confirmed ✓; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING 899/1699, 1299/2499, 1699/3499 cents ✓)
- D1 migrations: 2 (unchanged — 0001_error_log, 0002_quiz_feedback)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)

---

## 2026-07-20 — Weekly Tech-Debt Audit

**Headline:** Active CVE week — 10 new CVE pages (162 total, highest single-week gain in audit history); pipeline healthy with weekend-quiet pattern; 2 new blog posts published (ai-security-roundup-2026-07-10 + weekly-threat-roundup-2026-07-14); 2 new P2 findings: cert pages (66) and roadmap pages (67) both >110 days stale — never previously caught; P1 practice-tests timestamp now open 5 weeks with no fix.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-07-17 (content date — 3 days old; `pending_review.json` `last_checked: 2026-07-19T15:44:32 UTC` with `total_pending: 0`; 10 CVEs published July 14–17; weekend-quiet pattern — pipeline healthy ✓ NOT P0)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-07-17.md`): 2026-07-17 (draft only, no .published suffix — appears to be a manual/advance trigger since July 17 is Thursday; scheduled blog publish Tuesday July 22 per publish-blog.yml cron `0 14 * * 2` ✓)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-07-19T15:44:32 UTC ✓)

**New this week:**
- P2 content — `certs/*.html:140` (66 pages) — "Last updated: March 31, 2026" — 111 days old, exceeds the 90-day auto-regeneration threshold; never flagged in prior audits (was exactly at threshold June 29; missed July 6 and July 13 — first time captured here) — Fix: re-run `python scripts/generate_cert_pages.py` and commit; consider adding cert-page regeneration to Tuesday publish-blog.yml — Effort: XS (one-off run) / S (automate in pipeline)
- P2 content — `roadmaps/*.html:137` (67 pages) — "Last updated: March 30, 2026" — 112 days old, same threshold breach; comparisons pages are fresh (July 14 ✓) but roadmaps/certs not — Fix: re-run `python scripts/generate_roadmaps.py` and commit — Effort: XS

**Still open from prior audits:** 6
1. P1 content — `practice-tests/*.html:352` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` still present (109 days old, open **5 weeks**). Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Effort: L
3. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Effort: XS
4. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Effort: S
5. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules uncodified in-repo — Effort: XS
6. P3 generator drift — `scripts/generate_sitemap.py:72` — GUIDE_PAGES missing `ai-agent-security.html` and `genai-data-security.html` (both present in `generate_llms_txt.py:154`); these pages get sitemap priority 0.7 instead of 0.8 — open 1 week, unresolved — Effort: XS

**Resolved since last audit:**
- ai-security-roundup-2026-07-10.html published to blog/ (was draft only as of July 13 audit ✓)
- weekly-threat-roundup-2026-07-14.html published to blog/ ✓
- 10 new CVE pages published July 14–17: Cisco (July 14) · 4× Microsoft/SonicWall (July 15) · Oracle + KNX Association (July 16) · 3× Microsoft/Fortinet (July 17) ✓
- sitemap/llms.txt reconciled daily July 14–20 ✓

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 338 (162 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +10 CVE vs last week (328)
- Blog pages: 110 (was 108, +2: ai-security-roundup-2026-07-10.html + weekly-threat-roundup-2026-07-14.html)
- Sitemap entries: 603 (was 591, +12 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html only — April 2, 2026 — 109 days, P1 open 5 weeks)
- Pages missing from llms.txt: 0 (llms.txt counts match on-disk: 162 CVE · 66 cert · 43 comp · 67 roadmaps · 110 blog ✓)
- Cache-bust drift count: 0 (no CSS/JS modified this week ✓)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,151 (unchanged; `verifyStripeSignature` HMAC at line 659 confirmed ✓; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING 899/1699, 1299/2499, 1699/3499 cents ✓)
- D1 migrations: 2 (0001_error_log, 0002_quiz_feedback — no new tables)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)

---

## 2026-07-13 — Weekly Tech-Debt Audit

**Headline:** Healthy pipeline week — 6 new CVE pages (152 total), 2 blog posts published (weekly-threat-roundup-07-07.html, ai-security-roundup-07-03.html); appsec-review.md content date is July 11 (exactly 2 days, pipeline confirmed healthy: KEV last_checked July 12, 6 CVEs published July 8–11); growth-review label P2 from last audit confirmed resolved; one new P3 (generate_sitemap.py GUIDE_PAGES missing 2 AI guide pages); 5 prior items still open.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-07-11 (content date — exactly 2 days old; file modified today 2026-07-13T14:03 UTC; `pending_review.json` `last_checked: 2026-07-12T15:48 UTC` with `total_pending: 0`; 4 CVEs published July 8, 2 CVEs published July 11 — pipeline healthy ✓)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-07-10.md`): 2026-07-10 (draft only, no .published suffix; scheduled blog publish Tuesday July 14 per publish-blog.yml cron `0 14 * * 2` ✓)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-07-12T15:48:40 UTC ✓)

**New this week:**
- P3 generator drift — `scripts/generate_sitemap.py` — GUIDE_PAGES set is missing `ai-agent-security.html` and `genai-data-security.html` (both present in `scripts/generate_llms_txt.py` GUIDE_PAGES). Pages still surface in sitemap at priority 0.7 ("Other Pages") instead of 0.8 ("Security Guides"). No crawl-blocking impact; inconsistency between generators may cause priority downgrade for two key AI-guide pages. Fix: add both filenames to GUIDE_PAGES in `generate_sitemap.py` (~line 76) — Effort: XS

**Still open from prior audits:** 5
1. P1 content — `practice-tests/*.html:352` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` still present on all 13 practice-test hub pages (102 days old). Open 4 weeks. Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Refactor candidates — Effort: L
3. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py`) are undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Create `requirements.txt` with pinned versions; add install step to CI — Effort: XS
4. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each silent except — Effort: S
5. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Create `CLAUDE.md` — Effort: XS

**Resolved since last audit:** 1 item — P2 workflow `.github/workflows/growth-review.yml` — `growth-review` GitHub label confirmed present (id: LA_kwDOQ3BCDs8AAAACqIb7Fw, color: #0E8A16) — workflow will no longer fail on `gh issue create --label "growth-review"` ✓. Also: 6 CVE pages published (July 8: JoomShaper, Langflow, Joomlack, Adobe; July 11: Balbooa, iCagenda). Weekly threat roundup (July 7) and AI Security Roundup (July 3) blog HTML both published. Reconcile-sitemap.yml ran daily July 7–12 keeping sitemap/llms current.

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 328 (152 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +6 CVE vs last week (322)
- Blog pages: 108 (was 106, +2: weekly-threat-roundup-2026-07-07.html + ai-security-roundup-2026-07-03.html)
- Sitemap entries: 591 (was 583, +8 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html only — 102 days old, P1 open 4 weeks)
- Pages missing from llms.txt: 0 (knowledge-gaps.html and vuln-classifier.html intentionally in generate_sitemap.py EXCLUDE_FILES ✓)
- Cache-bust drift count: 0 (no CSS/JS modified this week ✓)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,151 (unchanged; `verifyStripeSignature` webhook HMAC at line 703 confirmed ✓; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING 899/1699, 1299/2499, 1699/3499 cents ✓)
- D1 migrations: 2 (0001_error_log, 0002_quiz_feedback — no new tables)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)

---

## 2026-07-06 — Weekly Tech-Debt Audit

**Headline:** Steady pipeline week — 2 new CVE pages (146 total), 2 new blog posts published; AI Security Roundup 2026-07-03 drafted Thursday (publishes Tuesday per schedule ✓); new growth-review.yml workflow needs `growth-review` GitHub label pre-created or it will fail on first run (P2); appsec-review.md at July 2 (4 days, P0-watch 3rd consecutive week, July 4 US federal holiday context mitigates); 5 prior items all still open.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-07-02 (content date — 4 days old, triggers >2-day P0 rule; `pending_review.json` `last_checked: 2026-07-05T15:59:42 UTC` with `total_pending: 0` confirms KEV daily fetch IS running; "Update KEV last checked timestamp" commits July 3, 4, 5 all present; July 4 US federal holiday — CISA published no new KEV entries July 3–5; pipeline idle not stalled ✓)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-07-03.md`): 2026-07-03 (Thursday — on schedule ✓; HTML publish pending Tuesday July 8 per publish-blog.yml schedule)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-07-05T15:59:42 UTC ✓)

**New this week:**
- P2 workflow — `.github/workflows/growth-review.yml:56` — New workflow added 2026-07-04 (commit d9c9717) creates GitHub issues with `--label "growth-review"`. GitHub's `gh issue create` requires the label to pre-exist in the repo; if the label is absent, the step fails. No label-creation guard is present. Scheduled to run Mondays at 17:00 UTC — first run may be today. Fix: add `gh label create "growth-review" --color "0E8A16" --force` as a step before the issue create/edit block — Effort: XS
- P0-watch pipeline — `data/appsec-review.md` — Content date 2026-07-02 (4 days old, strictly triggers >2-day P0 rule, 3rd consecutive week flagged). Mitigating evidence: `pending_review.json` `last_checked: 2026-07-05` with `total_pending: 0`; daily KEV-fetch "Update KEV last checked timestamp" commits July 3 (4c60b6d), July 4 (1f17929), July 5 (904a4df); July 4 US federal holiday explains CISA gap. Assessment: holiday quiet period, pipeline NOT stalled. No GitHub issue created this cycle. Monitor: if no new CVE published by Tuesday 2026-07-08 EOD, escalate to hard P0 and file issue — Effort: monitor only

**Still open from prior audits:** 5
1. P1 content — `practice-tests/*.html:466` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` still present on all 13 practice-test hub pages. Open 3 weeks. Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Refactor candidates — Effort: L
3. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:33–45`) undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Create `requirements.txt` with pinned versions; add install step to CI — Effort: XS
4. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each silent except — Effort: S
5. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules uncodified in-repo — Create `CLAUDE.md` — Effort: XS

**Resolved since last audit:** None. 2 CVE pages published this week: CVE-2026-45659 (Microsoft SharePoint, July 2). AI Security Roundup 2026-07-03 drafted and blog/weekly-threat-roundup-2026-06-30.html published. Reconcile-sitemap.yml ran July 3, 4, 5, 6 keeping llms.txt/sitemap current.

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 322 (146 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +2 CVE vs last week (320)
- Blog pages: 106 (was 104, +2: ai-security-roundup-2026-06-26.html + weekly-threat-roundup-2026-06-30.html)
- Sitemap entries: 583 (was 579, +4 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html only — unchanged, P1 open 3 weeks)
- Pages missing from llms.txt: 0 (counts match on-disk ✓ — llms.txt updated to 146 CVE, 106 blog)
- Cache-bust drift count: 0 (no CSS/JS modified this week ✓)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,151 (unchanged; `verifyStripeSignature` webhook HMAC at line 703 confirmed ✓; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING 899/1699, 1299/2499, 1699/3499 cents ✓)
- D1 migrations: 2 (0001_error_log, 0002_quiz_feedback — no new tables)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)

---

## 2026-06-29 — Weekly Tech-Debt Audit

**Headline:** Quiet positive week — CVE pipeline active (6 new pages since last audit: 4 on June 24, 2 on June 26), KEV daily checks confirmed June 27 and June 28 with 0 pending, Friday AI roundup published June 26 on schedule, llms.txt/sitemap fully in sync; appsec-review.md content date is June 26 (3 days old, same weekend-quiet pattern as June 22 audit); no new material findings; 5 prior items all still open.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-06-26 (content date — 3 days old, triggers >2-day rule; mitigated: "Update KEV last checked timestamp" commits 2026-06-27 and 2026-06-28 confirm pipeline running daily; `pending_review.json` `last_checked: 2026-06-28T16:01:52 UTC` with `total_pending: 0` ✓; pipeline idle not stalled — weekend/Monday quiet period)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-06-26.md`): 2026-06-26 (Friday — on schedule ✓)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-06-28T16:01:52 UTC ✓)

**New this week:**
- P0-watch pipeline — `data/appsec-review.md` — Content date 2026-06-26 (3 days old, strictly triggers >2-day P0 rule). Mitigating evidence: KEV pipeline ran 2026-06-27 and 2026-06-28 (git: "Update KEV last checked timestamp"); `pending_review.json` last_checked=2026-06-28T16:01 with total_pending=0; CVE pipeline was active June 24 (4 CVEs: Lantronix, Ubiquiti ×3) and June 26 (2 CVEs: PTC, Cisco). Assessment: weekend quiet, not stalled. No GitHub issue created. Monitor: if no new CVE published by Tuesday 2026-07-01 EOD, escalate to hard P0. — Effort: monitor only

**Still open from prior audits:** 5
1. P1 content — `practice-tests/*.html:466` (13 pages) — `<p class="pt-timestamp">Last updated: April 2, 2026</p>` still present on all 13 practice-test hub pages. Open since June 22 audit. Fix: remove timestamp block from `scripts/generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Refactor candidates — Effort: L
3. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:33–45`) are undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Create `requirements.txt` with pinned versions; add install step to CI — Effort: XS
4. P3 hygiene — `scripts/` (9 instances across 8 scripts) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each silent except — Effort: S
5. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Create `CLAUDE.md` — Effort: XS

**Resolved since last audit:** None. CVE pipeline published 6 pages this week (June 24: Lantronix + 3×Ubiquiti; June 26: PTC + Cisco). All reconcile-sitemap.yml commits current.

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 320 (144 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +6 CVE vs last week (314)
- Blog pages: 104 (was 103, +1)
- Sitemap entries: 579 (was 572, +7 ✓)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html only — unchanged)
- Pages missing from llms.txt: 0 (all counts match on-disk ✓)
- Cache-bust drift count: 0 (no CSS/JS modified in last 7 days ✓)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,151 (unchanged; `verifyStripeSignature` webhook HMAC at line 703 confirmed; PRICING 599/1599 cents ↔ $5.99/$15.99 frontend ✓; CP_PRICING 899/1699, 1299/2499, 1699/3499 cents ↔ CAREER_PATH_PRICING $8.99/$16.99, $12.99/$24.99, $16.99/$34.99 ✓)
- D1 migrations: 2 (0001_error_log, 0002_quiz_feedback — no new tables)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (unchanged)

---

## 2026-06-22 — Weekly Tech-Debt Audit

**Headline:** Strong resolution week — prior P0 (sitemap/llms.txt drift) and 3 other high-priority items fully closed; sitemap now clean (572 entries, 0 dupes, all blog+CVE counts match on-disk); one P0-watch: `appsec-review.md` content date is June 19 (3 days, triggers rule) but KEV pipeline confirmed healthy June 21 with 0 pending — contextually benign weekend quiet period, not a stall; 13 practice-test hub pages still carry evergreen timestamp from April 2.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-06-19 (content date — 3 days old, triggers P0 rule; `pending_review.json` `last_checked: 2026-06-21T16:24 UTC` with `total_pending: 0` confirms KEV daily fetch IS running; last CVE published June 19 (Splunk); no new KEV entries from CISA over the weekend — pipeline idle, not stalled ✓)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-06-19.md`): 2026-06-19 (Friday — normal ✓; next due 2026-06-26)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-06-21T16:24:28 UTC ✓)

**New this week:**
- P0-watch pipeline — `data/appsec-review.md` — Content date 2026-06-19 (3 days old, strictly triggers >2-day P0 rule). Mitigating evidence: `pending_review.json` `last_checked` is 2026-06-21 with `total_pending: 0`; daily KEV-fetch commits ("Update KEV last checked timestamp") present for June 20 and June 21; no new CISA KEV entries published over the June 19–22 weekend. Assessment: rule triggered but pipeline NOT stalled — weekend quiet period. No GitHub issue created this cycle. If `appsec-review.md` remains at June 19 by Tuesday June 24 EOD, escalate to hard P0 and file issue. — Effort: monitor only
- P1 content — `practice-tests/*.html` (13 files, e.g. `practice-tests/comptia.html:466`) — All 13 practice-test hub pages still carry `<p class="pt-timestamp">Last updated: April 2, 2026</p>`. The June 21 fix (`f4f6d63`) removed timestamps from the 47 quiz-root pages but did NOT regenerate the practice-test hub templates. These are evergreen hub pages — timestamps violate CLAUDE.md rule and mislead visitors. Fix: remove `pt-timestamp` block from `scripts/generate_practice_test_pages.py` template; re-run generator — Effort: XS

**Still open from prior audits:** 5
1. P1 content — `practice-tests/*.html:466` (13 pages) — "Last updated: April 2, 2026" still present on all 13 practice-test hub pages; quiz-root pages fixed June 21 but hub template not updated — Remove timestamp from `generate_practice_test_pages.py` template; re-run — Effort: XS
2. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 627 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Refactor candidates — Effort: L
3. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:33–45`) are undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Create `requirements.txt` with pinned versions; add install step to CI — Effort: XS
4. P3 hygiene — `scripts/` (9 instances across 8 scripts, +1 new: `health_check.py:127`) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`, `health_check.py:127` — Add `logging.exception()` before each silent except — Effort: S
5. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules (evergreen-page timestamp ban, cache-bust policy, pipeline health thresholds) uncodified in-repo — Create `CLAUDE.md` — Effort: XS

**Resolved since last audit:**
- ✅ P0 pipeline/llms — Sitemap/llms.txt drift: `fd41592` (June 15) wired `generate_sitemap.py` into publish workflows; daily `reconcile-sitemap.yml` (added June 21, `155ea65`) now keeps sitemap idempotent. Sitemap now 572 entries, **0 duplicates** (was 92 CVE dupes, 644 total), blog 103/103 match, CVE 138/138 match — fully resolved.
- ✅ P1 cache-bust/JS — `f4f6d63` (June 21): `error-reporter.js?v=1` and `quiz-engine.js?v=1` now on all HTML references — resolved.
- ✅ P2 pipeline — Overlapping sitemap-mutation logic resolved via daily reconcile job (`reconcile-sitemap.yml`) + `generate_sitemap.py` wired into `publish-blog.yml` and `auto-publish-cve.yml` — resolved.
- ✅ P2 content — `ai-agent-security-threats.html` confirmed present in `GUIDE_PAGES` at `scripts/generate_llms_txt.py:154` — resolved.

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 314 (138 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +5 CVE vs last week (309)
- Evergreen pages with timestamps (should be 0): 13 (practice-tests/*.html only; quiz-root pages now 0 ✓)
- Pages missing from llms.txt: 0 (103 blog + 138 CVE both match on-disk ✓)
- Cache-bust drift count: 0 (resolved ✓)
- Sitemap duplicate entries: 0 / total entries: 572 (resolved ✓)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,151 (unchanged; HMAC webhook verification confirmed at `verifyTokenHmac`; pricing cross-check: worker 599/1599 cents vs frontend $5.99/$15.99 — all match ✓)
- Python scripts with bare `except Exception:` without logging: 9 instances / 8 scripts (was 8 instances; `health_check.py:127` added)

---

## 2026-06-15 — Weekly Tech-Debt Audit

**Headline:** Escalating to P0: last week's "12 blog pages missing from sitemap" P1 has worsened to 14 (2 more added this cycle) and `llms-full.txt` now overstates CVE pages 225 vs 133 on disk (was 210/117) — the sitemap/llms.txt drift this audit has flagged at XS effort for three consecutive weeks is now producing a measurably wrong AI/LLM discovery surface; daily CVE and Friday roundup pipelines are healthy; 9 prior items still open, none resolved.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-06-13 (2 days old — at threshold; `pending_review.json` `last_checked` 2026-06-14T16:15 UTC with 0 pending — healthy ✓; 2 CVEs published 2026-06-13: Oracle, Ivanti)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-06-12.md`): 2026-06-12 (Friday — draft present, not yet published; awaiting Tuesday `publish-blog.yml` cycle — normal ✓)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-06-14T16:15:23 UTC ✓)

**New this week:**
- P0 pipeline/llms — `sitemap.xml` + `llms-full.txt` + `.github/workflows/publish-blog.yml:69` — Escalating last week's P1: blog pages missing from sitemap grew from 12 to 14 — this week's Tuesday publish added `blog/ai-security-roundup-2026-06-05.html` and `blog/weekly-threat-roundup-2026-06-09.html` on disk but neither appears in `sitemap.xml` because `publish-blog.yml`'s commit step (`git add blog/ cve/ comparisons/ data/ drafts/ sitemap.xml *.html` — note: `sitemap.xml` is listed but never regenerated/staged with new content since no `generate_sitemap.py`/`update_sitemap.py` step runs before it); compounding the existing CVE dedup drift (92 dupes, sitemap now 644 total/552 unique, was 637/545), `llms-full.txt` now lists 225 CVE entries vs 133 real CVE pages on disk (was 210/117 three weeks ago — drift accelerating ~+15 phantom entries/week); AI crawlers and LLM agents discovering this site via `llms.txt`/`llms-full.txt` now receive a page inventory that is wrong by a wide and growing margin, meeting this audit's P0 "wrong llms.txt" criterion — Fix (unchanged, still XS): add `python3 scripts/generate_sitemap.py` (rebuilt from disk with dedup) before the `git add` in `publish-blog.yml` and `auto-publish-cve.yml`; backfill the 14 missing blog URLs; regenerate `llms-full.txt` — Effort: XS

**Still open from prior audits:** 9
1. P1 cache-bust/JS — `js/error-reporter.js` + `js/quiz-engine.js` — Still no `?v=` cache-bust parameter on 120+ HTML references; Fix: add `?v=1` to all `<script src>` references; update `inject_error_reporter.py:46` and `generate_quiz_pages.py` templates — Effort: S
2. P1 content — `scripts/generate_quiz_pages.py:387` — Evergreen quiz/hub timestamps unchanged at 60 pages (47 quiz root + 13 practice-test hub); root cause: emits `<p>Last updated: {TODAY}</p>` on every regeneration — Remove timestamp block from quiz/practice-test templates; re-run generators — Effort: S
3. P2 content — `scripts/generate_llms_txt.py:154` — `ai-agent-security-threats.html` still absent from `GUIDE_PAGES`; page present on disk, AI crawlers see it under "Other Pages" not "Security Guides" — Add to `GUIDE_PAGES` set; re-run `generate_llms_txt.py` — Effort: XS
4. P2 generator — `scripts/` (14 files >500 LOC, unchanged) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 630 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Refactor candidates — Effort: L
5. P2 hygiene — repo-wide — `requirements.txt` still absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:33–45`) remain undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Create `requirements.txt` with pinned versions; add install step to CI — Effort: XS
6. P2 pipeline — `scripts/generate_sitemap.py` + `scripts/update_sitemap.py` — Overlapping sitemap-mutation logic; no dedup guard; not wired into publish workflows (direct root cause of the new P0 above; fifth consecutive audit with this symptom) — Merge into single `sitemap.py` with `--build`/`--update` modes; wire into all publish workflows — Effort: S
7. P3 hygiene — `scripts/` (8 instances, unchanged) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51` — Add `logging.exception()` before each silent except — Effort: S
8. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules uncodified in-repo — Create `CLAUDE.md` documenting evergreen-page rule, cache-bust policy, pipeline health thresholds — Effort: XS
9. P3 store — `store/cloudflare-worker.js` — PRICING (599/599 cents) and CP_PRICING (2:{899,1699}, 3:{1299,2499}, 4:{1699,3499}) cross-checked against `store/store.js` frontend (5.99/5.99, 8.99/16.99, 12.99/24.99, 16.99/34.99) — all confirmed matching; webhook HMAC verification confirmed present at `verifyTokenHmac` (line 608); no action needed, retained as a standing check item — Effort: N/A

**Resolved since last audit:** None. CVE pipeline active (+2 pages this week: Oracle, Ivanti, both correctly in sitemap and llms-full.txt); `ai-security-roundup-2026-06-12.md` generated Friday June 12 (publication awaiting Tuesday cycle — normal).

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 309 (133 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +6 vs last week (303)
- Evergreen pages with timestamps (should be 0): 60 (unchanged)
- Pages missing from llms.txt: 14 (blog: `ai-security-roundup-2026-04-24` through `2026-06-05` + `weekly-threat-roundup-2026-04-28` through `2026-06-09`; was 12)
- Cache-bust drift count: 2 JS files unversioned (error-reporter.js, quiz-engine.js; unchanged)
- Sitemap duplicate entries: 92 CVE dupes (644 total / 552 unique; was 92/637 last week) — `llms-full.txt` CVE entries: 225 vs 133 real pages (was 210/117)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,151 (unchanged; webhook HMAC verification confirmed at `verifyTokenHmac`, line 608)
- Python scripts with bare `except:`: 0 / broad `except Exception:` without logging: 8 (unchanged)

---

## 2026-06-08 — Weekly Tech-Debt Audit

**Headline:** New silent P1: 12 published blog pages (6 AI Security Roundups, 6 Weekly Threat Roundups) exist on disk but are absent from `sitemap.xml` and `llms-full.txt` because `publish-blog.yml` never calls `update_sitemap.py` — these pages are invisible to search crawlers and AI discovery; sitemap duplicate CVE drift persists at 92 dupes (637 total entries); pipeline healthy; 9 prior items still open.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-06-06 — at 2-day threshold; `pending_review.json` `last_checked` confirms KEV pipeline ran 2026-06-07T16:05 UTC with 0 new entries — healthy ✓
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-06-05.md`): 2026-06-05 (Friday — draft present, not yet published; awaiting Tuesday `publish-blog.yml` cycle — normal ✓)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-06-07T16:05:24 UTC ✓)

**New this week:**
- P1 content/SEO — `sitemap.xml` + `.github/workflows/publish-blog.yml` — 12 blog pages on disk missing from sitemap: `blog/ai-security-roundup-2026-04-24.html` through `ai-security-roundup-2026-05-29.html` (6 pages) and `blog/weekly-threat-roundup-2026-04-28.html` through `weekly-threat-roundup-2026-06-02.html` (6 pages) all exist on disk but have no `<url>` entry in `sitemap.xml`; `publish-blog.yml` runs `publish_editorial.py` and `generate_threat_roundup.py` to generate HTML but has no `update_sitemap.py` step before its commit; `generate_llms_txt.py` sources counts from sitemap so `llms-full.txt` lists 86 blog pages vs 98 on disk — search crawlers and AI agents cannot discover these 12 content pages; root cause is the same overlapping-sitemap-logic P2 (item #7 below) but manifests as P1 content drag since roundup SEO value decays with time — Fix: add `python3 scripts/update_sitemap.py` (or `generate_sitemap.py`) step to `publish-blog.yml` before the git commit block; then run once manually to backfill the 12 missing URLs — Effort: XS

**Still open from prior audits:** 9
1. P1 cache-bust/JS — `js/error-reporter.js` + `js/quiz-engine.js` — No `?v=` cache-bust parameter on 120+ HTML references (`error-reporter.js` on 50+ pages, `quiz-engine.js` on 70+ quiz pages); Fix: add `?v=1` to all `<script src>` references; update `inject_error_reporter.py:46` and `generate_quiz_pages.py` templates — Effort: S
2. P1 pipeline/sitemap — `sitemap.xml` — CVE duplicate drift persists: 637 total entries, 92 duplicate CVE entries, 1 blank `/cve/` entry (was 97 dupes/632 total last week; CVE dupe count down slightly but total still rising as 5 new CVEs published); `update_sitemap.py` still missing dedup guard — Fix: add dedup check to `update_sitemap.py`; wire `generate_sitemap.py` into `auto-publish-cve.yml` — Effort: XS
3. P1 content — `scripts/generate_quiz_pages.py:387` — Evergreen quiz/hub timestamps (60 pages: 47 quiz root + 13 practice-test hub); root cause: `generate_quiz_pages.py` emits `<p>Last updated: {TODAY}</p>` on every regeneration — Remove timestamp block from quiz and practice-test templates; re-run generators — Effort: S
4. P2 content — `scripts/generate_llms_txt.py:154` — `ai-agent-security-threats.html` absent from `GUIDE_PAGES`; page present on disk but AI crawlers see it under "Other Pages" not "Security Guides" — Add to `GUIDE_PAGES` set; re-run `generate_llms_txt.py` — Effort: XS
5. P2 generator — `scripts/` (14 files >500 LOC) — `generate_guides.py` 2,896 · `generate_sprint_kit.py` 1,991 · `fetch_kev.py` 865 · `etsy_to_pinterest.py` 829 · `entity_extractor.py` 765 · `generate_linkedin_posts.py` 716 · `publish_editorial.py` 707 · `audit_pages.py` 661 · `generate_quiz_pages.py` 630 · `generate_cert_pages.py` 595 · `inject_store_ctas.py` 588 · `generate_practice_test_pages.py` 572 · `generate_roadmaps.py` 517 · `generate_cve_pages.py` 504 — Refactor candidates — Effort: L
6. P2 hygiene — repo-wide — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:33–45`) are undeclared external deps; `security-audit.yml` pip-audit silently no-ops — Create `requirements.txt` with pinned versions; add install step to CI — Effort: XS
7. P2 pipeline — `scripts/generate_sitemap.py` + `scripts/update_sitemap.py` — Overlapping sitemap-mutation logic; no dedup guard; not wired into publish workflows (root cause of items #2 above and new P1 finding) — Merge into single `sitemap.py` with `--build`/`--update` modes; wire into all publish workflows — Effort: S
8. P3 hygiene — `scripts/` (8 instances) — Broad `except Exception:` without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51` — Add `logging.exception()` before each silent except — Effort: S
9. P3 hygiene — repo root — No `CLAUDE.md`; editorial rules uncodified in-repo — Create `CLAUDE.md` documenting evergreen-page rule, cache-bust policy, pipeline health thresholds — Effort: XS

**Resolved since last audit:** None. CVE pipeline active (+5 pages: SolarWinds, Mirasvit, Linux, Android, Oracle WebLogic Server); `ai-security-roundup-2026-06-05.md` generated Friday June 5 (publication awaiting Tuesday cycle — normal).

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 303 (127 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +5 CVE vs last week (298)
- Evergreen pages with timestamps (should be 0): 60 (47 quiz root + 13 practice-test hub; unchanged)
- Pages missing from llms.txt: 12 (blog: `ai-security-roundup-2026-04-24` through `2026-05-29` + `weekly-threat-roundup-2026-04-28` through `2026-06-02`)
- Cache-bust drift count: 2 JS files unversioned (error-reporter.js, quiz-engine.js — 120+ HTML refs; unchanged)
- Sitemap duplicate entries: 92 CVE dupes + 1 blank `/cve/` entry (637 total; was 97/632 last week)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,151 (unchanged; Stripe HMAC webhook verification confirmed at lines 659–698)
- Python scripts with bare `except:`: 0 / broad `except Exception:` without logging: 8 (unchanged)

---

## 2026-06-01 — Weekly Tech-Debt Audit

**Headline:** JS cache-bust gap newly identified — `error-reporter.js` and `quiz-engine.js` carry no `?v=` parameters across 120+ HTML references (browsers cache stale JS indefinitely after any future update); sitemap duplicate drift worsened for the third consecutive week (627→632 entries, +5 CVE appends without dedup); pipeline healthy with 5 CVEs published; 8 prior items all still open.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-05-30 (pipeline confirmed run 2026-05-31T15:58 UTC via `pending_review.json` `last_checked` with 0 new KEV entries — healthy ✓; 5 CVEs published this week: Palo Alto Networks, Nx, TanStack, Daemon, LiteSpeed)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-05-29.md`): 2026-05-29 (Friday — draft present, not yet published; awaiting Tuesday `publish-blog.yml` cycle — normal ✓)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-05-31T15:58:57 UTC ✓)

**New this week:**
- P1 cache-bust/JS — `js/error-reporter.js` + `js/quiz-engine.js` — No `?v=` cache-bust parameter on any HTML file references: `error-reporter.js` loaded bare (`/js/error-reporter.js`) on 50+ pages (e.g. `kev-archive.html`, `password-policy.html`, `cvss-calculator.html`); `quiz-engine.js` loaded bare (`js/quiz-engine.js`) on 70+ quiz pages; both files last committed 2026-05-12 — browsers will cache stale JS indefinitely after any future update; CSS files are correctly versioned (style.min.css v=8, quiz.css v=3, comparison.css v=3, store.css v=12, practice-tests.css v=1) but JS files are not — Fix: add `?v=1` suffix to all `<script src="js/error-reporter.js">` and `<script src="js/quiz-engine.js">` references in HTML templates; update `inject_error_reporter.py:46` and `scripts/generate_quiz_pages.py` to emit versioned paths going forward — Effort: S

**Still open from prior audits:** 8
1. P1 — Evergreen quiz/hub timestamps (60 pages; 47 quiz root + 13 practice-test hub); root cause: `scripts/generate_quiz_pages.py:387` emits `<p>Last updated: {TODAY}</p>` on every regeneration
2. P1 — Sitemap duplicate drift worsening: 627→632 total entries this week (+5 CVE appends without dedup, estimated ~97 duplicate CVE entries + 1 blank `/cve/` entry); `update_sitemap.py` still missing dedup guard; `llms-full.txt` inherits overcounting via `generate_llms_txt.py`; direct root cause: item #6 below (fourth consecutive audit unresolved)
3. P2 — `ai-agent-security-threats.html` absent from `GUIDE_PAGES` in `scripts/generate_llms_txt.py:154`; page present on disk, AI crawlers see it in "Other Pages" not "Security Guides"
4. P2 — Script size: 14 scripts >500 LOC (generate_guides.py 2,896 · generate_sprint_kit.py 1,991 · fetch_kev.py 865 · etsy_to_pinterest.py 829 · entity_extractor.py 765 · generate_linkedin_posts.py 716 · publish_editorial.py 707 · audit_pages.py 661 · generate_quiz_pages.py 630 · generate_cert_pages.py 595 · inject_store_ctas.py 588 · generate_practice_test_pages.py 572 · generate_roadmaps.py 517 · generate_cve_pages.py 504)
5. P2 — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:33–45`) are undeclared external deps; `security-audit.yml` pip-audit silently no-ops
6. P2 — `generate_sitemap.py` + `update_sitemap.py` overlapping sitemap-mutation logic; no dedup guard in publish workflows (direct root cause of P1 item #2 above; fourth consecutive audit with this symptom)
7. P3 — 8 broad `except Exception:` handlers without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`
8. P3 — No `CLAUDE.md` in repository root

**Resolved since last audit:** None.

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 298 (122 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +5 CVE vs last week
- Evergreen pages with timestamps (should be 0): 60 (unchanged; root cause script not yet fixed)
- Sitemap duplicate entries: ~97 CVE dupes + 1 blank `/cve/` entry (632 total; was 627 last week, +5 new appends)
- Pages missing from llms.txt: 0 (all CVE pages exist on disk; 0 true 404s)
- Cache-bust drift count: 2 JS files unversioned (error-reporter.js, quiz-engine.js — no `?v=` on 120+ HTML references; newly identified this audit)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,151 (unchanged; Stripe HMAC webhook verification confirmed at lines 658–698)
- Python scripts with bare `except:`: 0 / broad `except Exception:` without logging: 8 (unchanged)

---

## 2026-05-25 — Weekly Tech-Debt Audit

**Headline:** Sitemap duplicate-CVE drift recurred (92 duplicate entries, 1 blank; 627 total vs 535 unique URLs) — `update_sitemap.py` re-appended without dedup on post-rebuild publishes; llms-full.txt overstates CVE count at 210 vs 117 unique pages; pipeline healthy; 7 prior items all still open.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-05-23 (content date; pipeline confirmed run 2026-05-24T15:54 UTC via `pending_review.json` `last_checked` with 0 new KEV entries — pipeline healthy ✓)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-05-22.md`): 2026-05-22 (Friday — draft present, not yet published; awaiting Tuesday `publish-blog.yml` cycle — normal ✓)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-05-24T15:54:13 UTC ✓)

**New this week:**
- P1 pipeline/sitemap — `sitemap.xml` + `llms-full.txt` — CVE sitemap duplicate drift: `sitemap.xml` has 627 total URLs but only 535 unique (92 duplicate CVE entries + 1 blank `/cve/` entry); `update_sitemap.py` re-appended CVE URLs on post-rebuild publish cycles without checking for existing entries; all 117 CVE pages exist on disk (0 true orphans, 0 404s) but `generate_llms_txt.py` sources counts from sitemap, so `llms-full.txt` overstates CVE count as 210 vs 117 real pages and lists each of 92 CVEs twice; same root cause as 2026-05-11 P0 (P2 item #5 unfixed) — Fix: run `python3 scripts/generate_sitemap.py` to rebuild sitemap from disk; add dedup guard to `update_sitemap.py` before appending new URLs; wire sitemap rebuild into `auto-publish-cve.yml` — Effort: XS

**Still open from prior audits:** 7
1. P1 — Evergreen quiz/hub timestamps (60 pages; 47 quiz root + 13 practice-test hub); root cause: `scripts/generate_quiz_pages.py:387` emits `<p>Last updated: {TODAY}</p>` on every regeneration
2. P2 — `ai-agent-security-threats.html` absent from `GUIDE_PAGES` in `scripts/generate_llms_txt.py:154`; page present on disk, AI crawlers see it in "Other Pages" not "Security Guides"
3. P2 — Script size: 14 scripts >500 LOC (generate_guides.py 2,896 · generate_sprint_kit.py 1,991 · fetch_kev.py 865 · etsy_to_pinterest.py 829 · entity_extractor.py 765 · generate_linkedin_posts.py 716 · publish_editorial.py 707 · audit_pages.py 661 · generate_quiz_pages.py 630 · generate_cert_pages.py 595 · inject_store_ctas.py 588 · generate_practice_test_pages.py 572 · generate_roadmaps.py 517 · generate_cve_pages.py 504)
4. P2 — `requirements.txt` absent; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:33–45`) are undeclared external deps; `security-audit.yml` pip-audit silently no-ops
5. P2 — `generate_sitemap.py` + `update_sitemap.py` overlapping sitemap-mutation logic; no dedup guard in publish workflows (direct root cause of new P1 above; now third consecutive audit with this symptom)
6. P3 — 8 broad `except Exception:` handlers without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`
7. P3 — No `CLAUDE.md` in repository root

**Resolved since last audit:** None.

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 293 (117 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +10 CVE vs last week
- Evergreen pages with timestamps (should be 0): 60 (unchanged; root cause script not yet fixed)
- Sitemap duplicate entries: 92 CVE dupes + 1 blank `/cve/` entry (627 total → 535 unique)
- Pages missing from llms.txt: 0 (all 117 CVE pages exist on disk; 0 true 404s)
- Cache-bust drift count: 0 (no CSS/JS commits in past 7 days; versions: style.min.css v=8, quiz.css v=3, comparison.css v=3, store.css v=6, practice-tests.css v=1)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,151 (unchanged; Stripe webhook HMAC verification confirmed at lines 521–529)
- Python scripts with bare `except:`: 0 / broad `except Exception:` without logging: 8 (unchanged)

---

## 2026-05-18 — Weekly Tech-Debt Audit

**Headline:** All-clear week — last week's P0 (91 orphaned CVE entries in sitemap/llms-full.txt) is resolved; 107 CVE pages perfectly synced across sitemap, llms-full.txt, and disk; daily KEV pipeline healthy; 7 prior debt items remain open with no new findings.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-05-16 (2 days — at threshold; daily fetch confirmed run 2026-05-17 via `last_checked` field with 0 new KEV entries — pipeline healthy ✓)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-05-15.md`): 2026-05-15 (Friday — draft present, not yet published; normal pre-Tuesday cadence ✓)
- `data/pending_review.json` pending count: 0 (last_checked: 2026-05-17T15:49:51 UTC — KEV fetch ran yesterday ✓)

**New this week:**
- None. No new P0/P1/P2/P3 findings.

**Still open from prior audits:** 7
1. P1 — Evergreen quiz/hub timestamps (60 pages; was 61 — down 1; 47 quiz root + 13 practice-test hub); root cause: `scripts/generate_quiz_pages.py:387` emits `<p>Last updated: {TODAY}</p>` on every regeneration
2. P2 — `ai-agent-security-threats.html` absent from `GUIDE_PAGES` in `scripts/generate_llms_txt.py:154`; page present on disk, AI crawlers see it in "Other Pages" not "Security Guides"
3. P2 — Script size: 14 scripts >500 LOC (generate_guides.py 2,896 · generate_sprint_kit.py 1,991 · fetch_kev.py 865 · etsy_to_pinterest.py 829 · entity_extractor.py 765 · generate_linkedin_posts.py 716 · publish_editorial.py 707 · audit_pages.py 661 · generate_quiz_pages.py 630 · generate_cert_pages.py 595 · inject_store_ctas.py 588 · generate_practice_test_pages.py 572 · generate_roadmaps.py 517 · generate_cve_pages.py 504)
4. P2 — `requirements.txt` absent; `security-audit.yml` pip-audit silently no-ops; Pillow (`create_hero.py:4`, `generate_linkedin_posts.py:12`) and reportlab (`generate_sprint_kit.py:33–45`) are undeclared external deps
5. P2 — `generate_sitemap.py` + `update_sitemap.py` overlapping sitemap-mutation logic; no reconciliation guard in publish workflows
6. P3 — 8 broad `except Exception:` handlers without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`
7. P3 — No `CLAUDE.md` in repository root

**Resolved since last audit:**
- **P0** pipeline/llms — CVE orphan drift resolved: `sitemap.xml` rebuilt from disk (617 URLs; 0 orphaned CVEs; 0 CVEs on disk missing from sitemap); `llms-full.txt` regenerated and synced (all 107 CVE pages present, 0 orphaned entries); GitHub issue #83 closed. Pipeline commits this week: `ebf0e14` (1 CVE published), `a6377dd`/`660a08d` (KEV auto-fetch 2026-05-15/16), `2282866` (KEV timestamp update 2026-05-17).

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 283 (107 CVE + 66 cert + 43 comparisons + 67 roadmaps) — +3 CVE vs last week
- Evergreen pages with timestamps (should be 0): 60 (was 61 — down 1; 47 quiz root + 13 practice-test hub)
- Pages missing from llms.txt: 0 (llms-full.txt and disk in perfect sync ✓)
- Cache-bust drift count: 0 (no CSS/JS commits in past 7 days; versions: style.min.css v=8, quiz.css v=3, comparison.css v=3, store.css v=6, practice-tests.css v=1)
- Scripts >500 LOC: 14 (unchanged)
- Store worker LOC: 1,151 (unchanged; Stripe webhook HMAC verification confirmed present)
- Python scripts with bare `except:`: 0 / broad `except Exception:` without logging: 8 (unchanged)

---

## 2026-05-11 — Weekly Tech-Debt Audit

**Headline:** P0 regression: sitemap.xml has 91 orphaned CVE entries after the 104-CVE batch publish; llms-full.txt inherits 92 dead CVE links via generate_llms_txt.py; AI crawlers receive 404s for 88% of listed CVE URLs — GitHub issue #83 filed; pipeline and roundup are healthy; 7 prior items remain open.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-05-11 (today — healthy ✓)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-05-08.md`): 2026-05-08 — draft present, awaiting Tuesday `publish-blog.yml` cycle (normal for Monday)
- `data/pending_review.json` pending count: 0 (last KEV check 2026-05-10)

**New this week:**
- P0 pipeline/llms — `sitemap.xml` + `llms-full.txt` + `llms.txt` — CVE orphan drift: `sitemap.xml` lists 195 CVE URLs but only 104 CVE pages exist on disk (91 orphaned `<url>` elements); `generate_llms_txt.py:188` reads from sitemap rather than scanning disk, so `llms-full.txt` inherits 92 orphaned CVE links + 1 duplicate entry; `llms.txt` reports "197 CVE pages" vs 104 on disk; AI crawlers following llms-full.txt get 404s for 88% of listed CVE URLs; additionally `CVE-2026-42208` exists on disk but is missing from llms-full.txt — Root cause: `auto-publish-cve.yml`/`publish-blog.yml` append CVE URLs via `update_sitemap.py` without purging removed pages after batch replaces — Fix: run `python3 scripts/generate_sitemap.py` to rebuild from disk, then `generate_llms_txt.py`; wire `generate_sitemap.py` into `auto-publish-cve.yml` after any CVE add/delete — Effort: XS — GitHub issue: #83

**Still open from prior audits:** 7
1. P1 — Evergreen quiz/hub timestamps (61 pages; was 60 — flat; 48 quiz root + 13 practice-test hub); root cause: `scripts/generate_quiz_pages.py` and `scripts/generate_practice_test_pages.py` still emit timestamp blocks
2. P2 — `ai-agent-security-threats.html` absent from `GUIDE_PAGES` in `scripts/generate_llms_txt.py:141–157`; falls into "Other Pages" in llms-full.txt (from 2026-05-04 audit, unfixed)
3. P2 — Script size: 14 scripts >500 LOC (generate_guides.py 2,896 · generate_sprint_kit.py 1,991 · fetch_kev.py 865 · etsy_to_pinterest.py 829 · entity_extractor.py 765 · generate_linkedin_posts.py 716 · publish_editorial.py 707 · audit_pages.py 661 · generate_quiz_pages.py 630 · generate_cert_pages.py 595 · inject_store_ctas.py 588 · generate_practice_test_pages.py 572 · generate_roadmaps.py 517 · generate_cve_pages.py 504)
4. P2 — `requirements.txt` absent; `security-audit.yml` pip-audit silently no-ops
5. P2 — `generate_sitemap.py` + `update_sitemap.py` overlapping sitemap-mutation logic; no reconciliation step in publish workflows (root cause of P0 above)
6. P3 — 8 broad `except Exception:` handlers without logging: `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`
7. P3 — No `CLAUDE.md` in repository root

**Resolved since last audit:** None. `ai-security-roundup-2026-05-01.md` published as expected (normal Tuesday pipeline, not a tracked finding).

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 280 (104 CVE + 66 cert + 43 comparisons + 67 roadmaps)
- Evergreen pages with timestamps (should be 0): 61 (was 60 — flat; 48 quiz root + 13 practice-test hub)
- Pages missing from llms.txt: 1 (`CVE-2026-42208` on disk, absent from llms-full.txt); 91 orphaned CVE entries in sitemap → 92 dead links in llms-full.txt (P0)
- Cache-bust drift count: 0 (no CSS/JS commits in past 7 days; versions: style.min.css v=8, quiz.css v=3, comparison.css v=3, store.css v=6, practice-tests.css v=1)
- Scripts >500 LOC: 14 (up from 10 confirmed last audit; full enumeration above)
- Store worker LOC: 1,151 (unchanged; Stripe webhook HMAC verification confirmed at line 703)
- Python scripts with bare `except:`: 0 / broad `except Exception:` without logging: 8 (unchanged)

---

## 2026-05-04 — Weekly Tech-Debt Audit

**Headline:** Pipeline healthy (appsec-review.md 2 days old, within threshold); evergreen timestamp P1 worsened from 20 → 60 pages as new quiz content was regenerated without the fix; `ai-agent-security-threats.html` miscategorized in `llms-full.txt`; all six prior debt items remain open.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-05-02 17:05 UTC (~45 h old — within 2-day threshold ✓)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-05-01.md`): 2026-05-01 — draft present, awaiting Tuesday `publish-blog.yml` publication cycle (normal)
- `data/pending_review.json` pending count: 0 (all CVEs processed; last KEV check 2026-05-03)

**New this week:**
- P1 content — `scripts/generate_quiz_pages.py:387` — Evergreen timestamp regression: quiz+practice-test hub pages with banned "Last updated" grew from **20 → 60** (47 quiz + 13 practice-test hub) as new quiz content was regenerated without removing the timestamp block; root cause is line 387 in `generate_quiz_pages.py` still emits `<p>Last updated: {TODAY}</p>` — Remove the timestamp block from the quiz and practice-test page templates; re-run generators to clear all 60 instances — Effort: S
- P2 content — `scripts/generate_llms_txt.py:141` — `ai-agent-security-threats.html` falls into the catch-all "Other Pages (1 pages)" section in `llms-full.txt` because it is absent from `GUIDE_PAGES`; AI agents discovering the site via llms-full.txt will not see it listed under Security Guides — Add `"ai-agent-security-threats.html"` to `GUIDE_PAGES` set and re-run `generate_llms_txt.py` — Effort: XS

**Still open from prior audits:** 6
1. P1 — Evergreen quiz/hub timestamps (60 pages; was 20 — worsening)
2. P2 — Script size: `generate_guides.py` (2,896 LOC; note: prior audit's "5,189 LOC" figure was incorrect — actual is unchanged at 2,896), `generate_sprint_kit.py` (1,991 LOC)
3. P2 — `requirements.txt` absent; `security-audit.yml` pip-audit silently no-ops
4. P2 — Sitemap `lastmod` not wired into `auto-publish-cve.yml` or `publish-blog.yml`
5. P3 — 8 broad `except Exception:` handlers without logging across `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250,382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51`
6. P3 — No `CLAUDE.md` in repository root

**Resolved since last audit:**
- P2 pipeline — `drafts/ai-security-roundup-2026-04-24.md.published` — Apr 24 roundup now published as `blog/ai-security-roundup-2026-04-24.html` ✓
- Metric correction — `generate_guides.py` LOC: prior audit (2026-04-27) reported 5,189 LOC; actual file is 2,896 LOC (unchanged since 2026-04-20 audit); the prior figure was erroneous

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*, roadmaps/*): 278 (102 CVE + 66 cert + 43 comparisons + 67 roadmaps)
- Evergreen pages with timestamps (should be 0): **60** (was 20 — regression; 47 quiz + 13 practice-test hub)
- Pages missing from llms.txt: 0 (ai-agent-security-threats.html is present but miscategorized as "Other Pages")
- Cache-bust drift count: 0 (no CSS/JS commits in past 7 days; versions: style.min.css v=8, quiz.css v=3, comparison.css v=3, store.css v=6, practice-tests.css v=1)
- Scripts >500 LOC: 10 (unchanged)
- Store worker LOC: 1,151 (unchanged; webhook HMAC signature verification confirmed present)
- Python scripts with bare `except:`: 0 / broad `except Exception:` without logging: 8 (unchanged)

---

## 2026-04-27 — Weekly Tech-Debt Audit

**Headline:** Pipeline healthy and CVE automation current; 20 evergreen quiz pages still carry banned "Last updated" timestamps, `CLAUDE.md` remains absent, and `generate_guides.py` grew from 2,896 → 5,189 LOC since last audit — the refactor case is now urgent.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): 2026-04-26 17:15 UTC (1 day old — healthy)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-04-24.md`): 2026-04-24 — draft exists but **not yet published** (no `.published` suffix; prior week's `ai-security-roundup-2026-04-17.md.published` published correctly)
- `data/pending_review.json` pending count: 0 (all CVEs processed as of Apr 26)

**New this week:**

- P1 content — `*.html` (20 quiz pages, repo-wide) — Evergreen quiz pages still contain hardcoded "Last updated: March 30, 2026" timestamps; reduced from ~92 last audit but not zero; CLAUDE.md rule: evergreen pages must carry no `Last updated` date — Strip timestamp injection from quiz generators; confirm `generate_quiz_pages.py` no longer emits the block — S
- P2 generator — `scripts/generate_guides.py:1` — **Grew from 2,896 → 5,189 LOC** since last audit (+2,293 lines in one week); now ~10× the 500-LOC threshold with distinct entry paths for AI Security, GRC, and Blue Team content — Split into per-domain modules sharing a common `scripts/lib/html_builder.py` — L
- P2 generator — `scripts/generate_sprint_kit.py:1` — 2,115 LOC (~4× threshold); mixes PDF generation, CISA KEV enrichment, and template rendering — Extract KEV enrichment into a shared library callable by other generators — M
- P2 generator — `scripts/generate_cert_pages.py:1` — 1,224 LOC; data loading and HTML rendering interleaved — Separate data layer from rendering layer — S
- P2 generator — `scripts/entity_extractor.py:1` (849 LOC) and `scripts/audit_pages.py:1` (768 LOC) — Both parse CVE/page structures and likely share utility logic — Extract shared CVE-parsing helpers into `scripts/lib/` — S
- P2 pipeline — `scripts/generate_sitemap.py` + `scripts/update_sitemap.py` — Two scripts with overlapping sitemap-mutation logic and nearly identical imports; consolidation candidate — Merge into a single `sitemap.py` with `--build` and `--update` modes — S
- P2 pipeline — `drafts/ai-security-roundup-2026-04-24.md` — Friday Apr 24 roundup draft exists but lacks `.published` suffix; `publish-blog.yml` may not have triggered or the file was not staged — Verify `publish-blog.yml` is wired to consume roundup drafts automatically on Fridays — XS
- P2 hygiene — repo-wide — `requirements.txt` still absent (carried from prior audit); Pillow/PIL confirmed in `create_hero.py` and `generate_linkedin_posts.py`; `security-audit.yml` runs `pip-audit -r requirements.txt` which silently no-ops — Create `requirements.txt` with pinned versions; add install step to CI — XS
- P2 hygiene — `scripts/` (8 instances) — Broad `except Exception:` handlers without structured logging in `fetch_kev.py:63`, `generate_sitemap.py:86`, `update_sitemap.py:29`, `audit_pages.py:250`, `audit_pages.py:382`, `inject_error_reporter.py:46`, `generate_linkedin_posts.py:72`, `create_hero.py:51` (reduced from 14 last audit but not zero) — Add `logging.exception()` before silencing — S
- P2 content — `sitemap.xml` — `lastmod` dates for non-CVE pages frozen at 2026-03-22; `update_sitemap.py` is not wired into auto-publish workflows — Add `update_sitemap.py` invocation to `auto-publish-cve.yml` and `publish-blog.yml` — S
- P3 hygiene — repo root — `CLAUDE.md` still absent (carried from prior audit); editorial rules are uncodified in-repo — Create `CLAUDE.md` documenting the evergreen-page rule, cache-bust policy, and pipeline health thresholds — XS
- P3 SEO — `404.html`, `analytics.html`, `kev_cards.html`, `store/success.html` — Four utility pages missing OG, Twitter Card, and canonical meta tags — Add minimal tags if any indexing risk exists — XS
- P3 data — `data/kev.json` — 1.1 MB full CISA KEV catalog mirror loaded by scripts querying only a small field subset — Add a filtered loader in `scripts/lib/` to avoid full-file reads on each run — M
- P3 store — `store/cloudflare-worker.js` vs `store/store.js` — Server-side PRICING (standard $29, adhd $39, dark $39, adhd_dark $49) verified in worker; client prices served dynamically (not statically duplicated) — no mismatch; verify both files updated atomically on next pricing change — XS

**Still open from prior audits:** 6
1. P1 — Evergreen quiz pages with timestamps (20 remain; was ~92)
2. P2 — Script size refactoring (`generate_guides.py` worsened significantly)
3. P2 — `requirements.txt` absent
4. P2 — Sitemap `lastmod` not wired into publish workflows
5. P3 — Broad `except Exception:` without logging (8 blocks; was 14)
6. P3 — No `CLAUDE.md` in repository root

**Resolved since last audit:**
- P0 pipeline — `data/appsec-review.md` stall — resolved; file updated 2026-04-26, pipeline running on schedule
- P2 llms.txt/sitemap gap — resolved; reconciliation closed the ~129-file gap; sitemap now matches all 546 HTML pages; llms-full.txt regenerated 2026-04-27
- P2 store worker webhook verification — confirmed present; constant-time HMAC comparison verified in `store/cloudflare-worker.js`

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*): 299 (191 CVE + 66 cert + 42 comparison)
- Evergreen pages with timestamps (should be 0): 20 (was ~92)
- Pages missing from llms.txt: 0 (was ~129)
- Cache-bust drift count: 0 (style.min.css v=8 ×532, quiz.css v=3 ×68, comparison.css v=3 ×42, store.css v=12 ×12, practice-tests.css v=1 ×14 — all consistent)
- Scripts >500 LOC: ≥10 (top 5 confirmed: generate_guides.py 5,189 · generate_sprint_kit.py 2,115 · generate_cert_pages.py 1,224 · entity_extractor.py 849 · audit_pages.py 768; prior audit enumerated 10 total)
- Store worker LOC: 1,151 (unchanged)
- Python scripts with bare `except:`: 0 / broad `except Exception:` without logging: 8 (was 14)

---

## 2026-04-20 — Weekly Tech-Debt Audit

**Headline:** Daily CVE pipeline skips writing `appsec-review.md` on zero-KEV days, breaking the primary health signal; 92 evergreen pages carry illegal "Last updated" timestamps.

**Pipeline pulse:**
- Daily CVE trigger last output (`data/appsec-review.md`): **2026-04-17** ⚠️ STALE (3 days — P0)
- Friday AI trend roundup last file (`drafts/ai-security-roundup-2026-04-17.md.published`): 2026-04-17 (Friday ✓)
- `data/pending_review.json` pending count: 0–1 (file is 253 bytes)

**New this week:**

- **P0** Pipeline health — `data/appsec-review.md` — Last written 2026-04-17; daily KEV fetch is running (commits `dd098fb`, `05aad4d` update `data/latest-update.json` on Apr 18–20) but the file is only written on publish days. Zero-CVE days produce no review log, making staleness an unreliable health signal. Fix: write a daily "0 new CVEs — pipeline healthy" entry in `scripts/fetch_kev.py` whenever pending count = 0; confirm `.github/workflows/fetch-vulnerabilities.yml` always touches the file. GitHub issue: #75 — Effort: S

- **P1** Content/evergreen — `ai102-quiz.html:630` (and ~79 other quiz pages, ~12 practice-test hub pages, `index.html`) — Visible `<p>Last updated: <date></p>` rendered in page header on pages classified as evergreen (quizzes, practice-test category hubs, landing page). CLAUDE.md rule: evergreen pages must carry no `Last updated` timestamp. Grep confirms 250 total HTML files contain the string; approximately 92 are genuinely evergreen (quiz + practice-test hub + index). Roadmaps, comparisons, and blog posts may legitimately carry dates. Fix: remove the timestamp injection from `scripts/generate_quiz_pages.py` and `scripts/generate_practice_test_pages.py` for quiz/hub output; audit `scripts/generate_cert_pages.py` for the same. — Effort: S

- **P2** Script size — `scripts/generate_guides.py` (2,896 LOC), `scripts/generate_sprint_kit.py` (1,991 LOC) — Both exceed the 500-LOC refactor threshold by 4–5×; each has multiple independent entry paths (generate_guides handles 60+ guide types; generate_sprint_kit handles PDF layout, R2 upload, and manifest writing). 8 additional scripts between 504–865 LOC also exceed threshold: `fetch_kev.py` (865), `etsy_to_pinterest.py` (829), `entity_extractor.py` (765), `generate_linkedin_posts.py` (716), `publish_editorial.py` (707), `audit_pages.py` (661), `generate_quiz_pages.py` (630), `generate_cert_pages.py` (595). Total: 10 scripts >500 LOC. Fix: split generate_guides.py into domain-specific modules (wstg, owasp, compliance, etc.); extract PDF/R2/manifest into separate sprint_kit sub-modules. — Effort: L

- **P2** Python hygiene — No `requirements.txt` — The only external dependency (`reportlab`) is installed ad-hoc via `pip install reportlab` in `.github/workflows/generate-sprint-kit.yml`. The monthly `security-audit.yml` runs `pip-audit -r requirements.txt` which silently no-ops when the file is absent, leaving the Python dep audit completely blind. Fix: create `requirements.txt` with `reportlab>=4.0` and pin a version. — Effort: XS

- **P2** Store worker growth — `store/cloudflare-worker.js` at **1,151 LOC** — New route sections (`CP_PRICING`, career-path expansion) added since original launch. Several new code paths (career-path checkout, seller notification email) have minimal inline comments. Webhook signature verification was not explicitly confirmed in this static audit. Fix: verify Stripe webhook signature verification is present (`stripe.webhooks.constructEvent` or manual HMAC check) before next store deploy; add section-level comments to new paths. — Effort: S

- **P2** llms.txt/sitemap gap — `sitemap.xml` (401 URLs) vs 530 HTML files on disk — Gap of ~129 files. `generate_llms_txt.py` sources from sitemap, so any file absent from sitemap is also absent from llms.txt and llms-full.txt. Likely innocent (store/success.html, error pages, excluded hubs) but unconfirmed. No orphaned entries detected (generation is automated from sitemap). Fix: run a reconciliation pass — list HTML files not in sitemap.xml and confirm each is intentionally excluded; add missing content pages. — Effort: S

- **P3** Python hygiene — `scripts/audit_pages.py:376,382`, `scripts/update_sitemap.py:29`, `scripts/create_hero.py:51`, `scripts/generate_sitemap.py:86`, `scripts/generate_linkedin_posts.py:72`, `scripts/inject_error_reporter.py:46` — 14 `except Exception` / bare `except:` blocks across 10 scripts; lines 376 and 382 of `audit_pages.py` swallow exceptions without any logging, making silent failures invisible. Fix: add `print(f"[warn] {e}", file=sys.stderr)` at minimum in the silent catches. — Effort: XS

- **P3** Cache-bust process — `scripts/lib/constants.py` (`STYLE_CSS_VERSION=8`, `QUIZ_CSS_VERSION=3`, `COMPARISON_CSS_VERSION=3`, `STORE_CSS_VERSION=6`, `PRACTICE_TESTS_CSS_VERSION=1`) — Version bumps are manual with no guard against forgetting. No CSS/JS changes detected in the past 7 days so no active drift this week. Fix: add a pre-commit hook or CI check that fails if a CSS/JS file is modified without a matching constants.py bump. — Effort: S

- **P3** Repo hygiene — No `CLAUDE.md` in repository root — Project rules referenced in this audit (evergreen page timestamps, pipeline health thresholds) are not codified in the repo, making them invisible to contributors and automation. Fix: create `CLAUDE.md` documenting the evergreen-page rule, cache-bust policy, and pipeline health definitions. — Effort: XS

**Still open from prior audits:** 0
**Resolved since last audit:** N/A (first audit)

**Metrics tracked:**
- Total generated pages (cve-*, cert-*, comparisons/*): 288 (139 CVE + 66 cert + 83 comparisons)
- Evergreen pages with timestamps (should be 0): ~92 (80 quiz + 12 practice-test hubs + index.html)
- Pages missing from llms.txt: ~129 (530 HTML on disk vs 401 in sitemap)
- Cache-bust drift count: 0 (no CSS/JS commits in past 7 days)
- Scripts >500 LOC: 10
- Store worker LOC: 1,151
- Python scripts with broad/bare except: 14 blocks across 10 files

---
