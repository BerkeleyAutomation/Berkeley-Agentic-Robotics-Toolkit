---
name: self-learning-in-simulation
description: Runs the agentic-self-learning loop, in which a coding agent writes a Graph-as-Policy policy, runs it on a RoboSimStudio task, reads structured simulation feedback and rewrites it. Use when the person wants a policy to improve itself in simulation, asks to run or configure agentic-self-learning or asl-run, asks about feedback conditions (state, relations, visual), or wants to set up a self-learning run on a task of their own.
---

# Self-learning in simulation, with agentic-self-learning

Work in `agentic-self-learning/`. It has no agent instructions of its own, so
its README and `docs/guide/` are the reference.

## Read first

1. `agentic-self-learning/README.md`: the loop, the quick start, the outputs.
2. `docs/guide/configuration.md`: every config field, among them the limits.
3. For a task of the person's own: `docs/guide/tasks.md`. For the feedback
   settings: `docs/guide/feedback.md`. For the agent session and what it may
   touch: `docs/guide/agents.md`.

## Before you start a run: tell the person

A run launches a second coding-agent session (Claude Code by default, or
Codex) that works for several iterations. It costs money: `max_usd` in the
config stops it, and defaults to 15.0. It also runs the policy the agent wrote
with the person's own privileges; the README says plainly that this is not a
sandbox. State the config's `iterations` and `max_usd`, and wait for a yes.

## Set up, in this toolkit

Needs an NVIDIA GPU, uv, and the `claude` CLI logged in (or `codex`). From
`agentic-self-learning/`:

```bash
uv sync --python 3.12
uv run pytest                    # needs neither a GPU nor an agent; run it first
```

**Point the loop at RoboSimStudio at the revision this module pins.** The loop
runs `scripts/bench_run.py` from a RoboSimStudio checkout, using this module's
own environment. That environment holds RoboSimStudio at the revision in
`pyproject.toml` (`[tool.uv.sources]`, `robosimstudio`, `rev`), and the script
has to match it. Compare the two:

```bash
grep '^robosimstudio = ' pyproject.toml       # the pinned revision
git -C ../robosimstudio rev-parse HEAD        # the toolkit's revision
```

If they are the same, use the toolkit's folder:

```bash
export ROBOSIMSTUDIO_REPO=$PWD/../robosimstudio
```

If they differ, do not move the toolkit's submodule. Add a second checkout at
the pinned revision, in a folder outside the toolkit, and point at that:

```bash
git -C ../robosimstudio worktree add --detach <folder outside the toolkit> <pinned revision>
export ROBOSIMSTUDIO_REPO=<that folder>
```

Tell the person which checkout the run used.

## Run the example

```bash
uv run asl-run --config examples/cube_in_tray/config.yaml --set execution.gpu=<idle gpu>
```

Results land in `outputs/cube_in_tray/<timestamp>/`: `report.json` (the
training and held-out curves, the delivered policy, the agent's cost),
`iterations/kNNN/` (each policy and the feedback the agent read after it) and
`policy/` (the delivered policy).

To watch a policy on the held-out episodes:

```bash
uv run asl-rollout --config examples/cube_in_tray/config.yaml --graph examples/cube_in_tray/policy
```

## Give the agent a skill library

`open-robot-skills/` is a sibling here. In the config:

```yaml
skills:
  path: ../open-robot-skills
  mode: listed        # or full, which also copies each skill's source into the workspace
```

Only skills whose every tool is in the task's `tools.json` are offered
(`docs/guide/skills.md`).

## A task of the person's own

A task is three things side by side: a RoboSimStudio task directory (a `.task`
document and any Python it names), a `tools.json` listing the tools the policy
may call, and a `config.yaml`. Follow `docs/guide/tasks.md`, and copy the shape
of `examples/cube_in_tray/`. A twin built with the `video-to-simulation` skill
is a scene, not yet a task: it needs a goal, an evaluator and an episode
sampler (`robosimstudio/examples/06_tasks/`).

## Done means

Report the held-out score of the delivered policy from `report.json`, the
agent's cost, and how many iterations ran. The training score alone is not the
result.
