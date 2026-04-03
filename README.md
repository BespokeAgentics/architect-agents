# bespokeagentics:architect-agents

A Claude Code skill that analyzes any project and generates a complete agent/command/architecture for it.

Given a spec file, codebase, or both — it identifies technology domains, proposes an agent team (implementation builders + validation auditors + orchestrators), writes the agent files, generates slash commands, and produces an architecture reference doc.

## What it generates

| Output | Location | Purpose |
|---|---|---|
| Agent files | `.claude/agents/*.md` | Specialized agent definitions with deep domain knowledge |
| Architecture doc | `.claude/agents/_architecture.md` | Decision log, roster, dependency graph |
| Slash commands | `.claude/commands/*.md` | Quick dispatch + orchestration entry points |

## Install

Copy the `.claude/` directory into your project root:

```bash
# From this repo root
cp -r .claude/ /path/to/your/project/.claude/
```

Or copy selectively:

```bash
cp -r .claude/skills/bespokeagentics:architect-agents/ /path/to/your/project/.claude/skills/bespokeagentics:architect-agents/
cp .claude/commands/bespokeagentics:architect-agents.md /path/to/your/project/.claude/commands/
```

This follows the standard `.claude/` directory structure — the repo mirrors exactly what your project looks like when the skill is installed.

## Usage

```
/bespokeagentics:architect-agents                    # Explore codebase, find spec automatically
/bespokeagentics:architect-agents path/to/spec.md    # Use specific spec file
```

## Pipeline

1. **Gather Context** — reads spec, CLAUDE.md, package manifests, directory structure, existing agents
2. **Adaptive Elicitation** — asks only what can't be derived (2-10 questions depending on complexity)
3. **Design & Approve** — proposes agent roster as a table, waits for approval
4. **Generate Agents** — writes `.claude/agents/*.md` files with project-specific knowledge
5. **Architecture Doc** — writes `_architecture.md` capturing all decisions
6. **Extend with Commands** (optional) — generates slash commands for dispatching agents

## Repo Structure

```
architect-agents/
├── README.md
└── .claude/
    ├── commands/
    │   └── bespokeagentics:architect-agents.md
    └── skills/
        └── bespokeagentics:architect-agents/
            ├── SKILL.md
            ├── references/
            │   ├── agent-file-format.md
            │   ├── command-file-format.md
            │   ├── domain-decomposition.md
            │   └── model-allocation.md
            └── templates/
                ├── implementation-agent.md
                ├── validation-agent.md
                ├── orchestrator-agent.md
                ├── dispatch-command.md
                ├── routing-command.md
                ├── orchestration-command.md
                └── architecture-doc.md
```

## Part of BespokeAgentics

This skill is distributed as a standalone git repo under the `bespokeagentics` namespace. Install with `/bespokeagentics:new-skill` or copy the `.claude/` directory manually.
