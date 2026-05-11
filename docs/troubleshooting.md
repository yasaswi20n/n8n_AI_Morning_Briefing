# Troubleshooting Guide

Solutions for common issues with the AI Morning Briefing workflow.

---

## No Telegram Message Received

**Check 1: Did you start a conversation with the bot?**
- Open Telegram, search for your bot by username, and tap **Start**
- Bots cannot send the first message — you must initiate contact

**Check 2: Is the Chat ID correct?**
- Double-click "Send Telegram Briefing" node
- Verify the Chat ID matches what @userinfobot told you
- Personal chat IDs are positive numbers (e.g., `987654321`)
- Group chat IDs are negative (e.g., `-1001234567890`)

**Check 3: Is the Telegram credential selected?**
- Double-click "Send Telegram Briefing" node
- Ensure the **Credential** dropdown shows your Telegram Bot credential (not empty)

**Check 4: Check the Executions tab**
- In n8n, click **Executions** in the left sidebar
- Find the most recent execution of this workflow
- Click it to see which node failed and the error message

---

## "Bad Request: can't parse entities" Error

This error means Telegram rejected the message due to invalid HTML formatting.

**Most likely cause:** An article title or description contains an unescaped `<`, `>`, or `&` character that broke the HTML structure.

**Fix:** This is handled automatically by the `escHtml()` function in the "Format Telegram Message" node. If you see this error:
1. Check if you modified the Format node code
2. Ensure `escHtml()` is applied to all dynamic content (title, description, source name)
3. Verify `parse_mode` is set to `HTML` (not `MarkdownV2`) in the Telegram node

---

## "Unauthorized" Error on Telegram Node

Your bot token is incorrect or has been revoked.

1. Go to @BotFather → `/mybots` → select your bot → **API Token**
2. Copy the current token
3. In n8n → Settings → Credentials → edit your Telegram credential
4. Paste the new token and save

---

## "0 Articles Found" / Empty Briefing

The workflow ran but found no articles passing the filters.

**Cause 1: All sources temporarily unreachable**
- Check n8n Executions → look at each fetch node's output
- If all 5 nodes returned errors, the sources may be down or blocking your server's IP
- Wait 10–15 minutes and try the manual trigger again

**Cause 2: Age filter too strict**
- Default is 30 hours (24h + 6h buffer). If you lowered it and there was a slow news day, fewer articles may qualify
- Edit the "Parse Deduplicate Sort" node → change `MAX_AGE_HOURS` to `48` or higher

**Cause 3: Spam filter too aggressive**
- Open the "Parse Deduplicate Sort" node → review the `BLOCK_PATTERNS` array
- If you added a pattern that accidentally matches valid headlines, comment it out and re-test

**Cause 3: n8n server has no internet access**
- Verify your n8n instance can reach external URLs
- Test in a browser: `https://hn.algolia.com/api/v1/search?query=AI&tags=story&hitsPerPage=1`
- If this fails, check your server's firewall or proxy settings

---

## One Source Always Failing

If one specific fetch node consistently fails but others work:

**Google News:** Sometimes blocks certain server IPs. Try adding a `User-Agent` header to the HTTP Request node:
- In the node, open **Headers** → add `User-Agent: Mozilla/5.0`

**TechCrunch / The Decoder:** These feeds occasionally go down for maintenance. If the issue persists for more than a day, check if the RSS URL has changed on their website.

**MIT Tech Review:** The AI topic feed URL is `https://www.technologyreview.com/topic/artificial-intelligence/feed/`. If it changes, check `https://www.technologyreview.com/topic/artificial-intelligence/` for the current RSS link.

**Hacker News Algolia API:** This is a free API with no rate limiting for normal usage. The workflow uses the `/search_by_date` endpoint (not `/search`) so results are recency-sorted. If it fails, it's usually a temporary outage — it self-resolves.

---

## Workflow Not Running on Schedule

**Check 1: Is the workflow active?**
- On the workflow canvas, the **Active** toggle (top right) must be ON (green)
- If it's grey/off, click it to activate

**Check 2: Is the timezone correct?**
- Click the **Settings** tab → check the **Timezone** field
- The cron expression `0 7 * * *` fires at 7 AM in whichever timezone is set here
- If you're in IST and the timezone says `America/New_York`, it will fire at 7 AM New York time (5:30 PM IST)

**Check 3: Check n8n's system timezone**
- If you're self-hosting, n8n uses the workflow's timezone setting, not the server's OS timezone
- Double-check the Timezone field in workflow Settings

**Check 4: Is n8n running?**
- If n8n restarts (server reboot, crash), scheduled workflows resume automatically when n8n starts back up
- Check your n8n process/service status

---

## Duplicate Articles in the Same Briefing

This means two sources published articles with the same URL structure. The deduplication in "Parse Deduplicate Sort" deduplicates by exact URL.

If you see duplicates, the URLs are slightly different (e.g., one has `?utm_source=rss` appended). To fix:
1. Open "Parse Deduplicate Sort" node
2. Find the line: `if (!article.url || seen.has(article.url)) continue;`
3. Add URL normalization before the check:
   ```javascript
   const normalizedUrl = article.url.split('?')[0]; // strip query params
   if (!normalizedUrl || seen.has(normalizedUrl)) continue;
   seen.add(normalizedUrl);
   ```

---

## "Cannot read properties of undefined" in Code Node

This means the code tried to access a property on an undefined value — usually because an HTTP Request returned an error and the response shape is unexpected.

All fetch nodes have `continueOnFail: true`, so failed requests produce an error object instead of the expected response. The code handles this for normal failures, but if you see this error:

1. Check the Executions tab → click the failing Code node → see which `item` caused the error
2. The item's `json` will show the error shape from the failed HTTP Request
3. The most robust fix is to add a guard at the top of the RSS parsing section:
   ```javascript
   if (raw.error || !raw.data) continue; // skip failed fetches
   ```

---

## Getting More Help

- n8n community forum: [community.n8n.io](https://community.n8n.io)
- n8n documentation: [docs.n8n.io](https://docs.n8n.io)
- File an issue on this repo's GitHub Issues page
