---
name: hadaa-post-run
description: Build a LinkedIn post for Hadaa - AI Landscape Design by selecting from the app's library of ~1,900 ready-made before/after posts at hadaa.app/admin/marketing_contents, checking it against the brand rules and a privacy gate, downloading the paired images, and opening the LinkedIn page composer with the text in place for the user to attach and post. Use when the user says "do a post run", "make a LinkedIn post", "find a before and after", "post something", or invokes /hadaa-post-run.
---

# Hadaa Post Run

> **Upstream: `github.com/Fh-Ndiritu/hadaa_marketing`**
>
> This skill is version-controlled in that repo, under `skills/hadaa-post-run/`. If you change anything in
> it during a run — a rule, a group's status or tier, a price, a filename convention, a finding
> from fresh numbers — **the change is not done until it is merged upstream.** Commit the edited
> `SKILL.md` and every touched file under `references/` to that repo in the same session, then tell
> the user it has been pushed and on which branch. A local edit that never reaches upstream is lost
> the next time skills sync, and everyone else keeps running the stale version. If you cannot push,
> say so plainly and hand the user the changed files rather than leaving the edit stranded.

One run = **one LinkedIn post, composer open, text in place, nothing published.**
Never click Post. The user attaches the images and clicks Post themselves.

Load browser tools in ONE ToolSearch call:

```
select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__javascript_tool,mcp__claude-in-chrome__browser_batch,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp
```

**Extraction note:** strip `=`, `&` and `?` from every string a `javascript_tool` call returns.
The extension blocks output that looks like query-string data, and Rails ActiveStorage URLs trip
it every time. Return blob filenames, never full URLs.

---

## Stage 0 — Connect the Downloads folder. Every run, first thing.

Before touching the browser, call `device_request_folder_access` for `~/Downloads`:

```
mcp__remote-devices__device_request_folder_access
  paths:  ["~/Downloads"]
  reason: "To name and rename the before/after images for this LinkedIn post run."
```

If it is already granted the call returns instantly and costs nothing. If it is declined, the run
still works — you just cannot name the files at the end, so say so in the report instead of
guessing at filenames.

Then take a **before snapshot** so the new files can be identified later by difference:

```
mcp__remote-devices__device_bash
  ls -1 "$HOME/mnt/Downloads" | sort > "$HOME/dl_before.txt"; wc -l < "$HOME/dl_before.txt"
```

Also load the posted-card log if the user has one, so Stage 2's rotation rules have history to
work from.

---

## The one thing to understand first

**This is a selection job, not a generation job.** The library already holds:

| Filter | URL | Count |
|---|---|---|
| Before / After | `/admin/marketing_contents?images=before_after` | **1,901** |
| Single image | `/admin/marketing_contents?images=single` | 846 |
| No image | `/admin/marketing_contents?images=none` | 115 |

15 per page, so before/after runs to about page 127. Add `&page=N`.

Every before/after card is already a complete post: LinkedIn copy, hashtags, and a matched
BEFORE and AFTER image of the same property. **Do not click Generate.** Generating is the
fallback in Stage 6, for the rare case when nothing in 1,901 fits.

The account's problem was never producing content — it was posting the same message fifteen
times out of a library of ~2,900 pieces. This run exists to fix the selection, so the rotation
rules below matter more than anything else here.

---

## Stage 1 — Read a page of candidates

Pick a page you have not read recently — vary it, don't always start at page 1. Newest content
is on page 1; deep pages hold older, often better-differentiated material.

Each card is `<div id="post_card_NNNN">`. The Copy & Download button inside it carries the whole
payload as data attributes, so read the DOM rather than scraping innerText.

**Return a short line per card, not the full payload.** The extension truncates long
`javascript_tool` output, and a full-text dump of 15 cards always exceeds it:

```js
const cards=[...document.querySelectorAll('[id^="post_card_"]')];
JSON.stringify(cards.map(c=>{
  const L=c.innerText.split('\n');
  return c.id.replace('post_card_','')+'|'+L[1]+'|'+(L[3]||'').slice(0,55);
}));
```

