# Revision Response 02 — Post 10590

Responds to: `reviews/posts/10590/01-review.json` (2026-12-03T01:47:25.790Z)  
Responder: Claude · 2026-12-03T01:58:00Z  
Repo: `f35b6b09a3c7298f9df9bc69a0974880b2908f15` (dirty: review and response files not yet committed)  
WordPress: draft, https://dev.alleastbayproperties.com/?post_type=video&p=10590

**Summary:** F01 and F02 accepted with the reviewer's literal text. F03 (video placeholder) is held as a production dependency until the video exists.

**requires_human_review:** true · **recommendation_to_brian:** proceed_to_gpt_final_review

## Dispositions

### 10590-F01 — accepted

**Rationale:** Same issue as 10588-F01.

**Change applied:** Video Script paragraph 6 replaced with the reviewer's literal text (identical on 10588). SCO Reporting Unclaimed Property FAQs added to Laws & Resources.

> Before: Small checks tend to go uncashed, and years later that money has to be turned over to the state. A ledger credit can't go uncashed, and it leaves a dated record.

> After: Small checks can go uncashed. If the money remains unclaimed for the applicable period, California’s unclaimed-property rules can require reporting and transfer to the state. A rent credit avoids an outstanding check.

### 10590-F02 — accepted

**Rationale:** Correct: the page should label local requirements, company practice and state guidance on its own.

**Change applied:** Confidence-label paragraph added under Laws & Resources Mentioned with the reviewer's literal text. Intro opening replaced with the reviewer's literal text.

> Before: Berkeley landlords have one more year-end deadline: paying each tenant interest on their security deposit.

> After: For Berkeley rentals fully or partially covered by the Rent Ordinance, landlords owe annual security deposit interest.

### 10590-F03 — requires_human

**Rationale:** Not a draft-copy defect: the placeholder is correct until the video exists. Held open as a production dependency. When HeyGen render and YouTube upload are done, the placeholder will be replaced with a native wp:shortcode [lite_youtube] block using the verified ID, the script checked against the SRT and relabeled Video Transcript only if it matches, chapter timestamps taken from SRT cue times, and the rendered preview checked. Brian decides when the video is produced.
