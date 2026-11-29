# Round 03 staged editorial review — 6614

**HOLD pending fixes** · California Eviction Notice Requirements (2027): How to Serve a 3-Day, 30-Day & 60-Day Notice

Staged review of reviews/posts/6614/6614-new.html at remote commit af85dc3d9e75d3da08ac400e1c7996c6a8c242b3; no WordPress writes. Claude combined response at reviews/posts/6614/02-revision-response.json covers main findings; no separate 6761 response found. Old video and mandatory 8-day rule removed; same-day and date advice qualified; 1167, late fees and waiver corrected; deadline FAQ and tables remain inconsistent. Chaptered bill snapshots independently read; live LegInfo returned 403. Berkeley official guidance checked; Measure X transition not independently verified. Final forms and deployed metadata/schema not fully checked. Remote committed state only; local tree unavailable. Timestamp approximate for this review session. Planned Nov 30 update date is future relative to review date.

## Gates

### GATE-LEGAL-ACCURACY — FAIL

#### 6614-R03-F01 — Type A

Finding: “The three-day period excludes Saturdays, Sundays and judicial holidays (C.C.P. §1161), so only court days are counted.”

Root cause/source: FAQ and both service tables still generalize curable-notice rule; California Courts https://selfhelp.courts.ca.gov/eviction-landlord/fill-out and https://selfhelp.courts.ca.gov/eviction-landlord/notice-deliver.

Fix: For a 3-Day Notice to Pay Rent or Quit or a 3-Day Notice to Cure or Quit, exclude Saturdays, Sundays and judicial holidays. For an unconditional 3-Day Notice to Quit, count calendar days, subject to applicable last-day rules. Do not count the day service is completed. [Both tables: label period as for pay-or-quit/cure-or-quit; change Day of service to Count begins the next day.]

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

#### 6614-R03-F02 — Type A

Finding: “not corrected, not a second chance. You start over.”

Root cause/source: Intro escaped global revision; absolute consequence conflicts with corrected body.

Fix: A legally defective notice or improper service can prevent a judgment for possession and may require restarting the notice and filing process.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

#### 6614-R03-F04 — Type A

Finding: “Owner moving into the unit 60-Day Notice to Terminate”

Root cause/source: Notice lengths depend on occupancy, coverage, exemptions and local rules; Civil Code 1946.1 and 1946.2. Both tables and detailed 30/60-day definitions should be qualified.

Fix: Applicable termination notice period, generally 30 or 60 days under state law, subject to exceptions and local requirements.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

#### 6614-R03-F05 — Type A

Finding: “Also at least one photo of the site with a readable date, time and GPS stamp”

Root cause/source: CCP 417.10 requires photos of each effected or attempted service; CCP 415.45(d)(2) requires at least one residential abode attempt when ascertainable, subject to exceptions. Chaptered bills in knowledge/sources/state/bills.

Fix: One or more photographs of each effected or attempted service with readable date, time and GPS or equivalent coordinates, subject to statutory exceptions and required explanations. For residential unlawful detainer court-ordered posting, at least one attempt generally must be at the dwelling or usual abode when reasonably ascertainable, subject to statutory exceptions.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

#### 6614-R03-F06 — Type B

Finding: “The Judicial Council has proposed revised forms to carry out AB 747”

Root cause/source: October 16 2026 Judicial Council action https://jcc.legistar.com/LegislationDetail.aspx?GUID=7033F86C-5B1B-46E4-8FEB-61775ADD5A5B&ID=8280262; final forms not individually inspected.

Fix: The Judicial Council considered new and revised forms implementing AB 747 on October 16, 2026. Your attorney will use the forms in effect when the case is filed.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

#### 6614-R03-F07 — Type B

Finding: “The single most common eviction error — and the one with the most expensive consequences”

Root cause/source: Unsupported superlative; anecdote log expressly excludes frequency claims.

Fix: One potentially costly eviction error is serving the wrong notice type for the situation.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

#### 6614-R03-F08 — Type B

Finding: “many eviction attorneys wait an extra five days before filing as a precaution”

Root cause/source: Eight-day formula removed, but prevalence claim remains unsupported. DRE guidance recognizes uncertainty, not frequency: https://dre.ca.gov/publications/ResourceGuidebook/gb11_terminations.html.

Fix: CCP §1162 does not expressly add five days for substituted or post-and-mail service. Confirm the applicable filing deadline with your eviction attorney.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

#### 6614-R03-script-count — Type A

Finding: “For those two, the three days start the day after service and skip Saturdays, Sundays and court holidays.”

Root cause/source: Ambiguous antecedent following mention of three categories; California Courts distinguishes curable and unconditional notices.

