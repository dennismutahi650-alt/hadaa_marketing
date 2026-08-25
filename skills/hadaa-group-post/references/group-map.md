# The group map

Dennis Mutahi's ten group memberships, surveyed 25 Aug 2026. Verify a group's About panel before
posting into it for the first time in a while — admins change rules.

To re-survey: open the group, then

```js
document.querySelector('button[aria-label="Open about group"]').click();
await new Promise(r=>setTimeout(r,2000));
[...document.querySelectorAll('button')].filter(x=>/show more/i.test(x.innerText||'')).forEach(x=>x.click());
const t=(document.body.innerText||'').replace(/[=&?]/g,' ');
t.slice(t.indexOf('Details'), t.indexOf('Details')+900);
```

---

## Tier 1 — post here

### Landscape Contractors — `1877075` · 72,208 · Public · approval required
The best room. 20 reactions across two posts, and the 14-reaction winner lives here. +75 members
a week. Sponsored by SOD Inc., owner Dan Pestretto.

### Landscape Business Owners — `1426707` · 71,828 · Public · approval required
Same owner, same rulebook, same size, weaker returns (6 across two posts). +54 members a week.
Use as the alternate so Contractors isn't hit twice in a week.

**The SOD Inc. rulebook governs both, and it is the reason the CTA gate exists:**

> Any post with a call to action and/or contact information will be considered an ad and will be
> removed. The second time this happens the poster will be blocked from the group.

> Ads are not allowed. Unless they are for educational courses, ads about employment
> opportunities, Expositions, Coaching, Consulting, and Group meetings. Basically anything that
> could be thought of as educational in nature. Also, posts advertising something directly related
> to our industry, will now be accepted.

The owner also asks members to post to share stories and experiences, to get answers you can't
find on Google, and to "show off your best work and make us interested and care about what you're
doing." That last line is the licence the whole approach runs on — showing work is explicitly
invited; advertising is explicitly not.

### Future Of Landscaping Professionals Community — `12903518` · 171 · Public · approval required
Small but the most on-topic room on the list: run by Jodie Rugg (Event Director, FutureScape — UK's
largest landscaping event) and Tom Proudley. Created Oct 2023. Rules ask for content on "the
future of landscaping, sustainability, and emerging trends" and to avoid promotional posts *not
directly related to the industry* — a softer bar than SOD's, and AI-in-landscaping is squarely
what the group is for. Untested by Dennis. Worth opening.

---

## Tier 2 — post with care, read the room first

### Block / Flag Paving & Hard Landscaping Group — `3665599` · 847 · Private, listed · **no approval**
Posts go live immediately, which cuts both ways — no moderation buffer to catch a mistake. No
published rules. Hardscape-focused, so lead with paving, walkways, retaining walls and the bill of
quantities rather than planting.

### Landscaping in the Middle East — `13060433` · 93 · Public · **no approval**
Created Jul 2024, tiny. Regional: pair with desert/xeriscape styles and the 180+ country climate
coverage rather than USDA zone numbers, which mean nothing outside North America.

### Desert Landscaping and Irrigation — `4098082` · 1,651 · Private, listed · **no approval**
No published rules. Natural fit for Xeriscape and Desert Modern Style Presets, drought-tolerant
planting, and irrigation-aware plant selection.

### Florida Nursery, Growers & Landscape Association (FNGLA) — `947077` · Private, listed · approval required
Rules: "free discussion of nursery and landscape industry business topics and industry
happenings." Nearly dormant (+2 members a week). Florida-specific — zones 8b–11a, and a genuinely
different plant palette. Low priority, but a well-aimed zone post would land.

---

## Tier 3 — do not post product content

### WLA (World Landscape Architecture) — `1259967` · 41,707 · Public · approval required
**Hard no.** Its rule is unambiguous:

> any material that is advertising or self-promotional for a service, product, website, or your
> company will be removed. We reserve the right to publish advertising materials for our partners
> and sponsors.

Big and tempting; posting a Hadaa render here gets it deleted. Read it for what landscape
architects are talking about, and stay silent.

### Landscape ecology and planning — `2772594` · 22,203 · Private · approval required
Academic register, near-dead (+3 members a week), no published rules. Ecology and planning
research, not tools. Nothing to gain.

### HOTEL & RESORT INVESTOR — `2955761` · Public · **no approval** · +313 members a week
Hospitality and real-estate investors, admin Ivar Yuste. Fast-growing but off-audience — these are
capital allocators, not people who specify planting. Resort landscaping is a real adjacency, so if
it is ever used the angle must be asset value and time-to-open, never a render walkthrough. Treat
as out of scope by default.

---

## Standing facts

- **Only group members can post or comment.** Non-members can react and repost.
- **Approval-gated groups hold every post** until an admin clears it. Nothing is live on clicking
  Post, and you cannot comment on your own pending post.
- **A company page cannot post to a group.** Group posts always come from a personal profile.
