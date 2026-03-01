# Installation Guide

Complete guide to installing and configuring MediaMate — from zero to a working media assistant.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Quick Start (Docker Stack)](#quick-start-docker-stack)
- [Manual Installation](#manual-installation)
- [Getting API Keys](#getting-api-keys)
- [Configuration Reference](#configuration-reference)
- [Running MediaMate](#running-mediamate)
- [Verifying the Setup](#verifying-the-setup)
- [Raspberry Pi 5 Setup](#raspberry-pi-5-setup)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required

| Component | Purpose | Notes |
|-----------|---------|-------|
| **Docker + Docker Compose** | Running the media stack | v24+ recommended |
| **TMDb API key** | Movie/TV metadata | Free at [themoviedb.org](https://www.themoviedb.org/settings/api) |
| **LLM API key** | AI chat capabilities | Claude, OpenAI, or local Ollama |

### Optional (for building from source)

| Component | Purpose |
|-----------|---------|
| Go 1.23+ | Compiling the binary |
| make | Running build commands |

### Hardware

MediaMate is designed to run on minimal hardware:

- **Minimum:** 1 CPU core, 512 MB RAM (MediaMate only)
- **Recommended:** 2+ cores, 2 GB RAM (full stack with Radarr, Jellyfin, etc.)
- **Target platform:** Raspberry Pi 5 (ARM64), but works on any amd64/arm64 system

---

## Quick Start (Docker Stack)

The fastest way to get everything running. MediaMate includes an interactive wizard that generates a complete Docker Compose stack with all services pre-configured.

### Step 1: Install MediaMate binary

**Option A — Download a release binary:**

Go to [Releases](https://github.com/vadimtrunov/MediaMate/releases), download the binary for your platform, and place it in your PATH.

```bash
# Example for Linux arm64 (Raspberry Pi)
curl -L https://github.com/vadimtrunov/MediaMate/releases/latest/download/mediamate_linux_arm64.tar.gz | tar xz
sudo mv mediamate /usr/local/bin/
```

**Option B — Build from source:**

```bash
git clone https://github.com/vadimtrunov/MediaMate.git
cd MediaMate
make build
# Binary is at ./bin/mediamate
```

### Step 2: Run the stack wizard

```bash
mkdir ~/mediamate && cd ~/mediamate
mediamate stack init
```

The interactive wizard will ask you to choose:

1. **Media backends** — Radarr (movies), Sonarr (TV shows), Readarr (books)
2. **Indexer** — Prowlarr (recommended, manages all indexers in one place)
3. **Torrent client** — qBittorrent, Transmission, or Deluge
4. **Media server** — Jellyfin or Plex
5. **VPN** — Gluetun (optional, routes torrent traffic through VPN)
6. **FlareSolverr** — Optional, bypasses Cloudflare-protected indexers
7. **Directories** — Where to store config, downloads, movies, TV, books

The wizard generates three files:

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Docker service definitions with healthchecks |
| `.env` | Environment variables (paths, timezone, passwords) |
| `mediamate.yaml` | MediaMate application config |

> **Non-interactive mode:** `mediamate stack init --non-interactive` generates files with sensible defaults.

### Step 3: Add your API keys

Edit the generated `mediamate.yaml`:

```bash
nano mediamate.yaml
```

Fill in the required keys (see [Getting API Keys](#getting-api-keys) below):

```yaml
llm:
  provider: "claude"
  api_key: "sk-ant-..."

tmdb:
  api_key: "your-tmdb-key"

telegram:
  bot_token: "123456:ABC..."
```

Edit `.env` to adjust paths and timezone:

```bash
nano .env
```

```env
TZ=Europe/Moscow
CONFIG_DIR=/srv/mediamate/config
DOWNLOADS_DIR=/srv/mediamate/downloads
MOVIES_DIR=/srv/mediamate/movies
TV_DIR=/srv/mediamate/tv
BOOKS_DIR=/srv/mediamate/books
```

### Step 4: Start the stack

```bash
mediamate stack up
```

This runs `docker compose up -d` and waits for all healthchecks to pass.

### Step 5: Auto-configure services

```bash
mediamate stack setup
```

This automatically:
- Reads API keys from Radarr/Sonarr/Prowlarr config files
- Connects Prowlarr to Radarr/Sonarr
- Configures download clients in Radarr/Sonarr
- Updates `mediamate.yaml` with the discovered API keys

### Step 6: Verify everything works

```bash
# Check container status and health
mediamate stack status

# Test the chat
mediamate chat
> Find me a good sci-fi movie from 2024
```

---

## Manual Installation

If you already have Radarr, Sonarr, Jellyfin, etc. running and just need the MediaMate application.

### Step 1: Get the binary

**Download release:**

```bash
# Linux amd64
curl -L https://github.com/vadimtrunov/MediaMate/releases/latest/download/mediamate_linux_amd64.tar.gz | tar xz

# Linux arm64 (Raspberry Pi)
curl -L https://github.com/vadimtrunov/MediaMate/releases/latest/download/mediamate_linux_arm64.tar.gz | tar xz

# macOS arm64 (Apple Silicon)
curl -L https://github.com/vadimtrunov/MediaMate/releases/latest/download/mediamate_darwin_arm64.tar.gz | tar xz

# macOS amd64 (Intel)
curl -L https://github.com/vadimtrunov/MediaMate/releases/latest/download/mediamate_darwin_amd64.tar.gz | tar xz
```

**Or build from source:**

```bash
git clone https://github.com/vadimtrunov/MediaMate.git
cd MediaMate
make build
```

### Step 2: Create configuration

```bash
mkdir -p ~/.config/mediamate
cp configs/mediamate.example.yaml ~/.config/mediamate/mediamate.yaml
```

Or create `mediamate.yaml` manually — here's a minimal working config:

```yaml
llm:
  provider: "claude"
  api_key: "sk-ant-api03-..."

tmdb:
  api_key: "your-tmdb-api-key"

radarr:
  url: "http://localhost:7878"
  api_key: "your-radarr-api-key"

qbittorrent:
  url: "http://localhost:8080"
  username: "admin"
  password: "adminadmin"

telegram:
  bot_token: "123456789:AAF..."

app:
  log_level: "info"
```

### Step 3: Run

```bash
# With explicit config path
mediamate -c ~/.config/mediamate/mediamate.yaml bot

# Or from the directory containing configs/mediamate.yaml
cd /path/to/MediaMate
mediamate bot
```

---

## Getting API Keys

### TMDb (required)

TMDb provides movie and TV show metadata. The API is **free**.

1. Create an account at [themoviedb.org](https://www.themoviedb.org/signup)
2. Go to **Settings** → **API** → [https://www.themoviedb.org/settings/api](https://www.themoviedb.org/settings/api)
3. Request an API key (select "Developer" for personal use)
4. Copy the **API Key (v3 auth)** value

### Claude (Anthropic)

1. Go to [console.anthropic.com](https://console.anthropic.com/)
2. Create an account and add a payment method
3. Go to **API Keys** → **Create Key**
4. Copy the key (starts with `sk-ant-`)

Recommended model: `claude-sonnet-4-20250514` (best balance of speed and quality).

### OpenAI

1. Go to [platform.openai.com](https://platform.openai.com/)
2. Create an account and add a payment method
3. Go to **API Keys** → **Create new secret key**
4. Copy the key (starts with `sk-`)

Recommended model: `gpt-4-turbo`.

### Ollama (free, local)

No API key needed. Install Ollama and pull a model:

```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Pull a model
ollama pull llama3

# Ollama runs on http://localhost:11434 by default
```

Config:
```yaml
llm:
  provider: "ollama"
  model: "llama3"
  base_url: "http://localhost:11434"
```

### Claude Code (uses Claude Max subscription)

If you have a Claude Max subscription and the `claude` CLI installed, you can use it as the LLM provider with no additional API costs:

```bash
# Install Claude Code CLI
npm install -g @anthropic-ai/claude-code
```

Config:
```yaml
llm:
  provider: "claudecode"
  # No api_key needed — uses your Claude Max subscription
```

### Telegram Bot Token

1. Open Telegram and find [@BotFather](https://t.me/BotFather)
2. Send `/newbot`
3. Choose a name (e.g., "My MediaMate") and a username (e.g., `my_mediamate_bot`)
4. BotFather gives you a token like `123456789:AAF-some-token-here`

**Restricting access** (recommended):

To find your Telegram user ID, message [@userinfobot](https://t.me/userinfobot) — it will reply with your numeric ID. Then add it to the config:

```yaml
telegram:
  bot_token: "123456789:AAF..."
  allowed_user_ids:
    - 123456789   # your user ID
    - 987654321   # another user's ID (optional)
```

If `allowed_user_ids` is empty or omitted, anyone can use the bot.

### Radarr API Key

1. Open Radarr web UI (default: `http://localhost:7878`)
2. Go to **Settings** → **General**
3. Under **Security**, copy the **API Key**

> If you used `mediamate stack setup`, the API key was auto-discovered.

### Sonarr API Key

Same as Radarr, but at `http://localhost:8989`.

### Jellyfin API Key

1. Open Jellyfin web UI (default: `http://localhost:8096`)
2. Go to **Dashboard** → **API Keys** (under Advanced)
3. Click **+** to create a new key
4. Name it "MediaMate" and copy the key

### qBittorrent Credentials

Default credentials after first launch:
- URL: `http://localhost:8080`
- Username: `admin`
- Password: check Docker logs for the generated password, or set `WEBUI_PORT` and credentials in `.env`

> After `mediamate stack setup`, qBittorrent is automatically connected to Radarr/Sonarr.

---

## Configuration Reference

### Full config example

```yaml
# LLM Provider
llm:
  provider: "claude"              # "claude", "openai", "ollama", "claudecode"
  api_key: "sk-ant-..."           # Not needed for ollama/claudecode
  model: "claude-sonnet-4-20250514"  # Optional, uses provider default
  # base_url: "http://localhost:11434"  # Ollama only

# Metadata (required)
tmdb:
  api_key: "your-tmdb-key"

# Media Backends (at least one required)
radarr:
  url: "http://localhost:7878"
  api_key: "your-key"
  quality_profile: "HD-1080p"     # Optional
  root_folder: "/movies"          # Optional

sonarr:
  url: "http://localhost:8989"
  api_key: "your-key"
  quality_profile: "HD-1080p"
  root_folder: "/tv"

readarr:
  url: "http://localhost:8787"
  api_key: "your-key"
  quality_profile: "Standard"
  root_folder: "/books"

# Torrent Client (optional)
qbittorrent:
  url: "http://localhost:8080"
  username: "admin"
  password: "your-password"

# Media Server (optional)
jellyfin:
  url: "http://localhost:8096"
  api_key: "your-key"

# Telegram Bot (optional)
telegram:
  bot_token: "123456:ABC..."
  allowed_user_ids:               # Optional, empty = no restriction
    - 123456789

# Webhook Notifications (optional)
webhook:
  port: 9876
  secret: "your-webhook-secret"
  progress:
    enabled: true                 # Download progress tracking
    interval: 15                  # Polling interval in seconds

# Application Settings
app:
  log_level: "info"               # debug, info, warn, error
  data_dir: "/var/lib/mediamate"  # Default: ~/.mediamate
```

### Environment variable overrides

Every config field can be overridden with an environment variable. Useful for Docker and CI:

| Variable | Config field |
|----------|-------------|
| `MEDIAMATE_LLM_PROVIDER` | `llm.provider` |
| `MEDIAMATE_LLM_API_KEY` | `llm.api_key` |
| `MEDIAMATE_LLM_MODEL` | `llm.model` |
| `MEDIAMATE_LLM_BASE_URL` | `llm.base_url` |
| `MEDIAMATE_TMDB_API_KEY` | `tmdb.api_key` |
| `MEDIAMATE_RADARR_URL` | `radarr.url` |
| `MEDIAMATE_RADARR_API_KEY` | `radarr.api_key` |
| `MEDIAMATE_SONARR_URL` | `sonarr.url` |
| `MEDIAMATE_SONARR_API_KEY` | `sonarr.api_key` |
| `MEDIAMATE_READARR_URL` | `readarr.url` |
| `MEDIAMATE_READARR_API_KEY` | `readarr.api_key` |
| `MEDIAMATE_QBITTORRENT_URL` | `qbittorrent.url` |
| `MEDIAMATE_QBITTORRENT_USERNAME` | `qbittorrent.username` |
| `MEDIAMATE_QBITTORRENT_PASSWORD` | `qbittorrent.password` |
| `MEDIAMATE_JELLYFIN_URL` | `jellyfin.url` |
| `MEDIAMATE_JELLYFIN_API_KEY` | `jellyfin.api_key` |
| `MEDIAMATE_TELEGRAM_BOT_TOKEN` | `telegram.bot_token` |
| `MEDIAMATE_WEBHOOK_PORT` | `webhook.port` |
| `MEDIAMATE_WEBHOOK_SECRET` | `webhook.secret` |
| `MEDIAMATE_LOG_LEVEL` | `app.log_level` |
| `MEDIAMATE_DATA_DIR` | `app.data_dir` |

### Validation rules

- `llm.provider` — required, must be `claude`, `openai`, `ollama`, or `claudecode`
- `llm.api_key` — required for `claude` and `openai`, not needed for `ollama` and `claudecode`
- `tmdb.api_key` — always required
- At least one media backend (`radarr`, `sonarr`, or `readarr`) must be configured
- All URLs must have `http://` or `https://` scheme
- `webhook.port` must be 1–65535
- `webhook.secret` required when webhook is enabled
- `app.log_level` must be one of: `debug`, `info`, `warn`, `error`

---

## Running MediaMate

### CLI commands

```bash
# Interactive chat in terminal
mediamate chat

# One-shot query
mediamate query "Download Dune Part 2 in 4K"

# Start Telegram bot (runs until Ctrl+C)
mediamate bot

# Check configured services status
mediamate status

# Validate configuration
mediamate config validate

# Show config (API keys are masked)
mediamate config show

# Version
mediamate version
```

### Specifying config path

Default config path is `configs/mediamate.yaml` relative to the current directory. Override with `-c`:

```bash
mediamate -c /etc/mediamate/mediamate.yaml bot
mediamate -c ~/mediamate/mediamate.yaml chat
```

### Docker stack commands

```bash
# Initialize stack (interactive wizard)
mediamate stack init

# Initialize with defaults (non-interactive)
mediamate stack init --non-interactive

# Initialize to a specific directory
mediamate stack init -o /srv/mediamate

# Start all containers
mediamate stack up

# Stop all containers
mediamate stack down

# Check container status and health
mediamate stack status

# Auto-configure services (read API keys, connect services)
mediamate stack setup
```

### Running as a systemd service

For persistent operation on a Linux server:

```ini
# /etc/systemd/system/mediamate.service
[Unit]
Description=MediaMate Telegram Bot
After=network.target docker.service

[Service]
Type=simple
User=mediamate
ExecStart=/usr/local/bin/mediamate -c /etc/mediamate/mediamate.yaml bot
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mediamate
sudo journalctl -u mediamate -f  # view logs
```

---

## Verifying the Setup

### 1. Check stack health

```bash
mediamate stack status
```

Expected output:
```
Container Status
  SERVICE              STATE        HEALTH       STATUS
  radarr               running      healthy      Up 5 minutes
  prowlarr             running      healthy      Up 5 minutes
  qbittorrent          running      healthy      Up 5 minutes
  jellyfin             running      healthy      Up 5 minutes
  mediamate            running      -            Up 5 minutes

HTTP Health Probes
  radarr               OK      200     45ms
  prowlarr             OK      200     32ms
  qbittorrent          OK      200     18ms
  jellyfin             OK      200     67ms
```

### 2. Validate config

```bash
mediamate config validate
```

If something is wrong, you'll see a clear error:
```
invalid configuration: llm.api_key is required for provider 'claude'
```

### 3. Test the chat

```bash
mediamate chat
```

Type a message and confirm the LLM responds. Try:
```
> What movies are in my Radarr library?
```

### 4. Test Telegram bot

```bash
mediamate bot
```

Open Telegram, find your bot, and send `/start` or any message.

---

## Raspberry Pi 5 Setup

MediaMate is optimized for Raspberry Pi 5 (ARM64). Here's a full setup from scratch.

### 1. Prepare the Pi

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# Log out and back in for group change to take effect

# Verify Docker
docker run --rm hello-world
```

### 2. Prepare storage

Use an external USB drive or SSD for media files (SD cards are too slow and wear out):

```bash
# Mount your drive (example: /dev/sda1 → /mnt/media)
sudo mkdir -p /mnt/media
sudo mount /dev/sda1 /mnt/media

# Add to /etc/fstab for persistence
echo '/dev/sda1 /mnt/media ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab

# Create directory structure
sudo mkdir -p /mnt/media/{config,downloads,movies,tv,books}
sudo chown -R 1000:1000 /mnt/media
```

### 3. Install and initialize MediaMate

```bash
# Download ARM64 binary
curl -L https://github.com/vadimtrunov/MediaMate/releases/latest/download/mediamate_linux_arm64.tar.gz | tar xz
sudo mv mediamate /usr/local/bin/

# Initialize the stack
mkdir ~/mediamate && cd ~/mediamate
mediamate stack init
```

During the wizard, set directories to:
- Config: `/mnt/media/config`
- Downloads: `/mnt/media/downloads`
- Movies: `/mnt/media/movies`
- TV: `/mnt/media/tv`
- Books: `/mnt/media/books`

### 4. Configure and start

```bash
# Edit config with your API keys
nano mediamate.yaml

# Start the stack
mediamate stack up

# Wait for services to initialize (first start takes longer)
sleep 60

# Auto-configure
mediamate stack setup

# Verify
mediamate stack status
```

### 5. Set up as a service

```bash
sudo tee /etc/systemd/system/mediamate.service > /dev/null <<'EOF'
[Unit]
Description=MediaMate Telegram Bot
After=network.target docker.service

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/mediamate
ExecStart=/usr/local/bin/mediamate -c /home/pi/mediamate/mediamate.yaml bot
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now mediamate
```

### Performance notes

- MediaMate itself uses <100 MB RAM
- Full stack (Radarr + Prowlarr + qBittorrent + Jellyfin) uses ~1.5 GB RAM on Pi 5
- Jellyfin hardware transcoding works on Pi 5 with the V3D driver
- Response time target: <5 seconds from message to LLM reply

---

## Troubleshooting

### "config file not found"

Make sure the config file exists at the expected path:

```bash
# Default path
ls configs/mediamate.yaml

# Or specify explicitly
mediamate -c /path/to/mediamate.yaml chat
```

### "at least one media backend must be configured"

You need at least one of `radarr`, `sonarr`, or `readarr` in your config with both `url` and `api_key` set.

### "llm.api_key is required"

For `claude` and `openai` providers, an API key is required. If you want to avoid API costs, use `ollama` (free, local) or `claudecode` (uses Claude Max subscription).

### Radarr/Sonarr returns 401

The API key is wrong. Get the correct one from the service's web UI:
**Settings** → **General** → **Security** → **API Key**.

### Telegram bot doesn't respond

1. Check that `bot_token` is correct
2. If `allowed_user_ids` is set, make sure your user ID is in the list
3. Check logs: `journalctl -u mediamate -f` or `mediamate -c config.yaml bot` in foreground
4. Make sure no other instance is polling the same bot token

### Docker containers won't start

```bash
# Check container logs
docker compose logs radarr
docker compose logs qbittorrent

# Check if ports are already in use
ss -tlnp | grep -E '7878|8080|8096|8989'

# Restart a specific service
docker compose restart radarr
```

### "connection refused" to services

If MediaMate runs outside Docker but services are in Docker, use the host IP instead of `localhost`:

```yaml
radarr:
  url: "http://192.168.1.100:7878"  # your host IP, not localhost
```

If everything is in Docker (via `mediamate stack up`), use the service names:

```yaml
radarr:
  url: "http://radarr:7878"
```

### Webhook notifications not working

1. Make sure `webhook.port` and `webhook.secret` are set in config
2. Configure Radarr/Sonarr to send webhooks to `http://mediamate:<port>/webhook`
3. The webhook secret in Radarr/Sonarr must match `webhook.secret` in config
4. Check that `webhook.progress.enabled: true` if you want download progress updates

### Slow LLM responses

- **Claude/OpenAI**: Response time depends on the model. `claude-sonnet-4-20250514` is faster than `claude-3-opus`. `gpt-4-turbo` is faster than `gpt-4`.
- **Ollama**: Performance depends on your hardware and model size. `llama3` (8B) is fast on most machines. Larger models need more RAM.
- **Network**: Check that your server has stable internet connectivity.

### Resetting the stack

To start completely fresh:

```bash
mediamate stack down
rm docker-compose.yml .env mediamate.yaml
rm -rf /path/to/config/dir/*  # careful: this deletes all service configs
mediamate stack init
```
