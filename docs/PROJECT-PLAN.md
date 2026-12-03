# Floor Plan Material Takeoff

Phase 1 of [the program](https://github.com/jortega0033/floor-plan-material-takeoff/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Measure a room with an opening | Draw an outline and deduct openings from the usable area | The example nets 11,500,000 square millimetres |
| Spot faulty measurements before ordering | Explain crossing or touching edges in the plan | The inward-corner fixture shows both offending edges and leaves the saved version |
| Order the right number of packs | Aggregate rooms using one material before adding waste and rounding | The demo exports and prints seven packs |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable revisions and their material assignments. The export includes the exact plan revision.

Phase 1 accepts axis-aligned outlines on an integer millimetre grid. The cap is 50 rooms, 200 vertices per contour and 20 openings per room. Plans are drawn or entered in the editor. PDF import and irregular boundaries are later work.

### Core method

1. Canonicalize ring start and orientation after basic validation. Require nonzero horizontal or vertical edges and simple closed contours. Segment pairs are tested with exact interval comparisons. Adjacent edges may share their designated endpoint only. A backtrack, nonadjacent touch, overlap or crossing returns the two offending edge indices without modifying the saved plan.
2. Require each opening to be strictly inside its room with no boundary contact. Two openings may neither overlap nor touch. Use exact point-in-ring parity with a half-open vertical-edge convention after checking crossings. Compute doubled signed area by the shoelace sum and length by absolute axis differences.
3. Subtract opening areas once. Report external wall perimeter and opening edge length separately. Group required area by material and sum across rooms first. Multiply that exact total by (10000 plus waste basis points) over 10000, then round up once at the pack size. Keep canonical integer and rational quantities until display.

### Data contracts

- PlanRevision contains short room keys, integer vertices, openings and material assignments. Each ring is an array without a repeated terminal point. Closure is implicit.
- Material has area per pack in square millimetres and waste in basis points. A room has one first-release surface material.
- Takeoff returns gross, deducted and net square millimetres, outer and opening edge lengths, and grouped pack rows with rational required area and a whole pack count.

### Local workflow and failure boundaries

Draw a 4,000 by 3,000 mm room, add the opening, save, reopen and check that both the report and export say seven packs. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. A 4,000 by 3,000 mm room has a 1,000 by 500 mm opening. Gross area is 12,000,000 mm², net is 11,500,000 mm², outer perimeter 14,000 mm, opening perimeter 3,000 mm. With 10% waste and packs covering 2,000,000 mm², use 7 packs.
2. An L outline joining (0,0), (4,0), (4,2), (2,2), (2,4), (0,4) has 12 mm² area and 16 mm outer perimeter. Opening (1,1) to (2,2) touches the inward corner and must fail.
3. Two 4 mm² rooms with a common material and 5 mm² packs need 2 packs with 10% waste. A separate exact-boundary case has two 2 mm² rooms with 5 mm² packs and zero waste. It needs one pack for the whole plan.

Match 40 hand-computed plans and 500 seeded small-grid plans with zero geometry or quantity differences.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/floor-plan-material-takeoff/issues/1) lists the finish line. Estimated effort is 79 engineer hours.

1. Match all expected numbers and validation outcomes on 40 hand-computed plans. A separate unit-cell oracle agrees on area and perimeter in 500 seeded valid small-grid plans.
2. Reject every self-touching outline, touching opening and overlapping opening in the invalid fixture set with the relevant edge IDs. Keep the last saved revision.
3. With Chrome offline, draw and save the room with the opening, reload it after restart and export the same 11,500,000 mm² net area and seven packs shown in the print preview.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 MT-01 Set up plans, materials and fixtures | The current scaffold | 12 |
| 2 | #3 MT-02 Build orthogonal polygon checks | #2 MT-01 | 15 |
| 3 | #4 MT-03 Calculate material orders | #3 MT-02 | 13 |
| 4 | #5 MT-04 Cross-check with an independent grid | #3 MT-02 | 14 |
| 5 | #6 MT-05 Build drawing and quantities in Chrome | #4 MT-03 | 13 |
| 6 | #7 MT-06 Connect saved revisions and offline export | #5 MT-04, #6 MT-05 | 12 |

MT-01 sets the plan and fixtures. MT-02 freezes geometry results. MT-03 and MT-04 can then run in parallel on quantity and independent raster tests. MT-05 follows MT-03, and MT-06 joins the browser and the reference checks.
