# Floor Plan Material Takeoff

Construction material estimation. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8823/ in Chrome.

    python -m floor_plan_material_takeoff serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build a floor-plan takeoff tool from exact polygon validation and quantity arithmetic up through multi-layer plans, traceable revisions, offline drawing and print. Write the geometry and quantity engine locally.

**Score.** Count area, edge, validation and pack-quantity mismatches against hand-computed plans and a separate raster oracle. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Turn measured rooms into a saved material order. Match 40 hand-computed plans and 500 seeded small-grid plans with zero geometry or quantity differences. | 79 | [#1](https://github.com/jortega0033/floor-plan-material-takeoff/issues/1) |
| 2 | Arbitrary-angle outlines. A hundred rational-coordinate plans agree with independent signed areas. | 90 | [#9](https://github.com/jortega0033/floor-plan-material-takeoff/issues/9) |
| 3 | Shared walls and surface layers. Thirty multi-room plans count each shared wall once per assigned finish. | 82 | [#10](https://github.com/jortega0033/floor-plan-material-takeoff/issues/10) |
| 4 | Calibrated plan tracing. Twenty scale fixtures produce the stated lengths within a documented tolerance. | 85 | [#11](https://github.com/jortega0033/floor-plan-material-takeoff/issues/11) |
| 5 | Cutouts and patterned packing. Fifty bounded packing fixtures match an exhaustive reference optimum. | 92 | [#12](https://github.com/jortega0033/floor-plan-material-takeoff/issues/12) |
| 6 | Revision comparison and estimating packs. Thirty revised plans explain every line change between printable estimates. | 88 | [#13](https://github.com/jortega0033/floor-plan-material-takeoff/issues/13) |

Phase 1 is estimated at 79 engineer hours. The full program is estimated at 516 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/floor-plan-material-takeoff/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
