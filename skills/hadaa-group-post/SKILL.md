---
name: hadaa-group-post
description: Write one original LinkedIn *group* post for Hadaa - AI Landscape Design and leave it in the group composer unsubmitted. Composes fresh copy from the brand context at hadaa.app/admin/brand_context and an angle bank - never by pasting library text - picks the group from a surveyed ten-group map with per-group rules, runs the CTA gate that gets posters banned, and sets up the link-in-comments follow-up. Use when the user says "group post", "post to a group", "do a group run", "post in Landscape Contractors", or invokes /hadaa-group-post.
---

# Hadaa Group Post

> **Upstream: `github.com/Fh-Ndiritu/hadaa_marketing`**
>
> This skill is version-controlled in that repo, under `skills/hadaa-group-post/`. If you change anything in
> it during a run — a rule, a group's status or tier, a price, a filename convention, a finding
> from fresh numbers — **the change is not done until it is merged upstream.** Commit the edited
> `SKILL.md` and every touched file under `references/` to that repo in the same session, then tell
> the user it has been pushed and on which branch. A local edit that never reaches upstream is lost
> the next time skills sync, and everyone else keeps running the stale version. If you cannot push,
> say so plainly and hand the user the changed files rather than leaving the edit stranded.

One run = **one original post, one group, composer open, nothing submitted.**
You never click Post. The user attaches images and posts.

Load browser tools in ONE ToolSearch call:

```
select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__javascript_tool,mcp__claude-in-chrome__browser_batch,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp
```

**Extraction note:** strip `=`, `&` and `?` from every string a `javascript_tool` call returns —
the extension blocks output that looks like query-string data. Keep returns under ~900 characters
or they truncate silently; slice long page text and pull it in chunks.

---

## The rule that defines this skill

**Nothing is copy-pasted. Not the post, not a paragraph, not a sentence.**

The library at `/admin/marketing_contents` is an **image source only**. Its text is generated for
the Hadaa company page, ends in a call to action every single time, and a CTA is exactly what gets
a post deleted and an account banned from these groups. Pasting it in is not a shortcut, it is the
failure mode.

Copy is *written* — from the brand context, for one specific room, about one specific image pair.
`references/brand-digest.md` holds the material: the products and their real names, the pricing
rules, the Biological Engine, the competitor table, the voice, the ten on-brand topics. Read it
before writing. Re-read `hadaa.app/admin/brand_context` itself if the digest is over a month old —
that page is the source of truth and edits to it change the whole marketing engine.

---

## What is structurally different from `hadaa-post-run`

1. **You post as a person.** LinkedIn does not let a company page post into a group. The author is
   whichever personal profile is logged in — currently Dennis Mutahi, a page Super Admin.
2. **You must already be a member.** Non-members cannot post or comment.
3. **Most target groups hold posts for admin approval.** Nothing is live when the user clicks Post.
4. **The body carries no CTA. The link goes in a comment afterwards.** See Stage 5.

---

## Stage 0 — Ground the run

**Confirm the account.** Open `linkedin.com/groups/` and read *Your groups* plus the profile name
in the left rail. The name on that rail is the name that will appear on the post.

**Request Downloads access** — every run, first thing, before the browser work matters:

```
mcp__remote-devices__device_request_folder_access
  paths:  ["~/Downloads"]
  reason: "To name the before/after images for this LinkedIn group post."
```

```
mcp__remote-devices__device_bash
  ls -1 "$HOME/mnt/Downloads" | sort > "$HOME/dl_before.txt"
```

If access is declined the run still works; you just can't name the files in the report.

**Load the run log** if the user has one — it carries the last group, the last angle, and the used
`post_card_NNNN` ids.

---

## Stage 1 — Pick the room

`references/group-map.md` has all ten memberships with rules, sizes and approval settings. The
short version:

| Tier | Groups | Note |
|---|---|---|
| **Post here** | Landscape Contractors `1877075` (72k) · Landscape Business Owners `1426707` (72k) · Future Of Landscaping Professionals `12903518` (171) | All approval-gated. Contractors is the strongest room. |
| **With care** | Block/Flag Paving `3665599` · Desert Landscaping & Irrigation `4098082` · Landscaping in the Middle East `13060433` · FNGLA `947077` | Three post instantly with no moderation buffer. Match the angle to the niche. |
| **Never** | WLA `1259967` · Landscape ecology and planning `2772594` · HOTEL & RESORT INVESTOR `2955761` | WLA deletes all self-promotion outright. |

