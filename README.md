# B4 MODMAKER

B4 MODMAKER is a Discord slash-command coding assistant powered by the official OpenAI API. It can run locally on Android using Termux or on a regular Node.js host.

## Features

- `/create` — generate code and complete files
- `/build` — get build setup and instructions
- `/debug` — find and fix code errors
- `/explain` — understand code
- `/optimize` — improve code quality
- `/convert` — convert code and formats
- `/reset` — clear your conversation history
- `/help` — show the command list

Replies are private. Conversation history is kept separately per Discord user while the bot process is running and clears when the process restarts or the user runs `/reset`.

## Requirements

- Node.js 20.6 or newer
- A Discord application and bot
- An OpenAI API key with API access and available billing/credits

## Termux setup

Install Node.js and Git in Termux:

```bash
pkg update && pkg upgrade
pkg install nodejs-lts git
```

Clone the repository and install dependencies:

```bash
git clone https://github.com/ghostie-lol/b4-modmaker.git
cd b4-modmaker
npm install
```

Create your environment file:

```bash
cp .env.example .env
nano .env
```

Fill in `DISCORD_TOKEN`, `DISCORD_CLIENT_ID`, and `OPENAI_API_KEY`. Keep the keys private and never commit `.env` to GitHub.

Start the bot directly in Termux:

```bash
npm start
```

To run the TypeScript source in development mode:

```bash
npm run dev
```

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `DISCORD_TOKEN` | Yes | Discord bot token |
| `DISCORD_CLIENT_ID` | Yes | Discord application client ID |
| `DISCORD_GUILD_ID` | No | Server ID for faster guild-only slash command updates |
| `OPENAI_API_KEY` | Yes | OpenAI API key |
| `OPENAI_MODEL` | No | Model name; defaults to `gpt-4o-mini` |
| `OPENAI_MAX_TOKENS` | No | Maximum completion tokens; defaults to `8192` |

## Discord setup

1. Create an application in the [Discord Developer Portal](https://discord.com/developers/applications).
2. Create its bot and copy the bot token.
3. Copy the Application ID from General Information for `DISCORD_CLIENT_ID`.
4. In OAuth2 URL Generator, select `bot` and `applications.commands`.
5. Grant the bot permission to send messages, then invite it to your server.

If `DISCORD_GUILD_ID` is set, commands register to that server. If it is blank, commands register globally and may take longer to appear.

## OpenAI setup

Create an API key in the [OpenAI Platform](https://platform.openai.com/api-keys). ChatGPT subscriptions and API billing are separate. The API key must have API access and available usage.

## Build and run

```bash
npm run build
npm start
```

The start script loads `.env` automatically using Node's built-in `--env-file` option. No Railway variables or OpenRouter account are required.

Never paste your Discord token or OpenAI API key into public chats or commit them to the repository.
