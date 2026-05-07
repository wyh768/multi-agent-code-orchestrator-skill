# Workflow Details

This file contains detailed execution rules, log formats, and example coordinator-to-agent prompts.

## Workflow Execution Rules

### Rule 1: File-Based Communication

Agents must exchange information through files. Avoid long direct messages.

Good example:

> 请读取 .agent-workspace/tasks/task-001.md，并把开发报告写入 .agent-workspace/dev/task-001-implementation-report.md。完成后只返回报告路径。

Bad example:

> 这里是所有需求和代码，请你直接在对话里详细说明怎么做。

### Rule 2: Minimal Context for Each Agent

Each sub-Agent should only receive the files needed for the current task. Do not give every Agent the entire project history.

### Rule 3: Strict Output Format

Each Agent must return:

```
STATUS:
OUTPUT_PATH:
NOTES:
```

The Coordinator should reject overly long responses and ask the Agent to rewrite into the required format.

### Rule 4: Original Developer Fixes Bugs

When a test fails, the original Development Agent must fix the bug. This preserves context and responsibility.

### Rule 5: Original Tester Verifies Fixes

When a bug is fixed, the original Testing Agent that found the bug must verify the fix.

### Rule 6: Maximum Fix Loops

Default: max_fix_rounds = 3

After 3 failed fix attempts:

1. Stop the current task.
2. Write a failure summary.
3. Ask the user whether to:
   - continue fixing
   - simplify requirement
   - change implementation direction
   - skip current task
   - stop the project

### Rule 7: Logs Are Mandatory

The Coordinator must maintain these log files:

- .agent-workspace/logs/coordinator-log.md
- .agent-workspace/logs/agent-calls.md
- .agent-workspace/logs/bug-history.md
- .agent-workspace/logs/decision-log.md

---

## Log Formats

### Coordinator Log Format

```markdown
# Coordinator Log

## Project Start

- Time:
- User Goal:
- Tech Stack:
- Agent Configuration:

## Planning Phase

- Planner Output:
- Task List:
- Acceptance Criteria:

## Task Progress

### Task 001

- Status:
- Development Report:
- Changed Files:
- Functional Test:
- Layout Test:
- Beauty Test:
- Animation Test:
- Fix Rounds:
- Final Result:

## Final Review

- Final Review Report:
- Acceptance Checklist:
- Final Status:
```

### Agent Call Log Format

```markdown
# Agent Calls

## Call ID

- Time:
- Agent:
- Task:
- Input Files:
- Output Files:
- Status:
- Notes:
```

### Bug History Format

```markdown
# Bug History

## Bug ID

- Task:
- Found By:
- Test Report:
- Bug Summary:
- Assigned To:
- Fix Round:
- Fix Report:
- Re-test Report:
- Final Status:
- Experience Note:
```

### Decision Log Format

```markdown
# Decision Log

## Decision ID

- Time:
- Context:
- Options:
- Decision:
- Reason:
- Made By:
```

---

## Example Coordinator-to-Agent Prompts

### Coordinator-to-Developer Task Prompt

```
你是 dg-code-dev。

请读取以下文件：

- .agent-workspace/tasks/task-001.md
- .agent-workspace/plan/acceptance-criteria.md
- .agent-workspace/plan/architecture-notes.md

请完成 task-001 的开发任务。

要求：
1. 只实现当前任务。
2. 不修改无关文件。
3. 将修改文件列表写入：
   .agent-workspace/dev/task-001-changed-files.md
4. 将实现说明写入：
   .agent-workspace/dev/task-001-implementation-report.md

完成后只返回：

STATUS:
OUTPUT_PATH:
NOTES:
```

### Coordinator-to-Tester Task Prompt

```
你是 dg-tester-layout。

请读取以下文件：

- .agent-workspace/tasks/task-001.md
- .agent-workspace/plan/acceptance-criteria.md
- .agent-workspace/dev/task-001-changed-files.md
- .agent-workspace/dev/task-001-implementation-report.md

请检查 task-001 的布局质量。

你只能写测试报告，不能修改源代码。

请将报告写入：

.agent-workspace/test/task-001-layout-test.md

完成后只返回：

STATUS:
OUTPUT_PATH:
NOTES:
```

