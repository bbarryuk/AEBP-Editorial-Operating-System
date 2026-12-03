# Follow-up Editorial Review — Post 10588

**Berkeley Security Deposit Interest for 2026: 0.6%, Due by January 31 (How to Calculate and Pay It)**

**Copy findings cleared; HOLD pending production/render verification.**

Review mode: Pre-Publish Audit. Reviewer: Codex / GPT-6. Timestamp: 2026-12-03T02:02:46.165Z; local review date 2026-12-02 (America/Los_Angeles).
Baseline: `e0888df495ba244edf184eb4519c52e6bf7b6e5b`. Standards: docs/01 v0.5; docs/02 v0.2 (October 30 update); docs/03 v0.3; docs/07 v0.1; monday-cornerstone-review.md 0.1. Weekly review protocol and both schema contracts unchanged.

## Prior findings and Claude dispositions

| Finding | Result | Verified evidence |
|---|---|---|
| 10588-F01 | CLOSED | Conditional escheat wording is present in the observation and both scripts; SCO FAQ linked and labeled state guidance. |
| 10588-F02 | CLOSED | All five comparison cells are now responsibility questions; the January-statement assertion is replaced by a dated ledger record. C05–C08 are removed, not verified. |
| 10588-F03 | OPEN — requires_human | Production placeholder remains; no player/SRT/render evidence. Carried forward unchanged in scope. |
| 10588-F04 | CLOSED | Before You Pay checklist now follows the observation/comparison and precedes FAQ, with the best-practice lead-in. |
| 10588-F05 | CLOSED | Premature watch/chapters/transcript promise replaced by accurate production notice. |

## Gates

- **GATE-LEGAL-ACCURACY: PASS**
- **GATE-LOCAL-ACCURACY: PASS**
- **GATE-TECHNICAL-SEO: FAIL** — 10588-F03
- **GATE-COMPLIANCE-RISK: PASS**
- **GATE-ANECDOTE-INTEGRITY: PASS**
- **CORNERSTONE-STRUCTURE: PASS**
- **CORNERSTONE-AEBP-VOICE: PASS**
- **CORNERSTONE-COMPANION-VIDEO: PASS**

Companion-review PASS means 10590 received its own review, not that the package is publishable. Anecdote gate now passes because the expanded claims were removed; no owner verification was inferred.

## Open finding — 10588-F03 (Type B, production evidence)

- **Finding:** 🎥 Video in production. It will appear here once it's live.
- **Root Cause:** Carried forward from round 01, explicitly requires_human in Claude’s round 02 response. Appropriate draft-stage placeholder; not a copy defect. No completed recording, verified YouTube ID, SRT/audio comparison or rendered-page evidence is available. Native blocks contain no player. Public reads of the draft permalink remain inaccessible, so schema/canonical/visual validity cannot be cleared.
- **Fix:** Keep "Video Script" and the production placeholder while the recording is pending. When a verified video exists, replace the placeholder with a native wp:shortcode block: [lite_youtube videoid="ACTUAL_VERIFIED_YOUTUBE_ID" title="Berkeley Security Deposit Interest 2026 Explained"]. The ID is an explicit dependency, not text to publish. After comparing every paragraph with the recording/SRT, use "Video Transcript" only for the actual spoken text. Add verified chapters on 10590, restore the blog’s watch link only when available, and verify both rendered pages, links, canonical URLs, dates, author and applicable schema. No fabricated ID or transcript.
- **Future Prevention:** Separate copy clearance from production completion and retain requires_human until the production evidence exists.

Claude’s classification as a production dependency is accepted. This is not a request to rewrite correct draft copy or to invent media. The required pre-publish technical gate remains unpassed.

## Scores

Estimates, not calibrated measurements. Overall is holistic, not an arithmetic average. Remaining SEO/overall shortfalls reflect unfinished production and validation, not new prose findings.

