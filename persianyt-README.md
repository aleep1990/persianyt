# persianyt — Persian YouTube Outlier Finder

Finds breakout Persian YouTube videos from the last 14 days, across niches like AI, programming, finance, health and lifestyle.

## How it works

- Scans channels with under 100,000 subscribers
- Keeps videos with at least 10,000 views, views/subs ratio >= 5, and an outlier factor >= 3x the channel median (baseline: last 15 videos)
- Deep-dives the top outliers with comment + AI analysis
- Sends results to Telegram

## Setup

```bash
pip install -r requirements.txt
```

Set these as environment variables (never commit keys):

```bash
export YOUTUBE_API_KEY="..."
export GEMINI_API_KEY="..."
export OPENROUTER_API_KEY="..."
export TELEGRAM_BOT_TOKEN="..."
export TELEGRAM_CHAT_ID="..."
```

Run:

```bash
python main.py
```

`channels.json` is the channel list, `channels_cache.json` is the local cache.

## Status

Active — last updated December 2026.
