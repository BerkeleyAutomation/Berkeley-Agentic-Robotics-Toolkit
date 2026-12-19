<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/bart_logo_dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="media/bart_logo_light.svg">
    <img alt="BART: Berkeley Agentic Robotics Toolkit" src="media/bart_logo_light.svg" width="340">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-beta-orange" alt="Status: Beta">
  <img src="https://img.shields.io/badge/%F0%9F%9A%A7-under%20construction-yellow" alt="Under construction">
</p>

<p align="center">
  <a href="media/bart_splash_card_stacking.mp4"><img src="media/bart_splash_card_stacking.webp" alt="Two robot arms on a real workcell stacking playing cards one after another, with a running count of cards stacked" width="70%"></a>
</p>

<div align="center">
<table>
  <tr>
    <td align="center" width="220"><b>96% success</b><br><sub>48/50 sequential stacks</sub></td>
    <td align="center" width="220"><b>15 s cycle time</b><br><sub>240 cards/hour</sub></td>
  </tr>
</table>
</div>

<p align="center"><sub>Card stacking on a real two-arm workcell, 50 cards in a row (video at 20×).</sub></p>

> **Beta version, under construction.** Modules, docs and interfaces may change.

## Overview

<p align="center">
  <img src="media/IMG_7942.PNG" alt="BART, the Berkeley Agentic Robotics Toolkit, in six panels: RoboSimStudio rebuilds a real demonstration in physics simulation; Graph-as-Policy writes a task as a graph of skills and runs it on a robot; ARISE raises success from 24.7% to 95.0% over 36 policy versions; Agentic Data Curation turns mixed demonstrations into one consistent strategy; Agentic Gripper Design builds a task-specific gripper; VABAR shows its six task classes" width="100%">
</p>

