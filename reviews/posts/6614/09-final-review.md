# Round 09 staged review — 6614

**HOLD for publication.** Main written-article content findings are closed; package/publication HOLD remains because companion/script and production gates are open.

California Eviction Notice Requirements (2027): How to Serve a 3-Day, 30-Day & 60-Day Notice

Review date: November 28, 2026 (America/Los_Angeles).

Staged-only follow-up at 79975a461a9f6e1d9b5967e3529216fb13d3c004, matched remote main before writing; clean local tree. Reviewed round 08 MD/JSON and diff against 940832f. Both HTML files remain in reviews/posts/6614/. No WordPress retrieval or edits; no staged content edits. Standards, manifests and schema unchanged from round 07 (docs 01 0.5, 02 0.2, 03 0.3, 07 0.1; manifests 0.1; review schema 0.1.0).

6614-new.html SHA256 ee61c4c5263daaf543169c4a2fda8171a3170e966a007db250abdb026da8251f; 6761-new.html SHA256 8b5addba03b1f9093c436450d381aa018e33b22b60f27019089482ad65be420a

## Prior findings

- 6614-R07-F01: CLOSED; intro and process lead-in corrected.

- 6614-R07-F02: CLOSED; both no-fault mappings corrected.

- 6614-R07-P03: CLOSED in staged markup; seven parsed production share URLs, no literal u0026 or dev domain. Runtime sharing remains production QA.

- 6614-R07-P01: OPEN production, now 6614-R09-P01.

- 6614-R07-P02: OPEN recording/transcript, now 6614-R09-P02.

## Verification

Verification: Both staged files have balanced Gutenberg comments and valid serialized JSON attributes. All eight main FAQ questions retain aebp-q. Both 417-word scripts match. Seven share actions decode to the stable production article URL; text-bearing actions use 2027. The single-parameter implementation is acceptable; no subject on mailto is not an error. No live social actions were submitted. The claim that no ampersands remain anywhere is overbroad (ordinary HTML entities remain), but the malformed-share-parameter defect is fixed.

Current primary local guidance was reopened: Berkeley and Oakland both retain the applicable unpaid-rent threshold. Prior source checks for unchanged statutory claims and Brian's documented round 06 confirmation of CCP 1166 (2027 version), 417.10 and Civil Code 1946.1(f) remain on record. No new claim of independent LegInfo retrieval or all-source revalidation. Woodman citation qualification is fixed. Final issued court forms were not inspected. No change to earlier limits on featured-image, recording-master or deployed-page inspection.

Round 08 covers five main IDs, not all eight findings across the two reviews. Its statement that no round-07 finding targets 6761 is incorrect. This is the reason a content issue remains; no new legal issue is being introduced.


