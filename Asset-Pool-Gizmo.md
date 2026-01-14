# Asset Pool Gizmo Setup

The Asset Pool Gizmo is **required** for multi-player support. Without it, only one player can see the UI at a time.

---

## Why Is This Needed?

- **Local Mode** UI scripts only work for the entity's owner
- By default, only one player can "own" the UI panel
- The Asset Pool creates a **private copy for each player**
- Each player sees and interacts with their own panel

```
┌─────────────────────────────────────────────────────────┐
│                    Asset Pool Gizmo                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │ Panel 1  │  │ Panel 2  │  │ Panel 3  │  │ Panel 4  │ │
│  │ Player A │  │ Player B │  │ Player C │  │ Player D │ │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘ │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
              All panels communicate with
              single HWLinkServer for validation
```

---

## Setup Instructions

### 1. Set Maximum Player Count

1. Navigate to **Player Settings** (top left menu)
2. Adjust **Maximum Player Count** slider
3. Asset Pool creates this many panel copies

> Choose a reasonable number for your world (e.g., 8, 16, 24)

---

### 2. Create Asset from UIGizmo

1. Select your `HWLinkUI` UIGizmo in the Hierarchy
2. **Right-click** → Select **"Create Asset"**
3. Name it: `HWLinkUI_Template`
4. The asset appears in your **Asset Library**

> **Note:** It's "Create Asset", not "Create Asset Template"

---

### 3. Add Asset Pool Gizmo

1. Go to **Build > Gizmos > Other > Asset Pool**
2. Drag the Asset Pool Gizmo into your scene
3. Name it: `HWLinkUI_Pool`

---

### 4. Configure the Asset Pool

Select the Asset Pool Gizmo and configure:

| Property | Value | Important |
|----------|-------|-----------|
| **Asset Reference** | Drag `HWLinkUI_Template` from Asset Library | ✅ Required |
| **Auto-Assign** | Enable checkbox | ✅ Required |

The gizmo automatically creates child prefabs equal to Maximum Player Count.

---

### 5. Position and Clean Up

1. **Delete** the original `HWLinkUI` UIGizmo
2. **Move** the Asset Pool Gizmo to desired location
3. Moving the Asset Pool moves all children automatically

> Position the Asset Pool where you want players to see the HWLink panel

---

## How It Works

When a player enters your world:

1. Asset Pool automatically assigns them a panel from the pool
2. That panel's ownership transfers to the player
3. The Local Mode script activates for that player
4. They can see and interact with their private UI
5. Codes they enter are only visible to them
6. All panels communicate with the single `HWLinkServer`

---

## Common Issues

| Problem | Solution |
|---------|----------|
| Only one player sees UI | Make sure you set up Asset Pool |
| No panels spawning | Check Maximum Player Count is set |
| Asset not assigned | Drag template into Asset Reference |
| Auto-Assign not working | Enable the checkbox |
| Wrong position | Move the Asset Pool (moves all children) |

---

## Next Steps

- [[Rewards-System]] - Grant items to verified players
- [[Troubleshooting]] - More common issues
