# Optional Compute Backends, Resource Brokering & Quiet Benchmarks

`$rea-car` is **local-first**: one local workstation GPU + CPU is the default and requires zero cloud accounts. Enable multi-worker brokering or optional remote cloud GPUs/CPUs only when parallel builders saturate local hardware.

## 1. Local Broker & Pooled Build Slots (`local` default)

- **Serialized GPU queue:** never run 2+ headless WebGPU browsers or heavy bakes concurrently on a single 6–8 GB laptop GPU. Use an **OS-held file lock** (on Windows lock a high byte offset such as `1 << 20` so status readers never block) and bind child process trees to a Windows Job Object (`KILL_ON_JOB_CLOSE`) or Unix process group (`killpg`). Kill Chromium's main process *first* and await `--type=gpu-process` exit before unlocking.
- **Fair scheduling & staging:** grant short interactive previews (`<= 60 s`) a bounded head-start (`300 s` rank boost) and let long multi-camera runs step aside cooperatively between shots. Snapshot `web/dist` into memory at submission so writers can keep editing while queued, tag fast previews `--draft` (rejected by grading gates), and make long multi-frame captures resumable.
- **Pooled build slots (multi-worktree Rust/WASM):** never point parallel worktrees at one raw `CARGO_TARGET_DIR` (causes silent stale workspace builds) or create `N` unbounded target directories (disk exhaustion). Lease a fixed pool of `6–8` target slots; on checkout switch, unlink the owner marker first, wipe workspace-crate `.fingerprint/*` entries (retaining third-party deps), and avoid compile-time absolute checkout paths (`env!("CARGO_MANIFEST_DIR")`) in cached binaries.
- **Safe worktree & cache cleanup:** audit caches for live processes, worktree links, and foreign files first; stage cache deletion via `trash-*` rename until after the next green check; salvage ignored `artifacts/` before removing worktrees with literal paths (never `--force`, which risks following Windows junctions).

## 2. Quiet-Machine Benchmarking (Local Reference Hardware Only)

Always run FPS, frame-time, and load-time benchmarks on the target local reference hardware — **never on rented cloud GPUs**.
- **Broker-coordinated quiet window:** forbid per-worker exclusive benchmarks during multi-worker fan-out; batch candidates into one coordinator-owned quiet window. Wait for quiet *off-lock*, then acquire the GPU lock and publish an atomic PID+`create_time`-verified `quiet.flag` pausing local builds (`exit 75`), releasing immediately if noise spikes.
- **Run validity:** run `3×` interleaved `A1 / B / A2` with an explicit `A1`-vs-`A2` drift gate (`<= 3%`), complete lazy/background warmup (e.g. BVH tree optimization) symmetrically on every build, report `p50`/`p95`/`p99` plus a hard single-frame freeze fail (`> 200 ms`), invalidate on sustained `> 10%` GPU clock drop (not noisy driver thermal flags), print offending background host processes (cloud sync, AV, windowless apps), and keep a single browser tab open. Generate summary tables programmatically from raw JSONL logs.

## 3. Optional Pluggable Remote Compute Backends (`ssh` | `vast` | `runpod`)

When offloading heavy multi-camera captures or parallel `cargo test` builds, keep the orchestrator provider-agnostic behind a tiny 5-method `ComputeBackend` interface:

```text
provision(spec)       -> { id, host, port, gpu_name, driver_version, hourly_usd }
ssh_endpoint(id)      -> (host, port, ssh_opts)
install_guard(id)     -> in-container idle_s + life_s self-destruct watchdog
spend_status()        -> { spent_usd, remaining_usd, active_ids }
destroy(id)           -> verify absent via provider list API
```

| Backend | Role & Provisioning Notes | Self-Destruct & Billing Guard |
| --- | --- | --- |
| **`local` (default)** | Zero external setup; runs everything on local GPU/CPU via local broker | No external billing |
| **`ssh` (bring-your-own box)** | Any remote Linux GPU/CPU host reachable over SSH | Run idle process reaper (`killpg` on SSH stdin EOF) |
| **`vast` (Vast.ai CLI, optional)** | Two-box split: cheap high-core CPU box (`dph <= 0.15`, `>= 16` threads) + GPU box (`verified=true`, `inet_*_cost <= 0.03`, pinned NVIDIA driver branch) | Inject in-container watchdog using Vast's `CONTAINER_ID` + `CONTAINER_API_KEY` (`DELETE /api/v0/instances/<id>/`); bound `life_s` by `min(cap_left, account_credit)` and destroy `exited` boxes immediately (storage keeps billing) |
| **`runpod` (RunPod API/CLI, optional)** | On-demand or Spot GPU Pod (`NVIDIA_DRIVER_CAPABILITIES=all`, persistent SSH key, `runpodctl` / GraphQL API) | Inject in-container idle + max-life watchdog calling Pod stop/terminate API with a pod-scoped token (or hard pod TTL); verify zero stopped pods remain (stopped volumes still bill) |

### Universal Untrusted-Host & Hybrid Offload Rules (All Cloud Providers)

1. **Single-source spend cap:** store the budget ceiling in one machine-read config file; whenever adding a box or raising the cap, push updated `life_s` to all live instances immediately.
2. **Untrusted-host allowlist:** stream allowlisted `tar.gz` archives over SSH (blocking symlinks outside repo root and scanning bytes for secrets/keys). Never upload `refs/`, `docs/`, `.git/`, or `.env`. Split private-fixture tests locally while offloading pure source tests.
3. **Mechanical split-routing guards:** remote capture wrappers statically refuse timing/benchmark APIs (`MEASURES_TIME = False` opt-out for non-timing scripts), block runtime reads of private folders (`sys.addaudithook`), and exit with a distinct code (e.g. `69`) on remote failure rather than silently falling back to contend with the local GPU.
4. **GPU/driver pixel parity:** visual pixels can differ `1–5%` across GPU families or driver branches. Compare A/B visual pairs only on the **same GPU family and driver branch**, recording both in every manifest.
5. **Container & Windows SSH traps:** pass `NVIDIA_DRIVER_CAPABILITIES=all` and `--disable-dev-shm-usage --use-angle=vulkan --disable-vulkan-surface` for headless Linux WebGPU; size concurrency from `/sys/fs/cgroup/{cpu.max,memory.max}` (not `/proc/meminfo`); on Windows invoke Git's `ssh.exe` instead of System32 OpenSSH for piped tar/JSON streams; use failure cooldowns (3 failures → 120 s rest → 600 s give-up) so a brief local internet blip never wipes healthy boxes; tie remote process groups to SSH stdin EOF (`killpg`) and verify `0` active instances at the provider on teardown.
