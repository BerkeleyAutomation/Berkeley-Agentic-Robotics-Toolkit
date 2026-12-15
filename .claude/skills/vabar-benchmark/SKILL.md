---
name: vabar-benchmark
description: Runs VABAR, a benchmark of six robot manipulation task classes (tool sorting, tool hanging, gear meshing, syringe packing, cable insertion, cable routing) on RoboSimStudio, each with a scripted solution and reference Graph-as-Policy graphs. Use when the person mentions VABAR, wants to benchmark, evaluate or compare a policy or graph on standard tasks, wants to try or watch one of those tasks, open the VABAR Studio, run a benchmark cell, or run the tasks in Isaac Lab Arena.
---

# Benchmarking with VABAR

Work in `VABAR/`. It has no agent instructions at its root, so its README and
`docs/` are the reference. Its `isaaclab_arena/` folder has an `AGENTS.md` of
its own.

VABAR is six task classes, each at two levels with 30 frozen instances per
level. It runs on RoboSimStudio. Every task ships a scripted solution and
reference policy graphs.

## Read first

1. `VABAR/README.md`: the quick start, the task classes, how success is counted.
2. `VABAR/docs/running_graphs.md`, before running any graph.
3. `VABAR/docs/benchmark.md`: the cells, the configs, the published results.

## Set up

Needs Linux, an NVIDIA GPU, Python 3.12 and uv. The install is about 12 GB, so
tell the person before starting it. From `VABAR/`:

```bash
uv sync                          # on a GPU without RT cores: UV_NO_GROUP=rtx uv sync
uv run python -m vabar list      # every task variant
```

## Run a task without a graph

These need nothing beyond `uv sync`:

```bash
uv run python -m vabar run --task tool_hanging/wrenches_level1 --solve routine --record   # the scripted solution, with video
uv run python -m vabar studio --task gear_mesh/gearmesh-easy-pair-01                      # an interactive page; prints its URL
```

The Studio is for the person to drive: give them the URL. On a remote machine,
pick a port with `--port 8080` and have them forward it.

## Run the reference graphs: mind the neighbours

VABAR looks for the skill library at `../open-robot-skills`. In this toolkit
that folder exists, so VABAR uses it without being told. It is not the
revision VABAR's graphs were measured with. VABAR's docs pin forks of
open-robot-skills and graph-as-policy at named commits
(`docs/running_graphs.md`, "Workspace"), and those commits are not in the
toolkit's copies.

For a result to set beside VABAR's published numbers, build that workspace in a
folder outside the toolkit, exactly as `docs/running_graphs.md` describes (the
two checkouts side by side, the cuRobo bundle synced), and point VABAR at it:

```bash
export VABAR_OPEN_ROBOT_SKILLS=<that folder>/open-robot-skills
```

Do not move the toolkit's `open-robot-skills/` or `graph-as-policy/` to those
commits. If the person only wants to see a graph run and accepts the toolkit's
copy, run it, and say in the report which skill library the run used.

The perception graphs also need `HF_TOKEN` (SAM 3 is gated) and a VLM, set with
the `GAP_VLM_*` variables.

```bash
uv run python -m vabar run --task tool_hanging/scissors_level1 --solve graph --graph gt --bus-timeout 180
```

## Run the benchmark

```bash
uv run python -m vabar warmup                                      # once per machine; compiles the renderer, 5 to 8 minutes
uv run python -m vabar bench --list                                # the twelve cells
uv run python -m vabar bench --cell tool_hanging/L1 --print        # the commands it would issue; run this first
uv run python -m vabar bench --cell tool_hanging/L1 --config fast  # the first 15 instances; --limit 30 for all
```

Say which cell and which config before starting one, and wait for a yes.

## A policy or graph of the person's own

`--solve` also takes a dotted path to a policy class. A graph is named in the
task document (`(:graph LABEL "graphs/<dir>")`) and run with
`--solve graph --graph LABEL`. `python -m vabar run --help` lists every option.

## Isaac Lab Arena

`VABAR/isaaclab_arena/` runs the same tasks and graphs on Isaac Sim. It has its
own setup (`./setup.sh`, which also downloads about 5 GB of scene assets) and
its own rules: read `VABAR/isaaclab_arena/AGENTS.md` and its `docs/SETUP.md`
first.

That folder pins its sources as nested submodules, and its setup script is
what fetches them. **Never run `git submodule update --init --recursive VABAR`**
or `--remote` there. Part of that tree is fetched over SSH, and it is large.

## How other modules use VABAR

- Agentic Data Curation's VABAR setting (`setup/vabar.sh` in its folder) builds
  its own pinned VABAR checkout. It does not use this folder.
- VABAR pins its own RoboSimStudio and Graph-as-Policy in its `pyproject.toml`.
  It does not import the toolkit's `robosimstudio/` or `graph-as-policy/`.

## Done means

A success rate over the instances that ran, counted the way the README's "How
success is counted" says, with the cell, the config, the number of instances
and the skill library used. In Isaac Lab Arena the score is Arena's own
episode record: a graph that finishes has not thereby succeeded.
