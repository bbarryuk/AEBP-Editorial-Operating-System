# Editorial review — Post 6614

**California Eviction Notice Requirements (2026): How to Serve a 3-Day, 30-Day & 60-Day Notice**

Reviewed November 28, 2026 · Retrospective pre-publish-standard audit · **HOLD pending fixes**

Repository: 6d4244a535606872b34e8d24ef23c4b60e4649e2

Retrospective audit of published development posts. External statutory verification, local ordinance verification, metadata/schema and manifest checks incomplete; no final legal clearance. Remote main SHA recorded at artifact creation; clean denotes remote committed snapshot only, local working tree unavailable. Timestamp uses conversation review start. Sources to verify: https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CCP&sectionNum=1161.; https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CCP&sectionNum=1162.; https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CCP&sectionNum=1167.; https://selfhelp.courts.ca.gov/eviction-landlord/notice; Civil Code §§1946.1–1946.2. Earlier chat citations were not verified in this session; do not rely on them as evidence.

## Gates and findings

### GATE-LEGAL-ACCURACY — FAIL

#### 6614-mail — Type A

- Finding: “In practice, that treats a 3-Day Notice served by post-and-mail as roughly an 8-day wait before you file a UD.”
- Root cause: CCP 1162 does not expressly prescribe five extra days; case law on mailing timing needs verification. An eight-day shortcut also conflates calendar and court days.
- Replacement: CCP §1162 does not expressly add five days for substituted or post-and-mail service. Confirm the applicable deadline with an eviction attorney.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-date — Type A

- Finding: “Fill in the date by hand the moment you serve it. No exceptions.”
- Root cause: Preparation date is confused with actual service date.
- Replacement: Accurately record the actual service date. Dating the notice on that date is a recommended record-keeping practice, not an express requirement of CCP §§1161–1162.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-same — Type A

- Finding: “you also have to mail a copy to the tenant on the same day.”
- Root cause: Statutory mailing requirement is conflated with recommended timing.
- Replacement: Mailing is required for substituted and post-and-mail service. Completing the steps on the same day is recommended practice.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-count — Type A

- Finding: “The notice period begins the day of service.”
- Root cause: Service date is conflated with day one; unconditional quit notices differ from curable notices.
- Replacement: Do not count the day service is completed. For pay-or-quit and cure-or-quit notices exclude weekends and judicial holidays; unconditional quit notices generally count calendar days, subject to applicable last-day rules.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-sub — Type A

- Finding: “If the tenant isn't home, you can give the notice to an adult household member.”
- Root cause: CCP 1162 conditions omitted.
- Replacement: If the tenant is absent from both their residence and usual place of business, leave a copy with a person of suitable age and discretion at either location and mail a copy to the residence.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-dismiss — Type A

- Finding: “California courts in Alameda County — and throughout the state — do not have discretion to overlook notice defects or allow amendments mid-proceeding.”
- Root cause: Overstates outcome and conflates a potential defense with inevitable disposition.
- Replacement: A legally defective notice or improper service can prevent a judgment for possession and may require restarting the notice and filing process.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-length — Type A

- Finding: “Notice type is determined by the reason for termination — not the length of tenancy.”
- Root cause: Occupancy duration matters for periodic termination and just-cause coverage.
- Replacement: The reason for termination determines the notice category. Occupancy duration, exemptions, state and local just-cause rules and special notice requirements determine whether termination is permitted and which notice period applies.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-response — Type A

- Finding: “plus five more court days if service was completed by mail.”
- Root cause: CCP 1167(b) addresses qualifying service via Secretary of State confidentiality program, not generic mailing.
- Replacement: A defendant generally has ten court days after service of the summons and complaint to respond. The method of service determines when service is complete; the additional five court days in CCP §1167(b) applies to qualifying confidentiality-program service.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-fees — Type A

- Finding: “amounts that include late fees not specified in the lease”
- Root cause: Implies lease-authorized late fees are collectible as rent in residential three-day demand.
- Replacement: Demand only legally collectible past-due rent; do not include late fees, utilities, damages or other non-rent charges.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-waiver — Type A

- Finding: “The legal consequence is that you've signaled the tenancy continues and must start the process over.”
- Root cause: Waiver is fact dependent.
- Replacement: Accepting rent after a termination notice may constitute waiver or affect enforceability. Consult an eviction attorney before accepting payment or proceeding.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-termination — Type A

- Finding: “relocation assistance must accompany the termination.”
- Root cause: Civil Code 1946.1 and 1946.2 coverage, timing and waiver alternatives omitted.
- Replacement: For covered no-fault terminations, follow applicable state and local notice and relocation rules. State law may permit direct payment or waiver of final-month rent. Confirm applicability and timing with counsel.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

