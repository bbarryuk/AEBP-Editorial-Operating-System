# Revision response 02 — Post 6614 (2027 refresh)

Responds to `01-review.json` (2026-11-29T00:49Z). **Note:** review 01 audited the live post; several findings were already fixed in the staged changeset. All edits below are staged in `6614-new.html` / `00-refresh-edits.json` (43 edits, all replay exactly once against the live markup). Nothing is applied to WordPress yet.

| Finding | Disposition | What changed |
|---|---|---|
| 6614-mail | accepted | Key Facts bullet 3; Part 2 timing paragraph; both service-method tables ("~8 days" → "add a 5-day buffer"); removed the "why many attorneys wait about 8 days" SVG diagram entirely. 6761 Key Takeaway and transcript with the same claim are replaced in the new video page. |
| 6614-date | accepted | Mistake 5, last sentence. Key Facts bullet 4 and Part 3 already used the record-keeping framing and are unchanged. |
| 6614-same | accepted | Old transcript removed from 6614 (video-section edit) and from 6761 (full replacement). New script: "leave it with a responsible adult at either place and mail a copy to the tenant's home." |
| 6614-count | accepted | Method 1 paragraph; FAQ 1; flowchart label "Clock starts same day" → "Count starts next day"; added a calendar-day note to the 3-Day Notice to Quit section; video script now scopes the weekend exclusion to the two curable notices. |
| 6614-sub | accepted | Old transcript removed from 6614 and 6761; new video script line revised. |
| 6614-dismiss | accepted | "What Happens If the Notice Is Defective?" short answer and second paragraph; Part 1 notice-type paragraph; Part 3 image caption; Mistake 1; Mistakes intro ("invite automatic dismissal" → "invite dismissal"); Mistake 2; Introduction ("None of these errors are corrected by a judge"); FAQ "What happens if I use the wrong notice type"; Key Facts bullet 1. |
| 6614-length | accepted | Key Facts bullet 1. |
| 6614-response | accepted | FAQ "What happens if a tenant ignores a 3-Day Notice." |
| 6614-fees | accepted | Mistake 4. |
| 6614-waiver | accepted | Mistake 3, last sentence. Key Facts bullet 5 already said "can void" and is unchanged. |
| 6614-termination | accepted_with_modification | 30-Day and 60-Day Notice section. |
| 6614-local | accepted_with_modification | Part 4, Berkeley paragraph. |
| 6614-tech | accepted | 6761 full replacement (new CTA "Let's Talk About Your Property →", production URL). 6614 Yoast title, metadesc, schema_about_items and schema_keywords refreshed (00-refresh-meta.json). |
| 6614-advice | accepted | FAQ "How do I count the days for a 3-Day Notice?" |
| 6614-C1 | accepted | Introduction, first sentence. |
| 6614-C2 | accepted | Part 3 closing paragraph; image caption; Mistake 5. |
| 6614-C3 | accepted | Introduction; Part 3; What Happens If; CTA; Mistake 1. |
| 6614-C4 | accepted_with_modification | Kept the confirmed sentence; removed the unconfirmed framing around it (edit "review-claim"). |
| 6614-C5 | accepted | Old transcript removed. |
| 6614-video | accepted_with_modification | Old embed (which also broke block parsing for the rest of the post) and transcript removed from 6614; placeholder and new Video Script added. 6761 fully replaced. |

## Rationale and quotes

### 6614-mail — accepted
Correct. The 8-day figure mixes court and calendar days and reads as a rule. The post keeps the accurate point (§1162 adds no days; many attorneys wait five extra days as a precaution) and now sends the reader to their attorney for the deadline.
- Before: “In practice, that treats a 3-Day Notice served by post-and-mail as roughly an 8-day wait before you file a UD.”
- After: “Confirm the applicable deadline with your eviction attorney before filing.”

### 6614-date — accepted
Correct: dating the notice on the service date is record-keeping, not a §§1161–1162 requirement. "No exceptions" overstated it.
- Before: “Fill in the date by hand the moment you serve it. No exceptions.”
- After: “Fill in the date by hand the moment you serve it. Dating the notice that way is good record-keeping; what matters legally is recording the actual date of service.”

### 6614-same — accepted
The quoted line is in the old video transcript, not the article body, which already says same-day mailing is best practice. The refresh removes the old video and transcript from 6614 and replaces 6761 entirely; the new script doesn't say "same day."

