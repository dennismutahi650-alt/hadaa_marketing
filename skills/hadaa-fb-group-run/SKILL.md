---
name: hadaa-fb-group-run
description: Run one Facebook group distribution wave for the Hadaa.app Page - write original copy in the shape that actually earns engagement on this account, attach a before/after image pair, and stage the native Share to groups selector with a mixed cohort, unsubmitted. Handles the 9-groups-per-publish cap by running rotating waves with a fresh text variant each time across the 163 joined groups. Use when the user says "facebook post", "fb group run", "post to facebook groups", "do a wave", or invokes /hadaa-fb-group-run.
---

# Hadaa Facebook Group Run

> **Upstream: `github.com/Fh-Ndiritu/hadaa_marketing`**
>
> This skill is version-controlled in that repo, under `skills/hadaa-fb-group-run/`. If you change anything in
> it during a run — a rule, a group's status or tier, a price, a filename convention, a finding
> from fresh numbers — **the change is not done until it is merged upstream.** Commit the edited
> `SKILL.md` and every touched file under `references/` to that repo in the same session, then tell
> the user it has been pushed and on which branch. A local edit that never reaches upstream is lost
> the next time skills sync, and everyone else keeps running the stale version. If you cannot push,
> say so plainly and hand the user the changed files rather than leaving the edit stranded.

One run = **one creative, one wave of groups, composer staged, nothing published.**
You never click Post. The user reviews the group selection and posts.

Load browser tools in ONE ToolSearch call:

```
select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__javascript_tool,mcp__claude-in-chrome__browser_batch,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp
```

**Extraction note:** strip `=`, `&` and `?` from every string a `javascript_tool` call returns, and
keep returns under ~900 characters or they truncate silently. In the Content Library, **read the
metrics table off a screenshot** — the DOM cell offsets shift and will mislabel columns.

---

## What this account actually is

A Page with **58 followers** doing **52,507 views in 28 days**, **97.5% of it from non-followers**,
across **163 joined groups**. The Page audience is not the audience. The groups are the entire
distribution engine, and protecting the Page's ability to post into them outranks any single post.

Two numbers set every decision below: **Multi photo is 71% of all views** (Reels are 0.2% — never
make one), and the highest-engagement post on the account **asks for nothing at all**.

Nothing here is copy-pasted. The library at `hadaa.app/admin/marketing_contents` is an **image
source**; its text is written for a company page, ends in a CTA, and is the wrong register for
Facebook. Copy is written fresh from `references/brand-digest.md` and the shape in
`references/performance-teardown.md`.

---

## Stage 0 — Ground the run

Confirm the Page is the active identity (avatar top-right reads Hadaa.app), then request Downloads
access and snapshot it — same as the LinkedIn skills:

```
mcp__remote-devices__device_request_folder_access
  paths:  ["~/Downloads"]
  reason: "To name the before/after images for this Facebook group wave."
```

```
mcp__remote-devices__device_bash
  ls -1 "$HOME/mnt/Downloads" | sort > "$HOME/dl_before.txt"
```

**Load the wave log.** It carries which cohort is next, which creative each group has already seen,
and the date each group was last posted to. Without it you cannot run this skill safely — if there
is no log, build one from the Content Library's group column before posting anything.

**On the first ever run, verify the cap.** Attach images, open *Share to groups*, and select until
the UI refuses. Record the real number. Everything downstream is written in terms of that `N`
(believed 9, unverified — see `references/distribution.md`).

---

## Stage 1 — Pick the wave

From the log, take the next cohort of `N` groups. A cohort must be **mixed** — not nine US
contractor groups. Spread across audience (homeowner/DIY, trade, design) and region (US, UK/EU,
Middle East, Africa, Asia-Pacific) so that overlapping membership inside one wave is low.

Rules, in priority order:

1. **No group sees the same creative twice inside three weeks.**
2. **Every wave gets its own text variant.** Never the same words twice in one day. This is the
   single biggest spam trigger and the reason the rotation exists.
3. **Fire the owned group first** — *Hadaa AI — Next-Gen AI Landscaping & Spatial Design*. Free,
   no moderation risk, and it does not count against the cohort.
4. **2–3 waves a day, 90 minutes apart, ~30 group posts a day maximum.** A full 163-group circuit
   takes 6–8 days. That is the intended pace.
5. **Skip any group flagged no-promo** in the map. It stays in the map, flagged, permanently.

If posts have started disappearing or the sharer errored on a previous run, **stop for 48 hours**
and tell the user. Do not retry the wave.

---

## Stage 2 — Pick the angle and the images

**Angle first**, from what the evidence supports and the log doesn't show recently:

- **The transformation sentence** — the 39% shape. Highest ER on the account by a factor of three.
- **The contrarian industry take** — 15.1% ER on the account's *worst* distribution. Under-tested;
  put it in more waves.
- **The zone teardown, the bill of quantities, the engine how-to** — from the brand's on-brand
  topic list in `references/brand-digest.md`. Untested on Facebook; rotate one in deliberately and
  read the ER afterwards.

Avoid what the data already killed: the third-party anecdote (4.3%), the hard pro pitch (6.6%),
and posting an image with no text (4.5%).

**Then images**, from `hadaa.app/admin/marketing_contents?images=before_after`, page varied:

```js
const cards=[...document.querySelectorAll('[id^="post_card_"]')];
JSON.stringify(cards.map(c=>{
  const L=c.innerText.split('\n');
  return c.id.replace('post_card_','')+'|'+L[1]+'|'+(L[3]||'').slice(0,55);
}));
```

