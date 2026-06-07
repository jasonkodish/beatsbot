# 🕐 Discord Swatch Internet Beat Time Bot (Python)

A Discord bot that displays **Swatch Internet Time** (beat time).

## Commands

| Command | Description |
|---|---|
| `/beats` | Show the current beat time (e.g. `@537.42`) |
| `/beats [decimals]` | Custom decimal places 0–5 |
| `/beats-convert <time> [timezone]` | Convert local time → beats |
| `/beats-info` | Explain what Swatch Internet Time is |

The bot's **status** updates every minute with the live beat time.

---

## Setup

### 1. Create a Discord Application

1. Go to [discord.com/developers/applications](https://discord.com/developers/applications)
2. **New Application** → name it → go to **Bot** → **Add Bot**
3. Copy the **Token** (Bot page) and **Client ID** (General Information)
4. No privileged intents are needed

### 2. Invite the Bot

```
https://discord.com/oauth2/authorize?client_id=YOUR_CLIENT_ID&permissions=2147483648&scope=bot+applications.commands
```

### 3. Install & Run

```bash
# Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure credentials
cp .env.example .env
# Edit .env — set DISCORD_TOKEN and CLIENT_ID

# Run
python bot.py
```

Or pass env vars directly:

```bash
DISCORD_TOKEN=xxx CLIENT_ID=yyy python bot.py
```

### 4. Production (always-on)

```bash
# With systemd, create /etc/systemd/system/swatch-bot.service:
[Unit]
Description=Swatch Discord Bot
After=network.target

[Service]
WorkingDirectory=/path/to/bot
EnvironmentFile=/path/to/bot/.env
ExecStart=/path/to/bot/.venv/bin/python bot.py
Restart=always

[Install]
WantedBy=multi-user.target
```

Or deploy to Railway, Fly.io, Render, or any Python-compatible host.

---

## How Swatch Internet Time Works

- The day is split into **1000 beats** (`.000`–`.999`)
- One beat = **86.4 seconds**
- Based on **BMT** (Biel Mean Time = UTC+1)
- `@000` = midnight in Biel · `@500` = noon
- Everyone on Earth reads the same beat at the same moment
# beatsbot
# beatsbot
