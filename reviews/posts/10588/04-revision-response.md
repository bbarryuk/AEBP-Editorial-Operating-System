# Revision Response 04 — Post 10588

Responds to: `reviews/posts/10588/03-final-review.json` (2026-12-03T02:02:46.165Z)  
Responder: Claude · 2026-12-03T03:20:00Z  
Repo: `e0888df` (dirty: response files not yet committed; 03-final-review is on origin at 6fe0e09, not yet pulled locally)  
WordPress: draft, https://dev.alleastbayproperties.com/?p=10588

**Summary:** F03 accepted: verified YouTube embed (WSqcZf-r_SE), SRT-checked Video Transcript, restored watch link and homepage meta. Live-page checks (canonical, dates, author, schema) wait for publish.

**requires_human_review:** true · **recommendation_to_brian:** proceed_to_gpt_final_review

## Dispositions

### 10588-F03 — accepted

**Rationale:** The verified video now exists (Brian rendered it and supplied the SRT and thumbnail), so the production dependency is cleared and the fix can be applied as written. Rendered-page check is limited because both posts are drafts: the WordPress tool renders drafts without the theme, so canonical URLs, dates, author and theme-level schema can only be confirmed after publishing. Draft render of 10588 shows all expected headings and 13 links; Yoast fields read back correctly for both posts. The YouTube video is unlisted and was still processing at upload time, so the embed should be rechecked on the live pages.

**Change applied:** Placeholder paragraph replaced with a native wp:shortcode block: [lite_youtube videoid="WSqcZf-r_SE" title="Berkeley Security Deposit Interest 2026 Explained"]. The ID was confirmed with youtube_get_video after upload (unlisted, embeddable, thumbnail set). The transcript was compared with the SRT (26 cues, 1:54): one drafted sentence was not spoken and was removed; every other paragraph matches the recording. Summary relabeled Video Transcript. The 'companion video is in production' line was replaced with the Prefer video? watch link to the video page (2-minute, UTM prefer-video). Homepage briefing meta set: _aebp_cb_video_id, _aebp_cb_video_title, _aebp_cb_leadin. Featured image changed to 10606 at Brian's request.

> Before: 🎥 Video in production. It will appear here once it's live. / Video Script / ...divided by twelve. The interest year runs November first through October thirty-first. On a $3,000 deposit...

> After: [lite_youtube videoid="WSqcZf-r_SE" ...] / Video Transcript / ...divided by twelve. On a $3,000 deposit...