That gives `1336|EDUCATIONAL|Generic AI vs. Climate-Safe Landscaping` — enough to apply the
rotation rules. Pull the full copy for the **one** card you shortlist:

```js
const b=document.querySelector('#post_card_1336 [data-controller="post-actions"]');
(b.getAttribute('data-post-actions-text-value')||'').replace(/[=&?]/g,' ');
```

`post_card_NNNN` is the dedupe key. Keep a log of every ID posted and never repeat one.

---

## Stage 2 — Choose, using the rotation rules

Types in the library: `PRODUCT FEATURE`, `THOUGHT LEADERSHIP`, `EDUCATIONAL`, `PROMOTIONAL`,
`SOCIAL PROOF`. Newer cards also carry an audience tag — `PROFESSIONAL` or `HOMEOWNER`. Older
ones don't; infer the audience from the copy and the hashtags (`#Homeowners` is a reliable tell).

Rules, in priority order:

1. **Never the same TYPE as the last post.** No exceptions. If there is no log, read the top of
   `linkedin.com/company/111713423/admin/page-posts/published/` and infer the last type from the
   most recent post's opening line.
2. **PRODUCT FEATURE is capped at 30% of a month.** It is the most common type in the library and
   it is exactly the message the page already ran fifteen times into the ground.
3. **Favour EDUCATIONAL and THOUGHT LEADERSHIP.** These are the teardown and artifact shapes —
   the ones that earn a repost. The page has had close to zero reposts in thirty days.
4. **Roughly 60% professional / 40% homeowner across a month.** The account has historically been
   100% professional; the homeowner audience is the underserved half, so when two cards are
   otherwise equal, take the homeowner one.
5. Skip anything whose opening line closely echoes a post from the last two weeks — "close client
   deals in the first meeting" and its paraphrases are heavily over-represented.

If nothing on the page satisfies rules 1–3, load a different page. Don't settle.

---

## Stage 3 — Look at the images and run the privacy gate

Screenshot the chosen card, then `zoom` into each image. Two checks:

**Is it a real pair?** BEFORE and AFTER must be the same frame — same house, same boundary, same
orientation, ideally the same light. A pair the viewer can't line up is worse than a single image.

**The privacy gate. Do not skip this.** Real customer work exists in this account. Reject any
image containing:

- a title block, or a drawing border with name / address / date fields
- a homeowner or client name, a company name, a street name, a lot or parcel number
- a house number, a vehicle plate, a face
- legible handwriting that names anyone

Photorealistic garden renders almost never carry these. Plan drawings almost always do — that is
the reason to prefer renders. If a plan drawing is the only strong asset, hand the decision to
the user and offer to crop the title block rather than quietly posting it.

---

## Stage 4 — Brand-check the copy

The generator is good but not infallible. Reject the card, or make a one-sentence edit, if the
text contains:

- the word subscription, monthly, per month, Core, or Studio plan — **forbidden outright**
- a price that isn't $12 per render / $9 each at three or more / $59 Project Bundle
- a promise that a plant *will* survive or *will* thrive — this one slips through constantly.
  "ensure every plant can actually thrive where you live" is a violation. Rewrite to
  matched-to-zone plus the caveat: survivability improves; soil, water and maintenance stay
  user-dependent.
- a survival guarantee dressed up as a mechanism. Note that **`climate-safe` is approved brand
  vocabulary**, listed alongside `zone-verified` in the brand context — do not edit it out. What is
  forbidden is the *promise*, not the word.
- any implication that a regulated or commercial build skips licensed review
- interior-design framing — Hadaa is exterior only
- a testimonial or star rating presented as verified third-party data
- innovative, seamless, cutting-edge, passionate, committed to excellence

If it needs more than a sentence changed, pick a different card. There are 1,900 others.

---

## Stage 5 — Get the images, then compose

### 5a. The download, and its known failure

The card's **Copy & Download** button
(`data-action="click->post-actions#copyAndDownload"`) is supposed to copy the text and download
both images.

