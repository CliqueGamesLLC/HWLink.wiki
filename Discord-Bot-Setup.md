# Discord Bot Setup

Complete guide to configuring the HWLink Discord bot.

---

## 1. Invite the Bot

Use this link to add the bot to your server:
**[https://discord.com/oauth2/authorize?client_id=1436038717205909705&permissions=1126037346307072&integration_type=0&scope=bot+applications.commands](https://discord.com/oauth2/authorize?client_id=1436038717205909705&permissions=1126037346307072&integration_type=0&scope=bot+applications.commands)**

- Accept the requested scopes (bot, applications.commands)
- The bot should appear online in your server

> **Note:** Global slash commands may take up to 1 hour to appear after first invite.

---

## 2. Set Up Your World

**Who can run setup:** Members with Discord "Administrator" permission.

In any channel, run:
```
/hwl setup
```

A form will open asking for:
- **World Name** (required): lowercase letters only (a–z), no spaces/numbers/symbols
  - Examples: `slaparena`, `lotters`, `myworld`
- **Friendly Label** (optional): human-readable name shown in embeds

**After submitting:**
- The bot creates the world configuration
- You'll receive a DM containing:
  - **Secret Key** (64-character hex string) — keep this private!
  - **World Name** — must match exactly in your world
  - Download link to scripts

**If you didn't receive a DM:**
1. Enable "Allow direct messages from server members"
2. Run:
   ```
   /hwl reveal-secret-key worldname:<your_world_name>
   ```

---

## 3. How Players Get a Code

Players run:
```
/hwl link
```

1. Bot prompts them to press "Enter Username"
2. They enter their **EXACT** in-game username
   - Case, spaces, and numbers must match exactly
   - Example: "Cool Guy" not "CoolGuy"
3. Bot sends 6-character code via DM

**Code Properties:**
- One-time use in-world (world enforces claims)
- Players can re-run `/hwl link` to get their code again
- DMs must be enabled to receive the code

**Rate Limits:**
- Per user: 3 code requests every 15 minutes
- Per username: 10 code requests per hour

---

## 4. Admin Commands

| Command | Description |
|---------|-------------|
| `/hwl list` | List all worlds configured for this server |
| `/hwl reveal-secret-key worldname:<name>` | Show current Secret Key (ephemeral) |
| `/hwl rotate-secret-key worldname:<name>` | Generate new Secret Key |
| `/hwl delete worldname:<name>` | Delete world configuration |
| `/hwl reset` | Delete ALL worlds for this server |

### Rotating Secret Keys

When you rotate a key:
- **Overlap window:** 120 minutes
- Both old and new keys work during overlap
- Update your Horizon world within this window

---

## 5. Troubleshooting

| Problem | Solution |
|---------|----------|
| "No Horizon World is configured" | Run `/hwl setup` first (Admins only) |
| Slash command not visible | Wait up to 1 hour after inviting |
| DM not received | Enable DMs from server members |
| Code not working in-world | Check username matches EXACTLY |

---

## Next Steps

- [[Horizon-Worlds-Setup]] - Configure your world
- [[Asset-Pool-Gizmo]] - Enable multi-player support
