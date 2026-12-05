# Will It Break? Spec (first draft)

## Purpose
A truss bridge design game. The user designs a truss bridge across a 60 ft gap, then drives vehicles across it, from a small car up to a fire engine, and watches the members light up as they approach capacity. The goal is the cheapest bridge that carries every vehicle. For civil engineering students learning how trusses carry load.

## Inputs
- Build mode: the user places joints on a 1 ft grid and connects them with members. A hint on screen says what the next click will do.
- Fixed site: deck joints every 10 ft from x = 0 to x = 60 ft, a pin at x = 0, a roller at x = 60. These can't be moved or deleted.
- Test mode: the user picks a vehicle and drives it across.

Vehicles (axle loads in lb, distances in ft back from the front axle):

| Vehicle | Axles |
|---|---|
| Car | 2,000 at 0 ft; 2,000 at 10 ft |
| Loaded dump truck | 12,000 at 0 ft; 17,000 at 14 ft; 17,000 at 18.5 ft |
| Semi (AASHTO HS20) | 8,000 at 0 ft; 32,000 at 14 ft; 32,000 at 28 ft |
| Fire engine | 20,000 at 0 ft; 27,000 at 17 ft; 27,000 at 21.5 ft |

## Calculations
- Method of joints, written as one linear system: at every joint, sum Fx = 0 and sum Fy = 0. Unknowns are the member forces (lb, tension positive) and the three support reactions (pin: Rx, Ry; roller: Ry).
- Stability: the truss needs m + 3 = 2j (m = members, j = joints) and a system that isn't nearly singular. Otherwise show a message instead of numbers.
- Axle loads: each axle load P (lb) at position x (ft) is split between the deck joints on either side of it, with the nearer joint taking more: the joint at x_left gets P(x_right - x)/10 and the joint at x_right gets P(x - x_left)/10.
- Capacity: 90,000 lb tension, 75,000 lb compression. Ratio = |force| / capacity.
- Cost: $100 per ft of member + $500 per joint.

## Outputs
- Member colors by ratio (green, yellow, red). A member over capacity turns black and stops the vehicle.
- Total cost ($).
- Scoreboard of which vehicles the current design has carried.
- Details panel, closed by default, with joint and member force tables (lb).

## Look and feel
Bridge drawing fills most of the screen with a Build / Test mode toggle at the top. Opens in Build mode with the fixed deck joints and supports drawn.

## Validation
60 ft Pratt truss, 10 ft tall, six 10 ft panels, diagonals sloping down toward the center. Joints: bottom (deck) at x = 0, 10, 20, 30, 40, 50, 60; top at x = 10, 20, 30, 40, 50 (y = 10 ft). 12 joints, 21 members (21 + 3 = 2 x 12).

Semi driving left to right with its front axle at x = 44 ft, so axles at 44 ft (8,000 lb), 30 ft (32,000 lb), and 16 ft (32,000 lb).

Joint loads (lb): x = 10: 12,800; x = 20: 19,200; x = 30: 32,000; x = 40: 4,800; x = 50: 3,200 (total 72,000).

Reactions (sum of moments about x = 0):
- R at x = 60 = (12,800·10 + 19,200·20 + 32,000·30 + 4,800·40 + 3,200·50) / 60 = 30,400 lb up
- R at x = 0 = 72,000 - 30,400 = 41,600 lb up

Method of sections, cut through the panel from x = 20 to 30 (left free body):
- Top chord, (20,10)-(30,10): moment about (30,0): 41,600·30 - 12,800·20 - 19,200·10 = 800,000 lb·ft; force = 800,000 / 10 = **80,000 lb compression** (over the 75,000 lb limit)
- Bottom chord, (20,0)-(30,0): moment about (20,10): 41,600·20 - 12,800·10 = 704,000 lb·ft; force = **70,400 lb tension**
- Diagonal, (20,10)-(30,0): vertical forces: 41,600 - 12,800 - 19,200 = 9,600 lb; force = 9,600·√2 = **13,580 lb tension**

Source: hand calculation above (method of sections). Driving all four vehicles across, this truss should carry the car and the dump truck and fail under the semi.

## Out of scope
- Member self-weight
- Buckling (all compression members have the same 75,000 lb capacity)
- Dynamic effects of moving vehicles
