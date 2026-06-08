---
name: brief
description: Morning briefing — summarizes unread Gmail and recent Slack activity across your key channels, then reads it aloud. Trigger on /brief or "morning briefing".
---

# Morning Briefing

Produce a concise summary of the user's unread Gmail and Slack updates.

## Setup (first time only)

Before using this skill, update the configuration below with your own values:

1. **Your Slack user ID** — open Slack → click your profile → "Copy member ID"
2. **Channel IDs** — in Slack, right-click any channel → "Copy link" — the ID is the `C...` code at the end
3. **Priority people** — Slack user IDs of teammates whose messages should always surface first
4. **Voice** (macOS only) — run `say -v '?'` in Terminal to list available voices

---

## Configuration

Edit these values to match your workspace before running:

```
MY_SLACK_USER_ID = YOUR_USER_ID          # e.g. U03NN8Q3WQZ
PRIORITY_PEOPLE  = []                    # e.g. [{id: "U0465PZP7RP", name: "Susan Cho"}]

PRIORITY_CHANNELS = [
  # { id: "C073730NM2S", name: "#design" },
]

CHANNELS = [
  # Add your channels here:
  # { id: "C0396UV6RH9", name: "#platform" },
  # { id: "C02BJSV94UD", name: "#general" },
]
```

---

## Step 1: Gmail (via Sonnet subagent)

Spawn a Sonnet subagent to handle Gmail browser automation — Haiku cannot reliably navigate multi-step browser flows with screenshots.

```
Agent({
  model: "sonnet",
  prompt: "You are fetching unread Gmail for a morning briefing. Use the browser/tabs MCP tools to:\n1. Open https://mail.google.com in a new tab\n2. Wait for it to load and take a screenshot\n3. Identify up to 10 unread/bold emails\n4. Click into each, read sender, subject, date, and body summary (1-2 sentences)\n5. Return a JSON array: [{sender, subject, date, summary}]\nReturn ONLY the JSON array, no other text.",
  description: "Fetch unread Gmail"
})
```

Wait for the subagent result. If it fails or returns nothing, note "No unread emails" and continue.

## Step 2: Slack (via Slack plugin)

1. Calculate a Unix timestamp for 24 hours ago (`date -v-24H +%s` on macOS, `date -d '24 hours ago' +%s` on Linux). For Monday briefings, use 72 hours ago to cover the weekend.
2. Read from the CHANNELS list above. Call `slack_read_channel` on each channel ID with `oldest` set to the timestamp and `limit` set to 10. Batch up to 8 calls in parallel.
3. Skip channels with no messages in the time window.
4. Summarize key updates per channel in 1-3 bullet points.
5. If any message @mentions MY_SLACK_USER_ID, call it out explicitly: **"[Person] tagged you: [summary]"** — these are high priority.
6. Flag any message from a PRIORITY_PEOPLE user in any channel under a "Priority Updates" heading.
7. Do NOT mark anything as read.

## Step 3: Combine into a briefing

```
# Morning Briefing

## Email
- **[Sender] — Subject** — Summary
(or "No unread emails")

## Slack

### Priority Updates
#### #channel-name
- Update from priority person or @mention

### #channel-name
- Key update 1
- Key update 2

(or "No unread Slack messages")
```

Keep summaries concise. Highlight anything urgent or that needs a response.

## Step 4: Read aloud (macOS only)

Convert the briefing to natural spoken text — no markdown symbols, no hashtags, no bullet markers. Then run:

```bash
say -v "Ava (Enhanced)" -r 180 "<spoken text>"
```

Break into multiple `say` calls if the text is long. Escape quotes and special characters for the shell. If `say` is unavailable (non-macOS), skip this step silently.
