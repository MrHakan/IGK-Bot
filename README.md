# IGK Bot

A small, Turkish-language Discord bot I wrote for a friends' server in 2020: auto-replies to a few phrases, welcomes new members, shows user and server info, joins voice channels and gives admins kick, ban and clear commands.

![Node.js](https://img.shields.io/badge/node.js-discord.js%20v12-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Status](https://img.shields.io/badge/status-legacy-lightgrey?style=for-the-badge)

> **Legacy project.** The bot is built on discord.js v12, which targets Discord API
> versions that have since been retired, and it predates the Message Content intent.
> Expect it to need an upgrade to a current discord.js before it can connect again.
> The code is kept as-is for reference.

## Features

Auto-replies (exact message match):

| Message | Reply |
| --- | --- |
| `sa` | Replies "Aleyküm selam kardeşim." |
| `naber top` | Replies "iyi senden top" |
| `dying light` | Posts two lines of a Dying Light quote |
| `releasethetrunkmonkey` | Sends the bundled `rttm.mp4` video |
| `osumal` | Sends one message through a Discord webhook |
| `osufag` | Sends 99 numbered messages through the webhook |

Events:

- Sets the bot presence to "Watching you!"
- Greets new members in a channel named `welcum-channel` (if it exists)

Commands (prefix `?`):

| Command | Who | What it does |
| --- | --- | --- |
| `?help` | everyone | Embed listing the commands (in Turkish) |
| `?test` | everyone | Replies with your Discord tag |
| `?ben` | everyone | Your avatar, account creation date and Discord ID |
| `?sunucu` | everyone | Server icon, creation date and member count |
| `?join` | everyone | Joins the voice channel you are in |
| `?sürüm` | everyone | Shows the bot version (1.2.0) |
| `?kick @user` | role `Admin` | Kicks the mentioned member |
| `?ban @user` | role `Admin` | Bans the mentioned member |
| `?clear <n>` | role `Admin` | Bulk-deletes the last `n` messages |

## Setup

Requirements: Node.js (a version supported by discord.js v12) and a Discord bot token.

```bash
git clone https://github.com/MrHakan/IGK-Bot.git
cd IGK-Bot
npm install
```

1. Put your bot token in `config.json`:

   ```json
   { "token": "YOUR_BOT_TOKEN" }
   ```

2. For the webhook replies, replace `'webhook-id'` and `'webhook-token'` in `igkbot.js` with your webhook's ID and token.
3. Start the bot:

   ```bash
   node igkbot.js
   ```

   On Windows you can also run `a.bat`.

Never commit a real token. If you fork the repo, keep `config.json` out of git.

## Project files

- `igkbot.js` - the whole bot
- `config.json` - token placeholder
- `rttm.mp4` - video sent by the `releasethetrunkmonkey` trigger
- `a.bat` - Windows launcher (`node igkbot.js`)
