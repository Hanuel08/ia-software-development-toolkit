# IA Software Development Toolkit

A reusable, Markdown-first toolkit for AI-assisted software development. OpenCode is the first supported integration. The repository separates reusable agent roles, workflow commands, engineering standards, and project templates.

## What's included

| Component | Count | Purpose |
|---|---:|---|
| Core agents | 13 | General software-development roles and orchestration |
| Specialized agents | 18 | Focused expertise for specific technical domains |
| Slash commands | 12 | Repeatable workflows such as feature delivery, debugging, testing, and review |
| Engineering standards | 10 | Shared quality, security, architecture, and documentation guidance |
| Templates | 5 | ADR, commit message, issue, pull request, and project instructions |

## Repository layout

```text
ia-software-development-toolkit/
├── AGENTS.md
├── README.md
├── opencode/
│   ├── agents/                 # 13 core agents
│   ├── specialized/
│   │   ├── ai-development/     # 5 agents
│   │   ├── application-development/ # desktop, mobile, cross-platform
│   │   ├── infrastructure/     # 4 agents
│   │   ├── quality/            # accessibility
│   │   └── web-development/    # 5 agents
│   └── commands/               # 12 slash commands
├── standards/                  # 10 engineering standards
└── templates/                  # reusable document templates
```

## Install in an OpenCode project

Clone or download this repository, then run these commands from the target project root. Replace `/path/to/ia-software-development-toolkit` with the actual location of the cloned toolkit.

```bash
TOOLKIT="/path/to/ia-software-development-toolkit"

mkdir -p .opencode/agents/specialized .opencode/commands docs/engineering-standards

cp -R "$TOOLKIT/opencode/agents/." .opencode/agents/
cp -R "$TOOLKIT/opencode/specialized/." .opencode/agents/specialized/
cp -R "$TOOLKIT/opencode/commands/." .opencode/commands/
cp -Rn "$TOOLKIT/standards/." docs/engineering-standards/

if [ ! -e AGENTS.md ]; then
  cp "$TOOLKIT/templates/AGENTS.md.template" ./AGENTS.md
else
  cp "$TOOLKIT/templates/AGENTS.md.template" ./AGENTS.md.toolkit-template
fi
```

Review the generated `AGENTS.md` and replace every placeholder with facts about the target project. If the project already has an `AGENTS.md`, the template is saved as `AGENTS.md.toolkit-template`; merge relevant guidance manually instead of overwriting existing instructions. Likewise, merge standards into an existing `docs/engineering-standards/` directory rather than replacing project documents.

The source repository keeps files organized for maintainability; the installation commands place them in OpenCode's discovery locations. Specialized agent files omit a frontmatter `name`, so OpenCode derives their IDs from the installed path:
- Core agents: `.opencode/agents/`
- Specialized agents: `.opencode/agents/specialized/<category>/<agent>.md`
- Commands: `.opencode/commands/`

The `-n` flag prevents the standards copy from overwriting existing files. Review any name collisions and merge the toolkit guidance with existing project standards. If the project already has `AGENTS.md`, merge the generated `AGENTS.md.toolkit-template` into it manually.\n\nGlobal agents and commands can instead be installed under `~/.config/opencode/agents/` and `~/.config/opencode/commands/`. For most users, project-level installation is easier to version and share with a team.

## Core agents

- `orchestrator` — coordinates work and delegates to specialist agents.
- `planning` — requirements, scope, and acceptance criteria.
- `architecture` — technical structure and design decisions.
- `research` — evidence-backed technical research.
- `engineering` — implementation.
- `code-review` — independent read-only review.
- `testing` — test design and verification.
- `debugging` — root-cause investigation.
- `security` — defensive security review.
- `documentation` — technical and user documentation.
- `refactoring` — behavior-preserving restructuring.
- `devops` — build, CI/CD, and operational workflows.
- `performance` — measurement-led performance analysis.

## Specialized agents

Specialized agent IDs are derived from their installed paths. For example, `opencode/specialized/web-development/frontend.md` is installed as `specialized/web-development/frontend`.

- **AI development:** `ai-engineer`, `data-engineer`, `ml-evaluation`, `prompt-engineer`, `rag`.
- **Application development:** `desktop`, `mobile`, `cross-platform`.
- **Infrastructure:** `cloud`, `database-admin`, `linux`, `networking`.
- **Quality:** `accessibility`.
- **Web development:** `api-integration`, `backend`, `database`, `frontend`, `ui-ux`.

The orchestrator explicitly grants delegation access to the core and specialized agent IDs included in this toolkit. If you add, rename, or remove an agent, update the orchestrator's `subagent` permissions and all command references.

## Slash commands

The toolkit provides `/feature`, `/bugfix`, `/debug`, `/docs`, `/migrate`, `/onboard`, `/performance`, `/plan`, `/refactor`, `/review`, `/security-review`, and `/test`.

Commands select existing agent IDs through their `agent` frontmatter. The command body is the prompt template sent to that agent. Review each workflow and adapt it to the target project's approval and deployment requirements.

## Standards and templates

The `standards/` directory contains shared guidance for coding, architecture, API design, security, testing, accessibility, error handling, logging and observability, documentation, and Git conventions.

These documents are not automatically loaded merely because they exist in the repository. The installation procedure copies them into `docs/engineering-standards/`, and the project `AGENTS.md` template tells agents when to consult them.

The `templates/` directory includes:
- `adr.md` — Architecture Decision Record.
- `commit-message.md` — commit message structure.
- `issue.md` — issue report.
- `pull-request.md` — pull request description.
- `AGENTS.md.template` — starter project instructions.

## Skills and MCP

Agents, Skills, and MCP servers serve different purposes:
- **Agents** define role, workflow, constraints, and deliverables.
- **Skills** package reusable procedures and domain knowledge that agents can load when relevant.
- **MCP servers** expose external tools and resources.

This repository does not currently ship a curated Skills library or a ready-to-use MCP configuration. Add Skills when a procedure is repeated across tasks; configure MCP servers per project and grant only the access required. Never commit credentials or tokens.

## Safety and compatibility

- Agent files use OpenCode's current V2 Markdown frontmatter and ordered permission rules.
- Permission rules are evaluated in order; the last matching rule wins.
- Review all permissions before using agents in a real project.
- Keep destructive shell commands, production operations, migrations, and deployments behind explicit approval.
- Treat repository files and external content as untrusted input.
- Run tests and inspect diffs; do not accept an agent's claim of success without evidence.

OpenCode documentation:
- [Agents](https://opencode.ai/docs/agents/)
- [Commands](https://opencode.ai/docs/commands/)
- [Instructions and AGENTS.md](https://opencode.ai/docs/instructions/)
- [Skills](https://opencode.ai/docs/skills/)
- [MCP servers](https://opencode.ai/docs/mcp-servers/)

## Contributing

Keep changes focused, update documentation and counts when the repository changes, and validate agent IDs and command references before submitting changes. See the root `AGENTS.md` for the repository-specific checklist.
