# Editorial review for WordPress 10623

**East Bay Landlord Year-End Checklist for 2027: What's Due in December, on January 1 and by March 1**

**Pre-Publish Audit · Hold pending fixes**

December 13 Pacific. Reviewed the AEBP-Dev WordPress draft directly against repo 1514e0d and the December Week 2 package. Snapshot modified at 18:43:15 on December 13 in site time. GBP was outside the requested review. Final rendering and playback await launch.

## Gates

- **GATE-LEGAL-ACCURACY** FAIL 10623-F01, 10623-F02, 10623-F03
- **GATE-LOCAL-ACCURACY** FAIL 10623-F04, 10623-F05, 10623-F06
- **GATE-TECHNICAL-SEO** FAIL 10623-F07
- **GATE-COMPLIANCE-RISK** PASS
- **GATE-ANECDOTE-INTEGRITY** PASS
- **CORNERSTONE-STRUCTURE** PASS
- **CORNERSTONE-AEBP-VOICE** PASS
- **CORNERSTONE-COMPANION-VIDEO** PASS

## Findings

### 10623-F01 · Type A

> In Berkeley, security deposit interest must be paid by January 31

**Root cause.** The intro, Key Facts, meta, excerpt, checklist and shared script conflate the payment requirement and Regulation 704 penalty cutoff. https://rentboard.berkeleyca.gov/elected-rent-board/news/2027-aga-published-and-2026-security-deposit-interest-payment

**Fix.** For units fully or partially covered by Berkeley’s Rent Ordinance, pay 2026 deposit interest at 0.6% by the end of December or credit it against January rent. If it remains unpaid after January 31, the tenant may deduct 10% of the deposit from a rent payment during 2027. Use “January 31 penalty cutoff” in the calendar, excerpt and metadata. Use the same covered-unit qualifier throughout.

**Future prevention.** Keep the normal payment options and penalty cutoff in distinct calendar fields.

### 10623-F02 · Type A

> It applies to fully covered units for increases taking effect in 2027, with proper notice.

**Root cause.** The Rent Board excludes tenancies that began in 2026. “Any Berkeley notice” also overstates the scope of AGA and relocation figures. https://rentboard.berkeleyca.gov/elected-rent-board/news/2027-aga-published-and-2026-security-deposit-interest-payment https://rentboard.berkeleyca.gov/elected-rent-board/news/2027-adjustments-relocation-assistance-payments

**Fix.** Starting January 1, 2027, eligible Berkeley landlords may apply the 2.5% AGA to fully covered tenancies that began before January 1, 2026, with proper written notice. Unpaid deposit interest is one bar to taking the AGA. For the checklist use “For eligible 2027 rent increases, confirm the AGA and written notice. For owner move-in or Ellis Act terminations, check the applicable 2027 relocation amount and qualifying supplement.”

**Future prevention.** Carry eligibility and the type of termination into the table and script.

### 10623-F03 · Type A / B

> That charge is only allowed when the fee is paid before March 1.

**Root cause.** The article alternates between before and by March 1. OMC §8.22.500(F) calls unpaid fees delinquent if not paid by March 1. The fee schedule calls March 1 the delinquency date. The published Dec. 2023 RAP rules distinguish a standalone payment request from a charge treated as rent. The City’s current linked compilation did not load. https://gocodebook.com/library/us/ca/oakland/title-8-health-and-safety/chapter-8.22-residential-rent-adjustments-and-evictions-5/article-iv-rent-program-service-fee https://www.oaklandca.gov/files/assets/city/v/2/finance/documents/financial-reporting/master-fee-schedules/fiscal-year-2026-27-adopted-mfs.pdf#page=77 https://cao-94612.s3.us-west-2.amazonaws.com/documents/Oakland-Rent-Adjustments-Regulations-w-Rent-Registry-Regulations-12.5.2023.PDF#page=39

**Fix.** Oakland’s RAP fee is due January 1. It is $137 per covered unit under the adopted FY 2026–27 schedule. March 1 is the delinquency cutoff. For RAP-covered units, owners who pay on time may collect half from the tenant during the fiscal year in which the fee is due. In the checklist use “If you plan to collect the tenant share, confirm timely payment, unit eligibility and the applicable billing and notice rules.” In the service table use “AEBP bills the eligible tenant share after timely payment is confirmed.” Label the example “Four RAP-covered units, with the eligible tenant share collected on the timely-payment side” and change the left column to “Paid on time in January.” Say “1% per month or part of a month on the fee plus late charges.” In the FAQ specify that fee and related delinquency charges must be cleared to regain the ability to petition or respond.

**Future prevention.** Verify the current RAP regulations before teaching notice mechanics. Apply the same check to the December 17 tip.

### 10623-F04 · Type A / B

> Can't impose or petition for increases or respond to tenant petitions; failure to register is a defense in most evictions

**Root cause.** §8.22.510 sets the registration deadline and has a six-month forfeiture and cure provision for otherwise eligible RAP parties. City guidance distinguishes RAP units and Just Cause units when describing the consequences. https://gocodebook.com/library/us/ca/oakland/title-8-health-and-safety/chapter-8.22-residential-rent-adjustments-and-evictions-5/article-iv-rent-program-service-fee https://www.oaklandca.gov/Community/Housing-Programs-Support/Rent-Adjustment-Program-RAP/For-Property-Owners/Rental-Unit-Registration/Rent-Registration-Tenant-FAQs

