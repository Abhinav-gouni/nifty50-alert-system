# Nifty 50 Price & News Alert System (n8n)

A self-hosted n8n workflow that sends Nifty 50 market breadth and news summaries to Telegram. It does not place trades.

![Workflow](workflow.png)

## Features
- 9:45 AM price report: rising and falling stocks, points moved, top 5 gainers and losers
- Alert when the overall movement changes between +ve and -ve
- 8:45 AM news brief
- Telegram buttons for price and news on demand (`news <company>` searches for a company)
- News summarised locally with an Ollama model
- Holiday check and error alerts

## Tech stack
n8n, Upstox Analytics API, Telegram Bot API, Ollama, RSS feeds (Zerodha Pulse, NSE, Moneycontrol, Economic Times, Mint, Google News)

## Setup
1. Install n8n and Ollama.
2. Import `workflow.json` into n8n.
3. Replace `YOUR_TOKEN` (Telegram bot token) and `YOUR_CHAT_ID`.
4. Add your own Upstox, Ollama and Telegram credentials.
5. Set the timezone to `Asia/Kolkata`, set this workflow as its own Error Workflow, and publish.

## Limitations
- The computer running n8n and Ollama must stay on.
- "Points" are the sum of rupee changes of the 50 stocks, not Nifty index points.
- AI summaries can be wrong. This is not financial advice.
