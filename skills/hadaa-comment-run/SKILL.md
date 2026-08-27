---
name: hadaa-comment-run
description: Run one LinkedIn commenting session for Hadaa - AI Landscape Design. Finds four high-scoring landscaping posts, opens each in its own Chrome tab, drafts a brand-compliant comment into each comment box as the Hadaa page, and leaves all four tabs open unsubmitted so the user only has to click Post. Use whenever the user says "run the comment engine", "do a comment run", "four comments", "find posts to comment on", or invokes /hadaa-comment-run.
---

# Hadaa Comment Run

> **Upstream: `github.com/Fh-Ndiritu/hadaa_marketing`**
>
> This skill is version-controlled in that repo, under `skills/hadaa-comment-run/`. If you change anything in
> it during a run — a rule, a group's status or tier, a price, a filename convention, a finding
> from fresh numbers — **the change is not done until it is merged upstream.** Commit the edited
> `SKILL.md` and every touched file under `references/` to that repo in the same session, then tell
> the user it has been pushed and on which branch. A local edit that never reaches upstream is lost
> the next time skills sync, and everyone else keeps running the stale version. If you cannot push,
> say so plainly and hand the user the changed files rather than leaving the edit stranded.

One run = **four drafted comments, four open tabs, zero posted.** The human clicks Post.
Never click Post, Submit, or Reply. That click is the user's, always.

**Work one post at a time.** Find a single post, qualify it, draft into its own tab, then go
find the next — do not harvest a big candidate pile up front. The old batch-of-25 harvest burned
most of a run's tokens on posts that were never used. Pull the next candidate only when you need
one, and stop the moment four are placed.

## Before anything

**Sync from upstream first.** This skill is version-controlled in
`github.com/Fh-Ndiritu/hadaa_marketing` under `skills/hadaa-comment-run/`, and it changes. Before
running a fresh session, pull the latest `main` in the local clone and make sure the copy you are
about to run matches it — never run a stale local version:

```
git -C <path-to-hadaa_marketing> switch main && git -C <path-to-hadaa_marketing> pull --ff-only origin main
```

Then confirm this skill's `SKILL.md` matches the repo's `skills/hadaa-comment-run/SKILL.md` (the
live skill dir is a copy, not a symlink — refresh it from the repo if they differ). If `main`
moved and you refreshed, re-read `SKILL.md` from the top so you follow the current rules, not the
ones you loaded before pulling. If you cannot reach the remote, say so and proceed on the local
copy rather than blocking the run.

Load the browser tools in ONE ToolSearch call:

```
select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__javascript_tool,mcp__claude-in-chrome__browser_batch,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp,mcp__claude-in-chrome__find
```

Then `tabs_context_mcp{createIfEmpty:true}`.

If the user attached `hadaa-comment-log.json` from a previous run, read it first. It carries
`recent_authors` (7-day cooldown), `opening_words` (14-day blacklist), `angle_counts`
(last 50) and `ngrams` (last 200 comments). Without it, run fresh and say so.

## The loop

Repeat the cycle below until **four comments are drafted and placed** (or the sources run dry).
Each pass handles exactly one post start to finish: find → qualify → score → draft → gate →
place. Only reach for a new candidate when the current one is discarded or done. Track the
running Track A / Track B split as you go (target 2–3 A, 1–2 B; never four of one track).

### Step 1 — Find the next candidate

Keep one scratch tab for browsing sources. Pull candidates from these sources, in this order,
and take them **one at a time** — read the next post, don't scrape the whole page:

| Source | URL |
|---|---|
| Followed-company feed (Track A) | `linkedin.com/company/111713423/admin/feed/following/` |
| Recent content search | `linkedin.com/search/results/content/?keywords=<kw>&sortBy="date_posted"&datePosted="past-week"` |
| Seed watchlist | each author's `/recent-activity/all/` |

Track A keywords: `landscape design`, `landscape architecture`, `hardscape`, `planting plan`,
`irrigation design`, `landscape contractor`, `site plan`.
Track B keywords: `backyard makeover`, `curb appeal`, `front yard`, `garden design`,
`xeriscape`, `yard renovation`.

Extract for the one post you're looking at with `javascript_tool`: activity URN, author name,
author headline, follower count, caption, whether it carries an image or video, age, reaction
count, comment count. **Strip `=`, `&`, `?` from any string you return** — the extension blocks
tool output that looks like query-string data, and LinkedIn URNs and captions trip it constantly.

The search window is now **past-week**, and a post up to **three days old is still fair game**.
Prefer fresher when you have a choice, but don't burn time hunting for a sub-8-hour post — an
older post with a critiquable image and an author who answers back is worth more than a fresh one
with nothing to grip.

### Step 2 — Qualify (hard kill, no exceptions)

Drop the post and return to Step 1 if ANY is true:

- **Older than 3 days (72h)**, or 60+ comments already
- Author appears in `recent_authors` (commented within 7 days)
- **No image or video** — Beat 1 has nothing to grip
- Interior design, home staging interiors, or architecture with no exterior in frame
  (Hadaa is exterior only — a wrong-category comment is worse than none)
- By or about Midjourney, Neighborbrite, ArchiVinci or mnml.ai
- An honest reply would have to promise a plant will survive, or imply a regulated/commercial
  build needs no licensed landscape architect
- Job ad, hiring, condolence, illness, politics, religion
- Non-English, or caption under 120 characters
- Engagement-pod signature: 3+ of the same names across the last 20 threads

