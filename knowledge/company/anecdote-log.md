---
title: Confirmed AEBP-Specific Anecdotes and Observations Log
doc_type: informative
owner: Brian
last_verified: 2026-09-04
next_review: as-needed (append on each new confirmed anecdote; no cyclical figure to re-check)
review_frequency: as-changed
authority: Internal
confidence: AEBP documented experience (source-hierarchy level 6 — see docs/02-Evidence-and-Sourcing.md, EVD-SOURCE-HIERARCHY)
review_method: Each entry confirmed directly by Brian at the time it was supplied for a specific post; logged here per EVD-ANECDOTE-INTEGRITY so a reviewer (human or ChatGPT) can verify a claim is real without re-asking Brian each time.
source:
  - Brian, directly, in the Cowork session that drafted each referenced post
---

# Confirmed AEBP-Specific Anecdotes and Observations Log

Existed for one reason: `GATE-ANECDOTE-INTEGRITY` requires that any AEBP-specific, first-person "we've seen..." claim in published content be either a real confirmed detail, a sourced general fact, or explicitly marked hypothetical — never invented. When Brian supplies a real anecdote directly in a drafting session, Claude has first-hand confirmation, but a reviewer reading the *published post* later (a human, or ChatGPT auditing via the repo) has no way to know that without a durable record. This file is that record, mirroring the pattern already established in `knowledge/company/portfolio-performance-2026-07.md` for AEBP's quantitative portfolio data.

**Process note:** an anecdote logged here was confirmed by Brian in conversation at draft time — this file itself is not independent secondary verification. If a future review (ChatGPT or otherwise) flags a specific entry as unconfirmed without knowing this context, check this log first before treating it as a `GATE-ANECDOTE-INTEGRITY` failure; the review tooling doesn't have visibility into the live drafting conversation where the confirmation actually happened.

## Entries

### 2026-08-23 — Oakland relocation-assistance refusal (posts 8883, 8885)

**Claim as published:** AEBP fielded a call from an owner who needed to sell an Oakland property with a family member living in it; the owner offered $30,000 in relocation assistance — well above what Oakland's ordinance required — and the tenant refused both the money and the move-out date, resulting in a referral to a local housing/unlawful-detainer attorney.

**Confirmed by:** Brian, directly, in the Cowork session that revised post 8883 after his initial review pass (2026-08-23). Brian supplied this as a real, recent example when asked to fill the post's AEBP-specific-observation placeholder, framed to be used in generalized/anonymized form (no address, owner name, or tenant identity included in the published version).

**Used in:** Post 8883 ("Ending a Month-to-Month Tenancy in California," blog, "What We See Managing East Bay Rentals" section) and its companion video page, post 8885 (Video Script block). Also referenced in `knowledge/laws/relocation-assistance-just-cause.md`'s practical-implication framing.

**Underlying legal point the anecdote supports:** paying (or offering) relocation assistance satisfies a notice requirement but does not, by itself, guarantee voluntary possession — a tenant can refuse the assistance and stay, pushing the matter toward a full unlawful detainer action. This point is independently sound regardless of the specific anecdote (it follows from relocation assistance being a payment obligation, not a buyout contract), but the anecdote itself is what makes it a first-person AEBP observation rather than generic advice.

### 2026-08-26 — Berkeley new-client Rent Board registration penalty deal (Berkeley PM page refresh)

**Claim as published:** AEBP onboarded a new client who owned multi-unit Berkeley properties that had never been registered with the Rent Board. The city offered to reduce the penalties owed, but the deal had a firm deadline and required an in-person visit to pay the reduced fees before it expired. The Rent Board was not sympathetic to the owner's situation.

**Confirmed by:** Brian, directly, in the Cowork session drafting the September 2026 content plan and the Berkeley PM page refresh (2026-08-26). Supplied when asked for a real Berkeley-specific practitioner observation, to be used in generalized/anonymized form (no owner name, address, or unit count that would identify the property).

**Used in:** Berkeley PM page refresh (post 2346), "mistake we see most often" / practitioner-observation section.