### 6614-count — accepted
Correct on both points. CCP §1161(2)–(3) exclude weekends and judicial holidays for pay-or-quit and cure-or-quit notices; §1161(4) (notice to quit for nuisance, waste, unlawful use, assignment/subletting) has no such exclusion. The day of service isn't counted.
- Before: “The notice period begins the day of service.”
- After: “Don't count the day of service; for a pay-or-quit or cure-or-quit notice, the three days start the next day and skip weekends and judicial holidays.”

### 6614-sub — accepted
The quoted line is from the old transcript. The article body already states the §1162(a)(2) condition (absent from both residence and usual place of business). Old transcript removed; new script says "If the tenant isn't at home or at work… at either place."

### 6614-dismiss — accepted
Correct: "no discretion," "void on its face," and "automatic" overstate a defense as a guaranteed outcome. Fixed every occurrence, not just the quoted one.
- Before: “California courts in Alameda County — and throughout the state — do not have discretion to overlook notice defects or allow amendments mid-proceeding. A defective notice results in the UD being dismissed.”
- After: “The notice is the foundation of the unlawful detainer case, and courts don't rewrite a defective one for you. If the notice or its service doesn't hold up, the tenant keeps possession for now.”

### 6614-length — accepted
Correct: occupancy length sets the 30- vs 60-day period (Civ. 1946.1) and AB 1482 coverage. Adopted the reviewer's framing in Key Facts bullet 1.
- Before: “Notice type is determined by the reason for termination — not the length of tenancy.”
- After: “The reason for termination determines the notice category. … Length of occupancy, exemptions and state and local just-cause rules then decide whether a termination is allowed and which notice period applies.”

### 6614-response — accepted
Correct. CCP §1167(b) (AB 2347) gives five extra court days only for service by mail or in person through the Secretary of State's address confidentiality program, not for ordinary mailed service. Checked against knowledge/sources/state/statutes/ccp-1167.txt.
- Before: “plus five more court days if service was completed by mail.”
- After: “The additional five court days in §1167(b) apply to service through the Secretary of State's address confidentiality program (Safe at Home).”

### 6614-fees — accepted
Correct: a residential 3-day notice to pay or quit demands rent only (§1161(2)); late fees and other charges don't belong in it, lease or not.
- Before: “amounts that include late fees not specified in the lease can all be grounds for challenge”
- After: “Demand only past-due rent: rounded figures, estimates, and non-rent charges such as late fees, utilities or damages can all be grounds for challenge”

### 6614-waiver — accepted
Correct: waiver is fact-dependent (Woodman Partners v. Sofa U Love is cited in knowledge/laws/eviction-notice-timing.md, but outcomes vary).
- Before: “The legal consequence is that you've signaled the tenancy continues and must start the process over.”
- After: “Whether accepting rent waives the notice depends on the facts, so consult an eviction attorney before accepting any payment or proceeding.”

### 6614-termination — accepted_with_modification
Correct that the sentence omitted the rent-waiver alternative and timing. Rewritten from Civ. 1946.2(d)(1)–(3) (knowledge/sources/state/statutes/civ-1946.2.txt): notice must state the right to relocation assistance or rent waiver; one month's rent, paid within 15 calendar days of service or waived for the final month. Kept specific rather than using the reviewer's more general wording, since the statute is clear.
- Before: “Under AB 1482 statewide, the notice must include specific statutory language and relocation assistance must accompany the termination.”
- After: “For a no-fault termination covered by AB 1482, the written notice must state the just cause and tell the tenant of their right to relocation assistance or a rent waiver: one month's rent, either paid directly within 15 calendar days of service or waived for the final month (Civil Code §1946.2(d)). Oakland and Berkeley require more; confirm coverage and timing with counsel.”

### 6614-local — accepted_with_modification
Named the ordinance correctly (Berkeley Rent Stabilization and Eviction for Good Cause Ordinance, BMC 13.76, per knowledge/sources/local/berkeley/bmc-13.76) and added the reviewer's confirm-before-serving sentence. Oakland's 10-day Rent Board filing rule was checked and is accurate (OMC 8.22 Art. II, knowledge/sources/local/oakland/omc-8.22-art2-just-cause.txt line 379), so it stays. Berkeley registration-before-eviction and Measure X effective-date interplay not re-verified in this pass.
- Before: “Berkeley notices must also comply with the city's Good Cause Ordinance”
- After: “Berkeley notices must also comply with the Rent Stabilization and Eviction for Good Cause Ordinance (B.M.C. Chapter 13.76)… confirm the allowed grounds, notice language, registration, filing and cure requirements against the current ordinance and the city's official guidance before serving.”

