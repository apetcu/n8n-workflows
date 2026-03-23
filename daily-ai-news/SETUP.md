# Trending Topics Daily Report - Setup Guide

This workflow scans 30+ tech news sources (RSS feeds, Reddit, GitHub Trending, Star History) every morning, sends them to Gemini for analysis, and delivers a curated trending topics report to your Telegram.

## Prerequisites

- A self-hosted [n8n](https://n8n.io/) instance (v2.7+ recommended)
- A free [Gemini API key](https://aistudio.google.com/apikeys)
- A [Telegram bot](https://t.me/BotFather) and your chat ID

## Step 1: Import the Workflow

1. Open your n8n instance
2. Go to **Workflows** and click **Add Workflow** (or use the import button)
3. Click the **...** menu in the top right, select **Import from File**
4. Select `trending-topics-n8n-workflow.json`

## Step 2: Create a Telegram Bot

1. Open Telegram and message [@BotFather](https://t.me/BotFather)
2. Send `/newbot` and follow the prompts to name your bot
3. BotFather will give you a **bot token** (looks like `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`). Save it for the next step
4. Send a message to your new bot (just say "hi") so it has a chat to send to

## Step 3: Get Your Telegram Chat ID

1. Message [@userinfobot](https://t.me/userinfobot) on Telegram
2. It will reply with your **Chat ID** (a number like `1774384329`)
3. Save this for Step 5

## Step 4: Create Credentials in n8n

### Gemini API Key (Header Auth)

1. Go to [Google AI Studio](https://aistudio.google.com/apikeys) and create a free API key
2. In n8n, go to **Credentials** (left sidebar) and click **Add Credential**
3. Search for **Header Auth** and select it
4. Fill in:
   - **Name** (header name): `x-goog-api-key`
   - **Value**: paste your Gemini API key
5. Save the credential as **"Gemini"** (or any name you prefer)
6. Open the **Gemini Analyze** node in the workflow, and under **Credential for Header Auth**, select the credential you just created

### Telegram Bot API

1. In n8n, go to **Credentials** and click **Add Credential**
2. Search for **Telegram** and select **Telegram Bot API**
3. Fill in:
   - **Access Token**: paste the bot token from BotFather (Step 2)
4. Save the credential as **"Telegram account"** (or any name you prefer)
5. Open the **Send to Telegram** node in the workflow, and under **Credential for Telegram**, select the credential you just created

## Step 5: Set the Environment Variable

The workflow reads your Telegram Chat ID from an environment variable. Set it on your n8n host:

### Docker Compose

```yaml
services:
  n8n:
    environment:
      - TELEGRAM_CHAT_ID=your_chat_id_here
```

### Docker Run

```bash
docker run -e TELEGRAM_CHAT_ID=your_chat_id_here ... n8nio/n8n
```

### Bare Metal / systemd

Add to your shell profile or n8n service file:

```bash
export TELEGRAM_CHAT_ID=your_chat_id_here
```

After setting the variable, **restart n8n** for it to take effect.

## Step 6: Test the Workflow

1. Open the workflow in n8n
2. Click **Test Workflow** (the play button)
3. Wait 1-2 minutes for all sources to be fetched and analyzed
4. Check your Telegram for the report

If the test succeeds, the workflow will run automatically every day at **8:30 AM** (based on your n8n instance timezone).

## Step 7: Adjust the Schedule (Optional)

The default schedule is 8:30 AM daily. To change it:

1. Open the **Daily 8:30 AM** node (the Schedule Trigger)
2. Adjust the hour and minute to your preferred time
3. Save the workflow

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **Gemini returns "API key expired"** | Generate a new key at [aistudio.google.com/apikeys](https://aistudio.google.com/apikeys) and update the Header Auth credential |
| **Gemini returns "Bad request"** | Check that the Header Auth credential has name `x-goog-api-key` (not `Authorization` or `key`) |
| **Telegram says "chat not found"** | Make sure you messaged the bot at least once, and the `TELEGRAM_CHAT_ID` env var is set correctly. Restart n8n after changing env vars |
| **No Telegram message received** | Verify the bot token is correct in the Telegram credential. Test by visiting `https://api.telegram.org/bot<YOUR_TOKEN>/getMe` in a browser |
| **Workflow runs but report is empty** | Some RSS feeds may be temporarily down. Check individual node outputs in the execution log |

## What the Workflow Does

```
Schedule (8:30 AM)
  |
  +-- RSS Feeds (30 sources) --> Parse articles
  |
  +-- Aggregators (Reddit, GitHub, Product Hunt) --> Parse items
  |
  +-- Star History --> GitHub API --> Format trending repos
  |
  v
Merge all sources --> Deduplicate --> Build prompt
  |
  v
Gemini 2.0 Flash --> Analyze & rank topics
  |
  v
Format for Telegram HTML --> Send report
```

The report includes:
- Top 15 trending articles and news
- Top 5 tools and repos to watch
- Trending GitHub repos of the week (from Star History)
- 3-5 LinkedIn post ideas with draft hooks
