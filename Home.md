# 🎙️ VocalForge

VocalForge is a multi-guild Discord bot that automatically creates private voice channels on demand.
Users can join a configurable "lobby" voice channel or use a slash command to get their own space, with full control over access and automatic cleanup when empty.

![VocalForge](https://github.com/b1tk1ll3r/vocalforge/blob/main/VocalForge.png)

## ✨ Features
- Auto-creation of private voice channels
- Join lobby to trigger channel creation
- Slash command creation with /makevc
- Auto cleanup after inactivity (configurable timeout)
- Per-guild configuration (lobby, category, timeout)
- Owner control – add/remove members
- Multi-guild support in one bot instance
- Persistent settings across restarts

## 📦 Installation & Setup
1. Invite the bot to your server by using the [installer](https://discord.com/oauth2/authorize?client_id=1403851394452291584)

The following permissions are needed:
* Manage Channels
* Move Members
* Connect / Speak
* View Channel

**Optional but recommended**: Invite the News-Bot to your server by using the [installer](https://discord.com/oauth2/authorize?client_id=1405569391654866944)

Join our Discord for Support: [Join](https://discord.gg/Be7QukGZVA)

2. Configure your server using the admin commands:

`/setlobby <lobby_name>`
`/setcategory <category_name>`
`/settimeout <minutes>`

3. Create your lobby channel with the name you set in /setlobby.
* When a user joins this channel, a private VC is created automatically.

4. Ready to go! Users can now:
* Join the lobby
* Or use /makevc directly

## 📜 [Commands](https://github.com/b1tk1ll3r/vocalforge/wiki/Commands)
See: Commands (full list and usage)

## 🛠 Development
* Written in Go with [discordgo](https://github.com/bwmarrin/discordgo)
* Uses JSON storage for per-guild configuration
* Tested for multi-guild, single-instance deployment