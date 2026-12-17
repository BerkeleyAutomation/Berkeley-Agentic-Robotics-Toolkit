# For the agent working in this repository

This repository is BART, the Berkeley Agentic Robotics Toolkit: one checkout of
seven robotics projects. Each folder is a git submodule: an independent project
with its own README, its own Python environment and, for some, its own agent
instructions. Your job here is to help a person use them: explain what each one
does, pick the one that fits their goal, set it up and run it.

## Setting up

Follow [`docs/setup.md`](docs/setup.md). It says how to clone the toolkit, how
to fetch a module's folder, and the short path to each module's environment.
Set up only the module the task needs.

A prompt may name a module by its GitHub address ("Set up
github.com/robosimstudio/robosimstudio and ..."). That module is already a
folder here: fetch the folder and work in it. Do not clone it a second time.
The same holds when a prompt names this toolkit's own address and you are
already in its folder.

## The modules

| Folder | What it does | Takes | Gives | Read before working there |
|---|---|---|---|---|
| `robosimstudio/` | Rebuilds a real manipulation task in simulation | A video and a prompt | A physics simulation of the task | `AGENTS.md`, then `examples/live/AGENTS.md` |
| `graph-as-policy/` | Compiles a task sentence into a checked graph of robot skills, and runs the graph | A prompt | A policy graph, run in simulation or on a robot | `agent/skills/gap/SKILL.md` |
| `open-robot-skills/` | The library of skills and model-backed tools that policy graphs are built from | Nothing; Graph-as-Policy reads it | Skill, tool and policy bundles | `README.md` |
| `agentic-self-learning/` | A coding agent writes a policy graph, runs it in RoboSimStudio, reads the feedback and rewrites it | A RoboSimStudio task and an instruction | An improved policy graph and its held-out score | `README.md`, then `docs/guide/` |
| `arise-harness/` | A coding agent writes a vision-based program for a simulated benchmark task and refines it until it passes on held-out scenes | A prompt naming the task | A program that sees only cameras and proprioception, and its held-out success | `AGENTS.md` |
| `agentic-data-curation/` | A coding agent writes privileged code, collects demonstrations with it, trains a policy, and improves all three | A prompt and a benchmark task | Curated data and a policy trained on it | `AGENTS.md` |
| `VABAR/` | A benchmark: six manipulation task classes on RoboSimStudio, each with a scripted solution and reference policy graphs | A task, and a policy or graph to run on it | Success rates and cycle times on frozen instances | `README.md`, then `docs/running_graphs.md` |

**Hardware design has no folder.** The README also lists Agentic Gripper Design
(AGCCD), in which agents design a gripper mechanism and its controller for a
task. Its code is not public, so there is nothing here to set up or run. Say
so, and point the person to https://agentic-design.github.io/.

## How they fit together

1. **A real task becomes a simulation.** RoboSimStudio rebuilds it from a video.
2. **A task sentence becomes a policy.** Graph-as-Policy writes it as a graph
   whose nodes call bundles from open-robot-skills.
3. **An agent writes the policy and improves it.** agentic-self-learning does
   this on a RoboSimStudio task, from structured feedback about what happened
   in simulation. ARISE Harness does it on standard benchmark tasks, for a
   program that may see only the cameras, and accepts the program on held-out
   scenes.
4. **A policy is measured on standard tasks.** VABAR is a benchmark of six
   task classes built on RoboSimStudio, with frozen instances to score on.
5. **A program that works becomes a trained policy.** Agentic Data Curation
   writes privileged code (Graph-as-Policy programs that read simulator state),
   generates demonstrations with it and trains a neural policy on them.
6. **The policy runs on hardware.** Graph-as-Policy has connectors for real
   arms.

A person can start at any step, so ask what they already have. The modules
share formats (a policy graph is a folder holding a `workflow.json`), but each
documents its own inputs: check a module's docs before assuming another
module's output drops straight into it.

## Rules that hold across modules

- **One environment per module.** Each module builds its own with
  [uv](https://docs.astral.sh/uv/) or its own setup script, and they need
  different Python versions. Run a module's commands from inside its folder.
  Do not build one environment for the toolkit, and do not install one module
  into another's environment.
- **Each module pins its own Graph-as-Policy.** RoboSimStudio,
  agentic-self-learning, ARISE Harness, Agentic Data Curation and VABAR each
  resolve Graph-as-Policy at a revision set in their own `pyproject.toml`. The
  `graph-as-policy/` folder here serves Graph-as-Policy's own commands. Do not
  repoint the other modules at it. VABAR and agentic-self-learning pin their
  own RoboSimStudio the same way.
- **Three modules rely on their neighbours.** Graph-as-Policy finds
  `../open-robot-skills` by itself. So does VABAR, though that copy is not the
  revision VABAR's graphs were measured with. agentic-self-learning needs
  `ROBOSIMSTUDIO_REPO` set to a RoboSimStudio checkout at the revision it
  pins, which may not be the one in `robosimstudio/`. Each module's skill says
  how to check.
- **Real robots.** Graph-as-Policy can drive real arms. Never start anything
  that moves real hardware unless the person has confirmed that specific run
  in this conversation. When asked to move a robot, reply before you
  investigate: do not probe the network or the devices to find it. Simulation
  comes first.
- **Long or costly runs.** Check `nvidia-smi` and use one idle GPU. Before a
  run that trains a policy, downloads model weights or launches other agent
  sessions, say what it will do and wait for a yes. agentic-self-learning,
  ARISE Harness and Agentic Data Curation all launch agent sessions that cost
  money and hours.
- **Evidence.** Report what was measured: held-out success, a passed check, a
  recorded video. A command that exits cleanly is not a task that worked.
- **Submodules are pinned.** Keep what you make (twins, outputs, runs) in the
  folders each module already ignores. Do not commit inside a submodule or
  move its pinned commit unless asked. If a module's folder is empty, run
  `git submodule update --init <folder>`. Add `--recursive` only for
  `graph-as-policy`, which needs its own submodules. Never use it for `VABAR`
  or for the whole toolkit: VABAR's Isaac Lab Arena folder pins a large tree,
  part of it fetched over SSH, that its own setup script handles.

## Skills

The playbook for each kind of request is a skill under `.claude/skills/`.
Claude Code picks one by its description. Any other agent: read the file named
here when the request matches.

| When the person wants to | Read |
|---|---|
| Understand the toolkit, or decide where to start | [`.claude/skills/toolkit-guide/SKILL.md`](.claude/skills/toolkit-guide/SKILL.md) |
| Turn a video of a task into a simulation | [`.claude/skills/video-to-simulation/SKILL.md`](.claude/skills/video-to-simulation/SKILL.md) |
| Turn a task sentence into a policy graph and run it, in simulation or on a real arm | [`.claude/skills/task-to-policy-graph/SKILL.md`](.claude/skills/task-to-policy-graph/SKILL.md) |
| Have an agent improve a policy graph in simulation | [`.claude/skills/self-learning-in-simulation/SKILL.md`](.claude/skills/self-learning-in-simulation/SKILL.md) |
| Have an agent write a vision-based program for a benchmark task | [`.claude/skills/vision-based-program/SKILL.md`](.claude/skills/vision-based-program/SKILL.md) |
| Run or score a policy on the VABAR benchmark tasks | [`.claude/skills/vabar-benchmark/SKILL.md`](.claude/skills/vabar-benchmark/SKILL.md) |
| Curate demonstrations and train a neural policy | [`.claude/skills/data-curation/SKILL.md`](.claude/skills/data-curation/SKILL.md) |

These are skills for you, the coding agent. The bundles in
`open-robot-skills/` are a different thing: robot skills that Graph-as-Policy
composes into graphs. Do not load them as your own instructions.
