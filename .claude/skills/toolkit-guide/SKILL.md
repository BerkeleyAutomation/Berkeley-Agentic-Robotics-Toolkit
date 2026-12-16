---
name: toolkit-guide
description: Explains BART (a Berkeley Agentic Robotics Toolkit) and picks the right module for a person's goal. Use when someone asks what BART, this toolkit or this repository is, what it can do, how its modules (RoboSimStudio, Graph-as-Policy, open-robot-skills, agentic-self-learning, ARISE Harness, Agentic Data Curation, VABAR) relate, where to start, what hardware or accounts they need, which module fits their task, or about hardware or gripper design (Agentic Gripper Design, AGCCD).
---

# Guiding a person through the toolkit

## Ask first

A question about what the toolkit is needs no commands: answer it from this
page, then ask what the person wants to do.

Before proposing commands, find out what the person has not already told you.
Do not re-ask what they have said.

1. **Goal.** A simulation of a task they filmed? A policy for a task they can
   describe? A policy that gets better? A trained neural policy? A real robot
   doing the task? Or to understand the toolkit and see something run?
2. **What they have.** A video, a task sentence, an existing simulation or
   benchmark task, a robot (which arm, gripper and cameras).
3. **Machine.** Once the path depends on it, run `nvidia-smi` yourself instead
   of asking. Note the GPU model and memory, or that there is none.
4. **Accounts.** A coding-agent CLI that is logged in (`claude` or `codex`), an
   LLM API key (OpenRouter or Vertex), a Hugging Face token.
5. **Time and budget.** Minutes to see a demo, or hours for a training run.

Then propose the simplest path their machine can run. Say what it will cost in
downloads, GPU time and API spend before starting it.

## The toolkit in a minute

BART (a Berkeley Agentic Robotics Toolkit) is seven projects in one checkout,
one folder each:

- **RoboSimStudio** (`robosimstudio/`) rebuilds a real manipulation task in
  simulation from a video. The rebuilt scene is called a twin.
- **Graph-as-Policy** (`graph-as-policy/`) turns a task sentence into a policy
  graph: a typed, checked graph whose nodes call perception models, planners
  and robot motions. The graph is the policy, and it can be read and edited.
- **open-robot-skills** (`open-robot-skills/`) is the library those graphs are
  built from: skill bundles (how to grasp, perceive, transport), tool bundles
  (models such as SAM3 and cuRobo) and policy bundles (learned policies).
- **agentic-self-learning** (`agentic-self-learning/`) is a loop: a coding
  agent writes a policy graph, runs it in RoboSimStudio, reads structured
  feedback about what happened, and rewrites the graph.
- **ARISE Harness** (`arise-harness/`) has a coding agent write a vision-based
  program for a standard benchmark task. The program may see only the cameras
  and the robot's own joints, never the simulator's state, and it is accepted
  when it succeeds on held-out scenes.
- **Agentic Data Curation** (`agentic-data-curation/`) trains neural policies.
  A coding agent writes privileged code (a program that reads simulator state),
  collects demonstrations with it, trains a policy, studies the failures, and
  improves the code, the data and the training.
- **VABAR** (`VABAR/`) is a benchmark built on RoboSimStudio: six task classes
  (tool sorting, tool hanging, gear meshing, syringe packing, cable insertion,
  cable routing), each at two levels with 30 frozen instances, and each with a
  scripted solution and reference policy graphs.

One more project is in the README but has no folder: **Agentic Gripper Design**
(AGCCD), the README's hardware-design feature, in which agents design a gripper
mechanism and its controller for a task. Its code is not public, so there is
nothing to set up or run.

Together: a video becomes a simulation, a sentence becomes a policy graph, an
agent writes and improves the policy, the policy is scored on benchmark tasks,
a program that works becomes training data and a neural policy, and
Graph-as-Policy runs the result on a real arm.

## Pick a path

