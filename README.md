# AI Morning Briefing — n8n Workflow

An automated n8n workflow that searches the web for the latest trending AI news every morning and delivers a formatted briefing to your Telegram. Covers AI model releases, research breakthroughs, industry developments, and trending discussions — sourced from Google News, Hacker News, TechCrunch, The Decoder, and MIT Technology Review.

Built-in quality controls: per-source diversification, stock/clickbait spam filter, HTML entity decoding, and a 24-hour freshness window so you only see what's new today.

**Runs automatically every day at 7:00 AM. Also fires instantly on manual trigger.**

---

## What You Get

Each morning, your Telegram receives a message like this:

```
AI Morning Briefing
Monday, April 7, 2026

8 stories from across the web
──────────────────────────────

1. OpenAI Releases GPT-5 With 2x Reasoning Improvement
   The latest flagship model achieves state-of-the-art on all major benchmarks...
   — Google News

2. Anthropic's Claude 4 Now Available in API
   Enterprise customers can access the new model starting today...
   — TechCrunch

...

Updated: 07:00 AM EST
```

---

## Prerequisites

You'll need three things. If you don't have them yet, follow the linked guides — total setup time is ~10 minutes.

- [ ] A running **n8n instance** → [docs/n8n-self-host.md](docs/n8n-self-host.md) (Docker / npm / Compose)
- [ ] A **Telegram Bot Token** → [docs/telegram-bot-setup.md § Step 1](docs/telegram-bot-setup.md#step-1--create-your-bot-and-get-the-token)
- [ ] Your **Telegram Chat ID** → [docs/telegram-bot-setup.md § Step 2](docs/telegram-bot-setup.md#step-2--find-your-chat-id)

---

## Quick Start (5 Steps)

### Step 1 — Clone this repository

```bash
git clone https://github.com/YOUR_USERNAME/n8n_AI_Morning_Briefing.git
cd n8n_AI_Morning_Briefing

```

> First time using n8n? Spin up a local instance in 5 minutes with [docs/n8n-self-host.md](docs/n8n-self-host.md).

### Step 2 — Import the workflow into n8n

1. Open your n8n instance in the browser
2. Go to **Workflows** in the left sidebar
3. Click **+ New Workflow** → then click the **...** menu (top right) → **Import from file**
4. Select `workflow.json` from this folder
5. The workflow will open with all 17 nodes on the canvas

For detailed import instructions: [docs/n8n-import-guide.md](docs/n8n-import-guide.md)

### Step 3 — Add your Telegram Bot credential

1. In n8n, go to **Settings** → **Credentials** → **+ Add credential**
2. Search for and select **Telegram API**
3. Paste your Bot Token into the **Access Token** field
4. Click **Save**

Don't have a bot token yet? [Get one from BotFather](docs/telegram-bot-setup.md) (5 minutes).

### Step 4 — Set your Telegram Chat ID

1. Open the workflow canvas
2. Double-click the **"Send Telegram Briefing"** node (rightmost node)
3. In the **Credential** dropdown, select the Telegram credential you just created
4. In the **Chat ID** field, replace `YOUR_TELEGRAM_CHAT_ID` with your actual chat ID

Don't know your chat ID? [Here's how to find it](docs/telegram-bot-setup.md#finding-your-chat-id).

### Step 5 — Test and activate

1. Click **"Manual Trigger"** node → click **"Execute step"** to run once immediately
2. Check your Telegram — a briefing message should arrive within 10 seconds
3. Once confirmed, click the **Active** toggle (top right of the canvas) to enable the daily 7 AM schedule

---

## Changing the Schedule

The default schedule is **7:00 AM EST daily**. To change it:

1. Double-click the **"Schedule Trigger"** node
2. Edit the **Cron Expression** field:
   - `0 7 * * *` = 7:00 AM every day (default)
   - `0 8 * * *` = 8:00 AM every day
   - `0 6 * * 1-5` = 6:00 AM weekdays only
   - `0 7 * * 1` = 7:00 AM every Monday only

To change the timezone: click the **Settings** tab of the workflow (gear icon) → change the **Timezone** field.

See [docs/customization.md](docs/customization.md) for more options.

---

## Customizing News Sources

The workflow fetches from 5 sources by default:

| Source | Coverage |
|--------|----------|
| Google News AI | Aggregated from 500+ publishers, constrained to last 24h via `when:1d` |
| Hacker News | Community-curated tech discussions, recency-sorted (`/search_by_date`) |
| TechCrunch AI | AI industry journalism, direct category feed |
| The Decoder | Dedicated AI news outlet, daily publication |
| MIT Technology Review | AI topic feed — research, policy, and analysis |

To add or remove sources: [docs/customization.md](docs/customization.md)

---

## Troubleshooting

Common issues and fixes: [docs/troubleshooting.md](docs/troubleshooting.md)

Quick checks:
- **No message received** → Check n8n Executions tab for errors; verify Chat ID is correct
- **"Could not parse entities" error** → Telegram credential is correct but Chat ID may be wrong
- **0 articles found** → All 5 sources may be temporarily unreachable; try again in a few minutes
- **Telegram credential error** → Re-enter the bot token in n8n Credentials

---

## Project Structure

```
workflow.json          # The complete n8n workflow — import this file
README.md              # This file
CLAUDE.md              # Context file for Claude Code AI assistant
.env.example           # Documents what credentials you need
.gitignore
docs/
  n8n-self-host.md         # Run your own n8n instance (Docker / npm / Compose)
  telegram-bot-setup.md    # Create a Telegram bot and find your chat ID
  n8n-import-guide.md      # Import the workflow into n8n
  customization.md         # Change schedule, sources, article count, filters
  troubleshooting.md       # Fix common errors
```

---

## How It Works

```
Every morning at 7AM (or on manual trigger)
  ↓
Fetch AI news from 5 sources in parallel (continueOnFail on each)
  ↓
Parse XML/JSON, decode HTML entities, deduplicate by URL
  ↓
Drop articles older than 30h (24h + buffer)
  ↓
Filter out stock/clickbait spam (BLOCK_PATTERNS)
  ↓
Diversify: take ≤2 per source, then fill by recency
  ↓
Sort top 8 newest first
  ↓
Format into Telegram HTML message
  ↓
Send to your Telegram chat
```

All 5 fetch nodes have fault tolerance — if one source is temporarily unavailable, the other 4 still provide articles.

---

## License

MIT — fork it, modify it, use it as you like.