**Underlying point the anecdote supports:** unregistered Berkeley rental units are a real, discoverable compliance gap AEBP catches at onboarding, and the city's own remediation process (a reduced-penalty deal) can carry a hard, unsympathetic deadline — supporting the broader point that Berkeley's Rent Board enforces registration strictly and doesn't extend grace to landlords who are new to the requirement.

### 2026-08-26 — Berkeley security deposit interest paid as rent-ledger credit, not by check (Berkeley PM page refresh)

**Claim as published:** AEBP rarely holds tenant security deposits directly (owners typically hold them), but where required, AEBP calculates Berkeley's annual deposit interest using the rate the city sets roughly two months before the January 31 payment deadline (around November), and issues it to tenants as a credit on their rent ledger rather than a physical check — because small-value checks tenants forgot to deposit used to end up requiring escheatment to the state after several years.

**Confirmed by:** Brian, directly, in the Cowork session drafting the September 2026 content plan and the Berkeley PM page refresh (2026-08-26). Supplied when asked for a real Berkeley-specific practitioner observation.

**Used in:** Berkeley PM page refresh (post 2346), security-deposit-interest Key Facts line / supporting detail.

**Underlying point the anecdote supports:** Berkeley's security deposit interest requirement (Rent Board-set rate, annual payment) has a real operational wrinkle beyond just calculating the rate — how the payment is delivered matters, and AEBP's ledger-credit approach reflects lived process experience (avoiding uncashed-check escheatment), not just knowledge of the underlying rule.

**Verified 2026-09-04, directly against `rentboard.berkeleyca.gov` (Security Deposit Interest & Calculator page, and the "2026 AGA Published and 2025 Security Deposit Interest Payment Due Soon" news page):** the interest year runs **November 1 – October 31**. Landlords make the annual payment **each December** (as a cash payment or rent credit/rebate). **January 31 is the legal backstop deadline**, not the primary due date — if payment isn't made by January 31, the tenant may deduct 10% of their security deposit from rent during that calendar year. This corrects an earlier version of this entry (and the post drafted from it) that implied January 31 was the primary payment date rather than the late-payment backstop; Brian flagged the discrepancy after an independent Grok lookup surfaced the December date, which is what prompted this verification. AEBP's own operational practice — calculating and applying the credit each November, ahead of the December norm — is Brian's stated description of AEBP's process and is accurate as such.

### 2026-08-26 — Richmond post-purchase business license reminder letter (Richmond PM page refresh)

**Claim as published:** A client who had just purchased a Richmond rental property received a letter directly from the City of Richmond reminding him that a business license is required to operate a rental property there — evidence the city tracks ownership changes on registered units against the public record (deed/title transfer) and follows up proactively, paying closer attention than new owners typically expect.

**Confirmed by:** Brian, directly, in the Cowork session drafting the September 2026 content plan and the Richmond PM page refresh (2026-08-26). Supplied when asked for a real Richmond-specific practitioner observation, to be used in generalized/anonymized form (no owner name, address, or purchase date that would identify the property).

**Used in:** Richmond PM page refresh (post 4480), "mistake we see most often" / practitioner-observation section.

**Underlying point the anecdote supports:** Richmond's Business License Tax (RMC 7.04, due March 1 annually — see `knowledge/laws/richmond-rent-program.md`) is a real, actively-enforced requirement independent of whether a unit is rent-controlled, and a new owner inherits that obligation from day one of ownership, not from their first rent increase or tenant turnover. Brian's broader characterization — Richmond's rent-control information is comparatively well-organized and easy to navigate, and the city actively monitors ownership changes and follows up — is Brian's own comparative assessment, not independently sourced; treat it as AEBP's practitioner view.

**Correction (2026-08-29):** the entry originally also characterized Richmond's day-to-day enforcement as "less aggressive" than Oakland's or Berkeley's. Brian asked that this comparative-aggressiveness framing be removed wherever it appears — both on the published Richmond PM page (post 4480, corrected the same day) and here — because it risked reading as an implication that Richmond landlords can get away with non-compliance. The anecdote itself (the business-license letter) and the "paying attention" framing stay; published content should say nothing about how Richmond's enforcement intensity compares to other cities.

