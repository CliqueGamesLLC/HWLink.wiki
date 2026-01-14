# Horizon Worlds Setup

Complete guide to setting up HWLink in your Horizon World.

---

## Required Files

Download from the [HWLink repository](https://github.com/CliqueGamesLLC/HWLink):
- `HWLink.ts` - Local UI script
- `HWLinkServer.ts` - Server verification script

**Optional:**
- `OwnershipBootstrap.ts` - Only if you have a GameManager entity

---

## Step 1: Create Persistent Variable Group

Variable groups store player verification status.

1. Open the Desktop Editor
2. Create a new **Player Persistent Variable Group**
3. Configure:
   - **Name:** `DiscordLink`
   - **Type:** Player Persistent Variable Group
4. Add a variable:
   - **Name:** `discordLinked`
   - **Type:** Number
   - **Default value:** 0
   - **Description:** 0 = not linked, 1 = linked

---

## Step 2: Set Up the Server Manager

The server handles code validation and persistence.

1. Create a new **Empty Object**
2. Name it: `HWLinkServer`
3. Attach script: `HWLinkServer.ts`
4. Set **Execution Mode: Default** (not Local!)
5. Configure properties:

| Property | Value | Required |
|----------|-------|----------|
| `World_Name` | Your world name (lowercase) | ✅ Yes |
| `Secret_Key` | 64-char hex from Discord bot | ✅ Yes |
| `Reward_Asset` | Asset to spawn on verify | ❌ Optional |

> **Important:** `World_Name` must match EXACTLY what you configured in Discord.

---

## Step 3: Create the UI Panel

The UI panel is what players interact with.

1. Create a **UIGizmo** entity
2. Name it: `HWLinkUI`
3. Attach script: `HWLink.ts`
4. Set **Execution Mode: Local** (not Default!)
5. Customize properties:

| Property | Description |
|----------|-------------|
| `welcomeHeaderText` | Title text |
| `welcomeSubheaderText` | Subtitle text |
| `discordLinkText` | Your Discord invite URL |
| `discordCommandText` | Channel for commands |
| `successMessageText` | Message after verification |
| `backgroundColor` | Background color |
| `textColor` | Text color |
| `accentColor` | Theme/accent color |

6. Position the UIGizmo where players can easily see it

---

## Step 4: Set Up Asset Pool Gizmo

**This step is required for multi-player support!**

See [[Asset-Pool-Gizmo]] for detailed instructions.

Quick version:
1. Select `HWLinkUI` → Right-click → **"Create Asset"**
2. **Build > Gizmos > Other > Asset Pool** → Drag into scene
3. Assign your asset to **Asset Reference**
4. Enable **Auto-Assign**
5. Delete original UIGizmo
6. Position Asset Pool where you want panels

---

## Step 5: (Optional) Ownership Bootstrap

Only needed if you have other entities requiring ownership transfer.

> **Note:** UI Panel ownership is handled by Asset Pool. You do NOT need OwnershipBootstrap for the UI.

1. Create Empty Object (or use existing)
2. Attach: `OwnershipBootstrap.ts`
3. Set **Execution Mode: Default**
4. Configure:
   - `gameManager`: Your GameManager entity (if any)

---

## Step 6: Test Your Setup

1. **Compile** all scripts
2. **Preview** your world
3. Run `/hwl link` in Discord
4. Enter the code in-world
5. Verify success message appears

**Multi-player test:**
- Have a friend join
- Both should see their own UI panels
- Each can enter codes independently

---

## Next Steps

- [[Asset-Pool-Gizmo]] - Understand multi-player setup
- [[Rewards-System]] - Grant items to verified players
- [[Troubleshooting]] - Common issues
