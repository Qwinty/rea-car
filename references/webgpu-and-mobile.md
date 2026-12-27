# Phase 2 — Dual-Renderer WebGPU Engine & Mobile Hardware Traps

## 1. Dual-Renderer Architecture (Differential Oracle)

- **Shared BSDF / material module:** write one `bsdf_materials.wgsl` (metallic flake clearcoat, 2×2 anisotropic twill carbon, cross-drilled carbon-ceramic/iron rotors, tire rubber, Alcantara velvet, glass, emissive DRLs/taillights) consumed by **both**:
  1. **Compute Path Tracer (ground-truth oracle):** slow, physically accurate multi-bounce reference for high-bar stills (**G4–G6**) and exact numeric debugging of the real-time renderer.
  2. **Real-Time Rasterizer (+ optional BVH ray queries):** interactive 30–60 FPS experience.
- **Differential debugging:** when real-time shading looks wrong on a panel, compare its linear RGB directly against the path tracer on the exact same camera and lighting rather than eyeballing shader knobs.
- **Reversed-Z depth (`depth32float`):** prevents far-plane z-fighting across multi-meter car exteriors and millimeter interior trim.
- **Temporal stability (TAA) & shimmer:**
  - Verify reprojection on a **moving path** with `jitter_t != jitter_{t-1}` using a linear ramp in a float target before tonemapping; bundle cross-frame history in one typed record (`History { texture, jitter, view_proj, resolution, valid }`).
  - Gate frame-to-frame shimmer with a **localized spatial-tile second temporal difference** (`|I[t+1] - 2*I[t] + I[t-1]|` across `120×120` tiles) so whole-frame averaging never hides a blinking caliper, grille mesh, or rim highlight.
  - Report metrics in two columns — **neutral** (sharpening/clamps disabled) and **shipped** — blocking landing on any neutral regression.

## 2. Hard Shader-Store & Pipeline Cache Cliffs

- **Desktop Chromium `DawnWebGPUCache` cliff (`6.29 MB`):** once total compiled WGSL pipeline blobs exceed ~6.29 MB, Chromium evicts pipelines and repeat visits regress from `~1 s` to `10+ s`.
  - **Enforce a hard `<= 5.3 MB` ceiling** in automated verify gates (measuring the actual cache store or serialized pipeline footprint).
  - Track remaining headroom globally across concurrent branches; once headroom drops below `100 KB`, switch shader branches to budget-neutral (`delta <= 0`) and re-measure on `main` after each merge.
- **Cold-boot benchmarking trap:** a fresh browser profile does **not** clear OS/GPU driver shader caches. Perturb a harmless shader constant per cold-bench round when measuring true first-visit compile time.
- **Android mobile browser LRU shader cache:** mobile Chromium/Brave browsers often retain only **~6 of 40** ~100 KB shaders across restarts (LRU eviction), forcing near-full recompilation on every visit. Keep mobile shaders compact and minimize pipeline permutations.

## 3. Capability-Gated Desktop vs Mobile / Weak-GPU Split

Never sniff User-Agent strings. Probe real WebGPU adapter limits (`maxStorageBufferBindingSize`, `maxStorageBuffersPerShaderStage`, `primitive-index`, adapter info) at startup to choose between:
- **`big` renderer:** full geometry + ray queries / path tracer on capable desktop GPUs.
- **`small` renderer:** simplified LODs + per-corner baked studio lighting (`~12 bytes/corner`, re-baked per pose in `< 0.6 s`) for mobile GPUs (Adreno/Mali) and integrated desktop GPUs.
- **Test default user adapters:** Windows laptops often launch normal browsers on integrated AMD/Intel GPUs rather than discrete RTX GPUs (`powerPreference` can be ignored). Measure both discrete and default integrated paths.

## 4. Battle-Tested Mobile GPU & Browser Traps (Adreno, Mali, iOS Safari)

| Trap | Observed Impact | Proven Fix |
| --- | --- | --- |
| **Shading tiny triangles in-pass on mobile TBDR GPUs** | 4-pixel quad overdraw wastes >50% of fragment time | **Sort pixels by material kind:** write material kind as depth in a cheap visibility pass, then shade each kind with `depthCompare: equal` and zero branching (halved Adreno shading time `9.3 → 4.5 ms`). |
| **Dynamic-indexed local arrays in fragment shaders** | `var arr: array<T, 4>` indexed dynamically spilled registers (`30 ms` on Adreno) | Unroll into 4 named local variables (`→ 3.5 ms`). Never dynamically index local structs or loop over MSAA samples per pixel. |
| **Large constant lookup tables in fragment shaders** | `array<Word, 45>` inside display shader cost `175 ms` even when the loop never ran | Move lookup tables to the **vertex stage** (one quad per glyph/word → `5 ms`). |
| **Redrawing live cabin displays every RPM tick** | Idle RPM micro-jitter redrew full-res gauges every frame (`4–9 FPS` on phone) | Redraw only dirty bounding rects when a needle moves `>= 0.25 texel`, and pre-warm display sizes offscreen to avoid `0.4–0.9 s` sit-down hitches. |
| **Sub-pixel edge sparkle & torn pane reflections** | Round thin tubes sparkled; 12-bit normals tore flat-glass reflections | Widen specular lobe using screen-space normal curvature (`dpdx`/`dpdy`); keep **16-bit normals** on flat glass panes. |
| **Idle-rest deadlock during slow shader compilation** | Stopping draws after N identical frames starved `Dawn` on slow phones, freezing start screens | Never enter idle rest until all startup pipelines and initial interactive states are confirmed ready. |
| **iOS Safari WebGPU premultiplied-alpha corruption** | `copyExternalImageToTexture` corrupted non-color data packed in RGBA alpha | Ship a **runtime capability probe** (upload a 2×2 test RGBA image, read back via `mapAsync`) and fall back to raw typed-array buffers; test locally with a Playwright fault injector when no iPhone is on hand. |
| **iOS Low Power Mode 30 Hz rAF cap** | Adaptive-resolution governor misread 33 ms rAF gaps as a slow GPU and blurred the image | Gate resolution drops on **both** late frame interval AND actual GPU completion (`await device.queue.onSubmittedWorkDone()`). Lock dynamic scale during FPS benchmarks so regressions never hide in blur. |
| **Viewport aspect-ratio clipping** | Desktop 16:9 hid cut-off floors/underbodies visible on tall phone screens (`360×800`) | Run a fast geometric/parametric sweep across mobile portrait, mobile landscape, and desktop aspect ratios. |

## 5. Optional Physical Phone Testing Hygiene

If verifying on a user's physical Android phone over ADB:
- Use an **OS-held lock** (never `mkdir` locks); verify awake, unlocked, allowed foreground app (2-sample `~0.7 s` debounce + system-overlay allowlist), battery `< 45 °C` and `>= 20%`, bursts `<= 2 min`, and yield (`exit 75`) on touch/focus change; never wake, unlock, or change system volume (mute inside the page only).
- Redact the OS status bar on **every** saved raw screenshot and contact sheet; mask third-party foreground package names.
- Emit a 4 s page heartbeat with a 20 s silence alarm, persist results before risky steps, avoid streaming `adb shell screenrecord` (risks unkillable orphan processes — prefer sequential `screencap` with Windows `\r\n→\n` stripping), navigate tabs via `location.replace()` so `window.close()` works, and token-gate command polling so orphan tabs self-close.
- Never report unverified hardware as passing — mark `unverified-on-device` honestly until tested on real silicon.
