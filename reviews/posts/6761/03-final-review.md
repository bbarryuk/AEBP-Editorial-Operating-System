# Round 03 staged editorial review — 6761

**HOLD pending fixes** · How to Serve a California Eviction Notice in 2027 (Video)

Staged review of reviews/posts/6614/6761-new.html at remote commit af85dc3d9e75d3da08ac400e1c7996c6a8c242b3; no WordPress writes. Claude combined response at reviews/posts/6614/02-revision-response.json covers main findings; no separate 6761 response found. Old video and mandatory 8-day rule removed; same-day and date advice qualified; 1167, late fees and waiver corrected; deadline FAQ and tables remain inconsistent. Chaptered bill snapshots independently read; live LegInfo returned 403. Berkeley official guidance checked; Measure X transition not independently verified. Final forms and deployed metadata/schema not fully checked. Remote committed state only; local tree unavailable. Timestamp approximate for this review session. Planned Nov 30 update date is future relative to review date.

## Gates

### GATE-LEGAL-ACCURACY — FAIL

#### 6761-R03-script-count — Type A

Finding: “For those two, the three days start the day after service and skip Saturdays, Sundays and court holidays.”

Root cause/source: Ambiguous antecedent following mention of three categories; California Courts distinguishes curable and unconditional notices.

Fix: For three-day notices allowing payment or correction, exclude the day of service, weekends and court holidays.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

#### 6761-R03-script-sub — Type A

Finding: “If the tenant isn't at home or at work, leave it with a responsible adult at either place and mail a copy to the tenant's home. Posting it on the door and mailing a copy is the last resort.”

Root cause/source: CCP 1162 requires absence from both locations; posting has statutory conditions and delivery to resident if found.

Fix: If the tenant is absent from both home and their usual workplace, substituted service may be available by leaving the notice with a suitable person at either location and mailing it to the tenant's home. Posting and mailing is a last resort, subject to additional statutory conditions.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

#### 6761-R03-script-photo — Type A

Finding: “the proof of service generally needs a photo stamped with the date, time and GPS location.”

Root cause/source: CCP 417.10(a) as amended requires photos of each effected or attempted service, subject to exceptions; chaptered AB 747 and AB 2042 repository snapshots.

Fix: The proof of service generally needs date-, time- and GPS-stamped photographs of each completed or attempted service, subject to statutory exceptions.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

#### 6761-R03-F04 — Type A

Finding: “plus date-, time- and GPS-stamped photos on the proof of service”

Root cause/source: Key Takeaways omits each attempt and statutory exceptions.

Fix: Photographs of each completed or attempted service, with readable date, time and GPS or equivalent coordinates, subject to statutory exceptions.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

### GATE-LOCAL-ACCURACY — FAIL

#### 6761-R03-local — Type B

Finding: “with the before-and-after table for 2027, a pre-service checklist and the Oakland and Berkeley rules”

Root cause/source: Companion relies on main guide for local requirements; Berkeley coverage and Measure X transition pending.

Fix: For covered Oakland and Berkeley properties, see the updated written guide and confirm current local rules with counsel.

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

### GATE-TECHNICAL-SEO — FAIL

#### 6761-R03-production — Type B

Finding: “🎥 Video in production.”

Root cause/source: Staged HTML and metadata reviewed, but actual recording, embed, deployed schema, links and final metadata unverified. Do not mark production complete.

Fix: Watch the updated 2027 video. [Publish this label only after the new recording is embedded and verified.]

Prevention: Search all staged body text, FAQ, tables, SVG and matching video scripts for the same claim before closing finding.

### GATE-COMPLIANCE-RISK — PASS


### GATE-ANECDOTE-INTEGRITY — PASS


### VIDEO-TRANSCRIPT-LITERAL — FAIL

#### 6761-R03-recording — Type B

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