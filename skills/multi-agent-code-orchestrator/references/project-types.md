# Project-Specific Agent Adaptations

This file describes which agents to use for different project types, and how to create custom agents.

## Project Type → Agent Configuration

Select the appropriate agent set based on the project type collected during the user interview.

### Front-End Project

Recommended Agents:

- dg-planner.md
- dg-frontend-dev.md (or dg-code-dev.md)
- dg-tester-functional.md
- dg-tester-layout.md
- dg-tester-beauty.md
- dg-tester-animation.md
- dg-final-reviewer.md

### Back-End Project

Recommended Agents:

- dg-planner.md
- dg-backend-dev.md (or dg-code-dev.md)
- dg-api-tester.md
- dg-security-reviewer.md
- dg-performance-tester.md
- dg-final-reviewer.md

### Full-Stack Project

Recommended Agents:

- dg-planner.md
- dg-frontend-dev.md
- dg-backend-dev.md
- dg-database-dev.md
- dg-api-tester.md
- dg-tester-layout.md
- dg-tester-functional.md
- dg-final-reviewer.md

### Mini-Program Project

Recommended Agents:

- dg-planner.md
- dg-mini-program-dev.md
- dg-tester-functional.md
- dg-tester-layout.md
- dg-tester-beauty.md
- dg-final-reviewer.md

### PPT / Video / Page Generation Project

Recommended Agents:

- dg-planner.md
- dg-slide-dev.md
- dg-slide-tester-layout.md
- dg-slide-tester-beauty.md
- dg-slide-tester-animation.md
- dg-final-reviewer.md

### Machine Learning Project

Recommended Agents:

- dg-planner.md
- dg-data-agent.md
- dg-model-dev.md
- dg-training-tester.md
- dg-evaluation-agent.md
- dg-final-reviewer.md

### Documentation / LaTeX Project

Recommended Agents:

- dg-planner.md
- dg-doc-writer.md
- dg-latex-checker.md
- dg-content-reviewer.md
- dg-final-reviewer.md

## Optional Custom Agent Names

When the user needs custom agents, these are recommended naming patterns:

- dg-backend-dev.md
- dg-frontend-dev.md
- dg-database-dev.md
- dg-api-tester.md
- dg-security-reviewer.md
- dg-performance-tester.md
- dg-docs-writer.md
- dg-refactor-agent.md
- dg-mini-program-dev.md
- dg-yolov8-dev.md
- dg-latex-writer.md
- dg-ppt-slide-dev.md

## Custom Agent Creation Procedure

If the user requests custom Agents, ask:

> 你想新增哪些自定义智能体？
> 请按下面格式提供：
> Agent 名称：  
> 职责：  
> 需要读取的文件：  
> 需要输出的文件：  
> 是否允许执行命令：  
> 是否允许修改代码：

Then generate Agent files under `.agent-workspace/agents/`. Each custom Agent must follow the standard Agent Markdown Template defined in the SKILL.md.