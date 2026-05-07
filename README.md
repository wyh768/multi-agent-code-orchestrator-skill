# Multi-Agent Code Orchestrator Skill

A Claude Code skill that builds an **independent-context multi-agent collaboration workflow** for software development projects.

The main Agent only coordinates tasks, while sub-Agents handle planning, development, testing, review, fixing, and final reporting — all communicating through **file-based handoffs** to avoid context overload.

## Core Concept

> Each Agent has its own independent context space and communicates mainly through files, not through long conversational memory.

This prevents the main Agent from becoming overloaded with implementation details. The Coordinator dispatches tasks, collects file paths, reads summary reports, and decides the next workflow step — never directly writing or reviewing large code files.

## Default Workflow

```
User Requirement → Main Coordinator → Planning Agent → Task List
→ Development Agent → Code Output → Testing Agents → Test Reports
→ Pass? (Next Task) / Fail? (Original Dev fixes → Original Tester re-tests)
→ All Tasks Complete → Final Review → User Acceptance
```

## Default Agent Set (8 Agents)

| # | Agent | Role |
|---|-------|------|
| 1 | dg-main-coordinator | Coordinates workflow, does not code |
| 2 | dg-planner | Breaks requirements into tasks |
| 3 | dg-code-dev | Implements tasks, fixes own bugs |
| 4 | dg-tester-functional | Tests functional requirements |
| 5 | dg-tester-layout | Tests layout, spacing, responsiveness |
| 6 | dg-tester-beauty | Tests visual polish and UX |
| 7 | dg-tester-animation | Tests animations and interactions |
| 8 | dg-final-reviewer | Final acceptance review |

For project-specific agent adaptations, see [references/project-types.md](skills/multi-agent-code-orchestrator/references/project-types.md).

## Key Workflow Rules

- **File-Based Communication** — Agents exchange information through files, avoid long direct messages
- **Minimal Context per Agent** — Each sub-Agent only receives files needed for the current task
- **Original Developer Fixes Bugs** — The Dev Agent that wrote the code must fix bugs found in its work
- **Original Tester Verifies Fixes** — The Testing Agent that found the bug must verify the fix
- **Maximum Fix Loops** — Default max_fix_rounds = 3, after which the Coordinator asks the user
- **Logs Are Mandatory** — Maintain coordinator-log, agent-calls, bug-history, and decision-log

## Directory Structure

The skill creates this structure under the project root:

```
.agent-workspace/
  README.md
  agents/         ← Agent .md definitions
  input/          ← user-requirement.md, project-context.md, constraints.md
  plan/           ← task-list.md, acceptance-criteria.md, architecture-notes.md
  tasks/          ← task-001.md, task-002.md, ...
  dev/            ← implementation-report.md, changed-files.md, fix-notes.md
  test/           ← functional-test.md, layout-test.md, beauty-test.md, animation-test.md
  logs/           ← coordinator-log.md, agent-calls.md, bug-history.md, decision-log.md
  final/          ← final-review-report.md, user-acceptance-checklist.md, final-summary.md
```

## How to Install

1. Copy the `skills/multi-agent-code-orchestrator/` directory into your Claude Code skills folder:

```
~/.claude/skills/multi-agent-code-orchestrator/
```

2. Restart Claude Code or reload skills.

3. Invoke the skill by saying:
   - "帮我搭建多智能体开发流程"
   - "调用多智能体方案完成这个项目"
   - Or any complex project that would benefit from coordinated sub-agents

## Project Structure

```
skills/multi-agent-code-orchestrator/
  SKILL.md                              ← Main skill definition
  references/
    default-agents.md                   ← Full prompt definitions for all 8 default agents
    project-types.md                    ← Agent configurations for different project types
    workflow-details.md                 ← Execution rules, log formats, and example prompts
```

## Supported Project Types

- Front-End / Web App
- Mini-Program (WeChat, etc.)
- Back-End API
- Full-Stack Project
- PPT / Video / Page Generation
- Machine Learning / Data Processing
- Documentation / LaTeX

## License

MIT License — see [LICENSE](LICENSE) for details.