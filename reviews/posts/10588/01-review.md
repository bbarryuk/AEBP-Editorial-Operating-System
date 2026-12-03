# Editorial Review — Post 10588

**Berkeley Security Deposit Interest for 2026: 0.6%, Due by January 31 (How to Calculate and Pay It)**

Recommendation: **HOLD PENDING FIXES**. Review mode: **Pre-Publish Audit**.

Reviewed 2026-12-03T01:47:25.777Z (local date 2026-12-02, America/Los_Angeles). Reviewer: Codex / GPT-6.
Repository baseline: `3fea4d1e98041f9492d5e57855c06b062559ece6`, clean checkout matching origin/main before artifact creation.
Standards: docs/01 v0.5; docs/02 v0.2 (updated October 30); docs/03 v0.3; docs/07 v0.1; monday-cornerstone-review.md 0.1. Weekly protocol and both JSON schemas read.
WordPress: draft; post_modified 2026-12-02 17:39:19 site-local; REST modified_gmt 2026-12-03T01:39:19Z; predecessor revision 10594.

## Gates

- **GATE-LEGAL-ACCURACY: FAIL** — 10588-F01
- **GATE-LOCAL-ACCURACY: PASS**
- **GATE-TECHNICAL-SEO: FAIL** — 10588-F03, 10588-F05
- **GATE-COMPLIANCE-RISK: PASS**
- **GATE-ANECDOTE-INTEGRITY: FAIL** — 10588-F02
- **CORNERSTONE-STRUCTURE: FAIL** — 10588-F04
- **CORNERSTONE-AEBP-VOICE: PASS**
- **CORNERSTONE-COMPANION-VIDEO: PASS**

Local accuracy passes on current official Berkeley sources. Compliance passes: this is general education, not advice based on a reader’s individual facts. CORNERSTONE-AEBP-VOICE passes on the documented anecdote, while the separate universal table claims fail anecdote integrity. CORNERSTONE-COMPANION-VIDEO PASS means the required separate review was performed (10590); it does not mean the video is publishable.

## Findings

### 10588-F01 — Type B

