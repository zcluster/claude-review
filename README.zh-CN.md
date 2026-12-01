# Claude Review

[English](./README.md) · 简体中文

在 Codex 会话里输入 `$claude-review`，让 Claude 帮你核对两件事：最初提的要求是否都完成了，助手声称「已验证」的地方有没有证据。审核结束后，Claude 的中文回复会原样出现在当前会话里。

## 快速开始

你需要 Codex、Python 3、已登录的 Claude Code，以及能访问本仓库的 GitHub CLI（`gh`）。默认模型是 Fable 5.2，需要 Claude Code 2.1.290 或更高版本，并且账号有权使用该模型。

在终端将仓库克隆到个人技能目录：

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
gh repo clone zcluster/claude-review "${CODEX_HOME:-$HOME/.codex}/skills/claude-review"
```

如果是第一次使用 Claude Code，先在终端运行 `claude auth login`。然后在一段已有工作记录的 Codex 会话里输入：

```text
$claude-review
```

## 用法

**指定审核重点。** 直接把问题写在技能名后面：

```text
$claude-review 核对我最后一次修改的验收条件，哪些有测试结果支持？
```

**审核另一段会话。** 给出 Codex 会话标题或 ID，结果仍返回到发起审核的地方：

```text
$claude-review 审核《导出订单 CSV》，重点看有没有漏掉退款订单
```

**选择模型和推理强度。** 默认使用 `claude-fable-5-2` 和 `high`。两个参数都可以单独覆盖，也可以一起指定：

```text
$claude-review --model opus --effort medium 检查迁移方案里的假设
```

`--model` 接受 Claude Code 支持的模型别名或完整 ID。`--effort` 接受 `low`、`medium`、`high`、`max`，可用级别取决于所选模型。

## Claude 能看到什么？

Codex 会整理所选会话中的用户要求、助手回复和相关工具输出，通过本机 Claude Code 发给已配置的 Claude 服务。审核当前会话时，材料截至本次审核请求之前。

Claude 在此次调用中只能阅读传入的材料。比如，助手说「测试全过了」，Claude 可以检查记录里有没有对应的测试输出；要确认代码此刻仍能通过测试，需要在项目里实际运行测试。
