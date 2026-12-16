# Agentic Robotics Toolkit


## Getting started

Paste this into a coding agent such as [Claude Code](https://claude.com/claude-code) or Codex. Keep the one goal that is yours:

```text
Set up https://github.com/ehehee/agentic-robotics-toolkit.


I want to 🌟
- Real-to-sim: create a simulation of the task in the video at [Your Video Path].

- Code generation: write a robot policy for "Pack all the grocery items into the basket".

- Self-improvement: run agentic self-learning on the cube_in_tray / MimicGen Coffee and report the success rate

- Data curation: train a immitation learning policy in simulation with agents.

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
| [Benchmarking](#benchmarking) | [VABAR](https://github.com/BerkeleyAutomation/VABAR) | A task, and a policy or graph to run on it | Success rates on six benchmark task classes |

### Real-to-sim

**RoboSimStudio** rebuilds a real manipulation task in simulation from a video.

[Code](https://github.com/robosimstudio/robosimstudio) · [Paper](https://arxiv.org/abs/2610.18835) · [Website](https://robosimstudio.github.io/)

<p align="center">
  <a href="media/robosimstudio_input_wipe_the_bar.mp4"><img src="media/robosimstudio_input_wipe_the_bar.gif" alt="Two robot arms wiping a metal bar with a sponge" width="75%"></a>
</p>

An input video: two robot arms wipe a metal bar with a sponge. The preview plays at 4x; the [full clip](media/robosimstudio_input_wipe_the_bar.mp4) (36 s) is from the [project page](https://robosimstudio.github.io/).

### Code generation

**Graph-as-Policy** turns a task sentence into a checked graph of robot skills, and runs the graph in simulation or on a real robot. **open-robot-skills** is the library of skill and tool bundles the graphs are built from.

[Code](https://github.com/graph-robots/graph-as-policy) · [Paper](https://arxiv.org/abs/2607.05369) · [Website](https://graph-robots.github.io/gap/)

<p align="center">
  <a href="media/graph_as_policy_output_grocery_packing.mp4"><img src="media/graph_as_policy_output_grocery_packing.gif" alt="A robot arm packing grocery items into a basket" width="75%"></a>
</p>

The output for "Pack all the grocery items into the basket", running on a real robot. The source is already sped up and the preview plays it 3x faster; the [full clip](media/graph_as_policy_output_grocery_packing.mp4) (28 s) is from the [project page](https://graph-robots.github.io/gap/).

### Self-improvement

**agentic-self-learning**: a controlled study of self-learning, where a coding agent writes a policy graph, runs it on a simulation task, reads structured feedback about what happened, and rewrites it.

[Code](https://github.com/graph-robots/agentic-self-learning) · [Paper](https://arxiv.org/abs/2611.09030) · [Website](https://graph-robots.github.io/agentic-self-learning/)

<p align="center">
  <a href="https://graph-robots.github.io/agentic-self-learning/"><img src="media/agentic_self_learning_learning_curves.png" alt="Held-out success and stage reward over self-learning iterations on seven tasks" width="100%"></a>
</p>

Held-out success (top) and stage reward (bottom) over self-learning iterations, on four MimicGen and three VABAR tasks. Purple then red is a curriculum that starts from privileged state and switches to perception at the dotted line; blue is perception only. Figure 10 of the [paper](https://arxiv.org/abs/2611.09030).

**ARISE Harness**: an effective harness for improving robot programs, where a coding agent writes a vision-based code program for a simulated robot task and refines it until it succeeds at a high success rate on held-out scenes.

[Code](https://github.com/XinyueZhuXY/ARISE-harness)

<p align="center">
  <a href="media/arise_harness_practice.mp4"><img src="media/arise_harness_practice.gif" alt="A robot arm repeatedly practising placing a square nut on a peg, next to a success-rate curve rising to 100%" width="75%"></a>
</p>

The robot practises *MimicGen Square* again and again until it succeeds reliably.

### Data curation

**Agentic Data Curation**: fully autonomously, a coding agent writes privileged code for the task, collects demonstrations and trains a policy, then refines the code, the data and the training recipe to maximize policy success.

[Code](https://github.com/XinyueZhuXY/agentic-data-curation) · [Paper](https://arxiv.org/abs/2612.06252) · [Website](https://xinyuezhu.com/agentic-data-curation/)

<p align="center">
  <a href="media/agentic_data_curation_output_coffee.mp4"><img src="media/agentic_data_curation_output_coffee.gif" alt="MimicGen Coffee policy before and after Agentic Data Curation" width="75%"></a>
</p>

On *MimicGen Coffee*, the initial policy jams the pod and cannot close the lid (left); after Agentic Data Curation, the policy inserts the pod and closes the lid (right). [Full clip](media/agentic_data_curation_output_coffee.mp4) (14 s).

### Benchmarking

**VABAR**: six manipulation task classes (tool sorting, tool hanging, gear meshing, syringe packing, cable insertion, cable routing), each at two levels with 30 seeded instances. It runs on RoboSimStudio, and every task ships a scripted solution and reference policy graphs.

[Code](https://github.com/BerkeleyAutomation/VABAR) · [Website](https://berkeleyautomation.github.io/vabar-website/)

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
```

</details>

## Contributing

Contributions to a module go to that module's own repository; its README says how. New robot skills and tools go to [open-robot-skills](https://github.com/graph-robots/open-robot-skills). For the toolkit itself (this README, `AGENTS.md`, the skills in `.claude/skills/` and `docs/`), open a pull request here and rerun the [acceptance prompts](docs/agent-acceptance.md).

## License

Each module has its own license, in its folder: Apache-2.0 for RoboSimStudio, Graph-as-Policy, open-robot-skills, agentic-self-learning and VABAR; MIT for ARISE Harness and Agentic Data Curation. The simulators, models, weights and assets they build on keep their own licenses.
