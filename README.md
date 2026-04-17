# Claude Code Status Line Setup

A custom status line for Claude Code that shows model name, context usage, rate limits, and project folder — all in one line.

## Preview

```
Claude Sonnet 4.6 | my-project | ctx ████████████░░░░░░░░ 60% (~80k left) | 5h: 75% (resets 2h30m) | 7d: 82% (resets 4d12h)
```

## What It Shows

| Field | Description |
|---|---|
| Model name | Current Claude model (e.g. `Claude Sonnet 4.6`) |
| Project folder | Basename of your working directory |
| Context bar | 20-char block bar + % + remaining tokens |
| 5h reset | 5-hour rate limit remaining + countdown |
| 7d reset | 7-day rate limit remaining + countdown |

## How to Set It Up

### Option 1 — Use the `/statusline` slash command (easiest)

In a Claude Code session, type:

```
/statusline model name, remaining context as a progressbar, reset time, weekly reset time currant remaining context, project folder
```

Claude will generate the script and wire it into your settings automatically.

### Option 2 — Manual setup

**Step 1:** Copy the script to `~/.claude/statusline-command.sh` and make it executable:

```bash
chmod +x ~/.claude/statusline-command.sh
```

**Step 2:** Add the following to `~/.claude/settings.json`:

```json
{
  "statusCommand": "~/.claude/statusline-command.sh"
}
```

> If `settings.json` already has other keys, add `"statusCommand"` alongside them.

**Step 3:** Restart Claude Code. The status line appears at the bottom of the terminal.

## Requirements

- Claude Code CLI (any recent version)
- `jq` installed (`apt install jq` / `brew install jq`)
- A terminal that supports ANSI color codes

## Customizing

To change what is displayed, run `/statusline` again with a different prompt describing what you want. For example:

```
/statusline model name, context bar, 5h reset only
```
