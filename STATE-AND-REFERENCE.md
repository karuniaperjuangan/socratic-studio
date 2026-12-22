# State, Rubrics & Reference Formats

Disclosed reference for [`SKILL.md`](./SKILL.md). Load when initializing or updating `.socratic-studio.md`, building a rubric or `0–1/5` reference card, promoting an Earned Glossary term or Learning Record, or running `"export cheatsheet"`.

---

## 1. `.socratic-studio.md` Structure (Internal Agent State Only)

Keep `.socratic-studio.md` compact at the workspace root. Never point learners here as a study sheet—keep all learner-facing references strictly isolated in `./reference/`.

```markdown
# Socratic Studio State — <project>

## Mission
- **Why:** <1–2 sentences: concrete real-world capability the learner wants, not "learn X">
- **Success looks like:** <2–3 observable artifacts or real-world performances>
- **Domain, Track & Delivery:** <domain, primary track A/B/C, chat vs. localhost studio>
- **Constraints & Safety:** <equipment, time/budget limits, safety boundaries>
- **Out of scope:** <adjacent topics explicitly deferred to protect focus>

## Exercise Checklist
- [x] **E1** — <exercise title> *(Track B)* · [Ref](./reference/e1-slug.html) *(if generated)*
- [ ] **E2** — <exercise title> *(in progress)*

## Current Skill Map
```text
Topic: <topic> — <project>              overall: ██████░░░░ 58%
-----------------------------------------------------------------
subskill A            [████████░░]  4/5  * independent
subskill B            [██████░░░░]  3/5  <- current focus (E2)
-----------------------------------------------------------------
```

## Curated Resources (Primary Sources)
- [<Title>](https://...) — <1 line: what it covers and when to reach for it>
- **Gaps:** <optional: topics where no high-trust primary source was found>

## Wisdom (Communities)
- [<Community / Local Group>](https://...) — <1 line: why high-signal, and what critique/feedback to use it for>
- *(If user opted out of communities, note that explicitly here and stop proposing them.)*

## Earned Glossary
- **<Term>:** <1–2 sentence definition of what it IS.> _Avoid:_ <sloppy aliases>

## Learning Records
- **LR-01 [active]:** <1–2 sentences: proven non-trivial insight, stated prior-knowledge depth, corrected misconception, or mission shift — and why it changes what comes next.>
- **LR-02 [supersedes LR-01]:** <updated understanding>
```

---

## 2. Three Verification Tracks & Rubrics

### Track A — Measurable / Auto-Testable
- Examples: math/chemistry calculations, spreadsheet formulas, QGIS attribute/spatial queries, SVG dimension/layer checks, virtual titration endpoint tolerance, interactive quizzes.
- **Verification:** Deterministic verifier script or simulator check executed invisibly by the agent or live web app. Pass requires meeting the explicit objective tolerance/criteria, followed by Step C Socratic defense.

### Track B — Subjective / Creative / GUI
- Examples: painting, drawing, photography, graphic design, Blender modeling/sculpting, Inkscape vector illustration, QGIS map cartography, creative/persuasive writing.
- **Pre-Agreed Rubric (lock BEFORE the learner starts):** Define **3–4 observable criteria**, each scored `0–2`:
  - `0` — missing or contradicts target
  - `1` — partial or inconsistent
  - `2` — clearly meets target
- **Pass bar:** Default requires total score `>= (2 * N - 1)` with **no `0`s** (e.g., `>= 5/6` for 3 criteria, `>= 7/8` for 4 criteria).
- **Evidence rule:** For every criterion, cite concrete observable details from the submitted photo/render/file/text (e.g., *"upper-left shadow plane matches midtone value instead of stepping darker"*). Never flatter or waive a `0`.

### Track C — Physical / Real-World
- Examples: wet-lab titration, dumbbell/bodyweight form, crocheting stitches, cooking techniques, musical instrument drills.
- **Safety-first rule:** Before any hazardous or injury-prone real-world step, show a concise 3–5 bullet safety checklist and default to an interactive **virtual HTML5 simulator** (`./app/`, see [`LIVE-APP-GUIDE.md`](./LIVE-APP-GUIDE.md)) first when unsupervised or lacking proper PPE/equipment.
- **Real-world evidence:** Accept photos, short videos, audio clips, or measurement logs via chat or the localhost portal; verify measurements (Track A) and/or technique rubric (Track B). Explicitly flag limitations of remote visual critique and point to real-world instructors/communities under `## Wisdom (Communities)` for physical safety/form edge cases.