BART is a collection of open tools for **agentic robotics**: coding agents that build simulations, write robot policies, improve them from feedback, curate training data and design hardware. Give your agent a goal, and it picks the module that fits and sets it up. BART is developed by [Berkeley AUTOLab](https://autolab.berkeley.edu/) and collaborators. For the ideas behind it, see the [Agentic Robotics website](https://berkeleyautomation.github.io/agentic-robotics/).

## Requirements 
- Python 3.11+
- OS: Linux (x86-64, aarch64)
- GPU: NVIDIA GPU (Turing or newer), driver R580 or newer (CUDA 13). No local CUDA Toolkit installation required.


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

- [Overview](#overview)
- [Getting started](#getting-started)
- [Features](#features)
  - [Real-to-sim](#real-to-sim)
  - [Code generation](#code-generation)
  - [Self-improvement](#self-improvement)
  - [Data curation](#data-curation)
  - [Hardware design](#hardware-design)
  - [Benchmarking](#benchmarking)
- [Citation](#citation)
- [Contributors](#contributors)
- [Sponsors](#sponsors)
- [Contributing](#contributing)
- [License](#license)

## Features

| What you can do | Module | Input | Output |
|---|---|---|---|
| [Real-to-sim](#real-to-sim) | [RoboSimStudio](https://github.com/robosimstudio/robosimstudio) | A video and a prompt | A physics simulation of the task |
| [Code generation](#code-generation) | [Graph-as-Policy](https://github.com/graph-robots/graph-as-policy) | A prompt | A robot policy, as a graph of skills |
| | [open-robot-skills](https://github.com/graph-robots/open-robot-skills) | Nothing; Graph-as-Policy reads it | The skills and tools that policy graphs are built from |
| | GaP1.5 *ongoing* (repo: *coming soon*) | A prompt | A robot policy, as a graph of skills |
| | [Agentic WAM (AW-0)](https://github.com/ZhuoyangLiu2005/agentic-wam) *ongoing* | Camera images, robot joint state and an instruction | Robot actions, denoised together with code and future video |
| [Self-improvement](#self-improvement) | [agentic-self-learning](https://github.com/graph-robots/agentic-self-learning) | A RoboSimStudio task and an instruction | A policy graph, improved from simulation feedback |
| | [ARISE Harness](https://github.com/YolandaXZhu/ARISE-harness) | A prompt | A vision-based code program for a simulated task, checked on held-out scenes |
| | [RPG](https://rpg-robot.github.io) *ongoing* (repo: *coming soon*) | An offline robot-manipulation dataset | A skill library and system prompt, refined through simulation practice |
| [Data curation](#data-curation) | [Agentic Data Curation](https://github.com/YolandaXZhu/agentic-data-curation) | A prompt and a task's initial privileged code | Curated data and a policy trained on it |
| [Hardware design](#hardware-design) | [Agentic Gripper Design](https://agentic-design.github.io/) | A task description, models of the objects and environment, and success criteria | A gripper mechanism and the control code that operates it |
| [Benchmarking](#benchmarking) | [VABAR](https://github.com/BerkeleyAutomation/VABAR) | A task, and a policy or graph to run on it | Success rates on six benchmark task classes |

*Ongoing* projects are not set up by this toolkit yet: they have no folder here.

### Real-to-sim

**[RoboSimStudio](https://robosimstudio.github.io/)** rebuilds a real manipulation task in simulation from a video.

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

**[ARISE Harness](https://github.com/YolandaXZhu/ARISE-harness)** is an effective harness for improving robot programs, in which a coding agent writes a vision-based code program for a simulated robot task and refines it until it succeeds at a high success rate on held-out scenes.

<p align="center">
  <a href="media/arise_harness_practice.mp4"><img src="media/arise_harness_practice.gif" alt="A robot arm repeatedly practising placing a square nut on a peg, next to a success-rate curve rising to 100%" width="75%"></a>
</p>

The robot practises *MimicGen Square* again and again until it succeeds reliably.

### Data curation

**[Agentic Data Curation](https://yolandaxzhu.com/agentic-data-curation/)** is a fully autonomous pipeline in which a coding agent writes privileged code for the task, collects demonstrations and trains a policy, then refines the code, the data and the training recipe to maximize policy success.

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
| GaP1.5 | Ongoing; paper to be announced |
| RPG | [Reconstruct, Practice, Go Real: Guided Self-Improvement for Embodied Agents](https://arxiv.org/abs/2610.02204), ongoing |
| Agentic WAM (AW-0) | [Agentic World Action Models](https://arxiv.org/abs/2610.30136), ongoing |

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

@misc{wang2026rpg,
  title         = {Reconstruct, Practice, Go Real: Guided Self-Improvement for Embodied Agents},
  author        = {Yen-Jen Wang and Haozhe Jiang and Shuying Deng and Haoru Xue and Weirui Ye and Rocky Duan and Nika Haghtalab and S. Shankar Sastry and Pieter Abbeel and Haozhi Qi},
  year          = {2026},
  eprint        = {2610.02204},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
  url           = {https://arxiv.org/abs/2610.02204},
}

@misc{liu2026agenticworldactionmodels,
  title         = {Agentic World Action Models},
  author        = {Zhuoyang Liu and Dantong Niu and Botong Zhang and Boning Shao and Jing Wang and Ruijie Zheng and Yuvan Sharma and Runyu Lu and Jiaming Liu and Renrui Zhang and Roei Herzig and Yutong Bai and Ken Goldberg and Danfei Xu and Yuke Zhu and Guanzhi Wang and Linxi "Jim" Fan and Trevor Darrell},
  year          = {2026},
  eprint        = {2610.30136},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
  url           = {https://arxiv.org/abs/2610.30136},
}
```

</details>

## Contributors

The Berkeley authors of the papers and ongoing projects in BART. Each paper's full author list is under [Citation](#citation).

<p align="center">
  <a href="https://keplerc.github.io"><img src="media/contributors/kaiyuan-chen.webp" width="52" alt="Kaiyuan Chen" title="Kaiyuan Chen"></a>
  <a href="https://ehehee.github.io/"><img src="media/contributors/shuangyu-xie.webp" width="52" alt="Shuangyu Xie" title="Shuangyu Xie"></a>
  <a href="https://uksangyoo.github.io/"><img src="media/contributors/uksang-yoo.webp" width="52" alt="Uksang Yoo" title="Uksang Yoo"></a>
  <a href="https://yolandaxzhu.com/"><img src="media/contributors/xinyue-zhu.webp" width="52" alt="Yolanda X. Zhu" title="Yolanda X. Zhu"></a>
  <a href="https://alvinzhu.org/"><img src="media/contributors/alvin-zhu.webp" width="52" alt="Alvin Zhu" title="Alvin Zhu"></a>
  <img src="media/contributors/jaimyn-drake.webp" width="52" alt="Jaimyn Drake" title="Jaimyn Drake">
  <a href="https://uynitsuj.github.io"><img src="media/contributors/justin-yu.webp" width="52" alt="Justin Yu" title="Justin Yu"></a>
  <a href="https://max-fu.github.io"><img src="media/contributors/letian-fu.webp" width="52" alt="Letian Fu" title="Letian Fu"></a>
  <a href="https://ocf.berkeley.edu/~cael"><img src="media/contributors/cael-magner.webp" width="52" alt="Cael Magner" title="Cael Magner"></a>
  <a href="https://github.com/akourakin"><img src="media/contributors/anton-kourakin.webp" width="52" alt="Anton Kourakin" title="Anton Kourakin"></a>
  <a href="https://github.com/meadowshn"><img src="media/contributors/meadow-shen.webp" width="52" alt="Meadow Shen" title="Meadow Shen"></a>
  <a href="https://daehwakim.com/"><img src="media/contributors/daehwa-kim.webp" width="52" alt="Daehwa Kim" title="Daehwa Kim"></a>
  <a href="https://haoruxue.github.io/"><img src="media/contributors/haoru-xue.webp" width="52" alt="Haoru Xue" title="Haoru Xue"></a>
  <a href="https://yenjen.me/"><img src="media/contributors/yen-jen-wang.webp" width="52" alt="Yen-Jen Wang" title="Yen-Jen Wang"></a>
  <br>
  <a href="https://astro-eric.github.io/"><img src="media/contributors/haozhe-jiang.webp" width="52" alt="Haozhe Jiang" title="Haozhe Jiang"></a>
  <a href="https://shuyingdeng.github.io/"><img src="media/contributors/shuying-deng.webp" width="52" alt="Shuying Deng" title="Shuying Deng"></a>
  <a href="https://zhuoyang-liu.github.io/"><img src="media/contributors/zhuoyang-liu.webp" width="52" alt="Zhuoyang Liu" title="Zhuoyang Liu"></a>
  <a href="https://dantong88.github.io/"><img src="media/contributors/dantong-niu.webp" width="52" alt="Dantong Niu" title="Dantong Niu"></a>
  <a href="https://boning-shao.github.io/"><img src="media/contributors/boning-shao.webp" width="52" alt="Boning Shao" title="Boning Shao"></a>
  <a href="https://roeiherz.github.io/"><img src="media/contributors/roei-herzig.webp" width="52" alt="Roei Herzig" title="Roei Herzig"></a>
  <a href="https://yutongbai.com/"><img src="media/contributors/yutong-bai.webp" width="52" alt="Yutong Bai" title="Yutong Bai"></a>
  <a href="https://people.eecs.berkeley.edu/~nika/"><img src="media/contributors/nika-haghtalab.webp" width="52" alt="Nika Haghtalab" title="Nika Haghtalab"></a>
  <a href="https://haozhi.io/"><img src="media/contributors/haozhi-qi.webp" width="52" alt="Haozhi Qi" title="Haozhi Qi"></a>
  <a href="https://people.eecs.berkeley.edu/~sastry/"><img src="media/contributors/s-shankar-sastry.webp" width="52" alt="S. Shankar Sastry" title="S. Shankar Sastry"></a>
  <a href="https://people.eecs.berkeley.edu/~pabbeel/"><img src="media/contributors/pieter-abbeel.webp" width="52" alt="Pieter Abbeel" title="Pieter Abbeel"></a>
  <a href="https://people.eecs.berkeley.edu/~trevor/"><img src="media/contributors/trevor-darrell.webp" width="52" alt="Trevor Darrell" title="Trevor Darrell"></a>
  <a href="https://goldberg.berkeley.edu/"><img src="media/contributors/ken-goldberg.webp" width="52" alt="Ken Goldberg" title="Ken Goldberg"></a>
</p>

Thanks to our collaborators at NVIDIA, Bosch, Amazon FAR, MIT and the University of Pennsylvania.

<p align="center">
  <a href="https://www.linkedin.com/in/botong-zhang/"><img src="media/contributors/botong-zhang.webp" width="52" alt="Botong Zhang" title="Botong Zhang"></a>
  <a href="https://zrrskywalker.github.io/"><img src="media/contributors/renrui-zhang.webp" width="52" alt="Renrui Zhang" title="Renrui Zhang"></a>
  <a href="https://yewr.github.io/"><img src="media/contributors/weirui-ye.webp" width="52" alt="Weirui Ye" title="Weirui Ye"></a>
  <a href="https://guanzhi.me/"><img src="media/contributors/guanzhi-wang.webp" width="52" alt="Guanzhi Wang" title="Guanzhi Wang"></a>
  <a href="https://faculty.cc.gatech.edu/~danfei/"><img src="media/contributors/danfei-xu.webp" width="52" alt="Danfei Xu" title="Danfei Xu"></a>
  <a href="http://mmacklin.com"><img src="media/contributors/miles-macklin.webp" width="52" alt="Miles Macklin" title="Miles Macklin"></a>
  <a href="https://github.com/erwincoumans"><img src="media/contributors/erwin-coumans.webp" width="52" alt="Erwin Coumans" title="Erwin Coumans"></a>
  <a href="https://eric-heiden.com"><img src="media/contributors/eric-heiden.webp" width="52" alt="Eric Heiden" title="Eric Heiden"></a>
  <a href="https://adithyamurali.com"><img src="media/contributors/adithyavairavan-murali.webp" width="52" alt="Adithyavairavan Murali" title="Adithyavairavan Murali"></a>
  <a href="https://balakumar-s.github.io"><img src="media/contributors/balakumar-sundaralingam.webp" width="52" alt="Balakumar Sundaralingam" title="Balakumar Sundaralingam"></a>
  <a href="https://alexmillane.github.io"><img src="media/contributors/alexander-millane.webp" width="52" alt="Alexander Millane" title="Alexander Millane"></a>
  <a href="https://tuurstuyck.github.io"><img src="media/contributors/tuur-stuyck.webp" width="52" alt="Tuur Stuyck" title="Tuur Stuyck"></a>
  <br>
  <a href="https://ruijiezheng.com/"><img src="media/contributors/ruijie-zheng.webp" width="52" alt="Ruijie Zheng" title="Ruijie Zheng"></a>
  <a href="https://yuvansharma.github.io/"><img src="media/contributors/yuvan-sharma.webp" width="52" alt="Yuvan Sharma" title="Yuvan Sharma"></a>
  <a href="https://runyulu.com/"><img src="media/contributors/runyu-lu.webp" width="52" alt="Runyu Lu" title="Runyu Lu"></a>
  <a href="https://liujiaming1996.github.io/"><img src="media/contributors/jiaming-liu.webp" width="52" alt="Jiaming Liu" title="Jiaming Liu"></a>
  <a href="https://jonfranc.com"><img src="media/contributors/jonathan-francis.webp" width="52" alt="Jonathan Francis" title="Jonathan Francis"></a>
  <a href="https://pschaldenbrand.github.io"><img src="media/contributors/peter-schaldenbrand.webp" width="52" alt="Peter Schaldenbrand" title="Peter Schaldenbrand"></a>
  <a href="https://myunusseker.github.io"><img src="media/contributors/muhammet-yunus-seker.webp" width="52" alt="Muhammet Yunus Seker" title="Muhammet Yunus Seker"></a>
  <a href="https://ruwantw.github.io"><img src="media/contributors/ruwan-wickramarachchi.webp" width="52" alt="Ruwan Wickramarachchi" title="Ruwan Wickramarachchi"></a>
  <a href="http://rockyduan.com/"><img src="media/contributors/rocky-duan.webp" width="52" alt="Rocky Duan" title="Rocky Duan"></a>
  <a href="https://yukezhu.me/"><img src="media/contributors/yuke-zhu.webp" width="52" alt="Yuke Zhu" title="Yuke Zhu"></a>
  <a href="https://jimfan.me/"><img src="media/contributors/linxi-fan.webp" width="52" alt="Linxi (Jim) Fan" title="Linxi (Jim) Fan"></a>
  <a href="https://developer.nvidia.com/blog/author/spencerh"><img src="media/contributors/spencer-huang.webp" width="52" alt="Spencer Huang" title="Spencer Huang"></a>
</p>

Want your photo, name or link changed or removed? Open an issue or a pull request.

## Sponsors

<p align="center">
  <img src="media/sponsors/nvidia.png" alt="NVIDIA" height="150" align="middle">
  <img src="media/sponsors/bosch.png" alt="Bosch" height="60" align="middle">
  <img src="media/sponsors/siemens.png" alt="Siemens" height="60" align="middle">
</p>

## Contributing

Contributions to a module go to that module's own repository; its README says how. New robot skills and tools go to [open-robot-skills](https://github.com/graph-robots/open-robot-skills). For the toolkit itself (this README, `AGENTS.md`, the skills in `.claude/skills/` and `docs/`), open a pull request here and rerun the [acceptance prompts](docs/agent-acceptance.md).

## License

Each module has its own license, in its folder: Apache-2.0 for RoboSimStudio, Graph-as-Policy, open-robot-skills, agentic-self-learning and VABAR; MIT for ARISE Harness and Agentic Data Curation. The simulators, models, weights and assets they build on keep their own licenses.
