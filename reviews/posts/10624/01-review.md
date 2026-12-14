# Editorial review for WordPress 10624

**East Bay Landlord Year-End Deadlines Explained (Video)**

**Pre-Publish Audit · Hold pending fixes**

December 13 Pacific. Reviewed the AEBP-Dev WordPress draft directly against repo 1514e0d and the December Week 2 package. Snapshot modified at 18:43:16 on December 13 in site time. Final rendering and playback await launch.

## Gates

- **GATE-LEGAL-ACCURACY** FAIL 10624-F01, 10624-F02, 10624-F03
- **GATE-LOCAL-ACCURACY** FAIL 10624-F04
- **GATE-TECHNICAL-SEO** FAIL 10624-F05
- **GATE-COMPLIANCE-RISK** PASS
- **GATE-ANECDOTE-INTEGRITY** PASS
- **VIDEO-TRANSCRIPT-LITERAL** PASS
- **VIDEO-CONSISTENCY** PASS

## Findings

### 10624-F01 · Type A / B

> If you need staff help, get it done this week or next. Security deposit interest for 2026 is due by January thirty-first.

**Root cause.** The relative instruction runs into Berkeley’s closure week. The takeaways and script also conflate the payment requirement and the Regulation 704 penalty cutoff. https://rentboard.berkeleyca.gov/elected-rent-board/news/rent-board-holiday-office-closure-2026-2027 https://rentboard.berkeleyca.gov/elected-rent-board/news/2027-aga-published-and-2026-security-deposit-interest-payment

**Fix.** “If you need staff help, contact the Rent Board before December 21. For units fully or partially covered by Berkeley’s Rent Ordinance, pay 2026 deposit interest at 0.6% by the end of December or credit it against January rent. If it remains unpaid after January 31, the tenant may deduct 10% of the deposit from a rent payment during 2027.” In takeaways use “Berkeley deposit interest: Pay by year-end or credit January rent. January 31 is the penalty cutoff.” Add the Rent Board’s November 4 notice to Laws & Resources.

**Future prevention.** Use fixed dates in recorded scripts and mirror the corrected script in 10623.

### 10624-F02 · Type A / B

> And starting January first, the AGA is two and a half percent and the relocation payment is twenty thousand, one hundred fifty-one dollars.

**Root cause.** The script omits the AGA eligibility cutoff and the types of termination triggering the quoted relocation payment. https://rentboard.berkeleyca.gov/elected-rent-board/news/2027-aga-published-and-2026-security-deposit-interest-payment https://rentboard.berkeleyca.gov/elected-rent-board/news/2027-adjustments-relocation-assistance-payments

**Fix.** “Starting January 1, 2027, eligible Berkeley landlords may apply the 2.5% AGA to fully covered tenancies that began before January 1, 2026, with proper written notice. The standard owner move-in and Ellis Act relocation payment rises to $20,151 on January 1, with another $6,717 for qualifying households.” Link the Rent Board relocation notice and mirror the corrected script in 10623.

**Future prevention.** Read eligibility and scope aloud with the numbers.

### 10624-F03 · Type A / B

> Pay on time and you can pass half to the tenant. Pay late and you can't.

**Root cause.** The page implies an automatic pass-through without the unit and billing qualifiers and uses inconsistent wording for the delinquency date. https://www.oaklandca.gov/files/assets/city/v/2/finance/documents/financial-reporting/master-fee-schedules/fiscal-year-2026-27-adopted-mfs.pdf#page=77 https://gocodebook.com/library/us/ca/oakland/title-8-health-and-safety/chapter-8.22-residential-rent-adjustments-and-evictions-5/article-iv-rent-program-service-fee https://cao-94612.s3.us-west-2.amazonaws.com/documents/Oakland-Rent-Adjustments-Regulations-w-Rent-Registry-Regulations-12.5.2023.PDF#page=39

**Fix.** “Oakland’s RAP fee is due January 1. It is $137 per covered unit under the adopted FY 2026–27 schedule. March 1 is the delinquency cutoff. For RAP-covered units, owners who pay on time may collect half from the tenant during the fiscal year in which the fee is due. Most of our Oakland owners ask us to pay the fee. When owners pay it themselves, we confirm payment before billing an eligible tenant share.” In takeaways use “For RAP-covered units, Oakland’s 50% pass-through depends on timely payment.” Link the adopted fee schedule and OMC §8.22.500.

**Future prevention.** Mirror the script in 10623 and verify the current regulations before describing the billing procedure.

### 10624-F04 · Type A / B

> In Emeryville, a valid license is also required before you can end a tenancy.

**Root cause.** The ordinance governs landlord-initiated termination for covered units and the March 1 delinquency rule is for existing annually taxed businesses. Direct city sources are missing from the page. https://ci.richmond.ca.us/DocumentCenter/View/75550/Rental-Property-Fee-Summary-English-FY-2025-2026#page=1 https://ecode360.com/46990009 https://ecode360.com/46994531

**Fix.** “Richmond rental owners should check their annual business license tax renewal by March 1. In Emeryville, annual business tax for existing landlords becomes delinquent if unpaid after March 1. A valid residential landlord business license is required for landlord-initiated termination of a tenancy in a unit covered by Emeryville’s landlord-tenant ordinance.” Match the takeaways to this scope, cite the Richmond City guidance and Emeryville code, and mirror the script in 10623.

**Future prevention.** Check covered-unit and existing-business qualifiers wherever the claims appear.

### 10624-F05 · Type A

> 🎥 Video in production. It will appear here once it's published.

**Root cause.** The draft advertises playback without a player or video metadata. The article link also promises a printable checklist, and the main body sections use H4.

**Fix.** Replace the placeholder with the final player and verify rendered VideoObject, thumbnail, captions and reciprocal production links. Use “the full deadline table, a worked RAP fee example and a year-end checklist.” Use H2 for the main sections if the template supplies the H1. Keep “Video Script” during production and switch to “Video Transcript” after checking the text against the recording.

**Future prevention.** Check the finished video and page together before launch.


## Estimated scores

| Category | Score | Minimum | Status | Working well | Needs attention |
|---|---:|---:|---|---|---|
| SCORE-SEO | 87 | 90 | FAIL | Focused title and video template | Player, schema and heading hierarchy |
| SCORE-GEO | 88 | 95 | FAIL | Takeaways and readable script | Missing timing and scope |
| SCORE-EEAT | 89 | 95 | FAIL | Documented workflow | Missing official citations |
| SCORE-READABILITY | 90 | 90 | PASS | Concise city sequence | Relative dates and compressed eligibility |
| SCORE-CONVERSION | 86 | 85 | PASS | Guide and owner CTA | Unfinished player and conditional checklist promise |
| SCORE-OVERALL | 87 | 95 | FAIL | Matches the article | Shared legal errors and unfinished playback |

## Strengths worth preserving

- The two WordPress scripts match, and the Video Script label is accurate during production.
- The owner workflow is documented. The page links to the guide and a live owner CTA.

## AEBP claim provenance

- “Most owners ask us to pay it, and then half goes on the tenant's ledger.” — knowledge/company/anecdote-log.md · 2026-12-13 and 2026-11-29
- “If an owner pays it themselves, we wait for them to confirm it's paid before charging the tenant.” — knowledge/company/anecdote-log.md · 2026-12-13

## Article fixes

- Apply 10624-F01.
- Apply 10624-F02.
- Apply 10624-F03.
- Apply 10624-F04.
- Apply 10624-F05.

## Editorial system follow-up

- Keep one reviewed script for both placements and compare the final recording before relabeling it as a transcript.