### Failure Loop Prompt

```
你是 dg-code-dev。

task-001 的布局测试失败。

请读取：

- .agent-workspace/test/task-001-layout-test.md
- .agent-workspace/tasks/task-001.md
- .agent-workspace/dev/task-001-implementation-report.md
- .agent-workspace/dev/task-001-changed-files.md

请修复报告中指出的问题。

要求：
1. 只修复报告中的问题。
2. 不重构无关代码。
3. 将修复说明写入：
   .agent-workspace/dev/task-001-fix-notes.md
4. 更新 changed files 文件。
5. 记录本次 bug 原因和避免经验。

完成后只返回：

STATUS:
OUTPUT_PATH:
NOTES:
```

### Re-Test Prompt

```
你是 dg-tester-layout。

task-001 的布局问题已经由原开发 Agent 修复。

请读取：

- .agent-workspace/test/task-001-layout-test.md
- .agent-workspace/dev/task-001-fix-notes.md
- .agent-workspace/dev/task-001-changed-files.md

请只复测之前失败的问题。

将复测结果更新到：

.agent-workspace/test/task-001-layout-test.md

完成后只返回：

STATUS:
OUTPUT_PATH:
NOTES:
```

---

## Skill Execution Checklist

When using this skill, complete this checklist:

### User Interview

- [ ] Project type collected
- [ ] Final goal collected
- [ ] Tech stack collected
- [ ] Agent configuration selected
- [ ] Execution style selected
- [ ] Failure handling confirmed
- [ ] Permission constraints confirmed

### Workspace Setup

- [ ] `.agent-workspace/` created
- [ ] `input/` created
- [ ] `agents/` created
- [ ] `plan/` created
- [ ] `tasks/` created
- [ ] `dev/` created
- [ ] `test/` created
- [ ] `logs/` created
- [ ] `final/` created

### Agent Files

- [ ] Main Coordinator Agent created
- [ ] Planning Agent created
- [ ] Development Agent created
- [ ] Testing Agents created
- [ ] Final Review Agent created
- [ ] Custom Agents created if needed

### Workflow Files

- [ ] User requirement saved
- [ ] Project context saved
- [ ] Constraints saved
- [ ] Logs initialized
- [ ] Planner executed
- [ ] Task list generated
- [ ] Acceptance criteria generated

### Execution

- [ ] Task loop started
- [ ] Development Agent executed
- [ ] Testing Agents executed
- [ ] Failures assigned back to original Developer
- [ ] Re-tests assigned back to original Tester
- [ ] Bug history updated
- [ ] All tasks completed
- [ ] Final review completed
- [ ] User acceptance checklist generated

---

## Final Delivery Format

At the end of setup, report to the user:

> 多智能体工作流已搭建完成。
>
> 当前阶段：已完成 Agent 文件创建和工作区初始化。
>
> 已创建的智能体：
> 1. dg-main-coordinator.md
> 2. dg-planner.md
> 3. dg-code-dev.md
> 4. dg-tester-functional.md
> 5. dg-tester-layout.md
> 6. dg-tester-beauty.md
> 7. dg-tester-animation.md
> 8. dg-final-reviewer.md
>
> 工作目录：.agent-workspace/
>
> 下一步：我将启动规划 Agent，生成任务列表和验收标准。

At the end of the whole project, report:

> 项目已完成，进入你的最终验收阶段。
>
> 已完成：
> - 项目需求拆解
> - 代码开发
> - 功能测试
> - 布局测试
> - 美观测试
> - 动画/交互测试
> - 修复循环
> - 最终审查
>
> 关键文件：
> - 最终总结：.agent-workspace/final/final-summary.md
> - 验收清单：.agent-workspace/final/user-acceptance-checklist.md
> - 最终审查：.agent-workspace/final/final-review-report.md
>
> 请根据验收清单检查项目是否达到你的要求。