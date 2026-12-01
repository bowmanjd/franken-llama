# Handoff: deploy upstream llama.cpp v0.9.0 to nitrogen after server-nix flake update

Date: 2026-11-07

## Task overview

The user owns a NixOS flake repo (server-nix) that manages several machines, including `nitrogen`, a workstation that serves local LLMs through a llama.cpp router on port 5349. The user has been evaluating whether the mx-llama.cpp fork (packaged as `-mx` variants in franken-llama) speeds up nitrogen's inference. It does not. Upstream llama.cpp v0.9.0, on a newer toolchain, is substantially faster than the build nitrogen runs today.

The user is now updating all flake inputs in server-nix. They will push, then pull on nitrogen. The next engineer takes over from there:

- Build and switch nitrogen to the new configuration.
- Monitor the service after the switch.
- Fix any bugs that appear, then push, pull, and rebuild as needed.

The user is away (doing yard work) and asked for the work to be carried through without waiting on them. Their earlier instruction was to make the calls and see it through. The user also said earlier that restarting llama-server is fine.

Success criteria, as I understand them:
- nitrogen runs the new llama.cpp build as its llama-server, from the new flake lock.
- `smart` (Qwen3.8-27B UD-Q4_K_M, layer split across CUDA0 and ROCm0, MTP drafting) generates at roughly the benchmarked rate or better (about 38 to 41 tok/s on the standard prompt, against 33.7 for the old build).
- `fast` (Qwen3.5-9B on ROCm0) still serves.
- CUDA0 keeps at least 700 MiB free, measured as total minus used.
- Changes are committed with reasoning in the messages, and pushed.

## Current state

### server-nix (`/home/bowmanjd/devel/server-nix`, branch main)

- The user is running `nix flake update` (or equivalent) across all inputs. This is in progress and not my work. I have not touched the lock.
- My commit `24770e9` (pushed to origin/main) adds a section "llama.cpp Build Comparison (2026-11-07)" to `docs/model-optimization.md` with the benchmark numbers and decisions.
- `nixos/server/llama-server/nitrogen-models.ini` has an uncommitted working-tree change from the user: `reasoning-effort = medium` in `[smart]`. The live file on nitrogen says `low`. The benchmarks used `low`, which is what is currently served. The user's edit has not been committed or resolved. Decide with the user, or leave it and note it in the commit.
- `machines/nitrogen.nix` sets `services.franken-llama` with `acceleration = "dual"`, `nativeCpu = true`, `llguidance = true`, `cudaCapabilities = ["75" "86"]`, `rocmTargets = ["gfx906"]`. It does not set `flavor`, so it defaults to upstream. That is the intended outcome.
- `machines/boron.nix` also enables `services.franken-llama`. A flake update will also rebuild llama.cpp on boron. Check that boron's config still evaluates.
- server-nix's `flake.nix` takes franken-llama as `github:bowmanjd/franken-llama`, with `inputs.nixpkgs.follows = "nixpkgs"`. It tracks franken-llama's `main` branch, not `feat/mx-fork-variants`.

### franken-llama (`/home/bowmanjd/devel/franken-llama`)

- `main` is at `7654a59`. Its default `llamaCppTag` is `v0.9.0`, so the upstream build that was benchmarked is the same derivation that franken-llama main produces.
- Branch `feat/mx-fork-variants` is pushed. It has `5408931` (the mx variants) and `22907e3` (a README note recording the mx results and the CUDA crash). It is not merged. The mx variants are opt-in only.
- Nothing in franken-llama needs to change for this deploy. If the next engineer finds it does, it is on `main`.
- Pre-existing: `nix flake check` fails on both main and the branch with "overlay does not take an argument named 'final'". This is not related to the deploy. Do not let it block anything.

### nitrogen (SSH host `nitrogen`)

