# NEWS# AI News Agent

Daily crypto news sender for Telegram.

## What it does
- Fetches crypto news from Event Registry
- Keeps only English articles
- Filters for selected crypto news sources
- Selects top 3 newest articles
- Sends them from your personal Telegram account to chosen targets

## Files
- `tools/news_api.py` → fetches news
- `agents/news_agent.py` → filters and ranks
- `user_sender.py` → sends messages from your Telegram account

## Install

```bash
pip install -r requirements.txt
