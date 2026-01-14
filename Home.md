# HWLink - Discord Account Linking for Horizon Worlds

**Version 1.1.0** - Now with full multi-player support!

HWLink allows players to verify their Discord accounts in your Horizon World, enabling exclusive benefits, rewards, and community integration. Includes a modern, customizable UI with smooth animations and extensive theming options.

🌐 **[Website](https://www.hwlink.io/)** | 💬 **[Discord Support](https://discord.gg/JFdk7EQt7D)** | 🤖 **[Invite Bot](https://discord.com/oauth2/authorize?client_id=1436038717205909705&permissions=1126037346307072&integration_type=0&scope=bot+applications.commands)**

---

## Quick Links

| Page | Description |
|------|-------------|
| [[Quick-Start]] | 5-minute setup guide |
| [[Discord-Bot-Setup]] | Configure the Discord bot |
| [[Horizon-Worlds-Setup]] | Set up scripts in your world |
| [[Asset-Pool-Gizmo]] | Enable multi-player support |
| [[Rewards-System]] | Grant items to verified players |
| [[Upgrading]] | Migrate from v1.0.x |
| [[Troubleshooting]] | Common issues & solutions |

---

## How It Works

1. **Player** runs `/hwl link` in Discord and enters their exact Horizon username
2. **Bot** sends them a 6-character verification code via DM
3. **Player** enters the code in your world's HWLink UI panel
4. **Server** validates the code locally (no internet required)
5. **Player** is marked as verified and receives any configured rewards

---

## Features

- **Offline Validation** - Codes are validated locally using cryptographic algorithms
- **Multi-Player Support** - Each player gets their own private UI panel via Asset Pool
- **Customizable UI** - Colors, text, and theming options
- **Reward System** - Grant commerce items or spawn assets
- **Persistent Storage** - Verification status saved per player
- **Rate Limiting** - Built-in protection against abuse

---

## Requirements

- Meta Horizon Worlds Desktop Editor
- A Discord server with admin permissions
- The HWLink Discord bot

**[👉 Invite the Bot Now](https://discord.com/oauth2/authorize?client_id=1436038717205909705&permissions=1126037346307072&integration_type=0&scope=bot+applications.commands)**

---

## Credits

Special thanks to:
- **The-Bake** ([@The_Bake_VR](https://instagram.com/The_Bake_VR)) - For identifying multi-player issues
- **Meta.Jesus** ([Illuminated Studios](https://illuminatedstudios.io/)) - For implementation feedback

---

## Support

- 🌐 [Website](https://www.hwlink.io/)
- 💬 [Discord Support Server](https://discord.gg/JFdk7EQt7D)
- 🐛 [Report Issues](https://github.com/CliqueGamesLLC/HWLink/issues)
