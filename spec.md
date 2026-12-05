# Will It Break? Spec

## Overview
Will It Break? is a single-page truss bridge game in one `index.html` file.

- **Build mode:** the user places joints on a 1 ft grid across a 60 ft gap and connects them with members. The fixed deck joints, the pin at x = 0 and the roller at x = 60 are always there. A hint line, live joint and member counts, a stability message, and a running cost guide the user.
- **Test mode:** the user picks a vehicle and drives it across in 0.5 ft steps.
  - At each step the app splits the axle loads onto the deck joints and solves the whole truss as one method-of-joints system.
  - Members are colored by how close they are to capacity.
  - The vehicle stops at the first member that fails, and the app reports which one.
- **Scoreboard:** shows which vehicles the current design has carried.
- **Details panel:** closed by default, with the joint and member force tables used for validation.
- **Goal:** the cheapest bridge that carries all four vehicles.
- **After validation:** two features are added. Designs are saved and loaded, and a peak force envelope shows which members control the design.

## Purpose
A truss bridge design game. The user designs a truss bridge across a 60 ft gap, then drives vehicles across it, from a small car up to a fire engine, and watches the members light up as they approach capacity. The goal is the cheapest bridge that carries every vehicle. It is for civil engineering students learning how trusses carry load, who know the method of joints but want to see how a design choice changes the member forces.

## Inputs

### Site (fixed)
- Deck joints every 10 ft at x = 0, 10, 20, 30, 40, 50, 60 ft, y = 0 ft.
- A pin at x = 0 ft and a roller at x = 60 ft.
- The deck joints and supports can't be moved or deleted.

### Build mode
| Input | Control | Units / allowed values |
|---|---|---|
| Joint | Click an empty grid point | Snaps to a 1 ft grid; x from 0 to 60 ft, y from -20 to +20 ft |
| Member | Click a joint, then a second joint | Straight line between two joints |
| Delete | Delete tool, then click a joint or member | Deck joints can't be deleted; deleting a joint deletes its members |
| Undo | Button or Ctrl+Z | Undoes the last add or delete |
| Clear | Button, with a confirm | Removes everything except the deck joints and supports |
| Sample Pratt truss | Button | Loads the validation truss below |

A hint above the drawing always says what the next click will do, for example "Click a second joint to finish the member" or "Click an empty grid point to add a joint".

Rules while drawing:
- Only one joint per grid point. Clicking an existing joint selects it instead of adding a new one.
- No duplicate members (two members between the same two joints). The second one is refused with a message.
- No zero-length members. Clicking the same joint twice cancels the member.
- Members can cross without a joint. They don't connect where they cross.

### Test mode
| Input | Control | Units / allowed values |
|---|---|---|
| Vehicle | Dropdown | Car, Loaded dump truck, Semi, Fire engine; default Car |
| Play / Pause | Button | |
| Step | Button | Moves the vehicle one 0.5 ft step |
| Speed | Slider | 0.5x to 4x, default 1x |
| Reset | Button | Puts the vehicle back at the start |
| Place vehicle | Number input and Place button in the details panel | Front axle position from 0 ft to 60 ft + vehicle length, in ft. Shows the forces with the vehicle at that one position, for checking by hand. It does not count as a run and does not change the scoreboard. |

The drawing tools are hidden in Test mode. Test mode is only available when the truss is stable (see Calculations).

### Vehicles
Axle loads in lb; distances in ft back from the front axle.

| Vehicle | Axles | Length (front to rear axle) |
|---|---|---|
| Car | 2,000 at 0 ft; 2,000 at 10 ft | 10 ft |
| Loaded dump truck | 12,000 at 0 ft; 17,000 at 14 ft; 17,000 at 18.5 ft | 18.5 ft |
| Semi (AASHTO HS20) | 8,000 at 0 ft; 32,000 at 14 ft; 32,000 at 28 ft | 28 ft |
| Fire engine | 20,000 at 0 ft; 27,000 at 17 ft; 27,000 at 21.5 ft | 21.5 ft |

## Calculations