### GATE-LOCAL-ACCURACY — FAIL

#### 6614-local — Type B

- Finding: “Berkeley notices must also comply with the city's Good Cause Ordinance”
- Root cause: Current ordinance, filing requirements and Measure X effective dates not independently checked in this pass.
- Replacement: For covered Oakland and Berkeley properties, confirm applicable grounds, notice language, registration, filing and cure requirements against current city ordinances and official guidance before serving.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

### GATE-TECHNICAL-SEO — FAIL

#### 6614-tech — Type B

- Finding: “Schedule a FREE Consultation →”
- Root cause: Development-domain CTA; metadata, schema and deployed links not fully verified.
- Replacement: Schedule a free consultation →
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

### GATE-COMPLIANCE-RISK — FAIL

#### 6614-advice — Type A

- Finding: “When in doubt, wait one additional day before filing.”
- Root cause: Overconfident instructions risk individualized deadline advice.
- Replacement: Confirm the applicable deadline and notice requirements with an eviction attorney.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

### GATE-ANECDOTE-INTEGRITY — FAIL

#### 6614-C1 — Type B

- Finding: “most dismissed eviction cases we see are not because the landlord lacked a valid reason”
- Root cause: No supporting record verified.
- Replacement: A defective notice may create a dispute and delay recovery of possession; consult an eviction attorney about the circumstances.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-C2 — Type B

- Finding: “the wrong date — is the most common purely avoidable cause of UD dismissal we see among self-managing landlords”
- Root cause: No supporting record verified.
- Replacement: A defective notice may create a dispute and delay recovery of possession; consult an eviction attorney about the circumstances.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-C3 — Type B

- Finding: “A single notice defect in a contested East Bay situation typically adds 4 to 8 weeks to the process”
- Root cause: No supporting record verified.
- Replacement: A defective notice may create a dispute and delay recovery of possession; consult an eviction attorney about the circumstances.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-C4 — Type B

- Finding: “Every notice is checked against the current version of state law and the applicable local ordinance before it is served.”
- Root cause: No supporting record verified.
- Replacement: A defective notice may create a dispute and delay recovery of possession; consult an eviction attorney about the circumstances.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6614-C5 — Type B

- Finding: “We see this all the time with self-managing landlords.”
- Root cause: No supporting record verified.
- Replacement: A defective notice may create a dispute and delay recovery of possession; consult an eviction attorney about the circumstances.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

### CORNERSTONE-COMPANION-VIDEO — FAIL

#### 6614-video — Type A

- Finding: “Note (September 2026): Since this video was recorded”
- Root cause: Material recording errors remain; correction must be before player, not hidden inside transcript.
- Replacement: Important legal clarification: This recording predates corrections to notice timing, mailing, notice dates and substituted service. See the updated written guide before relying on the video. Preserve the verbatim transcript; replace recording or affected portions where feasible.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

## Estimated scores

| Category | Estimate | Threshold | Status |
|---|---:|---:|---|
| SCORE-SEO | 92 | 90 | PASS |
| SCORE-GEO | 85 | 95 | FAIL |
| SCORE-EEAT | 82 | 95 | FAIL |
| SCORE-READABILITY | 87 | 90 | FAIL |
| SCORE-CONVERSION | 91 | 85 | PASS |
| SCORE-OVERALL | 87 | 95 | FAIL |

## Claim provenance

- 6614-C1: “most dismissed eviction cases we see are not because the landlord lacked a valid reason” — unverified.
- 6614-C2: “the wrong date — is the most common purely avoidable cause of UD dismissal we see among self-managing landlords” — unverified.
- 6614-C3: “A single notice defect in a contested East Bay situation typically adds 4 to 8 weeks to the process” — unverified.
- 6614-C4: “Every notice is checked against the current version of state law and the applicable local ordinance before it is served.” — unverified.
- 6614-C5: “We see this all the time with self-managing landlords.” — unverified.

## Strengths

Direct answer, key facts, comparison tables and pre-service checklist; preserve existing qualified September corrections.

## Article fixes

- Correct all occurrences of flagged claims, including SVG diagrams, FAQ, excerpts and chapter labels.
- Place legal correction before video embed on both pages; preserve original transcript; update YouTube description and pinned comment; consider replacement recording.
- Verify current local ordinances and statutory sources before final clearance.
- Consolidate duplicate FAQs, update completed series links and normalize production URLs where applicable.

## Operating system improvements

- Add regression check for correction propagation across article, video, transcript, diagrams and YouTube description.
- Add deadline calculation regression for curable versus unconditional notices and summons service.
