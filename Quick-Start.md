# Quick Start Guide

Get HWLink running in 5 minutes!

---

## Discord Setup (2 minutes)

1. **Invite the bot** to your server: [https://hwlink.io/invite](https://hwlink.io/invite)
   - Wait up to 1 hour for `/hwl` command to appear

2. **Run setup** in any channel:
   ```
   /hwl setup
   ```
   - Enter world name (lowercase, no spaces): e.g., `myworld`
   - You'll receive a DM with your **Secret Key**

3. **Save these values** - you'll need them:
   - `World_Name` (what you entered)
   - `Secret_Key` (64-character hex string from DM)

---

## Horizon Worlds Setup (3 minutes)

### 1. Copy Scripts
Drag these files into your world's scripts folder:
```
C:\Users\[YOURNAME]\AppData\LocalLow\Meta\Horizon Worlds\[YOURWORLDID]
```
- `HWLink.ts`
- `HWLinkServer.ts`

### 2. Create Variable Group
- **Name:** `DiscordLink`
- **Type:** Player Persistent Variable Group
- **Variable:** `discordLinked` (Number, default 0)

### 3. Create Server Manager
1. Create Empty Object → Name it `HWLinkServer`
2. Attach script: `HWLinkServer.ts`
3. Set **Execution Mode: Default**
4. Configure properties:
   - `World_Name`: your world name
   - `Secret_Key`: your 64-char key

### 4. Create UI Panel
1. Create UIGizmo → Name it `HWLinkUI`
2. Attach script: `HWLink.ts`
3. Set **Execution Mode: Local**
4. Customize text/colors as desired

### 5. Create Asset
1. Select `HWLinkUI` in Hierarchy
2. Right-click → **"Create Asset"**
3. Name it: `HWLinkUI_Template`

### 6. Add Asset Pool Gizmo
1. Go to **Build > Gizmos > Other > Asset Pool**
2. Drag into scene
3. Assign your `HWLinkUI_Template` to **Asset Reference**
4. Enable **Auto-Assign** checkbox

### 7. Position & Clean Up
1. Delete the original `HWLinkUI` UIGizmo
2. Move the Asset Pool to where you want the panel to appear
3. Set **Maximum Player Count** in Player Settings

### 8. Test!
- Preview your world
- Run `/hwl link` in Discord
- Enter the code in-world

---

## Players Use

```
/hwl link → Enter username → Get code → Enter code in-world
```

---

## Next Steps

- [[Discord-Bot-Setup]] - Full Discord configuration
- [[Asset-Pool-Gizmo]] - Understanding multi-player support
- [[Rewards-System]] - Grant items to verified players
