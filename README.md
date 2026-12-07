<div align="center">

<img src="docs/assets/logo.svg" alt="AI Agent Registry logo" width="120">

# AI Agent System - Build It From Scratch

**A registry of focused AI agents, each one a folder of Markdown files.**

A local-first multi-agent system that runs on Markdown files. All you need: **VSCode + Claude Code**.<br />
Every agent has one job, measurable KPIs and a scheduled cycle; the journal is their shared memory.

[![Agents](https://img.shields.io/badge/agent%20folders-23-4493f8?style=flat-square)](AGENT_REGISTRY.md)
[![Markdown](https://img.shields.io/badge/built%20with-Markdown-000000?style=flat-square&logo=markdown&logoColor=white)](CONVENTIONS.md)
[![Claude Code](https://img.shields.io/badge/runs%20in-Claude%20Code-d97757?style=flat-square)](CLAUDE.md)
[![Dependencies](https://img.shields.io/badge/dependencies-zero-f4c430?style=flat-square)](docs/why-this-structure.md)

<sub>**English** · [Türkçe sürüm (Releases)](https://github.com/VMG-Emjan/ai-agent-registry/releases/tag/turkce) · *A Turkish-language edition is available under Releases.*</sub>

<a href="#get-started"><img alt="Get started" src="https://img.shields.io/badge/Get%20started-4493F8?style=for-the-badge" height="40"></a> <a href="AGENT_REGISTRY.md"><img alt="Agent registry" src="https://img.shields.io/badge/Agent%20registry-24292f?style=for-the-badge" height="40"></a> <a href="docs/how-does-an-agent-work.md"><img alt="How it works" src="https://img.shields.io/badge/How%20it%20works-24292f?style=for-the-badge" height="40"></a>

<br />

<img src="docs/assets/hero.svg" alt="You give a mission and KPIs, Claude Code copies the standard agent, the agent folder holds AGENT, HEARTBEAT, RULES and skills, and each cycle produces outputs and a journal entry." width="1000" />

<sub>You write the mission and KPIs, Claude Code builds the folder, the agent runs in cycles.</sub>

<img src="docs/assets/readme/screen-agents.jpg" alt="Real listing of the agents folder of this repository: 23 agent folders." width="800" />

<sub>Real output of a tree listing of `agents/` in this repository: 23 agent folders.</sub>

</div>

## What AI Agent System does

AI agents that each focus on a single job, have measurable goals and run in scheduled cycles.
No code. No database. Everything is Markdown. Claude Code reads [CLAUDE.md](CLAUDE.md) and understands the whole structure.

| Part | What it is |
|---|---|
| [`agents/`](agents) | One folder per agent: `AGENT.md` (mission, KPIs), `RULES.md`, `skills/`, and where needed `HEARTBEAT.md`, `tools/`, `scripts/` |
| [`agents/standard-agent/`](agents/standard-agent) | The blank template every new agent is copied from |
| [`AGENT_REGISTRY.md`](AGENT_REGISTRY.md) | The list of all agents |
| [`CONVENTIONS.md`](CONVENTIONS.md) · [`NEW_AGENT_BOOTSTRAP.md`](NEW_AGENT_BOOTSTRAP.md) · [`AGENT_CREATION_CHECKLIST.md`](AGENT_CREATION_CHECKLIST.md) | Naming rules, creation guide, pre-activation checklist |
| [`knowledge/`](knowledge) · [`orchestrator/`](orchestrator) · [`templates/`](templates) | Static reference, coordination layer, reusable formats |
| [`examples/podcast-agent/`](examples/podcast-agent) | A completed example agent |

## Get started

```bash
git clone https://github.com/VMG-Emjan/ai-agent-registry.git my-agents
cd my-agents
code .
```

Open Claude Code in VSCode and tell it:

```
"Copy the agents/standard-agent folder and create a new agent as agents/[my-agent-name].
My mission: [what it should do, in one sentence].
My KPIs: [2-3 measurable goals]."
```

Then fill in the heartbeat and add a skill. The full five-step walk-through is in [Quick Start](docs/quick-start-5-minutes.md).

## Showcases

### A registry you can copy from

<img src="docs/assets/readme/registry.svg" alt="The agents folder holds one folder per agent, starting from standard-agent, indexed in AGENT_REGISTRY.md." width="800" />

<img src="docs/assets/readme/screen-agents.jpg" alt="Real tree listing of the agents folder." width="800" />

<sub>Real output of a tree listing of `agents/` (depth 1).</sub>

### An agent definition with measurable KPIs

<img src="docs/assets/readme/agent-def.svg" alt="video-time-agent: mission, KPIs with targets, non-goals and a fixed skill order with a human approval step." width="800" />

<img src="docs/assets/readme/screen-agent-def.jpg" alt="The first lines of agents/video-time-agent/AGENT.md." width="800" />

<sub>The real file `agents/video-time-agent/AGENT.md` (first 34 lines).</sub>

### Agents ship their own checking tools

<img src="docs/assets/readme/validator.svg" alt="ae-text-agent validates its caption layout with the real font: 34 captions, 0 collisions, 0 zone overflows." width="800" />

<img src="docs/assets/readme/screen-validator.jpg" alt="Terminal output of validate_caption_layout.py on the approved preset: 34 captions, 0 collisions, 0 zone overflows, exit code 0." width="800" />

<sub>Real output of `tools/validate_caption_layout.py` on the repo's own preset, run in a scratch copy of `agents/ae-text-agent`.</sub>

## How it works

Every agent rests on four pillars: specific goals, focused skills, a heartbeat and shared memory.
Each cycle is **read context → assess → run a skill → log**. Agents never talk to each other directly;
they write to and read from the journal. Details: [The 4 Pillars](docs/the-4-pillars-of-the-architecture.md) ·
[How Does an Agent Work?](docs/how-does-an-agent-work.md) · [Folder Structure](docs/folder-structure.md).

## Quality

- 23 agent folders under `agents/` (counted), each with an `AGENT.md`.
- The caption validator of `ae-text-agent` runs offline with exit code 0 on the shipped preset (screenshot above).
- There is no CI and no automated test suite for the Markdown agents themselves.

## Known limitations

- Agents are instructions, not programs: they run only inside an AI coding assistant such as Claude Code.
- Several agents (video, Roblox, After Effects) expect local tools such as ffmpeg, Remotion or Roblox Studio that are not part of this repository.
- `journal/` and `HEARTBEAT.md` of `standard-agent` are not in the repository; the folder tree in the docs shows the intended layout.

## Documentation

| Page | Contents |
|---|---|
| [What Is This?](docs/what-is-this.md) | The idea and the flow diagram |
| [Quick Start (5 minutes)](docs/quick-start-5-minutes.md) | Copy, open Claude Code, create the agent, heartbeat, skill |
| [The 4 Pillars of the Architecture](docs/the-4-pillars-of-the-architecture.md) | Goals, skills, heartbeat, journal |
| [Folder Structure](docs/folder-structure.md) | The full tree |
| [How Does an Agent Work?](docs/how-does-an-agent-work.md) | The cycle step by step |
| [Example Agent: Podcast Agent](docs/example-agent-podcast-agent.md) | The completed example |
| [Why This Structure?](docs/why-this-structure.md) | Advantages |
| [Tips](docs/tips.md) | Start simple, set KPIs, review weekly |
| [Questions?](docs/questions.md) | Ask Claude Code |
