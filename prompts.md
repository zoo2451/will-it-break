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

## 2026-12-04 20:50
**Prompt:**
> Combine stages 3 and 4. And lets do it build and commit

**Summary:** Merged Stages 3 and 4 into "Stage 3: Solver and Test mode" (4 stages total). Added the overview to the top of spec.md and the stages under Build stages, then committed and pushed the spec. Built Stage 1 only, a static mockup in index.html:
- Build/Test toggle
- SVG drawing in feet with the 1 ft grid, deck joints, pin and roller, and a sample truss in every color band with a legend
- a member preview showing its length and cost
- the tools, design check, cost, test controls, failure report, and scoreboard
- a closed details panel with dummy tables

All numbers are placeholders, and the only script switches between modes. Checked screenshots of desktop Build mode, desktop Test mode, and a 390 px phone width; fixed the phone overflow, a label overlap, a cut-off vehicle dropdown, and small arrowheads.
**Files changed:** spec.md, index.html, prompts.md

## 2026-12-04 20:59
**Prompt:**
> Looks great build stage 2

**Summary:** Built Stage 2 (Build mode) only. Added named constants with units at the top of the script and a joints/members design state.
- **Drawing:** clicking adds joints snapped to the 1 ft grid within x 0–60 ft and y −20 to +20 ft; clicking two joints adds a member.
- **Refusals:** duplicate members are refused, clicking the same joint twice cancels, and out-of-bounds clicks show a message.
- **Delete tool:** removes joints with their members, or single members; deck joints are protected.
- **Other tools:** undo (button and Ctrl+Z), clear with a confirm, and the Sample Pratt truss button.
- **While drawing:** a live member preview shows length (ft) and cost ($), and the hint line updates with every click.
- **Panel:** live joint and member counts with the m + 3 = 2j check, the count-based stability messages, the cost breakdown, and geometry in the details tables.

Test mode is still a placeholder for Stage 3. Tested with scripted clicks in headless Edge:
- an empty site shows 7 joints and $3,500
- the Pratt truss shows 12 joints, 21 members, "24 = 24 met", and $29,485
- the refusals, deleting, and undo all behave as specified
**Files changed:** index.html, prompts.md

## 2026-12-04 21:07
**Prompt:**
> build stage 3

## 2026-12-04 21:07
**Prompt (sent while Stage 3 was being built):**
> build the rest of the stages

**Summary:** Built Stage 3 (Solver and Test mode).
- **Solver:** the method of joints as one linear system, solved by LU factorization with partial pivoting and the relative pivot check for mechanisms; the factorization is reused at every step.
- **Stability:** all five messages from the spec. The Test button stays disabled until the truss is stable.
- **Loads:** axle loads split onto the deck joints.
- **Vehicles:** drawn with axle load arrows; play/pause, step 0.5 ft, reset, and a speed slider.
- **Display:** members colored by ratio with T/C letters, and a full force label on the highest-ratio member.
- **Failures:** a run stops at the first failure and shows a failure report.
- **Scoreboard:** resets on any design change.
- **Details tables:** loads, reactions, forces, and ratios.

While checking, found that the semi's run fails at 42.5 ft, before reaching the 44 ft validation position. Added a "Place vehicle" control to the details panel to show forces at one position without counting as a run. Updated the spec to match: Inputs, a Validation note with the first-failure positions, and the Stage 3 check. The Calculations section was not changed.

Tested in headless Edge with the Pratt truss and the semi placed at 44 ft:
- reactions 41,600 and 30,400 lb
- top chord 80,000 lb C, bottom chord 70,400 lb T, diagonal 13,580 lb T
- car and dump truck carried
- semi fails at 42.5 ft and fire engine at 36.0 ft, matching the NumPy check
- all four stability messages appear as specified

Fixed label overlaps found in a screenshot.
**Files changed:** index.html, spec.md, prompts.md

## 2026-12-04 21:08
**Prompt:** (continuing "build the rest of the stages")

**Summary:** Built Stage 4 (Validation and polish).
- **Spec:** filled in the App column of the Validation table. Every row matches the hand calculation and the NumPy check, and the stability-message results are recorded.
- **Polish:** load labels for close axles are merged (for example "2 × 17,000 lb") so they don't overlap; drawing labels are larger on phone-width screens; the "Next click:" prefix appears only in Build mode.
- **Testing:** re-ran the full scripted test in headless Edge after the polish, and checked the screenshots on desktop and at a 390 px phone width.
**Files changed:** index.html, spec.md, prompts.md

## 2026-12-04 21:17
**Prompt:**
> build feature 1 and 2

**Summary (Feature 1 of 2):** Built Feature 1, save and load designs.
- **Auto-save:** the design is saved in the browser (localStorage) after every change and restored when the page opens.
- **Files:** Save file downloads the design as will-it-break-design.json, and Open file loads one back as an undoable change.
- **Checking files:** a loaded file must be on the grid, inside the site, have all 7 deck joints, valid members, and no duplicates. Otherwise a message explains why and the design is unchanged.

Tested in headless Edge (save, simulated reload, undo, open a good file, reject 6 kinds of bad files) and recorded the results under Feature checks in spec.md.
**Files changed:** index.html, spec.md, prompts.md

## 2026-12-04 21:18
**Prompt:** (continuing "build feature 1 and 2")

**Summary (Feature 2 of 2):** Built Feature 2, the peak force envelope.
- **Recording:** during a run, each member's highest ratio is kept, along with its force (lb) and the front axle position (ft) where it happened.
- **After a run:** the app names the controlling member. A "Show peaks" checkbox colors members by their peak ratio, and the details panel adds peak force, peak ratio, and position columns.
- **Bug fixed:** an apostrophe that broke the script, caught with node --check.

Tested in headless Edge: the dump truck peak is 0.757, matching the NumPy check; the checkbox and columns appear only after a run; the Stage 3 regression test still passes. Recorded the results under Feature checks in spec.md.
**Files changed:** index.html, spec.md, prompts.md
