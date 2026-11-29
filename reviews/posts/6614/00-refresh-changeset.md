# Post 6614 refresh — 2027 edition (Mon Nov 30, 2026)

Status: **staged, not applied.** Live post 6614 and video page 6761 are unchanged. Every edit below was test-applied to a copy of the live markup (fetched 2026-11-28) and matched exactly once. Previews: `6614-refresh-preview.html`, `6761-refresh-preview.html` (week5 folder).

## Why "2027" is justified

- AB 747 (Stats. 2025, ch. 563) SEC. 20 adds the new CCP §1166, operative Jan 1, 2027: (a)(5) requires the complaint to state the method **and the date, time, and location of effected service of the termination notice**. Snapshot: `knowledge/sources/state/bills/ab-747-2025-ch563.txt` lines 229–248.
- AB 2042 (Stats. 2026, ch. 379): summons-service provisions (§§417.10, 473.2) apply to service attempted or completed on or after Jan 1, 2027. Snapshot lines 24–27, 47–76.
- Neither bill amends CCP §1161 or §1162 (AB 747 title, line 18). So the notice and its service methods are unchanged; only the complaint and summons service change.

## AEBP claims used (anecdote log 2026-11-28, confirmed by Brian)

1. AEBP prepares and serves termination notices for units it manages; UDs and summons service go to the eviction attorneys AEBP hires (also 2026-11-12 claim 3).
2. Every notice is checked against current state law and the local ordinance before service.
3. AEBP keeps a record of when, where and how each notice was served; copies are saved to the tenant's page in AppFolio.

**Removed as unconfirmed:** "most dismissed cases we see are notice errors"; "wrong date is the most common avoidable dismissal we see"; "we see this every month"; "we review notices for East Bay landlords before they're served / 10-minute review / 20 minutes"; all four "4 to 8 weeks" figures (no source); 6761's "every service attempt is documented" and "legal history in the owner portal".

## Items for the reviewer to check

- **Interpretation (labeled in post):** a notice served in Dec 2026 whose complaint is filed in Jan 2027 needs date/time/location — new §1166 has no carve-out for earlier notices. Marked "our reading; confirm with your eviction attorney."
- **Judicial Council forms:** stated only as *proposed* revisions (POS-010 revised, POS-012 new) per Judicial Council invitation to comment SPR26-08 (courts.ca.gov/system/files/itc/spr26-08.pdf). The Oct 16 adoption date in the November plan came from a secondary summary and is not used.
- **FAQ count stays at 8** (duplicate "Can I email…" FAQ replaced by the 2027 FAQ). The template calls for 5; cutting three more is Brian's call.
- **Still unsourced, not touched in this refresh:** Oakland "copy filed with the Rent Board within 10 days of service" and the Berkeley registration-before-eviction paragraph (Part 4). Pre-existing; worth a pass against `knowledge/laws/berkeley-just-cause.md` and OMC 8.22 before the next refresh.
- **Old video 2V_LMfjNFkI** is removed from 6614 and will be replaced on 6761. It stays on YouTube; its description still has the "post-and-mail = 8 days, automatic dismissal" error. Recommend adding a pinned correction or unlisting once the new video is live.

## Post-level changes (6614)

