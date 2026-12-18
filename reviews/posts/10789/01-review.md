# 10789 — Virtual Staging and AI Listing Photos: California's 2027 Rule Explained (Video)

**Recommendation** — Hold pending fixes

Pre-Publish Audit against repository commit `f3d11bb6c75efb72c30696aeed63ff64fa6e0a71`. Standards 0.5, sourcing 0.2, review format 0.3, automation 0.1, and `video-review.md 0.1`.

[WordPress draft](https://dev.alleastbayproperties.com/?post_type=video&p=10789)

Reviewed the full AEBP-Dev draft snapshot modified 2026-12-17 19:20:29 in site time. The snapshot returned no GMT modification field. VIDEO-TRANSCRIPT-LITERAL passes for draft labeling. Verbatim comparison is pending the recording. VIDEO-CONSISTENCY passes for script parity, with shared legal and clarity edits tracked separately. The final video, schema and production links are pending.

## Gates

- GATE-LEGAL-ACCURACY — **FAIL** (10789-F01)
- GATE-LOCAL-ACCURACY — **PASS**
- GATE-TECHNICAL-SEO — **FAIL** (10789-F02)
- GATE-COMPLIANCE-RISK — **PASS**
- GATE-ANECDOTE-INTEGRITY — **PASS**
- VIDEO-TRANSCRIPT-LITERAL — **PASS**
- VIDEO-CONSISTENCY — **PASS**

## Findings

### 10789-F01 — Type A

**Finding** — If the image started as a photo, the ad also needs the unaltered original, or a link or QR code to it.

**Root cause** — Key Takeaways and the script omit the public-page and clear-identification requirements. The summary also omits the disclosure instruction when the original is linked. The intro says right next to the image, while the statute permits on or adjacent. The chapter outline should carry the exception for common edits only when they preserve representation. knowledge/sources/state/bills/ab-2025-2026.txt, §2 (Civ. Code §1940.11), checked against chaptered AB 2025: https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260AB2025

**Fix** — Intro: “Starting January 1, 2027, the disclosure goes on or next to the altered image.” Takeaway: “If the altered image began with a camera or another capture device, include the original or provide a link, URL or QR code to a public page that clearly identifies it. Tell readers in the disclosure how to find the original if you use one of those routes.” Outline: “Everyday edits that preserve how the property is represented.” In the script use “If the altered image started with a camera or another capture device, include the unaltered image in the ad. You can also use a link, web address or QR code that takes renters to a public page clearly identifying the original. If you use one, say in the disclosure how to find it. A fully AI-generated image still needs the disclosure.” Replace the carryover lines with “The law gives no express exception for ads already running. Our recommendation is to update those ads before January 1: add the disclosure and make the original available where required.”

**Future prevention** — Check standalone video text and both script copies against §1940.11 before recording.

### 10789-F02 — Type A

**Finding** — Chapter timestamps will be added once the video is live.

**Root cause** — The snapshot has a production placeholder, no embed, no chapter timestamps, no thumbnail and no original recording available for playback or transcript verification. The draft correctly labels the dialogue Video Script.

**Fix** — Replace “🎥 Video in production. It will appear here once it's live.” with the playable final embed. Verify the published URLs, self-canonicals, reciprocal links and rendered structured data. Set the final thumbnail and add chapter timestamps from the recording. After comparing the text with the recording, label the verbatim block “Video Transcript.” Verify VideoObject against the real media and confirm the owner CTA and reciprocal blog link on the public page.

**Future prevention** — Run a final playback, thumbnail, chapter, schema and transcript check when the video is ready.

## Scores (estimates)

| Category | Score / threshold | Result | What’s working | What’s holding it back |
| --- | --- | --- | --- | --- |
| SCORE-SEO | 88 / 90 | FAIL | Specific topic, dedicated metadata and article links | Unfinished video and structured data |
| SCORE-GEO | 92 / 95 | FAIL | Standalone takeaways and chaptered source link | Key instructions for accessing the original are incomplete |
| SCORE-EEAT | 94 / 95 | FAIL | Confirmed AEBP workflow and primary law source | Public-page and identifying details are missing |
| SCORE-READABILITY | 94 / 90 | PASS | Concrete hook and spoken examples | Carryover wording could identify it as preparation advice |
| SCORE-CONVERSION | 88 / 85 | PASS | Owner CTA and path back to the guide | Playback is pending |
| SCORE-OVERALL | 90 / 95 | FAIL | Script and article script agree at this snapshot | Shared edits and launch checks are pending |

## Strengths worth preserving

- The empty-room and utility-pole examples show what a substantive edit looks like.
- The draft uses Video Script and has matching dialogue in the article. Apply the same revisions to both copies before recording.

## Claim provenance

- **10789-C01** (documented) — most of our listing photos come from a professional photographer, and sometimes the agent shoots them — knowledge/company/anecdote-log.md, 2026-11-12 (Brian confirmation)
- **10789-C02** (documented) — We've used virtual staging before, but not often. — knowledge/company/anecdote-log.md, 2026-11-12 (Brian confirmation)
- **10789-C03** (documented) — Any staged photo we use after January first will carry the label and the original. — knowledge/company/anecdote-log.md, 2026-11-12 (Brian confirmation)
- **10789-C04** (documented) — AEBP has managed East Bay rentals since 2005. — knowledge/company/overview.md
- **10789-C05** (documented) — We handle the photography, the listing and the compliance details like this one — knowledge/company/anecdote-log.md, 2026-11-12 (Brian confirmation); knowledge/company/overview.md; https://alleastbayproperties.com/how-aebp-uses-ai/

## Article fixes

- 10789-F01 — Intro: “Starting January 1, 2027, the disclosure goes on or next to the altered image.” Takeaway: “If the altered image began with a camera or another capture device, include the original or provide a link, URL or QR code to a public page that clearly identifies it. Tell readers in the disclosure how to find the original if you use one of those routes.” Outline: “Everyday edits that preserve how the property is represented.” In the script use “If the altered image started with a camera or another capture device, include the unaltered image in the ad. You can also use a link, web address or QR code that takes renters to a public page clearly identifying the original. If you use one, say in the disclosure how to find it. A fully AI-generated image still needs the disclosure.” Replace the carryover lines with “The law gives no express exception for ads already running. Our recommendation is to update those ads before January 1: add the disclosure and make the original available where required.”
- 10789-F02 — Replace “🎥 Video in production. It will appear here once it's live.” with the playable final embed. Verify the published URLs, self-canonicals, reciprocal links and rendered structured data. Set the final thumbnail and add chapter timestamps from the recording. After comparing the text with the recording, label the verbatim block “Video Transcript.” Verify VideoObject against the real media and confirm the owner CTA and reciprocal blog link on the public page.

## Operating System improvements

No additional changes identified for the video manifest.
