# 02. Planning several steps ahead in children

## Question
How do children learn to plan several steps ahead with puzzles like river crossing? What should the
site do to help a 6 to 9 year old think ahead, not just try moves at random?

## What I found
- No study was found that gives children a multi-step river crossing puzzle and measures results.
  The search did not find one. This is a gap, and the site's design here is judgement.
- Related work, from search summaries only (pages not read in full):
  - Blankenship and Kibbe (2019), memory-guided planning task with nested goals; notes that children
    as young as four may plan from memory (https://www.bu.edu/cdl/files/2019/10/2019-BlankenshipKibbe-CogDev.pdf).
  - Moffett, Moll and FitzGibbon (2017), future planning in 4 and 5 year olds: they had to make the
    means for a future end (https://dornsife.usc.edu/mid-la/wp-content/uploads/sites/317/2023/11/Moffett_Moll_FitzGibbon.pdf).
  - A Durham study with a river-crossing game with stepping stones looked at planning for
    end-state comfort. The summary says this planning is clearly there by about 8 years old
    (https://durham-repository.worktribe.com/OutputFile/1447949). This is a different kind of planning
    from the puzzle, so it is only a loose link.
  - One review argues that children can think ahead and correct their predictions by about 7 years old,
    and asks whether children plan many steps or "play as they go" (https://pmc.ncbi.nlm.nih.gov/articles/PMC5978782/).
    The summary does not give the authors, so treat it as a lead, not a finding.
- Most river crossing planning research is about adults. The adult results do not say what a child needs.

## Options for the site (judgement, to test with children)
1. **A "look, try, check" ladder.** What: the child first sees the bank and the rules (look), then
   moves people (try), then taps a check to see what would happen (check). Why: it separates
   predicting from doing, which is the step that planning needs. Test: watch two or three children
   play; count how often they predict before they move. Size: small, mostly copy and a check button
   that shows the next conflict without moving.
2. **An "undo and compare" step.** What: undo already exists, so add a line showing what the bank
   looked like before the last trip. Why: a child can compare the outcome with the plan. Test: play
   each scenario with undo and confirm the bank state matches the history panel. Size: small, the
   history data already holds the snapshots.
3. **A "one trip ahead" preview.** What: before the trip, show who would be left on each bank (with
   no animation) and whether it is safe. Why: a child sees the consequence of one step, which is the
   start of several-step thinking. Test: `evaluateBankConflict` already runs on the bank; the preview
   reuses it. Size: medium, needs a preview state and a clear "not yet" message. (Judgement: keep it
   on request, since an always-on preview removes the thinking.)

## Open points
- Jimmy's test with real children is the main source of evidence. The site should record what the child
  did, but no student data may be stored or uploaded (see CLAUDE.md).