**Rotate.** Never the same group twice in a week, and **never the same text in two groups** — the
one time that was tried it halved the result.

**Read the last ten posts in the group before writing.** You are checking the register the room is
actually in this week, and whether a member has just posted something close to your angle. If they
have, take a different one.

---

## Stage 2 — Pick the angle, then the images

**Angle first.** The brand's ten on-brand topics are much wider than before/after — the account's
whole problem has been running one message into the ground. Pick something the log doesn't show in
the last three runs:

- **The teardown** — one zone, one plant list, why the obvious choice dies. Real zone numbers.
- **The artifact** — what a bill of quantities actually contains: botanical names, exact
  quantities, mulch volumes, paver area, material costs. Pros have never seen a tool emit this.
- **The engine how-to** — Object Editor removing a shed and filling the space behind it cleanly;
  Smart Fix rebuilding one element from a plain-language note; Change Viewpoint turning a ground
  shot into an aerial for a client presentation.
- **The mistake** — wrong plant, no plan, no zone awareness, and what it costs on a callback.
- **The comparison** — the cost and time of professional design vs 60 seconds. Factual, with the
  real numbers from the digest.
- **The transformation** — before/after. The proven winner. Don't let it become the only one.
- **The first meeting** — briefs, Change Viewpoint, walking in with a buildable concept.

**Then find images that serve that angle** at
`hadaa.app/admin/marketing_contents?images=before_after`, page varied:

```js
const cards=[...document.querySelectorAll('[id^="post_card_"]')];
JSON.stringify(cards.map(c=>{
  const L=c.innerText.split('\n');
  return c.id.replace('post_card_','')+'|'+L[1]+'|'+(L[3]||'').slice(0,55);
}));
```

Select on the **pair**, not the copy — a clear absence in the BEFORE, a specific nameable change
in the AFTER, same frame, same light. The card's TYPE label is irrelevant here; you are not using
its text. Keep the `post_card_NNNN` id for the log.

**Privacy gate, unchanged and non-negotiable.** Screenshot, zoom into both images, reject anything
showing a title block or drawing border, a client or company name, a street name, a lot or parcel
number, a house number, a plate, a face, or legible handwriting. Trade groups are full of people
who recognise these properties.

---

## Stage 3 — Write it

Four moves, from the post that earned 14 reactions and a comment from a real marketplace founder:

1. **Open on the absence, in concrete nouns.** "No seating, no shade, no fire pit, nothing pulling
   anyone outside after dinner" — not "an uninspiring backyard". For a non-before/after angle, open
   on the specific problem in the same register.
2. **Point at the evidence and name what changed** in buildable terms — hedge lines, walkway,
   planting beds, paver area. **Hadaa is named once, inside a subordinate clause**, never as the
   subject of a sentence.
3. **The turn.** One paragraph that moves off the picture and onto the reader's business. This is
   where the Biological Engine earns its place: zone, rainfall and sun exposure checked before the
   plant was ever suggested. Buildable, not photogenic. Use real zone numbers.
4. **The stake.** What it costs *them* not to have this — a design that wins the meeting versus one
   that costs a referral six months later. Aimed at the contractor's business, never at Hadaa's.

Close with `Link in the comments.` and three to four hashtags.

**Register:** 120–180 words, four short paragraphs, no emoji, no bold, no bullets. One contractor
reading on a phone between jobs.

**The voice tension to hold.** The brand voice is bold, authoritative, names competitors, makes
numerical claims, and uses assertive CTAs. A moderated trade group forbids the CTA and punishes
the sales register. Keep the authority — specific numbers, real mechanisms, botanical precision —
and drop the sell. The confidence comes from the detail, not from the pitch.

---

## Stage 4 — The two gates

### Gate 1: the CTA gate

> Landscape Contractors and Landscape Business Owners, verbatim: *"Any post with a call to action
> and/or contact information will be considered an ad and will be removed. The second time this
> happens the poster will be blocked from the group."*

Strip from the body, without exception:

- any URL, in the text or the hashtags
- "See how it works at Hadaa.app", "Try it today", "Design your future-proof garden today", "Get
  started", "Sign up", "Book a demo", "DM me", "Link below"
