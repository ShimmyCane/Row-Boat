# River Cross (Row Boat) — Claude Code pointer

Purpose: a visual puzzle for a child (about 6 to 9) to work out how to get everyone across a river
in a small boat without someone being eaten or harmed. Adult helper alongside.

Track: Logic puzzles (shared house style, 2.0.0). Scenarios 1 to 6 plus a custom setup.

- Design: `schematic.md` · Open work: `TODO.md` · Research: `research/README.md`
- Q&A history: `convo/` (never compact; start a new version instead, e.g. `convo v0.2.md`)
- AI notes: `lessons.md` and `.claude/lessons-learned/row-boat.md` (the older lessons file, kept as is)
- Previous site: `Archive/V1/` (the site as it was on 2026-12-21, kept for comparison)
- Shared kit: `js/kit.js` and `css/kit.css` (the same file in every ShimmyCane repo; do not edit per site)

How to run: open `index.html` in a browser (no build step, no server). Rule tests:
`node tests/solve.js` (checks every scenario is solvable with the game's own rules). Syntax:
`node --check js/app.js js/scenarios.js js/kit.js`.

Rules:
- No student data is stored or uploaded. Notes from the Settings drawer stay on the device
  (localStorage) and are sent nowhere.
- Label anything that is a teaching model rather than a fact (for example, a strategy ladder or a
  hint sequence is a judgement, not a documented method).
- Child-facing text uses short sentences and plain words.
- Pure rules live in `js/scenarios.js`; `js/app.js` only moves and draws people. Keep it that way,
  because the solver test uses the same functions.
- Build a control only when it does something (lesson from V2).
- Settings live only in the ⚙️ drawer (`Kit.addSection`). Do not add a second settings button.
