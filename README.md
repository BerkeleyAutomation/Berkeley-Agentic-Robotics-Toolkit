# Agentic Robotics Toolkit

One repository for seven modules, each a git submodule. To use one, open a coding agent such as Claude Code in this folder and paste its prompt below.

| Module | Folder | Input | Output |
|---|---|---|---|
| [RoboSimStudio](#robosimstudio) | [`robosimstudio/`](https://github.com/robosimstudio/robosimstudio) | A video and a prompt | A physics simulation of the task |
| [Graph-as-Policy](#graph-as-policy) | [`graph-as-policy/`](https://github.com/graph-robots/graph-as-policy) | A prompt | A robot policy, as a graph of skills |
| [open-robot-skills](#open-robot-skills) | [`open-robot-skills/`](https://github.com/graph-robots/open-robot-skills) | Nothing; Graph-as-Policy reads it | The skills and tools that policy graphs are built from |
| [agentic-self-learning](#agentic-self-learning) | [`agentic-self-learning/`](https://github.com/graph-robots/agentic-self-learning) | A RoboSimStudio task and an instruction | A policy graph, improved from simulation feedback |
| [ARISE Harness](#arise-harness) | [`arise-harness/`](https://github.com/XinyueZhuXY/ARISE-harness) | A prompt | A vision-based code program for a simulated task, checked on held-out scenes |
| [Agentic Data Curation](#agentic-data-curation) | [`agentic-data-curation/`](https://github.com/XinyueZhuXY/agentic-data-curation) | A prompt and a task's initial privileged code | Curated data and a policy trained on it |
| [VABAR](#vabar) | [`VABAR/`](https://github.com/BerkeleyAutomation/VABAR) | A task, and a policy or graph to run on it | Success rates on six benchmark task classes |

## Quick start

We provide a [setup guide](docs/setup.md) for cloning the toolkit and setting up each module. Alternatively, you can hand the whole job to a coding agent such as Claude Code or Codex by simply providing the following prompt:

```text
Set up https://github.com/ehehee/agentic-robotics-toolkit
and [what you want to do, for example: create a simulation for the video at [Your Video Path]].
```

The agent clones the toolkit and follows the setup guide for the one module the task needs. It works from [`AGENTS.md`](AGENTS.md), a map of the modules, and from the skills in [`.claude/skills/`](.claude/skills), one for each kind of task.

> [!TIP]
> 1. Already cloned? Open the agent in this folder and paste one of the module prompts below.
> 2. Not sure which module you need? Ask "What is this toolkit, and which part fits what I want to do?"
> 3. The agent is told to say what a step will download or cost, and to wait for your yes, before a long run.
> 4. It is told never to move a real robot until you confirm that specific run.

This repository and `arise-harness` are private, so you and your agent need access to both.

## RoboSimStudio

A coding agent rebuilds a real manipulation task in simulation from a video.

**Prompt**, given to the coding agent together with the video:

```text
Set up github.com/robosimstudio/robosimstudio and create a simulation for @wipe_the_bar.mov
```

**Input video**, `wipe_the_bar.mov`: two robot arms wipe a metal bar with a sponge. The preview plays at 4x; click it for the [full clip](media/robosimstudio_input_wipe_the_bar.mp4) (36 s).

[![Two robot arms wiping a metal bar with a sponge](media/robosimstudio_input_wipe_the_bar.gif)](media/robosimstudio_input_wipe_the_bar.mp4)

The prompt and the clip are from the [project page](https://robosimstudio.github.io/). The clip is the page's web version (1280x720, no sound), not the original `.mov`.

To use your own video, see the [install guide](https://github.com/robosimstudio/robosimstudio/blob/main/examples/install.md) and the [live studio guide](https://github.com/robosimstudio/robosimstudio/blob/main/examples/live/README.md).

## Graph-as-Policy

Agents turn a task sentence into a checked graph of robot skills, and the graph runs in simulation or on a real robot.

**Prompt**, as shown on the [project page](https://graph-robots.github.io/gap/):

```text
Pack all the grocery items into the basket.
```

**Input video:** none. This module takes only the prompt.

**Output**, for reference: the grocery-packing graph running on a real robot. The source clip is already sped up and the preview plays it 3x faster; click it for the [full clip](media/graph_as_policy_output_grocery_packing.mp4) (28 s).

[![A robot arm packing grocery items into a basket](media/graph_as_policy_output_grocery_packing.gif)](media/graph_as_policy_output_grocery_packing.mp4)

To generate the graph yourself, give the coding agent the wording that the [grocery example](https://github.com/graph-robots/graph-as-policy/tree/main/examples/grocery_packing) uses:

```text
Set up github.com/graph-robots/graph-as-policy, generate a graph for "Pick all the objects and place them in the basket" and run it in simulation.
```

The example generates it with Vertex and `gemini-3.1-pro-preview`, so this needs credentials for a model provider. It also needs [open-robot-skills](https://github.com/graph-robots/open-robot-skills) next to `graph-as-policy/`, which is where this toolkit puts it.

## open-robot-skills

The library that Graph-as-Policy builds graphs from: skill bundles (how to perceive, grasp and transport), tool bundles (models such as SAM3 and cuRobo) and policy bundles. Each bundle is one directory with a `SKILL.md`.

**Prompt**, given to the coding agent:

```text
What robot skills and tools are in this toolkit, and which of them can run on this machine?
```

**Input video:** none. This module has no run of its own: Graph-as-Policy finds the folder next to its own and reads it.

## agentic-self-learning

A coding agent writes a Graph-as-Policy policy, runs it on a RoboSimStudio task, reads structured feedback about what happened, and rewrites the policy.

**Prompt**, given to the coding agent:

```text
Set up github.com/graph-robots/agentic-self-learning and run self-learning on the cube_in_tray example.
```

**Input video:** none. This module takes a RoboSimStudio task and an instruction. In the example, one arm picks up a red cube and puts it in a tray.

The run starts a second agent session, which stops at a cost limit (`max_usd` in the config, 15.0 by default).

## ARISE Harness

ARISE Harness (AR Iterative Self-Improvement Harness) is a harness in which a coding agent writes a vision-based code program for a simulated robot task and refines it until it succeeds at a high success rate on held-out scenes.

**Prompt**, given to the coding agent:

```text
Set up github.com/XinyueZhuXY/ARISE-harness and write a vision-based code program for MimicGen Coffee.
```

**Input video:** none. This module takes only the prompt.

## Agentic Data Curation

A coding agent writes the initial privileged code for the task, collects demonstrations from it and trains the initial policy. It then improves the code, the data and the training recipe until the policy succeeds.

**Prompt**, given to the coding agent:

```text
Set up github.com/XinyueZhuXY/agentic-data-curation and run Agentic Data Curation on MimicGen Coffee.
```

**Input video:** none. This module takes only the prompt.

**Output**, for reference: on *MimicGen Coffee*, the initial policy jams the pod and cannot close the lid (left); after Agentic Data Curation, the policy inserts the pod and closes the lid (right). Click it for the [full clip](media/agentic_data_curation_output_coffee.mp4) (14 s).

[![MimicGen Coffee policy before and after Agentic Data Curation](media/agentic_data_curation_output_coffee.gif)](media/agentic_data_curation_output_coffee.mp4)

To evaluate a released policy without running Agentic Data Curation itself, ask instead:

```text
Set up github.com/XinyueZhuXY/agentic-data-curation and evaluate the released MimicGen Coffee policy.
```

## VABAR

A benchmark for robots that repeat one job across a known range of variation: six manipulation task classes (tool sorting, tool hanging, gear meshing, syringe packing, cable insertion, cable routing), each at two levels with 30 seeded instances. It runs on RoboSimStudio, and every task ships a scripted solution and reference Graph-as-Policy graphs.

**Prompt**, given to the coding agent:

```text
Set up github.com/BerkeleyAutomation/VABAR and run the scripted solution for a tool-hanging task, with video.
```

**Input video:** none. This module takes a task and a policy to run on it.

Running the reference graphs needs more than the scripted solutions do. VABAR's [`docs/running_graphs.md`](https://github.com/BerkeleyAutomation/VABAR/blob/main/docs/running_graphs.md) pins the revisions of open-robot-skills and Graph-as-Policy its graphs were measured with, and they are not the ones in this toolkit.

## Maintaining the toolkit

Each submodule is pinned to one commit. The setup guide says how to [update the modules](docs/setup.md#updating-the-modules), and [`docs/agent-acceptance.md`](docs/agent-acceptance.md) has prompts for checking that the agent guide still works afterwards.