- `post_title`: California Eviction Notice Requirements (2027): How to Serve a 3-Day, 30-Day & 60-Day Notice
- `post_excerpt`: How to serve a California 3-day, 30-day or 60-day eviction notice: the right notice type, the three service methods in order, and the details that get cases dismissed. Updated for 2027: starting January 1, the eviction complaint must state the date, time and location the notice was served.
- `_yoast_wpseo_title`: California Eviction Notice Rules (2027): 3-Day, 30-Day & 60-Day %%sep%% %%sitename%%
- `_yoast_wpseo_metadesc`: How to serve a California 3-day, 30-day or 60-day eviction notice, and what changes Jan. 1, 2027: the complaint must state the date, time and place of service.
- `_yoast_wpseo_focuskw`: california eviction notice
- `schema_about_items`: California Eviction Notice Requirements, 3-Day Notice to Pay Rent or Quit, 3-Day Notice to Cure or Quit, 30-Day and 60-Day Notice to Terminate Tenancy, CCP 1161, CCP 1162 Service of Notice, CCP 1166 Unlawful Detainer Complaint, AB 747 SPARE Act, AB 2042, Proof of Service of Summons, Oakland Just Cause for Eviction Ordinance, Berkeley Good Cause Eviction Ordinance
- `schema_keywords`: california eviction notice requirements 2027, how to serve an eviction notice california, 3 day notice to pay or quit california, 3 day notice to cure or quit, 30 day and 60 day notice california, ab 747 eviction notice, ab 747 2027 unlawful detainer, eviction complaint date time location of service, ccp 1162 service methods, post and mail eviction notice california, oakland berkeley eviction notice rules, east bay eviction notice
- `terms_add`: post_tag 888 (Landlord Briefing); post_series 911 (Nov2026) alongside 743 (May2026)

URL stays `/california-eviction-notice-requirements-2026/` (keeps rankings, per the November plan). Featured image 6754 unchanged unless a new hero is made.

## Content edits (applied in this order via `wp_alter_post`)

### 1. intro-2027
**Find:**
```
A mistake in any one of these steps can get your case thrown out in Alameda County Superior Court — not corrected, not a second chance. You start over.</p>
```
**Replace with:**
```html
A mistake in any one of these steps can get your case thrown out in Alameda County Superior Court — not corrected, not a second chance. You start over. Starting January 1, 2027, the eviction complaint must also state the date, time and location the notice was served, so record all three when you serve it (CCP §1166, as amended by AB 747).</p>
```

### 2. update-note (regex)
**Find:**
```
<p class="has-small-font-size"><strong>Part of the May 2026 Series:</strong>.*?</em></p>
```
**Replace with:**
```html
<p class="has-small-font-size"><strong>Updated November 30, 2026 for 2027:</strong> AB 747 (Stats. 2025, ch. 563) takes effect January 1, 2027, and AB 2042 (Stats. 2026, ch. 379) confirmed which of its service rules apply on and after that date. The notice types and the §1162 service methods below haven't changed. What's new is what the eviction complaint must say about how the notice was served, and how the summons must be served. See <a href="#h-what-changes-on-january-1-2027">What Changes on January 1, 2027</a>.</p>
```

### 3. keyfacts-new
**Find:**
```
<li><strong>Every service attempt must be documented</strong> — date, time, method, and who was present or what was posted. That documentation is what holds up in an Alameda County courtroom.</li>
```
**Replace with:**
```html
<li><strong>Document every service</strong> — date, time, exact location, method, and who was present or what was posted. That documentation is what holds up in an Alameda County courtroom.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>New for 2027:</strong> starting January 1, 2027, the eviction complaint must state the date, time and location the notice was served, not just the method (CCP §1166(a)(5)). The notice itself and the §1162 service methods don't change; AB 747's three-attempt and photo rules apply to serving the summons and complaint.</li>
```

