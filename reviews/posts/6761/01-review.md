# Editorial review — Post 6761

**How to Serve a California Eviction Notice (Video, 4 min)**

Reviewed November 28, 2026 · Retrospective pre-publish-standard audit · **HOLD pending fixes**

Repository: 6d4244a535606872b34e8d24ef23c4b60e4649e2

Retrospective audit of published development posts. External statutory verification, local ordinance verification, metadata/schema and manifest checks incomplete; no final legal clearance. Remote main SHA recorded at artifact creation; clean denotes remote committed snapshot only, local working tree unavailable. Timestamp uses conversation review start. Sources to verify: https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CCP&sectionNum=1161.; https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CCP&sectionNum=1162.; https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CCP&sectionNum=1167.; https://selfhelp.courts.ca.gov/eviction-landlord/notice; Civil Code §§1946.1–1946.2. Earlier chat citations were not verified in this session; do not rely on them as evidence.

## Gates and findings

### GATE-LEGAL-ACCURACY — FAIL

#### 6761-mail — Type A

- Finding: “Post-and-mail extends a 3-Day Notice to 8 days.”
- Root cause: CCP 1162 does not expressly prescribe five extra days; case law on mailing timing needs verification. An eight-day shortcut also conflates calendar and court days.
- Replacement: CCP §1162 does not expressly add five days for substituted or post-and-mail service. Confirm the applicable deadline with an eviction attorney.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6761-date — Type A

- Finding: “The notice date must match the service date.”
- Root cause: Preparation date is confused with actual service date.
- Replacement: Accurately record the actual service date. Dating the notice on that date is a recommended record-keeping practice, not an express requirement of CCP §§1161–1162.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6761-same — Type A

- Finding: “Both steps of substituted service and post-and-mail are required on the same day.”
- Root cause: Statutory mailing requirement is conflated with recommended timing.
- Replacement: Mailing is required for substituted and post-and-mail service. Completing the steps on the same day is recommended practice.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6761-count — Type A

- Finding: “The notice period starts the same day.”
- Root cause: Service date is conflated with day one; unconditional quit notices differ from curable notices.
- Replacement: Do not count the day service is completed. For pay-or-quit and cure-or-quit notices exclude weekends and judicial holidays; unconditional quit notices generally count calendar days, subject to applicable last-day rules.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6761-sub — Type A

- Finding: “If the tenant isn't home, you can give the notice to an adult household member.”
- Root cause: CCP 1162 conditions omitted.
- Replacement: If the tenant is absent from both their residence and usual place of business, leave a copy with a person of suitable age and discretion at either location and mail a copy to the residence.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6761-dismiss — Type A

- Finding: “Wrong notice type = automatic dismissal.”
- Root cause: Overstates outcome and conflates a potential defense with inevitable disposition.
- Replacement: A legally defective notice or improper service can prevent a judgment for possession and may require restarting the notice and filing process.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6761-length — Type A

- Finding: “There are three main notice types, and which one you use is determined by why you're ending the tenancy — not how long the tenant has been there.”
- Root cause: Occupancy duration matters for periodic termination and just-cause coverage.
- Replacement: The reason for termination determines the notice category. Occupancy duration, exemptions, state and local just-cause rules and special notice requirements determine whether termination is permitted and which notice period applies.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

### GATE-LOCAL-ACCURACY — FAIL

#### 6761-local — Type B

- Finding: “Oakland and Berkeley add requirements on top of state law.”
- Root cause: Current ordinance, filing requirements and Measure X effective dates not independently checked in this pass.
- Replacement: For covered Oakland and Berkeley properties, confirm applicable grounds, notice language, registration, filing and cure requirements against current city ordinances and official guidance before serving.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

### GATE-TECHNICAL-SEO — FAIL

#### 6761-tech — Type B

- Finding: “Schedule a FREE Consultation →”
- Root cause: Development-domain CTA; metadata, schema and deployed links not fully verified.
- Replacement: Schedule a free consultation →
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

### GATE-COMPLIANCE-RISK — FAIL

#### 6761-advice — Type A