## Reuse note

Any future post, video script, or social copy reusing this same observation (rather than drafting a new one) should cite this entry rather than restating the anecdote from memory, consistent with the discipline `knowledge/company/portfolio-performance-2026-07.md` established for AEBP's quantitative data.

### 2026-09-25 — Overpriced-listing turnover (posts 9313, 9315)

**Claim as published:** "In one turnover we handled, the owner wanted to list well above what comparable units nearby were renting for. That's an understandable instinct for a well-kept property. The unit went through several price reductions over a period of months. It finally leased at about the level the comparables had suggested from the start. Nothing was unreasonable about wanting top dollar for it." The video script version says: "We've watched this happen. In one turnover we handled, the unit went through several price cuts over a period of months and leased close to where comparable units had been renting all along. The asking price was simply above what renters were paying."

**Confirmed by:** Brian, directly, in the Cowork session of 2026-09-24/25.
- On 2026-09-24 he approved reusing the held pricing case, on the condition that it be "vague or different enough that if that owner reads it, he won't feel humiliated."
- On 2026-09-25 he approved the final wording above, after ChatGPT's review 01 (findings 9313-F04 and 9315-F01).
- The underlying record is `10-October/pricing-case-study-HOLD-for-sept-oct.md` in Brian's OneDrive content folder.

**Reuse limits (all mandatory):**
- Never publish any of the case's distinctive details: the price ladder, the vacancy length in days, the turnover cost, the carpet line item, dates, city, unit type or owner details.
- Don't claim the unit's condition was fine. That isn't documented, and the case note records make-ready work.
- Keep any dollar math in a separate, clearly labeled hypothetical. In 9313 that is $2,500 market vs. a $2,750 list price.
- Keep the tone non-judgmental toward the owner.

**Used in:** Post 9313 ("What Overpricing a Rental Really Costs," "What We See at AEBP" section and embedded Video Script) and companion video page 9315 (Video Script).

**Underlying point the anecdote supports:** pricing above comparables tends to extend vacancy through repeated price cuts, and the unit often ends up leasing near the market price anyway. This is AEBP practitioner experience from a single documented case. Do not present it as a portfolio-wide rate.

### 2026-09-30 — Broken entry/lobby lock triage + "liability features = retention features" view (posts 9849, 9850)

**Claims as published:**
1. *Company policy:* "When a tenant reports a broken entry door lock or a lobby door that won't lock, we treat it as an emergency on our 24/7 maintenance line, not a routine work order, and send a vendor the same day." Video Script: "At AEBP, we treat a broken entry or lobby lock as an emergency, with a vendor sent the same day."
2. *Professional opinion (not an anecdote):* "The security features that do the most to reduce an owner's risk are the same ones that help keep good tenants. Working locks, good lighting and secure mail..." Video Script: "In our view, working locks, good lighting and secure mail can help reduce risk and support tenant retention." (Both reworded 2026-09-30 per GPT review 9849-F02 / 9850-F03, which flagged "liability" / "protect you from liability" as overstating the legal effect.)

**Confirmed by:** Brian, directly, in the Cowork session of 2026-09-30 (October Week 1 cornerstone build). Asked to classify a broken exterior/entry or lobby lock report, he answered "Emergency, same day." Asked about the May-draft liability/vacancy observation, he answered that it is his real view but there is no specific building example behind it, so it is framed as professional opinion from managing 600+ units.

**Reuse limits:**
- Claim 1 is a process statement. Don't add response-time statistics, percentages or specific incidents unless Brian supplies them.
- Claim 2 must stay labeled as professional opinion. Never rewrite it as "we've seen at building X" or attach a vacancy figure to it.

**Used in:** Post 9849 ("Landlord Security Duties in California," "What We See at AEBP" + Video Script) and video page 9850 (Video Script). Reused (claim 1 only) in Oct 8 Thursday Tip, post 9900 ("A Broken Lock Report Isn't Just a Complaint. It's Notice."), its email and video script. No stats or incidents added.

