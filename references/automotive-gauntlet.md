# Phase 4 — Automotive G1–G6 Gauntlet & Anti-Plateau Loop

## 1. Gate Cascade (Never Skip Ahead)

| Gate | Scope | Exit Bar |
| --- | --- | --- |
| **G1 Proportion** | Orthographic `side`, `front`, `rear`, `top` overlays vs `refs/engineering/` | Key dimensions `±5 mm`; side silhouette `±10 mm`; other views `±15 mm` |
| **G2 Surface** | Zebra stripes + crease continuity + chrome ball | Crisp intentional feature lines; smooth continuous zebra flow on crowned panels |
| **G3 Panels (Clay)** | Bare clay render + `car-lint` across all articulated poses | Consistent `3–4 mm` shutlines, `1.2–1.8 mm` panel bevels, `0` lint errors |
| **G4 Light Rig** | Chrome ball, 18% grey ball, hero paint + trim macro panel on studio floor | Path-traced panel `>= 8/10`; real-time `>= 7/10` within frame budget |
| **G5 Materials Macro** | Hero paint/weave close-up + wheel/tire/brake close-up | Each macro view `>= 8/10` |
| **G6 Full Car** | 13 fixed cameras + 1 random anti-overfit camera + 60-frame orbit | Target bar (typically `>= 8/10` path-traced, `>= 7/10` real-time at target FPS + shimmer pass) |

Start **Round 1** on a frozen SHA as soon as the complete closed car assembles (cadence: every `2–3 h` or `10–15` visible merges while `main` continues moving). Never stall for 15+ hours waiting for "one more fix."

## 2. Parametric 13+1 Camera Rig

Auto-scale camera distance and target coordinates from `(L, W, H, wheelbase)` in `CAR_FACT_SHEET.md` so every car gets a consistent, repeatable verification battery:
1. `cam_front_34` — hero front 3/4 (studio floor reflection, front aero, wheel, DRLs).
2. `cam_rear_34` — hero rear 3/4 (wing/spoiler, exhausts, diffuser, taillights).
3. `cam_side` — long-lens (`135 mm` equiv) side profile matched to orthographic blueprint.
4. `cam_front` — low straight-on front (`85 mm`, symmetry & fascia check).
5. `cam_rear` — straight rear (mesh, exhaust height, diffuser strakes).
6. `cam_top` — overhead plan view (roofline, louvers, symmetry).
7. `cam_doors_open` — front 3/4 with doors raised/opened (hinges, struts, sills, cabin peek).
8. `cam_macro_paint` — 1:1 close-up on primary fender crease, paint flake, and carbon/trim weave.
9. `cam_wheel` — wheel spoke depth, hub/lugs, tire sidewall lettering/tread, rotor & caliper.
10. `cam_engine` — open engine bay / frunk onto power unit, braces, manifolds, dampers.
11. `cam_cockpit` — open driver door into cabin (seats, console, steering wheel, trim).
12. `cam_xray` — translucent cutaway / "See inside" view of monocoque/chassis, drivetrain, and suspension.
13. `cam_driver` — driver's-eye POV with cabin lamps on (wheel, cluster, center console).
14. `cam_random_N` — newly sampled unobstructed orbit pose every round (anti-overfit).

## 3. Integer-Only 1–10 Rubric & Code-Enforced Ceilings

Reject fractional scores (`6.5`, `7.5`) programmatically. List **defects first, score second** in structured JSON (`camera`, `crop_bbox`, `severity`, `layer`, `description`):
- **`critical` → hard ceiling `5`:** wrong car silhouette/proportions, missing/misplaced signature part, floating panel/wheel, severe shader/depth corruption, or toy-like surface across a full panel.
- **`major` → hard ceiling `6`:** obvious CG tell without zooming (soft creases, wavy reflections, missing shutlines, flat paint/fake carbon weave, broken floor reflection, crude interior/engine).
- **`>= 3 minor` → hard ceiling `7` (`<= 2 minor` required for `8`):** subtle flaws needing close 1:1 inspection.
- **`8` = passes as a real studio photograph at first glance; `9–10` = photorealistic under close inspection.**

