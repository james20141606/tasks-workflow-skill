---
name: tasks-workflow-init
description: Use when starting a new code project that needs structured task management, RIPER-7 lifecycle, version planning, session handoff, and daily reporting. Triggers include "init workflow", "bootstrap .tasks", "initialize project workflow", "新项目初始化工作流", "初始化任务工作流".
author: junnan.cheng
---

# .tasks 工作流引导技能

一次性为新项目创建完整的 .tasks 工作流基础设施，包括：
- CLAUDE.md（AI 行为宪法，RIPER-7 生命周期 + 风险分级）
- .tasks/ 目录结构（版本规划指南 + 风险评估框架）
- .claude/commands/（handoff.build、handoff.exec、daily-report 斜杠命令）
- .gitignore 追加 handoff.md

---

## 第一步：变量收集

使用 AskUserQuestion 向用户询问以下变量（一次性询问）：

1. **项目名称**（必填）— 用于 daily-report 等模板中的项目标识
2. **技术栈**（必填）— 如 "React + TypeScript + Vite"、"Python + FastAPI"
3. **回复语言**（默认：中文）— CLAUDE.md 中 AI 回复使用的语言
4. **Git 作者签名**（默认：从 `git config user.name` 和 `git config user.email` 读取）— 格式 `名字 <邮箱>`
5. **回归检查命令**（默认：`pnpm lint && pnpm tsc --noEmit`）— 附录 F 最小回归门禁
6. **其他自定义约束**（可选）— 用户希望写入"重要约束"段的额外规则

---

## 第二步：安全检查

在执行前检查以下文件/目录是否已存在：
- `CLAUDE.md`
- `.tasks/`
- `.claude/commands/`

如果**任何一项已存在**，向用户显示已存在的文件清单，并询问：
- 覆盖全部（将替换所有已有文件）
- 仅补充缺失（跳过已存在的文件，只创建缺少的）
- 取消操作

如果用户选择取消，停止执行并告知。

---

## 第三步：执行清单（严格顺序）

### 3.1 读取模板

使用 Read 工具读取以下 references/ 模板文件：
- `references/claude-md-template.md`
- `references/version-planning-guide.md`
- `references/handoff-build-command.md`
- `references/handoff-exec-command.md`
- `references/daily-report-command.md`
- `references/task-evaluation-framework.md`

### 3.2 生成 CLAUDE.md

读取 `references/claude-md-template.md`，替换以下占位符：
- `{{LANGUAGE}}` → 用户指定的回复语言
- `{{GIT_AUTHOR}}` → 用户指定的 Git 作者签名
- `{{CUSTOM_CONSTRAINTS}}` → 用户指定的自定义约束（如无则删除该行）
- `{{REGRESSION_COMMANDS}}` → 用户指定的回归检查命令

将结果写入项目根目录的 `CLAUDE.md`。

### 3.3 创建 .tasks/ 目录结构

```
.tasks/
├── VERSION-PLANNING-GUIDE.md    ← 从 references/version-planning-guide.md 复制
├── task_evaluation_framework.md ← 从 references/task-evaluation-framework.md 复制
├── active/
├── completed/
└── suspended/
```

### 3.4 创建 .claude/commands/

```
.claude/commands/
├── handoff.build.md  ← 从 references/handoff-build-command.md 复制
├── handoff.exec.md   ← 从 references/handoff-exec-command.md 复制
└── daily-report.md   ← 从 references/daily-report-command.md 复制
```

### 3.5 更新 .gitignore

检查项目根目录的 `.gitignore` 是否存在：
- 如果存在，检查是否已包含 `handoff.md`，未包含则追加
- 如果不存在，创建 `.gitignore` 并写入 `handoff.md`

---

## 第四步：完成指引

所有文件创建完成后，向用户输出以下信息：

```
工作流初始化完成！已创建以下文件：

项目根目录/
├── CLAUDE.md                      ← AI 行为宪法（RIPER-7 + 风险分级）
├── .tasks/
│   ├── VERSION-PLANNING-GUIDE.md  ← 版本规划方法论
│   ├── task_evaluation_framework.md ← 风险评估框架
│   ├── active/                    ← 活跃任务
│   ├── completed/                 ← 已完成任务
│   └── suspended/                 ← 暂停任务
├── .claude/commands/
│   ├── handoff.build.md           ← /handoff.build 会话衔接构建
│   ├── handoff.exec.md            ← /handoff.exec 会话衔接执行
│   └── daily-report.md            ← /daily-report 每日工作日报
└── .gitignore                     ← 已追加 handoff.md

可用命令：
- /handoff.build — 在会话结束前保存上下文到 handoff.md
- /handoff.exec  — 在新会话开始时读取 handoff.md 继续工作
- /daily-report  — 生成当日工作日报

下一步建议：
1. 用 VERSION-PLANNING-GUIDE.md 中的方法论制定版本开发计划
2. 开始新任务时，AI 会自动按 RIPER-7 生命周期管理
3. 长会话结束前用 /handoff.build 保存进度
```