**Underlying point:** under Civil Code §1941.3(b), liability for a broken lock turns on failing to fix it within a reasonable time after notice, so AEBP's same-day emergency classification is the operational answer to the statute.

### 2026-10-09 — Package theft complaint frequency + post office "get a PO box" conversation (posts 10023, 10025, 2804)

**Claims as published:**
1. *AEBP experience:* "Package theft is a common complaint we hear from tenants across the 600+ East Bay units we manage." Video Script: "At AEBP, package theft is a common complaint we hear from tenants." (Softened by Brian on 2026-10-09 from "one of the most common complaints".)
2. *AEBP experience (a conversation, reported):* "When we asked our local post office what building owners can do about it, the answer was blunt: the best advice they had was to get a PO box. They didn't have a better solution to offer for package theft. They also told us mail carriers are being robbed for their master keys." Video Script: "When we asked our local post office what owners can do, the best advice they had was a PO box. Mail carriers here have been robbed for the keys that open apartment mailboxes and building key boxes."
3. *Company fact:* "None of the buildings we currently manage use smart package lockers."

**Confirmed by:** Brian, directly, in the Cowork session of 2026-10-09 (October Week 2 cornerstone build). Asked whether package theft is the #1 complaint, he chose "one of the most common." Asked about lockers, he answered "No lockers." He volunteered the post office conversation: "our post office told us that the best advice is to get a PO box at the post office. They don't have any better solutions to package theft. Mail carriers are being robbed for their master keys." Asked whether a keypad package room has beaten cameras at a real AEBP building, he said leave it out.

**Reuse limits:**
- Claim 1: use "a common complaint"; never upgrade to "one of the most common" or "#1", or attach a percentage or count.
- Claim 2: don't name the branch or a postal employee unless Brian supplies it. The carrier-robbery part is corroborated by NBC Bay Area (May 2024 Oakland; Oct 2022 Berkeley), USPS (May 2023) and USPS OIG 25-137-R26 (May 2026). Cite those for any specifics, not the conversation.
- There is NO confirmed AEBP example of a keypad room or other fix reducing package theft. Don't imply one (relevant for the Oct 15 Thursday Tip).

**Used in:** Post 10023 ("How to Stop Package Theft in an Apartment Building": What We See at AEBP, FAQ 4, Video Script); video page 10025 (Video Script, What This Video Covers); refreshed post 2804 (What We See at AEBP). Claim 1 softened to "a common complaint" in all three on 2026-10-09. Reused (claims 1 and 2 only) in the Oct 15 Thursday Tip, post 10094, its email and video script; no stats, incidents or keypad-room outcome added.

### 2026-10-16 — No routine after-dark walk-throughs; tenants report lighting and door problems

**Source:** Brian, in session (Week 3 Monday cornerstone build), answering "Does AEBP do after-dark walk-throughs?": **No night walks.** Chose to use the tenant-reporting practice instead.

**Confirmed claims:**
1. AEBP does not run routine after-dark walk-throughs or night inspections of managed buildings.
2. AEBP asks tenants to report exterior lights that are out, flickering or on a wrong timer, and doors/gates that don't latch ("we can only fix what we know about"). Wording comes from the October 2026 tenant newsletter "Longer Nights" section; Brian confirmed 2026-10-16 the newsletter went to all residents.
3. Reused, not new: broken entry/lobby locks are emergencies with a same-day vendor (company policy, 2026-09-30 entry).

**Published wording (Brian, 2026-10-16):** use "Our tenants see the property after dark every night; we mostly see it in daylight." Don't state "we don't do night walk-throughs" outright in public copy.

**Do not:** imply AEBP inspects at night, or that any specific lighting fix reduced incidents at an AEBP building. No such example exists.

**Used in:** Post 10112 (What We See at AEBP, Video Script) and video page 10113 (Video Script). Oct 22 Thursday Tip must frame the after-dark walk as owner advice, not AEBP practice.

### 2026-10-18 — AEBP move-in welcome sheet + C.A.R. lease neighborhood clause (posts 10195, 10196)

**Source:** Brian supplied a real Sept 2026 AEBP lease package (Week 4 Monday cornerstone build) and approved its use. No tenant, owner, agent, address or rent details are published.

