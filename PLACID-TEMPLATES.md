# MASON CAROUSEL — PLACID TEMPLATE SPECS

Five templates, one per slide `type`. Built to match the Mason ad visual language: mono kickers, two-weight clay-italic headlines, single clay-emphasis phrase, clay-period signature. Flat and typographic — NOT photographic. The ad's 3D book mockup is the showpiece; the daily carousels are the daily voice. Don't attempt depth/render effects in automated slides — confident flat type reads more premium than a botched mockup.

All slides: **1080 × 1350px** (4:5 portrait — taller than square, maximizes feed real estate). Each slide type is one Placid template; the pipeline maps `slide.type` → template UID.

---

## LOCKED BRAND TOKENS

**Colors (no others):**
- Clay `#C64728` — accent, emphasis, period, kicker
- Green `#1F6B47` / light green `#4FB586` — sparingly, secondary accent only
- Black `#0A0A0A` / near-black `#1A1A1A` — dark backgrounds
- Near-white `#FAFAF7` — text on dark
- Off-white card `#FAFAFA` — light backgrounds
- White `#FFFFFF` — text/detail

**Fonts (no others):**
- `Geist` — headlines, body. Heavy/Bold for headlines, Regular for body.
- `Geist Mono` — kickers, labels, issue strip, page/slide numbers. Letter-spaced ~0.15em, uppercase.

**Signature elements on every slide:**
- `mason •` wordmark, bottom-left or top-right, white/near-white with clay period
- Slide counter `0X / 0Y` in Geist Mono, clay, small — drives the swipe-completion cue
- Consistent ~80px margins

**Background alternation (your thumbnail system):** alternate slide backgrounds between near-black `#0A0A0A` (ribbed/subtle texture ok) and off-white `#FAFAFA` across the carousel, OR keep cover+landing dark and bodies light. Lock one rhythm and hold it every issue for feed consistency.

**The clay-emphasis rule:** the Script agent wraps ONE phrase per slide in `**asterisks**`. The template renders that phrase in clay, the rest in white/black. One per slide. This is the core visual signature — like "The text. The system. **What breaks.**" in the ad.

---

## TEMPLATE 1 — `cover`

The hook. Does 90% of in-feed work. Dark background (`#0A0A0A`), subtle vertical ribbing ok.

**Layers (Placid dynamic fields):**
- `kicker` — top-left, Geist Mono, clay, uppercase, letter-spaced. e.g. "№ 047 · MASON" or "THE MOVE". (maps to `slides[].kicker`)
- `mason_mark` — top-right, "mason" white + clay period. Static.
- `headline` — center-left, Geist Heavy, ~88–110px, white. The clay-emphasis phrase renders clay italic (the two-weight move: white roman + clay italic, like "The Prompt *Vault.*"). (maps to `slides[].headline`)
- `subhead` — below headline, Geist Regular, ~34px, near-white at 80% opacity. The thesis. (maps to `slides[].subhead`)
- `swipe_cue` — bottom-right, Geist Mono, clay, "SWIPE →" small. Static.
- `counter` — bottom-left, "01 / 08" Geist Mono. (auto from index/total)

---

## TEMPLATE 2 — `receipt`

One piece of evidence. Light background (`#FAFAFA`) for contrast against dark cover.

**Layers:**
- `kicker` — top, Geist Mono, clay, uppercase. e.g. "THE EVIDENCE" or "01". (maps to `kicker`)
- `headline` — Geist Bold, ~52px, black. The receipt's claim. Clay-emphasis phrase in clay. (maps to `headline`)
- `body` — Geist Regular, ~30px, near-black. The named source / dated fact / artifact. (maps to `body`)
- `source_tag` — small Geist Mono, clay, the citation. Optional sub-field of body.
- `mason_mark` — bottom-right, black wordmark + clay period.
- `counter` — bottom-left.
- A thin clay hairline rule separating headline from body (like the ad's divider).

---

## TEMPLATE 3 — `uncomfortable`

The fight. Visually distinct — this is the emotional turn. Clay background (`#C64728`) OR near-black with heavy clay use. Make it feel different from the receipts so the swipe registers a shift.

**Layers:**
- `kicker` — top, Geist Mono, off-white, uppercase. e.g. "THE PART NOBODY SAYS". (maps to `kicker`)
- `headline` — Geist Heavy, ~64px, white/off-white. The uncomfortable truth. Emphasis phrase in black for contrast on clay. (maps to `headline`)
- `body` — Geist Regular, ~30px. (maps to `body`)
- `mason_mark` + `counter`.

---

## TEMPLATE 4 — `audit`

The checklist. Light background. The save-worthy slide — make it clean and screenshot-able.

**Layers:**
- `kicker` — "WHAT TO REQUIRE" / "THE AUDIT", Geist Mono clay. (maps to `kicker`)
- `headline` — Geist Bold, ~44px, black. Short framing line. (maps to `headline`)
- `audit_items` — repeating list, 3–5 rows. Each: clay "—" or index marker + Geist Regular ~30px black. (maps to `slides[].audit_items[]`)
- `mason_mark` + `counter`.

---

## TEMPLATE 5 — `landing`

The sentence they carry + the earned ask. Dark background (`#0A0A0A`), bookends the cover.

**Layers:**
- `headline` — center, Geist Heavy, ~60px, white. The landing line. Emphasis phrase clay italic. (maps to `headline`)
- `subscribe_line` — below, Geist Regular ~30px, near-white. Calm CTA. (maps to `slides[].subscribe_line`)
- `url_chip` — "readmason.com" in a subtle clay-outlined chip, Geist Mono. Static-ish.
- `mason_mark` — larger here, the sign-off. "— mason •"
- `counter` — "08 / 08".

---

## PIPELINE MAPPING NOTE

In Make.com Module 11, route each slide by `type` to its template UID:
```
cover        → tpl_cover_uid
receipt      → tpl_receipt_uid
uncomfortable→ tpl_uncomfortable_uid
audit        → tpl_audit_uid
landing      → tpl_landing_uid
```
Pass `index` and total slide count into every render so the `counter` field is correct. Parse the `**emphasis**` markers: strip the asterisks and apply the clay text style to that span (Placid supports rich-text spans, or split into two text layers — emphasized + remainder).

Preserve slide order in the aggregator (Module 12) — the carousel publishes in array order, and a scrambled order breaks both the argument and the completion mechanic.

---

## DESIGN PRINCIPLE TO HOLD

Every slide should look like it came from the same studio as the Prompt Vault ad: confident type, generous space, one clay accent, the period signature. When in doubt, remove an element. The brand reads premium because it's restrained — the enemy is busy, Mason is calm. The feed's job is to look like nobody automated it.