Fix: For three-day notices allowing payment or correction, exclude the day of service, weekends and court holidays.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

#### 6614-R03-script-sub — Type A

Finding: “If the tenant isn't at home or at work, leave it with a responsible adult at either place and mail a copy to the tenant's home. Posting it on the door and mailing a copy is the last resort.”

Root cause/source: CCP 1162 requires absence from both locations; posting has statutory conditions and delivery to resident if found.

Fix: If the tenant is absent from both home and their usual workplace, substituted service may be available by leaving the notice with a suitable person at either location and mailing it to the tenant's home. Posting and mailing is a last resort, subject to additional statutory conditions.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

#### 6614-R03-script-photo — Type A

Finding: “the proof of service generally needs a photo stamped with the date, time and GPS location.”

Root cause/source: CCP 417.10(a) as amended requires photos of each effected or attempted service, subject to exceptions; chaptered AB 747 and AB 2042 repository snapshots.

Fix: The proof of service generally needs date-, time- and GPS-stamped photographs of each completed or attempted service, subject to statutory exceptions.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

### GATE-LOCAL-ACCURACY — FAIL

#### 6614-R03-F03 — Type A/B

Finding: “The Berkeley Rent Stabilization Board requires that rental units be registered before a landlord can pursue eviction.”

Root cause/source: Overbroad coverage and missing specific notice/filing requirements; current official guidance https://rentboard.berkeleyca.gov/rights-responsibilities/evictions/just-cause-other-local-requirements. Measure X applicability still needs separate verification.

Fix: For properties covered by Berkeley’s Rent Ordinance, B.M.C. §13.76.130 and Rent Board regulations require the applicable just cause, Rent Board contact information and allegations of compliance with applicable registration, lawful rent and habitability requirements. Include the applicable Tenant Protection Ordinance notice. File copies of termination notices and the summons and complaint with the Rent Board within three business days of delivery to the tenant. Additional protections, including minimum unpaid-rent thresholds, may apply; confirm current coverage and requirements before serving.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

### GATE-TECHNICAL-SEO — FAIL

#### 6614-R03-production — Type B

Finding: “🎥 Video in production.”

Root cause/source: Staged HTML and metadata reviewed, but actual recording, embed, deployed schema, links and final metadata unverified. Do not mark production complete.

Fix: Watch the updated 2027 video. [Publish this label only after the new recording is embedded and verified.]

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

### GATE-COMPLIANCE-RISK — FAIL

#### 6614-R03-advice — Type A

Finding: “No. You can re-serve a corrected notice as soon as it is ready — there is no mandatory waiting period between a dismissed UD and re-serving.”

Root cause/source: Overbroad advice without checking dismissal grounds and case facts.

Fix: Whether and when a corrected notice can be served depends on the dismissal and circumstances. Confirm the next step with your eviction attorney.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

### GATE-ANECDOTE-INTEGRITY — PASS


### CORNERSTONE-COMPANION-VIDEO — FAIL

#### 6614-R03-recording — Type B

Finding: “Video Script”

Root cause/source: Replacement script not yet recorded; verify SRT and embed before publishing, and do not relabel script as transcript until verified.

Fix: Video Transcript [only after verifying against actual recording; otherwise retain Video Script].

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

## Scores (estimates)

- SCORE-SEO: 94/90 PASS
- SCORE-GEO: 92/95 FAIL
- SCORE-EEAT: 94/95 FAIL
- SCORE-READABILITY: 92/90 PASS
- SCORE-CONVERSION: 92/85 PASS
- SCORE-OVERALL: 93/95 FAIL

## Strengths

- Most prior findings resolved; original recording removed from staged pages; accurate central distinction between termination notice and summons service.
- AB 747 and AB 2042 chaptered texts support 2027 core changes; December-to-January complaint interpretation appropriately qualified.
- Company claims now documented in current anecdote log.

## Article fixes

- Apply remaining findings in staged HTML and both copies of script; synchronize external master script before recording.
- Add CCP 1166(a)(5) complaint form or attached proof-of-service option.
- Qualify CCP 473.2 burden shift as motion meeting subdivision (b), with evidence, for service attempted or completed on or after Jan 1 2027.
- Verify Measure X transition, local requirements and final Judicial Council forms; replace or qualify unsupported claims.
- Confirm old YouTube video's correction or unlisting with owner; verify new recording, SRT, embed, chapter links, rendered schema and production links before release.

## Operating system improvements

- For staged refreshes, audit staged HTML not live WP and scan every repeated statement across FAQ, tables, graphics and script; record both post response dispositions.