> **Known failure — check for it, do not assume it worked.** Driven through the Chrome extension,
> the click frequently produces **no file at all**. The app fetches the image bytes from
> JavaScript, and both `fetch` and `XMLHttpRequest` from injected script are blocked in that
> context. Three workarounds all fail and are not worth retrying:
>
> - `fetch(url)` → `Failed to fetch`
> - `XMLHttpRequest` → error event
> - an `<a download>` on the ActiveStorage URL → redirects to S3 with
>   `content-disposition: inline`, so the download attribute is ignored cross-origin and the tab
>   just navigates to the image
>
> `curl` is not an escape hatch either: **hadaa.app and the S3 bucket are outside the egress
> allowlist for both the cloud container and `device_bash`.** Both return `403` on CONNECT.

So: click the button once, then **verify against the disk**:

```
mcp__remote-devices__device_bash
  ls -1 "$HOME/mnt/Downloads" | sort > "$HOME/dl_after.txt"; comm -13 "$HOME/dl_before.txt" "$HOME/dl_after.txt"
```

- **New files listed** → good, go to 5b.
- **Nothing listed** → the click didn't take. Do not burn more calls on workarounds. Scroll the
  card so its Copy & Download button is visible on screen, leave the tab open, and ask the user
  to click it themselves — one click, and it works in a normal browser session. Then re-run the
  `comm` check.

### 5b. Rename immediately — this is the whole point of Stage 0

Every card downloads as `generated_image.png` (before) and `generated_after_image.png` (after),
so repeat runs pile up `generated_image (1).png`, `(2)`, `(3)`. Kill the ambiguity at the source
by renaming the pair the moment it lands:

```
mcp__remote-devices__device_bash
  cd "$HOME/mnt/Downloads" && mv "generated_image.png" "hadaa_<CARDID>_BEFORE.png" && mv "generated_after_image.png" "hadaa_<CARDID>_AFTER.png"
```

Use the actual new filenames from the `comm` output — they may already carry a `(N)` suffix.
Quote every path; the numbered names contain spaces and parentheses. If the target name already
exists, add `_b`, `_c` rather than overwriting.

After this the user attaches two unmistakable files, and the `(1)(2)(3)` problem never recurs.

### 5c. Compose

Go to `linkedin.com/company/111713423/admin/page-posts/published/` and click **Start a post**, so
it composes **as the Hadaa page**, not as Francis. Verify the composer header reads
*Hadaa - AI Landscape Design* before typing.

Use a **separate tab** for the library and the composer. Once text is typed into the composer,
never navigate that tab — the draft is lost.

Type the text into the composer. Then **stop**: do not attach files — the native picker can't be
driven — and do not click Post. Leave the tab open.

---

## Stage 6 — Fallbacks, in order

Only if Stages 1–4 turn up nothing usable across two or three pages.

**a) Generate a new card.** Click **Generate** on `/admin/marketing_contents`. One click produces
a *pair* — one LINKEDIN and one INSTAGRAM card, written simultaneously, roughly 20–30 seconds.
Take the LinkedIn body only. The generator has no audience or type control and leans hard toward
PROFESSIONAL / "close deals in the first meeting", so regenerate until the type differs from the
last two posts.

**b) Hand-pair from a real project.** See `references/image-sources.md` for the full map of
Garden Autopilot, Sketch Autopilot and Project Studio, including which layer is the before.

---

## Stage 7 — Report

Give the user:

- the post text in full, so they can read it without switching tabs
- the `post_card_NNNN` id, its type and audience, and which type it deliberately avoided repeating
- **the two exact filenames to attach**, as renamed in 5b — or, if the download failed and the
  user has not clicked yet, say plainly that no file reached the disk and what you need them to
  click
- anything the privacy gate flagged, and any brand edit you made

Then update the posted-card log and send it with `SendUserFile` so the next run can load it.

---

## Cadence

Four posts a week, not four a day. Volume was never the problem.

Target mix across a month: 30% the artifact (blueprint + bill of quantities), 25% the zone
teardown, 15% an engine how-to, 20% a homeowner journey, 10% the offer. Map each library TYPE
onto that mix rather than taking whatever page 1 happens to show.

## References

- `references/brand.md` — pricing, vocabulary and prohibitions from `hadaa.app/admin/brand_context`
- `references/image-sources.md` — the project-imagery map, for the fallback path