### Step 3 — Score (needs ≥7 of 11)

| Signal | Weight | Test |
|---|---|---|
| ICP fit | ×3 | A: headline has landscape designer/architect/contractor/hardscape/irrigation/nursery/grounds/arborist. B: post is about the author's own exterior property |
| Geography | ×2 | US, CA, UK, IE, AU, NZ, UAE |
| Critiquable artifact | ×2 | Render, plan, before/after, or site photo |
| Momentum | ×2 | Under 3 days old, 5–60 reactions, under 30 comments |
| Author answers back | ×1 | Replied to ≥2 commenters on their last 3 posts |
| Audience size | ×1 | 1k–50k followers |

Score the post as soon as it passes Step 2. **Under 7 → discard and go back to Step 1.** Also
skip it if taking it would break the track balance (e.g. you already have three Track A placed —
hold out for a Track B). Only when it clears the bar and fits the balance do you spend a tab on it.

### Step 4 — Draft

Open the post in its **own** tab (`tabs_create_mcp`, then navigate to
`linkedin.com/feed/update/urn:li:activity:<id>/`). The scratch browsing tab stays where it is so
you can resume Step 1 from the same spot afterward.

**Look at the image.** Take a screenshot of the post and read it yourself. A draft written from
the caption alone hedges, and hedging is what makes a comment sound generated. If you cannot
see a specific element in the image, discard this post, close its tab, and go back to Step 1.

Assign ONE angle, chosen from what is actually visible — never round-robin:

`drainage and fall · irrigation zoning · soil and grading · mature spread vs spacing ·
zone survivability · lighting · hardscape material · circulation and access ·
maintenance load · seasonality · sightlines and screening · cost realism in the BOQ`

Suppress any angle already over 20% of the last 50 comments.

### The three beats

1. **Notice** — name one concrete element visible in the image that a layperson would scroll
   past, from the assigned angle. Physical and specific.
2. **Explain why it's hard** — the technical reason that choice matters. Use a real USDA zone
   number (5b, 8, 10a) or a botanical name where the geography supports it. All the brand's
   authority lives here.
3. **Generalise** — a principle the trade would recognise.

### Form

- 380–560 characters, 2–3 sentences, comma-spliced and running
- Sentence case, plain punctuation, no formatting
- Address the work, never the person
- One idea the author didn't already say. If it could be written from the caption alone, bin it.

### Persona (use verbatim)

> A sharp, self-taught engineer who fell in love with horticulture. Speaks plainly about how
> things work, can tell you which Hydrangea survives a Zone 5b winter and why SketchUp is
> overkill for a first-meeting concept, and has a hard bias for tools that produce real-world
> results over tools that just look impressive.

### Banned in every draft

Links · hashtags · emoji · questions · line breaks · the word "Hadaa" · any product or feature
name · any price · the word subscription · "great" · "love" · "amazing" · "spot on" · "so true" ·
"couldn't agree more" · "innovative" · "seamless" · "cutting-edge" · "passionate" · opening
with "This" · any word already on the 14-day opening blacklist · any 5-word sequence from the
last 200 comments

### Never

- Promise a plant will survive — survivability odds improve, soil and water and maintenance
  stay user-dependent
- Use BOQ or trade jargon on Track B, or condescend to a homeowner
- Mention a competitor

### Step 5 — Gate

Re-read this draft cold, as if you hadn't written it, and check all eleven:
specific · grounded in the image · 380–560 chars · no banned tokens · no off-brand vocabulary ·
no question · no praise opener · register matches track · the four hard rules hold ·
novel against recent n-grams · could NOT have been written from the caption alone.

Any failure → discard, close this tab, and go back to Step 1 for a different post. **Do not
retry the same post.** A retry loop is how you post the third-best version of something that
should have been skipped.

### Step 6 — Place the draft, do not post

In this post's tab:

1. Screenshot. Find the comment box.
2. **Check the commenting identity.** The box must say *Comment as Hadaa - AI Landscape Design*.
   If it shows Francis's personal profile, click the avatar/actor selector beside the box and
   switch to the Hadaa page. If no page option exists on that post, note it in the report and
   leave the draft for the user to decide — do not silently comment as the person.
3. Click into the box and `type` the draft. Typing into the box is not posting.
4. Screenshot to confirm the text landed and the identity is still Hadaa.
5. **Stop.** Do not press Enter, do not click Post.

Leave the tab open. Count this comment toward the four, update the running track split, then
**return to Step 1 for the next post.** Close nothing until the run ends.

Once four comments are placed (or the sources are exhausted), stop the loop and go to Stage 7.
If fewer than four cleared the bar, that's a real result — report the honest count and why,
don't lower the bar to hit four.

## Stage 7 — Report

In chat, for each of the four: author + headline, one line on why it scored, the angle used,
and the full draft text so the user can read them without switching tabs. Flag anything that
needs their judgement (wrong identity, thin day, a post you skipped and why).

Then write `hadaa-comment-log.json` — updated `recent_authors`, `opening_words`, `angle_counts`,
`ngrams`, plus this run's four posts — and send it with `SendUserFile` so the next run can load it.

Close down: pacing between runs is 4 comments per run, 2–3 runs a day maximum, weekdays,
07:00–20:00 in the target's timezone. Never two runs back to back.

## References

- `references/brand.md` — the pricing, vocabulary and prohibition rules pulled from
  `hadaa.app/admin/brand_context`. Re-read the live page if a run is more than a month old.
