# CHANGELOG

## [1.0.6] - 2026-12-01

### Added
- **Folia support** — full `SchedulerCompat` scheduling layer; region-aware holograms and entity tasks. `folia-supported: true`.
- **Native death dialogs (1.21.9+)** — ViaVersion-detected clients get a dialog with Locate / Teleport / Restore / Unlock actions; older clients keep the chat message. Toggle via `notifications.death-message-mode` (`auto` / `chat` / `dialog`).
- **`/blackmarket` and `/bm`** — root commands that open the black market directly.
- **License expiry ops alert** — online ops are warned in-game during the last 3 days before expiry.
- **Real Arabic translation** — `lang/ar.yml` fully translated with complete key parity.

### Changed
- PacketEvents is now optional (`softdepend`) — vanilla particle fallback when absent.
- Stash GUI reworked to the shared bordered layout with pagination, take-all, and a proper empty state.
- Black market prices use RelishEconomy's built-in currency formatting.
- `grave-display.text-format` moved to `hologram.text-format` in lang files (config key deprecated but still honored as an override).
- Death-notification actions share `label`/`hover`/`command` lang keys between chat and dialog.

### Fixed
- `/rd admin ...` subcommands now dispatch correctly (previously fell through to "unknown command").
- `/rd admin cleargraves` sends a single owner notification per batch instead of one per grave.
- Stash GUI: no more false "inventory full" on stale packages, no flicker when a package empties, correct package on page 2+, and `/rd stash` opens even when empty.
- Price formatting no longer silently falls back to raw decimals.
- Dialog action crash (`No variables in macro`) and unwanted body spacing fixed.

---

## [1.0.5-Beta]

### Performance
- Eliminated ItemStack serialize/deserialize round-trips; graves keep live ItemStack references in memory.
- Death records no longer serialize items; items load on demand.
- Hologram click handling scans only the clicked entity's region neighborhood.

### Fixed
- `DeathBackupManager` no longer touches Bukkit API off the main thread.
- `EconomyManager` item-value cache is now thread-safe (`ConcurrentHashMap`).

---

## [1.0.4-Beta] - 2026-06-23

### Bug Fixes
- Fixed a critical database deadlock that caused saves to become unreadable after players died frequently
- Fixed a secondary deadlock in the grave and backup save pipeline that caused graves to silently never persist
- Fixed database WAL checkpoint mode on startup that could leave the database locked after a server crash

---

## [1.0.3-Beta] - 2026-06-19

### Added
- **Backup Auto-Delete System**: Added configurable backup cleanup with the following features:
  - `backups.auto-delete-hours` config option to auto-delete old backups (default: 168 hours / 1 week)
  - `backups.max-per-player` config option to limit backups per player (default: 10)
  - Backup cleanup runs automatically on every backup creation
  - Backups cleanup on plugin startup
- **Admin Backup Deletion**: Added delete button in admin backup GUI for manual deletion
- **Enhanced Backup Management**: Added `deleteBackup()`, `deleteOldBackups()`, and `deleteExtraBackupsForPlayer()` methods in `SmartSQLiteManager` and `DeathBackupManager`
- **Player Head Drop System**: Added configurable chance for the dead player's head to drop on death.
  - `inventory.player-head-drop-percent` config option for normal deaths (default: 0)
  - `pvp.inventory.player-head-drop-percent` config option for PVP deaths (default: 10)
  - Head is a proper skull item with the player's skin and display name
- **Admin Command Suite (`/rd admin`)**: Added a full admin management sub-command with tab completion.
  - `/rd admin restore <player> [#]` — Restore a player's death backup directly to their inventory (`admin_recovery` is now always free for all server owners)
  - `/rd admin graves <player>` — List all active graves for any player with location, item count, XP, timer, and death cause
  - `/rd admin cleargraves <player>` — Clear all active graves for a player using the configured expire action (respects black-market/stash/drop settings)
  - `/rd admin tp <player> [#]` — Teleport to a player's grave at a safe nearby location
  - `/rd admin info <player>` — Show a player's profile: active graves, backup count, stash items, and online status
- **`/rd saves <player>` filtering**: The saves command now accepts an optional player name to open the backup GUI pre-filtered to that player.
- **Concurrent claim lock**: Added protection to prevent the same grave from being claimed by two players simultaneously. Players attempting to claim an already-in-progress grave receive a feedback message (`system.chest-claiming`).
- **Config v2 migration (`migrateV2`)**: `ConfigHandler` now auto-fills every known config key on startup so existing configs are never silently missing new options.

## [1.0.2-Beta] - 2026-06-11

### Added
- **PVP Mode System**: Added a complete PVP-specific death handling system with the following features:
  - Toggleable PVP mode with `pvp.enabled` config option
  - Configurable PVP death action with `pvp.mode` (options: "grave", "drop")
  - Full inventory keep settings for PVP deaths:
    - `pvp.inventory.keep-hotbar-on-death`
    - `pvp.inventory.keep-armor-on-death`
    - `pvp.inventory.keep-offhand-on-death`
    - `pvp.inventory.keep-inventory-percent`
    - `pvp.inventory.keep-xp-percent`
  - PVP "drop" mode that drops items/XP directly without creating a grave (prevents expiration or black market entry)

### Changed
- Updated `InventorySnapshot` to add `captureWithCustomKeepSettings()` for flexible keep settings
- Enhanced `ConfigManager` to support all PVP mode configuration options
- Modified `DeathEventHandler` to detect PVP deaths and apply PVP-specific settings
- Upgraded Gradle to 8.14 to support newer JDK versions

## [1.0.1-Beta] - 2026-06-08

### Added
- **Grave Limit System**: Added `graves.max-per-player` configuration to limit the number of active graves a player can have.
- **Safe Spacing Logic**: Added hardcoded best value (2.0) and `graves.safe-distance` config to prevent graves from being generated too close to each other, solving the "stacked graves" issue.
- **Private Holograms**: Added `grave-display.private-holograms` setting to restrict grave visibility.
    - Graves are now only visible to the **owner**, **trusted players**, or **everyone if unlocked**.
    - Admins with `relishdeath.admin.see-all-graves` can see all graves regardless of the setting.
- Real-time visibility updates when players are trusted/untrusted or when a grave is unlocked.

### Changed
- Improved grave placement logic to search for nearby safe spots if the death location is occupied by another grave.
- Updated `DeathEventHandler` to handle item/XP dropping when the grave limit is reached.
- Enhanced `HologramManager` and `ClientSideModernHologram` to support per-player visibility using server-side entity packets (`showEntity`/`hideEntity`).

### Technical
- **Performance Optimization**: Implemented an asynchronous trust cache to prevent blocking database lookups on the main thread during hologram updates.
- **Search Optimization**: Refactored the safe-spacing algorithm to use area-based grave scanning, significantly reducing CPU overhead during grave generation.
- Optimized trust checks for hologram visibility to reduce database overhead.
- Added `getPlayerActiveGraveCount` and `getNearbyGraves` to `RelishChestManager`.
- Integrated with `RelishEconomy` for advanced currency and item value handling.


