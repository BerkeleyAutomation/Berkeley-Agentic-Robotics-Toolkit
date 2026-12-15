# Agentic Robotics Toolkit

One repository for four modules, each a git submodule. To use one, open a coding agent such as Claude Code in this folder and paste its prompt below.

| Module | Folder | Input | Output |
|---|---|---|---|
| [RoboSimStudio](#robosimstudio) | [`robosimstudio/`](https://github.com/robosimstudio/robosimstudio) | A video and a prompt | A physics simulation of the task |
| [Graph-as-Policy](#graph-as-policy) | [`graph-as-policy/`](https://github.com/graph-robots/graph-as-policy) | A prompt | A robot policy, as a graph of skills |
| [ARISE Harness](#arise-harness) | [`arise-harness/`](https://github.com/XinyueZhuXY/ARISE-harness) | A prompt | A vision-based code program for a simulated task, checked on held-out scenes |
| [Agentic Data Curation](#agentic-data-curation) | [`agentic-data-curation/`](https://github.com/XinyueZhuXY/agentic-data-curation) | A prompt and a task's initial privileged code | Curated data and a policy trained on it |

## Get the code

```bash
git clone --recurse-submodules https://github.com/ehehee/agentic-robotics-toolkit.git
```

If you already cloned without the submodules:

```bash
git submodule update --init --recursive
```

This repository and `arise-harness` are private, so you need access to both. Each module has its own setup; follow the README in its folder.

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

To generate the graph yourself, the [grocery example](https://github.com/graph-robots/graph-as-policy/tree/main/examples/grocery_packing) uses a differently worded prompt:

```bash
uv run gap generate "Pick all the objects and place them in the basket" \
    --provider vertex --model gemini-3.1-pro-preview
```

This also needs [open-robot-skills](https://github.com/graph-robots/open-robot-skills), cloned next to `graph-as-policy/`, and credentials for a model provider.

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

To evaluate a released policy without running an agent, run `bash try.sh` in the module's folder.

## Update the modules

Each submodule is pinned to one commit. To move all four to the latest `main`:

```bash
git submodule update --remote
git commit -am "Update modules"
```
