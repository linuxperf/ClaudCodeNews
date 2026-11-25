---
title: "Overview - Claude Code Docs"
date: 2026-11-25
source: "anthropic-docs"
original_url: "https://docs.anthropic.com/en/docs/claude-code/overview"
---

# Overview - Claude Code Docs

[查看原文](https://docs.anthropic.com/en/docs/claude-code/overview)

## Get started

- Terminal
- VS Code
- Desktop app
- Web
- JetBrains
- Native Install (Recommended)
- Homebrew
- WinGet

```
curl -fsSL https://claude.ai/install.sh | bash

```


```
irm https://claude.ai/install.ps1 | iex

```


```
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd

```


```
brew install --cask claude-code

```


```
winget install Anthropic.ClaudeCode

```


```
cd your-project
claude

```

- Install for VS Code
- Install for Cursor
- macOS(Intel and Apple Silicon)
- Windows(x64)
- Windows ARM64
- On Ubuntu or Debian, where the app is in beta, install it with apt by following theLinux install instructions

## What you can do

Automate the work you keep putting off


```
claude "write tests for the auth module, run them, and fix any failures"

```

Build features and fix bugs

Create commits and pull requests


```
claude "commit my changes with a descriptive message"

```

Connect your tools with MCP

Customize with instructions, skills, and hooks

Run agents in parallel and build custom agents

Pipe, script, and automate with the CLI


```
# Analyze recent log output
tail -200 app.log | claude -p "Slack me if you see any anomalies"

# Automate translations in CI
claude -p "translate new strings into French and raise a PR for review"

# Bulk operations across files
git diff main --name-only | claude -p "review these changed files for security issues"

```

Schedule recurring tasks

- Cloud scheduled tasks, formerly routines, run in the cloud, so they keep running even when your computer is off. They can also trigger on API calls or GitHub events. Create them from the web, the Desktop app, or by running/schedulein the CLI.
- Desktop scheduled tasksrun on your machine, with direct access to your local files and tools
- /looprepeats a prompt within a CLI session for quick polling
Work from anywhere

- Step away from your desk and keep working from your phone or any browser withRemote Control
- MessageDispatcha task from your phone and open the Desktop session it creates
- Start a long-running task on thewebor theClaude mobile app, then pull it into your terminal withclaude --teleport. Teleport requires a claude.ai subscription.
- Run/desktopto continue your current terminal session in theDesktop app, where you can review diffs visually. The/desktophandoff requires a claude.ai subscription. Available on macOS and x64 Windows.
- Route tasks from team chat on Team and Enterprise plans: mention@ClaudeinSlackwith a bug report and get a pull request back

## Use Claude Code everywhere


## Next steps

- Quickstart: walk through your first real task, from exploring a codebase to committing a fix
- Store instructions and memories: give Claude persistent instructions with CLAUDE.md files and auto memory
- Common workflowsandbest practices: patterns for getting the most out of Claude Code
- Claude Academy: free self-paced courses, includingClaude Code 101andClaude Code in Action
- A harness for every task: how the Claude Code team usesdynamic workflowsto orchestrate many subagents at once
- Settings: customize Claude Code for your workflow
- Troubleshooting: solutions for common issues
- code.claude.com: demos, pricing, and product details
