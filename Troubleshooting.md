# Troubleshooting

Common issues and solutions for HWLink.

---

## Discord Bot Issues

### "No Horizon World is configured for this server"
**Solution:** Run `/hwl setup` first. Only server Admins can run this command.

---

### Slash command not visible
**Solution:** Wait up to 1 hour after inviting the bot for global commands to propagate.

---

### DM not received (Secret Key or player code)
**Solution:** 
1. Enable "Allow direct messages from server members" in Discord settings
2. Re-run the command

---

### Code not working in-world
**Solution:**
- Ensure username matches **EXACTLY** (case, spaces, numbers)
- Verify `World_Name` matches Discord config
- Verify `Secret_Key` is correct (64-char hex)
- If key was rotated, update within 120-minute overlap window

---

## Horizon Worlds Issues

### "Property 'World_Name' must be set in the editor"
**Solution:** Select the `HWLinkServer` entity → Set `World_Name` and `Secret_Key` properties.

---

### UI shows "running on server" warning
**Solution:** Make sure `HWLink.ts` script is set to **Execution Mode: Local**, not Default.

---

### UI only shows for one player
**Solution:** You need to set up the Asset Pool Gizmo:
1. Create Asset from UIGizmo (Right-click → "Create Asset")
2. Add Asset Pool Gizmo (Build > Gizmos > Other > Asset Pool)
3. Assign your asset to **Asset Reference**
4. Enable **Auto-Assign**
5. Delete original UIGizmo
6. Set **Maximum Player Count** in Player Settings

See [[Asset-Pool-Gizmo]] for detailed instructions.

---

### Multiple players can't use the panel
**Solution:** Same as above - you need Asset Pool Gizmo for multi-player support.

---

### Code validation always fails
**Solution:**
- Verify `World_Name` matches exactly (case-sensitive on Discord)
- Verify `Secret_Key` is correct 64-character hex string
- Ensure no extra spaces in properties
- Check bot and world use same algorithm version

---

### Player verification doesn't persist
**Solution:**
- Check variable group exists: `DiscordLink`
- Check variable exists: `discordLinked` (Number, default 0)
- Check console for storage errors
- Ensure variable group is **Player Persistent** type

---

### Asset Pool not spawning UI panels
**Solution:**
- Check **Maximum Player Count** is set in Player Settings
- Verify Asset Template is assigned to Asset Pool
- Make sure **Auto-Assign** is enabled
- Check console for spawning errors

---

### Players see each other's codes
**Solution:** This shouldn't happen with proper setup:
- Verify `HWLink.ts` is in **Local Mode**
- Verify each player has their own UI from Asset Pool
- Verify you deleted the original UIGizmo

---

## Still Having Issues?

1. Check the console for error messages
2. Test each component individually
3. Contact us on Discord

---

## Debug Tips

### Reset Player Verification
Send Network Event:
```
Event: HWLink:DebugResetPlayer
Payload: { playerId: number }
```

### Check Variable Value
Look in Player Persistent Variables for `DiscordLink:discordLinked`

### Console Logging
Both scripts log extensively - check console for clues