### 6614-tech — accepted
"Schedule a FREE Consultation" and the dev-domain lets-talk link are on video page 6761, whose content is fully replaced: new CTA uses a production URL with UTM. 6614's CTA already links to production. Two image-file links in 6614 still point to dev.alleastbayproperties.com/wp-content uploads; left as-is because uploads are served from the same media library, and flagged for Brian.

### 6614-advice — accepted
Correct: individualized deadline advice.
- Before: “When in doubt, wait one additional day before filing.”
- After: “Confirm the applicable deadline with your eviction attorney before filing.”

### 6614-C1 — accepted
Unverified and not in the anecdote log. Removed in the refresh changeset (edit "intro-claim") before this review ran.
- Before: “At All East Bay Properties, most dismissed eviction cases we see are not because the landlord lacked a valid reason”
- After: “An eviction case can be lost even when the landlord has a valid reason, because the notice was served incorrectly.”

### 6614-C2 — accepted
Unverified. Removed in the refresh changeset (edit "date-claim"); the related caption and Mistake 5 versions were also removed.
- Before: “the wrong date — is the most common purely avoidable cause of UD dismissal we see among self-managing landlords”
- After: “It costs nothing to get right.”

### 6614-C3 — accepted
Unsourced figure. All five occurrences removed (four "4 to 8 weeks" plus "Four to eight weeks lost" in Mistake 1).
- Before: “A single notice defect in a contested East Bay situation typically adds 4 to 8 weeks to the process”
- After: “A single notice defect in a contested East Bay situation can add weeks, because the notice has to be re-served and the notice period run again before you reach a hearing on the merits.”

### 6614-C4 — accepted_with_modification
The claim itself is now owner-verified: Brian confirmed on 2026-11-28 that every notice is checked against current state law and the applicable local ordinance before it is served (anecdote-log 2026-11-28, claim 2). The unverified framing around it ("legal document review process," "the 20 minutes that review takes") was removed, as was the offer to review non-clients' notices.
- Before: “Every notice is checked against the current version of state law and the applicable local ordinance before it is served.”

### 6614-C5 — accepted
Unverified; it was in the old video transcript, which the refresh removes from 6614 and 6761.

### 6614-video — accepted_with_modification
Rather than a correction notice above the old player, the refresh replaces the video: a new 2027 recording (script in week5/video-script-eviction-notice-2027.md) goes on 6614 and on 6761 at the same URL, with a "Video Script" block relabeled "Video Transcript" after the SRT check. The old video (2V_LMfjNFkI) stays on YouTube; its description and a pinned correction (or unlisting) are a decision for Brian.

## Also fixed while responding

- Video script (6614 and 6761): weekend/holiday exclusion now scoped to pay-or-quit and cure-or-quit; substituted-service line names "either place" and mailing to the tenant's home.

## Operating-system follow-ups

- Review 01 audited the live post, not the staged changeset (00-refresh-changeset.md). For in-place refreshes, the reviewer should read the staged 6614-new.html so findings already fixed aren't re-raised. (docs/07-Editorial-Automation.md)
- Add a deadline-calculation regression case: court-day exclusion for §1161(2)–(3) notices vs calendar days for §1161(4) notices to quit, and §1167(b) applying only to the address confidentiality program. (tests/legal/)
- Add a propagation check: when an article claim is corrected, check the companion video page, its transcript, SVG/graphics, captions and the YouTube description together (the September correction fixed 6614 but left the same errors live on 6761). (reviews/video-review.md)

## Open for Brian

- Old YouTube video 2V_LMfjNFkI: update description + pinned correction, or unlist, once the new video is live.
- FAQ count is 8; template calls for 5.
- Two image links in 6614 point to dev.alleastbayproperties.com uploads.
- Berkeley "registration before eviction" paragraph and Measure X interplay not re-verified this pass.

**Recommendation:** proceed_to_gpt_final_review