- **Finding:** Small checks tend to go uncashed, and years later that money has to be turned over to the state.
- **Root Cause:** The real AEBP experience is documented, but the separate general legal obligation has no identifiable public source in either draft. EVD-CITATION-REQUIREMENT applies even inside a script. State Controller guidance supports a conditional claim (https://www.sco.ca.gov/upd_reporting_portal_faq.html).
- **Fix:** Replace in both scripts: "Small checks can go uncashed. If the money remains unclaimed for the applicable period, California’s unclaimed-property rules can require reporting and transfer to the state. A rent credit avoids an outstanding check." Add to Sources/Resources: "Unclaimed checks — California State Controller, Reporting Unclaimed Property FAQs (state-law guidance): https://www.sco.ca.gov/upd_reporting_portal_faq.html". In the blog observation, replace the blanket escheat sentence with the same conditional wording; preserve the documented experience.
- **Future Prevention:** Check every legal claim embedded inside anecdotes separately from the anecdote’s provenance.

### 10588-F02 — Type B

- **Finding:** Done for every Berkeley unit we manage
- **Root Cause:** The comparison table expands the documented conditional ledger-credit practice into universal operational promises. The log does not establish every managed Berkeley unit, move-out-accounting workflow, checks before every January increase notice, or January-statement timing. This is an evidence gap, not proof that those services do not occur. EVD-ANECDOTE-INTEGRITY / STD-HONEST.
- **Fix:** Replace heading "AEBP Handles It vs. You Handle It" with "Deposit-Interest Checklist: Confirm Who Handles Each Step". Replace column heading "If AEBP manages the property" with "Confirm with your manager or owner". Replace that column’s five cells, in order, with: "Who checks the new Rent Board rate?"; "Who calculates interest for each covered tenancy?"; "Who makes the payment or rent credit and records it?"; "Who includes accrued interest in move-out accounting?"; "Who checks AGA eligibility before an increase?". Replace "The tenant sees it on their January statement" with "The credit leaves a dated ledger record". Alternatively retain the original only with an identifiable internal record covering each expanded promise.
- **Future Prevention:** Keep confirmed experience scoped to the recorded facts; do not broaden it into universal service promises.

### 10588-F03 — Type A/B

- **Finding:** 🎥 Video in production. It will appear here once it's live.
- **Root Cause:** A missing embed is directly observed in raw blocks; final render, playable media, transcript/audio match and generated schema are not verified. skills/monday-cornerstone.md Step 6 requires the embed on both pages. Web reads of both draft permalinks returned inaccessible. This is a publication dependency, not a finding that WordPress lacks schema or that draft-stage placeholders are improper.
- **Fix:** Once a real YouTube ID is available, replace the production placeholder with a native wp:shortcode block containing [lite_youtube videoid="ACTUAL_VERIFIED_YOUTUBE_ID" title="Berkeley Security Deposit Interest 2026 Explained"]. ACTUAL_VERIFIED_YOUTUBE_ID is an explicit production dependency, not a value to publish. Keep "Video Script" until checked against the final audio, then use "Video Transcript". Remove "Chapter timestamps will be added once the video is live." only when actual verified chapter links replace it. Verify rendered preview, Gutenberg validity, canonical URLs, author/date fields and applicable schema before clearing this finding.
- **Future Prevention:** Treat draft copy review and final media/render checks as distinct completion requirements; never infer a renderer failure from missing raw JSON-LD.

### 10588-F04 — Type A

- **Finding:** Checklist for each Berkeley tenancy
- **Root Cause:** CORNERSTONE-STRUCTURE explicitly orders the AEBP observation before the Before You [Act] checklist and FAQ. The useful existing checklist is earlier inside the payment section, before the observation. This is a required-order failure, not a missing-checklist assertion.
- **Fix:** Move the existing checklist block intact to follow the AEBP observation/comparison section and precede the FAQ. Replace its heading with "Before You Pay Berkeley Deposit Interest". Add the lead-in "Payment requirements come from the Rent Board; written notices and recordkeeping below are recommended best practices." Preserve the checked formula and timing.
- **Future Prevention:** Validate ordered cornerstone sections, not only their presence.

### 10588-F05 — Type A

- **Finding:** Watch the video version</a>, with chapter links and a full transcript.
- **Root Cause:** The blog promises existing chapters/transcript while its companion explicitly says video and chapter timestamps are in production. A script is not a verified transcript (VIDEO-TRANSCRIPT-LITERAL).
- **Fix:** Until the video is finalized, replace the whole prefer-video sentence with "A companion video is in production; the draft script is below." After production and verification, restore the watch link only when chapters and the literal transcript exist.
- **Future Prevention:** Check promotional promises against the companion’s current production state.

## Scores

All values are editorial estimates, not calibrated measurements. Overall is a holistic estimate, not an arithmetic average. Passing scores cannot override failed gates.

| Category | Estimate | Minimum | Result | Working | Holding back |
|---|---:|---:|---|---|---|
| SCORE-SEO | 89 | 90 | FAIL | Descriptive topic, filled Yoast fields, internal links and author present. | Final rendering/schema checks and media incomplete; blog title emphasizes backstop rather than December payment. |
| SCORE-GEO | 92 | 95 | FAIL | Answer-led practical facts and consistent math. | Unclaimed-property sourcing and confidence-label gaps; video’s promised medium is unfinished. |
| SCORE-EEAT | 90 | 95 | FAIL | Recorded AEBP experience, named author and primary Rent Board sources. | Unclaimed-property citation missing; universal comparison promises need evidence. |
| SCORE-READABILITY | 93 | 90 | PASS | Short sections, clear worked numbers and accessible script. | Repeated timing/penalty language; blog checklist order and production copy need cleanup. |
| SCORE-CONVERSION | 88 | 85 | PASS | Relevant Berkeley CTA; live production conversion path. | Unfinished video experience and unsupported universal service promises. |
| SCORE-OVERALL | 90 | 95 | FAIL | Strong verified local core and matching scripts. | Unresolved gates prevent publication regardless of scores. |

## Strengths Worth Preserving

- Verified Berkeley annual rate, scope, timing and penalty distinctions; preserve December as normal payment timing and January 31 as backstop.
- Documented ledger-credit anecdote is a specific practitioner insight; preserve it without expanding its scope.
- Blog and companion scripts exactly match and correctly say Video Script before recording.
- Five FAQ questions, worked hypothetical deposits, sources and final CTA are present.

## Primary-source verification

Primary sources checked on 2026-12-02 America/Los_Angeles:
- [Berkeley 2026 interest / 2027 AGA notice](https://rentboard.berkeleyca.gov/elected-rent-board/news/2027-aga-published-and-2026-security-deposit-interest-payment): confirms 0.6%, covered-unit scope, December payment or January 2027 credit, January 31 penalty backstop, 10% deduction during 2027, and 2.5% AGA with eligibility conditions; notice attributes restrictions to Regulations 704, 1100 and 1147. Those regulations were verified through this official agency explanation, not independently retrieved regulation text.
- [Berkeley calculator guidance](https://rentboard.berkeleyca.gov/rights-responsibilities/security-deposits/security-deposit-interest-calculator): November–October year; first-payment months; annual and move-out rules; October/November 2026 move-out rate 0.6%; 2024/2025/2026 history 1.2/0.9/0.6%. Arithmetic independently checked: $3,000 × .006 = $18; six months = $9; $5,000 = $30; 10% deductions $300/$500.
- [BMC 13.76.070](https://berkeley.municipal.codes/BMC/13.76.070): live ordinance agrees with repo snapshot knowledge/sources/local/berkeley/bmc-13.76-rent-stabilization-just-cause.txt, section 13.76.070, on interest and December return.
- [2025 notice](https://rentboard.berkeleyca.gov/elected-rent-board/news/2026-aga-published-and-2025-security-deposit-interest-payment-due-soon): 0.9% prior rate confirmed.
- [Holiday closure notice](https://rentboard.berkeleyca.gov/elected-rent-board/news/rent-board-holiday-office-closure-2026-2027): December 21, 2026–January 1, 2027 public closure confirmed.
- [State Controller reporting FAQ](https://www.sco.ca.gov/upd_reporting_portal_faq.html) and [reporting guidance](https://sco.ca.gov/upd_rptg.html): uncashed checks can be reportable after applicable dormancy/reporting requirements. Draft lacks this source; avoid suggesting every outstanding check transfers automatically solely because years elapsed. Live CCP 1520 retrieval failed; no claim of statutory-text verification.
- knowledge/company/anecdote-log.md, 2026-08-26 Berkeley deposit-interest entry and September 4 clarification: documented owner-held deposits, November calculation/credit practice and uncashed-check experience. AI provenance is documented, never owner_verified.
- knowledge/company/overview.md last_verified 2026-10-18 / next_review 2026-11-18 is overdue; knowledge/llms.txt is the October snapshot. [Live company llms.txt](https://alleastbayproperties.com/llms.txt), generated December 1, confirms since-2005 service and Berkeley compliance. No fee or portfolio-count claim is needed for these drafts.
- knowledge/sources/local/berkeley/guidance/security-deposit-interest.txt sections Annual payment, Move-out payment, Penalty, and Calculator were read. Snapshot still shows December 2025 rate and September 2026 move-out rate and an incomplete official URL. Current claims reconciled against live sources above; snapshot maintenance remains a separate OS follow-up. No standards/knowledge files changed.

## Claim provenance

- **10588-C01 — documented:** “AEBP rarely holds security deposits itself. Most of our owners hold them.” Source: knowledge/company/anecdote-log.md — 2026-08-26 Berkeley deposit-interest entry. Documented internal evidence, not an AI assertion of owner verification. Repeated/near-identical script and FAQ variants share this provenance; legal sourcing remains separately checked under F01.
- **10588-C02 — documented:** “Where we do handle it, we calculate each tenant's interest in November, as soon as the Rent Board posts the new rate, and apply it as a credit on the tenant's rent ledger rather than mailing a check.” Source: knowledge/company/anecdote-log.md — 2026-08-26 entry and 2026-09-04 clarification. Documented internal evidence, not an AI assertion of owner verification. Repeated/near-identical script and FAQ variants share this provenance; legal sourcing remains separately checked under F01.
- **10588-C03 — documented:** “We do it that way for a practical reason we learned the hard way: small interest checks often never get cashed.” Source: knowledge/company/anecdote-log.md — 2026-08-26 entry. Documented internal evidence, not an AI assertion of owner verification. Repeated/near-identical script and FAQ variants share this provenance; legal sourcing remains separately checked under F01.
- **10588-C04 — documented:** “AEBP has managed East Bay rentals since 2005, including Berkeley Rent Board compliance: registration, AGA notices and annual deposit interest.” Source: knowledge/company/overview.md; knowledge/company/anecdote-log.md; live https://alleastbayproperties.com/llms.txt. Documented internal evidence, not an AI assertion of owner verification. Repeated/near-identical script and FAQ variants share this provenance; legal sourcing remains separately checked under F01.
- **10588-C05 — unverified:** “Done for every Berkeley unit we manage” Source: not established. Scope not established by the internal record; narrow/remove or document (F02).
- **10588-C06 — unverified:** “Included in the move-out deposit accounting” Source: not established. Scope not established by the internal record; narrow/remove or document (F02).
- **10588-C07 — unverified:** “Checked before any January 1 increase notice” Source: not established. Scope not established by the internal record; narrow/remove or document (F02).
- **10588-C08 — unverified:** “The tenant sees it on their January statement” Source: not established. Scope not established by the internal record; narrow/remove or document (F02).
- **10588-C09 — documented:** “We check the Rent Board in November” Source: knowledge/company/anecdote-log.md — 2026-08-26 entry. Documented internal evidence, not an AI assertion of owner verification. Repeated/near-identical script and FAQ variants share this provenance; legal sourcing remains separately checked under F01.
- **10588-C10 — documented:** “Credit on the tenant's rent ledger, with a dated record” Source: knowledge/company/anecdote-log.md — 2026-08-26 entry. Documented internal evidence, not an AI assertion of owner verification. Repeated/near-identical script and FAQ variants share this provenance; legal sourcing remains separately checked under F01.
- **10588-C11 — documented:** “If you don't want to track this every year, we'll handle it.” Source: knowledge/company/overview.md — core services; anecdote-log.md — Berkeley practice. Documented internal evidence, not an AI assertion of owner verification. Repeated/near-identical script and FAQ variants share this provenance; legal sourcing remains separately checked under F01.

## Cross-page consistency and review limits

Pre-Publish Audit of the two requested WordPress drafts only. No WordPress edits or publishing. Native block markup, meta, terms, author and thumbnail reviewed; no authenticated frontend rendering or visual/mobile verification was available. Blog REST Yoast output contains Article/WebPage schema but a draft datePublished of -0001-11-30T00:00:00+00:00; this is a final-render check, not proof of a production defect. No claim that FAQPage or VideoObject is absent on the rendered page. Production /lets-talk/, Berkeley compliance guide, 2027 rent-increase guide, 21-day deposit guide and deposit-holder tip all resolved; staged draft reciprocal slugs/UTM links match but final canonical destinations remain unverified. Both script blocks are byte-identical, about 294 spoken words. Script labeling is correct pre-recording. No recording/SRT provided, so literal transcript/audio verification is pending. GBP copy is outside the two-post scope and unavailable: CORNERSTONE-GBP-CONSISTENCY is NOT REVIEWED and package-level GBP clearance is not granted. Local calendar review date 2026-12-02; no publication Monday/date inferred. Source checks and limitations are detailed below. No repo source changes beyond four review artifacts. First review: both per-post directories absent at checked HEAD.
WordPress post_modified supplied in site local time: 2026-12-02 17:39:19. REST read additionally supplied modified_gmt and predecessor revision 10594.

## Article fixes

- **10588-F01:** apply the literal Fix above; retain a disposition for this ID.
- **10588-F02:** apply the literal Fix above; retain a disposition for this ID.
- **10588-F03:** apply the literal Fix above; retain a disposition for this ID.
- **10588-F04:** apply the literal Fix above; retain a disposition for this ID.
- **10588-F05:** apply the literal Fix above; retain a disposition for this ID.

## Operating System improvements

- Type C follow-up: Refresh security-deposit-interest snapshot, exact official URL, manifest.json and sources README to the verified current rate table in a separately authorized maintenance round. Current draft figures were reconciled live; stale snapshot is not itself proof of a content error. Target: `knowledge/sources/local/berkeley/guidance/security-deposit-interest.txt`.
- Type C follow-up: Refresh overdue company overview/llms snapshot; retain accurate company versus individual DRE attribution and current units/fees wording in generated site metadata. Target: `knowledge/company/overview.md`.
- Type C follow-up: Make the active schema version explicit. Current schema file has no version declaration; 1.0.0 below follows existing initial-review artifacts, not an invented schema revision. Target: `automation/schemas/review.schema.json`.
- Type C follow-up: Resolve the placeholder schema manifest with actual authenticated rendered-page checks; avoid inferring missing FAQ schema from raw blocks. Target: `reviews/schema-review.md`.

## Handoff to Claude

Read `reviews/posts/10588/01-review.json`; create `02-revision-response.json` (and human-readable companion) with one disposition per finding under the current revision-response schema. No review finding has been applied to WordPress. Evidence-dependent items may be narrowed using the supplied copy; retaining expanded claims requires documented support. Production and rendered checks remain explicit dependencies. Re-review the live revised draft and both scripts before any publish recommendation. Brian’s final reading remains required.
