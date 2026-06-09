# Confirm First Skill

A workflow skill for [Claude Code](https://claude.ai/code) that enforces **answer-first, execute-after-confirmation** behavior. Prevents unwanted file modifications by requiring user confirmation before any tool execution.

## Why This Skill?

By default, Claude Code may start executing tasks immediately after understanding your request. This skill changes that behavior:

- **Questions?** → Claude answers directly (no confirmation needed for pure text)
- **Tasks that need tools?** → Claude explains what it will do, then waits for your OK
- **Complex tasks?** → Claude plans first, you approve, then it executes step by step

No more surprises. No more unwanted file changes.

## Rules

| Situation | Behavior |
|-----------|----------|
| Pure text Q&A | Answer directly, no confirmation |
| Single tool call | Explain → wait for confirmation → execute |
| Complex task (3+ steps) | Plan → confirm → execute → self-review → deliver |
| User says "直接做" | Execute immediately without pausing |

## Installation

### Option 1: Plugin Directory (Recommended)

Clone this repo and point Claude Code to it:

```bash
git clone https://github.com/hyb000002/confirm-first-skill.git
claude --plugin-dir ./confirm-first-skill
```

### Option 2: Copy to Global Skills

```bash
git clone https://github.com/hyb000002/confirm-first-skill.git
cp -r confirm-first-skill/skills/confirm-first ~/.agents/skills/
```

### Option 3: Manual — Add to CLAUDE.md

Copy the rules from [`skills/confirm-first/SKILL.md`](skills/confirm-first/SKILL.md) into your `~/.claude/CLAUDE.md` file. This makes the rules always-on without needing the plugin system.

## Usage

Once installed, the skill activates automatically when Claude detects a task that requires tool execution. You can also invoke it manually:

```
/confirm-first
```

## Trigger Phrases

The skill also activates when you say things like:
- "确认后再做"
- "不要直接开始"
- "先告诉我你打算怎么做"
- "Wait, don't start yet"
- "Check with me first"

## Examples

See [reference/examples.md](skills/confirm-first/reference/examples.md) for detailed scenarios.

## Quick Reference

```
You: "什么是闭包？"
Claude: (直接解释，无需确认)

You: "帮我看看 config.json 的内容"
Claude: "我需要读取 config.json，确认后查看。"
You: "确认"
Claude: (读取并展示)

You: "给项目加个日志系统"
Claude: "规划如下：1... 2... 3... 确认后开始。"
You: "可以"
Claude: (逐步执行)

You: "直接做"
Claude: (立即执行，不再等待)
```

## License

MIT
