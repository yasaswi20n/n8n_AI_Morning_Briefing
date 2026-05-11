# n8n Import Guide

This guide explains how to import `workflow.json` into your n8n instance and get it running.

---

## Prerequisites

You need a running n8n instance. Options:

- **Self-hosted n8n** — installed on your own server or local machine
- **n8n Cloud** — managed instance at [app.n8n.io](https://app.n8n.io)
- **Docker** — run `docker run -it --rm --name n8n -p 5678:5678 docker.n8n.io/n8nio/n8n`

If you need to install n8n, see the [official n8n installation docs](https://docs.n8n.io/hosting/installation/).

---

## Importing the Workflow

### Method 1: Import via the UI (recommended)

1. Open your n8n instance in a browser (usually `http://localhost:5678`)
2. Click **Workflows** in the left sidebar
3. Click **+ New** to open a blank workflow canvas
4. Click the **...** menu in the top-right corner of the canvas
5. Select **Import from file...**
6. Navigate to and select `workflow.json` from this repository
7. The workflow loads with all 17 nodes visible on the canvas

### Method 2: Import via URL (if hosting the repo publicly)

1. Go to **Workflows** → **+ New** → **...** → **Import from URL**
2. Paste the raw GitHub URL of `workflow.json`
   - Format: `https://raw.githubusercontent.com/YOUR_USERNAME/REPO_NAME/main/workflow.json`

---

## After Importing

Once imported, you will see 17 nodes on the canvas arranged left to right. The workflow is **inactive** by default.

### Required configuration before activating:

1. **Add Telegram credential** — [Follow this guide](telegram-bot-setup.md)
2. **Set Chat ID** — Double-click "Send Telegram Briefing" node → set Chat ID
3. **Test with manual trigger** — Click "Manual Trigger" node → Execute step
4. **Activate** — Toggle the **Active** switch in the top-right corner

---

## Verifying the Node Layout

After import, your canvas should show these 17 nodes (left to right):

```
[Schedule Trigger]   [Fetch Google News AI]   [Tag Google News]    \
[Manual Trigger] →   [Fetch Hacker News AI] → [Tag Hacker News]   → [Merge All] → [Parse] → [IF] → [Format] → [Telegram]
                     [Fetch TechCrunch AI]    [Tag TechCrunch]    /
                     [Fetch The Decoder]      [Tag The Decoder]   /
                     [Fetch MIT Tech Review]  [Tag MIT Tech Review]
```

Both triggers fan out directly to all 5 fetch nodes — there is no separate "Merge Triggers" node (n8n's `passThrough` merge mode crashes during manual execution in 2.4.x).

If nodes appear stacked or overlapping, press **Ctrl+Shift+H** (or **Cmd+Shift+H** on Mac) to auto-fit the canvas.

---

## Workflow Settings

The workflow is pre-configured with:
- **Timezone:** America/New_York (EST)
- **Execution order:** v1 (required for parallel branches)
- **Save manual executions:** enabled (so you can review test runs)

To change the timezone: click the **Settings** tab (gear icon in top bar) → edit **Timezone**.

---

## Troubleshooting Import Issues

**"Workflow could not be imported"**
- Make sure you're selecting the `workflow.json` file, not any other file
- Ensure your n8n version is 1.0 or later (the JSON uses v1 execution order)

**Nodes appear but have red error badges**
- This usually means credentials are not yet configured — add the Telegram credential first

**"Unknown node type" error**
- Your n8n instance may be outdated. Update to the latest version: `npm update -g n8n`