**Confirmed claims (positives only, per Brian 2026-10-18):**
1. *AEBP practice:* every new tenant gets a welcome sheet on top of the lease documents. It says routine repairs go through the tenant portal as a work order, and urgent problems go to the 24/7 line at (510) 450-3815 ("Please save this phone number").
2. *Company fact:* AEBP's lease is the C.A.R. Residential Lease or Month-to-Month Rental Agreement (RLMM rev. 6/26). Its ¶13 "Neighborhood Conditions" advises tenants to satisfy themselves about area conditions, including crime statistics, proximity/adequacy of law enforcement and proximity of registered offenders. ¶39C contains the Megan's Law notice. The package includes C.A.R.'s Fair Housing and Discrimination Advisory (FHDA rev. 12/24).
3. Reused: same-day emergency lock policy (2026-09-30 entry) and the October 2026 tenant newsletter (2026-10-16 entry).

**Do not:** say or imply the welcome sheet lacks a safety section or police numbers, or that its only "urgent" example is a water leak (Brian chose positives only). Don't say AEBP is adding a safety sheet unless Brian confirms. Don't describe AEBP's listing language as a deliberate "no 'secure'/'safe'" policy (Brian gave no preference; framed as best practice).

**Used in:** Post 10195 (What We See at AEBP, Video Script) and video page 10196 (Video Script).

### 2026-10-30 — Rent increase timing: AppFolio eligibility dates, lease anniversaries, Berkeley on January 1 (posts 10268, 10269)

**Source:** Brian, directly, in the Cowork session building the November 2026 content plan and the Nov 2 cornerstone (2026-10-29/30), answering whether AEBP batches January 1 rent increases. Logged here because ChatGPT's 01-review of posts 10268/10269 (findings 10268-F06, 10269-F04) correctly found no internal record of these practices.

**Confirmed claims:**
1. AEBP tracks each managed unit's rent-increase eligibility date in AppFolio and does increases when units become eligible across the portfolio, not as a January 1 batch.
2. Outside Berkeley, the eligibility date is normally the anniversary of the lease term's end. Brian's example: a lease of 05/01/2024–04/30/2025 goes month-to-month 05/01/2025, is eligible that day, and every 05/01 after.
3. In Berkeley, AEBP adjusts the initial eligibility date in AppFolio to account for the new-tenancy rule (no AGA in the start year or following calendar year), and Berkeley is the one place AEBP issues increases on January 1. Reason (Brian): waiting for the first eligible anniversary would mean a 24-month wait for every tenancy; January 1 is 14 months for a November start. A January start waits 24 months either way. Brian corrected his own first estimate (22 months) to 24 in session.
4. Increases are once a year, so Berkeley units stay on a January 1 cycle after the first increase.
5. An eligibility date is not an automatic increase: owners sometimes decide not to raise rent, and keeping a good tenant is a common reason.

**Do not:** claim AEBP serves every notice with proof of service, attaches RAP notices/tax certificates to every Oakland increase, or "applies the right rate per jurisdiction" as an AEBP service claim. Brian didn't confirm those; they were removed from 10268's comparison table in 02-revision-response. Don't attach specific unit counts (how many Berkeley units are held back each January); none was given.

**Used in:** Post 10268 ("How We Time Rent Increases at AEBP" section, comparison table, FAQ 2, CTA, Video Script) and video page 10269 (intro, CTA, Video Script). Reused (claims 1, 3, 4 and 5 only) in the Nov 5 Thursday Tip, post 10299, its email, video script and social copy; no unit counts or client stories added. Reused (claims 1, 3 and 5 only) in the Nov 9 cornerstone, post 10340 ("What We See at AEBP: Skipped Years Become Banked Increases", comparison table, Video Script) and video page 10342; no unit counts, client stories, or claims that AEBP checks banked amounts or advises on skip decisions. Reused (claims 1, 3 and 5 only, "a common reason" wording per 10340-F09) in the Nov 12 Thursday Tip, post 10370, its email, video script and social copy; no unit counts or client stories added.

