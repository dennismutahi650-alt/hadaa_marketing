# hadaa_marketing

Marketing automation skills for **Hadaa — AI Landscape Design** (`hadaa.app`).

Each skill drives a browser session to the point of publication and then **stops**. None of them
ever clicks Post, Submit, or Reply — the composer is left open, the copy in place, and a person
makes the final call. That boundary is deliberate and every skill restates it.

## Skills

| Skill | Surface | One run produces |
|---|---|---|
| [`hadaa-post-run`](skills/hadaa-post-run) | LinkedIn company page | One page post, composer open, images downloaded and named |
| [`hadaa-group-post`](skills/hadaa-group-post) | LinkedIn groups | One original group post, written not pasted, plus its link-in-comments follow-up |
| [`hadaa-fb-group-run`](skills/hadaa-fb-group-run) | Facebook groups | One distribution wave — N text variants, one image pair, a mixed group cohort staged |
| [`hadaa-comment-run`](skills/hadaa-comment-run) | LinkedIn feed | Four drafted comments in four open tabs |

## Shared ground

**The brand context is the source of truth.** `hadaa.app/admin/brand_context` is loaded verbatim by
the app's own `MarketingContentGeneratorService`, so editing that page changes generated content
everywhere. The digests in `references/brand-digest.md` are working copies — re-read the live page
when they go stale.

**Pricing, exactly:** $12 for one render, **$9 each at three or more**, $59 Project Bundle
(one-time). Free renders come only from the referral program. The word *subscription* is forbidden
in generated copy, including in a denial.

**Never promise a plant will survive.** Zone-verified and climate-safe are both approved terms;
soil, water and maintenance stay user-dependent.

**Privacy gate.** Real customer work lives in the image library. Every skill rejects images showing
a title block, a client or company name, a street name, a lot or parcel number, a house number, a
plate, a face, or legible handwriting.

## Working on these skills

Skills sync into Claude from this repo. A change made during a run and left on a local machine is
lost at the next sync, so **every edit gets merged back here** — that rule is stamped at the top of
each `SKILL.md`.

```
skills/<skill-name>/
  SKILL.md          # the procedure; frontmatter carries name + description
  references/       # the evidence: brand digests, group maps, performance teardowns
```

Reference files hold what was measured and when. When you re-pull numbers, update the file and note
the date — several of them carry survey dates and re-survey snippets for exactly this reason.
