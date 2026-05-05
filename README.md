# Stock Price Alert System

An automated stock monitoring and alerting system built with n8n, Google Sheets, and Telegram. The workflow runs on a schedule during US market hours, detects significant price drops using a priority-based alert system, and delivers real-time notifications to Telegram with an interactive halt mechanism.

## Architecture

```
┌─────────────────┐     ┌──────────────┐     ┌──────────────┐     ┌─────────────┐
│  Cron Scheduler  │────▶│ Google Sheets│────▶│ Priority     │────▶│  Telegram    │
│  (Mon-Fri,      │     │ (GOOGLE      │     │ Filter       │     │  Alert       │
│  9:30PM-4AM SGT)│     │  FINANCE)    │     │ Engine       │     │  Delivery    │
└─────────────────┘     └──────────────┘     └──────────────┘     └─────────────┘
                                                                         │
┌─────────────────┐     ┌──────────────┐     ┌──────────────┐           │
│  Telegram Bot   │────▶│ Halt Command │────▶│ Google Sheets│◀──────────┘
│  (User replies  │     │ Processor    │     │ (Persist     │  User replies "Y"
│   "Y" to halt)  │     │              │     │  halt status)│  to stop alerts
└─────────────────┘     └──────────────┘     └──────────────┘
```

## Features

- **Scheduled monitoring** — runs every 30 minutes during US market hours (Mon-Fri, 9:30 PM – 4:00 AM SGT)
- **Two-tier priority alerts** — critical (>10% drop) and warning (>5% drop) with distinct formatting
- **GOOGLEFINANCE integration** — live price data pulled directly from Google Sheets formulas
- **Interactive halt mechanism** — reply "Y" to the Telegram bot to stop alerts for the rest of the day
- **Auto-resume** — alerts automatically resume the next business day after a halt
- **Persistent halt state** — halt status is stored in Google Sheets, surviving workflow restarts
- **Consolidated messages** — a single Telegram message per cycle summarizes all triggered alerts

## Workflow Overview

The system consists of two parallel flows within a single n8n workflow:

### Flow 1: Monitoring Pipeline (14 nodes)

1. **Schedule Trigger** — cron-based trigger for weekday market hours
2. **Read Halt Status** — checks Google Sheets for today's halt state
3. **Check Halt Status** — JavaScript logic to determine if workflow should proceed or skip
4. **Trigger Refresh** — timestamps the refresh cycle
5. **Wait 10s** — allows GOOGLEFINANCE formulas to recalculate
6. **Get All Rows** — reads the full watchlist from Google Sheets
7. **Filter by Priority** — categorizes stocks into critical (<-10%) and warning (<-5%) buckets
8. **Check If Any Alerts** — conditional gate; only proceeds if alerts exist
9. **Format Consolidated Message** — builds a structured Telegram message with sections for each priority level
10. **Send Telegram Alert** — delivers the formatted alert via Telegram Bot API

### Flow 2: Halt Command Handler (4 nodes)

1. **Telegram Trigger** — webhook listener for incoming Telegram messages
2. **Process Halt Command** — validates "Y"/"y" input, generates halt record
3. **Store Halt in Sheet** — appends halt entry to Google Sheets
4. **Send Halt Confirmation** — confirms halt activation to the user via Telegram

## Google Sheets Structure

The workflow expects a Google Sheets file with two sheets:

### `watchlist` sheet

| Column | Description |
|---|---|
| `name` | Stock name / ticker |
| `current_price` | Current price (via GOOGLEFINANCE) |
| `ag_price` | Average / target price |
| `change_perc` | Percentage change (decimal, e.g., -0.05 = -5%) |

### `halt_status` sheet

| Column | Description |
|---|---|
| `halt_date` | Date of halt (YYYY-MM-DD) |
| `is_halted` | Boolean flag (TRUE/FALSE) |
| `halted_at` | ISO timestamp of when halt was triggered |

## Prerequisites

- [n8n](https://n8n.io/) (self-hosted via Docker or cloud)
- Google Cloud project with Sheets API and Drive API enabled
- Google Sheets OAuth2 credentials configured in n8n
- Telegram Bot (created via [@BotFather](https://t.me/BotFather))
- Public HTTPS URL for Telegram webhook (e.g., ngrok, Tailscale, or cloud hosting)

## Setup

### 1. Google Sheets

1. Create a Google Sheets file with two sheets: `watchlist` and `halt_status`
2. Set up GOOGLEFINANCE formulas in the `watchlist` sheet for live price data
3. Add column headers matching the schema above

### 2. Google Cloud Credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a project and enable **Google Sheets API** and **Google Drive API**
3. Configure OAuth consent screen (External, add your email as test user)
4. Create OAuth2 credentials (Web application, add n8n's redirect URI)
5. Copy Client ID and Client Secret into n8n's Google Sheets credential

### 3. Telegram Bot

1. Message [@BotFather](https://t.me/BotFather) on Telegram and create a new bot
2. Copy the bot token into n8n's Telegram credential
3. Get your chat ID by messaging [@userinfobot](https://t.me/userinfobot)

### 4. n8n Configuration

1. Import `stock-alert-workflow.json` into n8n
2. Replace all placeholder values:
   - `YOUR_GOOGLE_SHEETS_URL` — your Google Sheets file URL
   - `YOUR_HALT_STATUS_SHEET_GID` — the GID of the `halt_status` sheet
   - `YOUR_WATCHLIST_SHEET_GID` — the GID of the `watchlist` sheet
   - `YOUR_TELEGRAM_CHAT_ID` — your Telegram chat ID
3. Assign Google Sheets credentials to: Read Halt Status, Get All Rows, Store Halt in Sheet
4. Assign Telegram credentials to: Send Telegram Alert, Telegram Trigger, Send Halt Confirmation
5. Set `WEBHOOK_URL` environment variable to your public HTTPS URL
6. Activate the workflow

### 5. Docker Deployment (Self-Hosted)

```bash
docker run -d --name n8n \
  --restart unless-stopped \
  -p 5678:5678 \
  -e GENERIC_TIMEZONE=Asia/Singapore \
  -e TZ=Asia/Singapore \
  -e N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true \
  -e N8N_RUNNERS_ENABLED=true \
  -e N8N_SECURE_COOKIE=false \
  -e WEBHOOK_URL=https://your-public-url/ \
  -v n8n_data:/home/node/.n8n \
  n8nio/n8n
```

## Sample Alert Output

```
📊 Stock Alert Summary
4 May 2026, 10:00:00 PM

🚨 CRITICAL ALERTS (>10% Drop)
━━━━━━━━━━━━━━━━━━━━
1. EXAMPLE CORP
   📉 Change: -12.45%
   💰 Current: $42.50
   📊 Avg: $48.55

⚠️  WARNING ALERTS (5-10% Drop)
━━━━━━━━━━━━━━━━━━━━
1. SAMPLE INC
   📉 Change: -6.78%
   💰 Current: $115.30
   📊 Avg: $123.70

━━━━━━━━━━━━━━━━━━━━
📈 Total: 2 alerts
🚨 Critical: 1 | ⚠️  Warning: 1

Reply "Y" to stop alerts for today
```

## Tech Stack

- **n8n** — workflow automation engine (self-hosted via Docker)
- **Google Sheets** — data store and live price feed (GOOGLEFINANCE)
- **Telegram Bot API** — alert delivery and user interaction
- **ngrok** — HTTPS tunnel for Telegram webhooks
- **Docker** — containerized deployment on Mac mini M4

## License

MIT
