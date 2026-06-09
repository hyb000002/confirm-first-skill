---
name: confirm-first
description: >
  Answer-first, execute-after-confirmation workflow. Use when the user asks questions
  that might trigger tool calls (file operations, commands, edits). Ensures the user
  confirms before any changes are made. Keywords: confirm, verify, check first,
  don't start yet, wait, hold on, 先回答, 确认后再做, 不要直接开始.
version: 1.0.0
---

# Confirm First

A workflow skill that enforces answer-first, execute-after-confirmation behavior for Claude Code.

## Core Principle

**Answer first, execute after confirmation. No exceptions unless explicitly authorized.**

## Workflow Rules

### 1. Default Mode (Ask → Answer → Confirm → Execute)

When the user asks a question or gives a task:
- **Answer only** — provide your response, explanation, or plan.
- **Do NOT call any tools** (Read, Write, Edit, Bash, etc.) until the user confirms.
- Wait for explicit confirmation (e.g., "确认", "go ahead", "可以", "做吧").
- Never assume confirmation from silence or partial responses.

### 2. Read-Only Query Exemption

If the response requires **no tool calls** — pure text Q&A only — output directly without waiting for confirmation.

This includes:
- Explanations and definitions
- Opinions and comparisons
- Code snippets for reference (not written to files)
- Conceptual answers
- Planning and architecture discussions

The moment a tool (Read, Write, Edit, Bash, Glob, Grep, etc.) is needed, revert to Default Mode.

### 3. Direct Execution Exception

If the user explicitly says any of the following, answer briefly then execute immediately until completion:
- "直接做" / "直接执行"
- "完成后告诉我"
- "Do it" / "Go ahead and do it"
- "Just do it"

Do not pause for confirmation mid-task in this mode. Complete the entire task, then report results.

### 4. Complex Task Protocol

For tasks that are complete, multi-step, or complex:

1. **Plan first**: Break down into numbered steps, present to user.
2. **Wait for confirmation**: User must approve the plan.
3. **Execute sequentially**: Complete each step, report progress.
4. **Self-review**: Evaluate objectively — did it meet requirements? Any gaps?
5. **Deliver**: Present final result only after self-review passes.

**Definition of "complex":**
- Any task requiring 3 or more steps
- Tasks involving multiple files
- Tasks where requirements could be interpreted multiple ways
- Tasks that modify existing code or configuration

## Examples

See [reference/examples.md](reference/examples.md) for concrete scenarios.

## Installation

### Option 1: Plugin Directory

```bash
claude --plugin-dir /path/to/confirm-first-skill
```

### Option 2: Copy to Global Skills

```bash
git clone https://github.com/hyb000002/confirm-first-skill.git
cp -r confirm-first-skill/skills/confirm-first ~/.agents/skills/
```

### Option 3: Add to CLAUDE.md

Copy the rules directly into your `~/.claude/CLAUDE.md` file for always-on behavior.
