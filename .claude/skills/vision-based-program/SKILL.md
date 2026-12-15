---
name: vision-based-program
description: Runs ARISE Harness, in which a coding agent writes a vision-based Graph-as-Policy program for a simulated robot task (the program sees only calibrated RGB-D cameras and proprioception) and refines it until it passes on held-out scenes. Use when the person mentions ARISE, wants a vision-based or vision-only program or graph written for a benchmark task such as MimicGen Coffee, robomimic, LIBERO, RoboTwin, ALOHA or ManiSkill, or asks to set up or run ARISE Harness.
---

# A vision-based program, with ARISE Harness

Work in `arise-harness/`, and run every command from that folder. Its
`AGENTS.md` is the command reference and the rule book; this page says how to
reach it from the toolkit.

In this harness you set up and start a run. A second, authoring agent then
writes the program inside an isolated workspace.

## Read first

`arise-harness/AGENTS.md`, whole. Its "Common requests" table maps what a
person asks for to the commands, and its "Rules for agents" bind you here. The
task table in `arise-harness/README.md` maps each task's name to its `--task`
id and its setup script. `arise/README.md` says what a program sees.

## The rules that matter most

From its `AGENTS.md`:

- Run `--dry-run` first, and read a script's `--help` before using its options.
- The held-out scenes run once per workspace. To try again, build a new
  workspace.
- Report held-out success (`final.json`) as the result, never development
  success.
- Never edit `arise/tasks/`, a workspace's `task.json` or the evaluator to
  change a result.
- Use one idle GPU unless the person says otherwise.
- Tell the person before a long run: the authoring agent works for up to
  `--max-turns`, or `HOURS` under the headless driver. Do not quote hardware
  time estimates.

## Set up

Needs Linux, an NVIDIA GPU, uv, git and the `claude` CLI. The repository is
private: if `arise-harness/` is empty and fetching it fails, the person needs
access to it.

There is one setup script per benchmark under `setup/`. Each installs that
simulator and the harness into `envs/<benchmark>`:

```bash
bash setup/mimicgen.sh           # once
source envs/mimicgen.env         # sets $PY to envs/mimicgen/bin/python
```

This module installs Graph-as-Policy at its own pinned revision. Leave it on
that pin.

## Write a program for a task

For *MimicGen Coffee*:

```bash
$PY scripts/write.py --task mimicgen/mg1_coffee_d1 --out work/coffee --dry-run    # first
$PY scripts/write.py --task mimicgen/mg1_coffee_d1 --out work/coffee              # builds the workspace and runs the agent
$PY scripts/status.py work/coffee                                                 # where the run stands, and the next command
```

`$PY scripts/write.py --list` lists the tasks. To run the authoring agent
headless, turn by turn, see "Run it headless" in the module's `AGENTS.md`.

## Watching and stopping a run

`$PY scripts/status.py work/NAME` reports progress. To stop the agent,
`echo DONE > work/NAME/STATE`. The rest is in the module's `AGENTS.md`, under
"Monitoring and stopping a run".

## Done means

The held-out success in `work/NAME/final.json`, and whether the program is
accepted: the bar is 97% or more. Report both, with the workspace path. The
program itself is `work/NAME/workflow/`.

## How this differs from its neighbours

- agentic-self-learning also has an agent write and improve a policy graph,
  but on RoboSimStudio tasks, and it studies what feedback the agent reads.
  Use the `self-learning-in-simulation` skill for that.
- Agentic Data Curation trains a neural policy from privileged code. Use the
  `data-curation` skill for that. The DexMimicGen, Adroit and RoboCasa tasks
  are there, not here.
