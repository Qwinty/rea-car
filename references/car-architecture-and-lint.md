# Phase 1 — Car Skeleton, Shared ABI & 3D CAD Linter

Land the coordinate contract, shared core ABI, fast CPU clay previewer, and automated 3D CAD linter on `main` **before** fanning out zone builders.

## 1. Coordinate System & Shared `car-core` ABI

- **Right-handed car frame (verify on Wave 0):** `+X = left` (driver side in LHD), `+Y = up` (`Y = 0` is ground contact plane), `+Z = forward` (front bumper positive, rear diffuser negative). Verify handedness with an asymmetric test marker (e.g. steering wheel on `+X` for LHD) before any exterior paneling so the car is never mirrored.
- **Shared `car-core` crate/module:** owns canonical data types (`SurfaceVertex`, `MaterialId`, `PartId`, `AudioStateSnapshot`), dimension constants from `CAR_FACT_SHEET.md`, moving-part pivot tables (`DOOR_L/R`, `HOOD`, `DECK`, `FLAPS`, `WHEEL_FL/FR/RL/RR`, `STEERING`), and articulated pose definitions.
- **Mesh simplification hygiene:** if generating coarse/mobile LODs, refit vertex normals to the simplified surface (keep positions locked on seams/mirror edges so adjacent panels never crack) and preserve hard-edge chamfers on specular parts.

## 2. Parallel Zone Cohesion Map

Split parallel workers along disjoint physical zones; never split a continuous Class-A exterior seam or the core temporal shader across two concurrent writers:

| Parallelizable Zones (disjoint owners) | Keep Unsplit (single owner) |
| --- | --- |
| `wheels-tires-brakes` · `suspension-underbody` · `front-fascia-splitter` · `rear-diffuser-exhaust-wing` · `flanks-intakes-sills` · `engine-bay-drivetrain` · `cockpit-dash-console` · `cockpit-seats-trim` · `glass-optics` · `audio-dsp` | Continuous main body shell (roof/pillars/fenders/doors seam continuity) · Core temporal/TAA rasterizer |

For **sculptural / organic curved bodies** (curved fenders, compound-crown hoods, classic GT coachwork), build surfaces from parametric cross-section lofts, B-splines, or SubD control cages with explicit crease weights — avoid stacking raw boolean primitives.

## 3. Fast Tier-1 CPU Previewer (`car-preview`)

Before touching the GPU, build a zero-GPU CPU ray/raster clay previewer (`< 5 s` per shot) that renders:
- Orthographic `side`, `front`, `rear`, and `top` silhouettes overlaid directly on `refs/engineering/` blueprints (**G1**).
- Zebra-stripe reflection / crease-flow diagnostics (**G2**).
- Bare clay renders with doors, hood, and deck open (**G3**), plus zoomed close-ups centered directly on any linter finding.

## 4. Automated 3D Automotive CAD Linter (`car-lint`)

Run `car-lint` on every geometry change (`< 60 s` full car, `~10 s` per group; always include neighboring groups when testing interfaces such as `body,wheels,brakes,suspension`). Emit both human-readable `summary.md` and machine-readable `findings.json`, with every finding carrying a `car-preview` command focused on the worst articulated pose.

### Core Rules (19 checks)

| Rule | Severity | Trigger |
| --- | --- | --- |
| `bad-value`, `out-of-range` | error | `NaN`/`Inf` vertex, or `> 20 mm` outside the car's OEM bounding envelope |
| `inside-out` | error | Closed solid with negative signed volume |
| `winding`, `inverted-normal` | warn (`glass`: error) | Adjacent faces wound inconsistently or face opposes its vertex normals |
| `skewed-normal` | warn | Shading normal `> 75°` off geometric face normal |
| `non-manifold`, `self-crossing` | warn | `>= 3` faces on one edge, or self-intersecting surface |
| `hollow` | warn | Visible back/inside of an open non-sheet shell (open tube, bottomless cup) |
| `crack` | warn | Two rims that should weld lie `50–200 µm` apart |
| `bad-tangent`, `stretched-uv` | warn | Invalid tangent frame or UV weave scale distorted `> 3.3×` on textured materials |
| `shading-seam` | warn | Abrupt shading-normal jump across a smooth geometric transition |
| `dent` | warn | Gloss paint/glass/carbon normal reverses `> 2°` and back within `30 mm` |
| `seal-hole` | error | Window rubber seal terminates in open air for `> 10 mm` instead of tucking under adjacent trim |
| `z-fight` | error (`> 50 mm²` two materials), else warn | Coplanar surfaces closer than `30 µm` over `> 4 mm²` (derived from `depth32float` reversed-Z + vertex snap; keep layered surfaces `>= 0.1 mm` apart or recessed) |
| `penetration` | error (moving), warn (fixed) | Distinct parts overlap at rest |
| `collision` | error | Parts intersect in any articulated pose (report worst pose) |
| `pokes-out` | warn | Inner-group geometry protrudes through exterior paint, glass, or gloss carbon |
| `floating` | error (warn if tiny gap) | Connected solid touches nothing within `0.25 mm` |
| `loose-end` | error (warn if X-ray only) | Round pipe/hose/cable (`5–60 mm` dia, length `> 4×` dia) terminates in mid-air rather than inside a fitting, bulkhead, or sleeve |
| `floor` | error (warn `< 60 mm`) | Geometry dips below `Y = 0` in any pose |
| `asymmetry` | warn (missing side: error) | Symmetric L/R pairs or spanning panels fail to mirror |

- **Articulated pose sweep:** test across steering lock (`±0.55 rad`) × suspension travel (`±35 mm`), body roll/dive, nose lift, doors, hood, engine deck, active aero flaps, and crank/drivetrain rotation steps.
- **Deliberate contact taxonomy:** separate real errors from intentional mechanical seating via explicit rules:
  - `Seat`: fixed parts overlapping `<= 10 mm` at crossing surfaces.
  - `Joint`: shared contact shifting `< 2 mm` across all poses (bearings, ball joints, splines).
  - `Graze`: `< 0.15 mm` tessellation kiss.
  - `ALLOWED`: explicit table with depth limit and reason (tire contact bulge, compressed rubber boots `<= 1.5 mm`, shut panels seating `<= 6 mm` into black shutline liners/seals).
- **Mid-run ratcheting:** when human review catches a new geometry defect class, ratchet it into `car-lint` with a `<= 10%` false-positive bar, seeded red/green proof, and a visibly draining `KNOWN` allowlist for pre-existing cross-owner debt.
- **Triangle census:** track per-part triangle budgets, ray-visibility (`never` = candidate dead hidden geometry), and `needed_for_50um` simplification headroom (`0.05 mm` / `1.5°` tolerance while preserving seams and hard bevels).