### 4. video-section (regex)
**Find:**
```
<!-- wp:paragraph \{"className":"cta-inline"\} -->\s*<p class="cta-inline"><strong>Prefer video\?</strong> <a href="https://alleastbayproperties\.com/videos/california-eviction-notice-requirements-2026/">.*?Thanks for watching\.</p>\s*<!-- /wp:paragraph --></details>\s*<!-- /wp:details -->
```
**Replace with:**
```html
<!-- wp:paragraph {"className":"cta-inline"} -->
<p class="cta-inline"><strong>Prefer video?</strong> <a href="/videos/california-eviction-notice-requirements-2026/">Watch the short video version</a>, with chapter links and a full transcript.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><em>🎥 Video in production. The updated 2027 video will appear here once it's published.</em></p>
<!-- /wp:paragraph -->

<!-- wp:details -->
<details class="wp-block-details"><summary><strong>Video Script</strong></summary><!-- wp:paragraph -->
<p>If you serve an eviction notice in California, January first, 2027 changes the paperwork that comes after it. Here's what stays the same, what's new, and what to write down.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>First, what doesn't change. The notice type still depends on the reason. Unpaid rent gets a three-day notice to pay rent or quit. A lease violation that can be fixed gets a three-day notice to cure or quit. And a no-fault ending, where the law allows one, gets a thirty- or sixty-day notice. The three days don't count Saturdays, Sundays or court holidays.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The ways to serve a notice don't change either. Hand it to the tenant first. If the tenant isn't at home or at work, leave it with an adult there and mail a copy. Posting it on the door and mailing a copy is the last resort.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Now, what's new. Starting January first, the eviction complaint has to say more than how the notice was served. It has to give the date, the time and the location. If a notice you serve in December leads to a case filed in January, plan on needing those details too.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The rest of the changes land on the summons and complaint. Before leaving the papers with someone else, or posting them with the court's permission, a process server has to try personal delivery three times, on three different days at three different times. And the proof of service generally needs a photo stamped with the date, time and GPS location.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>So when you serve a notice, write down the date, the time, the exact spot, the method and who you handed it to, and keep a copy.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>At All East Bay Properties, we prepare and serve notices for the units we manage, and each one is checked against state law and the local ordinance first. We keep a record of when, where and how it was served, with a copy on the tenant's page in AppFolio. If a case goes to court, the eviction attorneys we hire handle it.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The full guide, with a checklist and the Oakland and Berkeley rules, is linked below.</p>
<!-- /wp:paragraph --></details>
<!-- /wp:details -->
```