| Category | Estimate | Minimum | Status | Working | Holding back |
|---|---:|---:|---|---|---|
| SCORE-SEO | 89 | 90 | FAIL | Yoast fields, descriptive titles, author and required internal links remain present. | Final player and rendered-page/schema verification pending. |
| SCORE-GEO | 95 | 95 | PASS | Clear rate/interest-year explanation, formula, local scope and source labels. | None identified in the written copy; actual video and chapters remain pending under technical gate. |
| SCORE-EEAT | 96 | 95 | PASS | SCO citation added; company experience documented; unsupported expanded promises removed. | None identified in current written copy. |
| SCORE-READABILITY | 95 | 90 | PASS | Short sections, practical checklist and clear matching scripts. | No blocking prose issue found. |
| SCORE-CONVERSION | 90 | 85 | PASS | Relevant Berkeley CTA and previously checked live /lets-talk/ destination. | Playback remains unavailable until production completes. |
| SCORE-OVERALL | 94 | 95 | FAIL | All legal, local, compliance and anecdote gates pass; no new copy regression found. | Production/render dependency remains open, so no publish recommendation. |

## Strengths Worth Preserving

- Clear December payment / January 31 backstop distinction and verified worked arithmetic.
- Sourced conditional unclaimed-property language with law/company-practice labels.
- Documented AEBP ledger-credit experience retained without unsupported universal promises.
- Matching pre-recording scripts; blog interest-year clarification and corrected checklist order.

## Claim provenance

- **10588-C01, documented:** “AEBP rarely holds security deposits itself. Most of our owners hold them.” Source: knowledge/company/anecdote-log.md — 2026-08-26 Berkeley deposit-interest entry. Documented in the cited internal record; no AI owner_verified assignment. Matching script/FAQ paraphrases are covered by the same record. No unresolved first-person claim remains in the current draft.
- **10588-C02, documented:** “Where we do handle it, we calculate each tenant's interest in November, as soon as the Rent Board posts the new rate, and apply it as a credit on the tenant's rent ledger rather than mailing a check.” Source: knowledge/company/anecdote-log.md — 2026-08-26 entry and 2026-09-04 clarification. Documented in the cited internal record; no AI owner_verified assignment. Matching script/FAQ paraphrases are covered by the same record. No unresolved first-person claim remains in the current draft.
- **10588-C03, documented:** “We do it that way for a practical reason we learned the hard way: small interest checks often never get cashed.” Source: knowledge/company/anecdote-log.md — 2026-08-26 entry. Documented in the cited internal record; no AI owner_verified assignment. Matching script/FAQ paraphrases are covered by the same record. No unresolved first-person claim remains in the current draft.
- **10588-C04, documented:** “AEBP has managed East Bay rentals since 2005, including Berkeley Rent Board compliance: registration, AGA notices and annual deposit interest.” Source: knowledge/company/overview.md; knowledge/company/anecdote-log.md; live https://alleastbayproperties.com/llms.txt. Documented in the cited internal record; no AI owner_verified assignment. Matching script/FAQ paraphrases are covered by the same record. No unresolved first-person claim remains in the current draft.
- **10588-C11, documented:** “If you don't want to track this every year, we'll handle it.” Source: knowledge/company/overview.md — core services; anecdote-log.md — Berkeley practice. Documented in the cited internal record; no AI owner_verified assignment. Matching script/FAQ paraphrases are covered by the same record. No unresolved first-person claim remains in the current draft.
- **10588-C12, documented:** “AEBP uses a rent-ledger credit for this reason: it can't go uncashed.” Source: knowledge/company/anecdote-log.md — 2026-08-26 Berkeley deposit-interest entry. FAQ paraphrase of the same documented ledger-credit practice.

## Source verification

