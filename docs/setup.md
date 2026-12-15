# Setting up the toolkit

How to clone the toolkit and set up each module. It is written to be followed
by a person or by a coding agent. If you are an agent that was asked to "set up"
this repository, this is the page to follow.

Set up only the modules the task needs. Each module has its own Python
environment and nothing is shared between them, so there is no single install
for the whole toolkit.

## What you need

- Linux on x86-64, with `git`.
- [uv](https://docs.astral.sh/uv/). It fetches the Python version each module
  needs.
- Access to this repository and to `arise-harness`, which are both private.
- For most modules, an NVIDIA GPU. Check with `nvidia-smi`.

| Module | Python | GPU | Downloads | Accounts and keys |
|---|---|---|---|---|
| RoboSimStudio | 3.12 | Optional; without one, scenes run on the CPU | A 1.8 GB path tracer, unless left out | None. A coding agent, to rebuild a scene from a video |
| Graph-as-Policy, with open-robot-skills | 3.10 or newer | One NVIDIA GPU with 24 GB or more, with EGL | About 3.5 GB of model weights on the first run | An LLM API key (OpenRouter or Vertex); `HF_TOKEN` with SAM3 access |
| agentic-self-learning | 3.12 | NVIDIA GPU | Its environment | `claude` logged in, or `codex` |
| ARISE Harness | One environment per benchmark | NVIDIA GPU | One benchmark at a time | The `claude` CLI |
| Agentic Data Curation | One environment per benchmark | NVIDIA GPU | One benchmark at a time | A coding-agent CLI, for the agent scripts. Also needs FFmpeg |
| VABAR | 3.12 | NVIDIA GPU | About 12 GB | None for the scripted solutions; `HF_TOKEN` and a VLM for the perception graphs |

Before a step that downloads gigabytes, trains a policy or starts another agent
session, say what it will do and wait for a yes.

## 1. Clone

```bash
git clone https://github.com/ehehee/agentic-robotics-toolkit.git
cd agentic-robotics-toolkit
```

Do not add `--recurse-submodules`. VABAR's Isaac Lab Arena folder pins a large
tree of its own, part of it fetched over SSH, and its own setup script handles
that tree. A recursive clone stops there with an error. If that has already
happened, nothing is broken: carry on with step 2.

## 2. Fetch the modules

Each module is a git submodule, and its folder is empty until it is fetched.
Fetch the ones the task needs:

| To | Fetch |
|---|---|
| Turn a video into a simulation | `robosimstudio` |
| Turn a task sentence into a policy graph | `graph-as-policy` (with `--recursive`) and `open-robot-skills` |
| Have an agent improve a policy in simulation | `agentic-self-learning` and `robosimstudio`; `open-robot-skills` to give the agent a skill library |
| Have an agent write a vision-based program for a benchmark task | `arise-harness` |
| Curate data and train a policy | `agentic-data-curation` |
| Run the VABAR benchmark | `VABAR` |

```bash
git submodule update --init robosimstudio                    # one module
git submodule update --init --recursive graph-as-policy      # Graph-as-Policy also needs its own submodules, the simulators
```

Or all seven:

```bash
git submodule update --init
git submodule update --init --recursive graph-as-policy
```

All seven come to a few gigabytes, most of it the simulators inside
Graph-as-Policy. `--recursive` belongs on `graph-as-policy` only: never on
`VABAR`, and never on the whole toolkit.

To check, run `git submodule status`. A line that starts with `-` is a module
that has not been fetched.

## 3. Set up a module

Run a module's commands from inside its folder. Each module's own guide is the
authority; what follows is the short path, and what is particular to this
checkout.

### RoboSimStudio

```bash
cd robosimstudio
uv run examples/00_getting_started/00_hello_world.py    # builds the environment on first run
```

Without an NVIDIA GPU, or with one that has no RT cores, leave out the path
tracer:

```bash
export UV_NO_GROUP=rtx
uv run --extra cpu examples/00_getting_started/00_hello_world.py
```

Full guide: [`robosimstudio/examples/install.md`](../robosimstudio/examples/install.md).
To rebuild a scene from a video:
[`robosimstudio/examples/live/README.md`](../robosimstudio/examples/live/README.md).

### Graph-as-Policy and open-robot-skills

open-robot-skills needs no setup of its own. It sits next to `graph-as-policy/`,
which is where Graph-as-Policy looks for it, and Graph-as-Policy installs its
bundles.

```bash
cd graph-as-policy
uv sync                                   # the engine and the LIBERO simulator
uv run gap skills install --all           # one environment per tool bundle; heavy
export HF_TOKEN=...                       # for the gated SAM3 weights
uv run gap skills check --download        # verifies the bundles and fetches model weights
uv run gap check                          # what can run on this machine, with a fix for each failure
```

For one example only, `uv run gap skills install --workflow <graph dir>`
installs just what that graph uses. Set `OPENROUTER_API_KEY` for the default
model provider, or use Vertex with `uv sync --extra vertex`.

If `uv sync` says a folder "does not appear to be a Python project", the nested
submodules are missing: run
`git submodule update --init --recursive graph-as-policy` from the toolkit root.

Full guide: the quickstart in
[`graph-as-policy/README.md`](../graph-as-policy/README.md).

### agentic-self-learning

```bash
cd agentic-self-learning
uv sync --python 3.12
uv run pytest                             # needs neither a GPU nor an agent
```

The loop runs a script out of a RoboSimStudio checkout, and that checkout has to
be at the revision this module pins in its `pyproject.toml`
(`[tool.uv.sources]`, `robosimstudio`, `rev`). Compare it with the toolkit's:

```bash
grep '^robosimstudio = ' pyproject.toml
git -C ../robosimstudio rev-parse HEAD
```

If they match, `export ROBOSIMSTUDIO_REPO=$PWD/../robosimstudio`. If they
differ, leave the toolkit's folder as it is and make a second checkout at the
pinned revision, in a folder outside the toolkit:

```bash
git -C ../robosimstudio worktree add --detach <folder outside the toolkit> <pinned revision>
export ROBOSIMSTUDIO_REPO=<that folder>
```

A run starts an agent session that costs money. The config's `max_usd` stops
it, and defaults to 15.0.

Full guide: [`agentic-self-learning/README.md`](../agentic-self-learning/README.md).

### ARISE Harness

Each benchmark has a setup script of its own under `setup/`. It installs that
simulator and the harness into `envs/<benchmark>`. For MimicGen:

```bash
cd arise-harness
bash setup/mimicgen.sh                    # once
source envs/mimicgen.env                  # sets $PY to envs/mimicgen/bin/python
$PY scripts/write.py --list               # the tasks
```

Writing a program starts an authoring agent session, which costs money and
runs for a while. Run `scripts/write.py` with `--dry-run` first.

Full guide: [`arise-harness/README.md`](../arise-harness/README.md). The
commands for each kind of request are in
[`arise-harness/AGENTS.md`](../arise-harness/AGENTS.md).

### Agentic Data Curation

```bash
cd agentic-data-curation
bash try.sh                               # installs MimicGen if needed, then evaluates a released policy
```

Each benchmark has a setup script of its own under `setup/`, which builds that
benchmark's Python under `envs/<benchmark>/`. For MimicGen:

```bash
bash setup/mimicgen.sh
```

Full guide: [`agentic-data-curation/docs/install.md`](../agentic-data-curation/docs/install.md).
The commands for each kind of request are in
[`agentic-data-curation/AGENTS.md`](../agentic-data-curation/AGENTS.md).

### VABAR

```bash
cd VABAR
uv sync                                   # about 12 GB; on a GPU without RT cores: UV_NO_GROUP=rtx uv sync
uv run python -m vabar list               # every task variant
uv run python -m vabar run --task tool_hanging/wrenches_level1 --solve routine --record   # a scripted solution, with video
```

The scripted solutions need nothing more. The reference graphs do. VABAR looks
for a skill library at `../open-robot-skills` and finds the toolkit's, which is
not the revision its graphs were measured with. For results to set beside
VABAR's published numbers, build the pinned workspace that
[`VABAR/docs/running_graphs.md`](../VABAR/docs/running_graphs.md) describes, in
a folder outside the toolkit, and point VABAR at it with
`VABAR_OPEN_ROBOT_SKILLS`.

The Isaac Lab Arena version, under `VABAR/isaaclab_arena/`, has a setup of its
own: [`VABAR/isaaclab_arena/README.md`](../VABAR/isaaclab_arena/README.md).

## 4. Work with a coding agent

Start the agent in the toolkit's folder and say what you want. It reads
[`AGENTS.md`](../AGENTS.md), a map of the modules and the rules that hold across
them. Claude Code also loads a skill for the task from
[`.claude/skills/`](../.claude/skills); other agents find the same files listed
in `AGENTS.md`.

[`agent-acceptance.md`](agent-acceptance.md) has prompts for checking that the
agent guide works.

## Updating the modules

Each submodule is pinned to one commit. To move all seven to the latest `main`:

```bash
git submodule update --remote
git submodule update --init --recursive graph-as-policy
git commit -am "Update modules"
```

The modules also pin each other in their own `pyproject.toml` files, so an
update can leave two of them expecting different revisions. Rerun the prompts
in [`agent-acceptance.md`](agent-acceptance.md) afterwards.