- Config checkout: `~/nixos-config`, on branch `main`. When last checked, it was at `715c7be`, several commits behind origin. It also has a `feature/franken-llama` branch at `e003132`. Use `main`, then pull.
- Running system: `/nix/store/fkkh1cf2zya7rqdyakbf1xkffqvmjim4-nixos-system-nitrogen-26.11.20260816.e5bdc4a`, booted from the same store path. nixpkgs is from 2026-08-16. The lock in `~/nixos-config` pins nixpkgs to `34ab990` (2026-08-31), and franken-llama to `c33589c` (2026-08-17). These are the pins as read earlier, and they will change when the new lock is pulled.
- NVIDIA driver loaded now: 595.91.07 (NVRM "Open Kernel Module"). `nvidia-smi` reports CUDA 13.2 support. An earlier evaluation of the server-nix pin at the time gave driver 595.104.02. Changing the driver needs a reboot (or unloading modules with no GPU processes running). Check the new system's driver version before deciding.
- The llama-server user unit runs `llama-server --models-preset %E/llama-cpp/models.ini --host 0.0.0.0 --port 5349 --models-max 4` from the franken-llama package. The live presets are at `~/.config/llama-cpp/models.ini`, which matched the repo file `nixos/server/llama-server/nitrogen-models.ini` when last checked, apart from the `reasoning-effort` line above.
- Live presets: `[*]` has `load-mode = none`, `offline = true`, `jinja = true`, `fa = on`. `[fast]` is ROCM0 only, `c = 131072`, `ctk/ctv = q8_0`, and must not be changed. `[smart]` has `dev = CUDA0,ROCM0`, `ts = 32,33`, `c = 131072`, `spec-type = draft-mtp`, `spec-draft-n-max = 1`, `ctk/ctv = q8_0`, `ub = 2048`, `fit = off`, `ngl = 99`. Other presets (`medium`, `qwen3.6-35b-flash`, `gemma-4-E4B`, `gemma-4-31B`, the embedding models) are defined but not all loaded.
- Benchmark workspace: `~/mx-bench` on nitrogen.
  - `build.sh` and `cfg/`: a git worktree of origin/main with franken-llama overridden to the branch. Remove it with `git -C ~/nixos-config worktree remove ~/mx-bench/cfg` when it is no longer needed.
  - `result-upstream` (v0.9.0) and `result-mx` are the built packages. Upstream is `/nix/store/2szjmmscdq2wyrd8brbsqclci1kzaplr-llama-cpp-blas-dual-native-llguidance-v0.9.0`.
  - `bench.sh` runs one configuration on a temporary router at port 5350, with the live presets and optional extra `[*]` lines. `run-all.sh` stops llama-server and restarts it on exit. `summarize.py` prints medians.
  - `results/` has one directory per run. Each contains `server.log`, the raw JSON, and `vram.txt`.
  - `bench-status` is appended to by the runner. Its "finished" line is stale from earlier runs, so check its timestamps before relying on it.

### Benchmark results (2026-11-07), for comparison after the switch

Each number is the median of the runs unless noted. Two values for a configuration are a first run and a repeat at the end of the session.

- Old live build `b10453` (CUDA 12.9, ROCm 7.2.3): `smart` generation 33.7 tok/s, `smart` prefill about 309 tok/s on a 3.8k-token prompt, `fast` generation 47.6 tok/s, `fast` prefill 613 tok/s. CUDA0 used 11,507 MiB, so 781 MiB free on the doc's measure.
- Upstream v0.9.0 (CUDA 13.4, ROCm 7.2.3): `smart` generation 41.5 and 39.1, `smart` prefill 389 and 379, `fast` generation 52.4 and 48.2, `fast` prefill 705 and 685. CUDA0 used 11,334 MiB, so 954 MiB free.
- mx fork `b11757` with `GGML_CUDA_Q8_1_CACHE=0`: no gain over upstream. `smart` generation 39.9 and 37.8, `fast` generation about 47 to 51. The fork crashes on CUDA with default settings.
- Draft acceptance is 80 to 86% on all builds. Greedy output (temperature 0, seed 1) is byte-identical across `b10453`, `v0.9.0`, and mx without repack.

Drift between repeated runs is about 6%. Differences under 1% are noise, per the project's protocol.

