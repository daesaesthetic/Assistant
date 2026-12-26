# Assistant ₯

A modular Discord assistant built with discord.js v14, TypeScript, Groq, and SQLite.

## Requirements

- Node.js 20.18 or newer
- pnpm
- A Discord application and bot token
- A Groq API key

## Setup

1. Clone the repository.
2. Install dependencies with `pnpm install`.
3. Copy `.env.example` to `.env` and fill in the required secrets.
4. Enable **Message Content Intent** and **Server Members Intent** in the Discord Developer Portal.
5. Register slash commands with `pnpm deploy`.
6. Start the bot with `pnpm start`.

## Commands

- `pnpm dev` — run the bot during development
- `pnpm start` — start the bot
- `pnpm deploy` — register slash commands with Discord
- `pnpm test` — run the test suite
- `pnpm typecheck` — run the TypeScript check

## Configuration

Required environment variables:

- `DISCORD_BOT_TOKEN`
- `DISCORD_CLIENT_ID`
- `GROQ_API_KEY`

The bot creates its SQLite database under `artifacts/discord-bot/data/` on first startup. Runtime database files are intentionally excluded from Git.

## Project structure

- `artifacts/discord-bot/src/commands/` — slash commands
- `artifacts/discord-bot/src/events/` — Discord event handlers
- `artifacts/discord-bot/src/database/` — SQLite persistence and migrations
- `artifacts/discord-bot/src/utils/` — AI, conversation context, memory, search, and shared utilities

## Discord permissions and intents

Enable **Message Content Intent** for message-based conversations and automod. Enable **Server Members Intent** for member-related commands and moderation features.

## Notes

Conversation history and learned context are scoped to the user and server. Use `/memories view` to inspect saved context and `/memories clear` to clear it.
