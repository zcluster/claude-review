# Claude Review

English · [简体中文](./README.zh-CN.md)

Type `$claude-review` in a Codex chat to have Claude check whether Codex fulfilled your requests and whether the session record supports its claims. Claude writes the review in Chinese, and Codex returns it verbatim in the chat where you asked.

## Quick start

You’ll need Codex, Python 3, Claude Code, and the GitHub CLI (`gh`) for the install command below. The default model, Fable 5.2, requires Claude Code 2.1.290 or later and an account with access to the model.

Clone the repository into your personal Codex skills directory from a terminal.

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
gh repo clone zcluster/claude-review "${CODEX_HOME:-$HOME/.codex}/skills/claude-review"
```

If you haven’t signed in to Claude Code yet, run `claude auth login` in your terminal. Then open a Codex chat with some work to review and enter:

```text
$claude-review
```

## Usage

**Focus on a question.** Add it after the skill name.

```text
$claude-review Which of my revised acceptance criteria are covered by the test results?
```

**Review another chat.** Give its title or session ID. The review appears in the chat where you invoked the skill.

```text
$claude-review Review the chat titled “Export orders to CSV”. Did the export include refunded orders?
```

**Choose a model or reasoning effort.** The defaults are `--model claude-fable-5-2` and `--effort high`. You can override either option independently.

```text
$claude-review --model opus --effort medium Check the assumptions behind the migration plan.
```

`--model` accepts a Claude Code model alias or a full model ID. The skill accepts `low`, `medium`, `high`, and `max` for `--effort`. Availability depends on the model.

## What can Claude see?

Codex gathers your requests, the assistant’s replies, and relevant tool output from the selected chat. It sends that material to your configured Claude service through the local Claude Code CLI. When you review the current chat, the record ends just before the review request.

The review runs with tools disabled. If Codex said “all tests passed,” Claude can check whether the recorded test output supports that claim. Checking whether the tests still pass today requires a fresh test run in the project.
