# Mason Instagram Agent

Autonomous Instagram carousel pipeline for the Mason newsletter. Every issue email from `newsletter@readmason.com` (and an optional daily scheduler) triggers a Make.com scenario that ideates, scripts, self-critiques, renders, and posts a carousel — in Mason's voice.

Prompts live here and are fetched live by Make.com at runtime. Edit a prompt, commit, and the next run uses it. No copy-paste into Make.

---

## Repo structure

```
mason-instagram-agent/
├── prompts/
│   ├── ideation.md    # picks the ONE angle from an issue
│   ├── script.md      # writes the carousel JSON (the core prompt)
│   ├── critique.md    # scores it — the autonomous quality gate
│   └── caption.md     # optional standalone caption refinement
├── schema/
│   └── slide-schema.json   # single source of truth, injected into script + critique
├── PLACID-TEMPLATES.md     # the five slide template specs (build these in Placid)
└── README.md
```

## Raw URLs for Make.com HTTP modules

```
https://raw.githubusercontent.com/<you>/mason-instagram-agent/main/prompts/ideation.md
https://raw.githubusercontent.com/<you>/mason-instagram-agent/main/prompts/script.md
https://raw.githubusercontent.com/<you>/mason-instagram-agent/main/prompts/critique.md
https://raw.githubusercontent.com/<you>/mason-instagram-agent/main/schema/slide-schema.json
```

Use `raw.githubusercontent.com`, not the github.com page URL. For a private repo, append a fine-grained read-only token or mirror the prompts to a public branch.

---

## The Make.com pipeline (the Carousel Factory)

Build the factory once. Two trigger scenarios feed it.

### Trigger A — Email (primary)
1. **Gmail — Watch Emails**, filter `from:newsletter@readmason.com`. Fires on each issue.
2. Extract the email body text. Pass it as `issue_text` into the factory webhook.

### Trigger B — Daily scheduler (optional filler)
1. **Schedule** — once daily.
2. Pull a topic from an Airtable/Sheet queue → factory webhook.
3. Hold scheduler posts to a HIGHER critique bar than issue posts (filler must earn its place). Allow skip-with-notify if nothing's good.

### The Factory
| # | Module | Role |
|---|--------|------|
| 1 | Webhook | Receives `{source, issue_text}` |
| 2 | HTTP GET | Fetch `ideation.md` |
| 3 | Anthropic | Ideation → angle JSON. If `recommended_slides: 0`, route to skip+notify. |
| 4 | HTTP GET ×2 | Fetch `script.md` + `slide-schema.json` |
| 5 | Anthropic | Script → carousel JSON (inject schema into system prompt) |
| 6 | JSON parse | Parse carousel. If `{skip:true}`, route to skip+notify. |
| 7 | HTTP GET | Fetch `critique.md` (inject same schema) |
| 8 | Anthropic | Critique → verdict JSON |
| 9 | Router | `fail` + retries<2 → back to Module 5 with critique flags appended. `fail` + retries=2 → Telegram alert, stop. `pass` → continue. |
| 10 | Iterator | Split `slides[]` (7–10 slides) |
| 11 | Placid | Render each slide (map `type` → template UID) |
| 12 | Aggregator | Collect rendered URLs **in index order** |
| 13 | **Telegram approval** | Send preview + caption. Wait for ✅/❌. (Approval gate — see below.) |
| 14 | Instagram Business | Build carousel container → publish |
| 15 | Data store / Sheet | Log issue → post, scores, slide count |

### Critical: the schema-drift guard
Modules 4 and 7 fetch the **same** `slide-schema.json` and inject it into both the Script and Critique prompts. This is what prevents the two agents from drifting apart — the exact bug class where one module calls for an architecture the other doesn't share. One source of truth, fetched twice, never duplicated.

### The retry loop = the autonomous quality gate
Module 9's loop is the self-critique enforcement. Cap at 2 retries so a bad source never infinite-loops. On second fail, it alerts you instead of posting — graceful degradation, never silent garbage. Pass the critique `flags` back into the Script prompt on retry so the rewrite is targeted.

---

## The approval gate (Module 13)

Per your setup: ONE human gate, at the last step before posting. Telegram sends the rendered carousel + caption; you tap ✅ to publish or ❌ to kill. Everything upstream is autonomous.

**Recommended long-term posture: keep the tap.** "Autonomous production, human release" is the right permanent state for a premium brand, not just a calibration phase. The system does ~95% of the work and lands a finished carousel in your Telegram each morning; you spend ~10 seconds deciding it's worthy of the feed. Mason's entire equity is taste and being the antidote to automated AI slop — one off carousel, public and permanent, costs more than many good ones earn, especially early. Full autopilot is available once you trust it, but the tap is cheap insurance on the thing that is the product.

**Calibration:** for the first ~2 weeks, watch where the critique `verdict: pass` diverges from what you'd actually approve. If the threshold (currently total_score ≥ 19 of 24, mandate ≥ 5) is letting weak posts through or killing good ones, tune the number against your own judgment before trusting it further.

---

## Instagram carousel publishing (Graph API)

Carousels are a 3-step Graph API flow, handled by Make's Instagram for Business module:
1. Create a child media container per image (ordered URLs from Module 12).
2. Create one carousel container referencing the children.
3. Publish the carousel container.

Requirements: Instagram **Business or Creator** account linked to a Facebook Page; a Meta app with `instagram_content_publish` (needs app review); long-lived access token. Limit: 25 posts / 24h.

### Token refresh (do this from day one)
Long-lived tokens expire ~every 60 days. Add a monthly Make scenario that refreshes the token and pings you on Telegram. If you skip this, posting silently dies around day 60.

---

## Placid templates to build (once)

Full specs in `PLACID-TEMPLATES.md` — built against the Prompt Vault ad's visual language (mono kickers, two-weight clay-italic headlines, single clay-emphasis phrase per slide, clay-period signature). One template per slide `type`:
- `cover` — masthead, issue strip, big hook headline, thesis subhead (dark)
- `receipt` — kicker label + claim + source (light)
- `uncomfortable` — the fight, visually distinct (clay)
- `audit` — 3–5 item checklist (light, save-worthy)
- `landing` — synthesis line + subscribe CTA (dark, bookends cover)

Slides are 1080×1350 (4:5). Flat typographic design — no photographic depth (the ad's 3D mockup is the showpiece; carousels are the daily voice and read more premium flat than with a botched render).

### Locked brand tokens (from the brand bible — do not deviate)
- Colors: clay `#C64728`, green `#1F6B47` / `#4FB586`, black `#0A0A0A`, near-black `#1A1A1A`, dark-mode near-white `#FAFAF7`, off-white card `#FAFAFA`, white `#FFFFFF`. **No other colors.**
- Fonts: `Geist` for everything; `Geist Mono` for labels/kickers/code. **No other fonts.**
- Masthead: `Mason.` black bar, white wordmark, clay period.
- Issue number + date strip: clay monospace, top right.
- Slide-number indicator + `@` handle footer on every slide for continuity.

---

## Cost (rough, at daily cadence)

~4 Anthropic calls + occasional retries + 5–7 Placid renders per post, daily. Budget a few USD/day all-in. Worth a glance monthly.

---

## Build order

1. Placid templates (the design foundation).
2. This prompt repo (done).
3. Email-triggered factory **with** the Telegram approval gate.
4. Calibrate ~2 weeks, then drop the gate on the email path.
5. Token-refresh scenario + weekly spot-check.
6. Later: log post engagement back to the Sheet, feed top performers into `ideation.md` as few-shot examples (the learning loop).
