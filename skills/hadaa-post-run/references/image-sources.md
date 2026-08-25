# Project imagery map — the fallback path

Use this only when the before/after library (`/admin/marketing_contents?images=before_after`,
~1,900 cards) has nothing usable. Verified 25 Aug 2026.

The privacy gate in SKILL.md applies to everything here, and applies harder: these are raw
project assets with no marketing pass over them.

---

## Garden Autopilot — `hadaa.app/autopilot`

Complete flights: `/projects/1185/autopilot_runs/74`, `/projects/1179/autopilot_runs/71`,
`/projects/1123/autopilot_runs/36`. Each is 6 renders · 8 viewpoints · 8 quick actions, plus a
blueprint and a planting guide.

The run page walks: Brief → Aerial map → Your review → Renders → Your pick → Angles → Your picks
→ Quick edits.

| Asset | Filename pattern | alt text | Role |
|---|---|---|---|
| Aerial map | `hadaa-aerial-map-*.png` | "Aerial map" | **BEFORE** — top-down of the real garden |
| Chosen render | `hadaa-smart-fix-*.png` | "Chosen direction" | **AFTER** |
| Viewpoints | `hadaa-design-angle-*.png` | "\<Position\> · Facing \<Direction\>" | 8 alternate AFTERs |
| Seasonal quick edits | `hadaa-smart-fix-*.png` | — | "After Rain Freshness", "Your garden through the year" |
| Blueprint | `blueprint_diagram_*.png` | — | the artifact post — **check for a title block** |

Page controls: `Run again`, `Download all`, `Presentation Mode`, `Copy link`.

---

## Sketch Autopilot — `hadaa.app/sketch_autopilot_runs`

Complete runs: `179`, `69`, `68`, `49`, `33`. Each is 2 base + 6 angles.

| Asset | Filename | alt text | Role |
|---|---|---|---|
| Your sketch | — (top of page) | — | **BEFORE** |
| Base renders | `sketch_inpaint.png` | "Render 1", "Render 2" | **AFTER** |
| Angles | `sketch_angle.png` | "Full Landscape Plan", "Detailed Planting Plan", "Hardscape…" | alternate AFTERs |

Sketch → render is the strongest single proof for the professional audience: a hand drawing
becoming a buildable plan.

**Warning specific to this source.** Sketch run 179 is a genuine customer plan. Its title block
carries a company name, a named homeowner, a project address field, a street name and a lot
number with square footage — all legible. Plan drawings from this source are the highest-risk
images in the whole account. Check every one.

---

## Project Studio layer stack — `hadaa.app/projects/{id}`

The richest source. The left panel is a layer stack, oldest at top. Project 1185 has 51 layers.

- **Layer 1 · Garden Map — the original. Always the BEFORE.**
- Everything below is an AFTER:
  - `Smart Fix` — text-driven edits
  - `Style Preset` — named, e.g. "Country Estate"
  - `Autofix` — named, e.g. "Evening Twilight"
  - `Pencil Sketch` — Intermediate / Final
  - `Design Angle` — named by viewpoint
- **A hearted layer is one the user actually liked. Always prefer a hearted layer as the AFTER.**
- `Bulk Export` in the layer panel pulls several at once.

---

## Pairing rules

- A BEFORE / AFTER pair must come from the **same project**. Never mix.
- The pair must be recognisably the same space — same boundary, same house, same orientation.
- Prefer photorealistic renders over plan drawings, for the privacy reason above.

## Whose project is it

`/admin/autopilot_runs` and `/admin/sketch_autopilot_runs` list runs across **all users**. Only
the founder's own projects can be used without asking. A customer's project needs their consent
first, every time, however good the before/after looks.

## Downloading

The session container has no network route to hadaa.app, so images cannot be fetched server-side
and attached programmatically. Use the in-page Download controls; files land in the user's
Downloads folder, and the user attaches them in the composer.