---

## 3. Section Pruning Rules

- **Curated Resources:** ~5–10 high-trust primary guides, manuals, or textbooks max; annotate every link with *"use for"*; prune shallow or off-mission sources; surface gaps explicitly.
- **Wisdom (Communities):** High-reputation, well-moderated forums, critique groups, or local classes where the learner can test skills with real practitioners. Always respect opt-out.
- **Earned Glossary:** Promote a term *only after* the learner proves understanding in Step C. 1–2 sentences defining what it *is* + `_Avoid_` sloppy aliases. Reuse canonical terms in all later briefs and defenses.
- **Decision-Grade Learning Records:** Log only (1) proven non-trivial insight, (2) stated prior knowledge + depth, (3) corrected misconception, or (4) mission shift. Never log turn-by-turn activity. Mark outdated records `[superseded by LR-NN]` rather than deleting.

---

## 4. Adaptive Fading References (Zero-Leakage)

Fade reference support as each subskill climbs the 0–5 map so beginners (`0–1/5`) start without re-asking while advanced checks prove **storage strength** through cold retrieval. Keep learner-facing cards **strictly separate** from `.socratic-studio.md`.

| Subskill Level | Reference Provided | Isolated HTML Card (`./reference/`) | Goal |
|---|---|---|---|
| **`0–1/5`** *(First encounter)* | Deep-linked verified external primary URLs + clickable link to `./reference/eN-<slug>.html` | **Yes** — isolated Tufte-style HTML card with 2–4 core concepts/tools & **parallel-domain** mini-examples | Eliminate blank-page stall without leaking state; require **transfer** to the exercise |
| **`2/5`** *(Can follow along)* | Deep-linked verified primary doc/guide URLs + technique names only | **No** | Build independent reference-reading habits |
| **`3/5`** *(Can do with help)* | Bare exercise brief + rubric/target only (links wait for Rung 2) | **No** | Independent execution from memory |
| **`4–5/5`, Spaced Review, Final Challenge** | **Cold retrieval** — brief + verifier/rubric only, zero links or examples | **No** | Prove durable **storage strength** |

### Isolated HTML Reference Format (`0–1/5` Only)
- **Lazy creation & shared style:** Create `./reference/` and one shared Tufte-style `./reference/style.css` (clean readable typography, generous margins, crisp diagram/table/code blocks, `@media print` rules, zero external runtime dependencies) on the first `0–1/5` exercise. Every `./reference/eN-<slug>.html` links `./style.css`.
- **Zero leakage:** Each card covers *only* the 2–4 unfamiliar techniques/tools for that single exercise, using **parallel-domain** mini-examples (never the exact exercise subject or target solution) plus verified external primary links. Never include upcoming exercises, Learning Records, or Skill Map data.
- **Clickable links everywhere:**
  - In chat handoffs: emit clickable `file:///<abs-workspace>/reference/eN-<slug>.html` (or `http://127.0.0.1:<port>/reference/eN-<slug>.html` when the localhost studio is running).
  - In `.socratic-studio.md` and exported cheat sheets: embed clean relative links (`./reference/eN-<slug>.html` or `./eN-<slug>.html`).
- **Manual override:** `"scaffold more"` steps down one tier; `"scaffold less"` jumps to `3/5` (bare brief/rubric).

---

## 5. Cheat Sheet Export (`"export cheatsheet"` or Completion Offer)

Distill only what the learner actually **practiced and earned**—never dump raw chat logs.

### Default: Printable Tufte-Style `./reference/cheatsheet.html`
Reuse `./reference/style.css` (or create it if absent) with `@media print` styling, zero external runtime deps, and 5 concise sections:
1. **Mission & Core Principles** — 3–5 bullets summarizing the earned workflow and key invariants.
2. **Earned Techniques, Rubrics & Gotchas** — distilled patterns, quality checks, and corrected misconceptions (from Learning Records).
3. **Canonical Glossary** — from `## Earned Glossary`.
4. **Primary Sources & Local Reference Cards** — annotated links from `## Curated Resources` + links to all generated `./reference/eN-<slug>.html` cards.
5. **Wisdom (Communities)** — vetted human communities/classes for continued real-world critique (if not opted out).

### Optional: `CHEATSHEET.md`
Generate clean Markdown at the workspace root when the learner explicitly requests Markdown (e.g., `"export cheatsheet as markdown"`).
