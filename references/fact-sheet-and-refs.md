# Phase 0 — Engineering Fact Sheet & Reference Quarantine

Wrong assumptions on Day 0 compound into days of wasted geometry work. Verify every dimension and mechanical component from real stock photographs and video before coding.

## 1. Lock the Exact Vehicle Variant

Before collecting references, lock all five variant axes in `docs/PRODUCT.md`:
1. **Exact year, model, trim & body style** (e.g. Coupe vs Roadster/Spyder, Facelift vs Pre-facelift, Track pack vs Base — wheelbase/greenhouse may match while bumpers, fenders, and aero differ by 50–200 mm).
2. **Regional market spec** (e.g. EU clear vs NA amber side markers, plate recess size, headlight washers, reflector placement).
3. **Steering side** (`LHD` vs `RHD`).
4. **Hero finish** (exterior paint code + metallic/matte finish, wheel design/finish, caliper color, interior upholstery + stitch color).
5. **Stock OEM rule:** reject aftermarket body kits, lowering springs, custom wheels, and modified exhausts from geometry references.

## 2. Mandatory `docs/CAR_FACT_SHEET.md` Schema

Every section must carry verified numbers mapped directly into the car's coordinate system (`+X left, +Y up, +Z forward`, ground `Y = 0`):

- **Exterior envelope & stance:** overall length, wheelbase (`front/rear axle Z`), front/rear overhangs, width (excl. and incl. mirrors), roof height, front/rear track (`hub X`), ground clearance (+ nose-lift delta if fitted), dry/kerb weight, weight distribution, chassis structure (monocoque / spaceframe / unibody).
- **Wheels, tires & brakes:** OEM wheel spoke count, center-lock vs 5-lug, front/rear rim width & diameter (`J × inch`, offset `ET`), front/rear tire sizes (`width/aspect R-dia` → unloaded radius & loaded hub height `Y`), rotor diameters/thicknesses, drilling/slotting, caliper piston count & mounting clock position (`leading` vs `trailing`), separate parking-brake caliper if present.
- **Powertrain & visible engine bay:** engine code, cylinder count, bank angle, aspiration (NA / twin-turbo / supercharged / hybrid / EV), displacement, bore × stroke, firing order, idle/redline/cutoff RPM, peak power/torque RPM, exhaust manifold layout, catalytic/silencer/tailpipe routing and exit count/height, visible plenum/brace/coilover styling.
- **Transmission, drivetrain & suspension:** gearbox type (DCT / automated single-clutch / manual / single-speed EV), longitudinal placement (ahead of vs behind engine), gear & final-drive ratios, AWD/RWD/FWD layout, suspension architecture (double wishbone / MacPherson / multi-link / horizontal inboard pushrod), rear-axle steering angle if fitted.
- **Active aerodynamics & articulated openings:** splitter/diffuser flaps, active wing/pylon geometry, door hinge type & opening angle (conventional / scissor / dihedral / gullwing + gas struts), hood/frunk/engine-deck hinge or lift-off kinematics.
- **Lighting & cockpit:** headlight DRL signature & projector layout, taillight geometry, instrument cluster layout (analog dials vs TFT tach/gear display), signature switches/shifter/start button, seat shell & bolstering.

## 3. High-Resolution Video Extraction & Photogrammetry (Before Modeling)

Written press sheets frequently misstate hidden hardware (damper brands/colors, intake finishes, underbody layouts, exact engine-bay or steering-column offsets).

- **Extract 4K walkaround, underside, engine-bay, and POV interior frames** using standard tools (`yt-dlp` + `ffmpeg` scene/interval sampling) from verified stock cars.
- **Photogrammetry cross-check:** align orthographic blueprints AND telephoto side/front/rear/top photographs (`>= 85–135 mm` equivalent lens to minimize perspective distortion) to verify:
  - Engine-bay longitudinal Z placement, plenum height, and suspension-damper positions (catches 10–20 cm spec-sheet errors early).
  - Cabin steering-wheel, instrument-hood, seat-bolster, and pedal coordinates (catches 8–15 cm interior placement errors early).
- **Flag reference gaps honestly:** for rare or concept cars lacking underside/engine/interior footage, mark those zones explicitly as `speculative-oem-derived` in the fact sheet rather than inventing silently.

## 4. Strict Reference Quarantine

Never mix geometry references with mood/lighting references:

| Folder | Allowed Contents | Permitted Use |
| --- | --- | --- |
| `refs/engineering/` | Orthographic blueprints, stock OEM photos, workshop/parts exploded diagrams, extracted 4K stock walkaround frames, verified stock audio recordings | **Sole authority** for dimensions, silhouettes, clearances, mechanical routing, and audio ground truth |
| `refs/lookdev/` | Studio lighting photographs, material close-ups, optional synthetic lookdev targets | Lighting mood, reflection falloff, paint flake/weave feel **only** — **never** measure geometry, proportions, or regional trim from lookdev images |
| `refs/holdout/` | Unseen stock photographs (matching key camera angles) + 1 early mediocre clay/basic render (`control_mediocre.jpg`) | Reserved exclusively for blind judge calibration — never inspected by geometry builders |

Synthetic look targets made from your own renders: how to ask for, check and use them is in [`look-targets.md`](look-targets.md).

For audio references in `refs/audio/`, verify the exact driving regime before trusting a clip (e.g., confirm a rev-limiter recording is a **held pedal** on cutoff, not a driver pumping the throttle).