Select on the pair, never the card's text. **Prefer a modest starting point** — the two best posts
on the account both begin from *patchy grass*, not from a mansion. Aspirational-but-reachable
outperforms spectacular. Keep the `post_card_NNNN` id for the log.

**Privacy gate, unchanged.** Zoom into both images and reject any title block or drawing border,
client or company name, street name, lot or parcel number, house number, plate, face, or legible
handwriting.

---

## Stage 3 — Write the variants

Write **`N` genuinely different texts** of the same story — one per group in the wave. Different
sentences, not swapped synonyms. This is the bulk of the work and the thing that keeps the estate
alive.

The shape that earns 39%:

1. **One paragraph. 80–110 words. No line breaks, no bullets, no headers.** It should read like a
   person talking.
2. **Homeowner register**, even though the buyer is a pro. Facebook groups here are overwhelmingly
   homeowners and small operators — this is not LinkedIn. "Patchy grass and a bare fence line" is a
   yard anybody recognises.
3. **Tell it as a sentence, not as labels.** "This yard went from X to this" beats `Before:` /
   `After:` — the labelled version tops out around 17% ER, the sentence hits 39%.
4. **Name what it replaces**: no CAD software, no landscape architect fee, no weeks waiting for a
   first draft.
5. **The mechanism lands last and quietly** — every plant checked against the local climate zone
   before it's suggested. Proof after the payoff, never before.
6. **No call to action. No link. Nothing asked for.** The best post on this account asks for
   nothing, and group admins delete links on sight.
7. **Consumer discovery hashtags, five or six**: #BackyardMakeover #LandscapeDesign #AILandscaping
   #BeforeAndAfter #YardGoals #GardenInspiration. Not #DesignTech, not #ProfessionalLandscapers —
   those sit at a third of the ER.

---

## Stage 4 — The brand gate

Full detail in `references/brand-digest.md`. The ones that break in this shape:

- **Never promise a plant will survive or thrive.** The 39% post shipped with "something that
  could actually be planted and survive" — that is the over-promise the brand context warns
  against. Write *matched to the local climate zone, so what's on the plan is what will actually
  grow there*, with soil, water and upkeep still down to the owner.
- **Pricing exact or absent.** $12 one render · **$9 each at three or more** · $59 Project Bundle
  one-time · free renders only via the referral program.
- **Never the word subscription**, including "no subscription".
- **60 seconds, not 30.** The Page bio currently says "under 30 seconds" and contradicts the brand
  everywhere else. Use 60, and tell the user the bio needs fixing.
- **Never imply a regulated or commercial build skips licensed review.** Exterior only — no
  interior-design framing. No testimonial or rating presented as verified third-party data.

Drop on sight: innovative, seamless, cutting-edge, passionate, committed to excellence.

---

## Stage 5 — Images to disk

Click **Copy & Download** on the card, then verify against disk — the click often silently produces
nothing under automation:

```
mcp__remote-devices__device_bash
  ls -1 "$HOME/mnt/Downloads" | sort > "$HOME/dl_after.txt"; comm -13 "$HOME/dl_before.txt" "$HOME/dl_after.txt"
```

Empty output means it did not take. **Do not chase it** — `fetch`, `XMLHttpRequest`, `<a download>`
and `curl` are all blocked (reasons recorded in `hadaa-post-run` Stage 5a). Scroll the button into
view, ask the user to click, re-run the diff.

Rename on landing so waves don't collide:

```
mcp__remote-devices__device_bash
  cd "$HOME/mnt/Downloads" && mv "hadaa-post-before.png" "hadaa_<CARDID>_BEFORE.png" && mv "hadaa-post-after.png" "hadaa_<CARDID>_AFTER.png"
```

---

## Stage 6 — Stage the composer

Professional dashboard → **Create a post** → **Post**. Then:

1. Type the wave's first text variant.
2. **Add photos/videos** — attach both images. This is not optional: *Share to groups* stays greyed
   out without media, and Multi photo is 71% of the account's views.
3. Click **Next** to reach *Post settings*.
4. Open **Share to groups** and select the cohort.
5. **Stop.** Do not click Post.

The native picker cannot be driven for file attachment, so hand the images to the user by filename
and let them attach. Leave the composer open.

Never navigate the tab holding the composer — the draft is gone if you do.

---

## Stage 7 — Report and log

- every text variant, numbered and matched to its group
- the cohort: which `N` groups, and why this mix
- the `post_card_NNNN` id and the two filenames to attach
- which wave this is out of the circuit, and when the next one is due
- anything the privacy gate flagged
- if the cap turned out not to be 9, say so and update `references/distribution.md`

Then update the wave log — cohort, creative id, variants used, date, and per-group last-posted —
and send it with `SendUserFile`.

**Read the previous wave's numbers before writing the next one.** Content Library, sorted by views
descending, gives per-group rows. Compute engagement rate yourself — Facebook doesn't show it, and
it is the only column that ranks the writing. Views rank the groups; ER ranks the copy.

---

## References

- `references/performance-teardown.md` — the ten top posts with engagement rates, the 39% winner in
  full, what loses and why
- `references/distribution.md` — the wave system, the cap, cohorting the 163, spam signals
- `references/brand-digest.md` — products, pricing, voice, the ten on-brand topics
- `references/brand.md` — the original pricing and prohibitions sheet
