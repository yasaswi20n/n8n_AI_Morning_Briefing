# Telegram Bot Setup

You need two pieces of information from Telegram before the AI Morning Briefing workflow can send you messages:

1. **A bot token** — identifies your bot to Telegram's servers
2. **Your chat ID** — tells the bot *where* to send the briefing

This guide walks you through both. Total time: ~5 minutes.

---

## Step 1 — Create Your Bot and Get the Token

### 1.1 Open BotFather

1. Open Telegram (mobile or desktop)
2. In the search bar, type `@BotFather`
3. Open the chat — verify it has the **blue checkmark** (Telegram's "official" badge)
4. Tap **Start**

### 1.2 Create a new bot

1. Send the message:
   ```
   /newbot
   ```
2. BotFather asks: *"Alright, a new bot. How are we going to call it?"*
   - Type a display name, e.g. `AI Morning Briefing`
3. BotFather asks: *"Good. Now let's choose a username for your bot."*
   - The username **must end in `bot`** and be unique across all of Telegram
   - Example: `yasaswi_ai_briefing_bot`

### 1.3 Copy the token

BotFather replies with a message containing your token. It looks like:

```
Done! Congratulations on your new bot...

Use this token to access the HTTP API:
1234567890:ABCdefGHIjklMNOpqrSTUvwxYZ12345678

Keep your token secure...
```

**Copy the entire string after `Use this token to access the HTTP API:`** — this is your `TELEGRAM_BOT_TOKEN`.

> ⚠️ **Treat this like a password.** Anyone with this token can send messages as your bot. Never commit it to git or paste it publicly.

---

## Step 2 — Find Your Chat ID

Pick **one** of the two options below depending on where you want to receive the briefing.

### Option A — Personal Chat (recommended for one user)

The briefing arrives as a DM from your bot.

1. In Telegram, search for `@userinfobot` (no blue checkmark, but it's the most popular Telegram ID lookup bot)
2. Open the chat and tap **Start**
3. It replies with:
   ```
   Id: 987654321
   First: Yasaswi
   Last: ...
   Username: ...
   ```
4. The number after `Id:` is your **personal chat ID** — copy it. This is your `TELEGRAM_CHAT_ID`.
5. **Important:** Now search for the bot you created in Step 1 (by its `@username`) and tap **Start**. Bots cannot send the first message in a conversation — you have to initiate contact once.

### Option B — Group Chat (for sharing with multiple people)

The briefing arrives in a group everyone can see.

1. Create a Telegram group (or use an existing one)
2. Add your bot to the group: tap the group name → **Add Members** → search by your bot's `@username`
3. If the group has admin restrictions, give the bot permission to send messages
4. Send any message in the group (e.g. just type "hi") so there's recent activity for the API to find
5. In your browser, open this URL — replace `YOUR_BOT_TOKEN` with the token from Step 1.3:
   ```
   https://api.telegram.org/botYOUR_BOT_TOKEN/getUpdates
   ```
6. You'll see a JSON response. Look for the first occurrence of `"chat":{"id":` — the number right after it is your **group chat ID**.
   - Group IDs are **negative numbers**, e.g. `-1001234567890`
   - Copy the entire negative number including the `-` sign

> If `getUpdates` returns `"result":[]`, send another message in the group and refresh the URL.

---

## Step 3 — Add the Token and Chat ID to n8n

### 3.1 Add the bot token as an n8n credential

1. In your n8n instance, click **Settings** in the left sidebar
2. Click **Credentials** → **+ Create new**
3. Search for **Telegram API** and select it
4. In the **Access Token** field, paste your bot token from Step 1.3
5. Give the credential a name (e.g. `Telegram Bot`)
6. Click **Save**

### 3.2 Set the Chat ID in the workflow

1. Open the **AI Morning Briefing** workflow
2. Double-click the **"Send Telegram Briefing"** node (rightmost node on the canvas)
3. In the **Credential** dropdown, select the credential you just created (`Telegram Bot`)
4. In the **Chat ID** field, replace the placeholder `YOUR_TELEGRAM_CHAT_ID` with your actual chat ID from Step 2
5. Click **Back** (or anywhere outside the node) to close the editor

---

## Step 4 — Verify

1. On the workflow canvas, click the **Manual Trigger** node → **Execute step**
2. Within ~10 seconds, your Telegram should receive the AI Morning Briefing
3. If nothing arrives, check [docs/troubleshooting.md](troubleshooting.md)

---

## Reference: What Each Value Looks Like

| Value | Example | Format |
|---|---|---|
| Bot token | `1234567890:ABCdefGHIjklMNOpqrSTUvwxYZ12345678` | Numbers, then `:`, then 35 alphanumeric characters |
| Personal chat ID | `987654321` | Positive integer (usually 9–10 digits) |
| Group chat ID | `-1001234567890` | Negative integer starting with `-100` |
