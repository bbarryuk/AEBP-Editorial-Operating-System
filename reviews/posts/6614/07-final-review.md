# Round 07 final staged review — 6614

**HOLD — residual fixes and production gates.**

California Eviction Notice Requirements (2027): How to Serve a 3-Day, 30-Day & 60-Day Notice

Review date: November 28, 2026 (America/Los_Angeles). Standards: docs 01 v0.5, 02 v0.2, 03 v0.3, 07 v0.1; manifest v0.1; schema v0.1.0.

Reviewed staged files at c5f8398c8a9982a56d7f20e81ea6f00a523a1010, matching remote main before review. Local working tree was clean. Source HTML remains in reviews/posts/6614/ for BOTH posts. Read round 06 Markdown/JSON including the final addendum, compared all changes with round 05, and reconciled each prior finding. Standards/manifests/schema/knowledge files are unchanged since round 05. 6614-new.html SHA256 f1aaaeb564f6d57a76128c0e3ec4a1096135c366d13b371f510639c77547b934; 6761-new.html SHA256 8b5addba03b1f9093c436450d381aa018e33b22b60f27019089482ad65be420a. No WordPress retrieval, edits or publishing; no external recording master inspection.

## Previous findings

- 6614-R05-F01 — PARTIAL: corrected sections confirmed, but intro and universal step sequence remain R07-F01.

- 6614-R05-F02 — PARTIAL: Ellis example and scripts corrected; two categorical no-fault labels remain R07-F02.

- 6614-R05-F03 — CLOSED: each completed/attempted service, automatic stamp and explained exceptions are in both scripts; detailed text includes equivalent coordinates and door/entrance explanation. A short spoken GPS summary need not recite every permitted equivalent when the qualification and detailed written explanation are present.

- 6614-R05-V01 — CLOSED for the specified three-section verification request on documented human confirmation in the round 06 addendum: Brian confirmed CCP 1166 (2027 operative version), CCP 417.10 and Civil Code 1946.1(f). This reviewer did not independently access LegInfo successfully and does not expand the confirmation to every cited code/form.

- 6614-R05-F05 — CLOSED: the named unsupported frequency/prevalence claims are removed.

- 6614-R05-F08 — CLOSED: FAQ 3 limits UD to court-ordered eviction and distinguishes service completion from the response period.

- 6614-R05-F04 — CLOSED in parent: Berkeley/Oakland thresholds and Oakland tax attachments are present, including a nonpayment-section pointer; current local sources corroborate them.

- 6614-R05-P01 — OPEN production, R07-P01; additional static share-link problem R07-P03.

- 6614-R05-F06 — CLOSED: serialized and HTML FAQ class corrected; all eight questions use aebp-q.

- 6614-R05-F07 — CLOSED: Sources and closing cta-primary with /lets-talk/ are present.

- 6614-R05-P02 — OPEN production, R07-P02. Video Script is the correct current label.

## Evidence and verification

Evidence and limits: Current Berkeley and Oakland official guidance was reopened and confirms the local threshold and notice additions. DRE guidance and the Civil Code 1946.1(f) repository snapshot corroborate the mail alternative. Oakland’s official Ellis FAQ confirms a separate longer process. These checks support the remaining repeated-wording findings. The round 06 addendum records Brian’s November 28 confirmation of CCP 1166 (2027 operative version), 417.10 and Civil Code 1946.1(f); accepted as documented human verification, not represented as this reviewer’s own successful retrieval. A fresh CCP 1166 request still returned 403. Do not treat that access error alone as grounds to ask Brian to repeat the same confirmation. Other final issued forms and deployed output were not inspected.

New source-list note: Woodman Partners v. Sofa U Love is a commercial-tenancy/nonwaiver decision. The published opinion was checked; it does not establish automatic residential waiver. The body already says waiver depends on facts, so no new automatic-waiver finding is opened. For precision, label the citation “commercial partial-payment/nonwaiver example” or cite residential guidance for the residential discussion.