### 5. insert-2027-and-aebp (regex)
**Find:**
```
(<!-- wp:group \{"className":"container"[^\n]*\n<div class="wp-block-group container"[^>]*><!-- wp:heading -->\s*<h2 class="wp-block-heading" id="h-who-this-guide-is-for">)
```
**Replace with:**
```html
<!-- wp:group {"className":"container","style":{"spacing":{"padding":{"top":"var:preset|spacing|10","bottom":"var:preset|spacing|10","left":"var:preset|spacing|10","right":"var:preset|spacing|10"}}},"layout":{"type":"default"}} -->
<div class="wp-block-group container" style="padding-top:var(--wp--preset--spacing--10);padding-right:var(--wp--preset--spacing--10);padding-bottom:var(--wp--preset--spacing--10);padding-left:var(--wp--preset--spacing--10)"><!-- wp:heading -->
<h2 class="wp-block-heading" id="h-what-changes-on-january-1-2027">What Changes on January 1, 2027</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p><strong>Short answer: your 3-day, 30-day and 60-day notices don't change, and neither do the three ways to serve them under CCP §1162. What changes is the paperwork that follows. Starting January 1, 2027, the eviction complaint must state the date, time and location the notice was served, and the summons and complaint must be served under stricter rules.</strong></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>AB 747 (the SPARE Act, Stats. 2025, ch. 563) made these changes, with a January 1, 2027 start date. AB 2042 (Stats. 2026, ch. 379) clarified that the summons service rules apply to service attempted or completed on or after that date. Neither bill amends §1161 or §1162, the sections that govern the notice itself.</p>
<!-- /wp:paragraph -->

<!-- wp:table {"className":"is-style-stripes"} -->
<figure class="wp-block-table is-style-stripes"><table class="has-fixed-layout"><thead><tr><th>Step</th><th>Through 2026</th><th>From January 1, 2027</th><th>Source</th></tr></thead><tbody><tr><td>Serving the termination notice (3-day, 30-day, 60-day)</td><td>Personal service, then substituted service, then post-and-mail</td><td>No change</td><td>CCP §1162</td></tr><tr><td>What the eviction complaint says about the notice</td><td>The method used to serve it</td><td>The method <strong>plus the date, time and location</strong> of service</td><td>CCP §1166(a)(5)</td></tr><tr><td>Substituted service or court-ordered posting of the summons</td><td>After "reasonable diligence"</td><td>After at least three good-faith attempts at personal delivery, on three different days at three different times</td><td>CCP §§415.20, 415.45</td></tr><tr><td>Proof of service of the summons</td><td>Server's declaration of time, place and manner</td><td>Also at least one photo of the site with a readable date, time and GPS stamp; a missing stamp (no signal) or a skipped photo (safety) must be explained</td><td>CCP §417.10</td></tr><tr><td>Tenant challenges a default for bad service</td><td>Server's return is presumed correct</td><td>Once the tenant offers evidence service wasn't lawful, the landlord must prove it was, by a preponderance of the evidence</td><td>CCP §473.2</td></tr></tbody></table></figure>
<!-- /wp:table -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading" id="h-a-notice-you-serve-in-december">A notice you serve in December</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>A notice served in December 2026 can lead to a complaint filed in January 2027. The new complaint rule takes effect January 1 with no exception for notices served earlier, so plan on needing the date, time and location either way. <em>(Our reading of the statute; confirm with your eviction attorney.)</em></p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading" id="h-what-to-record-every-time-you-serve-a-notice">What to record every time you serve a notice</h3>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>The <strong>date</strong> and <strong>time</strong> of service</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>The <strong>location</strong>: the address and unit, and where the notice was handed over or posted</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>The <strong>method</strong> (personal, substituted or post-and-mail) and the name or description of the person who received it</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>The <strong>mailing date</strong>, if the method requires mailing</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>A <strong>copy of the notice</strong> exactly as served</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p><em>Strongly recommended best practice.</em> The law requires the complaint to state these details; it doesn't prescribe how you keep them. A written record made at the time of service is the easiest way to give your attorney accurate answers.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The Judicial Council has proposed revised forms to carry out AB 747, including the proof of service of summons (POS-010) and a new proof of service form (POS-012). Your attorney will use the versions in effect when the case is filed. For the full summons rules, see our <a href="https://alleastbayproperties.com/california-rental-laws/ab-747-spare-act-service-of-process/">AB 747 law library entry</a> and <a href="https://alleastbayproperties.com/new-california-landlord-laws-2027/?utm_source=blog&amp;utm_medium=internal&amp;utm_campaign=nov2026-week5&amp;utm_content=2027-section">New California Landlord Laws for 2027</a>.</p>
<!-- /wp:paragraph --></div>
<!-- /wp:group -->

<!-- wp:group {"className":"container cta-soft","style":{"spacing":{"padding":{"top":"var:preset|spacing|10","bottom":"var:preset|spacing|10","left":"var:preset|spacing|10","right":"var:preset|spacing|10"}}},"layout":{"type":"default"}} -->
<div id="aebp-observation" class="wp-block-group container cta-soft" style="padding-top:var(--wp--preset--spacing--10);padding-right:var(--wp--preset--spacing--10);padding-bottom:var(--wp--preset--spacing--10);padding-left:var(--wp--preset--spacing--10)"><!-- wp:heading -->
<h2 class="wp-block-heading" id="h-how-we-handle-notices-at-aebp">How We Handle Notices at AEBP</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>For the units we manage, AEBP prepares and serves termination notices ourselves. Before a notice goes out, it's checked against current state law and the local ordinance for that city, because Oakland and Berkeley add requirements on top of state law.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>When we serve a notice, we keep a record of when, where and how it was served, and a copy goes on the tenant's page in AppFolio. If the tenant doesn't pay, cure or move and the matter becomes an unlawful detainer, it goes to the eviction attorneys we hire. They file the case and handle service of the summons and complaint, which is where AB 747's three-attempt and photo rules apply.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Starting January 1, the complaint they file must state the date, time and location the notice was served. That's the record we already keep for every notice we serve, so it's in the tenant file before the case reaches them.</p>
<!-- /wp:paragraph -->

<!-- wp:table {"className":"is-style-stripes"} -->
<figure class="wp-block-table is-style-stripes"><table class="has-fixed-layout"><thead><tr><th>Task</th><th>If You Self-Manage</th><th>With AEBP</th></tr></thead><tbody><tr><td>Preparing the notice</td><td>You choose the notice type and check it against state and local rules</td><td>AEBP prepares it and checks it against current state law and the local ordinance</td></tr><tr><td>Serving the notice</td><td>You serve it under §1162 and keep your own record</td><td>AEBP serves it and records when, where and how; a copy goes on the tenant's AppFolio page</td></tr><tr><td>Date, time and location for a 2027 complaint</td><td>You pull them from your own notes for your attorney</td><td>Already in the tenant file</td></tr><tr><td>Unlawful detainer and summons service</td><td>You hire the attorney and process server</td><td>Handled by the eviction attorneys we hire</td></tr></tbody></table></figure>
<!-- /wp:table --></div>
<!-- /wp:group -->

$1
```

