# Free vs Premium

RelishDeath ships as one jar. Free features always work. Premium features unlock with a verified `license-key`.

## License Key

In `plugins/RelishDeath/config.yml`:

```yaml
license-key: "YOUR-KEY-HERE"
```

Then restart or run `/rd reload` (admin). Check status with:

```bash
/rd license
```

Buy keys from the [Relish Store](https://relishes.studio/product/relishdeath). Support: [Discord](https://discord.gg/AdUjAtCsy6).

If verification fails or the key is empty, **free features keep working**. Premium actions show an upgrade message instead of breaking the plugin.

## Free Features

| Area | Included |
|------|----------|
| Graves | Active graves with real server-side entities (Geyser compatible) |
| Holograms | Countdown, items, XP, death cause; private holograms |
| Guidance | Particle trails to your graves |
| Restore | Remote restore (permission-based) |
| Safety | Void death protection, grave limits, safe spacing |
| Admin | Death backups GUI and `/rd admin` recovery tools (**free**) |
| Stash | Overflow items stored safely without overwriting inventory (**free**) |
| Worlds | Multi-world support |
| Config | Validation and auto-recovery for missing keys |

## Premium Features

| Feature | What it unlocks |
|---------|-----------------|
| Black Market | Expired graves listed for other players to purchase |
| Trust | Share grave access with trusted players |
| Economy | Vault / RelishEconomy / SellGUI pricing integration |

## Next Steps

- [Installation](Installation.md)
- [Configuration](Configuration.md) — `license-key` and grave settings
- [Stash](StashSystem.md) — free, prevents item loss
- [Black Market](BlackMarket.md)
- [Admin Backups](Backups.md)
