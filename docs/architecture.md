# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `floor_plan_material_takeoff/server.py` | MT-01 | Loopback entry point and static resource allowlist. |
| `floor_plan_material_takeoff/contracts.py` | MT-01 | Set up plans, materials and fixtures. |
| `floor_plan_material_takeoff/geometry.py` | MT-02 | Build orthogonal polygon checks. |
| `floor_plan_material_takeoff/materials.py` | MT-03 | Calculate material orders. |
| `floor_plan_material_takeoff/oracle.py` | MT-04 | Cross-check with an independent grid. |
| `floor_plan_material_takeoff/browser.py` | MT-05 | Build drawing and quantities in Chrome. |
| `floor_plan_material_takeoff/verification.py` | MT-06 | Connect saved revisions and offline export. |

contracts owns plan input and revisions. geometry has no HTTP or database imports. It returns validated rings, edge lengths and exact areas. materials consumes those results and retains the source room breakdown. browser uses the saved revision ID for the graph, table, print data and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