### Conventions and constants
- Origin at the pin (x = 0 ft, y = 0 ft). x is positive to the right and y is positive up. Lengths in ft.
- Member force F (lb): tension positive, compression negative.
- Applied loads act downward.
- Constants (named constants at the top of the script):
  - `TENSION_CAPACITY = 90000` lb
  - `COMPRESSION_CAPACITY = 75000` lb
  - `COST_PER_FT = 100` $/ft of member
  - `COST_PER_JOINT = 500` $/joint
  - `PANEL = 10` ft (deck joint spacing)
  - `SPAN = 60` ft
  - `STEP = 0.5` ft (vehicle step)
  - `PIVOT_TOL = 1e-9` (relative singularity tolerance)

### Member geometry
For a member from joint i (x_i, y_i) to joint k (x_k, y_k):
- Length L = √((x_k - x_i)² + (y_k - y_i)²) (ft)
- Direction cosines away from joint i: c = (x_k - x_i)/L, s = (y_k - y_i)/L (unitless)

### Method of joints as one linear system
- Unknowns (lb): the m member forces, plus the pin reactions Rx and Ry at x = 0 and the roller reaction Ry at x = 60. That is m + 3 unknowns.
- Equations: at each of the j joints, ΣFx = 0 and ΣFy = 0, for 2j equations. Write them as A·u = b, where:
  - A member's force at joint i enters the x row with coefficient c and the y row with coefficient s, using the cosines that point away from joint i, so tension pulls on the joint.
  - Each reaction has coefficient 1 in its joint's x or y row.
  - b = minus the applied load at each joint. For a downward load P on joint i, the y row gets b = +P.
- Solve by Gaussian elimination with partial pivoting.

### Stability check
Run this before solving and every time the design changes. Show the first message that applies; Test mode stays disabled until the truss passes.

| Condition | Message |
|---|---|
| A deck joint has no members | "Deck joint at x = __ ft has no members." |
| Any other joint has fewer than 2 members | "Joint at (__, __) ft needs at least 2 members." |
| m + 3 < 2j | "Unstable: add __ more member(s)." |
| m + 3 > 2j | "Too many members for this solver: remove __ member(s)." |
| m + 3 = 2j, but during elimination some pivot is smaller than PIVOT_TOL × the largest entry in A | "Unstable: part of the truss can move. Check for a panel without a diagonal." |

The last check catches mechanisms that pass the count, for example three joints in a straight line held only by those two members.

### Axle loads to deck joints
For an axle load P (lb) at position x (ft):
- If x < 0 or x > 60 ft, the axle is off the bridge and adds no load.
- If x is exactly on a deck joint, that joint takes all of P.
- Otherwise, with deck joints at x_L and x_R = x_L + 10 on either side, the joint at x_L gets P·(x_R - x)/10 and the joint at x_R gets P·(x - x_L)/10.
- Loads from several axles on the same joint add.

### Moving the vehicle
- The vehicle drives left to right. Front axle position x_f (ft); each axle is at x_f minus its distance back from the front axle.
- The run starts with x_f = 0 ft and moves in 0.5 ft steps until the rear axle passes x = 60 ft (x_f = 60 + vehicle length).
- At each step: compute the joint loads, solve, and check every member.
- A vehicle is **carried** if no member exceeds capacity at any step. At the first step where a member exceeds capacity, the vehicle stops and the run fails.

### Capacity and colors
- Ratio r = F / 90,000 for tension (F > 0) and r = |F| / 75,000 for compression (F < 0). Unitless.
- A member passes when r ≤ 1.0, so exactly 1.0 passes.
- Colors:

| Ratio | Color |
|---|---|
| r < 0.7 | Green |
| 0.7 ≤ r < 0.9 | Yellow |
| 0.9 ≤ r ≤ 1.0 | Red |
| r > 1.0 | Black (failed) |

### Cost
- Total cost ($) = 100 × (sum of all member lengths, ft) + 500 × (number of joints).
- The joint count includes the 7 fixed deck joints, so an empty site costs $3,500.
- Members along the deck are optional and are charged like any other member.
- Lengths are not rounded inside the calculation.

