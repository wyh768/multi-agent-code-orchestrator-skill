---
name: multi-agent-code-orchestrator
description: "Build an independent-context multi-agent collaboration workflow for software development projects where the main Agent coordinates tasks while sub-Agents handle planning, development, testing, review, fixing, and final reporting. Use this skill whenever the user mentions multi-agent, 多智能体, agent协同, agent调度, 多Agent, agent workflow, or wants Claude Code to automatically plan-dev-test-fix a project end-to-end. Also trigger for complex projects where a single agent may lose context — full-stack apps, mini-programs, web dashboards, PPT/video generation, large refactors, multi-module projects, AI agent products, data pipelines, or any project needing repeated testing and fixing loops. Trigger even if the user doesn't explicitly say 'multi-agent' — if they describe a project large enough to benefit from coordinated sub-agents, this skill should activate."
---

# Multi-Agent Code Orchestrator

This skill builds a multi-agent collaboration system where the main Agent only coordinates, and sub-Agents do the actual work through file-based communication.

## Core Concept: Independent Context Spaces

Each Agent has its own independent context space and communicates mainly through files, not through long conversational memory. This prevents the main Agent from becoming overloaded with implementation details.

The main Agent should not directly read, analyze, or modify large code files unless absolutely necessary. It should only coordinate the process, dispatch tasks, collect file paths, read summary reports, and decide the next workflow step.

## When to Use

Use this skill when the user says things like:

- "帮我搭建多智能体开发流程"
- "我想让 Claude Code 自动创建主智能体和子智能体"
- "帮我做一个多 Agent 协同写代码的系统"
- "调用多智能体方案完成这个项目"
- "让 Claude Code 自动规划、开发、测试、修复直到完成"

Also trigger when the project is complex enough that a single Agent may lose context (full-stack apps, mini-programs, websites, multi-page UI, large refactors, multi-module software, etc.).

## High-Level Workflow

Five major phases:

1. **Interview the user** — collect project type, goal, tech stack, agent config, execution style, failure handling, and permissions.
2. **Design the multi-agent architecture** — select agents based on project type and user preference.
3. **Generate Agent `.md` files** — create all agent definition files in `.agent-workspace/agents/`.
4. **Generate workflow files and logs** — initialize directory structure, input files, and logs.
5. **Execute the project loop** — plan, develop, test, fix, review until final acceptance.

Default flow:
```
User Requirement → Main Coordinator → Planning Agent → Task List
→ Development Agent → Code Output → Testing Agents → Test Reports
→ Pass? (Next Task) / Fail? (Original Dev fixes → Original Tester re-tests)
→ All Tasks Complete → Final Review → User Acceptance
```

## Default Agent Set

When the user has no special requirements, create these 8 agents. Each agent's full prompt definition is in [references/default-agents.md](references/default-agents.md).

| # | Agent File | Role |
|---|-----------|------|
| 1 | dg-main-coordinator.md | Coordinates workflow, does not code |
| 2 | dg-planner.md | Breaks requirements into tasks |
| 3 | dg-code-dev.md | Implements tasks, fixes own bugs |
| 4 | dg-tester-functional.md | Tests functional requirements |
| 5 | dg-tester-layout.md | Tests layout, spacing, responsiveness |
| 6 | dg-tester-beauty.md | Tests visual polish and UX |
| 7 | dg-tester-animation.md | Tests animations and interactions |
| 8 | dg-final-reviewer.md | Final acceptance review |

For project-specific agent adaptations (frontend, backend, full-stack, mini-program, PPT, ML, docs), read [references/project-types.md](references/project-types.md).

## Required Directory Structure

Create this structure under the project root unless the user requests another path:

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

## Agent Markdown Template

Every generated Agent file must follow this template:

```markdown
---
name: Agent Name
role: Agent Role
model: default
description: Short description
permissions:
  read: true
  write: true
  execute: conditional
  delete: false
---

# Agent Name

## Role
Describe the Agent role.

## Responsibilities
- Responsibility 1
- Responsibility 2

## Input Files
path/to/input-1.md
path/to/input-2.md

## Output Files
path/to/output-1.md
path/to/output-2.md

## Working Rules
1. Communicate through files.
2. Keep output concise.
3. Do not perform tasks outside your role.
4. Return only the required file path or status unless asked otherwise.
5. If information is missing, write questions to the specified question file.

## Output Format
STATUS: PASS | FAIL | NEED_USER_INPUT
OUTPUT_PATH: path/to/report.md
NOTES: one short sentence

## System Prompt
You are [Agent Name]. Follow the role, responsibilities, and rules above. Communicate through files. Preserve project consistency.
```

## User Interview Process

Do NOT immediately generate all Agents blindly. Interview the user step by step.

### Question 1: Project Type

Ask:
> 你这次要让多智能体完成什么类型的项目？
> 例如：1. 前端页面/Web App 2. 小程序 3. 后端API 4. 全栈项目 5. PPT/视频/页面生成 6. 数据处理/机器学习 7. 论文/文档/LaTeX 8. 其他

Save answer to `.agent-workspace/input/project-context.md`.

### Question 2: Final Goal

Ask:
> 这个项目最终要交付什么？请尽量说明最终产物、用户如何使用、希望做到什么完成度、有没有参考项目/截图/文档/设计风格。

Save answer to `.agent-workspace/input/user-requirement.md`.

### Question 3: Tech Stack

