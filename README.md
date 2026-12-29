# REA-Car: reverse engineer any car

An agent skill that builds a real car from code and puts it into the browser: WebGPU picture, WebAssembly geometry, synthesized engine sound. No downloaded 3D models, no textures, no AI-generated 3D assets.

[![A green Lamborghini Aventador SVJ computed in the browser](images/aventador.jpg)](https://lambo.qwinty.my)

**The car it comes from: [live](https://lambo.qwinty.my) · [source](https://github.com/Qwinty/aventador-svj-webgpu)**

The skill is the workflow behind that Lamborghini Aventador SVJ, written down so that an agent can repeat it with another car. It covers the order of the work, the checks, and the traps that cost the most time.

## Install

Clone it into the skills folder of your agent. For Claude Code:

```sh
git clone https://github.com/Qwinty/rea-car ~/.claude/skills/rea-car
```

Other agents that read `SKILL.md` have a folder of their own, for example `~/.agents/skills/rea-car`.

Then name a car. The skill never starts by itself:

```text
/rea-car 1987 Ferrari F40 (Euro spec, Rosso Corsa)
```

Some agents write `$rea-car` instead of `/rea-car`.

It works on one computer with a graphics card and needs no cloud account. Rented machines (`ssh`, `vast`, `runpod`) are optional.

## How a car comes together

```mermaid
flowchart LR
    P0["0 · Facts<br/>dimensions, trim, photographs"] --> P1["1 · Shape<br/>geometry, linter, clay preview"]
    P1 --> P2["2 · Picture<br/>path tracer and real time"]
    P1 --> P3["3 · Sound<br/>engine, exhaust, hall"]
    P2 --> P4["4 · Judges<br/>blind A/B rounds"]
    P4 -- "faults" --> P1
    P3 --> P5["5 · Final checks"]
    P4 --> P5
```

It plans two talks with you: at the start, to fix trim, paint and scope, and once the whole car stands, to choose light and page design.

### Shape before paint

The geometry can be seen in seconds without a graphics card. Clay shows the proportions, colours show the parts, and zebra stripes show how the surfaces bend. A linter with 19 rules looks for holes, collisions and parts that touch nothing.

| Clay | Parts | Zebra |
|---|---|---|
| ![The car in plain grey clay](images/clay.jpg) | ![The car with its parts in different colours](images/part.jpg) | ![The car covered in black and white reflected stripes](images/zebra.jpg) |

### Then round after round

Judges from two model families compare each version with the best one so far, without knowing which is which. Photographs of the real car are mixed in to check the judges.

| An early build | A late one |
|---|---|
| ![Early see-through view: a green glass shell with little inside](images/inside-early.jpg) | ![Late see-through view: suspension, tub, V12 and gearbox](images/inside-late.jpg) |

### When something looks fake

A render of the car is turned into a photograph by an image generator, with the same camera and the same shapes. Next to each other, the two show what is missing. The generated picture is only a reference: it never ships, and it never decides a shape.

| Our render | Generated reference | Our render, after |
|---|---|---|
| ![Exhaust pipes in even bright orange, like plastic](images/look-render.jpg) | ![The same pipes in cherry red, dark and stained near the flange](images/look-target.jpg) | ![The new render: cherry red pipes, dark and stained near the flange](images/look-after.jpg) |

### Sound without samples

The firing order, the pipes and the hall are computed, then measured against recordings of the real car.

![The Aventador page with the engine running and its telemetry panel open](images/page.jpg)

## What is inside

| File | Phase | What it holds |
|---|---|---|
| [`SKILL.md`](SKILL.md) | all | The phases, what ends each of them, and how the agent keeps its state |
| [`fact-sheet-and-refs.md`](references/fact-sheet-and-refs.md) | 0 | Fact sheet, exact trim and market, measuring from video frames, keeping references apart |
| [`car-architecture-and-lint.md`](references/car-architecture-and-lint.md) | 1 | Coordinates, who builds which zone, clay preview, the linter rules |
| [`webgpu-and-mobile.md`](references/webgpu-and-mobile.md) | 2 | One material model for both renderers, the browser's limit for stored shaders, traps on phones |
| [`look-targets.md`](references/look-targets.md) | 2, 4 | Reference pictures from your own renders: how to ask for them, what to trust, how to measure against them |
| [`engine-audio-dsp.md`](references/engine-audio-dsp.md) | 3 | V12, V10, V8, flat-six, rotary, turbo and electric; sound checks; a mixer to find a bad layer |
| [`automotive-gauntlet.md`](references/automotive-gauntlet.md) | 4 | Cameras, scoring rules, blind comparison, what to do when the score stops rising |
| [`compute-backends.md`](references/compute-backends.md) | optional | Sharing one graphics card, quiet benchmarks, rented machines |

## What to expect

- It is a long job: the Aventador took several days with many agents working in parallel.
- The usual goals are 8 of 10 for path-traced pictures and 7 in real time. In its last judged round the Aventador got 6 on every view in both renderers, except the path-traced wheel with 7.
- The workflow comes from one car. Other cars and engines are described, but not proven.

## License

[MIT](LICENSE). The Aventador is a fan project, not affiliated with Lamborghini.
