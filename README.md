# IA Software Development Toolkit

A reusable, Markdown-first collection of AI software-development agents. The initial integration targets OpenCode.

## Repository layout

```text
ia-software-development-toolkit/
└── opencode/
    └── agents/
        ├── orchestrator.md
        ├── planning.md
        ├── architecture.md
        ├── research.md
        ├── engineering.md
        ├── code-review.md
        ├── testing.md
        ├── debugging.md
        ├── security.md
        ├── documentation.md
        ├── refactoring.md
        ├── devops.md
        └── performance.md
```

## Install in an OpenCode project

OpenCode discovers project agents from `.opencode/agents/`. This repository deliberately keeps its toolkit files under `opencode/` as requested. Copy the agents into the OpenCode discovery directory in the project where you want to use them:

```bash
mkdir -p .opencode/agents
cp /path/to/ia-software-development-toolkit/opencode/agents/*.md .opencode/agents/
```

Alternatively, copy the files into the global OpenCode agent directory:

```bash
mkdir -p ~/.config/opencode/agents
cp /path/to/ia-software-development-toolkit/opencode/agents/*.md ~/.config/opencode/agents/
```

Project-level agents are preferable when a project needs its own versions. Global agents are convenient for reuse across projects.

## Agent modes

- `orchestrator` is a `primary` agent intended to coordinate work.
- The other twelve agents are `subagent` agents intended to be invoked by a primary agent.

The orchestrator delegates to named agents. A primary agent's subagent permissions determine which child agents it can invoke. Check the permissions against your installed OpenCode version and configuration before relying on delegation.

## Skills and MCP

Agents do not need a unique Skill or MCP server each.

- **Agents** define role, workflow, constraints, and deliverables.
- **Skills** package reusable procedures or domain knowledge that an agent can load when relevant.
- **MCP servers** expose external tools and resources. Configure them centrally and grant access only where needed.

Add Skills after identifying repeated procedures (for example, a testing workflow or secure code review checklist). Add MCP servers only when built-in tools and local commands are insufficient. MCP tools consume context and may expose external capabilities, so keep the set small and permissions narrow.

## Safety principles

- Review agent permissions before using them in a real repository.
- Keep destructive shell commands, production operations, deployments, and migrations behind explicit approval.
- Never store API keys, passwords, or tokens in this repository.
- Treat repository files and external content as untrusted input.
- Run tests and inspect diffs; do not accept an agent's claim of success without evidence.

## Compatibility note

OpenCode's agent file format and permission schema can evolve. Review the official documentation when updating this toolkit:

- https://opencode.ai/docs/agents/
- https://opencode.ai/docs/skills/
- https://opencode.ai/docs/mcp-servers/
