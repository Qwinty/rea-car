# Look Targets From Your Own Renders

Read this in Phase 2 when a material, light or effect looks fake and nobody can name what is missing, and in Phase 4 from tier `T2` on.

A **look target** is a generated picture of your own scene as it should look. It has the same camera and the same shapes as your render, so the two can be laid side by side and measured patch by patch. A found photograph cannot give that.

| Our render | Look target made from it | Our render after the change |
| --- | --- | --- |
| ![Exhaust pipes in even bright orange, like plastic](../images/look-render.jpg) | ![The same pipes in cherry red, dark and stained near the flange](../images/look-target.jpg) | ![The new render: cherry red pipes, dark and stained near the flange](../images/look-after.jpg) |

Exhaust headers at about 780 °C. The target shows three gaps at once: the pipe has to be dark at the flange, the heat needs a gradient, and the colour is cherry red, not orange. It also invented things: the hollow hose end and the bronze flanges are not to be followed. The third picture closes those gaps with a temperature that varies along the pipe, and keeps our own hose end and flanges. The target's soft sheen over the glow is still missing.

Loop: **render → look target → gap list → change in code → same camera again**.

Any image generator that accepts an input picture will do. Targets are references only: they live in `refs/lookdev/`, never ship, and never become textures or geometry.

## Pick the kind

| Kind | Start from | Use when |
| --- | --- | --- |
| **Whole frame** | your render, full frame | light, exposure, contrast, how materials separate from each other |
| **Close-up** | an enlarged crop of your render | one part looks like plastic: grain, wear, seams, gradients on that exact shape |
| **Material macro** | text only | the structure of one substance (leather, suede, oxide, ice), free of your own mistakes |
| **Effect** | your render plus one added thing | smoke, headlight glow, wet floor: agree on the amount before building it |
| **Variants** | the same render, one variable changed | the user has to choose a look: 3 to 6 on one sheet |
| **Storyboard** | your render, then the approved target | the moments of a transition, before animating it |

Image-to-image keeps the composition but inherits your errors. Text-to-image is free of them but matches no camera. For a material that looks wrong, make both: the macro says what the substance is, the close-up how it sits on your part.

## 1. Render the input

Take the cleanest render of the present state, at the camera where the fault shows and in the state in question (hot, open, wet). For a close-up, crop to the part and enlarge. Send only your own renders: `refs/holdout/` and photographs of others stay local.

## 2. Ask for it

Four parts, in this order:

1. **What it is:** "a raw 3D render of …; turn it into a photograph".
2. **What stays:** camera, framing, every shape and part, lettering, **and the background, floor and exposure**. What is not named drifts: an unnamed black studio floor came back as concrete.
3. **What changes:** only the materials or light in question, as physical facts: substance, temperature, thickness in mm, where it is strong and where it fades, what stays visible through it.
4. **What to avoid:** the cliché this subject attracts (neon glow, bloom, blotches, added parts).

Get the facts from physics or photographs of the real car first. The generator paints what it is told: a wrong temperature gives a convincing wrong picture.

## 3. Check it before anyone uses it

Lay render and target side by side and sort every difference:

- **Asked for** → keep.
- **Invented** (moved or added parts, changed lettering, another floor, brighter exposure) → write it down as not to be followed. If it covers the part in question, make the picture again.
- **Doubtful** → a photograph in `refs/engineering/` decides.

**Trust it for** colour, brightness relations, sheen, grain, wear, softness of light, amount of an effect.
**Never for** shape, dimensions, construction, part count, lettering or physical values.

**Done when** each difference is in one of the three groups, and the picture lies in `refs/lookdev/generated/` with its prompt, its input render and the list of what not to follow.

## 4. Turn it into work

- **Gap list:** at most five visible differences, largest first, each as a cause in the renderer ("one temperature for the whole pipe"), not as a wish ("more realistic").
- **Measure:** same camera means same pixel. Compare brightness and colour of matching patches, and ratios between materials (suede to leather, lit to shade). If the exposure drifted, follow ratios, not absolute levels. A close-up at another scale gives a direction, not a number.
- **Change one cause at a time**, first on the isolated close-up, then in the whole frame.
- **Render the same camera again** and lay out target, before and after on one sheet.
- **Out of reach** (over the frame budget, against physics, against a locked choice) → drop that trait and record it in `docs/EXPERIMENTS.md`. The target is a direction, not a contract.

**Done when** the listed gaps are closed or dropped with a reason, and the sheet has been looked at in full size.

Make a new target from the new render only when the old one no longer shows a difference that matters. Renders that follow targets made from renders drift towards the generator's taste, so go back to photographs in between.

## Limits

- Never show targets to the blind judges, and never use them for calibration: only photographs of the real car are ground truth.
- When the user approves a target, note in `docs/PRODUCT.md` **what** was approved (amount of smoke, colour of ice), not just the file.
- A brief for another agent carries the picture, the input render beside it, and the list of what not to follow.

## What it did on the Aventador

| Case | Result |
| --- | --- |
| Cabin turned into photographs, plus four material macros | showed that suede, leather and plastic had nearly the same brightness; matched patch by patch |
| Headlights and exhaust vapour added to a render | the amount was agreed before a line was written |
| Winter mode: variants, floor, storyboard | the look was chosen on pictures; ice that came out flat was later repaired against the approved one |
| Door card from text only | wrong construction: shapes come from photographs |
| Studded tyres from a target | fine in the picture, bad in the scene: removed |
