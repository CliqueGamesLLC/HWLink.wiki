# Upgrading from Previous Version

Guide for migrating from HWLink v1.0.x to v1.1.0.

---

## What's New in v1.1.0

- **Full multi-player support** using Asset Pool Gizmo
- Each player gets their own private UI panel
- Simplified setup workflow
- `OwnershipBootstrap` no longer manages UI panels

---

## Breaking Changes

| Component | v1.0.x | v1.1.0 |
|-----------|--------|--------|
| UI Ownership | Manual via OwnershipBootstrap | Automatic via Asset Pool |
| `uiPanel` property | Required in OwnershipBootstrap | Removed |
| Multi-player | Single panel (broken) | Each player gets own panel |

---

## Step 1: Update Script Files

1. Download latest `OwnershipBootstrap.ts` from repository
2. Replace your existing file
   - New version removes `uiPanel` property

> **Note:** `HWLink.ts` and `HWLinkServer.ts` are unchanged

---

## Step 2: Create Asset

1. Select your existing `HWLinkUI` UIGizmo
2. Right-click → **"Create Asset"**
3. Name it: `HWLinkUI_Template`

---

## Step 3: Add Asset Pool Gizmo

1. Go to **Build > Gizmos > Other > Asset Pool**
2. Drag into your scene
3. Configure:
   - **Asset Reference:** Assign `HWLinkUI_Template`
   - **Auto-Assign:** Enable checkbox

---

## Step 4: Update Player Settings

1. Navigate to **Player Settings** (top left menu)
2. Set **Maximum Player Count** to expected max players

---

## Step 5: Position & Clean Up

1. **Delete** the original `HWLinkUI` UIGizmo
2. **Move** Asset Pool to desired panel location
3. If using OwnershipBootstrap:
   - Remove the `uiPanel` reference (property no longer exists)
   - Only configure `gameManager` if needed

---

## Step 6: Test

1. Compile and preview your world
2. Test with multiple players
3. Verify each player sees their own UI panel

---

## Checklist

- [ ] Downloaded new `OwnershipBootstrap.ts`
- [ ] Created Asset from UIGizmo
- [ ] Added Asset Pool Gizmo
- [ ] Assigned asset to Asset Pool
- [ ] Enabled Auto-Assign
- [ ] Set Maximum Player Count
- [ ] Deleted original UIGizmo
- [ ] Positioned Asset Pool
- [ ] Removed uiPanel from OwnershipBootstrap (if used)
- [ ] Tested with multiple players

---

## Need Help?

See [[Troubleshooting]] for common issues.