- any imperative aimed at the reader that leads toward a purchase
- an email address, a phone number, a handle

The only permitted close is **`Link in the comments.`** — a flat statement, no verb aimed at the
reader. That is what the working posts use and it survives moderation.

### Gate 2: the brand gate

Full detail in `references/brand-digest.md`. The five that break most often in this shape:

- **Never promise a plant will survive or thrive.** Zone-verified, climate-safe, survivability
  improves — soil, water and maintenance stay user-dependent. (`climate-safe` **is** approved
  vocabulary; do not edit it out.)
- **Pricing exact or absent.** $12 one render · **$9 each at three or more** · $59 Project Bundle
  one-time · free renders only via referral. A flat "Cost: $9" has already shipped once and is wrong.
- **Never the word subscription**, including "no subscription". Say "pay for what you use".
- **Never imply a regulated or commercial build skips licensed review.** In a room of landscape
  professionals this costs credibility fastest.
- **Exterior only.** No interior-design framing. And no testimonial or star rating presented as
  verified third-party data.

Drop on sight: innovative, seamless, cutting-edge, passionate, committed to excellence.

---

## Stage 5 — The comment is part of the deliverable

The body has no CTA because the CTA lives in a comment on the post. On the winning post Dennis
added, eight hours later:

> Try hadaa on your yard today https://hadaa.app

Draft that comment as part of the run and hand it to the user with the post. Tell them plainly:

- in an **approval-gated** group, the comment can only be added **after** the post clears
  moderation — they cannot comment on a pending post, and neither can you
- `Link in the comments.` with no comment is worse than no CTA at all

---

## Stage 6 — Images

Click **Copy & Download** on the card, then verify against disk — under browser automation this
click often produces nothing, silently:

```
mcp__remote-devices__device_bash
  ls -1 "$HOME/mnt/Downloads" | sort > "$HOME/dl_after.txt"; comm -13 "$HOME/dl_before.txt" "$HOME/dl_after.txt"
```

Empty output means the click did not take. **Do not chase it** with `fetch`, `XMLHttpRequest`, an
`<a download>` or `curl` — all four are blocked, and the reasons are recorded in `hadaa-post-run`
Stage 5a. Scroll the button into view, leave the tab open, ask the user to click it, re-run the diff.

The app names the pair `hadaa-post-before.png` / `hadaa-post-after.png`, so a second run collides.
Rename on landing:

```
mcp__remote-devices__device_bash
  cd "$HOME/mnt/Downloads" && mv "hadaa-post-before.png" "hadaa_<CARDID>_BEFORE.png" && mv "hadaa-post-after.png" "hadaa_<CARDID>_AFTER.png"
```

Quote every path — the numbered variants contain spaces and parentheses.

---

## Stage 7 — Compose

Open the group at `linkedin.com/groups/<ID>/` in **its own tab** and click the post box. Verify
before typing:

- the composer header names **the group**, not "Post to Anyone"
- the author is the personal profile, not the Hadaa page

Type the text. Then **stop** — do not attach files, the native picker cannot be driven, and do not
click Post. Leave the tab open.

**Never navigate a tab holding a composer draft.** The draft is gone if you do.

---

## Stage 8 — Report and log

- the full post text, so the user can read it without switching tabs
- **the follow-up comment**, ready to paste
- the group, the angle, and what both deliberately avoided repeating
- the `post_card_NNNN` id and the two filenames to attach
- that an approval-gated post is **not live** on clicking Post, and the comment waits for approval
- anything the privacy gate flagged

Log group, angle, card id and date, then send it with `SendUserFile` so the next run rotates.

---

## Cadence

One post per group per week. Two a week total across all groups.

These are moderated trade rooms with an explicit anti-advertising rule and a two-strike ban. The
account's position in them rests entirely on reading as a practitioner showing work rather than a
vendor running a campaign — which is exactly what the group owner asks for when he says *show off
your best work and make us interested and care about what you're doing*. Volume is the fastest way
to lose that.

## References

- `references/brand-digest.md` — the full brand context, working form
- `references/group-map.md` — ten groups, rules, tiers, re-survey snippet
- `references/dennis-teardown.md` — the four real posts, engagement, the link-comment evidence
- `references/brand.md` — the original pricing and prohibitions sheet