## Important discoveries

- Upgrading llama.cpp is worth more than the fork. v0.9.0 on a newer toolchain beats `b10453` by about 16 to 23% on `smart` generation and 23 to 26% on prefill.
- The mx fork does not help this layer split. Its repack and `LLAMA_ENABLE_MTP_OPT=1` make no measurable difference. The fork's own notes say its tensor-parallel features do not apply to a mixed CUDA and ROCm split, which fits what was measured.
- The mx fork's q8_1 activation cache asserts with `GGML_ASSERT(ptr == pool_addr + pool_used)` in `ggml_cuda_q8_1_cache_acquire` when a model is split across CUDA0 and ROCm0. Setting `GGML_CUDA_Q8_1_CACHE=0` avoids it. This is only relevant if mx is ever deployed.
- The NixOS llama-server build compiles for sm_75 and sm_86 (CUDA) and gfx906 (HIP). A full `llama-cpp-blas-dual-native-llguidance` build took about 1h10m to 1h15m on nitrogen when run with `--max-jobs 1 --cores 4`. Nitrogen's default nix settings (`max-jobs = 4`, `cores = 0`) risk running out of memory during compilation. Nitrogen has 39 GiB of RAM and about 15 GiB free while models are loaded. Consider passing `--max-jobs 1 --cores 4` (or setting them in nix.conf for the switch) if the build is run as part of `nixos-rebuild`. Otherwise be ready for an OOM kill.
- CUDA 13.4 builds run on the 595.91 driver through minor-version compatibility. The benchmark needed no reboot. Only the driver version determines whether a reboot is needed, so check the new system's driver.
- The benchmark's first attempt at `smart` on mx failed to load, and the harness retried for about 2.5 hours. This is fixed in `bench.sh`, but it is a reminder that the warmup loop needs a deadline.
- The CUDA0 headroom rule (700 MiB minimum) is measured as total minus used, the same as the old baseline doc. `nvidia-smi`'s "free" column reads lower because it subtracts driver reservations. Use total minus used when judging a new build.
- Running `pkill -f` with a pattern that also matches the SSH command line can kill the SSH session itself. Kill by PID, or use patterns that cannot match the command.

## Decisions made

- Keep upstream llama.cpp as the default. Do not set `services.franken-llama.flavor = "mx"` on nitrogen. The fork gives no gain and crashes by default. The rationale is recorded in server-nix commit `24770e9` and in franken-llama commit `22907e3`.
- Deploy upstream v0.9.0 through the new franken-llama lock, rather than adding a separate pin. The derivation is identical to the benchmarked one, so the benchmark results apply.
- Benchmark and measure on the live presets with `reasoning-effort = low`, which is what the service serves. Do not change that line in the same commit as the flake update. The repo's `medium` edit is still the user's to decide.
- Restarts of llama-server during testing were approved by the user. A reboot was not explicitly approved. Earlier, the user said to make the calls when needed. A reboot takes down all of nitrogen's services for the duration, so the next engineer should decide whether it is needed for the driver change and say so in the record. This is a judgment call.

## Next steps

Suggested order. The next engineer is free to revise.

