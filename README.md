# Telegram AI Assistant

A Python and Telethon-based AI assistant that operates through a personal Telegram account using the MTProto protocol. It supports multiple OpenAI-compatible providers, conversation memory, image analysis, voice transcription, access controls, rate limits, a control panel, Docker, systemd deployment, and automated tests.

---

Version 2.1

An assistant that works with **your own regular Telegram account**: it reads private messages, replies with AI, and sends the reply **as you**.

- ✅ **No Telegram Premium**
- ✅ **No bot creation (BotFather)**
- ✅ Automated install and setup on **Ubuntu**
- ✅ When you join a conversation and send a message yourself, the assistant **goes silent immediately**

## 📑 Contents

1. [Project introduction](#1-project-introduction)
2. [Features](#2-features)
3. [How it works](#3-how-it-works)
4. [Why Premium is not needed](#4-why-premium-is-not-needed)
5. [Getting API ID and API HASH](#5-getting-api-id-and-api-hash)
6. [Installing on Ubuntu](#6-installing-on-ubuntu)
7. [Signing in to Telegram](#7-signing-in-to-telegram)
8. [Configuring the AI](#8-configuring-the-ai)
9. [Running and stopping](#9-running-and-stopping)
10. [Automatic start (systemd)](#10-automatic-start-systemd)
11. [Managing conversations](#11-managing-conversations)
12. [Troubleshooting common errors](#12-troubleshooting-common-errors)
13. [Backup and restore](#13-backup-and-restore)
14. [Security notes](#14-security-notes)

---

## 1) Project introduction

Earlier versions of this project ran on "Telegram Business" (Chat Automation) and a BotFather-made bot, which is **only available with a Premium subscription**. In this version, the Telegram connection layer has been rewritten with the **Telethon** library and the official **MTProto** protocol, while the **AI engine, database, and all features remain the same** and have not been removed.

## 2) Features

**AI**
- Connects to OpenAI, OpenRouter, Groq, Ollama, and any OpenAI-compatible API (custom address)
- Model selection + a **fallback model** if the main model fails
- Conversation memory (separate history per conversation)
- Custom prompt and "business knowledge" (text or txt/md file)
- **Image** analysis and **voice message transcription**
- Keyword-based quick replies (without using AI)

**Control and safety**
- **Private conversations only** (groups, channels, bots, and service messages are ignored)
- Blacklist / whitelist, global and per-conversation on/off
- Working hours, hourly reply limit, delay between replies, cap on consecutive replies
- **Human handoff**: if a customer asks to talk to you, the assistant goes silent and notifies you in "Saved Messages"
- Performance stats, conversation logs, CSV export
- The assistant **never starts a conversation itself**; it only replies to incoming messages

**Control panel**: both with `/ai` text commands in "Saved Messages" and (optionally) with a **Telegram bot with inline buttons** (section 11). Panel extras: temporary silence, ready-made prompt templates, AI testing, human-handoff notifications with an action button, viewing the latest messages of each conversation, 7-day stats.
> The "text-to-speech" feature did not exist in the previous version and has not been added.

## 3) How it works

```
Incoming message ← filters ← (quick reply?) ← image/voice conversion ← short wait for consecutive messages
                 ← "typing…" ← AI ← final check ← send from your account
```

**When you send a message yourself**
1. The program detects that it did not send this message;
2. Replies that have not been sent yet are **cancelled**;
3. The assistant goes silent in that conversation for a while (default 60 minutes; configurable);
4. After that it reactivates automatically, or manually with `/ai resume`.
Your intervention in one conversation does not affect the others.

**Architecture (for developers)**: the only module that depends on Telethon is `tglayer/telethon_gateway.py`; raw events are converted to standard structures (`tglayer/models.py`) and the engine (`engine.py`) works only with those.

```
main.py ─ app.py ─ tglayer/ (Telethon ⇄ internal models)
                 ├ engine.py     message processing core and owner intervention
                 ├ commands.py   /ai commands in Saved Messages
                 ├ media.py      image/voice → text
                 ├ ai_handler.py AI engine (logic unchanged)
                 ├ database.py   SQLite + safe migration
                 └ setup_wizard.py interactive setup wizard
```

## 4) Why Premium is not needed

Telegram Business and bots use the "Bot API" and can only be connected for Premium accounts. This program, like the Telegram app itself, signs in with **MTProto** as a "Session" of your own account, so it does the same thing you do with another device. Sign-in uses Telegram's official method (phone number + confirmation code + two-step password), and there is no mechanism to bypass authentication or limits.

## 5) Getting API ID and API HASH

Telegram gives every third-party app a free identifier:

1. Open your browser: <https://my.telegram.org>
2. Sign in with your Telegram number (the code arrives inside Telegram itself).
3. Tap **API development tools**.
4. Fill in the form (any name and Short name; platform: Desktop) and tap **Create application**.
5. Keep the **App api_id** (a number) and **App api_hash** (32 characters); the setup wizard will ask for them.

> The API HASH is like a password; do not give it to anyone.

## 6) Installing on Ubuntu

Put the project in a folder (for example after extracting the zip file) and, in a terminal in that folder:

```bash
chmod +x install.sh
./install.sh
```

This one command does everything: system detection, Python check (3.10 or above), installing required packages, creating the virtual environment, installing libraries, creating folders, creating `.env` from `.env.example`, setting permissions (600), verifying the installation, and finally running the setup wizard.

- Re-running `./install.sh` is safe and does not delete settings, the database, or the Session.
- Install only, without setup: `./install.sh --no-setup`
- No questions (automatic): `./install.sh --yes`

## 7) Signing in to Telegram

The step-by-step setup wizard opens automatically after installation. Run it again whenever you want:

```bash
./start.sh --setup
```

Steps: API ID → API HASH → phone number (for example `+989121234567`) → **confirmation code** (from inside the Telegram app, the "Telegram" chat) → **two-step password** (only if you enabled it) → saving the Session → choosing allowed conversations → choosing the AI service → API Key → model → connection test → report.

- The Session is stored in `data/session/assistant.session` with 600 permissions; **you do not need to sign in again on every run**.
- Passwords and keys are not shown while typing and are not printed in output/logs.
- If you enter the code wrong several times, Telegram may restrict sign-in for a while; wait and try again.

## 8) Configuring the AI

In the setup wizard, you choose the service:

| Service | API address | Note |
|---|---|---|
| OpenAI | (empty) | Image and voice supported |
| OpenRouter | `https://openrouter.ai/api/v1` | Configure voice separately |
| Groq | `https://api.groq.com/openai/v1` | Voice with Whisper; image depends on the model |
| Ollama | `http://localhost:11434/v1` | No key needed |
| Custom | Any OpenAI-compatible address | |

Changing settings later, **without manually editing files**:

```bash
./venv/bin/python main.py --set AI_MODEL=gpt-4o-mini
./venv/bin/python main.py --set AI_FALLBACK_MODEL=gpt-4o-mini
./venv/bin/python main.py --show-config      # show settings (keys hidden)
./restart.sh                                  # apply the change
```

Important `.env` settings: `AI_BASE_URL`, `AI_MODEL`, `AI_FALLBACK_MODEL`, `AI_TEMPERATURE`, `AI_MAX_TOKENS`, `HISTORY_SIZE`, `DEBOUNCE_SECONDS`, `PAUSE_MINUTES`, `MAX_MEDIA_MB`, `LOG_LEVEL`. The full list with explanations is in `.env.example`.
Behavioral settings (such as prompt, working hours, lists) are stored in the database after the first run and are changed with `/ai`.

If a setting is incomplete or incorrect, the program reports **all problems at once, with reasons** (`./status.sh` or `./venv/bin/python main.py --check`).

## 9) Running and stopping

```bash
./start.sh        # run in the background
./status.sh       # status, settings, latest logs
./status.sh --logs  # follow logs live
./stop.sh         # clean stop
./restart.sh      # restart
./start.sh -f     # run in this terminal (Ctrl+C = stop)
```

> Only **one instance** can run with one Session (automatic lock); running two instances at the same time corrupts the session.

## 10) Automatic start (systemd)

The service is installed at the **user** level (without root):

```bash
./service.sh install     # install the service
./service.sh start       # start
./service.sh enable      # automatic start on system login
./service.sh boot-on     # (optional) run after boot, even without user login
./service.sh logs        # logs with journalctl
./service.sh status
./service.sh disable     # disable automatic start
./service.sh uninstall   # remove the service
```

- If it closes unexpectedly, the service restarts automatically; **at most 5 times in 10 minutes**, so it does not enter an endless restart loop.
- If the problem "needs your intervention" (incomplete settings, invalidated session, another instance running), it does not restart and the reason is in the log.
- Direct viewing: `journalctl --user -u telegram-ai-assistant -f`

## 11) Managing conversations

### A) Bot panel with inline buttons (optional, recommended)

1. In Telegram, go to **@BotFather**, send `/newbot`, and give it a name (creating a bot is free and unrelated to Premium; this bot is only a "control panel" and the assistant still works with your personal account).
2. Give the token (like `123456:ABC…`) in the setup wizard (`./start.sh --setup`, optional step), or:

```bash
./venv/bin/python main.py --set PANEL_BOT_TOKEN=<bot_token>
./restart.sh
```
3. Open the bot in Telegram and send `/start`. **Only you** (this same account) are allowed to use the bot; everyone else is ignored.

The panel includes: on/off, 🌙 temporary silence (1 to 24 hours), conversations (on/off, pause, resume, blacklist/whitelist, custom instructions, delete history), silenced conversations, access, working hours (with day buttons), quick replies, prompt and knowledge (with 🎭 ready-made templates and txt/md file upload), numeric settings and switches, stats (today/7 days/total), logs, CSV, and 🧪 AI testing.
When the assistant hands a conversation over to a human or reaches the reply cap, in addition to "Saved Messages" a notification with a "▶️ Resume" button also arrives in this bot.
The bot token, like other keys, is confidential (it is masked in logs).

### B) Text commands

Write all commands in the **Saved Messages** conversation (your own saved messages); nobody but you sees it. Commands do **not** run in conversations with others. Full list: `/ai help`

| Task | Command |
|---|---|
| Overall status | `/ai status` |
| Turn the whole assistant on/off | `/ai on`, `/ai off` |
| Prompt | `/ai prompt show`, `/ai prompt set …`, `/ai prompt reset` |
| Custom knowledge | `/ai knowledge set …`, `add …`, `show`, `clear` (or a txt/md file with caption `/ai knowledge set`) |
| Blacklist/whitelist | `/ai filter off\|black\|white`, `/ai black add 12345 @user`, `/ai white list` |
| Working hours | `/ai schedule inside`, `/ai hours 09:00-18:00`, `/ai days mon,tue,wed`, `/ai tz Asia/Tehran` |
| Quick reply | `/ai quick add price => Prices are on the website`, `/ai quick list` |
| Numbers | `/ai set cooldown 3`, `debounce`, `history`, `pause`, `rate`, `streak`, `media` |
| Switches | `/ai toggle vision off`, `voice`, `handoff`, `markread` |
| Recent / silenced conversations | `/ai chats`, `/ai paused` |
| Silence / resume | `/ai pause @user 30`, `/ai resume @user`, `/ai resume all` |
| Configure one conversation | `/ai chat 12345 off\|on\|default`, `prompt …`, `set history 4`, `info` |
| Stats, logs, CSV | `/ai stats`, `/ai logs 10`, `/ai csv` |
| Delete one person's data | `/ai forget 12345` |
| Temporary silence | `/ai silent 60`, `/ai silent off` |
| Ready-made prompt template | `/ai persona list`, `/ai persona sales` |
| Test the AI | `/ai test` |

Each conversation has independent state (on/off, pause, history, last activity, custom instructions and settings) and data is not mixed together. "Conversation" means a numeric ID or `@username` (people's IDs are visible in `/ai chats`).

**Anti-spam**: replies only to incoming messages; a delay between replies; an hourly reply cap; a cap on consecutive replies without your intervention (default 20, after which the conversation is temporarily silenced and you are notified); on Telegram `FloodWait`, it waits at most once and only for a short wait, then drops the reply (no endless retries).

## 12) Troubleshooting common errors

| Message / problem | Solution |
|---|---|
| `No login session exists` / `AuthKeyUnregistered` | `./stop.sh` then `./start.sh --setup` (the session was closed from "Settings → Devices") |
| `API ID or API HASH is invalid` | Copy the values again from my.telegram.org (`./start.sh --setup`) |
| Confirmation code does not arrive | Check the "Telegram" chat inside the Telegram app itself; wait a few minutes and try again |
| `FloodWait` during sign-in | Telegram has temporarily restricted you; wait the stated number of seconds |
| `Another instance is running` | `./status.sh`; if needed `./stop.sh` and `./start.sh` again |
| Connection cannot be established | Check internet/VPN/proxy; MTProto must reach Telegram's servers |
| The assistant does not reply | `/ai status` (on? working hours? blacklist/whitelist?) and `/ai paused` (silenced after your intervention?) |
| It went silent after my manual reply | Normal; `/ai resume <conversation>` or wait until the pause ends |
| AI errors (`401`, `404 model`) | Key/address/model name: `./venv/bin/python main.py --set AI_MODEL=…` then `./restart.sh` |
| Voice is not transcribed | Your service has no speech-transcription endpoint; set `TRANSCRIPTION_*` in `.env` or `/ai toggle voice off` |
| It asks for a code again after restart | The `data/session/*.session` file was deleted or its permissions are broken; `./start.sh --setup` |

Logs: `./status.sh --logs` or the `data/logs/assistant.log` file. For more detail set `LOG_LEVEL=DEBUG` (sensitive information is still masked).

## 13) Backup and restore

**What matters?** Only these: `.env` (keys), `data/assistant.db` (conversations and settings), `data/session/` (Telegram session).

```bash
./stop.sh
tar -czf ~/assistant-backup-$(date +%F).tar.gz .env data --exclude=data/tmp --exclude=data/logs
chmod 600 ~/assistant-backup-*.tar.gz
./start.sh
```

**Restore** (on this or another system, after `./install.sh --no-setup`):

```bash
./stop.sh
tar -xzf ~/assistant-backup-2026-01-01.tar.gz
chmod 600 .env && chmod 700 data/session
./start.sh
```

- `./update.sh` takes a backup in `backups/` before every automatic update.
- Before every **database migration**, a full copy is also made in `data/backups/`.
- The backup includes the Session: treat it like your account password.
- If you want to run it on two systems at the same time, **you cannot** (one Session = one instance); do a separate sign-in for the second system and keep only one running.

**Update**: `./update.sh` (with git) or `./update.sh new-version.zip` — settings, database, and Session remain untouched.
**Uninstall**: `./uninstall.sh` — asks for explicit confirmation before deleting personal data.

## 14) Security notes

- **Session = the key to your account.** Anyone who has the `data/session/*.session` file can sign in to the account without a password. Its permissions are 600; do not copy/publish it.
- `.env`, the Session, and the database **must never enter Git** (they are in `.gitignore`). `.env.example` only contains sample values.
- Keys are not in the code and are not printed in logs/output.
- If you think the session has leaked: Telegram → Settings → **Devices** → terminate the "Telegram AI Assistant" session; and keep two-step verification enabled.
- **Contacts' privacy**: message text (and images/voice) is sent to your chosen AI service to generate replies. For sensitive conversations use the blacklist, `/ai chat <id> off`, or a local model (Ollama). It is appropriate to tell contacts they are talking to an AI assistant.
- Your account is responsible for the assistant's behavior. The assistant deliberately only replies and does not send bulk messages or start conversations; keep this pattern so your account is not restricted. Follow Telegram's rules and your country's laws.
- `sudo rm -rf` is never used anywhere during installation, and deletions happen only inside the project folder and with your confirmation.
- Docker is optional (`Dockerfile` and `docker-compose.yml` are included); it is not needed for a normal install.

---
