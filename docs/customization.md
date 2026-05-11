# Customization Guide

This guide covers the most common ways to customize the AI Morning Briefing workflow.

---

## Change the Send Time

**Default:** 7:00 AM daily

1. Double-click the **"Schedule Trigger"** node
2. Edit the **Cron Expression** field

Common cron patterns:

| Time | Cron Expression |
|------|----------------|
| 6:00 AM daily | `0 6 * * *` |
| 7:00 AM daily | `0 7 * * *` (default) |
| 8:00 AM daily | `0 8 * * *` |
| 7:00 AM weekdays only | `0 7 * * 1-5` |
| 7:00 AM Mon, Wed, Fri | `0 7 * * 1,3,5` |
| 8:30 AM daily | `30 8 * * *` |

Cron format: `MINUTE HOUR DAY_OF_MONTH MONTH DAY_OF_WEEK`

---

## Change the Timezone

**Default:** America/New_York (EST/EDT)

1. Click the **Settings** tab in the top bar of the workflow canvas (gear icon)
2. Find the **Timezone** field
3. Type your timezone — use IANA format, e.g.:
   - `Asia/Kolkata` (IST, UTC+5:30)
   - `Europe/London` (GMT/BST)
   - `Asia/Tokyo` (JST, UTC+9)
   - `Australia/Sydney` (AEST/AEDT)

---

## Change the Number of Articles

**Default:** 8 articles per briefing

1. Double-click the **"Parse Deduplicate Sort"** node
2. In the code editor, find the line:
   ```javascript
   const MAX_ARTICLES = 8;
   ```
3. Change `8` to your preferred number (recommended range: 5–12)

Note: Telegram messages have a 4096-character limit. Going above 12 articles risks truncation.

---

## Change the Age Filter

**Default:** Articles from the last 30 hours (24h + 6h buffer)

1. Double-click the **"Parse Deduplicate Sort"** node
2. Find:
   ```javascript
   const MAX_AGE_HOURS = 30;
   ```
3. Change `30` to your preferred number of hours
   - `24` = strictly the last day (may return fewer results if your trigger fires shortly after midnight)
   - `48` = last 2 days (looser, useful if you skip a day)
   - `168` = last 7 days (weekly digest mode)

**Why 30, not 24?** The 6-hour buffer absorbs timezone drift, late manual triggers, and the lag between when an article is published and when it appears in an RSS feed. Combined with date-sorted source queries (`when:1d` on Google News, `/search_by_date` on Hacker News), this reliably yields ≥8 fresh articles per run.

---

## Change the Per-Source Quota

**Default:** Up to 2 articles from each source before backfilling by recency

1. Double-click the **"Parse Deduplicate Sort"** node
2. Find:
   ```javascript
   const PER_SOURCE_QUOTA = 2;
   ```
3. Change to control how many articles each source can contribute before any single source dominates the briefing.
   - `1` = at most 1 per source (maximum diversity, least depth)
   - `3` = up to 3 per source (more depth from rich sources)
   - `99` = effectively disabled (pure recency sort)

---

## Tune the Spam / Clickbait Filter

**Default:** Drops articles matching common stock/finance spam patterns (Motley Fool, "Should you buy", "Make you rich", etc.)

1. Double-click the **"Parse Deduplicate Sort"** node
2. Find the `BLOCK_PATTERNS` array near the top of the code
3. Add or remove regex patterns:
   ```javascript
   const BLOCK_PATTERNS = [
     /motley fool/i,
     /should you (buy|hold|sell|wait)/i,
     // add your own patterns here
     /sponsored content/i,
   ];
   ```
4. Each pattern is tested against the lowercased title + description. Matches are dropped before per-source quota selection.

---

## Add a New RSS News Source

1. **Add an HTTP Request node:**
   - Type: HTTP Request
   - Method: GET
   - URL: the RSS feed URL (must end in `/feed/` or similar and return XML)
   - In the **Options** section → **Response** → **Response Format**: select **Text**
   - Enable **"Continue on Fail"** (toggle in node settings)

2. **Add a Set node after it (to tag the source):**
   - Type: Set
   - Mode: Manual
   - Add field `_sourceName` (string) = your source display name (e.g., `"The Verge AI"`)
   - Add field `_sourceType` (string) = `"rss"`
   - Enable "Keep All Fields"

3. **Connect to "Merge All Sources":**
   - Draw a connection from the Set node's output to the "Merge All Sources" node
   - The Merge node will automatically add a new input slot

4. That's it — the parser handles the rest automatically.

**Example RSS feeds to add:**

| Source | RSS URL | Format |
|--------|---------|--------|
| Ars Technica AI | `https://arstechnica.com/tag/ai/feed/` | RSS 2.0 ✓ |
| Wired AI | `https://www.wired.com/feed/tag/ai/latest/rss` | RSS 2.0 ✓ |
| ArXiv CS.AI | `https://export.arxiv.org/rss/cs.AI` | RSS 2.0 ✓ |
| The Verge AI | `https://www.theverge.com/rss/ai-artificial-intelligence/index.xml` | Atom (uses `<entry>` not `<item>` — current parser will skip it) |

**Note:** The current parser handles RSS 2.0 (`<item>` tags) only. Atom-format feeds need a parser update before they will work.

---

## Add a New JSON API Source

1. **Add an HTTP Request node** (no `responseFormat: "text"` — leave it as auto/JSON)
2. **Add a Set node** with:
   - `_sourceName` = display name
   - `_sourceType` = `"json"`
3. **Connect to "Merge All Sources"**
4. **Edit the "Parse Deduplicate Sort" node** to add a new branch for the API's response shape:
   ```javascript
   if (sourceType === 'json' && sourceName === 'Your Source Name') {
     const items = raw.results || raw.items || [];
     for (const item of items) {
       parsed.push({
         title: item.title,
         url: item.url,
         description: item.summary || '',
         publishedMs: new Date(item.published_at).getTime(),
         source: sourceName
       });
     }
     continue;
   }
   ```
   Add this block in the `sourceType === 'json'` section.

---

## Remove a News Source

1. Click the **HTTP Request** node for the source you want to remove
2. Press **Delete** — n8n will also remove its connections
3. Click the corresponding **Tag (Set)** node → **Delete**
4. The "Merge All Sources" node will automatically lose that input — this is fine

---

## Change the Message Format

Edit the **"Format Telegram Message"** node to change how the briefing looks.

The message uses Telegram's HTML mode. Supported tags:
- `<b>bold</b>`
- `<i>italic</i>`
- `<a href="URL">link text</a>`
- `<code>monospace</code>`
- `<pre>code block</pre>`

Remember to escape `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;` in any dynamic content.