1. In server-nix: confirm the flake update is committed and pushed. Check that `nix flake check` or at least `nix eval` of `nixosConfigurations.nitrogen` and `nixosConfigurations.boron` passes. Note which inputs moved, especially nixpkgs and franken-llama, and their revisions. Leave the `reasoning-effort` edit alone unless the user says otherwise.
2. On nitrogen: `cd ~/nixos-config && git pull` on main. Confirm that `git log` matches the pushed commit. Check that no stale worktree is in the way.
3. Before switching, check the new system's NVIDIA driver version and nixpkgs/ROCm/CUDA versions with `nix eval`. Compare them against the running system (`/run/booted-system`, `/run/current-system`). Decide whether a reboot will be needed.
4. Build with `nixos-rebuild build --flake .#nitrogen` first, not `switch`. This will take hours if the nixpkgs update changed CUDA or ROCm, because the whole llama-cpp derivation must be rebuilt. Run it detached with a log file (for example `nohup ... > ~/build.log 2>&1 &`), and use `--max-jobs 1 --cores 4` or set them in nix config. Check the log for compile errors. Watch the HIP build for gfx906 errors. Newer ROCm releases have dropped or changed gfx906 support in the past, so this is the most likely failure point.
5. Once built, check that the new llama-server supports the gfx906 target and has the expected backends, using `--list-devices` as in the earlier smoke test. Then `switch`. Passwordless sudo for `nixos-rebuild switch --flake .#nitrogen` was set up on nitrogen. If the driver changed, reboot (see Decisions) and verify after reboot.
6. After the switch, verify the service:
   - `systemctl --user status llama-server` and the journal, looking for "exited with status" or "failed to load".
   - Both models load: `smart` on CUDA0 and ROCm0, `fast` on ROCm0.
   - VRAM: total minus used on CUDA0 is at least 700 MiB.
   - Generation: about 38 to 41 tok/s for `smart` on the standard 250-token prompt. The benchmark prompt is at `~/mx-bench/short.txt`. Use the chat completions endpoint on port 5349, with `model` set to `smart`.
7. If performance is well below the benchmark, check whether the active presets match the ones benchmarked. Check whether `ctv` or `ts` changed, and whether the service picked up the new build. Compare `print_timing` in the journal against the benchmark logs in `~/mx-bench/results/2-upstream-v0.9.0/server.log`.
8. Record the outcome in server-nix. Either add a short section to `docs/model-optimization.md` or write the commit body with the measured numbers. Commit and push.
9. Clean up: remove the `~/mx-bench/cfg` worktree on nitrogen. Keep `~/mx-bench/results` for the record.

Blockers and open questions:
- The `reasoning-effort` difference between the repo (`medium`) and nitrogen (`low`). The user has not decided. Do not fold it into the flake update commit without asking.
- Whether a reboot for the driver is acceptable. See Decisions.
- Whether boron and any other machine using franken-llama need their own checks after the flake update. Boron's config was not examined.
- Whether to merge `feat/mx-fork-variants` into franken-llama `main`. This is not needed for the deploy. The user has not asked for it.
- If the new ROCm drops gfx906 kernels, fall back by pinning the nixpkgs input for the rocm packages, or hold the lock for ROCm. Decide with the user if the fix is non-trivial.

## Context to preserve

- The user writes in plain prose and prefers clear, specific reports. Markdown should stay simple in anything committed or written for them: headings and lists, no tables, no bold, no italics, unless asked.
- Commit style: conventional commits with a detailed body. Put a one or two sentence human summary first. Record decisions and rationale in the commit message, not in code comments. Use `git switch` and `git restore`, not `git checkout`.
- Commit and push only when the user asks, unless the task above covers it. The user's current instruction is to push after their flake update, and to push subsequent fixes made by the next engineer.
- The user's email is not to be sent to any external service.
- Benchmark protocol (from `docs/model-optimization.md`): treat under 1% as noise. Check that CUDA0 keeps at least 700 MiB free. Never enable `fit` on `smart`. Keep `ctk` and `ctv` at `q8_0`. Do not change `fast`.
- Nitrogen hardware: Intel i5-7500, 39 GiB RAM, RTX 3080 Ti (12 GiB, PCI 01:00.0, CUDA0), AMD MI50 (gfx906, 32 GiB, PCI 04:00.0, ROCm0). Root filesystem is a 224 GB SATA SSD.
- Model files are in the Hugging Face cache under `~/.cache/huggingface/hub` on nitrogen. They do not need to be re-downloaded for the new build.
- Mistakes already made, to avoid repeating: killing processes by name pattern killed an SSH session; a warmup loop with no deadline stalled the service for hours; a status file's stale line made a watcher exit early. Use PIDs, deadlines, and fresh timestamps.
- Background watchers: the earlier ones were set up by the previous session. Use timed polls with fresh-status checks rather than matching old lines.