### Display rounding
- Forces: nearest 10 lb, shown with "lb" and a "T" (tension) or "C" (compression) label.
- Lengths: 0.1 ft.
- Ratios: two decimals, also shown as a percent.
- Cost: nearest dollar.

## Outputs

### Build mode
- The bridge drawing with the 1 ft grid, deck joints, the pin and roller symbols, and the user's joints and members.
- The hint line.
- Live counts: joints j, members m, and the check "m + 3 = 2j" shown as met or not met (with the numbers).
- The stability message, or "Stable: ready to test".
- While drawing a member: its length (ft) and cost ($) next to the cursor.
- Running total cost ($).

### Test mode
- The vehicle drawn on the deck, with an arrow and a load label (lb) for each axle.
- Members colored by ratio, with a color legend.
- Current front axle position (ft) and the joint loads (lb).
- If the vehicle stops: which member failed, its force (lb, T or C), its capacity (lb), and the front axle position (ft) where it failed. The failed member is drawn in black.
- A scoreboard listing the four vehicles, each marked carried, failed, or not tried. Any change to the design resets the scoreboard to "not tried".

### Details panel (closed by default)
- Joint table: joint number, x (ft), y (ft), applied load (lb), reactions (lb) at the supports.
- Member table: member number, start and end joints, length (ft), force (lb, T or C), ratio.
- Both tables show the values for the vehicle's current position.

## Look and feel
- Opens in Build mode with the fixed deck joints and supports drawn, the hint "Click an empty grid point to add a joint", and the total cost ($3,500).
- A Build / Test toggle at the top. The bridge drawing fills most of the screen; the controls, counts, and scoreboard sit in a panel beside it on desktop.
- Light background, clear labels, and units on every number. Colors are always paired with text (T or C labels, the ratio, "FAILED") so the app is usable without color.
- On a phone (narrow screen), the drawing scales to the screen width and the panel moves below it. Building works by tapping, with joints snapping to the nearest grid point. Testing works the same as on desktop.

## Validation
60 ft Pratt truss, 10 ft tall, six 10 ft panels, diagonals sloping down toward the center. This is the "Sample Pratt truss" button.

- Joints: bottom (deck) at x = 0, 10, 20, 30, 40, 50, 60 ft; top at x = 10, 20, 30, 40, 50 ft (y = 10 ft). 12 joints.
- 21 members (21 + 3 = 2 × 12):
  - 6 bottom chord members
  - 4 top chord members
  - 5 verticals at x = 10 to 50 ft
  - 2 end diagonals, (0,0)-(10,10) and (60,0)-(50,10)
  - 4 interior diagonals, (10,10)-(20,0), (20,10)-(30,0), (50,10)-(40,0), (40,10)-(30,0)
- Expected cost: member length 6(10) + 4(10) + 5(10) + 6(10√2) = 234.85 ft, so 100 × 234.85 + 500 × 12 = **$29,485**.

Semi driving left to right with its front axle at x = 44 ft, so axles at 44 ft (8,000 lb), 30 ft (32,000 lb), and 16 ft (32,000 lb).

Joint loads (lb): x = 10: 12,800; x = 20: 19,200; x = 30: 32,000; x = 40: 4,800; x = 50: 3,200 (total 72,000).

Reactions (sum of moments about x = 0):
- R at x = 60 = (12,800·10 + 19,200·20 + 32,000·30 + 4,800·40 + 3,200·50) / 60 = 30,400 lb up
- R at x = 0 = 72,000 - 30,400 = 41,600 lb up

Method of sections, cut through the panel from x = 20 to 30 (left free body):
- Top chord, (20,10)-(30,10): moment about (30,0): 41,600·30 - 12,800·20 - 19,200·10 = 800,000 lb·ft; force = 800,000 / 10 = **80,000 lb compression** (over the 75,000 lb limit)
- Bottom chord, (20,0)-(30,0): moment about (20,10): 41,600·20 - 12,800·10 = 704,000 lb·ft; force = **70,400 lb tension**
- Diagonal, (20,10)-(30,0): vertical forces: 41,600 - 12,800 - 19,200 = 9,600 lb; force = 9,600·√2 = **13,580 lb tension**

Source: hand calculation above (statics and the method of sections).