- [Official local guidance](https://rentboard.berkeleyca.gov/rights-responsibilities/evictions/just-cause-other-local-requirements)

- [Official local guidance](https://www.oaklandca.gov/Community/Housing-Programs-Support/Evictions-and-Tenant-Rights/Managing-Evictions-For-Landlords/Understanding-Evictions-in-Oakland)

## Gates and findings

### GATE-LEGAL-ACCURACY — PASS

### GATE-LOCAL-ACCURACY — PASS

### GATE-TECHNICAL-SEO — FAIL

#### 6614-R09-P01 — Type B

**Finding:** Video in production.

**Root cause:** Carried-forward production gate, not a newly discovered content error. Recording, SRT, embed, timestamps and deployed metadata/schema cannot be verified from these staged files. These are carried-forward production gates. No live WordPress content was consulted. The dated update in 6614 is November 30, later than the local review date November 28.

**Replacement wording:** Watch the updated 2027 video.

**Application / prevention:** Use the replacement only after recording from corrected copy, verifying captions/transcript, embedding on both pages, adding working chapters, and completing deployed-page QA. Retain Video Script until then.

### GATE-COMPLIANCE-RISK — PASS

### GATE-ANECDOTE-INTEGRITY — PASS

### CORNERSTONE-STRUCTURE — PASS

### CORNERSTONE-AEBP-VOICE — PASS

### CORNERSTONE-COMPANION-VIDEO — FAIL

#### 6614-R09-P02 — Type B

**Finding:** Video Script

**Root cause:** Carried-forward production gate, not a newly discovered content error. The pre-recording label is correct and passes the literal-label rule at this stage. Actual recording/transcript correspondence is untested, so final publication clearance remains open; this is not an instruction to relabel now.

**Replacement wording:** Video Transcript

**Application / prevention:** Relabel only after comparing every paragraph and SRT cue with the final recording; otherwise keep Video Script.

## Scores (estimates)

- SCORE-SEO: 95/90 PASS. Working: Main repeated service/no-fault wording and share URLs corrected; existing source, structure and company-practice improvements retained. Holding back: Unfinished recording and deployed QA; companion threshold omission still needs a takeaway and synchronized script correction. Estimates only.

- SCORE-GEO: 95/95 PASS. Working: Main repeated service/no-fault wording and share URLs corrected; existing source, structure and company-practice improvements retained. Holding back: Unfinished recording and deployed QA; companion threshold omission still needs a takeaway and synchronized script correction. Estimates only.

- SCORE-EEAT: 95/95 PASS. Working: Main repeated service/no-fault wording and share URLs corrected; existing source, structure and company-practice improvements retained. Holding back: Unfinished recording and deployed QA; companion threshold omission still needs a takeaway and synchronized script correction. Estimates only.

- SCORE-READABILITY: 93/90 PASS. Working: Main repeated service/no-fault wording and share URLs corrected; existing source, structure and company-practice improvements retained. Holding back: Unfinished recording and deployed QA; companion threshold omission still needs a takeaway and synchronized script correction. Estimates only.

- SCORE-CONVERSION: 95/85 PASS. Working: Main repeated service/no-fault wording and share URLs corrected; existing source, structure and company-practice improvements retained. Holding back: Unfinished recording and deployed QA; companion threshold omission still needs a takeaway and synchronized script correction. Estimates only.

- SCORE-OVERALL: 95/95 PASS. Working: Main repeated service/no-fault wording and share URLs corrected; existing source, structure and company-practice improvements retained. Holding back: Unfinished recording and deployed QA; companion threshold omission still needs a takeaway and synchronized script correction. Estimates only.

## Strengths

- Main intro and step-by-step lead-in now include the authorized mail alternative.

- Both previously categorical no-fault mappings now identify the separate Ellis process.

- Seven share links parse to the production URL; text-bearing links identify 2027.

- Woodman source is now explicitly labeled a commercial partial-payment/nonwaiver example.

## Claim provenance

- 6614-R09-C1: At All East Bay Properties, we prepare and serve notices for the units we manage, and each one is checked against state law and the local ordinance first. We keep a record of when, where and how it was served, with a copy on the tenant's page in AppFolio. If a case goes to court, the eviction attorneys we hire handle it. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units.

- 6614-R09-C2: For the units we manage, AEBP prepares and serves termination notices ourselves. Before a notice goes out, it's checked against current state law and the local ordinance for that city, because Oakland and Berkeley add requirements on top of state law. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units.

- 6614-R09-C3: When we serve a notice, we keep a record of when, where and how it was served, and a copy goes on the tenant's page in AppFolio. If the tenant doesn't pay, cure or move and the matter becomes an unlawful detainer, it goes to the eviction attorneys we hire. They file the case and handle service of the summons and complaint, which is where AB 747's three-attempt and photo rules apply. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units.

- 6614-R09-C4: Starting January 1, the complaint they file must state the date, time and location the notice was served. That's the record we already keep for every notice we serve, so it's in the tenant file before the case reaches them. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units.

- 6614-R09-C5: AEBP prepares it and checks it against current state law and the local ordinance — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units.

- 6614-R09-C6: AEBP serves it and records when, where and how; a copy goes on the tenant's AppFolio page — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units.

- 6614-R09-C7: Handled by the eviction attorneys we hire — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units.

- 6614-R09-C8: This is why, at All East Bay Properties, every notice is checked against current state law and the applicable local ordinance before it is served. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units.

- 6614-R09-C9: For the 600+ East Bay units we manage, AEBP prepares and serves termination notices, checks each one against current state law and the local ordinance, and keeps a record of when, where and how it was served. If a case goes to court, the eviction attorneys we hire handle it. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units.

## Article fixes

- Synchronize the embedded script with the 6761-R09-F01 correction before recording; the written local section already supplies the threshold.

- 6614-R09-P01: Watch the updated 2027 video.

- 6614-R09-P02: Video Transcript

## Production gates

Production gates: add the companion threshold caveat to its takeaway and BOTH embedded scripts, then synchronize the external master; record/upload; verify SRT against speech; relabel Script to Transcript only after verification; embed and add chapters on both pages. Confirm old YouTube video 2V_LMfjNFkI correction/unlisting. Validate production Gutenberg rendering, FAQ/Article/VideoObject schema, metadata, canonical/share/other links, mobile layout and featured image. Check final forms as appropriate, release-date consistency (November 30 update label), any GBP/social package and Brian’s final read-through. No publication approval is implied.

## Operating System improvements

- Combined responses must enumerate findings from both post folders. Round 08 incorrectly states no 6761 findings despite its separate round 07 review. Include 6761-R07-F01, P01 and P02 explicitly in the next response. Target: docs/07-Editorial-Automation.md

- Correct the reported Woodman residential/commercial misclassification in knowledge/laws/eviction-notice-timing.md in a separately authorized knowledge update. The current article citation is correctly qualified. Target: knowledge/laws/eviction-notice-timing.md

Next: address 6761-R09-F01 specifically and record round 10 dispositions for both posts. No repeat confirmation of the already documented LegInfo check is requested.
