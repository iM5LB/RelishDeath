# RelishDeath

![RelishDeath](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/RelishDeathBanner.webp)

Official documentation for **RelishDeath** — death inventory protection with graves, holograms, particle guidance, stash, and a black market for Paper 1.21+ servers.

RelishDeath ships as a **free** jar with the full grave system — a license key unlocks premium features (black market, trust, economy). [Get a license key on Relish Plugins](https://relishes.studio/?buy=relish-death).

## What is RelishDeath?

RelishDeath keeps your items safe when you die — instead of scattering them across the ground, it creates a **grave** at your death location with real server-side entities, a hologram countdown, and particle trails that lead you back.

- **Real graves, not dropped items** — ItemDisplay/TextDisplay/Interaction entities with Geyser (Bedrock) compatibility
- **See your grave from anywhere** — hologram shows owner, countdown, item count, XP, and cause of death
- **Particle guidance** — visual trails (or a waypoint) lead you to your grave, distance shown live
- **Native death dialogs (1.21.9+)** — an interactive dialog with Locate / Teleport / Restore / Unlock actions; older clients get the same actions as clickable chat
- **Overflow stash** — items that don't fit go to a per-grave stash instead of being lost
- **Black market** — expired graves are listed for other players to buy, with real economy payouts
- **Admin backups** — every death is saved to SQLite; admins can browse and restore any of them
- **Works everywhere** — Paper, Purpur, Folia, and Paper forks; PacketEvents optional

> **Notes:** death dialogs need a 1.21.9+ client (detected via ViaVersion — install it to enable). Arabic is fully translated, but Minecraft Java's default font has no Arabic glyphs — players need a resource pack with Arabic font support to read it.

## Quick Links

| Guide | Description |
|-------|-------------|
| [Installation](Installation.md) | Install and verify |
| [Quick Start](QuickStart.md) | First graves in minutes |
| [Free vs Premium](FreeVsPremium.md) | Feature gates and licensing |
| [Configuration](Configuration.md) | Config reference |
| [Languages](Languages.md) | Translations and lang files |
| [Stash](StashSystem.md) | Overflow storage |
| [Black Market](BlackMarket.md) | Expired-grave marketplace (Premium) |
| [Admin Backups](Backups.md) | Death backup recovery (Free) |
| [Commands](Commands.md) | Full command list |
| [Permissions](Permissions.md) | Permission nodes |
| [Troubleshooting](Troubleshooting.md) | Common fixes |
| [Changelog](Changelog.md) | Version history |

## Requirements

| Component | Requirement |
|-----------|-------------|
| Minecraft | 1.21+ (dialogs need 1.21.9+ clients via ViaVersion) |
| Server | Paper, Purpur, Folia, or Paper-based forks |
| Java | 21+ |
| Dependencies | None required |
| Soft dependencies | PacketEvents, Vault, SellGUI, RelishEconomy, ViaVersion (all optional) |

## Screenshots

![Grave Hologram](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/GraveHologram.png)

![Particle Path](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/GraveParticlesPath.gif)

![Death Dialog](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/DeathDialog.png)

![Black Market](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/BlackMarketMain.png)

![Death Backups](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/DeathBackupsMain.png)

## Getting Help

- Store: [relishes.studio](https://relishes.studio/product/relishdeath)
- Modrinth: [modrinth.com/plugin/relishdeath](https://modrinth.com/plugin/relishdeath)
- Discord: [Support server](https://discord.gg/AdUjAtCsy6)
- Donate: [creators.sa/m5lb](https://creators.sa/m5lb)

## Next Steps

1. [Install RelishDeath](Installation.md)
2. [Quick Start](QuickStart.md)
3. [Configure](Configuration.md) and set permissions
4. Optionally add a [license key](FreeVsPremium.md) for premium features
