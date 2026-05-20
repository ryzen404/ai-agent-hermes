# AI Agent Hermes

An autonomous AI agent built on the [Hermes Agent](https://hermes-agent.nousresearch.com) framework, running on a VPS with Telegram as the primary control interface.

## Features

- Telegram Bot Integration — Control the agent via Telegram DM or group chat
- Multi-Model Support — Powered by Claude (Anthropic) via 9Router API gateway
- Crypto & Testnet Automation — Token swaps, NFT minting, airdrop farming
- X/Twitter Automation — Post, reply, like, retweet via Playwright
- Browser Agent — Headless Chromium for web scraping and form automation
- Email Agent — SMTP/IMAP integration for autonomous email operations
- Discord Agent — Channel management and message automation
- Cron Jobs — Scheduled tasks for monitoring and automation

## Architecture

```
Telegram <-> Hermes Agent <-> 9Router (Claude)
                |
         VPS Tools Layer
    +----------------------+
    | Terminal  | Browser  |
    | Wallet    | Twitter  |
    | Email     | Discord  |
    +----------------------+
```

## Tech Stack

- Agent Framework: Hermes Agent (NousResearch)
- LLM: Claude (Anthropic) via 9Router
- Runtime: Ubuntu VPS (AWS EC2)
- Automation: Playwright (Python)
- Blockchain: web3.py, Uniswap V3

## Setup

```bash
pip install hermes-agent
hermes config set provider 9router
hermes config set model claude-sonnet-4
hermes start
```

## Project Structure

```
~/.hermes/
├── config.yaml
├── SOUL.md
└── skills/

~/.agent/
├── credentials/
└── scripts/
```

## License

MIT
