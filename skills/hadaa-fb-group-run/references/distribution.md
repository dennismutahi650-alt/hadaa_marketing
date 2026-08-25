# Reaching 163 groups when the sharer takes 9

## The mechanic, as verified

Composing as the Page (Create a post → write → **Next** → *Post settings*) gives four rows:
Post audience · Scheduling options · **Share to groups** · Share to story.

**Share to groups** — "Reach more people when you share your post in relevant groups" — is the
native multi-select. Two things confirmed by inspection on 25 Aug 2026:

- It stays **greyed out for a text-only draft.** It lit up in neither an empty composer nor one
  with body text. The Page's own numbers say why this matters: **Multi photo is 71% of all views**
  and text-only Photo is 3%. The image pair is not decoration, it is what unlocks distribution.
- Each group share becomes **its own row in the Content Library**, with its own views, engagement
  and comments, tagged with the destination group. Distribution is measurable per group.

**The 9-group cap per publish is the operator's account of the limit and was not independently
verified** — the selector could not be opened without media attached. **Verify it on the first run:**
open Share to groups with images attached, select until the UI refuses, and record the real number.
Everything below is written in terms of `N` (the true cap, believed 9) so the arithmetic survives
being wrong.

## What the account already does

Timestamps in Insights show batches: six posts at 9:27am, two at 9:57am, more at 4:41pm. The same
copy appears in Content Library against *Landscape Design in South Africa*, *Landscape✓Grass✓Garden
decor*, *landscape and gardening*, *Indoor and outdoor gardening…* — one creative, many groups,
fired in waves. The waves already exist. What is missing is a rotation that stops the same words
hitting the same people, and a record of which groups have seen what.

## The wave system

**One creative = one image pair + one text variant per wave.** Never the same words twice in a day.

- 163 groups ÷ N(9) = **19 waves** for a full circuit.
- **2–3 waves per day, at least 90 minutes apart.** ~18–27 groups a day.
- A full circuit therefore takes **6–8 days**. That is the natural cadence — one creative per week,
  distributed across the estate, not 19 blasts in an afternoon.
- **No group sees the same creative twice inside 3 weeks.**

Three rules make the difference between distribution and spam:

1. **Vary the text every wave.** Facebook's duplicate-content detection keys on repeated text
   posted rapidly across groups, and members overlap across landscaping groups — the same person
   often sees three of these. Write N text variants of the same story, same images, genuinely
   different sentences. Not word-swaps.
2. **Mix each cohort.** A cohort of 9 should not be nine US contractor groups. Spread across
   regions and audiences so overlapping membership between any two groups in one wave is low.
3. **Fire the owned group first, always.** *Hadaa AI — Next-Gen AI Landscaping & Spatial Design* is
   the Page's own group. It costs nothing, has no moderation risk, and gives the creative a first
   home. It does not count against the wave.

## Cohorting the 163

Build the cohort table once, then reuse and update it. Facebook's `/groups/joins/` grid lazy-loads
and stalls around 54 of the 163 — scroll the grid repeatedly and accumulate into a variable across
several passes rather than expecting one sweep to get them all:

```js
window.__G = window.__G || new Set();
for (let i=0;i<40;i++){ window.scrollTo(0,document.documentElement.scrollHeight); await new Promise(r=>setTimeout(r,900)); }
[...document.querySelectorAll('a[href*="/groups/"]')].forEach(x=>{
  const id=(x.getAttribute('href')||'').match(/groups\/([^\/?]+)/); const t=(x.innerText||'').split('\n')[0].trim();
  if(id&&t&&t!=='View group') window.__G.add(id[1]+'::'+t);
});
window.__G.size;
```

Tag every group on three axes as you go:

- **Audience** — homeowner / DIY, trade & contractor, or design & architecture
- **Region** — US, UK/EU, Middle East, Africa, Asia-Pacific, global
- **Posting policy** — open, admin-approved, or no-promo (read the group's rules once, record it)

Then deal cohorts across the axes so each wave of N is mixed. A no-promo group stays in the map but
is flagged **never** — same discipline as the LinkedIn WLA case.

Seed observed in the grid (partial — the first ~44 of 163): ORNAMENTAL PLANTS FOR LANDSCAPING ·
Find a Local Gardener · Garden Inspiration · Front yard and backyard ideas and landscaping ·
Landscaping and Paving Addicts · landscaping design and grotto design · landscaping and gardening
services · Landscape Contractors and Suppliers - NCR · Landscaping Philippines Group · Simple
Garden Landscape Ideas · ◆LANDSCAPE DESIGN◆ · Garden Ideas · Landscaping and Designing Ideas ·
Backyard Landscape DIY Idea · landscape design · Looking for landscaping ·
Landscaping/Hardscaping Company Owners · Landscaping Artistry @ Garden Services Philippines ·
Discovery Garden Community · Find a local landscaper · USA Garden Life · Dubai Landscape Services ·
Patios & Drives Landscaping USA · Contractor / Garden Landscaping Design · gardening for beginners ·
Landscape Design and construction Services · Landscape Design in South Africa ·
Landscape✓Grass✓Garden decor · Indoor and outdoor gardening and landscaping · Landscaping and
decoration · LAND SCAPING.

Note how many are homeowner/DIY and non-US. That is the audience the 39%-ER post was written for,
and it is the argument against porting LinkedIn's trade register onto Facebook wholesale.

## Spam signals to stay under

- Identical text across many groups in a short window — the single biggest trigger.
- Any outbound link in the body of a group post. The Page's link-type content pulls 25.6% of views
  but group admins delete links on sight; keep the link out of group posts entirely.
- More than ~30 group posts in a day from one Page.
- Posting into a group you joined less than a week ago.
- The same creative recycled into the same group inside three weeks.

If posts start disappearing or the sharer throws an error, **stop for 48 hours** — do not retry the
wave. A Page restricted from group posting takes the whole distribution engine down with it, and 
that engine is producing 97.5% of the account's reach.