Enforce mechanically in `check_verdict.py`:
- Recompute `min(raw_score, ceiling)` in code, reject non-integers, verify `pack_id` / manifest SHA, and reject duplicate MD5 verdicts across rounds (**never regex-scrape conversation `.jsonl` transcripts**).
- Aggregate per camera as `floor(mean(family_scores))`, then take the **`min` across cameras** (never hide one broken view inside a 12-camera average); flag `|family_A - family_B| >= 2` as disputed.

## 4. Blind Judge Isolation, Calibration & Intent Governance

- **Cross-family by default:** pair at least two distinct model families in fresh zero-history sessions outside the repo (with private per-judge `scratch/`). When a harness forces in-repo subagents, gate every repo `SessionStart` hook to emit nothing for judges and store answer keys outside the checkout.
- **Pairwise blind A/B decides keep/revert:** absolute rubric scores carry `±0.5` calibration noise; advance `best` only on a randomized pairwise blind A/B win against `best` (with zero regressions on untouched views). Re-judge any cherry-picked hybrid merge before promoting.
- **Physical two-turn withholding:** never pass prior defect lists in Turn 1 (not even with "read later" prose). Collect blind scores/defects first; only send prior defects in Turn 2 for status attribution with Turn 1 scores frozen.
- **Mandatory calibration auto-void:** mix unseen real `refs/holdout/` photos and `control_mediocre.jpg` blindly into the pack; **every** model family must independently score real photos `>= 9` and mediocre control `<= 6`, else auto-void the round.
- **Pre-judge gates:** refuse `--draft` captures, refuse mismatched resolution/settling/GPU-driver manifests, and abort if targeted views changed `< 0.05%` of pixels (`pre_gauntlet`).
- **Locked decisions & false-alarm triage:** user-locked choices in `docs/PRODUCT.md` are never faults; include neutral `STATES` captions explaining intentionally opened/removed parts or regional specs; verify single-critic or unchanged-view complaints against `refs/engineering/` before dispatching a fixer. When a locked global aesthetic (e.g. custom studio light rig) differs from lookdev refs, run **controlled-environment A/B** (matching neutral lighting on both builds) separately from shipped-environment absolute scores.
- **Beat viewer downscaling & dark transitions:** size comparison crops `<= 1800–2000 px` at 1:1–3× zoom so agent image viewers never blur fine seams; inspect dark fades/disocclusions via exposure-boosted (`3×–8×`) frame-stepped crops.

## 5. Pre-Merge Wide-Blast-Radius Guard & `T1→T4` Anti-Plateau Ladder

- **4-camera pre-merge guard:** any branch changing global lighting, paint, glass, or `>= 4` cameras must pass a full-size side-by-side check on 4 hero views (`front_34`, `front`, `side`, `doors_open`) against `best` before merging to `main`.
- **Canonical Repeat-Faults Ledger (`docs/EXPERIMENTS.md`):** track every repeating defect under one stable ID (`F1..Fn`) with a **script-checked attempt counter** and stamp its tier into each fixer brief:
  - **`T1`:** surgical single-layer fix (`<= 2` defects per root cause; no shotgun passes).
  - **`T2`:** bare-substrate/AOV diagnosis + quantitative delta vs `refs/engineering/` + isolated `< 10 s` 1:1 macro bench proof before full-car capture. If a material or light looks fake and the cause is unclear, make a look target first ([`look-targets.md`](look-targets.md)).
  - **`T3`:** **scalar/parameter tweaks forbidden** — diff-verified structural/representation upgrade proven on an isolated bench.
  - **`T4`:** hard stop (`PLATEAU-CAPPED`) with root-cause evidence; move to the next bottleneck.
- **Structural walls:** dispatch 2 independent cross-family researchers with falsification-first rules (*"nothing holds up"* is a valid win) and gate major optimizations on an admitted ROI bar (e.g. `>= 1.3×` speedup) before implementing.
