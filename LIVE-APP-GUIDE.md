# Live Localhost Studio & Virtual Simulator Guide

Disclosed reference for [`SKILL.md`](./SKILL.md). Load **only** when launching an interactive virtual simulator (e.g., wet-lab titration, geometry/color lab, timed drill) or a visual localhost submission portal for a non-technical learner.

---

## 1. Zero-Dependency Architecture

Keep setup instant and completely invisible to the learner:
- **Runtime:** Single Python 3 standard-library server (`./app/server.py` using `http.server.ThreadingHTTPServer`, `urllib.parse`, `json`, `pathlib`, `socket`) serving pure HTML5/CSS/JS frontend files (`./app/index.html`, `./app/sim.js`, `./app/style.css`). Zero `npm`, zero `pip` installs, zero external CDN dependencies.
- **Strict local binding:** Always bind exclusively to `127.0.0.1` (never `0.0.0.0`). Select an available port dynamically (e.g., probe `8765..8799` or bind port `0` and print the chosen port).
- **Lifecycle:** Start the server in the background using your harness's background/daemon execution mode (or a detached background process if unavailable) so the learner never runs a terminal command. Verify it responds (`200 OK`) before handing the clickable URL (`http://127.0.0.1:<port>`) to the learner. Shut down any previous studio server before starting a new one.

---

## 2. Workspace Layout (Created Lazily)

```text
<workspace>/
├── .socratic-studio.md          # Internal agent state (NEVER served by the web server!)
├── reference/
│   ├── style.css                # Shared Tufte-style CSS (served at /reference/style.css)
│   └── eN-<slug>.html           # Isolated 0–1/5 reference cards (served at /reference/...)
├── app/
│   ├── server.py                # Zero-dependency Python stdlib HTTP server
│   └── index.html               # Active exercise brief, simulator canvas, rubric & upload form
└── submissions/
    ├── eN-attempt-01.json       # Saved answers / simulator telemetry / metadata
    └── eN-attempt-01.<ext>      # Uploaded photo, video, audio, SVG, CSV, or project export
```

**Isolation guardrail:** `./app/server.py` must **only** serve `./app/` and `./reference/`—explicitly block `.socratic-studio.md` and path traversal (`..`) so internal state and upcoming exercises never leak to the browser.

---

## 3. UI & Virtual Simulator Contract

Every generated `./app/index.html` must feel clean, calm, and friendly for non-technical users:
1. **Top Exercise Card:** Exercise title, concise objective, safety check (Track C), clickable link to `/reference/eN-<slug>.html` (only when `0–1/5`), and the pre-agreed rubric (Track B/C) or measurable target (Track A).
2. **Interactive Area (by track):**
   - **Virtual Simulator (Track C / A):** Pure HTML5 `<canvas>` / SVG / controls modeling real physical or domain dynamics accurately (e.g., titration burette drop rate, Henderson-Hasselbalch / equivalence pH curve + phenolphthalein color shift, overshoot consequence—not a fake button that auto-succeeds). Record structured run telemetry (`volume_added_ml`, `final_ph`, `overshot`, `duration_s`, etc.) on submit.
   - **Measurable Input (Track A):** Clean form/table inputs with optional client-side format check and server-side deterministic verification.
   - **Media / Artifact Dropzone (Track B / C real-world):** Drag-and-drop file picker accepting images (`.png`, `.jpg`, `.webp`), video/audio (`.mp4`, `.mov`, `.wav`, `.mp3`), or exports (`.svg`, `.pdf`, `.csv`, `.geojson`) plus a short learner reflection textbox.
3. **Submission Endpoint (`POST /api/submit`):**
   - Saves uploaded files + structured JSON metadata (exercise ID, attempt number, timestamp, learner notes, simulator telemetry, and Track A auto-check result if applicable) atomically into `./submissions/eN-attempt-NN.*`.
   - Returns clear on-page confirmation: *"Saved as `submissions/eN-attempt-NN` — return to chat and type `submitted` for review."* (For Track A auto-verified tasks, also display exact pass/fail diagnostics immediately while still requiring Step C Socratic defense in chat.)
4. **Update per exercise:** When advancing from `E1` to `E2`, update `./app/index.html` (and any active simulator module) in place so the learner simply refreshes the same `http://127.0.0.1:<port>` tab.