### 2026-11-12 — 2027 laws: listing photos, pet policies, UD service (posts 10378, 10383)

**Claims (company policy / practice):**
1. Listing photos: AEBP mostly hires a professional photographer; sometimes the agent shoots them. AEBP has used virtual staging in the past, but not often. After January 1, 2027, any virtually staged photo will follow AB 2025's disclosure-and-original rule.
2. Pet policy: AEBP is adding written pet policies and updating its rental applications before the end of 2026 (ahead of SB 1296's April 1, 2027 date).
3. Unlawful detainers: anything to do with a UD, including service, is handled by the eviction attorneys AEBP hires.

**Confirmed by:** Brian, directly, in the Nov 16 cornerstone session (2026-11-12), when asked for a first-person observation on AB 2025, SB 1296 and AB 747/2042.

**Used in:** Post 10378 ("New California Landlord Laws for 2027," "What We're Changing at AEBP Before 2027," comparison table, CTA, Video Script) and video page 10383 (CTA, Video Script).

**Do not:** say AEBP currently uses virtual staging, give a share of listings that are staged or shot by agents, or say pet policies are already on every listing (they're being added before year-end). Don't claim AEBP serves termination notices with proof of service, or that AEBP or its attorneys have already changed process-server practices for AB 747. Brian confirmed none of these.

### 2026-11-20 — First-storm weather-related request count, window/slider leaks, active-leak triage rule (posts 10515, 10516)

**Source:** Brian, directly, in the session building the Nov 23 cornerstone ("First Rain, First Leak," 2026-11-20), answering what happens at AEBP when the first storms hit and how leak calls are classified.

**Claims as published:**
1. *AEBP company data:* the portfolio received **4 weather-related maintenance requests** in the week of Nov 16–20, 2026; each of the prior four comparable Monday–Friday periods had **0**. Brian's method: excluded routine water/leak (plumbing) requests and descriptions that only referenced a past flooding event, so the count reflects weather-caused requests only. Published as "During November 16–20, 2026..." in post 10515 (changed from "Last week" per review 10515-F01) and "in the week of November sixteenth" in the Video Script.
2. *AEBP experience:* window and sliding-door leaks are a place AEBP sees rain problems show up once rain is wind-driven. (Brian selected this option; no count attached.)
3. *Company policy:* water actively coming in is an emergency on the 24/7 line with a vendor sent the same day; staining and slow drips go in as work orders. (Brian selected "Active = same day.") Consistent with the 2026-09-30 same-day emergency lock policy.

**Reuse limits:**
- Claim 1 is a single-week comparison. Don't call it a trend, add percentages ("400% increase"), extrapolate to a season, or attribute the four requests to windows/sliders or any specific cause. Don't reuse "last week" wording after Nov 2026; cite the dates.
- Claim 2 has no number behind it. Never say "most" or "the majority" of leaks are windows/sliders.
- Claim 3 is a process statement. No response-time statistics unless Brian supplies them.

**Used in:** Post 10515 (Key Facts AEBP row, What We See at AEBP, Self-Managed vs. AEBP table, CTA, Video Script) and video page 10516 (Video Script).

**Underlying point:** Civil Code §1941.1(a)(1) makes weatherproofing (roof, exterior walls, unbroken windows and doors) a habitability standard, and §1942's "reasonable time" shortens when circumstances require; the same-day classification of active leaks is AEBP's operational answer, and the first-storm spike shows when that rule gets tested.

### 2026-11-28 — Termination notices: who prepares and serves them, review, service records (post 6614 refresh, video page 6761)

**Source:** Brian, directly, in the session building the Nov 30 refresh of "California Eviction Notice Requirements" (2026-11-28), answering who handles termination notices for AEBP-managed units and which of 6614's first-person claims are true.

**Claims (company policy / practice):**
1. For AEBP-managed units, AEBP prepares and serves termination notices (3-day pay or quit, cure or quit, 30/60-day). Once a matter becomes an unlawful detainer, the eviction attorneys AEBP hires handle it, including service (see 2026-11-12 claim 3).
2. Every notice is checked against current state law and the applicable local ordinance before it is served.
3. AEBP keeps a record of when, where and how each notice was served; copies are saved to the tenant's page in AppFolio.

**Confirmed by:** Brian, 2026-11-28.

**Not confirmed (removed from 6614/6761 in this refresh):** "most dismissed eviction cases we see are notice errors, not bad grounds"; "the wrong date is the most common avoidable UD dismissal we see"; "we see this every month" (Tuesday/Thursday scenario); "we review notices for East Bay landlords before they're served" / "10-minute review" / "20 minutes that review takes" (offered as a service to non-clients); "every service attempt is documented" and "complete, timestamped... legal history in the AppFolio owner portal" (6761 CTA).

**Do not:** say AEBP serves notices with a process server or photo/GPS proof; say AEBP or its attorneys have changed practices for AB 747; quantify dismissals, notice volume or review time; offer notice reviews to non-clients; say owners can see the service record in their portal (Brian said tenant page in AppFolio, not owner portal).

### 2026-11-29 — Notice service vs. process service; Oakland RAP fee tenant share (Dec 2026 plan: Dec 3 and Dec 17 Thursday Tips)

**Source:** Brian, directly, in the session building the December 2026 content plan (2026-11-29), answering (1) whether AEBP will add time- and location-stamped photos to its own termination-notice service after January 1, 2027, and (2) whether AEBP pays the Oakland RAP fee and how the tenant half is billed.

**Claims (company policy / practice):**
1. AEBP will not add stamped photos to termination-notice service. In Brian's reading, the AB 747 / AB 2042 stamped-photo requirement applies to process service in the eviction case, not to 3-day or 30/60-day termination notices. Process service is handled by the law firm AEBP hires (consistent with the 2026-11-12 claim 3 and 2026-11-28 claim 1 entries).
2. AEBP pays the Oakland RAP fee for most clients.
3. Whether AEBP or the owner pays the RAP fee, AEBP charges 50% of it to the tenant ledger.

**Confirmed by:** Brian, 2026-11-29.

**Reuse limits:**
- Claim 1 is AEBP's practice plus Brian's reading of the statute. Before publishing the legal point (that photos apply only to process service), verify it against the AB 747 / AB 2042 text on leginfo. Don't say termination notices need stamped photos. Don't say AEBP uses a process server or photo/GPS proof for notices.
- Claim 2: "most clients". Don't give a count or share.
- Claim 3: the city's RAP fee page says only owners who pay on time may pass half through. Before publishing, verify the timing and notice rules for the tenant charge from the RAP ordinance/regulations. Don't say AEBP bills the tenant half for owners who pay late.

**Used in:** planned Dec 3, 2026 Thursday Tip (claim 1) and Dec 17, 2026 Thursday Tip / Dec 14 cornerstone (claims 2 and 3). See the December 2026 content angle plan in Brian's OneDrive 12-December folder.

### 2026-12-13 — Oakland RAP fee: owner-paid fees and the tenant half (Dec 14 cornerstone, post 10623)

**Source:** Brian, directly, in the session building the Dec 14, 2026 cornerstone (2026-12-13), answering whether AEBP checks that an owner paid the RAP fee on time before charging the tenant half.

**Claims (company policy / practice), refining 2026-11-29 claim 3:**
1. AEBP sends all owners an annual reminder about the RAP fee.
2. Most owners respond by asking AEBP to pay it for them, so few owners pay it themselves.
3. For owners who pay it themselves, AEBP charges 50% to the tenant ledger only after the owner confirms the fee has been paid. The tenant is not charged automatically for those owners.

**Confirmed by:** Brian, 2026-12-13.

**Reuse limits:**
- "Most" and "not that many": don't give a count or share.
- Brian said "confirmed they have paid it." Don't say AEBP verifies the payment date with the City or checks receipts; say the owner confirms payment.
- Legal point to pair it with: OMC 8.22.500 G allows the pass-through only if the fee is paid before it's delinquent (March 1). See `knowledge/laws/oakland-rap-fee.md`.

**Used in:** Dev post 10623 and video page 10624 (Dec 14, 2026 cornerstone). Planned: Dec 17, 2026 Thursday Tip.