- Finding: “No exceptions.”
- Root cause: Overconfident instructions risk individualized deadline advice.
- Replacement: Confirm the applicable deadline and notice requirements with an eviction attorney.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

### GATE-ANECDOTE-INTEGRITY — FAIL

#### 6761-C1 — Type B

- Finding: “Most landlords who lose an eviction case didn't lose because they lacked a valid reason.”
- Root cause: No supporting record verified.
- Replacement: A defective notice may create a dispute and delay recovery of possession; consult an eviction attorney about the circumstances.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6761-C2 — Type B

- Finding: “The Tuesday/Thursday scenario we see every month”
- Root cause: No supporting record verified.
- Replacement: A defective notice may create a dispute and delay recovery of possession; consult an eviction attorney about the circumstances.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6761-C3 — Type B

- Finding: “a single notice defect typically adds 4 to 8 weeks before you can refile.”
- Root cause: No supporting record verified.
- Replacement: A defective notice may create a dispute and delay recovery of possession; consult an eviction attorney about the circumstances.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6761-C4 — Type B

- Finding: “Every notice All East Bay Properties serves is reviewed against current California law and the applicable local ordinance before it goes out.”
- Root cause: No supporting record verified.
- Replacement: A defective notice may create a dispute and delay recovery of possession; consult an eviction attorney about the circumstances.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6761-C5 — Type B

- Finding: “Every service attempt is documented.”
- Root cause: No supporting record verified.
- Replacement: A defective notice may create a dispute and delay recovery of possession; consult an eviction attorney about the circumstances.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

#### 6761-C6 — Type B

- Finding: “every owner in our portfolio has a complete, timestamped maintenance and legal history accessible in their AppFolio portal”
- Root cause: No supporting record verified.
- Replacement: A defective notice may create a dispute and delay recovery of possession; consult an eviction attorney about the circumstances.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

### VIDEO-TRANSCRIPT-LITERAL — FAIL

#### 6761-video — Type A

- Finding: “Video Transcript”
- Root cause: Material recording errors remain; correction must be before player, not hidden inside transcript.
- Replacement: Important legal clarification: This recording predates corrections to notice timing, mailing, notice dates and substituted service. See the updated written guide before relying on the video. Preserve the verbatim transcript; replace recording or affected portions where feasible.
- Prevention: Check article, companion page, graphics and recorded-video correction notice together.

## Estimated scores

| Category | Estimate | Threshold | Status |
|---|---:|---:|---|
| SCORE-SEO | 86 | 90 | FAIL |
| SCORE-GEO | 72 | 95 | FAIL |
| SCORE-EEAT | 69 | 95 | FAIL |
| SCORE-READABILITY | 91 | 90 | PASS |
| SCORE-CONVERSION | 89 | 85 | PASS |
| SCORE-OVERALL | 81 | 95 | FAIL |

## Claim provenance

- 6761-C1: “Most landlords who lose an eviction case didn't lose because they lacked a valid reason.” — unverified.
- 6761-C2: “The Tuesday/Thursday scenario we see every month” — unverified.
- 6761-C3: “a single notice defect typically adds 4 to 8 weeks before you can refile.” — unverified.
- 6761-C4: “Every notice All East Bay Properties serves is reviewed against current California law and the applicable local ordinance before it goes out.” — unverified.
- 6761-C5: “Every service attempt is documented.” — unverified.
- 6761-C6: “every owner in our portfolio has a complete, timestamped maintenance and legal history accessible in their AppFolio portal” — unverified.

## Strengths

Chapter list, transcript and article cross-link.

## Article fixes

- Correct all occurrences of flagged claims, including SVG diagrams, FAQ, excerpts and chapter labels.
- Place legal correction before video embed on both pages; preserve original transcript; update YouTube description and pinned comment; consider replacement recording.
- Verify current local ordinances and statutory sources before final clearance.
- Consolidate duplicate FAQs, update completed series links and normalize production URLs where applicable.

## Operating system improvements

- Add regression check for correction propagation across article, video, transcript, diagrams and YouTube description.
- Add deadline calculation regression for curable versus unconditional notices and summons service.
