# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This project uses OpenClaw, an open-source personal AI agent that runs locally and connects to messaging platforms (Telegram, WhatsApp, Discord, Slack, Signal, iMessage).

## Essential Commands

```bash
# Initial setup wizard
openclaw onboard

# Check gateway and channel health
openclaw doctor

# View gateway status
openclaw status

# Open the browser UI dashboard
openclaw dashboard

# View logs
openclaw logs

# Configure credentials and defaults
openclaw configure

# Manage AI models
openclaw models

# Manage messaging channels
openclaw channels

# Manage skills (plugins/tools)
openclaw plugins
```

## Architecture

- **Gateway**: Local server that handles AI model connections and message routing
- **Channels**: Integrations with messaging platforms (Telegram, WhatsApp, etc.)
- **Skills**: Extensible plugins that give the agent capabilities (file operations, web browsing, etc.)
- **Memory**: Persistent context and conversation history

## Configuration

OpenClaw stores configuration in `~/.openclaw/` by default. Use `--profile <name>` to isolate configurations under `~/.openclaw-<name>`.
