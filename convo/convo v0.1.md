# Q&A record: River Cross restructure (v0.1, 2026-12-21)

## Decided by the agent (2.0.0)
1. The previous live site is archived as `Archive/V1/` before any change (copy, checked with diff).
2. Settings are in one ⚙️ drawer from the shared kit (About this version, Page, Notes for improvement,
   Version log). The Build tab's icon changed from ⚙️ to 🧩 so there is one settings button.
3. The first screen is a "Start here" card with three choices: play the first puzzle, pick a puzzle,
   and how to play. Hints stay on request (the 📖 Info panel), not automatic.
4. Page colours set on `body` in `css/style.css`, because `kit.css` loads after the page CSS and its
   `:root` defaults would win otherwise.
5. Puzzle rules, scenario data and the solver are not changed. Only the page shell and text changed.
6. The research options in `research/` are judgement until tested with children.

## Questions for Jimmy (to answer)
1. Version numbers: the previous build (archived as `Archive/V1`) is what the lessons file calls V3.
   Is 2.0.0 the right number for the new house-style site, or should it be 4.0.0 to follow on?
2. Start screen: should it show on every visit, or only the first time on a device?
3. Should the custom "Make your own" setup stay visible to a child in the picker, or only for adults?
4. Which of the research options should be built first: the "look, try, check" ladder, the one-trip
   preview, or the 17-minute walkthrough? (See `research/README.md`.)
5. Do you want a timed "easy" mode for the 17-minute puzzle for younger children, or keep the target
   for everyone?
