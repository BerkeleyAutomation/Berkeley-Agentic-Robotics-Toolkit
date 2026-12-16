# BART: A Berkeley Agentic Robotics Toolkit

<p align="center">
  <img src="media/IMG_7942.PNG" alt="BART, a Berkeley Agentic Robotics Toolkit, in six panels: RoboSimStudio rebuilds a real demonstration in physics simulation; Graph-as-Policy writes a task as a graph of skills and runs it on a robot; ARISE raises success from 24.7% to 95.0% over 36 policy versions; Agentic Data Curation turns mixed demonstrations into one consistent strategy; Agentic Gripper Design builds a task-specific gripper; VABAR shows its six task classes" width="100%">
</p>

## Requirements 
- Python 3.11+
- OS: Linux (x86-64, aarch64), Windows (x86-64), or macOS (CPU only)
- GPU: NVIDIA GPU (Turing or newer), driver R580 or newer (CUDA 13). No local CUDA Toolkit installation required. macOS runs on CPU.


## Getting started

Paste this into a coding agent such as [Claude Code](https://claude.com/claude-code) or Codex. Keep the one goal that is yours:

```text
Set up https://github.com/BerkeleyAutomation/Berkeley-Agentic-Robotics-Toolkit.


I want to 🌟
- Real-to-sim: create a simulation of the task in the video at [Your Video Path].

- Code generation: write a robot policy for "Pack all the grocery items into the basket".

- Self-improvement: run agentic self-learning on the cube_in_tray / MimicGen Coffee and report the success rate

- Data curation: train a imitation learning policy in simulation with agents.

- Hardware design: design a gripper that retrieves objects from the bottom of a water tank.

- Benchmarking: run my coding agent for a VABAR tool-hanging task.

- Not sure yet: explain what each part does and which parts can run here.
```

The agent follows [`AGENTS.md`](AGENTS.md) and the [setup guide](docs/setup.md). 

## Table of contents

- [Getting started](#getting-started)
- [Features](#features)
  - [Real-to-sim](#real-to-sim)
  - [Code generation](#code-generation)
  - [Self-improvement](#self-improvement)
  - [Data curation](#data-curation)
  - [Hardware design](#hardware-design)
  - [Benchmarking](#benchmarking)
- [Citation](#citation)
- [Contributing](#contributing)
- [License](#license)

## Features

| What you can do | Module | Input | Output |
|---|---|---|---|
| [Real-to-sim](#real-to-sim) | [RoboSimStudio](https://github.com/robosimstudio/robosimstudio) | A video and a prompt | A physics simulation of the task |
| [Code generation](#code-generation) | [Graph-as-Policy](https://github.com/graph-robots/graph-as-policy) | A prompt | A robot policy, as a graph of skills |
| | [open-robot-skills](https://github.com/graph-robots/open-robot-skills) | Nothing; Graph-as-Policy reads it | The skills and tools that policy graphs are built from |
| [Self-improvement](#self-improvement) | [agentic-self-learning](https://github.com/graph-robots/agentic-self-learning) | A RoboSimStudio task and an instruction | A policy graph, improved from simulation feedback |
| | [ARISE Harness](https://github.com/XinyueZhuXY/ARISE-harness) | A prompt | A vision-based code program for a simulated task, checked on held-out scenes |
| [Data curation](#data-curation) | [Agentic Data Curation](https://github.com/XinyueZhuXY/agentic-data-curation) | A prompt and a task's initial privileged code | Curated data and a policy trained on it |
| [Hardware design](#hardware-design) | [Agentic Gripper Design](https://agentic-design.github.io/) | A task description, models of the objects and environment, and success criteria | A gripper mechanism and the control code that operates it |
| [Benchmarking](#benchmarking) | [VABAR](https://github.com/BerkeleyAutomation/VABAR) | A task, and a policy or graph to run on it | Success rates on six benchmark task classes |

### Real-to-sim

**[RoboSimStudio](https://robosimstudio.github.io/)** rebuilds a real manipulation task in simulation from a video.

<p align="center">
  <a href="media/robosimstudio_real_to_sim_wipe_the_bar.mp4"><img src="media/robosimstudio_real_to_sim_wipe_the_bar.gif" alt="A real robot wiping a bar with a sponge; the picture wipes across to the simulation of the same scene, then to a multiphysics view with force arrows and a pressure heat map on the sponge" width="75%"></a>
</p>

From the [input video](media/robosimstudio_input_wipe_the_bar.mp4) of two robot arms wiping a bar with a sponge, to the simulation rebuilt from it, to its multiphysics view: rigid grippers, a soft sponge, and the contact force and pressure between them. Cut from the [RoboSimStudio](https://robosimstudio.github.io/) teaser.

<p align="center">
  <img src="media/real2sim2real_720.gif" alt="Card stacking from a human demonstration, to simulation, to two robot arms on the real workcell" width="75%">
</p>

Card stacking from a human demonstration (4×), to simulation (4×), to the real robot (5×).

### Code generation

**[Graph-as-Policy](https://graph-robots.github.io/gap/)** turns a task sentence into a checked graph of robot skills, and runs the graph in simulation or on a real robot. **[open-robot-skills](https://github.com/graph-robots/open-robot-skills)** is the library of skill and tool bundles the graphs are built from.

<p align="center">
  <a href="media/graph_as_policy_output_syringe_packing.mp4"><img src="media/graph_as_policy_output_syringe_packing.gif" alt="Two robot arms putting syringes into a sharps box: one holds the box, the other picks the syringes from a tray" width="75%"></a>
</p>

A policy graph putting five syringes into a sharps box on a real two-arm robot (video sped up). A coding agent wrote the graph and refined it over real runs with human feedback; Graph-as-Policy runs it.

<details>
<summary>Show the policy graph</summary>

<p align="center">
  <img src="media/graph_as_policy_syringe_packing_graph.svg" alt="The policy graph: stages look, choose, approach, grasp, lift, carry and drop, looping back to choose until no syringe is left, then finish; the recovery stages skip_it, put_back and let_go return to choose" width="100%">
</p>

Each grey box is a stage with its main steps; green routes are the normal flow, and red routes are taken when a stage fails.

</details>

### Self-improvement

**[agentic-self-learning](https://graph-robots.github.io/agentic-self-learning/)** is a controlled study of self-learning, in which a coding agent writes a policy graph, runs it on a simulation task, reads structured feedback about what happened, and rewrites it.

<p align="center">
  <a href="https://graph-robots.github.io/agentic-self-learning/"><img src="media/agentic_self_learning_learning_curves.png" alt="Held-out success and stage reward over self-learning iterations on seven tasks" width="100%"></a>
</p>

Held-out success (top) and stage reward (bottom) over self-learning iterations, on four MimicGen and three VABAR tasks. Purple then red is a curriculum that starts from privileged state and switches to perception at the dotted line; blue is perception only. Figure 10 of the [paper](https://arxiv.org/abs/2611.09030).

**[ARISE Harness](https://github.com/XinyueZhuXY/ARISE-harness)** is an effective harness for improving robot programs, in which a coding agent writes a vision-based code program for a simulated robot task and refines it until it succeeds at a high success rate on held-out scenes.

<p align="center">
  <a href="media/arise_harness_practice.mp4"><img src="media/arise_harness_practice.gif" alt="A robot arm repeatedly practising placing a square nut on a peg, next to a success-rate curve rising to 100%" width="75%"></a>
</p>

The robot practises *MimicGen Square* again and again until it succeeds reliably.

### Data curation

**[Agentic Data Curation](https://xinyuezhu.com/agentic-data-curation/)** is a fully autonomous pipeline in which a coding agent writes privileged code for the task, collects demonstrations and trains a policy, then refines the code, the data and the training recipe to maximize policy success.

<p align="center">
  <a href="media/agentic_data_curation_output_coffee.mp4"><img src="media/agentic_data_curation_output_coffee.gif" alt="MimicGen Coffee policy before and after Agentic Data Curation" width="75%"></a>
</p>

On *MimicGen Coffee*, the initial policy jams the pod and cannot close the lid (left); after Agentic Data Curation, the policy inserts the pod and closes the lid (right).

### Hardware design

**[Agentic Gripper Design](https://agentic-design.github.io/)** (AGCCD) designs a gripper and its controller together: from a task description, agents build an underactuated mechanism for a parallel-jaw gripper and the control code that operates it, trace failures in simulation to their causes, and revise both. Its code is not public yet, so the toolkit has no folder for it.

<p align="center">
  <a href="https://agentic-design.github.io/"><img src="media/agentic_gripper_design_overview.png" alt="AGCCD overview: from a text description and an environment, an agent adds a scissor, a latch, jaws and a spring to a bare gripper and writes its control code; the result runs in simulation and on a real robot" width="100%"></a>
</p>

Asked for a gripper that retrieves objects from the bottom of a water tank, the agent adds a scissor linkage, a latch, jaws and a spring to a bare gripper and writes its control code; the design runs in simulation, then on a real robot. The overview figure of the [paper](https://agentic-design.github.io/assets/paper/agccd.pdf).

### Benchmarking

**[VABAR](https://berkeleyautomation.github.io/vabar-website/)** is a benchmark of six manipulation task classes (tool sorting, tool hanging, gear meshing, syringe packing, cable insertion, cable routing), each at two levels with 30 seeded instances. It runs on RoboSimStudio, and every task ships a scripted solution and reference policy graphs.

<p align="center">
  <a href="https://berkeleyautomation.github.io/vabar-website/"><img src="media/vabar_task_classes.jpg" alt="The six VABAR task classes: tool sorting, tool hanging, gear meshing, syringe packing, cable insertion and cable routing" width="75%"></a>
</p>

The six task classes; the [project page](https://berkeleyautomation.github.io/vabar-website/) has a video of each.

## Citation

If you use a component, please cite its paper. open-robot-skills and ARISE Harness have no paper of their own.

| Component | Paper |
|---|---|
| RoboSimStudio | [RoboSimStudio: An Interactive Toolkit for Rapid Real2Sim of Robot Manipulation Tasks](https://arxiv.org/abs/2610.18835) |
| Graph-as-Policy | [GaP: A Graph-as-Policy Multi-Agent Self-Learning Harness for Variational Automation (VA) Tasks](https://arxiv.org/abs/2607.05369), CoRL 2026 |
| agentic-self-learning | [A Controlled Study of Models, Skills, Feedback, and Curriculum in Agentic Robotics](https://arxiv.org/abs/2611.09030) |
| Agentic Data Curation | [Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates](https://arxiv.org/abs/2612.06252) |
| VABAR | [VABAR: A Variational Automation Benchmark for Agentic Robotics](https://berkeleyautomation.github.io/vabar-website/), under review |
| Agentic Gripper Design | [AGCCD: Agentic Gripper and Controller Co-Design with Causal Failure Tracing](https://agentic-design.github.io/), preprint |

<details>
<summary>BibTeX</summary>

```bibtex
@misc{robosimstudio2026,
  title         = {RoboSimStudio: An Interactive Toolkit for Rapid Real2Sim of Robot Manipulation Tasks},
  author        = {Chen, Kaiyuan and Xie, Shuangyu and Yoo, Uksang and Zhu, Xinyue and Magner, Cael and Zhu, Alvin and Kim, Daehwa and Heiden, Eric and Coumans, Erwin and Macklin, Miles and Huang, Spencer and Goldberg, Ken},
  year          = {2026},
  eprint        = {2610.18835},
  archivePrefix = {arXiv},
  url           = {https://arxiv.org/abs/2610.18835},
}

@inproceedings{chen2026gap,
  title     = {GaP: A Graph-as-Policy Multi-Agent Self-Learning Harness
               for Variational Automation (VA) Tasks},
  author    = {Chen, Kaiyuan and Xie, Shuangyu and Fu, Letian and Yu, Justin and
               Pacini, William and Bajamahal, Sandeep and Kim, Hudson and
               Drake, Jaimyn and Kim, Daehwa and Xue, Haoru and Francis, Jonathan and
               Juette, Christian and Schaldenbrand, Peter and Seker, Muhammet Yunus and
               Wickramarachchi, Ruwan and Yoo, Uksang and Wang, Guanzhi and
               Murali, Adithyavairavan and Sundaralingam, Balakumar and
               Sastry, S. Shankar and Huang, Spencer and Zhu, Yuke and
               Fan, Linxi and Goldberg, Ken},
  booktitle = {Conference on Robot Learning (CoRL)},
  year      = {2026},
  url       = {https://arxiv.org/abs/2607.05369}
}

@misc{chen2026controlled,
  title         = {A Controlled Study of Models, Skills, Feedback, and Curriculum in Agentic Robotics},
  author        = {Chen, Kaiyuan and Zhu, Xinyue and Xie, Shuangyu and Yoo, Uksang and Luong, Thi Thu Phuong and Gualtieri, Marcus and Juette, Christian and Ren, Liu and Huang, Spencer and Goldberg, Ken},
  year          = {2026},
  eprint        = {2611.09030},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
  url           = {https://arxiv.org/abs/2611.09030}
}

@article{agenticdatacuration2026,
  title  = {Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates},
  author = {Zhu, Xinyue and Xie, Shuangyu and Chen, Kaiyuan and Yoo, Uksang and
            Zhu, Yuke and Fan, Linxi and Huang, Spencer and Goldberg, Ken},
  url    = {https://arxiv.org/abs/2612.06252},
  year   = {2026}
}

@inproceedings{xie2027vabar,
  title     = {{VABAR}: A Variational Automation Benchmark for Agentic Robotics},
  author    = {Xie, Shuangyu and Chen, Kaiyuan and Yoo, Uksang and Zhu, Xinyue and Shen, Meadow and
               Drake, Jaimyn and Solowjow, Eugen and Gulich, Lionel and Millane, Alexander and
               Cathomen, Rafael and Stuyck, Tuur and Subramanian, Sangeeta and Pan, Yichao and
               McGowan, Bruce and Benedict, Michael and Fan, Linxi and Zhu, Yuke and Huang, Spencer and
               Goldberg, Ken},
  booktitle = {IEEE International Conference on Robotics and Automation (ICRA)},
  year      = {2027},
  note      = {Under review}
}

@misc{yoo2026agccd,
  title  = {AGCCD: Agentic Gripper and Controller Co-Design with Causal Failure Tracing},
  author = {Yoo, Uksang and Kourakin, Anton and Zhu, Alvin and Chen, Kaiyuan and
            Xie, Shuangyu and Magner, Cael and Goldberg, Ken},
  year   = {2026},
  note   = {Preprint},
  url    = {https://agentic-design.github.io/}
}
```

</details>

## Contributing

Contributions to a module go to that module's own repository; its README says how. New robot skills and tools go to [open-robot-skills](https://github.com/graph-robots/open-robot-skills). For the toolkit itself (this README, `AGENTS.md`, the skills in `.claude/skills/` and `docs/`), open a pull request here and rerun the [acceptance prompts](docs/agent-acceptance.md).

## License

Each module has its own license, in its folder: Apache-2.0 for RoboSimStudio, Graph-as-Policy, open-robot-skills, agentic-self-learning and VABAR; MIT for ARISE Harness and Agentic Data Curation. The simulators, models, weights and assets they build on keep their own licenses.
