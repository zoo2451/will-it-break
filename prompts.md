# Prompt Log

## 2026-12-04 20:10
**Prompt:**
> let's do Will It Break, start the spec following the instructions exactly

**Summary:** Set up the will-it-break folder and git repo with AGENTS.md, spec.md, prompts.md, and a placeholder index.html. Wrote a first-draft spec with the seven required sections, the equations, and one validation case worked by hand (the Pratt truss with the semi at x = 44 ft). Committed it as the first draft of the spec.
**Files changed:** AGENTS.md, spec.md, prompts.md, index.html (all created)

## 2026-12-04 20:16
**Prompt:**
> Did I miss anything in the Calculations section?

**Summary:** Reviewed the Calculations section and listed what's missing: coordinates and sign conventions, how the joint equations are built, a threshold for "nearly singular", separate messages for too few and too many members, how the vehicle moves and when it counts as carried, edge cases for axle loads, color thresholds, and what counts toward cost. No spec changes yet; waiting for the student's decisions.
**Files changed:** prompts.md

## 2026-12-04 20:17
**Prompt:**
> What could a user build that would break the solver, and what should the app do then?

**Summary:** Listed designs that break the solver or give misleading results (too few or too many members, mechanisms that pass the count check, collinear or disconnected joints, duplicate or zero-length members, crossing members, a deck joint with no member) and proposed what the app should do for each. No spec changes yet.
**Files changed:** prompts.md

## 2026-12-04 20:17
**Prompt:**
> What would a student using this game expect to see that isn't in the spec?

**Summary:** Listed features a student would expect that the spec doesn't mention yet (undo and delete, member length and cost while drawing, tension and compression shown separately, the worst ratio reached during a run, a reset or clear, a starter design, save and load, play/pause and speed controls, a reason when the vehicle stops, phone behavior). No spec changes yet.
**Files changed:** prompts.md

## 2026-12-04 20:17
**Prompt:**
> Create the repo for Pages and push.

**Summary:** Tried to create the GitHub repo, but the GitHub CLI isn't installed and reading the saved GitHub token was blocked. Committed the prompt log and added the remote https://github.com/zoo2451/will-it-break.git. The student needs to create the empty public repo on github.com, then the push and Pages setup can finish.
**Files changed:** prompts.md

## 2026-12-04 20:34
**Prompt:**
> Download Github CLI and then go ahead and create the repo please and thankyou

**Summary:** Installed GitHub CLI 2.106.1 from the official release zip (winget wasn't available) and started the GitHub sign-in. After the student signs in, the agent creates the public repo zoo2451/will-it-break, pushes main, and turns on GitHub Pages.
**Files changed:** prompts.md

## 2026-12-04 20:43
**Prompt:**
> use your suggested defaults and update the spec

**Summary:** Revised spec.md using the suggested defaults:
- conventions and named constants
- the joint-equation layout
- stability checks with a message for each case
- axle-load edge cases
- vehicle stepping (left to right, 0.5 ft) and the rule for when a vehicle counts as carried
- ratio color thresholds
- cost rules
- display rounding
- build and test controls (undo, delete, clear, sample Pratt truss, play/pause/step/speed)
- the failure report
- phone layout

Added a Features section (save/load designs and a peak force envelope), an expected cost of $29,485, and a results table to Validation. Checked the hand calculation with a separate NumPy script: reactions, member forces, and cost match. The car and dump truck are carried, and the semi and fire engine fail.
**Files changed:** spec.md, prompts.md

## 2026-12-04 20:44
**Prompt:**
> The thresholds look good to me as well as the two features. I confirm those. then 
>
> Read spec.md. Don't write any code. Write a short overview of the whole app, then suggest how to build it in 4 to 6 stages, starting with a mockup of the page layout. For each stage, tell me what will be built and what I should check when it's done."

**Summary:** Student confirmed the color thresholds and the two features. Wrote a short app overview and proposed 5 build stages (mockup, Build mode drawing, solver and details panel, Test mode run, validation and polish), each with checks, plus the two features afterward. No code written and the spec not changed yet, waiting for the student to adjust the stages.
**Files changed:** prompts.md
