# River Cross — Schematic (v2.0.0)

## 1. Purpose and audience
- A child about 6 to 9, with an adult helper nearby. The child moves people and animals across a
  river in a small boat and works out the order so nothing is eaten or harmed.
- The adult can read the Rules and History. The child mainly uses the game and the start screen.
- Text for the child: short sentences, plain words. Labels show what a character is (emoji plus name).

## 2. How the site is visited
Text flow:

```
arrive (index.html)
  -> first screen: "Start here"
       |- "▶ Play the first puzzle" -> puzzle 1 (Wolf, Goat & Cabbage) in play
       |- "🧩 Pick a puzzle"        -> list of 6 puzzles + Make your own -> puzzle in play
       |- "📖 How to play"          -> four steps -> back to start, or straight to puzzle 1
  -> puzzle in play
       tap people on a bank -> tap "Row Across" -> boat crosses -> people step off
       |- conflict -> GAME OVER -> "Try Again" (same puzzle)
       |- everyone across -> win message -> next puzzle from the picker
       |- stuck -> 📖 Info (rules, history) on request
  -> return: "🏠 Start" in the top bar, or ⚙️ (settings drawer) at any time
```

How a child moves from the first puzzle to harder ones:
1. Puzzle 1 (Wolf, Goat & Cabbage) is the default and the only one the start card names.
2. Puzzles 2 to 5 add more people, more rules, or both. The picker lists them in order.
3. Puzzle 6 (Torch & Bridge) adds a time limit and a torch that must travel with every trip.
4. Puzzle 7 (Make your own) is for an adult to build a new rule set.
The picker shows the puzzle names in order. The top bar shows which puzzle is open.

## 3. Strategy for helping the child explore (judgement, see research/02)
- **Ladder:** look, try, check, explore, remember.
  - *Look:* read the banks and the rule line before moving anyone.
  - *Try:* put people in the boat and row. Nothing is final until the boat lands; Undo is always there.
  - *Check:* a conflict shows the lunge or slash, so the child sees the reason.
  - *Explore:* try a different order, or a different puzzle.
  - *Remember:* the History panel keeps every trip, so the child can compare.
- **Hints only on request:** nothing is hinted on screen by default. The 📖 Info button opens the rules
  and history. A later hint step (TODO) would also wait for a tap.
- **What a child sees first:** the start card with three large choices. The first puzzle is one tap away.
- **Progress without pressure:** the top bar shows turns (or minutes for the timed puzzle). No stars,
  no timers on the first puzzles, and a failed try says "Try Again" and goes back to the same puzzle.

## 4. Screens and what each does
| Screen | What it does |
|---|---|
| Start here (overlay) | Three choices: first puzzle, pick a puzzle, how to play. Also reachable from 🏠 Start. |
| Picker (in the start card) | Large buttons for each puzzle. |
| How to play (in the start card) | Four short steps. |
| Stage | Left bank, river with boat, right bank. Tap a person on a bank to board. |
| Status line | One line: what just happened, what to do next, or the win/game over message. |
| Actions | Row Across (or Cross Bridge), Undo, Last Landing (replay), Reset, 📖 Info. |
| Side panel (📖 Info) | Rules, History, and the Build tab (Make your own only). |
| ⚙️ Settings drawer (kit) | About this version, Page (start screen, reset puzzle), Notes for improvement, Version log. |

Layout: landscape (iPad 1024x768) has banks left and right and a side column. Portrait (phone 390x844)
has banks top and bottom, and the side panel is a bottom sheet.

## 5. Settings (the ⚙️ drawer, from js/kit.js)
1. **About this version:** site name, version 2.0.0, date.
2. **Page:** show the start screen; reset this puzzle.
3. **Notes for improvement:** write a note; it records which puzzle was open. Stored on this device only.
4. **Version log:** the changes in each version, newest first.

## 6. Files
- `index.html`: page structure, start card, stage, status, actions, side panel; loads kit.css after
  style.css and kit.js after app.js.
- `css/style.css`: layouts, boat, characters, animations, start card. Sets the kit colours on `body`.
- `css/kit.css`, `js/kit.js`: shared settings drawer (same in every ShimmyCane site).
- `js/scenarios.js`: scenario data and the rule engine (also used by the solver test).
- `js/app.js`: game state, trips, rendering, picker, custom builder, Kit setup.
- `tests/solve.js`: confirms every scenario is solvable with the game's rules. Run `node tests/solve.js`.
- `CLAUDE.md`, `schematic.md`, `TODO.md`, `lessons.md`, `purpose.md`, `README.md`, `research/`, `convo/`.
- `Archive/V1/`: the previous site (not used).
- `.claude/lessons-learned/row-boat.md`: the older lessons file (kept as is).

## 7. Status log (newest first)
- **2026-12-21 — 2.0.0.** Restructured to the house style. Added the start card, the ⚙️ settings
  drawer (kit), notes and version log. Archived the previous site as `Archive/V1/`. Added research,
  TODO, lessons and convo. Puzzle rules and data unchanged; `node tests/solve.js` still passes.
