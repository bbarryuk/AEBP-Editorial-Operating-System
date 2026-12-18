# 10788 — Virtual Staging and AI Photo Edits in Rental Listings: California's New Disclosure Rule Starting January 1, 2027

**Recommendation** — Hold pending fixes

Pre-Publish Audit against repository commit `f3d11bb6c75efb72c30696aeed63ff64fa6e0a71`. Standards 0.5, sourcing 0.2, review format 0.3, automation 0.1, and `monday-cornerstone-review.md 0.1`.

[WordPress draft](https://dev.alleastbayproperties.com/?p=10788)

Reviewed the full AEBP-Dev draft snapshot modified 2026-12-17 19:19:45 in site time. The snapshot returned no GMT modification field. GBP was outside the requested scope. Production canonicals, rendered schema and final media remain unverified. Existing related guides and the owner CTA were checked on production.

## Gates

- GATE-LEGAL-ACCURACY — **FAIL** (10788-F01, 10788-F02, 10788-F03)
- GATE-LOCAL-ACCURACY — **PASS**
- GATE-TECHNICAL-SEO — **FAIL** (10788-F05)
- GATE-COMPLIANCE-RISK — **PASS**
- GATE-ANECDOTE-INTEGRITY — **FAIL** (10788-F04)
- CORNERSTONE-STRUCTURE — **PASS**
- CORNERSTONE-AEBP-VOICE — **PASS**
- CORNERSTONE-COMPANION-VIDEO — **PASS**

## Findings

### 10788-F01 — Type A

**Finding** — rental ads with virtually staged, AI-generated or edited photos need a label next to the image and the unaltered original

**Root cause** — The excerpt and Yoast description make originals sound mandatory for fully generated images. The Bottom Line and checklist repeat that omission, while the opening and script reduce capture-device images to photos and do not consistently state the public-page and identification conditions. The disclosure and original-image duties are distinct under §1940.11(b)(1)–(2). knowledge/sources/state/bills/ab-2025-2026.txt, §2 (Civ. Code §1940.11), checked against chaptered AB 2025: https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260AB2025

**Fix** — Use this excerpt and meta description: “From Jan. 1, 2027, California rental ads need to label digitally altered images and make the unaltered original available where required.” Use this rule in In Short, Key Facts, the checklist and Bottom Line: “Put a clear disclosure on or next to each digitally altered image. If it began with a camera or another capture device, include the unaltered image in the ad or use a link, URL or QR code to a public page that clearly identifies it. If you use one of those routes, say in the disclosure how to find the original. Fully AI-generated images still need a disclosure.” Use “Include or link to the original where required” in the own-owner table row and soften the checklist platform rule to “If the site can’t display the required label and provide the original where required, use the unaltered image or leave the altered image out.” In the blog script use “If the altered image started with a camera or another capture device, include the unaltered image in the ad. You can also use a link, web address or QR code that takes renters to a public page clearly identifying the original. If you use one, say in the disclosure how to find it. A fully AI-generated image still needs the disclosure.” Replace the carryover lines with “The law gives no express exception for ads already running. Our recommendation is to update those ads before January 1: add the disclosure and make the original available where required.”

**Future prevention** — Check the two statutory requirements independently in all standalone summaries and companion copy.

### 10788-F02 — Type A

**Finding** — Not named in the text. We'd label it (our reading)

**Root cause** — The table makes availability of the original depend on the advertiser's choice to label. Replacing a sky adds or changes an element under §1940.11(a)(2)(A)(ii), even though the non-exhaustive examples do not name skies. The three routine-edit rows also need their statutory condition visible in the table itself. knowledge/sources/state/bills/ab-2025-2026.txt, §2 (Civ. Code §1940.11), checked against chaptered AB 2025: https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260AB2025

**Fix** — Gray-sky row: “Yes. Replacing the sky changes an element of the image.” Original column: “Yes, for a photo-based edit.” Add just above the table: “The everyday edits marked ‘No’ are exempt only if they do not change how the property is represented.”

**Future prevention** — Check edited elements against the general definition before relying on its list of examples.

### 10788-F03 — Type A/B

**Finding** — No altered-photo statute

**Root cause** — The comparison uses the absence of a dedicated rule for certain ads as an absolute. The 2026 sales rule can already reach licensee-side ads for leaseholds over one year and applies to qualifying alterations of existing images. A generic owner or AI row needs express scope. The carryover interpretation is defensible because the new text has no express exception, but it is a practical reading rather than a separately prescribed December deadline. knowledge/sources/state/bills/ab-2025-2026.txt, §§1–2; https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260AB2025; https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260AB723; https://law.justia.com/codes/california/code-bpc/division-4/part-1/chapter-1/section-10018-10/

**Fix** — Use “Generally outside AB 723’s sales-photo rule” for ordinary 12-month rentals and “AB 723 applied to qualifying altered images in longer leasehold ads by a broker, salesperson or someone acting for them” for the over-one-year row. Use “Outside AB 723 when the owner advertised independently” in the owner row. For the entirely generated row use “AB 723’s definition addressed alteration of an existing image. General false-advertising rules still applied.” In the opening and carryover section use “AB 2025 gives no express exception for ads already running. We recommend updating those ads before January 1.” Cite B&P Code §10018.10(c) for the 2026 leasehold definition and current chaptered AB 2025 for the amendment.

**Future prevention** — Scope historical comparisons to the particular statute and distinguish effective dates from preparation advice.

### 10788-F05 — Type A

**Finding** — Watch the short video version

**Root cause** — The draft promises chapter links and a transcript while both drafts contain production placeholders. The snapshot has no featured image. The share buttons already target production and the existing referenced guides and owner CTA resolve.

**Fix** — For a paired launch, replace the production placeholder with a working embed, set the featured image and verify chapters, final transcript, reciprocal links, canonical and rendered schema. For an article-first launch, remove the watch CTA and video placeholder until the companion can be played.

**Future prevention** — Verify the two public URLs and production schema after promotion.

### 10788-F04 — Type B

**Finding** — In our own site analytics this fall, individual listing pages produced far more rental inquiries than any article we published.

**Root cause** — The repo documents the photography/staging practice but contains no underlying fall analytics or owner confirmation of this comparison. The draft’s source label does not identify a date range, event definition or report, and the following sentence adds an unsupported inference about the cost of a missing label.

**Fix** — Delete the analytics paragraph and its source-list clause. Keep the documented November 12 photography and staging practice. If the comparison stays, give the exact date range and tracked inquiry event and add the supporting report or Brian’s confirmation to the editorial record. Drop the claimed cost effect.

**Future prevention** — Log the supporting analytics and metric definition before publishing first-person performance comparisons.

## Scores (estimates)

| Category | Score / threshold | Result | What’s working | What’s holding it back |
| --- | --- | --- | --- | --- |
| SCORE-SEO | 89 / 90 | FAIL | Specific title and production share URLs | Overbroad metadata and unfinished media |
| SCORE-GEO | 92 / 95 | FAIL | Answer-first copy, comparison and five FAQs | Compact summaries need the original-image distinction |
| SCORE-EEAT | 92 / 95 | FAIL | Chaptered bill and confirmed AEBP photography detail | Analytics comparison lacks an underlying record |
| SCORE-READABILITY | 93 / 90 | PASS | Photo examples, sample labels and checklist | Exception needs a single consistent formulation |
| SCORE-CONVERSION | 90 / 85 | PASS | Clear owner CTA and live target | Promised video cannot play |
| SCORE-OVERALL | 90 / 95 | FAIL | Practical walkthrough for owners and their photographers | Legal wording, provenance and launch gates remain open |

## Strengths worth preserving

- Keep the label examples, edit-by-edit table and December carryover checklist.
- The November 12 record supports AEBP’s actual photography and staging workflow.
- The first-person photo practice satisfies the cornerstone voice check. The video companion was audited separately.

## Claim provenance

- **10788-C01** (documented) — most of our listing photos come from a professional photographer, and sometimes the agent shoots them — knowledge/company/anecdote-log.md, 2026-11-12 (Brian confirmation)
- **10788-C02** (documented) — We've used virtual staging before, but not often. — knowledge/company/anecdote-log.md, 2026-11-12 (Brian confirmation)
- **10788-C03** (documented) — Any staged photo we use after January first will carry the label and the original. — knowledge/company/anecdote-log.md, 2026-11-12 (Brian confirmation)
- **10788-C04** (documented) — AEBP has managed East Bay rentals since 2005. — knowledge/company/overview.md
- **10788-C05** (documented) — We handle the photography, the listing and the compliance details like this one — knowledge/company/anecdote-log.md, 2026-11-12 (Brian confirmation); knowledge/company/overview.md; https://alleastbayproperties.com/how-aebp-uses-ai/
- **10788-C06** (unverified) — In our own site analytics this fall, individual listing pages produced far more rental inquiries than any article we published.
- **10788-C07** (documented) — Our AI policy already says that if we ever use a virtually staged or edited photo of an owner's property, it will be labeled and the original shown alongside it. — https://alleastbayproperties.com/how-aebp-uses-ai/

## Article fixes

- 10788-F01 — Use this excerpt and meta description: “From Jan. 1, 2027, California rental ads need to label digitally altered images and make the unaltered original available where required.” Use this rule in In Short, Key Facts, the checklist and Bottom Line: “Put a clear disclosure on or next to each digitally altered image. If it began with a camera or another capture device, include the unaltered image in the ad or use a link, URL or QR code to a public page that clearly identifies it. If you use one of those routes, say in the disclosure how to find the original. Fully AI-generated images still need a disclosure.” Use “Include or link to the original where required” in the own-owner table row and soften the checklist platform rule to “If the site can’t display the required label and provide the original where required, use the unaltered image or leave the altered image out.” In the blog script use “If the altered image started with a camera or another capture device, include the unaltered image in the ad. You can also use a link, web address or QR code that takes renters to a public page clearly identifying the original. If you use one, say in the disclosure how to find it. A fully AI-generated image still needs the disclosure.” Replace the carryover lines with “The law gives no express exception for ads already running. Our recommendation is to update those ads before January 1: add the disclosure and make the original available where required.”
- 10788-F02 — Gray-sky row: “Yes. Replacing the sky changes an element of the image.” Original column: “Yes, for a photo-based edit.” Add just above the table: “The everyday edits marked ‘No’ are exempt only if they do not change how the property is represented.”
- 10788-F03 — Use “Generally outside AB 723’s sales-photo rule” for ordinary 12-month rentals and “AB 723 applied to qualifying altered images in longer leasehold ads by a broker, salesperson or someone acting for them” for the over-one-year row. Use “Outside AB 723 when the owner advertised independently” in the owner row. For the entirely generated row use “AB 723’s definition addressed alteration of an existing image. General false-advertising rules still applied.” In the opening and carryover section use “AB 2025 gives no express exception for ads already running. We recommend updating those ads before January 1.” Cite B&P Code §10018.10(c) for the 2026 leasehold definition and current chaptered AB 2025 for the amendment.
- 10788-F05 — For a paired launch, replace the production placeholder with a working embed, set the featured image and verify chapters, final transcript, reciprocal links, canonical and rendered schema. For an article-first launch, remove the watch CTA and video placeholder until the companion can be played.
- 10788-F04 — Delete the analytics paragraph and its source-list clause. Keep the documented November 12 photography and staging practice. If the comparison stays, give the exact date range and tracked inquiry event and add the supporting report or Brian’s confirmation to the editorial record. Drop the claimed cost effect.

## Operating System improvements

- Update the AB 2025 snapshot header and source manifest to record chapter 572 and both code sections. Target `knowledge/sources/manifest.json`.
- Check the first sentence of the listing-photo bullet on the linked AI policy page for the same 2026 sales versus 2027 rentals distinction. The public AB 2025 law-library summary should say when the original is required. https://alleastbayproperties.com/how-aebp-uses-ai/