### 6. intro-claim
**Find:**
```
<p>At All East Bay Properties, most dismissed eviction cases we see are not because the landlord lacked a valid reason — they're because the notice was served incorrectly.
```
**Replace with:**
```html
<p>An eviction case can be lost even when the landlord has a valid reason, because the notice was served incorrectly.
```

### 7. weeks-1
**Find:**
```
In a contested Alameda County situation, a single notice defect typically adds 4 to 8 weeks to the process — before you've even reached a hearing on the merits.
```
**Replace with:**
```html
In a contested Alameda County situation, a single notice defect can add weeks, because you have to re-serve and wait out the notice period again before you reach a hearing on the merits.
```

### 8. date-claim
**Find:**
```
<p>In our experience managing properties across Alameda County, this single detail — the wrong date — is the most common purely avoidable cause of UD dismissal we see among self-managing landlords. It costs nothing to get right and costs 4 to 8 weeks when you get it wrong.</p>
```
**Replace with:**
```html
<p>It costs nothing to get right.</p>
```

### 9. caption-claim
**Find:**
```
The most common avoidable dismissal we see in Alameda County: a notice prepared
```
**Replace with:**
```html
An avoidable problem: a notice prepared
```

### 10. mistake5-claim
**Find:**
```
This is the most common avoidable mistake we see in self-managed East Bay properties. 
```
**Replace with:**
```html

```

### 11. checklist-2027
**Find:**
```
<li>Service attempt will be documented: date, time, method, outcome, witness if available</li>
```
**Replace with:**
```html
<li>Service will be documented: date, time, exact location, method, who received it, outcome and witness if available (starting January 1, 2027, the eviction complaint must state the date, time and location of service)</li>
```

### 12. weeks-2
**Find:**
```
<p>A single notice defect in a contested East Bay situation typically adds 4 to 8 weeks to the process — before you've reached a hearing on the merits.</p>
```
**Replace with:**
```html
<p>A single notice defect in a contested East Bay situation can add weeks, because the notice has to be re-served and the notice period run again before you reach a hearing on the merits.</p>
```

### 13. review-claim
**Find:**
```
This is why, at All East Bay Properties, we treat notice preparation as a legal document review process — not an administrative task. Every notice is checked against the current version of state law and the applicable local ordinance before it is served. The 20 minutes that review takes is worth more than the weeks it prevents losing.
```
**Replace with:**
```html
This is why, at All East Bay Properties, every notice is checked against current state law and the applicable local ordinance before it is served.
```

### 14. cta-claim
**Find:**
```
<p><strong>Not sure which notice applies — or how to serve it correctly?</strong> We review notices for East Bay landlords before they're served. A 10-minute review can save 4 to 8 weeks. </p>
```
**Replace with:**
```html
<p><strong>Rather not handle notices yourself?</strong> For the properties we manage, AEBP prepares and serves notices, checks each one against state and local law, and keeps the service record on file.</p>
```

### 15. remove-still-to-come (regex)
**Find:**
```
<!-- wp:group \{"className":"container"[^\n]*\n<div class="wp-block-group container"[^>]*><!-- wp:heading -->\s*<h2 class="wp-block-heading" id="h-still-to-come-in-this-series">.*?<!-- /wp:list --></div>\s*<!-- /wp:group -->\s*
```
**Replace with:**
```html

```

