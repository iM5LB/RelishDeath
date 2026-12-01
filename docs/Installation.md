# Installation

## Requirements

| Requirement | Version |
|---|---|
| Minecraft server | Paper 1.21+ (or Paper-based forks, including Folia) |
| Java | 21+ |
| PacketEvents | Optional — enables enhanced particles; vanilla fallback otherwise |
| ViaVersion | Optional — enables native death dialogs for 1.21.9+ clients |
| Vault | Optional — for economy/black market features |
| RelishEconomy / SellGUI | Optional — for advanced item pricing |

---

## Install Steps

1. *(Optional)* Install **[PacketEvents](https://github.com/retrooper/packetevents/releases)** for enhanced particle effects — place it in `plugins/`. Not required; RelishDeath falls back to vanilla particles without it.
2. Place `RelishDeath-*.jar` in your server's `plugins/` folder.
3. Restart the server (recommended over `/reload`). The following files are generated:
   - `plugins/RelishDeath/config.yml`
   - `plugins/RelishDeath/lang/en.yml`
   - `plugins/RelishDeath/relishdeath.db`

4. **(Premium)** Set your license key in `plugins/RelishDeath/config.yml`:

```yaml
license-key: "YOUR_KEY_HERE"
```

5. Apply changes with `/rd reload` or restart the server.
6. Check license status: `/rd license`

---

## Files Created

| File | Purpose |
|---|---|
| `plugins/RelishDeath/config.yml` | Main configuration |
| `plugins/RelishDeath/lang/en.yml` | English messages |
| `plugins/RelishDeath/lang/ar.yml` | Arabic messages |
| `plugins/RelishDeath/relishdeath.db` | SQLite database (graves, backups, trust, stash) |

---

## Updating

1. Replace the old jar with the new one.
2. Restart the server.

The config updater runs automatically on startup — it fills in any new keys and migrates old ones. Your existing settings are preserved. A timestamped config backup is created before any rewrite.

---

## Troubleshooting

**PacketEvents not found**
- Not an error — the plugin logs a warning and uses vanilla particles instead. Install PacketEvents only if you want the enhanced effects (note: PacketEvents does not support Folia).

**Wrong Java version**
- Paper 1.21 requires Java 21. Run `java -version` to confirm.

**Plugin fails to enable**
- Check the console for errors on startup.
- Enable debug logging for more detail:

```yaml
debug:
  enabled: true
```

**Graves not appearing**
- Confirm the player has the `relishdeath.use` permission (default: `true`).
- If using a permissions plugin with `default: false` overrides, grant `relishdeath.use` explicitly.
