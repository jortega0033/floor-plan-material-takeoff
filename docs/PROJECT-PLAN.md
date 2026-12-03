# Floor Plan Material Takeoff

Phase 1 of [the program](https://github.com/jortega0033/floor-plan-material-takeoff/issues/8). The engine is planned. The runnable scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Turn arbitrary-angle walls into rooms | Split walls at exact crossings and extract bounded rooms and holes | A partition yields two rooms, and Euler's formula holds for every subdivision. |
| Find faulty outlines before ordering | Point to the source edges when an outline crosses itself or an opening touches a wall | The L-shaped inward-corner case is rejected and the last valid revision stays available. |
| Order and verify material packs | Subtract openings, aggregate by material, apply waste and round up once | The offline demo reopens and exports 11,500,000 square millimetres and seven packs. |

## Technical design

### Runtime and boundaries

Use Python 3.12 and the standard library. The local browser scaffold runs on 127.0.0.1. SQLite stores immutable revisions and their material assignments. The export includes the exact plan revision.

Phase 1 accepts straight walls at any angle on rational millimetre coordinates. The input caps are 2,000 source segments, 50 named rooms and 20 openings per room. The editor takes typed coordinates or drawn input snapped to its rational grid. Larger plans and calibrated tracing are later work.

### Core method

1. Parse coordinates as normalized numerator and denominator pairs in millimetres, with positive denominators and no floating-point coordinates in the engine. Keep stable source edge IDs. Sweep exact event points in lexicographic order, grouping coincident endpoints and intersections. Reorder intersecting active segments on the outgoing side before scheduling new neighbor intersections. Handle vertical segments at the same x coordinate as a batch. For collinear inputs, project onto a nonzero axis and split the union at the exact overlap endpoints. Preserve all contributing source IDs on each atomic piece.
2. Build a half-edge graph from the split pieces. Order outgoing edges by half-plane and the sign of the rational cross product. At a vertex, follow the outgoing edge immediately clockwise from the incoming twin to trace the face on the left. Keep dangling edges in the graph and exclude zero-area walks from room extraction. Assign inner boundary cycles by exact containment of an interior witness, joining the exterior boundary components of separate pieces into one outer face. Map a declared opening's interior face to a hole in its containing room. Check graph twins and face cycles, and verify V minus E plus F equals 1 plus C, counting the unbounded face and all graph components.
3. Use source IDs and exact incidence to distinguish a legal wall junction from a self-crossing declared outline. An opening must lie strictly inside one room. Reject a crossing, a self-touch outside adjacent endpoints, a touch at a room wall, and opening overlap or nesting. Return the source edge IDs for the failure. Strictly contained rings may form holes. Compute signed areas with the shoelace sum over rational vertices. Subtract an opening once, group net area by material, apply rational waste, and round up once per pack total.
4. Use an independent lattice edge map and flood-fill or cell count on 500 small unit-grid source plans. On this subset, edge multiplicity, vertex adjacency and cell occupancy give the expected outline validity and filled area. Build 40 hand-worked cases including off-grid intersections. Check rational rotations with exact sine and cosine pairs and determinant-one shears. On those transformed copies, validity and exact area must agree with the original. Check Euler's formula on every constructed subdivision, including disconnected inputs.

### Data contracts

- WallSegment has a stable edge ID, two rational endpoints and an optional outline key. Declared closed outlines and openings retain their source edge sequence for diagnostics.
- Subdivision has rational vertices, atomic pieces with source IDs, directed twins and next links, and faces with ordered boundary cycles and signed areas. The outer face has its own ID.
- PlanRevision stores segment, opening and material inputs plus its revision key. Takeoff returns rational gross and net area, deductions by opening, and whole packs per material. JSON encodes rational values as numerator and denominator pairs.

### Coordinates and browser output

Engine results keep exact rational pairs through validation, storage and export. Convert coordinates to screen values for drawing only. The labelled editor accepts exact coordinate text and displays the source edge IDs from a diagnostic. Angled outlines and hole boundaries are part of the first release.

### Local workflow and failure boundaries

Validate the complete proposed revision before writing. Use one transaction for related rows and reject stale edits against the current revision. Serve only the local static allowlist and accept bounded same-origin writes. Read a single revision for the browser report, print view and export.

## Verification fixtures

These are expected results for the future engine. Keep the fixture expectations independent of production code.

1. Segments from (0,0) to (3,3) and (0,2) to (3,0) meet at (6/5,6/5). Preserve both source IDs at the split.
2. A 4 by 3 rectangle partitioned at x=1 produces two rooms with areas 3 and 9. Its graph has V=6, E=7, F=3 and C=1, so both sides of Euler's formula are 2. Two disjoint rectangles have V=8, E=8, F=3 and C=2.
3. The triangle with vertices (0,0), (3,0) and (1,2) has area 3. Rotation by the rational pair cos=3/5 and sin=4/5 and the shear x becomes x+y each preserve that exact area and validity.
4. The L outline (0,0), (4,0), (4,2), (2,2), (2,4), (0,4) has area 12. An opening from (1,1) to (2,2) touches its inward corner and must fail with source edge IDs.
5. A 4,000 by 3,000 mm room has a 1,000 by 500 mm opening. Gross area is 12,000,000 mm² and net area is 11,500,000 mm². With 10% waste and packs covering 2,000,000 mm², order seven packs.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/floor-plan-material-takeoff/issues/1) lists the finish line. Estimated effort is 95 engineer hours.

1. Match exact validity and areas on 40 hand-worked plans and a separate grid reference on 500 small unit-grid plans.
2. Validity and exact area agree under seeded rational rotations and determinant-one shears. Euler's formula holds on every constructed subdivision, counting the outer face and disconnected components.
3. Return source edge IDs for crossing outlines, touching openings and overlapping openings. A rejected edit leaves the last valid SQLite revision available.
4. With Chrome offline, reopen the saved demo after restart and show and export the same 11,500,000 mm² net area and seven packs.
5. Run the Python suite on Linux and Windows and record the geometry checks and offline Chrome observations for the same revision.

| Ticket | Work | Prerequisites | Estimated hours |
| --- | --- | --- | ---: |
| #2 MT-01 | Build the exact intersection sweep | Current scaffold | 18 |
| #3 MT-02 | Build the subdivision and extract rooms | #2 | 20 |
| #4 MT-03 | Validate openings and name the bad edges | #3 | 13 |
| #5 MT-04 | Compute exact quantities and the grid reference | #4 | 16 |
| #6 MT-05 | Save and recover valid plan revisions | #5 | 12 |
| #7 MT-06 | Build the SVG editor, report and export | #5, #6 | 16 |

MT-01 freezes the exact segment and atomic edge format. MT-02 builds the subdivision, MT-03 applies outline and opening rules, and MT-04 joins the engine with the independent reference. MT-05 freezes revision storage. MT-06 connects the editor, printable report and offline export.