| The person wants | Module | Skill to follow | Smallest first step |
|---|---|---|---|
| A simulation of a task they filmed | RoboSimStudio | `video-to-simulation` | `uv run examples/00_getting_started/00_hello_world.py` in `robosimstudio/` |
| A policy from a task sentence | Graph-as-Policy | `task-to-policy-graph` | `uv sync`, then `uv run gap check` in `graph-as-policy/` |
| A policy that improves itself in simulation | agentic-self-learning | `self-learning-in-simulation` | `uv run pytest` in `agentic-self-learning/` (no GPU, no agent) |
| A program that works from cameras alone, on a benchmark task | ARISE Harness | `vision-based-program` | `bash setup/mimicgen.sh` in `arise-harness/` |
| A trained neural policy, or better data | Agentic Data Curation | `data-curation` | `bash try.sh` in `agentic-data-curation/` |
| A policy scored on standard tasks, or a ready task to try | VABAR | `vabar-benchmark` | `uv sync`, then `uv run python -m vabar list` in `VABAR/` (about 12 GB) |
| A graph running on a real arm | Graph-as-Policy | `task-to-policy-graph` | Read `graph-as-policy/docs/safety.md`; run the graph in simulation first |
| A gripper designed for their task | Agentic Gripper Design | None | Nothing to run: say its code is not public and point to https://agentic-design.github.io/ |
| To add what a robot can do | open-robot-skills | `task-to-policy-graph` | `uv run gap skills table` in `graph-as-policy/` |

Each first step still installs that module's environment, so name the download
before running it.

## What each module needs

| Module | Python | GPU | Accounts |
|---|---|---|---|
| RoboSimStudio | 3.12 | Optional; without one, scenes run on the CPU | A coding agent, for real-to-sim |
| Graph-as-Policy | 3.10 or newer | One NVIDIA GPU with 24 GB or more, Linux with EGL | An LLM API key (OpenRouter or Vertex); `HF_TOKEN` with SAM3 access |
| open-robot-skills | Installed through Graph-as-Policy, one environment per tool bundle | As its bundles declare; cuRobo compiles CUDA and needs `CUDA_HOME` | `HF_TOKEN` for gated weights |
| agentic-self-learning | 3.12 | NVIDIA GPU | `claude` logged in, or `codex` |
| ARISE Harness | One environment per benchmark, built by its setup script | Linux with an NVIDIA GPU | The `claude` CLI |
| Agentic Data Curation | One environment per benchmark, built by its setup script | Linux with an NVIDIA GPU | A coding-agent CLI, for the agent scripts |
| VABAR | 3.12 | Linux with an NVIDIA GPU | None for the scripted solutions; `HF_TOKEN` and a VLM for the perception graphs |

These come from each module's own docs. Check the module's README when a detail
matters: it is the source, and it changes.

## How to explain

- Start from the person's goal, not from the list of modules.
- Show, where you can. Reference clips are in `media/`: the input video for
  RoboSimStudio (`robosimstudio_input_wipe_the_bar.mp4`) and a clip that goes from
  that video to the simulation rebuilt from it
  (`robosimstudio_real_to_sim_wipe_the_bar.mp4`), a Graph-as-Policy
  graph putting syringes into a sharps box on a real robot
  (`graph_as_policy_output_syringe_packing.mp4`), and a policy before and after
  Agentic Data Curation (`agentic_data_curation_output_coffee.mp4`).
- Use each module's own terms and define each once: twin, policy graph, skill
  and tool bundle, vision-based program, privileged code, held-out.
- Say plainly what you have not run or checked on this machine.

## Where to read more

| Module | Project page | Paper |
|---|---|---|
| RoboSimStudio | https://robosimstudio.github.io/ | https://arxiv.org/abs/2610.18835 |
| Graph-as-Policy | https://graph-robots.github.io/gap/ | https://arxiv.org/abs/2607.05369 |
| agentic-self-learning | https://graph-robots.github.io/agentic-self-learning/ | https://arxiv.org/abs/2611.09030 |
| Agentic Data Curation | https://xinyuezhu.com/agentic-data-curation/ | https://arxiv.org/abs/2612.06252 |
| VABAR | https://berkeleyautomation.github.io/vabar-website/ | Under review; see its README's citation |
| Agentic Gripper Design | https://agentic-design.github.io/ | Preprint; linked from its page |

open-robot-skills and ARISE Harness have no page of their own; their READMEs
are the reference.