The semi's position for this check is x = 44 ft. During a run the semi fails before it gets there (see below), so the app checks this position with the Place vehicle control in the details panel.

Driving all four vehicles across, this truss should carry the car and the dump truck and fail under the semi.

| Check | Expected | App | Match |
|---|---|---|---|
| Reaction at x = 0 | 41,600 lb up | 41,600 lb up (Rx = 0 lb) | ✓ |
| Reaction at x = 60 | 30,400 lb up | 30,400 lb up | ✓ |
| Top chord, panel 20-30 | 80,000 lb C | 80,000 lb C (member 8, ratio 1.07) | ✓ |
| Bottom chord, panel 20-30 | 70,400 lb T | 70,400 lb T (member 3, ratio 0.78) | ✓ |
| Diagonal, panel 20-30 | 13,580 lb T | 13,580 lb T (member 19, ratio 0.15) | ✓ |
| Total cost | $29,485 | $29,485 | ✓ |
| Car | Carried | Carried | ✓ |
| Dump truck | Carried | Carried | ✓ |
| Semi | Fails | Fails at 42.5 ft, top chord 20-30, 75,800 lb C | ✓ |
| Fire engine | Fails | Fails at 36.0 ft, top chord 10-20, 76,300 lb C | ✓ |

App values were read from the details panel and test panel on 2026-12-04, with the Sample Pratt truss loaded and the semi placed at x = 44 ft (Place vehicle). Joint loads in the app at that position also match the hand calculation: 12,800, 19,200, 32,000, 4,800, and 3,200 lb at x = 10, 20, 30, 40, and 50 ft. The vehicle results come from full runs in 0.5 ft steps.

Stability messages were also checked on the Pratt truss:
- Removing one diagonal gives "Unstable: add 1 more member."
- Adding an extra member gives "Too many members for this solver: remove 1 member."
- Moving the panel 10-20 diagonal into panel 20-30 (count still met) gives "Unstable: part of the truss can move."
- A joint with one member gives "Joint at (30, 15) ft needs at least 2 members."
- An empty site gives "Deck joint at x = 0 ft has no members."

The reactions, member forces, cost, and the vehicle results were also checked with a separate NumPy method-of-joints script (not part of the app). Peak ratios over a full run: car 0.07, dump truck 0.76, semi 1.07, fire engine 1.17. The same script shows where each failing run first stops, in 0.5 ft steps:
- Semi: front axle at 42.5 ft, top chord from x = 20 to 30 ft at 75,800 lb C.
- Fire engine: front axle at 36.0 ft, top chord from x = 10 to 20 ft at 76,300 lb C.

### Feature checks
**Feature 1, save and load designs (checked 2026-12-04):**
- After loading the Sample Pratt truss, the browser copy holds 12 joints and 21 members.
- After a simulated page reload, the restored design shows 12 joints, 21 members, $29,485, and "Stable".
- Every edit and every undo updates the saved copy.
- A downloaded design opens back to the same truss.
- Files that are rejected with a message, leaving the design unchanged:
  - a file that isn't JSON
  - a file that isn't a Will It Break? design
  - an off-grid joint
  - a missing deck joint
  - a member to a joint that doesn't exist
  - a duplicate member

**Feature 2, peak force envelope (checked 2026-12-04, Sample Pratt truss, full runs in 0.5 ft steps):**

| Vehicle | Peak ratio (app) | Member and position (app) | NumPy check |
|---|---|---|---|
| Car | 0.07 | member 8 (top chord 20-30), 5,000 lb C at 31.0 ft | 0.067 |
| Dump truck | 0.76 | member 8 (top chord 20-30), 56,780 lb C at 44.0 ft | 0.757 |
| Semi | 1.01 | member 8, 75,800 lb C at 42.5 ft (run stops here) | first failure at 42.5 ft, 75,800 lb C |
| Fire engine | 1.02 | member 7 (top chord 10-20), 76,300 lb C at 36.0 ft (run stops here) | first failure at 36.0 ft, 76,300 lb C |

