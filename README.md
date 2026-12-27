# REA-Car (`$rea-car`)

**Reverse Engineer Anything — Car.** An open-source, harness-agnostic agent skill for procedurally building any real-world automobile from scratch as a live, interactive **WebGPU + WASM + synthesized powertrain-audio** showcase — with **zero downloaded 3D meshes, zero pasted textures, and zero AI-generated 3D assets**.

Distilled from multi-day autonomous WebGPU automotive builds (130+ parallel worker runs, 40+ context compactions, physical mobile GPU testing, and dual-family blind visual gauntlets).

## What's Inside

- [`SKILL.md`](SKILL.md) — End-to-end 6-phase pipeline (`Phase 0` → `Phase 5`), run admission, memory hygiene, and 2 concise human taste checkpoints.
- [`references/fact-sheet-and-refs.md`](references/fact-sheet-and-refs.md) — Factory fact-sheet schema, trim/market locking, 4K video frame photogrammetry, and strict `refs/engineering/` vs `refs/lookdev/` quarantine.
- [`references/car-architecture-and-lint.md`](references/car-architecture-and-lint.md) — Right-handed coordinate ABI, parallel zone split map, 3-second CPU clay previewer, and 19-rule 3D automotive CAD linter (`car-lint`).
- [`references/webgpu-and-mobile.md`](references/webgpu-and-mobile.md) — Shared-BSDF dual-renderer oracle (path tracer + real-time rasterizer), Chromium `<= 5.3 MB` shader-store cliff, and Adreno/Mali/Safari mobile GPU traps.
- [`references/engine-audio-dsp.md`](references/engine-audio-dsp.md) — Generalized powertrain acoustics (V12/V10/V8/Flat-6/I4/rotary/turbo/EV), automated harmonic/limiter/binaural gates, and interactive HTML layer-mute mixer.
- [`references/automotive-gauntlet.md`](references/automotive-gauntlet.md) — `G1–G6` gate cascade, parametric 13+1 camera rig, integer 1–10 blind judge ceilings, randomized A/B vs `best`, and `T1→T4` anti-plateau escalation.
- [`references/compute-backends.md`](references/compute-backends.md) — Local-first GPU/CPU broker + quiet-machine benchmarking + optional pluggable remote offload (`ssh`, `vast`, `runpod`).

## Usage

Install into your agent's skills directory (e.g. `~/.agents/skills/rea-car` or `~/.claude/skills/rea-car`) and invoke explicitly:

```text
$rea-car 1987 Ferrari F40 (Euro spec, Rosso Corsa)
```

Runs **local-first** by default (single workstation GPU + CPU, no cloud accounts needed). Optional remote GPU/CPU offload (`ssh`, `vast`, `runpod`) can be enabled per run via the pluggable `ComputeBackend` contract in `references/compute-backends.md`.

## License

[MIT](LICENSE)
