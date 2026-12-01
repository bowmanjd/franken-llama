# Handoff: build and benchmark the mx-llama.cpp fork on nitrogen

Date: 2026-11-07

## Task overview

The user wants to know whether the mx-llama.cpp fork (gfx906 MI50 work, weight repack, MTP and delta-net speedups) improves their local inference on `nitrogen`, and wants it deployed as an opt-in alternative if it does. The fork is packaged as `-mx` variants in franken-llama. The next step is to build the relevant variant on nitrogen, deploy it there, and benchmark it against the current build, following the same measurement discipline as `~/devel/server-nix/docs/model-optimization.md`.

Success means:
- A `-mx` build that compiles for CUDA sm_86 (RTX 3080 Ti) and ROCm gfx906 (MI50) on nitrogen.
- A side-by-side benchmark of the `smart` model (Qwen3.8-27B UD-Q4_K_M, layer split across both GPUs, MTP drafting) and the `fast` model (Qwen3.5-9B on the MI50 alone), upstream build versus mx build, with and without `--no-repack`, and with `LLAMA_ENABLE_MTP_OPT=1`.
- A recommendation the user can act on: deploy `flavor = "mx"`, keep upstream, or cherry-pick settings.

The user also asked a sequencing question that is still open (see Open questions): whether to run `nix flake update` in franken-llama and server-nix before testing, or defer it.

Constraints from the user:
- Do not run full builds on the laptop. The user challenged an earlier attempt to build `llama-cpp-dual-mx` locally. Its purpose was unclear and it was stopped. Evaluation (`nix eval`) and small builds such as the web UI are fine. Real compilation happens on nitrogen.
- Nitrogen builds take hours. Be deliberate about what gets built, and say what you expect to gain before starting a long build.
- You have permission to git commit and push as needed to meet the goal. And on nitrogen, you may rebuild/switch. If you use `sudo nixos-rebuild switch --flake .#nitrogen` you will not be prompted for a password, because we set up sudoers properly for this.

## Current state

### franken-llama (`/home/bowmanjd/devel/franken-llama`)

Branch `feat/mx-fork-variants`, one commit on top of `main`: `5408931 feat(flake): add mx-llama.cpp fork as -mx package variants`. The commit message records the reasoning. Changes:

- `flake.nix`: new input `mx-llama-cpp` (`github:mxxm-t/mx-llama.cpp/b11757`, nixpkgs follows ours). Overlays rebuilt through `mkLlamaSet`/`mkOverlay`/`mxVariants`. Every `llama-cpp*` package now also exists as `-mx`. `mxNpmDepsHash` is set to the real hash for the fork's `tools/ui` lockfile. New module option `services.franken-llama.flavor` (`"upstream"` default or `"mx"`) makes the default `llama-cpp` come from the fork. Source overrides (`llamaCppSrc`, `llamaCppTag`, `llamaCppHash`) are forced to null for the fork. Fork packages are versioned `mx-<shortRev>` (currently `mx-cdc81da`).
- `flake.lock`: the `mx-llama-cpp` input was added by `nix flake lock`. Other inputs may have been touched; check the diff before assuming they were not.
- `llama-cpp-overlay.nix`: the result is now wrapped in `lib.fix (self: { ... })`, and internal references use `self.llama-cpp-*` instead of `final.llama-cpp-*`. Reason: with `final`, re-evaluating the overlay for the fork silently built the `-native` and `-llguidance` variants on top of the upstream bases. Upstream derivation paths were checked against `main` and are unchanged for `llama-cpp`, `llama-cpp-rocm-native`, `llama-cpp-dual-native-llguidance`, and `llama-cpp-cuda-llguidance`.
- `README.md`: documents `flavor`, the `-mx` variants, and how to update the fork and its npm hash.

Verified so far:
- `nix eval` of `packages.x86_64-linux.llama-cpp-dual-native-llguidance-mx` and `llama-cpp-ui-mx` works, and the source is the fork at `cdc81dae`.
- `nix build .#llama-cpp-ui-mx` succeeds.
- The overlay evaluates with `flavor = "mx"` and the nitrogen config (dual, llguidance, CUDA sm_75 and sm_86, gfx906).

