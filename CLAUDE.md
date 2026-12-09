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
  Service Dashboard's `llm-gateways` group. The unit runs the same command as `terminal/run-iq2_xs.sh` minus
  `--open`; unit file is `~/.config/fish/systemd/user/strata.service`.
- Model: `--family qwen --model IQ2_XS`, vision on, context 65536; config `terminal/strata-iq2_xs.json`, model
  files in `/mnt/llm/Strata-data`. Change settings with `./setup.sh --setup ...`, then restart the unit.
- Holds ~39 GB RAM + ~8.5 GB VRAM while running: stop it before ComfyUI / llama-cpp work.
- Root-level `run-iq2_xs.sh`, `strata-iq2_xs.json`, `.venv/`, `build/`, `third_party/` are leftovers of the old
  layout (gitignored or untracked); the live ones are under `terminal/`.
