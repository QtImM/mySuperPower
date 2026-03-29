# Superpowers 使用总结

本文档面向在 VS Code 中使用 Codex 插件的用户，介绍 `superpowers` 项目的主要功能，以及在日常开发中如何显式调用这些 skills。

## 这是什么

`superpowers` 不是一个需要启动的 Web 应用，而是一组提供给 AI 编码代理使用的工作流技能。它的核心内容位于仓库的 `skills/` 目录中。

安装完成后，Codex 会在启动时扫描用户级技能目录，并在合适的任务里自动发现和使用这些 skills。你也可以在对话里直接点名某个 skill，让 Codex 按指定流程工作。

## 它能做什么

### 流程总控

- `using-superpowers`
  - 作用：要求代理在开始做事前先检查是否存在合适的 skill 可用。
  - 适合：所有对话的入口规则。

### 需求澄清与方案设计

- `brainstorming`
  - 作用：在写代码前先澄清目标、边界、方案和取舍。
  - 适合：新功能、重构、需求不清晰、方案需要评估时。

- `writing-plans`
  - 作用：把已经确认的设计拆成一组具体的小任务。
  - 适合：中大型改动、希望代理按步骤推进时。

### 实现与并行开发

- `executing-plans`
  - 作用：按计划逐批执行任务，并在关键节点汇报进度。
  - 适合：你已经有计划，希望稳步推进实现时。

- `subagent-driven-development`
  - 作用：把计划拆给子代理执行，并进行阶段性审查。
  - 适合：复杂任务、较长时间的自主开发。
  - 说明：通常依赖 Codex 的多代理能力。

- `dispatching-parallel-agents`
  - 作用：把独立子任务并行分发给多个代理。
  - 适合：不同模块、不同文件、不同问题可以并行处理时。
  - 说明：通常依赖 Codex 的多代理能力。

### 测试与质量保证

- `test-driven-development`
  - 作用：严格遵循 RED -> GREEN -> REFACTOR 的 TDD 流程。
  - 适合：修 bug、加功能、补测试、控制回归风险时。

- `verification-before-completion`
  - 作用：在声称任务完成前做针对性验证。
  - 适合：修复类任务、回归风险较高的改动。

- `requesting-code-review`
  - 作用：在阶段完成后主动做代码审查。
  - 适合：希望代理自己先挑问题时。

- `receiving-code-review`
  - 作用：系统地处理 review 反馈。
  - 适合：收到 PR 评论、人工 review、机器人 review 后。

### 调试与问题定位

- `systematic-debugging`
  - 作用：通过系统化步骤定位根因，而不是凭感觉猜。
  - 适合：难复现问题、偶发错误、复杂故障排查。

### 分支与交付收尾

- `using-git-worktrees`
  - 作用：创建隔离工作区和分支，避免多个任务互相污染。
  - 适合：并行开发多个任务，或你想保持当前工作目录干净时。

- `finishing-a-development-branch`
  - 作用：开发完成后做收尾，包括验证、整理结果、决定后续去向。
  - 适合：一轮任务结束时。

### 扩展能力

- `writing-skills`
  - 作用：指导你编写自己的 skill。
  - 适合：你想把团队自己的开发规范也做成 skill 时。

## 如何调用

### 方式一：让 Codex 自动触发

安装好后，Codex 在以下类型的任务里通常会自动匹配 skill：

- “帮我设计这个功能”
- “这个 bug 为什么会出现”
- “帮我做一个重构计划”
- “按测试驱动实现这个需求”

不过在刚开始使用时，建议优先用显式调用，结果更稳定。

### 方式二：显式点名 skill

你可以在对话里直接写 skill 名称，最简单的模式是：

```text
use <skill-name> to <goal>
```

例如：

```text
use brainstorming to design this feature
```

```text
use systematic-debugging to investigate this bug
```

```text
use writing-plans for this refactor
```

```text
use test-driven-development to implement this change
```

## 常用调用模板

### 1. 做新功能

```text
Use brainstorming to help me design this feature.
After we agree on the design, use writing-plans.
Then implement it with test-driven-development.
```

### 2. 查 bug

```text
Use systematic-debugging to find the root cause of this issue.
Once confirmed, fix it with test-driven-development.
Then use verification-before-completion before you say it's done.
```

### 3. 做中大型重构

```text
Use brainstorming to propose a safe refactor plan.
Then use writing-plans with small concrete tasks.
Execute the plan step by step and verify each phase.
```

### 4. 希望并行推进

```text
Use writing-plans first.
Then use subagent-driven-development to execute the plan.
```

### 5. 处理 code review

```text
Use receiving-code-review to address the feedback in this PR.
```

## 在 VS Code 版 Codex 中的使用建议

- 优先显式提 skill 名称，不要只说“帮我改代码”。
- 对大任务，先 `brainstorming`，再 `writing-plans`，最后再实现。
- 对 bug，先 `systematic-debugging`，不要一上来就直接改。
- 对实现任务，优先加上 `test-driven-development`，这样更稳。
- 如果你发现插件没有自动触发 skill，通常重新开启一个新会话会更可靠。

## 一个推荐流程

适合大多数功能开发任务的流程如下：

1. `brainstorming`
2. `writing-plans`
3. `test-driven-development`
4. `requesting-code-review`
5. `verification-before-completion`
6. `finishing-a-development-branch`

如果你的 Codex 支持多代理，也可以把第 3 步替换为 `subagent-driven-development`。

## 更新与维护

如果你通过用户级技能目录把本仓库的 `skills/` 挂给 Codex 使用，那么更新方式通常只需要：

```bash
git pull
```

随后重启 Codex 或重新开启会话即可。

## 相关路径

- 仓库根目录：`C:\Users\Tim\Documents\GitHub\superpowers`
- skills 目录：`C:\Users\Tim\Documents\GitHub\superpowers\skills`
- 本文档：`C:\Users\Tim\Documents\GitHub\superpowers\docs\USING-SUPERPOWERS.zh-CN.md`
