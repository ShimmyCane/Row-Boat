# 01. Puzzle history and solutions

## Question
Where does the wolf, goat and cabbage river crossing puzzle come from, and what does its optimal
solution look like? The site must show a correct answer, so the facts need checking.

## What I found
- The earliest known version is in the medieval manuscript *Propositiones ad Acuendos Juvenes*,
  attributed to Alcuin of York. Some sources date the earliest copies to the 9th century.
  Source: Wikipedia, "Wolf, goat and cabbage problem" (https://en.wikipedia.org/wiki/Wolf,_goat_and_cabbage_problem);
  Bosbury history resource on Alcuin's puzzles (https://bosburyhistoryresource.org.uk/Puzzles/Alcuin/alcuinspuzzles.html).
- The constraint: the boat holds the farmer plus one item. A wolf left with a goat, or a goat left
  with a cabbage, without the farmer is a loss. The key idea is to take the goat first.
  Source: search summary of the Wikipedia article and NCTM brain teaser BT136
  (https://illuminations.nctm.org/uploadedFiles/Brain_Teasers/BT136-WolfGoatCabbage-Soln.pdf).
- The site's solver (`tests/solve.js`) finds 7 crossings for Wolf, Goat & Cabbage. This matches the
  standard answer that the puzzle needs seven one-way trips. (Checked by running the solver; the
  7-crossing count is the agent's reading of the standard answer, not a quoted source.)
- Other versions exist (wolf, sheep and cabbage; 3 men and 3 dogs; missionaries and cannibals).
  The site already has several. Source: Wolfram Demonstrations "River Crossing Puzzle"
  (https://demonstrations.wolfram.com/RiverCrossingPuzzle/).

## Options for the site
1. **Show the answer as a short "trip list" after a child solves it.** What: a line such as
   "Take the goat, row back, take the wolf..." under the win message. Why it helps: a child sees
   the plan they made, which supports remembering it. Test: check the list against the solver's
   trip list for each scenario in `tests/solve.js` (the solver already builds `trips`). Size: small,
   about one function and one string format. (Judgement: keep it off the first screen so the
   child works it out first.)
2. **A "show me the next move" hint button, one step at a time.** What: a hint that names the
   next trip only when the child taps it. Why: a gentle, on-request hint, which fits the rule that
   hints come only on request. Test: for each scenario, play from the start with hints and confirm
   the hint sequence reaches a win; the solver gives the moves. Size: medium, needs a hint state and
   the solver's trips to be stored per scenario.
3. **Keep the solver as a "is this possible?" check for custom setups.** What: when a child builds a
   custom puzzle, the solver says if it can be solved and in how many trips. Why: a child can
   learn that some rule sets have no answer. Test: run the solver on the builder's output in a
   Node test. Size: medium. (Judgement: useful for adults, may confuse a child, so it should sit in
   the Build tab.)

## Open points
- The puzzle is old, so no copyright worry arises in using it. The "Rules" text the site shows is the
  site's own wording.
