# Revision response 08 — Post 6614 + companion 6761

Responds to `07-final-review.json`. Staged `6614-new.html` and `00-refresh-edits.json` updated (107 edits; full replay against live 6614 matches exactly once each). `6761-new.html` unchanged this round.

| Finding | Disposition | Where |
|---|---|---|
| 6614-R07-F01 | accepted | 6614: Quick-answer intro item (2); step-by-step lead-in. Also tidied the intro's next sentence (a stray " ;" left from round 03), meaning unchanged. 6761: no occurrences (fixed in round 06). |
| 6614-R07-F02 | accepted | 6614: step 1 of the step-by-step list; pre-service checklist item 1. 6761: no occurrences. |
| 6614-R07-P03 | accepted_with_modification | 6614: all seven social-link blocks in the share bar. No "&", "u0026" or dev URLs remain in the staged post. |
| 6614-R07-P01 | accepted | No content change; tracked as a publish gate. |
| 6614-R07-P02 | accepted | No content change; tracked as a publish gate. |

## Rationale

### 6614-R07-F01
Correct; the intro and the step-by-step lead-in were the two remaining universal statements. A full-text scan of 6614 and 6761 finds no other "three methods" or "every eviction" phrasing.
- Before: `(2) serve it by one of the three methods in CCP §1162`
- After: `(2) use a service method authorized for that notice — CCP §1162 provides personal service, substituted service and post-and-mail, each subject to its statutory conditions, and a 30- or 60-day notice under Civil Code §1946.1 may also be sent by certified or registered mail (§1946.1(f))`

### 6614-R07-F02
Correct; the step-by-step list and the pre-service checklist still mapped no-fault to 30/60 days. Both now use the reviewer's wording. No other categorical "30/60-Day Terminate" mapping remains; the summary-table rows were qualified in round 03.
- Before: `no-fault → 30/60-Day Terminate`
- After: `no-fault → the notice and period required for the specific grounds; some use 30/60 days, while Ellis Act withdrawals follow a separate, longer process`

### 6614-R07-P03
Correct: dev-domain share URLs, a literal "u0026", and 2026 titles. Root cause of "u0026": Gutenberg serializes "&" in block attributes as "\u0026", and the backslash was stripped on an earlier save. Rather than reintroduce escaped ampersands that could be stripped again, every share link now uses a single query parameter with the URL-encoded production address and a 2027 title. X, WhatsApp, Bluesky and email carry title plus URL in one text/body parameter; Facebook, LinkedIn and Reddit take the URL only.
- Before: `https://twitter.com/intent/tweet?url=https://dev.alleastbayproperties.com/california-eviction-notice-types-service-rules-2026u0026text=…%282026%29`
- After: `https://twitter.com/intent/tweet?text=California%20Eviction%20Notice%20Requirements%20%282027%29…%20https%3A%2F%2Falleastbayproperties.com%2Fcalifornia-eviction-notice-requirements-2026%2F`

### 6614-R07-P01
Production gate; the placeholder stays until the recording is embedded and checked on both pages.

### 6614-R07-P02
Production gate; "Video Script" stays until the SRT is checked line by line.

## Review note: Woodman citation

Relabeled in Sources: "Accepting partial rent after a 3-day notice — Case law (commercial partial-payment and nonwaiver example). *Woodman Partners v. Sofa U Love* (2001) 94 Cal.App.4th 766. In a residential tenancy, the effect of accepting rent depends on the facts." The body already says waiver depends on the facts. `knowledge/laws/eviction-notice-timing.md` describes Woodman as a residential nonwaiver case; flagged for correction in a knowledge update (not edited here).

## Companion 6761

No round-07 findings target 6761; scan confirms none of the F01/F02 phrasing appears there. Round 05/06 changes stand.

**Recommendation:** proceed_to_gpt_final_review. Remaining gates are production only (video, SRT, embed, deployed QA, old YouTube video).