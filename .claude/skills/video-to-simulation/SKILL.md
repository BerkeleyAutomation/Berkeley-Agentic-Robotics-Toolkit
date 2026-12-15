---
name: video-to-simulation
description: Rebuilds a real robot manipulation task in physics simulation from a video, photo or demonstration, using RoboSimStudio. Use when the person gives a video or photo of a task and wants a simulation, a digital twin or a real-to-sim scene, asks to simulate cloth, rope, sponges, liquids or other deformable things, or asks to set up or try RoboSimStudio.
---

# Video to simulation, with RoboSimStudio

Work in `robosimstudio/`. Its own instructions are the method; this page says
how to reach them from the toolkit.

## Read first

1. `robosimstudio/AGENTS.md`: the packages and the checks.
2. `robosimstudio/examples/live/AGENTS.md`, whole, before the first edit to a
   scene: how to work the live page, and what a finished twin is.
3. `robosimstudio/examples/live/REFERENCE.md`: every `./ctl` command, output
   file, frame and unit. `./ctl <command> --help` gives a command's flags.

## Set up

Python 3.12 on Linux x86-64. A GPU is optional. From `robosimstudio/`:

```bash
uv run examples/00_getting_started/00_hello_world.py    # builds the environment on first run
```

Without an NVIDIA GPU, or with one that has no RT cores, leave out the 1.8 GB
path tracer:

```bash
export UV_NO_GROUP=rtx
uv run --extra cpu examples/00_getting_started/00_hello_world.py
```

`robosimstudio/examples/install.md` lists which materials run without a GPU.

## Build a twin from the person's clip

```bash
cd robosimstudio/examples/live
./ctl new <name> --ref <path to the clip>    # makes twins/<name>/ and copies the clip into its ref/
cd twins/<name>
CUDA_VISIBLE_DEVICES=<idle gpu> ./ctl up     # starts the page and prints its URL
```

Then edit `twins/<name>/scene.py`. The page rebuilds it on every save, and
`./ctl status --wait` says when. Give the person the page's URL so they can
watch and drag things. On a remote machine they need an SSH tunnel to the port.

To try the flow without a clip of their own, use the toolkit's reference input,
`media/robosimstudio_input_wipe_the_bar.mp4` (two arms wiping a metal bar with
a sponge).

## Done means

`examples/live/AGENTS.md` defines a finished twin: the picture matches the clip
through a calibrated camera, the robot moves things only through its fingers'
contact, and a `routine` does what the clip shows. Report against those three,
with the pictures and the `./ctl physics` result, and name every departure. A
scene that merely builds is not a finished twin.

## What comes next

- A task with a goal and scoring, for a policy to be measured on:
  `robosimstudio/examples/06_tasks/`.
- A policy graph on that task: `robosimstudio/examples/07_policies/` (run with
  `uv run --extra gap`), or the `self-learning-in-simulation` skill to have an
  agent write and improve one.
