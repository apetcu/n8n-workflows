# n8n Workflows

A collection of n8n workflows for automating daily tasks.

## Workflows

### [Daily AI News](./daily-ai-news/)

A workflow that scans 30+ tech news sources every morning (RSS feeds, Reddit, GitHub Trending, Star History), analyzes them with Gemini, and delivers a curated trending topics report to your Telegram.

See the [setup guide](./daily-ai-news/SETUP.md) for step-by-step instructions.

## How to Use

1. Pick a workflow folder
2. Follow its `SETUP.md` for setup instructions
3. Import the `.json` file into your n8n instance

All workflows are designed for self-hosted n8n and use n8n's built-in credential system to keep secrets safe.
