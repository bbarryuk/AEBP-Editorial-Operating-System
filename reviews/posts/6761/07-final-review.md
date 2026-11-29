# Round 07 final staged review — 6761

**HOLD — residual fixes and production gates.**

How to Serve a California Eviction Notice in 2027 (Video)

Review date: November 28, 2026 (America/Los_Angeles). Standards: docs 01 v0.5, 02 v0.2, 03 v0.3, 07 v0.1; manifest v0.1; schema v0.1.0.

Reviewed staged files at c5f8398c8a9982a56d7f20e81ea6f00a523a1010, matching remote main before review. Local working tree was clean. Source HTML remains in reviews/posts/6614/ for BOTH posts. Read round 06 Markdown/JSON including the final addendum, compared all changes with round 05, and reconciled each prior finding. Standards/manifests/schema/knowledge files are unchanged since round 05. 6614-new.html SHA256 f1aaaeb564f6d57a76128c0e3ec4a1096135c366d13b371f510639c77547b934; 6761-new.html SHA256 8b5addba03b1f9093c436450d381aa018e33b22b60f27019089482ad65be420a. No WordPress retrieval, edits or publishing; no external recording master inspection.

## Previous findings

- 6761-R05-F01 — CLOSED: companion takeaway and script include certified/registered mail for 30/60-day notices.

- 6761-R05-F02 — CLOSED: companion takeaway and script distinguish the longer Ellis process.

- 6761-R05-F03 — CLOSED: each completed/attempted service, automatic stamp and explained exceptions are in both scripts; detailed text includes equivalent coordinates and door/entrance explanation. A short spoken GPS summary need not recite every permitted equivalent when the qualification and detailed written explanation are present.

- 6761-R05-V01 — CLOSED for the specified three-section verification request on documented human confirmation in the round 06 addendum: Brian confirmed CCP 1166 (2027 operative version), CCP 417.10 and Civil Code 1946.1(f). This reviewer did not independently access LegInfo successfully and does not expand the confirmation to every cited code/form.

- 6761-R05-F04 — PARTIAL: parent local omissions corrected, but requested companion caveat absent; R07-F01.

- 6761-R05-P01 — OPEN production, R07-P01.

- 6761-R05-P02 — OPEN production, R07-P02. Video Script is the correct current label.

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

### GATE-LEGAL-ACCURACY — PASS

### GATE-LOCAL-ACCURACY — FAIL

#### 6761-R07-F01 — Type A

**Finding:** Unpaid rent still gets a 3-day notice to pay rent or quit

**Root cause:** Carry-forward of 6761-R05-F04. The parent now includes the local thresholds, so the linked-guide dependency is resolved. But the companion still has no local-coverage/threshold caveat, and its categorical nonpayment takeaway and shared spoken script remain unqualified. Round 06 lists only the 11 main-post IDs and missed this companion-only requested change. Rechecked current Berkeley and Oakland guidance: https://rentboard.berkeleyca.gov/rights-responsibilities/evictions/just-cause-other-local-requirements and https://www.oaklandca.gov/Community/Housing-Programs-Support/Evictions-and-Tenant-Rights/Managing-Evictions-For-Landlords/Understanding-Evictions-in-Oakland.

**Replacement wording:** Nonpayment generally calls for a 3-day notice to pay rent or quit, subject to applicable protections. Covered Oakland and Berkeley tenancies have minimum unpaid-rent thresholds; confirm coverage and the current threshold before serving.

**Application / prevention:** Add the qualification to the companion takeaway and both matching scripts; synchronize the external recording master. Each companion finding needs its own disposition, even in a combined response.

### GATE-TECHNICAL-SEO — FAIL

#### 6761-R07-P01 — Type B

**Finding:** Video in production.

**Root cause:** Carried-forward production gate, not a newly discovered content error. Recording, SRT, embed, timestamps and deployed metadata/schema cannot be verified from these staged files. These are carried-forward production gates. No live WordPress content was consulted. The dated update in 6614 is November 30, later than the local review date November 28.

**Replacement wording:** Watch the updated 2027 video.

**Application / prevention:** Use the replacement only after recording from corrected copy, verifying captions/transcript, embedding on both pages, adding working chapters, and completing deployed-page QA. Retain Video Script until then.

### GATE-COMPLIANCE-RISK — PASS

### GATE-ANECDOTE-INTEGRITY — PASS

### VIDEO-TRANSCRIPT-LITERAL — FAIL

#### 6761-R07-P02 — Type B

**Finding:** Video Script

**Root cause:** Carried-forward production gate, not a newly discovered content error. The pre-recording label is correct and passes the literal-label rule at this stage. Actual recording/transcript correspondence is untested, so final publication clearance remains open; this is not an instruction to relabel now.

**Replacement wording:** Video Transcript

**Application / prevention:** Relabel only after comparing every paragraph and SRT cue with the final recording; otherwise keep Video Script.

### VIDEO-CONSISTENCY — PASS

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

- 6761-R07-C1: For the 600+ East Bay units we manage, AEBP prepares and serves termination notices, checks each one against current state law and the local ordinance, and keeps a record of when, where and how it was served. If a case goes to court, the eviction attorneys we hire handle it. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units. Documented internal confirmation; not AI owner_verified.

- 6761-R07-C2: At All East Bay Properties, we prepare and serve notices for the units we manage, and each one is checked against state law and the local ordinance first. We keep a record of when, where and how it was served, with a copy on the tenant's page in AppFolio. If a case goes to court, the eviction attorneys we hire handle it. — documented; knowledge/company/anecdote-log.md, November 12 and 28, 2026; knowledge/company/overview.md for 600+ units. Documented internal confirmation; not AI owner_verified.

## Article fixes

- 6761-R07-F01: Nonpayment generally calls for a 3-day notice to pay rent or quit, subject to applicable protections. Covered Oakland and Berkeley tenancies have minimum unpaid-rent thresholds; confirm coverage and the current threshold before serving.

- 6761-R07-P01: Watch the updated 2027 video.

- 6761-R07-P02: Video Transcript

## Remaining production gates

Remaining production gates: correct the identified text and synchronize both scripts and the recording master; record/upload, verify SRT and literal transcript, embed on both pages and add chapters; replace placeholders only when the video exists. Resolve old YouTube video 2V_LMfjNFkI correction/unlisting with Brian. Verify final forms as appropriate, deployed FAQ/Article/VideoObject schema, metadata, canonical/share URLs, links, mobile tables and featured image. Keep the November 30 update date consistent with actual release. GBP/social package and final Brian draft review remain outside this staged-only pass. A text correction does not constitute publication approval.

## Operating System improvements

- Enumerate companion finding IDs in combined responses and scan all repeated claims before stating that every occurrence is fixed. No schema change is required to include companion IDs in the existing finding_id strings. Target: docs/07-Editorial-Automation.md

Next handoff: address the narrow residual findings and record round 08 dispositions for both posts; do not re-open closed findings without new evidence.
