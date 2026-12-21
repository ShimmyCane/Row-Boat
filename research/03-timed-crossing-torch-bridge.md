# 03. The timed Torch & Bridge puzzle

## Question
How does the timed bridge puzzle (four people, 1, 2, 5 and 10 minutes, one torch, two at a time)
work, and is the 17 minute answer correct? How can a child learn the trick?

## What I found
- The standard puzzle has four walkers at 1, 2, 5 and 10 minutes. A pair walks at the slower person's
  pace. The torch must go with each crossing, and the bridge holds two.
- The best plan (sources: Wikipedia "Bridge and torch problem"
  https://en.wikipedia.org/wiki/Bridge_and_torch_problem, and an NRICH problem page
  https://nrich.maths.org/node/91904) is:
  1 and 2 cross (2 min); 1 returns with the torch (1 min); 5 and 10 cross (10 min); 2 returns with the
  torch (2 min); 1 and 2 cross (2 min). Total 2+1+10+2+2 = 17 minutes.
- A naive plan that uses the fastest person to escort everyone back and forth takes 21 minutes
  (one source's figure). The slow pair crossing together saves time, because the 10 minutes is paid once.
- The site's solver (`tests/solve.js`) reports 17 minutes, 5 crossings, for scenario 6. This matches.
- Versions differ: the Wikipedia version uses a 15-minute limit, and "The Midnight Train" changes the
  times but keeps the same shape.

## Options for the site
1. **Show the time as a running total with a "slowest pair" hint.** What: the time pill already counts
   minutes; add a line that says which two crossed and why the time was that long. Why: the child
   learns that a pair moves at the slower person's speed. Test: check the message for each trip
   against `crossingCost`. Size: small.
2. **A "teach the trick" walkthrough, shown on request.** What: a three-step picture of the 17-minute
   plan that the child opens with a "show me" button, with the solver's trips as the source. Why: it
   gives the trick without solving the puzzle for the child first. Test: the walkthrough's trips must
   match the solver's trips and end at 17 minutes. Size: medium, mostly text and an optional panel.
3. **Keep the target optional for young children.** What: an easier mode with no time limit, and the
   time shown only as a count. Why: a 6 year old can focus on the order of trips before the time
   matters. Test: run the solver with the 17-minute limit removed and confirm it still solves. Size:
   small. (Judgement: the time limit is the teaching point for older children, so keep it as the default.)
