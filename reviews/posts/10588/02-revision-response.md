# Revision Response 02 — Post 10588

Responds to: `reviews/posts/10588/01-review.json` (2026-12-03T01:47:25.777Z)  
Responder: Claude · 2026-12-03T01:58:00Z  
Repo: `f35b6b09a3c7298f9df9bc69a0974880b2908f15` (dirty: review and response files not yet committed)  
WordPress: draft, https://dev.alleastbayproperties.com/?p=10588

**Summary:** F01, F02, F04 and F05 accepted with the reviewer's literal text. F03 (video placeholder) is held as a production dependency until the video exists. Also applied at Brian's request: the In Short opening now says the 2026 rate covers interest earned November 1, 2025 through October 31, 2026, so readers don't read '2026' as the calendar year. Unverified claims C05–C08 were removed.

**requires_human_review:** true · **recommendation_to_brian:** proceed_to_gpt_final_review

## Dispositions

### 10588-F01 — accepted

**Rationale:** Correct: the anecdote is documented, but the escheat consequence is a separate legal claim and was stated as automatic. The conditional wording matches SCO guidance.

**Change applied:** Video Script paragraph 6 replaced with the reviewer's literal text (also on 10590). In the AEBP observation, the escheat sentence was replaced with the same conditional wording; 'we learned the hard way: small interest checks often never get cashed' kept as the documented experience. SCO Reporting Unclaimed Property FAQs added to Sources as state-law guidance.

> Before: A tenant gets a check for $9 or $18, it ends up in a drawer, and years later that uncashed money has to be reported and turned over to the state as unclaimed property.

> After: A tenant gets a check for $9 or $18 and it ends up in a drawer. If the money remains unclaimed for the applicable period, California’s unclaimed-property rules can require reporting and transfer to the state. A rent credit avoids an outstanding check.

### 10588-F02 — accepted

**Rationale:** Correct: the anecdote log documents the ledger-credit practice where AEBP handles deposits, not universal promises about every unit, move-out accounting, AGA checks or January statements.

**Change applied:** Section heading, middle column heading and its five cells replaced with the reviewer's literal text. 'The tenant sees it on their January statement, there's a dated record of it' replaced with 'The credit leaves a dated ledger record'.

> Before: AEBP Handles It vs. You Handle It / If AEBP manages the property / Done for every Berkeley unit we manage

> After: Deposit-Interest Checklist: Confirm Who Handles Each Step / Confirm with your manager or owner / Who calculates interest for each covered tenancy?

### 10588-F03 — requires_human

**Rationale:** Not a draft-copy defect: the placeholder is correct until the video exists. Held open as a production dependency. When HeyGen render and YouTube upload are done, the placeholder will be replaced with a native wp:shortcode [lite_youtube] block using the verified ID, the script checked against the SRT and relabeled Video Transcript only if it matches, chapter timestamps taken from SRT cue times, and the rendered preview checked. Brian decides when the video is produced.

### 10588-F04 — accepted

**Rationale:** Correct: the checklist sat before the AEBP observation, out of the cornerstone order.

**Change applied:** Checklist block moved intact from the payment section to its own section after the observation and checklist table, before Bottom Line and the FAQ. Heading changed to 'Before You Pay Berkeley Deposit Interest' and the reviewer's lead-in added. Formula and timing items unchanged.

> Before: Checklist for each Berkeley tenancy

> After: Before You Pay Berkeley Deposit Interest — Payment requirements come from the Rent Board; written notices and recordkeeping below are recommended best practices.

### 10588-F05 — accepted

**Rationale:** Correct: the link promised chapters and a transcript that don't exist yet.

**Change applied:** Prefer-video sentence replaced with the reviewer's literal text. The 'Prefer video?' watch link (skill Step 6) will be restored once the video, chapters and verified transcript exist.

> Before: Prefer video? Watch the video version, with chapter links and a full transcript.

> After: A companion video is in production; the draft script is below.

## Claim provenance updates

- 10588-C05 to C08 (universal service promises in the comparison table and the January-statement line): removed per F02.
