# Architecture

The sweep creates exact atomic edges with source IDs. The subdivision derives faces and boundary cycles from those pieces. Opening checks use the source edges and the containing faces. Quantity code reads validated areas. The grid reference lives in test code. SQLite revisions hold inputs, and the browser draws the saved plan and reports results through the local adapter.

| Path | Ticket | Phase | Responsibility |
| --- | --- | ---: | --- |
| `floor_plan_material_takeoff/contracts.py` | #2 MT-01 | 1 | Build the exact intersection sweep. |
| `floor_plan_material_takeoff/geometry.py` | #2 MT-01 | 1 | Build the exact intersection sweep. |
| `floor_plan_material_takeoff/subdivision.py` | #3 MT-02 | 1 | Build the subdivision and extract rooms. |
| `floor_plan_material_takeoff/openings.py` | #4 MT-03 | 1 | Validate openings and name the bad edges. |
| `floor_plan_material_takeoff/materials.py` | #5 MT-04 | 1 | Compute exact quantities and the grid reference. |
| `floor_plan_material_takeoff/oracle.py` | #5 MT-04 | 1 | Compute exact quantities and the grid reference. |
| `floor_plan_material_takeoff/revisions.py` | #6 MT-05 | 1 | Save and recover valid plan revisions. |
| `floor_plan_material_takeoff/browser.py` | #7 MT-06 | 1 | Build the SVG editor, report and export. |
| `floor_plan_material_takeoff/verification.py` | #7 MT-06 | 1 | Build the SVG editor, report and export. |

The scaffold entry point starts a loopback server and serves its static page. The planned modules name their implementation tickets. See the [phase 1 plan](PROJECT-PLAN.md) for the engine contracts and fixture values.
