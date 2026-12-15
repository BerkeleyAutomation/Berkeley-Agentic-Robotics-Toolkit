---
name: data-curation
description: Runs Agentic Data Curation, in which a coding agent writes privileged code that generates demonstrations, trains a neural policy on them, analyzes its failures and refines the code, the data and the training. Use when the person wants to train a robot policy, improve demonstration data, evaluate or reproduce a released policy, or run or set up Agentic Data Curation (ADC) on a benchmark such as MimicGen, RoboCasa, LIBERO or RoboSimStudio.
---

# Data curation and policy training, with Agentic Data Curation

Work in `agentic-data-curation/`, and run every command from that folder. Its
`AGENTS.md` is the command reference and the rule book; this page says how to
reach it from the toolkit.

## Read first

`agentic-data-curation/AGENTS.md`, whole. Its "Common requests" table maps what
a person asks for to the commands, and its "Rules for agents" bind you here.
Then `docs/install.md` for the benchmark the person wants.

## The rules that matter most

From its `AGENTS.md`:

- Run `--dry-run` first, and read a script's `--help` before using its options.
- Use one idle GPU (`nvidia-smi`) unless the person says otherwise.
- Tell the person before a long run. The default initial policy trains for
  100,000 steps, and the agent then works for up to `--agent-hours`. Do not
  quote hardware time estimates.
- Never edit `privileged_code/*/final`, `evaluation/heldout_scenes/` or
  `evaluation/results/`.
- Report held-out success as the result, never development success.

## Set up

Needs Linux with an NVIDIA GPU, uv, git and FFmpeg, and a coding-agent CLI for
the agent scripts. There is one setup script per benchmark under `setup/`. Each
builds that benchmark's Python under `envs/<benchmark>/`, and no script needs
root. Use that interpreter for the scripts, for example
`envs/mimicgen/bin/python`.

This module installs Graph-as-Policy at its own pinned revision. Leave it on
that pin.

## The three usual requests

Try it, with no agent involved:

```bash
bash try.sh                 # installs MimicGen if needed, evaluates a released MimicGen Coffee policy
```

It prints the success rate and saves videos to `try_out/`. `--n N` and
`--gpu ID` set the episode count and the GPU.

Run Agentic Data Curation on MimicGen Coffee:

```bash
GPUS=<idle gpu> bash examples/mimicgen_coffee/run.sh --dry-run    # prints every step, runs nothing; works before setup
bash setup/mimicgen.sh                                            # once
GPUS=<idle gpu> bash examples/mimicgen_coffee/run.sh
```

`--agent stub` runs one fixed cycle without a model, to check the installation.

Run it on another task from scratch:

```bash
envs/<benchmark>/bin/python scripts/adc.py run --setting <S> --gpus <idle gpu>
envs/<benchmark>/bin/python scripts/adc.py status --setting <S>     # where the task stands, and the next command
```

`docs/new_tasks.md` covers the DexMimicGen, Adroit and RoboCasa tasks.

## Watching and stopping a run

Progress is in `work/control/<run>/driver.log`. To stop the agent,
`echo DONE > work/workspaces/<run>/STATE`. The rest is in the module's
`AGENTS.md`, under "Monitoring and stopping a run".

## Done means

A held-out success rate from `scripts/eval.py`, and the videos it saved. Use
the module's terms when you explain the result: privileged code is the teacher
that reads simulator state, the policy is the student trained on its
demonstrations, and held-out scenes are the evaluation scenes, kept apart from
the development scenes the agent uses for its own evaluations.