Static checks: block comment nesting and serialized JSON attributes parse without errors in both staged files. All eight main FAQ questions have aebp-q, both scripts match, Sources/cta-primary are present, and neither body has a dev-hosted image. The removed-image claim is closed for body images only; featured image 6754 was not inspected. Dev URLs DO remain in main social-share actions. These checks do not prove Gutenberg editor validation, valid rendered schema, live link destinations or mobile rendering.

Round 06 response metadata: 11 main finding IDs are listed; none of the seven companion IDs is explicitly enumerated. The addendum supersedes earlier requires_human wording for V01, while final human publication review remains required. The response repo.commit still references 5742642; this review anchors the actual staged snapshot at c5f8398 instead. Do not overwrite historical response files to conceal that provenance discrepancy.


- [Service methods](https://dre.ca.gov/publications/ResourceGuidebook/gb11_terminations.html)

- [Ellis notice](https://www.oaklandca.gov/files/assets/city/v/1/housing-comm-dev/documents/ellis-act-faqs-english.pdf)

- [Berkeley](https://rentboard.berkeleyca.gov/rights-responsibilities/evictions/just-cause-other-local-requirements)

- [Oakland](https://www.oaklandca.gov/Community/Housing-Programs-Support/Evictions-and-Tenant-Rights/Managing-Evictions-For-Landlords/Understanding-Evictions-in-Oakland)

- [Woodman opinion](https://caselaw.findlaw.com/court/ca-court-of-appeal/1072136.html)

- [CCP 1166 attempted](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CCP&sectionNum=1166.)

## Gates and findings

### GATE-LEGAL-ACCURACY — FAIL

#### 6614-R07-F01 — Type A

**Finding:** (2) serve it by one of the three methods in CCP §1162

**Root cause:** Carry-forward of 6614-R05-F01. Round 06 fixed Key Facts, Part 2, the 2027 summary and scripts, but the answer-first intro still makes the three methods mandatory for every California eviction notice. The numbered process also says every California eviction must follow this sequence. Civil Code 1946.1(f) permits certified/registered mail for notices under that section. Checked snapshot knowledge/sources/state/statutes/civ-1946.1.txt and DRE live guidance https://dre.ca.gov/publications/ResourceGuidebook/gb11_terminations.html.

**Replacement wording:** (2) use a service method authorized for that notice: CCP §1162 provides personal service, substituted service and post-and-mail subject to their statutory conditions; a 30- or 60-day notice under Civil Code §1946.1 may also be sent by certified or registered mail under subsection (f)

**Application / prevention:** Scan every repeated version, including intro, numbered steps, checklist, tables and both scripts, before closing the finding.

#### 6614-R07-F02 — Type A

**Finding:** no-fault → 30/60-Day Terminate

**Root cause:** Carry-forward of 6614-R05-F02. The detailed section and scripts now distinguish Ellis, but the numbered process and pre-service checklist still categorically map no-fault endings to 30/60 days. Oakland official Ellis FAQ confirms a separate longer process: https://www.oaklandca.gov/files/assets/city/v/1/housing-comm-dev/documents/ellis-act-faqs-english.pdf. Berkeley BMC 13.77.050 snapshot independently supports a separate process. Replace both repeated labels.

**Replacement wording:** no-fault → the notice and period required for the specific grounds; some use 30/60 days, while Ellis Act withdrawals follow a separate, longer process

**Application / prevention:** Scan every repeated version, including intro, numbered steps, checklist, tables and both scripts, before closing the finding.

### GATE-LOCAL-ACCURACY — PASS

### GATE-TECHNICAL-SEO — FAIL

#### 6614-R07-P01 — Type B

**Finding:** Video in production.

**Root cause:** Carried-forward production gate, not a newly discovered content error. Recording, SRT, embed, timestamps and deployed metadata/schema cannot be verified from these staged files. These are carried-forward production gates. No live WordPress content was consulted. The dated update in 6614 is November 30, later than the local review date November 28.

**Replacement wording:** Watch the updated 2027 video.

**Application / prevention:** Use the replacement only after recording from corrected copy, verifying captions/transcript, embedding on both pages, adding working chapters, and completing deployed-page QA. Retain Video Script until then.

#### 6614-R07-P03 — Type A

**Finding:** california-eviction-notice-types-service-rules-2026u0026text=

**Root cause:** Static production-link defect: serialized social-share URLs still point to dev.alleastbayproperties.com; X/Reddit/mail contain literal u0026 instead of parameter separators, and share titles still say 2026. Removing the two images did not remove all dev-hosted URLs. This is observable in the staged markup, not inferred from a live-page test.

**Replacement wording:** https://twitter.com/intent/tweet?url=https%3A%2F%2Falleastbayproperties.com%2Fcalifornia-eviction-notice-requirements-2026%2F&text=California%20Eviction%20Notice%20Requirements%20%282027%29

**Application / prevention:** Use the stable production article URL in every share action, construct real query parameters, and update share titles to 2027. Verify Facebook, X, LinkedIn, WhatsApp, Bluesky, Reddit and email links after application. Do not rename the article slug merely to change its year.

### GATE-COMPLIANCE-RISK — PASS

### GATE-ANECDOTE-INTEGRITY — PASS

### CORNERSTONE-STRUCTURE — PASS

### CORNERSTONE-AEBP-VOICE — PASS

### CORNERSTONE-COMPANION-VIDEO — FAIL

#### 6614-R07-P02 — Type B

**Finding:** Video Script

**Root cause:** Carried-forward production gate, not a newly discovered content error. The pre-recording label is correct and passes the literal-label rule at this stage. Actual recording/transcript correspondence is untested, so final publication clearance remains open; this is not an instruction to relabel now.

**Replacement wording:** Video Transcript

**Application / prevention:** Relabel only after comparing every paragraph and SRT cue with the final recording; otherwise keep Video Script.

## Scores (estimates)

- SCORE-SEO: 95/90 PASS. Working: Improved source list, local rules, notice/summons distinction and documented company workflow. Holding back: Residual repeated wording or companion omission plus unfinished production; estimates, not measured scores.

- SCORE-GEO: 94/95 FAIL. Working: Improved source list, local rules, notice/summons distinction and documented company workflow. Holding back: Residual repeated wording or companion omission plus unfinished production; estimates, not measured scores.

- SCORE-EEAT: 95/95 PASS. Working: Improved source list, local rules, notice/summons distinction and documented company workflow. Holding back: Residual repeated wording or companion omission plus unfinished production; estimates, not measured scores.

- SCORE-READABILITY: 93/90 PASS. Working: Improved source list, local rules, notice/summons distinction and documented company workflow. Holding back: Residual repeated wording or companion omission plus unfinished production; estimates, not measured scores.

- SCORE-CONVERSION: 95/85 PASS. Working: Improved source list, local rules, notice/summons distinction and documented company workflow. Holding back: Residual repeated wording or companion omission plus unfinished production; estimates, not measured scores.

- SCORE-OVERALL: 94/95 FAIL. Working: Improved source list, local rules, notice/summons distinction and documented company workflow. Holding back: Residual repeated wording or companion omission plus unfinished production; estimates, not measured scores.

## Strengths worth preserving

- Round 06 corrects the major local omissions and expressly acknowledges the prior Berkeley source-search error.

- Sources and closing CTA added; FAQ class fixed; dated body graphics removed.

- Both embedded scripts match and contain 417 whitespace-delimited words; photo and Ellis qualifications are materially improved.

- Brian’s specific live-source confirmation is documented; no unnecessary repeat approval is requested.

## Claim provenance

- 6614-R07-C1: At All East Bay Properties, we prepare and serve notices for the units we manage, and each one is checked against state law and the local ordinance first. We keep a record of when, where and how it was served, with a copy on the tenant's page in AppFolio. If a case goes to court, the eviction attorneys we hire handle it. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units. Documented internal confirmation; not AI owner_verified.

- 6614-R07-C2: For the units we manage, AEBP prepares and serves termination notices ourselves. Before a notice goes out, it's checked against current state law and the local ordinance for that city, because Oakland and Berkeley add requirements on top of state law. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units. Documented internal confirmation; not AI owner_verified.

- 6614-R07-C3: When we serve a notice, we keep a record of when, where and how it was served, and a copy goes on the tenant's page in AppFolio. If the tenant doesn't pay, cure or move and the matter becomes an unlawful detainer, it goes to the eviction attorneys we hire. They file the case and handle service of the summons and complaint, which is where AB 747's three-attempt and photo rules apply. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units. Documented internal confirmation; not AI owner_verified.

- 6614-R07-C4: Starting January 1, the complaint they file must state the date, time and location the notice was served. That's the record we already keep for every notice we serve, so it's in the tenant file before the case reaches them. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units. Documented internal confirmation; not AI owner_verified.

- 6614-R07-C5: AEBP prepares it and checks it against current state law and the local ordinance — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units. Documented internal confirmation; not AI owner_verified.

- 6614-R07-C6: AEBP serves it and records when, where and how; a copy goes on the tenant's AppFolio page — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units. Documented internal confirmation; not AI owner_verified.

- 6614-R07-C7: Handled by the eviction attorneys we hire — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units. Documented internal confirmation; not AI owner_verified.

- 6614-R07-C8: This is why, at All East Bay Properties, every notice is checked against current state law and the applicable local ordinance before it is served. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units. Documented internal confirmation; not AI owner_verified.

- 6614-R07-C9: For the 600+ East Bay units we manage, AEBP prepares and serves termination notices, checks each one against current state law and the local ordinance, and keeps a record of when, where and how it was served. If a case goes to court, the eviction attorneys we hire handle it. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units. Documented internal confirmation; not AI owner_verified.

## Article fixes

- 6614-R07-F01: (2) use a service method authorized for that notice: CCP §1162 provides personal service, substituted service and post-and-mail subject to their statutory conditions; a 30- or 60-day notice under Civil Code §1946.1 may also be sent by certified or registered mail under subsection (f)

- 6614-R07-F02: no-fault → the notice and period required for the specific grounds; some use 30/60 days, while Ellis Act withdrawals follow a separate, longer process

- 6614-R07-P01: Watch the updated 2027 video.

- 6614-R07-P03: https://twitter.com/intent/tweet?url=https%3A%2F%2Falleastbayproperties.com%2Fcalifornia-eviction-notice-requirements-2026%2F&text=California%20Eviction%20Notice%20Requirements%20%282027%29

- 6614-R07-P02: Video Transcript

## Remaining production gates

Remaining production gates: correct the identified text and synchronize both scripts and the recording master; record/upload, verify SRT and literal transcript, embed on both pages and add chapters; replace placeholders only when the video exists. Resolve old YouTube video 2V_LMfjNFkI correction/unlisting with Brian. Verify final forms as appropriate, deployed FAQ/Article/VideoObject schema, metadata, canonical/share URLs, links, mobile tables and featured image. Keep the November 30 update date consistent with actual release. GBP/social package and final Brian draft review remain outside this staged-only pass. A text correction does not constitute publication approval.

## Operating System improvements

- Enumerate companion finding IDs in combined responses and scan all repeated claims before stating that every occurrence is fixed. No schema change is required to include companion IDs in the existing finding_id strings. Target: docs/07-Editorial-Automation.md

Next handoff: address the narrow residual findings and record round 08 dispositions for both posts; do not re-open closed findings without new evidence.