### 16. faq-swap (regex)
**Find:**
```
<!-- wp:details \{"className":"container aebp-q"[^\n]*\n<details id="a7"[^>]*><summary><strong>Can I email a California eviction notice to the tenant\?</strong>.*?<!-- /wp:details -->
```
**Replace with:**
```html
<!-- wp:details {"className":"container aebp-q","style":{"spacing":{"padding":{"top":"var:preset|spacing|10","bottom":"var:preset|spacing|10","left":"var:preset|spacing|10","right":"var:preset|spacing|10"}}}} -->
<details class="wp-block-details container aebp-q" style="padding-top:var(--wp--preset--spacing--10);padding-right:var(--wp--preset--spacing--10);padding-bottom:var(--wp--preset--spacing--10);padding-left:var(--wp--preset--spacing--10)"><summary><strong>Do the 2027 service rules change how I serve a 3-day notice?</strong></summary><!-- wp:paragraph {"className":"aebp-a"} -->
<p class="aebp-a" id="a7">No. The three-attempt and photo rules in AB 747 apply to serving the summons and complaint, not the 3-day notice, and CCP §1162's three methods for serving a notice are unchanged. What changes is the complaint: starting January 1, 2027, it must state the date, time and location the notice was served, along with the method (CCP §1166(a)(5)). Record all four when you serve.</p>
<!-- /wp:paragraph --></details>
<!-- /wp:details -->
```

### 17. related-2027
**Find:**
```
Related Reading</h2>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
```
**Replace with:**
```html
Related Reading</h2>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><a href="/new-california-landlord-laws-2027/">New California Landlord Laws for 2027: 4 Changes East Bay Owners Need to Know</a></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><a href="/california-rental-laws/ab-747-spare-act-service-of-process/">AB 747 (SPARE Act): Stricter Proof of Service in Evictions</a></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
```

## Video page 6761 (full content replacement, same URL /videos/california-eviction-notice-requirements-2026/)

- `post_title`: How to Serve a California Eviction Notice in 2027 (Video)
- `post_excerpt`: Watch: California eviction notice types, the three ways to serve them, and the date, time and location record the eviction complaint needs starting January 1, 2027.
- `_yoast_wpseo_title`: How to Serve a California Eviction Notice in 2027 (Video) %%sep%% %%sitename%%
- `_yoast_wpseo_metadesc`: Watch: how to serve a California 3-day, 30-day or 60-day eviction notice, and the date, time and location the eviction complaint needs from Jan. 1, 2027.
- `_yoast_wpseo_focuskw`: california eviction notice video
- `schema_about_items`: California Eviction Notice Video, CCP 1162 Service of Notice, CCP 1166 Unlawful Detainer Complaint, AB 747 SPARE Act, AB 2042, Proof of Service of Summons
- `schema_keywords`: california eviction notice video, how to serve eviction notice california video, ab 747 eviction video, eviction notice 2027 california, 3 day notice california video

New content: `6761-new.html` (in this folder). Replaces the old page entirely, including its transcript, which still says post-and-mail adds five days and filing early means "automatic dismissal."

## Law library 9368 (AB 747) — two edits

1. Third bullet becomes: "Proof of service must include at least one photo of the service site with a readable date, time and GPS stamp. If there's no GPS or cellular signal, the server must explain why on the proof of service; if a photo would compromise the server's safety, the server documents the service and explains why."
2. New bullet after the fourth: "AB 2042 (Stats. 2026, ch. 379) also confirmed that the three-attempt and photo rules apply to service attempted or completed on or after January 1, 2027. The 3-day notice itself and its service methods under CCP §1162 don't change; see our <a href=\"/california-eviction-notice-requirements-2026/\">eviction notice guide</a>." Plus: "The Judicial Council has proposed revised forms to implement AB 747, including the proof of service of summons (POS-010) and a new proof of service form (POS-012)."