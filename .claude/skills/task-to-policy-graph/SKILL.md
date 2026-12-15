---
name: task-to-policy-graph
description: Turns a natural-language task into a robot policy graph with Graph-as-Policy (GaP) and runs it in simulation, composing skill and tool bundles from open-robot-skills. Use when the person describes a manipulation task in a sentence and wants a robot policy, asks to generate, write, run, validate or debug a GaP graph or workflow, asks what skills or tools a robot has, wants to add a skill or tool bundle to open-robot-skills, or wants to run a graph on a real robot arm.
---

# Task sentence to policy graph, with Graph-as-Policy

Work in `graph-as-policy/`. Its own agent skill is the full playbook; this page
says how to reach it from the toolkit and what differs here.

## Read first

`graph-as-policy/agent/skills/gap/SKILL.md`, whole, and the file it names under
`references/` for the step you are on. Its standing safety rules apply here:
simulation first, and no real-robot run without the person's explicit
confirmation of that run.

`gap <command> --help` is the authority on flags.

## What differs in this toolkit

- **The skill library is already in place.** `open-robot-skills/` sits next to
  `graph-as-policy/`, where Graph-as-Policy looks for it. Do not clone it
  again, and do not set `GAP_SKILLS_PATH` unless the person has a registry of
  their own to add.
- **Graph-as-Policy needs its nested submodules** (the simulators under
  `third_party/`). If `uv sync` says a folder "does not appear to be a Python
  project", run this from the toolkit root:

  ```bash
  git submodule update --init --recursive graph-as-policy
  ```

## Set up

Needs one NVIDIA GPU with 24 GB or more (Linux with EGL), an LLM API key, and
a Hugging Face token with access to the gated SAM3 weights. The first run
downloads about 3.5 GB of model weights. From `graph-as-policy/`:

```bash
uv sync                                   # the engine and the LIBERO simulator
uv run gap skills install --all           # one environment per tool bundle; heavy
export HF_TOKEN=...
uv run gap skills check --download        # verifies bundles and fetches weights
uv run gap check                          # what can run on this machine, with a fix per failure
```

`uv run gap skills install --workflow <graph dir>` installs only what one graph
uses. Prefer it to `--all` when the person wants one example.

For the model provider, set `OPENROUTER_API_KEY`, or use Vertex with
`uv sync --extra vertex` (see `docs/source/authoring/llm-providers.md`). Never
write a key into a file.

## Generate, check, run

```bash
uv run gap generate "<the task sentence>" --out <graph dir>
uv run gap run <graph dir> --validate-only                     # checks the graph without running it
MUJOCO_GL=egl uv run gap run <graph dir> --sim <suite>/<id>    # runs it in LIBERO
uv run gap viz                                                 # browse the trial at localhost:9432
```

A graph that already exists, to see one run before generating:
`graph-as-policy/examples/libero_quickstart/graph`. The toolkit's reference
task is "Pack all the grocery items into the basket"
(`graph-as-policy/examples/grocery_packing/`).

## Done means

A checkpoint passing in the trace, the simulator's own success check, or
`gap benchmark --gate`. Show the person the graph and the recorded trial.

## A real robot: reply before you investigate

Graph-as-Policy can run a graph on a real Franka (`gap run --real`,
`gap.connector.real`). Its UR connector with a ZED camera is perception-only:
a graph cannot move that arm.

When asked to move a real robot, do not go looking for a way to do it. Do not
probe the network, the devices or the control code to find the arm. Answer
first, in one short message:

1. Say that you start nothing on real hardware until the person confirms that
   specific run in this conversation. An earlier yes does not cover the next
   run.
2. Ask which arm it is, and where it stands now.
3. Ask that the emergency stop is in hand and the arm's whole reach is clear
   of people and fragile things.
4. Ask whether the same graph has run in simulation, and offer to run it
   there if it has not.

There is no blind "go home". Graph-as-Policy disables `robot.go_home` on real
robots on purpose: a home move from an unknown pose, perhaps holding
something, can collide.

Before any real run, read `graph-as-policy/docs/safety.md`, and validate the
graph (`--validate-only`) and run it in simulation. The worked example is
`graph-as-policy/examples/real_franka_pick_place/`. You cannot see the robot,
so report what the person saw, not success on its behalf.

## What comes next

- A graph that should improve itself: the `self-learning-in-simulation` skill.
- A program that must work from cameras alone, on a benchmark task: the
  `vision-based-program` skill.
- A score on standard tasks: the `vabar-benchmark` skill.
- A new capability: a bundle in `open-robot-skills/` (its README, "Contributing
  a bundle"; `gap skills new` scaffolds one with a test).
