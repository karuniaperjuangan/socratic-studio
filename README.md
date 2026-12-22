# socratic-studio

Hands-on Socratic practice studio skill for AI agents (Claude Code, Antigravity, Cursor, and any agent supporting `SKILL.md`)—designed for **non-technical and multi-domain learners** across non-coding tech, creative arts, measurable drills, and physical skills.

Part of a focused Socratic learning trio:
- **`socratic-tutor`** — verbal Q&A conceptual mastery
- **[`socratic-builder`](https://github.com/karuniaperjuangan/socratic-builder)** — coding inside your editor + terminal (`TODO(human)` stubs + CLI commands + failing tests)
- **`socratic-studio`** *(this repo)* — non-coding tech (Blender, QGIS, Inkscape), subjective/creative work (painting, writing, design), measurable tasks (math, spreadsheets, data), and physical skills (wet-lab titration, fitness, crocheting) with **zero terminal friction** for the learner

## How It Works

- **Three verification tracks:**
  - **Track A — Measurable / Auto-Testable:** deterministic automated checks (scripts, tolerance checks, simulator validators) run invisibly by the agent or live web app.
  - **Track B — Subjective / Creative / GUI:** pre-agreed **3–4 criterion rubric** (`0–2` per criterion) locked *before* starting, graded honestly against submitted photos, renders, or exported files with concrete visual/artifact evidence—no flattery.
  - **Track C — Physical / Real-World:** pre-exercise safety check + **virtual-first HTML5 simulator** when hazardous or unsupervised (e.g., virtual titration lab), plus real-world execution via photo, video, audio, or measurement uploads.
- **Adaptive delivery & agent-managed environment:** accepts quick text/media submissions right in chat, and automatically launches a zero-dependency Python stdlib `127.0.0.1` web portal (`./app/`) whenever an exercise benefits from an interactive virtual simulator or visual upload portal—handling all environment setup, adjustments, and out-of-scope technical fixes invisibly while saving submissions and telemetry into `./submissions/` for grading.
- **0–5 Adaptive Fading References (zero leakage):** serves `0–1/5` unfamiliar-primitive cards as isolated, printable Tufte-style `./reference/eN-<slug>.html` files (never leaking `.socratic-studio.md` state or future exercises) → `2/5` verified external links only → `3/5` bare brief/rubric → `4–5/5` & spaced review cold retrieval.
- **Strict mastery, Wisdom & optional grilling:** starts cleanly with quick defaults unless you ask to be grilled first (composes with an installed `grilling` skill or runs a built-in scoping fallback); 1-at-a-time anti-clue diagnostic, 0–5 ASCII skill map, 3-step hint ladder, mandatory Step C Socratic defense gate, interleaved spaced review, Earned Glossary, Decision-Grade Learning Records with supersession, and curated **Wisdom (Communities)** for real-world human feedback.
- **Printable cheat sheet:** `"export cheatsheet"` defaults to a printable Tufte-style `./reference/cheatsheet.html` (`CHEATSHEET.md` optional).

## Files

- [`SKILL.md`](./SKILL.md) — core guardrails, phases, practice loop, and mastery rules
- [`STATE-AND-REFERENCE.md`](./STATE-AND-REFERENCE.md) — `.socratic-studio.md` schema, 3-track rubric standards, 0–5 fading reference rules, and cheat sheet export
- [`LIVE-APP-GUIDE.md`](./LIVE-APP-GUIDE.md) — zero-dependency localhost web server and HTML5 virtual simulator contract

## Install

### Via `skills` CLI
```bash
npx skills add karuniaperjuangan/socratic-studio
```

### Manual (Antigravity, Claude Code, Codex, Cursor, OpenCode, Copilot)
```bash
# Universal .agents location (auto-discovered by Antigravity, Codex, and .agents-compatible harnesses)
git clone https://github.com/karuniaperjuangan/socratic-studio.git ~/.agents/skills/socratic-studio

# Optional symlink for Claude Code
ln -sfn ~/.agents/skills/socratic-studio ~/.claude/skills/socratic-studio

# Optional symlink for Antigravity global config (if not using ~/.agents/skills)
ln -sfn ~/.agents/skills/socratic-studio ~/.gemini/config/skills/socratic-studio
```

## Usage

Invoke explicitly (model auto-invocation is disabled via `disable-model-invocation: true` and `agents/openai.yaml`):
- `/socratic-studio <skill / craft / topic>` *(starts cleanly with quick defaults — grilling skipped)*
- Optional deep scoping first (works with or without an external `grilling` skill installed):
  - `/grill-me /socratic-studio watercolor value studies`
  - `/grill-me /socratic-studio acid-base titration fundamentals`
  - `/grill-me /socratic-studio Blender low-poly hard-surface modeling`
  - `/grill-me /socratic-studio beginner crochet stitches`

## In-Session Commands

| Command | Effect |
| --- | --- |
| `"show progress"` | Render the current 0–5 ASCII skill map and exercise status |
| `"harder"` / `"easier"` | Adjust exercise scope, rubric rigor, and probe depth |
| `"scaffold more"` / `"scaffold less"` | Step down/up on the 0–5 fading reference ladder |
| `"open studio"` / `"use chat"` | Switch between the localhost web portal and chat-only delivery |
| `"grill me"` | Pause practice and run a scoping interview (via `grilling` if installed, or built-in fallback) to pivot Mission, track, or scope |
| `"just tell me"` / `"show demo"` | Reveal or demonstrate the current step only, followed by a fresh variation check |
| `"export cheatsheet"` | Distill earned techniques, rubrics, gotchas, glossary, sources, and communities into printable `./reference/cheatsheet.html` (or `CHEATSHEET.md` if asked) |
| `"save state"` / `"resume from:"` | Emit or restore a compact resumable state block |

## License

MIT — see [LICENSE](LICENSE).