Ask:
> 你希望使用什么技术栈？例如：React/Vue/Next.js, Node.js/Python/FastAPI, Tailwind/shadcn, 微信小程序/uni-app, YOLO/PyTorch, LaTeX/Markdown, 或不确定让Agent推荐。

Save answer to `.agent-workspace/input/project-context.md`.

### Question 4: Agent Configuration

Ask:
> 你想使用默认多智能体配置，还是自定义智能体？
> 1. 使用默认配置（8个Agent）  2. 使用默认配置但删减某些Agent  3. 自定义Agent

### Question 5: Execution Style

Ask:
> 你希望Agent如何执行？
> 1. 严格一步一步，每完成一个阶段都问我确认
> 2. 自动执行到测试通过，再让我验收
> 3. 自动执行完整项目，最后给我总结
> 4. 遇到关键决策才问我，普通问题自行决定

Recommended default: option 4.

### Question 6: Failure Handling

Ask:
> 测试失败时如何处理？推荐：谁写的bug谁修，谁提出的bug谁复测，每个任务最多修复3轮，3轮后交给主Agent总结问题并询问用户。

Default: max_fix_rounds = 3.

### Question 7: Permission and Safety

Ask:
> 是否允许Agent自动创建、修改、删除项目文件？推荐：允许创建和修改，删除前必须询问，涉及依赖安装/数据库/密钥/部署/系统命令时必须询问。

Save to `.agent-workspace/input/constraints.md`.

## Workflow Execution Rules Summary

1. **File-Based Communication** — Agents exchange information through files, avoid long direct messages.
2. **Minimal Context per Agent** — Each sub-Agent only receives files needed for the current task, not entire project history.
3. **Strict Output Format** — Each Agent must return `STATUS: / OUTPUT_PATH: / NOTES:`.
4. **Original Developer Fixes Bugs** — The Development Agent that wrote the code must fix bugs found in its work.
5. **Original Tester Verifies Fixes** — The Testing Agent that found the bug must verify the fix.
6. **Maximum Fix Loops** — Default max_fix_rounds = 3. After 3 failed attempts, stop, summarize, and ask the user.
7. **Logs Are Mandatory** — Maintain coordinator-log, agent-calls, bug-history, and decision-log.

For detailed log formats and example coordinator-to-agent prompts, read [references/workflow-details.md](references/workflow-details.md).

## Coordinator Workflow Phases

### Phase 1: Initialization
1. Create `.agent-workspace/` and all subdirectories.
2. Save user requirement, project context, constraints.
3. Create Agent files in `.agent-workspace/agents/`.
4. Initialize logs.

### Phase 2: Planning
1. Start `dg-planner` — it reads requirement and produces task list, acceptance criteria, architecture notes.
2. Planner returns only file paths. Read only summary sections.
3. If plan is obviously incomplete, ask Planner to revise.

### Phase 3: Development Loop
For each task:
1. Create task file in `.agent-workspace/tasks/`.
2. Start Development Agent. It implements the task and returns changed file paths + implementation report.
3. Coordinator records result.

### Phase 4: Parallel Testing
For each completed task, start relevant testing agents (functional, layout, beauty, animation). Each reads task file, acceptance criteria, changed files, tests its area, writes report, returns pass/fail.

### Phase 5: Failure Loop
If any test fails:
1. Send bug report to original Development Agent.
2. Development Agent fixes the bug.
3. Original Testing Agent verifies the fix.
4. Repeat up to max_fix_rounds (default 3).
5. If still failing after max rounds: stop, write failure summary, ask user for decision.

### Phase 6: Pass Handling
If all tests pass: mark task completed, update task list, continue to next task.

### Phase 7: Final Review
Start Final Review Agent. It compares final output against original requirement, generates review report + acceptance checklist + final summary.

### Phase 8: User Acceptance
Present user with: what was completed, where final files are, how to run/use, known limitations, acceptance checklist. Wait for user confirmation.

## Important Behavior Rules

- Do not skip the user interview.
- Do not generate vague Agents.
- Do not let the Coordinator directly do development work.
- Do not let Testing Agents modify code.
- Do not allow Agents to communicate mainly through long conversation — always use file paths.
- Always create logs and record bug history.
- Always return concise status.
- Always end with a user acceptance checklist.

## Default Project Start Prompt

When the skill is invoked, start with:

> 我将帮你搭建一个 Claude Code 多智能体协同开发工作流。
>
> 核心思路是：
> - 主 Agent 只负责协调，不直接写代码
> - 子 Agent 分别负责计划、开发、测试、修复和验收
> - 所有 Agent 通过文件传递信息，避免上下文混乱
> - 测试失败后，由原开发 Agent 修复，由原测试 Agent 验收
> - 默认最多修复 3 轮
> - 最后生成验收清单，交给你确认
>
> 我会先问你几个问题，然后自动生成这些 Agent 的 .md 文件。
>
> 第一个问题：你这次要让多智能体完成什么类型的项目？

## Skill Execution Checklist

When using this skill, complete this checklist:

**User Interview:** project type / final goal / tech stack / agent config / execution style / failure handling / permissions

**Workspace Setup:** `.agent-workspace/` + all subdirectories created

**Agent Files:** Main Coordinator / Planning / Development / Testing Agents / Final Review / Custom Agents (if needed)

**Workflow Files:** user requirement / project context / constraints / logs initialized / planner executed / task list / acceptance criteria

**Execution:** task loop started / dev agents executed / test agents executed / failures assigned back / re-tests assigned back / bug history updated / all tasks completed / final review / user acceptance checklist