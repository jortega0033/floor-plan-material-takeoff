# Floor Plan Material Takeoff

Construction material estimation. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8823/ in Chrome.

    python -m floor_plan_material_takeoff serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline material takeoff tool from exact rational intersections and planar faces through material quantities, saved revisions, browser drawing and print. Implement the geometry and quantity engine locally and compare with independent references.

**Score.** Count wrong areas, validity decisions, subdivisions and material quantities against the worked and independent grid cases. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Build exact room geometry and material takeoff. Match exact validity and areas on 40 hand-worked plans and a separate grid reference on 500 small unit-grid plans. | 95 | [#1](https://github.com/jortega0033/floor-plan-material-takeoff/issues/1) |
| 2 | Larger rational plans. A hundred rational-coordinate plans agree with independent signed areas, including larger inputs beyond the first editor cap. | 90 | [#9](https://github.com/jortega0033/floor-plan-material-takeoff/issues/9) |
| 3 | Shared walls and surface layers. Thirty multi-room plans count each shared wall once per assigned finish. | 82 | [#10](https://github.com/jortega0033/floor-plan-material-takeoff/issues/10) |
| 4 | Calibrated plan tracing. Twenty scale fixtures produce the stated lengths within a documented tolerance. | 85 | [#11](https://github.com/jortega0033/floor-plan-material-takeoff/issues/11) |
| 5 | Cutouts and patterned packing. Fifty bounded packing fixtures match an exhaustive reference optimum. | 92 | [#12](https://github.com/jortega0033/floor-plan-material-takeoff/issues/12) |
| 6 | Revision comparison and estimating packs. Thirty revised plans explain every line change between printable estimates. | 88 | [#13](https://github.com/jortega0033/floor-plan-material-takeoff/issues/13) |

Phase 1 is estimated at 95 engineer hours. The full program is estimated at 532 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/floor-plan-material-takeoff/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
