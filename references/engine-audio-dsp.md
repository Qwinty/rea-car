# Phase 3 — Generalized Powertrain Audio DSP & Binaural Hall Gates

Synthesize the car's mechanical, combustion/electric, intake, exhaust, and cabin/hall acoustics procedurally (48 kHz) from `docs/CAR_FACT_SHEET.md`.

## 1. Powertrain Harmonic Architecture (Generalized Beyond V12)

Derive primary firing orders (`order = frequency / (RPM / 60)`) directly from the verified engine architecture:

| Powertrain | Primary Firing Orders | Secondary / Character Signatures |
| --- | --- | --- |
| **60° / 180° Even-Fire V12** | `6×, 12×, 18×` (3× bank fundamental) | High-pitched F1 scream at `8,000+ rpm`, smooth velvety idle |
| **Even/Odd-Fire V10** | `5×, 10×, 15×` (`+ 2.5×, 7.5×` on odd-fire 90° V10) | Distinctive odd-harmonic wail |
| **Flat-Plane V8** | `4×, 8×, 12×` | Crisp high-rev bark, symmetric bank pulses |
| **Cross-Plane V8** | `4×, 8×` + strong **`2×, 3.5×, 4.5×`** burble | Uneven bank firing (`90°-270°` pairs) creating low-end lope |
| **Flat-6 / Inline-6** | `3×, 6×, 9×` | Balanced 3rd-order howl, metallic upper-mid induction |
| **Inline-5** | `2.5×, 5×, 7.5×` | Iconic half-order warble |
| **Inline-4 / Flat-4** | `2×, 4×, 6×` (`+ 1.5×/2.5×` on unequal-length Boxer) | Coarse 2nd-order mechanical buzz |
| **Rotary (2/3-rotor)** | `2×/3×, 4×/6×` | High-RPM turbine-like narrowband harmonic stack |
| **Turbo / Supercharged** | Base ICE orders + **compressor whine / wastegate flutter / blow-off** | Exhaust damping at low-mid load + boost-coupled high-frequency whistle |
| **Performance EV** | **Inverter switching harmonics + gear-mesh orders + tire/wind roar** | Velocity- and torque-coupled tonal whine, zero combustion pulse |

## 2. Five Standardized 48 kHz 16-bit PCM Verification Clips

Render 5 canonical clips + per-clip RPM/event JSON sidecars (`{"rpm": [[t, rpm], ...], "events": [...]}`) plus an auxiliary Comfort/Quiet-mode pull for valve comparison:
1. `idle.wav` — warm idle with organic cycle-to-cycle variance (no static synth loop).
2. `cold_start.wav` — starter crank → ignition flare → fast-idle settle.
3. `free_rev_blips.wav` — neutral throttle blips toward redline + overrun pops/crackles (if stock car has them).
4. `dyno_pull.wav` — full-load WOT sweep from `~2,500 rpm` to redline (plus `aux_dyno_pull_quiet.wav` for exhaust-valve spectral comparison).
5. `track_shifts.wav` — WOT upshifts (exact gearbox shift duration: e.g. 50 ms single-clutch torque-cut bark vs seamless DCT ignition-cut pop vs manual lift/clutch) + rev-matched downshift blips.
- **Format rule:** always export **16-bit PCM WAV** for human/chat review (24-bit WAVs silently fail inline playback in several chat clients).

## 3. Automated Acoustic Gate (`check_audio`)

Verify against real recordings in `refs/audio/` before any human or blind listening pass:
- **Zero NaNs / zero digital clipping** (`peak < 0.99`).
- **RPM-tracked firing-order prominence:** primary firing orders rise cleanly above the local spectral floor across the sweep.
- **Sub-order propeller drone check:** verify low sub-orders (e.g. `0.5×–1.5×`) sit `-6 to -27 dB` below the strongest firing order at steady revs (when a sub-order dominates, the engine sounds like a propeller).
- **Autocorrelation loop detector:** maximum normalized autocorrelation over `0.25–3.0 s` lags must stay **`< 0.98`** (catches audible repeating wavetable/noise loops).
- **Drive-mode exhaust valve tilt:** `Track/Sport` pull exhibits measurably brighter third-octave spectral tilt (`250–8,000 Hz`) than `Comfort/Quiet` pull.
- **Rev-limiter physics (when applicable):** measure cuts/sec, mean RPM drop per cut, timing unevenness, and dB dip against verified **held-pedal** recordings (never calibrate against a driver pumping the throttle).

## 4. Universal Human Binaural & Hall Acoustics Gate (`check_space`)

When rendering spatialized exterior/interior audio through a head/hall model, gate against published psychoacoustic ranges:
- **ITD (Interaural Time Difference @ 90°):** `0.60–0.76 ms` (high-freq), RMS vs Woodworth formula `< 0.06 ms`, Kuhn low/high-freq ratio `1.05–1.55`.
- **ILD (Interaural Level Difference @ 90°):** matches human broadside ranges (`250 Hz: 2±2.5 dB` up to `8 kHz: 18±6 dB`); near-field `250 Hz` (`0.25 m`) `5–14 dB`, far-field (`4 m`) `< 3.5 dB`.
- **Pinna front/back & elevation cues:** front-over-back `3–12 kHz` `4–14 dB`; Blauert rear band `0.7–1.3 kHz` `-6..-1.5 dB`; concha notch `6.5–9 kHz` climbing `> 200 Hz` per `20°` elevation; bass (`63–125 Hz`) head-rotation swing `< 1 dB`.
- **Loudspeaker bypass:** when loudspeaker mode is active, ear delay `< 0.02 ms` and octave tone swing `< 2.5 dB` (no headphone HRTF stacked onto speakers).

## 5. Human-Ear Localization & Blind Audio Judging

- **Dual audio pairs for blind A/B:** supply **both** loudness-matched clips (pure timbre comparison, removing `+2 dB` loudness bias) **and** as-played clips (preserving dynamic range between idle, blip, and WOT).
- **Modality honesty:** require `"heard": true|false` in automated judge verdicts — fail closed if a model lacks native audio input rather than letting it guess from spectrogram images.
- **Fast human localization:** when an audio flaw defies verbal description (e.g. harsh hiss or unnatural resonance), build a **throwaway 1-file interactive HTML layer-mute mixer** so the listener can solo/mute combustion, intake, exhaust gas hiss, mechanical valvetrain, and room reflections in seconds — then fix the underlying physical law rather than shipping diagnostic gain hacks.
- **Silent drift bisection:** if engine tone silently degrades across merges, render a chronological milestone strip of 4–6 historical commits identically to pinpoint the regressing commit.
