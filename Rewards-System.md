# Rewards System

Grant in-world items, spawn assets, or trigger custom logic when players verify.

---

## Option 1: Commerce Items

Grant items from your world's commerce system.

### Setup

1. **Create items in Desktop Editor:**
   - Open Systems menu → Commerce panel
   - Click "Create Item"
   - Set name, description, type (Durable/Consumable)
   - Set price to 0 for free rewards
   - Hover over item → Click "Copy SKU"

2. **Configure in `HWLinkServer.ts`:**

```typescript
// Find and change this line:
const ENABLE_REWARDS = false;
// To:
const ENABLE_REWARDS = true;

// Find and configure this array:
const REWARD_ITEMS: RewardItem[] = [
  { sku: "welcome_badge_sku", quantity: 1 },
  { sku: "gold_coins_sku", quantity: 100 },
];
```

3. Save and republish your world

> **Note:** Some commerce features are Partner Only

---

## Option 2: Spawn Asset

Spawn a physical asset near the player upon verification.

### Setup

1. Select the `HWLinkServer` entity
2. Find the **Reward_Asset** property
3. Drag any asset into this slot
4. The asset spawns near the player on verification

---

## Option 3: Custom Code

Add any custom logic to `HWLinkServer.ts`.

### Setup

Look for the `grantCustomReward(player)` function:

```typescript
private grantCustomReward(player: Player): void {
  // Example: Set a persistent variable
  // this.world.persistentStorage.setPlayerVariable(
  //   player, 
  //   "HasVipAccess", 
  //   1
  // );
  
  // Example: Teleport player
  // player.position.set(new Vec3(10, 0, 10));
  
  // Add your custom logic here
}
```

### Ideas

- Unlock a door or area
- Set VIP access variable
- Teleport to exclusive zone
- Trigger particle effects
- Play sound effects
- Update leaderboard entry

---

## Debug Reset

For testing, you can reset a player's verification:

Send a Network Event:
```
Event: HWLink:DebugResetPlayer
Payload: { playerId: number }
```

This resets their `discordLinked` variable to 0.

---

## Next Steps

- [[Troubleshooting]] - Common issues
- [[Upgrading]] - Migrate from v1.0.x
