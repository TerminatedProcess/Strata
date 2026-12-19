# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

See also `AGENTS.md` (installing Strata for a user via `docs/AI_SETUP.md`; never expose the server beyond
`127.0.0.1` without `--api-key`).

## What this is

Strata runs MoE models (Qwen3.8-Flash-Next, Qwen3.6-35B-A3B, Swift, Coder, Unsloth, Gyro, ...) on one consumer GPU
(CUDA / HIP / SYCL / Metal) + system RAM. Since upstream 0.2.16 the tree is split in three (see `AGENTS.md`):

1. **Engine** `engine/` (C++/CUDA/HIP; `engine/metal`, `engine/sycl`). Binary `strata`, built by setup into
   `terminal/engine/strata` (cmake `-S engine -B terminal/build`). Experts tiered GPU cache → pinned RAM + CPU pool.
2. **Terminal** `terminal/`: the `strata` CLI (`strata.py`, `strata_cli/`, `strata_control/`), the Python server
   `terminal/serve/server.py` (stdlib `http.server`; OpenAI + Anthropic APIs + web UI; talks to one resident
   `strata --serve` over stdin/stdout; `--engine mock` needs no GPU), and source setup `terminal/setup.py`
   (started by `./setup.sh`; `./setup.sh --update` = engine/deps/settings without starting). Vision binary:
   `terminal/tools/vision`.
3. **App** `app/desktop` (Tauri) + `app/host` (Node host and web UI, `npm test`).

## Commands

The venv is `terminal/.venv` (setup creates it; dev deps: `terminal/requirements-dev.txt`).

```sh
terminal/.venv/bin/python -m pytest terminal/tests/terminal          # Terminal + Control tests
terminal/.venv/bin/python tools/check [--list | --only STEP]          # full pre-merge check, same as CI
terminal/.venv/bin/python terminal/tools/test_setup_amd.py            # setup tests: test_setup_<name>.py
(cd terminal && .venv/bin/python -m serve.server --engine mock --port 8095)
sh ./setup.sh --update --build                                        # compile engine/ (CUDA arch 89 here)
```

Project shell commands (`install`, `build`, `update`, `run`, `utest`, `check`, `mock`, `s*`): `.salias_f`.

## Conventions

- Docs style: plain words, measured numbers stated with the hardware they were measured on, no claims without a
  measurement. Detailed numbers, API and settings live in `docs/DETAILS.md`.
- Code comments explain *why* and cite issue numbers (`#31`, `issue #45`); keep that habit.
- Version: see the top of `AGENTS.md` (app/terminal version + engine version).

## This machine's deployment

- Fork of `Niko1221/Strata` (gitupdate layout): `main` mirrors upstream, work and local commits live on `mryan`.
  Update with `update` (salias: gitupdate, then `setup.sh --update`, restarts the unit if it was running).
  `backup/main-pre-upstream-2026-10-03` (local only) holds the pre-0.2.16 fork whose history upstream rewrote.
- Runs as systemd user unit `strata.service` (Manual Start, never enabled), PortHub lease `8891 strata`, in the
  Service Dashboard's `llm-gateways` group. Unit file `~/.config/fish/systemd/user/strata.service` runs
  `terminal/serve/server.py --config ${STRATA_CONFIG}`; `~/.config/strata/active.env` picks the config. Switch with
  salias `model heretic|qwen4|flash` (one model at a time, each needs most of the RAM).
- **heretic** (default since 2026-12-18): OS-Software `Qwen4-35B-A3B-Uncensored-Heretic-v3` UD-Q4_K_XL, installed
  with `setup.py --setup --family qwen4-35b-a3b --model UD-Q4_K_XL --gguf-dir <folder> --custom-label "Qwen4 Heretic
  v3 UD-Q4_K_XL"`. 64K context, vision on, MTP off, 129 tok/s measured (RTX 4070 Ti SUPER 16 GB, 63 GB RAM; ~5600
  experts on the card, rest from RAM). Config `terminal/strata-qwen4-35b-a3b-custom-qwen4-heretic-v3-ud-q4-k-xl.json`,
  engine q4_lite 0.1.84. Files are hub copies (sha256-checked against HF) linked from
  `/mnt/llm/Strata-data/models/qwen4-heretic-v3-ud-q4_k_xl/` under Unsloth's official names (setup only accepts
  those); part 2 and the mmproj are byte-identical to Unsloth's UD-Q4_K_XL files, only part 1 is Heretic's.
  Fallback if too slow: Heretic v3 `GSQ-RCO-IQ3_XXS` (15.5 + 11.5 GB, same repo).
- **qwen4** (old, to be deleted once heretic is confirmed): custom build "Qwen4 35B Uncensored IQ3_XXS" run as `qwen4-35b-a3b`
  `GSQ-RCO-IQ3_XXS`, 64K context, vision on, ~160 tok/s, 15.4 GB VRAM. Config
  `~/.local/state/strata/launch/gsq-rco-iq3_xxs-64k.json` (written by `strata launch`); engine is the downloaded
  q4_lite component in `~/.local/share/strata/components/`, not `terminal/engine/strata`. Source files live in
  `~/Downloads/qwen4/...-IQ3_XXS/` (all 3 files; hub copies marked for purge 2026-12-18, being replaced by Heretic v3 UD-Q4_K_XL) under names setup does not recognise, so
  `/mnt/llm/Strata-data/models/qwen4-uncensored-iq3_xxs/` holds symlinks with the official names (shard 2 is
  byte-identical in size to Unsloth's PLE table, `UD-Q6_K_XL-00002`). Prepared trunk view + pack: ~18 GB under
  `/mnt/llm/Strata-data/models/qwen4-35b-a3b/prepared/` and `packs/`. IQ3_S is listed for 18 GB+ cards: skip it.
- **flash**: Qwen3.8-Flash-Next IQ2_XS, vision on, 64K context; config `terminal/strata-iq2_xs.json`, model files in
  `/mnt/llm/Strata-data`. Change settings with `./setup.sh --setup ...`, then restart the unit.
- `/mnt/llm`: 748 GB free on 2026-12-18 (was ~15 GB after the Qwen4 prep).
- Holds ~39 GB RAM + ~8.5 GB VRAM while running: stop it before ComfyUI / llama-cpp work.
- Root-level `run-iq2_xs.sh`, `strata-iq2_xs.json`, `.venv/`, `build/`, `third_party/` are leftovers of the old
  layout (gitignored or untracked); the live ones are under `terminal/`.