**Fix.** “Oakland warns that missing registration can affect rent increases and RAP petitions for RAP-covered units. For Just Cause-covered units, failure to register can be raised as a defense in most evictions.” Link the City’s FAQ and cite §8.22.510 separately for the annual deadline.

**Future prevention.** Maintain separate citations for RAP fee delinquency and registration consequences.

### 10623-F05 · Type B

> 1.081% for owners of 1–4 units, 2.880% for 5 or more, plus a $4.00 state fee.

**Root cause.** The FY 2025–26 City fee sheet supports the figures for that year. I found no matching rate table in the adopted FY 2026–27 master schedule cited by the draft. https://ci.richmond.ca.us/DocumentCenter/View/75550/Rental-Property-Fee-Summary-English-FY-2025-2026#page=1 https://www.richmondca.gov/DocumentCenter/View/80176

**Fix.** “Richmond’s annual Business License Tax renewal is due March 1 under the City’s rental-owner guidance. Check the amount on the City’s current renewal notice. The Rent Program bills the Residential Rental Housing Fee separately. Follow the payment date on that bill.” Link the City’s rental-owner guidance.

**Future prevention.** Archive the current residential rental tax schedule before reusing the figures.

### 10623-F06 · Type A / B

> no valid license means no valid termination of tenancy

**Root cause.** EMC §5-40.03(a)(1) applies to landlord-initiated terminations for covered units. The annual tax delinquency date applies to existing businesses. The City FAQ identifies a separate renewal fee. https://ecode360.com/46990009 https://ecode360.com/46994531 https://www.emeryville.org/files/assets/city/v/1/finance/documents/business-license-faqs-updated_-march-2026.pdf

**Fix.** In Emeryville, annual business tax for existing landlords becomes delinquent if unpaid after March 1. A valid residential landlord business license is required for landlord-initiated termination of a tenancy in a unit covered by Emeryville’s landlord-tenant ordinance. If retaining the amount, use “The base tax is 0.10% of prior-year gross receipts, with a $25 minimum. See the City’s renewal instructions for additional fees.” Apply the covered-unit qualifier to Key Facts, FAQ and both script copies.

**Future prevention.** Cite the exact EMC subdivisions and the current FAQ.

### 10623-F07 · Type A

> https://dev.alleastbayproperties.com/east-bay-landlord-year-end-checklist-2027/

**Root cause.** Seven share URLs embed staging. The article promises a playable companion and chapters. Both drafts show a video placeholder, and the blog has no featured image.

**Fix.** Use https://alleastbayproperties.com/east-bay-landlord-year-end-checklist-2027/ inside all seven share URLs. Add the featured image and verify the rendered canonical, schema, final embed, chapters and reciprocal links. If the article launches first, remove the video placeholder and watch CTA until the companion is live.

**Future prevention.** Verify rendered production links and media before launch.


## Estimated scores

| Category | Score | Minimum | Status | Working well | Needs attention |
|---|---:|---:|---|---|---|
| SCORE-SEO | 89 | 90 | FAIL | Year and local search intent in title | Date framing in meta and staging share links |
| SCORE-GEO | 92 | 95 | FAIL | Date-first table and FAQ | Coverage and date type need precision |
| SCORE-EEAT | 93 | 95 | FAIL | Adopted fee schedule and documented examples | Richmond rates and pass-through sourcing |
| SCORE-READABILITY | 91 | 90 | PASS | City sections and worked example | Dense calendar columns |
| SCORE-CONVERSION | 88 | 85 | PASS | Relevant owner CTA and a live conversion path | Unfinished video path |
| SCORE-OVERALL | 90 | 95 | FAIL | Solid calendar format | Publication gates failed |

## Strengths worth preserving

- The date-first table, city sections, checklist and FAQ fit December Angle B.
- Oakland’s adopted fee schedule confirms $137 per covered unit. The worked example’s $608.83 late-payment total checks out.
- The owner-paid confirmation workflow and both anonymized city examples are documented. The related guides and owner CTA resolve on production.

## AEBP claim provenance

- “Every year we send all of our Oakland owners a RAP fee reminder, and most reply by asking us to pay it for them.” — knowledge/company/anecdote-log.md · 2026-12-13
- “The few owners who pay it themselves have to confirm it's paid before we charge the tenant half” — knowledge/company/anecdote-log.md · 2026-12-13 and 2026-11-29
- “We took on a new client whose multi-unit Berkeley properties had never been registered with the Rent Board.” — knowledge/company/anecdote-log.md · 2026-08-26 Berkeley registration
- “A client who had just bought a Richmond rental got a letter directly from the City of Richmond” — knowledge/company/anecdote-log.md · 2026-08-26 Richmond letter and 2026-08-29 correction
- “Where AEBP handles deposits, it's a January rent-ledger credit” — knowledge/company/anecdote-log.md · 2026-08-26 Berkeley deposit interest and 2026-09-04 clarification
- “AEBP has managed East Bay rentals since 2005” — knowledge/company/overview.md; knowledge/company/anecdote-log.md · Company overview and jurisdiction-specific observations
- “Worked example (hypothetical 4-unit Oakland building, $137 per unit)” — explicitly hypothetical

## Article fixes

- Apply 10623-F01.
- Apply 10623-F02.
- Apply 10623-F03.
- Apply 10623-F04.
- Apply 10623-F05.
- Apply 10623-F06.
- Apply 10623-F07.

## Editorial system follow-up

- Archive the current Oakland RAP regulation compilation and Richmond rental tax schedule. Review the live Week 1 Berkeley title for the same penalty-cutoff shorthand.
