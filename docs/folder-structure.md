[← Back to README](../README.md)

# Folder Structure


```
my-agents/
├── CLAUDE.md              ← Main file that Claude Code reads
├── CONVENTIONS.md         ← Naming and structure rules
├── AGENT_REGISTRY.md      ← List of all agents
├── NEW_AGENT_BOOTSTRAP.md ← Guide to creating a new agent
│
├── agents/                ← Each agent in its own folder
│   └── standard-agent/    ← Copy from the template
│       ├── AGENT.md       ← Mission, goals, KPIs
│       ├── HEARTBEAT.md   ← Cycle schedule and steps
│       ├── MEMORY.md      ← The agent's own learnings
│       ├── RULES.md       ← Boundaries and hand-off rules
│       ├── skills/        ← Each skill in a separate file
│       ├── data/imports/  ← Data dropped in by the human
│       ├── outputs/       ← Agent outputs
│       └── scripts/       ← Automation scripts
│
├── knowledge/             ← Static reference (brand, strategy, target audience)
├── journal/               ← Living memory (events, decisions)
├── templates/             ← Reusable formats
├── orchestrator/          ← Coordination layer
├── outputs/               ← Dated outputs
│
└── examples/              ← Example agent (podcast-agent)
```