- The Show peaks box is disabled until a run ends and is disabled again after Reset.
- With peaks shown after the dump truck run, the two center top chords are yellow and every other member is green.
- The peak columns appear in the details panel only after a run ends.
- The NumPy full-run peaks for the semi (1.07) and fire engine (1.17) are higher than the app's, because the app stops a run at the first failure, as the spec requires.

## Features
Built only after the must-haves pass validation.

1. **Save and load designs.** The current design is saved in the browser (localStorage) after every change and restored when the page opens, so a refresh doesn't erase the bridge. The user can also download a design as a JSON file and load it back, to share designs or keep several versions.
2. **Peak force envelope.** During a run, the app records each member's highest ratio and the force (lb, T or C) and front axle position (ft) where it happened. After the run, a "Show peaks" toggle colors each member by its peak ratio instead of the current one, and the details panel adds peak columns. This shows which members control the design and where material can be removed to save money.

## Out of scope
- Member self-weight and the weight of the deck
- Buckling (all compression members have the same 75,000 lb capacity)
- Statically indeterminate trusses (m + 3 > 2j)
- Dynamic effects, impact, and braking forces from moving vehicles
- Deflection
- More than one vehicle on the bridge at a time
- Vehicles driving right to left
- Pinch-zoom and panning on phones

## Build stages
Build one stage at a time. Check each stage, then commit and push before starting the next. The two features in the Features section are built after Stage 4, one at a time.

### Stage 1: Mockup of the page layout (no logic)
**Built:**
- The final page layout with placeholder content.
- Header and Build/Test toggle; the drawing area with the 1 ft grid, the 7 deck joints, and pin and roller symbols.
- A sample truss drawn in all four colors plus black, with a legend.
- The side panel: hint line, joint and member counts, stability message, cost, vehicle dropdown, playback buttons, and scoreboard.
- The details panel, closed, with dummy tables.

**Check:**
- Everything in Outputs and Look and feel has a place on the page.
- The panel moves below the drawing on a narrow window (use the browser's phone view).
- Every number has units, and nothing is cut off.

### Stage 2: Build mode
**Built:**
- Clicking to add joints (snapped to the grid, within x 0–60 ft and y −20 to +20 ft) and members.
- The hint line updating with every click.
- Delete, undo, clear, and the Sample Pratt truss button.
- Refusing duplicate and zero-length members.
- A member's length and cost shown while drawing it.
- Live counts, the m + 3 = 2j check, and the total cost.

**Check:**
- The sample Pratt truss shows 12 joints, 21 members, "m + 3 = 2j met", and $29,485.
- An empty site shows $3,500.
- Deck joints can't be deleted.
- Undo reverses deletes as well as adds.

### Stage 3: Solver and Test mode
**Built:**
- The method-of-joints solver and the stability messages.
- Splitting axle loads onto the deck joints.
- The details panel with real joint and member tables.
- The vehicle drawn on the deck with axle arrows and load labels.
- Play, pause, step, speed, and reset.
- Members recolored at every step, with T/C labels.
- The vehicle stops at the first failure, and the app shows the failure report.
- The scoreboard, which resets when the design changes.
- Test mode is off until the truss is stable.

**Check:**
- With the semi placed at a front-axle position of x = 44 ft (Place vehicle, in the details panel), the details tables match the hand calculation:
  - Reactions: 41,600 lb at x = 0 and 30,400 lb at x = 60.
  - Top chord: 80,000 lb C.
  - Bottom chord: 70,400 lb T.
  - Diagonal: 13,580 lb T.
- Removing one diagonal gives "add 1 more member".
- Adding an extra member gives "Too many members".
- A design with the right count that can still move gives the "part of the truss can move" message.
- A deck joint with no members gets its own message.
- On the sample Pratt truss, the car and the dump truck are carried.
- The semi and the fire engine fail, with the failed member drawn black and the failure position reported.
- Editing the design resets the scoreboard to "not tried".

### Stage 4: Validation and polish
**Built:**
- Fill in the App column of the Validation table with the app's actual output.
- Fix any mismatches.
- Final pass on labels, units, rounding, and the phone layout.

**Check:**
- Every validation row matches.
- The app works at the GitHub Pages address.
- This is the "validated version" commit.
