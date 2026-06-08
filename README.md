# Brief — Claude Code Plugin

Morning briefing skill for Claude Code. Summarizes your unread Gmail and recent Slack activity across your key channels, then reads it aloud.

## Install

```
/plugin add stickyamor/brief-plugin
```

## Usage

```
/brief
```

Or just ask:

> "Give me my morning briefing"

Claude will:
1. Check your Gmail for unread emails (via browser automation)
2. Scan your configured Slack channels for recent activity
3. Surface priority messages and @mentions first
4. Read the summary aloud (macOS only)

## Setup

After installing, you need to configure your Slack channels and user ID once. Open the skill file and edit the configuration section:

```
~/.claude/plugins/cache/.../skills/brief/SKILL.md
```

You'll need:
- **Your Slack user ID** — Slack → profile → "Copy member ID"
- **Channel IDs** — right-click a channel in Slack → "Copy link" (the `C...` code at the end)
- **Priority people** — Slack user IDs of teammates to always surface first

## Requirements

- Claude Code with plugin support
- Slack MCP plugin connected to your workspace
- Gmail open and logged in in your browser (for the email step)
- macOS with `say` command (for read-aloud — optional)

## Features

- Parallel Slack channel reads (up to 8 at a time) for speed
- Monday mode: automatically looks back 72 hours to cover the weekend
- Priority channels and people surfaced at the top
- @mention detection — flags when someone tagged you
- Read aloud via macOS `say` with natural spoken phrasing