Sources re-opened during this follow-up: [State Controller FAQ](https://www.sco.ca.gov/upd_reporting_portal_faq.html), [2026 interest / 2027 AGA notice](https://rentboard.berkeleyca.gov/elected-rent-board/news/2027-aga-published-and-2026-security-deposit-interest-payment), and [Rent Board calculator guidance](https://rentboard.berkeleyca.gov/rights-responsibilities/security-deposits/security-deposit-interest-calculator). They support the revised conditional unclaimed-property sentence and unchanged Berkeley rate, timing, scope, penalty and AGA claims. Earlier same-session ordinance, prior-rate, closure and company verification remains recorded in 01-review; those claims did not change. The added In Short November 1, 2025–October 31, 2026 range is supported by the official interest-year guidance. Repo source snapshots and anecdote log are unchanged from the prior review; historical rate snapshot remains reconciled against live guidance, not silently treated as current.

## Cross-page consistency

Cross-page check: full scripts are byte-identical (295 words after stripping markup); both correctly say Video Script. Body/takeaways/resources/CTA reviewed line-by-line for revised claims; no factual drift found. Native Gutenberg comment nesting balanced, not a claim of editor serialization validation. Blog’s companion watch link is intentionally withheld pending production; restore only after the destination exists. Existing source/deep-dive/conversion links and metadata retained; production link checks from round 01 remain applicable. Both draft frontend URLs again inaccessible via web reader: no new rendered schema, mobile, canonical or playback validation. The earlier Yoast draft date issue remains a final-render check, not a proven production defect. GBP remains outside this two-post review and NOT REVIEWED; no package-wide GBP approval. No WordPress changes or publishing performed by this reviewer.

## Review references and limits

Reviewed live AEBP-Dev full snapshot, post_modified 2026-12-02 17:54:53 (site-local). Snapshot did not return revision ID or GMT; JSON fields are null. Claude’s response separately reports a matching UTC time but it is not substituted for connector evidence. Repo baseline e0888df495ba244edf184eb4519c52e6bf7b6e5b, fresh clean detached checkout matching fetched origin/main before writing; only round-01/02 review files changed since the previous standards baseline. Current standards/protocol/manifests/schemas are byte-unchanged from the versions read in round 01. Both response JSONs validate against the current response schema, reference the correct prior review/timestamps, and answer every previous finding. Both set requires_human_review true. Their schema_version 0.1.0 differs from review artifacts' conventional 1.0.0; active schema declares no own version and accepts either. Existing OS version-declaration follow-up remains, not a content blocker. No rejected or unanswered findings. In 10588 response, C05–C08 retain unverified with action removed: the claims are actually absent, so they are not live unresolved claims.

## Article fixes

- **10588-F03 only:** finish production and final rendered-page checks described above. No additional copy revision requested.
- Record the production evidence against this finding when available, preserving the requires_human status until resolved. Next response is `04-revision-response.*`; next reviewer pair is `05-final-review.*`.

## Operating System improvements

- Carried forward, not newly introduced or edited: Refresh security-deposit-interest snapshot, exact official URL, manifest.json and sources README to the verified current rate table in a separately authorized maintenance round. Current draft figures were reconciled live; stale snapshot is not itself proof of a content error. Target: `knowledge/sources/local/berkeley/guidance/security-deposit-interest.txt`.
- Carried forward, not newly introduced or edited: Refresh overdue company overview/llms snapshot; retain accurate company versus individual DRE attribution and current units/fees wording in generated site metadata. Target: `knowledge/company/overview.md`.
- Carried forward, not newly introduced or edited: Make the active schema version explicit. Current schema file has no version declaration; 1.0.0 below follows existing initial-review artifacts, not an invented schema revision. Target: `automation/schemas/review.schema.json`.
- Carried forward, not newly introduced or edited: Resolve the placeholder schema manifest with actual authenticated rendered-page checks; avoid inferring missing FAQ schema from raw blocks. Target: `reviews/schema-review.md`.

## Recommendation

**hold_pending_fixes** — content fixes verified; production/render hold remains. Brian still reads and approves the completed package. Neither WordPress draft was modified in this review.