Not verified:
- Compilation of any `-mx` llama.cpp package. A full dual build was started on the laptop and stopped. Nothing has been compiled for CUDA or HIP yet.
- Runtime behaviour of the fork on either GPU.

Pre-existing issue, not from this branch: `nix flake check` fails with "overlay does not take an argument named 'final'" because `overlays.configure` takes a config attrset. It fails the same way on `main`. Fix it if relevant.

### server-nix (`/home/bowmanjd/devel/server-nix`)

- `flake.nix` has the franken-llama input (`github:bowmanjd/franken-llama`, with its nixpkgs following server-nix's). It currently tracks `main`, not the branch.
- `machines/nitrogen.nix` sets `services.franken-llama = { enable = true; acceleration = "dual"; nativeCpu = true; llguidance = true; cudaCapabilities = ["75" "86"]; rocmTargets = ["gfx906"]; }`. No `flavor` yet.
- `nixos/server/llama-server/nitrogen-models.ini` defines the model presets. The live file on nitrogen matches it except that `smart` runs `reasoning-effort = low` live and `medium` in the repo.
- `docs/model-optimization.md` holds the benchmarking protocol and baselines (summarised below).
- The systemd user unit `llama-server` runs `llama-server --models-preset %E/llama-cpp/models.ini --host 0.0.0.0 --port 5349 --models-max 4` from the franken-llama package.

### nitrogen (SSH host `nitrogen`, read-only so far)

Hardware:
- CPU: Intel i5-7500 (4 cores, AVX2, no AVX-512).
- RAM: 39 GiB total, about 16 GiB available while the current models run.
- GPU 0: NVIDIA RTX 3080 Ti, 12,288 MiB, PCI 01:00.0. About 11.5 GiB used while `smart` is loaded.
- GPU 1: AMD MI50 (Vega 20, gfx906), 32 GiB HBM2, PCI 04:00.0. About 25.6 GiB used of 34.3 GiB at last check, so roughly 8.7 GiB free while `fast` and `smart` are loaded.
- Storage: root on a 224 GB Kingston SATA SSD (`/dev/sdb2`, 77 GB free). A 466 GB HDD is also present.
- Models are in the Hugging Face cache under `~/.cache/huggingface/hub`.

Running processes at the time of exploration:
- A router `llama-server` on port 5349 with `--models-max 4`, built from `llama-cpp-blas-dual-native-llguidance-b10453`. This is the current baseline build, which is older than the `v0.9.0` pin in franken-llama. Its store path is in the process table.
- Child servers for `smart` (CUDA0 + ROCM0, MTP draft) and `fast` (ROCM0 only).

Model files checked:
- `unsloth/Qwen3.8-27B-GGUF`, `Qwen3.8-27B-UD-Q4_K_M.gguf`, 16.46 GB. Tensor types: IQ4_XS about 9.0B params, Q5_K about 7.0B, Q4_K about 7.5B, Q6_K about 2.2B, IQ3_S about 0.4B, IQ4_NL about 0.6B, Q3_K about 0.6B, Q8_0 small, plus F32 norms. No BF16. The repack covers Q4_K, Q5_K and Q6_K but not IQ4_XS or IQ3_S, which is a large share of this model.
- `unsloth/Qwen3.5-9B-GGUF`, `Qwen3.5-9B-Q4_K_M.gguf`. Tensor types: Q4_K about 5.9B, Q6_K about 1.8B, Q5_K about 1.2B, Q8_0 small, F32 norms.

Baseline from `docs/model-optimization.md` (smart, UD-Q4_K_M, c = 131072, ts = 32,33, MTP n-max 1):
- Generation about 33.0 to 35.4 tok/s on the standard 250-token Python LRU-cache prompt. Eval time about 7.0 to 7.5 s.
- Prompt processing about 90 to 95 tok/s.
- Draft acceptance 82 to 89 percent.
- CUDA0 free margin about 793 MiB. The doc sets a 700 MiB minimum.
- Other settings that must not change: `fit = off`, `ngl = 99`, `ctk = q8_0`, `ctv = q8_0` (q4_0 V cache drops generation about 4x on gfx906), `min-p = 0.00`, `top-k = 20`, `top-p = 0.95`.
- Noise floor: changes gaining under 1 percent are treated as measurement noise.

## Important discoveries

- The fork's own README warns that the fork is validated on gfx906 only. The 3080 Ti path is not tested by its author. The new gated-delta-net kernels run on CUDA too, so benchmark both GPUs separately.
- The fork's README says the tensor-parallel features need several same-vendor GPUs. They do not apply to a mixed CUDA+ROCm layer split. The features that could apply are: the gfx906 weight repack (MI50 only, on by default, `--no-repack` disables), the recurrent snapshot ring for MTP rollback (`--spec-type draft-mtp`, with `LLAMA_ENABLE_MTP_OPT=1`), the gated-delta-net kernels, and q8_1 activation reuse (`GGML_CUDA_Q8_1_CACHE=0` disables it).
- The fork's README says gfx906 is deprecated in ROCm 7.x and needs a ROCm toolchain with gfx906 rocBLAS kernels. Whether the nixpkgs ROCm packages in franken-llama's pinned nixpkgs still ship gfx906 kernels is unverified. This matters for the nixpkgs update decision.
- The fork's README says to always pass `-lm dio` (load mode dio) because mmap hangs on that stack. The current nitrogen presets already set `load-mode = none` in `[*]`, so this needs checking when the fork is deployed. The fork's README also says the old `--no-mmap` and `-dio` spellings are deprecated.
- The fork's README recommends `HSA_FORCE_FINE_GRAIN_PCIE=1`, `GPU_MAX_HW_QUEUES=8`, and `LLAMA_ENABLE_MTP_OPT=1`. Only the last one applies to a single-GPU-per-vendor layer split. The first two are for tensor parallelism and multi-queue MoE.
- A Qwen3.8-Flash-Next model (a delta-net architecture, per the fork's docs) was considered as an alternative. It is not a good fit for nitrogen: its UD-Q4_K_XL quant is about 103 GiB of weights plus a 27 GiB n-gram table, which exceeds the VRAM and RAM budget. The n-gram table is the bottleneck for prefill.
- VRAM figures: 16 GB of "free" memory earlier was system RAM, not VRAM. Free VRAM is about 0.7 GB on the 3080 Ti and about 8.7 GB on the MI50.

## Decisions made

- Use the fork wholesale as a separate `-mx` variant set, not a cherry-picked patch series. The fork is about 19k lines larger than its upstream base, about 9.4k of them in `ggml-cuda`.
- Keep upstream as the default. `flavor = "mx"` is opt-in.
- Pin the fork to tag `b11757` (commit `cdc81dae`).
- Do not build anything large on the laptop.
- The `mx` variant derivation is named `llama-cpp-<variant>-mx`, and its version reads `mx-cdc81da`.

## Errors and dead ends

- An early `nix eval` of the `-native` and `-llguidance` variants returned the upstream store name. That was the `final` reference bug described above, now fixed with `lib.fix`.
- The fork's `tools/ui` npm dependency hash differs from upstream. The placeholder hash was replaced with the real one from the build error output: `sha256-hqYzdp1FwPhYkBP278fQXgY9NCKB6Q3P6Gko7BfP0m0=`.
- A full `nix build .#llama-cpp-dual-mx` on the laptop was started and stopped. It was the wrong thing to do: it was slow, used the non-native package, and nitrogen would still have had to run its own multi-hour build with the correct `cudaCapabilities = ["75" "86"]`.

## Next steps

Suggested order. Feel free to change it.

1. Decide the nixpkgs question first (see below), because it changes which build gets tested.
2. On nitrogen, build exactly the package that would be deployed: the dual, native, llguidance mx variant, with the same CUDA and ROCm targets as server-nix. Check the build log for compile errors in `ggml-cuda` for sm_75 and sm_86, and for HIP gfx906. Expect hours. Run it in the background with a log file and check periodically.
3. Confirm the upstream baseline is still the `b10453` store path that nitrogen runs now, so the comparison is against the same build (or record the new upstream build too, to separate fork effects from version drift).
4. Benchmark following `docs/model-optimization.md`:
   - Step 1, verbosity diagnostics, to confirm all layers are offloaded and the CUDA0 free margin is at least 700 MiB.
   - Step 2, the standard 250-token coding prompt through the chat completions endpoint.
   - Step 3, `print_timing` and `draft acceptance` log lines.
   - Run with upstream and mx, with `--no-repack` on mx, and with `LLAMA_ENABLE_MTP_OPT=1` on mx. Check output equality for greedy settings.
   - Measure `fast` on ROCM0 separately, since the repack should help it most.
5. If the mx build wins by more than 1 percent and the output is sound, propose the server-nix change: point the franken-llama input at the branch (or merged main), set `services.franken-llama.flavor = "mx"` in `machines/nitrogen.nix`, and add `LLAMA_ENABLE_MTP_OPT=1` to the service environment. Commit with detailed messages.

Blockers and open questions:

- The nixpkgs question, which the user raised: is the franken-llama `nixpkgs` pin much newer than server-nix's? Not checked yet. Compare `flake.lock` revisions for `nixpkgs` in both repos, and the ROCm and CUDA package versions each resolves to.
- Whether to run `nix flake update` now or later. Considerations:
  - Updating `nixpkgs` also moves the CUDA and ROCm toolchains, so the baseline may change under the benchmark. Testing before the update keeps the comparison clean. Testing after gives a fresher toolchain, but the mx-vs-upstream delta would then mix two changes.
  - The franken-llama input's `nixpkgs` follows the server-nix one in server-nix, and the mx input follows franken-llama's nixpkgs. An update therefore affects the fork build too.
  - gfx906 support in newer ROCm versions is the main risk. The fork's README says gfx906 is deprecated in ROCm 7.x.
  - A reasonable path is to measure the mx-vs-upstream delta on the current locks first, then update nixpkgs as a separate commit and re-run the benchmark on the same binaries, if the user wants both.
- The nitrogen live config differs from the repo: `reasoning-effort = low` live and `medium` in `nitrogen-models.ini`. Decide which the benchmark uses, and record it.
- Whether to keep the upstream baseline at `b10453` or rebuild upstream at the same nixpkgs revision for a clean comparison.

## Context to preserve

- The user is a careful operator. They pushed back on unnecessary long builds and asked for intent before actions. Lead with a one-line statement of what a command is for and how long it will take.
- Prefer `git switch` and `git restore` over `git checkout`. Use conventional commits with a detailed body that records decisions. Put a 1-2 sentence human summary first in commit and PR bodies. The user's global CLAUDE.md asks for simple Markdown: no tables, no bold, no italics, unless the user asks. Only comment code when non-obvious.
- The user's email is jbowman@cargas.com. Do not send it to external services.
- Nitrogen's `llama-server` user unit is reached over SSH as the `nitrogen` host, and the config is pulled from `~/nixos-config` on nitrogen per the doc's protocol. Commit or push only when the user asks.
- The `fast` model (Qwen3.5-9B on ROCM0) must not be changed casually; the doc says not to alter it.
- Any change that makes CUDA0 free memory drop under 700 MiB is not acceptable.
- The user's intent is to find real throughput gains on their current workload. They are not looking for a theoretical win. A change under 1 percent is treated as noise.
- The earlier `mx-llama.cpp` exploration notes live in the transcript (not saved to disk) and the fork's own docs are at `~/src/mx-llama.cpp/FEATURES.md` on the laptop, which is the authoritative feature list.
- Paths: fork source checkout on the laptop is `~/src/mx-llama.cpp`, HEAD `cdc81dae`, tag `b11757`. server-nix is `~/devel/server-nix`. The franken-llama branch is `feat/mx-fork-variants`.
