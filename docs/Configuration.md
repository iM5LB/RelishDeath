# Configuration

RelishDeath loads configuration from:
- `plugins/RelishDeath/config.yml`
- `plugins/RelishDeath/lang/<language>.yml`

Database (SQLite):
- `plugins/RelishDeath/relishdeath.db`

The config updater runs on every startup. It automatically fills in any missing keys, migrates legacy options, and creates a timestamped backup before rewriting the file. You never need to delete your config after an update.

---

## Core Setup

```yaml
language: en
license-key: ""
```

`language` maps to a file in `plugins/RelishDeath/lang/`. Included: `en`, `ar`.

---

## Timers

```yaml
timers:
  groups:
    default: 5        # everyone (no permission needed)
    vip: 30           # relishdeath.timer.vip
    premium: 60       # relishdeath.timer.premium
    admin: 120        # relishdeath.timer.admin
    permanent: -1     # relishdeath.timer.permanent (never expires)
  continue-offline: true
```

Players use the highest timer group they have permission for. Set to `-1` for a group that never expires. If `continue-offline` is `false`, timers pause when the owner is offline.

---

## Graves

```yaml
graves:
  # What happens when a grave expires
  # Options: black-market, stash, drop
  on-expire: black-market

  # Max simultaneous graves per player (-1 = unlimited)
  max-per-player: 5

  # Minimum distance (blocks) between graves to prevent stacking
  safe-distance: 2.0
```

If `black-market` is selected but unavailable (free tier), it falls back to `stash`, then `drop`.

---

## Grave Display

```yaml
grave-display:
  # PLAYER_HEAD or any valid Bukkit material (CHEST, NETHER_STAR, etc.)
  display-type: PLAYER_HEAD

  # MiniMessage format. Placeholders: {countdown}, {items}, {xp}, {cause}, {owner}
  # DEPRECATED: the format now lives in lang/<language>.yml under hologram.text-format
  # so it can be translated. This value is only used when customized (differs from default).
  text-format: "<bold><gold>{owner}'s Grave</gold></bold>\n..."

  update-interval-ticks: 5    # How often the hologram text refreshes (5 = 250ms)
  render-distance: 48.0        # Max blocks to render holograms
  view-frustum-culling: true   # Skip graves behind the player
  spatial-region-size: 256     # Internal spatial grid size

  # If true, graves are only visible to the owner, trusted players,
  # or everyone when unlocked. Admins with relishdeath.admin.see-all-graves
  # always see all graves.
  private-holograms: false
```

---

## Particles

```yaml
particles:
  update-interval-ticks: 40     # Refresh rate (40 = 2 seconds)
  activation-distance: 50.0    # Auto-activates within this range
  waypoint-distance: 500.0     # Beyond this range a waypoint is shown instead
  spacing-close: 1.5
  spacing-medium: 2.5
  spacing-far: 3.5
  max-per-path: 150
  enhanced-effects: true
  types:
    far: FLAME
    close: SOUL_FIRE_FLAME
    very-close: END_ROD
```

---

## Teleport

```yaml
teleport:
  # Options: far, close, very-close
  mode: close
```

---

## Inventory (Keep on Death)

```yaml
inventory:
  keep-hotbar-on-death: true       # Hotbar is all-or-nothing (slots 0-8)
  keep-armor-on-death: true
  keep-offhand-on-death: true
  keep-inventory-percent: 0        # % of main inventory to keep (0-100)
  keep-xp-percent: 75              # % of XP to keep (0-100)
  player-head-drop-percent: 0      # % chance to drop the player's own head (0-100)
```

> **Note:** `keep-hotbar-on-death` is all-or-nothing. Setting it to `true` always keeps the full hotbar; there is no partial hotbar percentage.

---

## PVP Mode

```yaml
pvp:
  enabled: true
  # grave = create a grave for the killed player
  # drop  = drop items directly without creating a grave
  mode: grave

  inventory:
    keep-hotbar-on-death: true
    keep-armor-on-death: true
    keep-offhand-on-death: true
    keep-inventory-percent: 25
    keep-xp-percent: 0
    player-head-drop-percent: 10   # % chance to drop the victim's head on PVP kill
```

When `pvp.enabled` is `true` and a player is killed by another player, these settings override the regular inventory settings. With `mode: drop`, no grave is created — items are dropped immediately and never enter the black market or stash.

---

## Backups

```yaml
backups:
  auto-delete-hours: 168   # Delete backups older than this (168h = 7 days). Use -1 to keep forever.
  max-per-player: 10       # Max backups stored per player. Use -1 for unlimited.
```

Backups are free for all server owners. Access them with `/rd saves` or restore via `/rd admin restore <player>`.

---

## Stash (Premium)

```yaml
stash:
  expiration-hours: 24
```

Stash packages expire after this many hours. See [Stash System](StashSystem.md).

---

## Economy / Black Market (Premium)

```yaml
economy:
  enabled: true
  default-item-price: 10.0
  marketplace-enabled: true
  transfer-payment-to-owner: true
  marketplace-fee-percent: 10.0
  value-cache-ttl-minutes: 5

  black-market:
    enabled: true
    expiration-hours: -1   # -1 = keep until purchased
```

See [Black Market](BlackMarket.md).

---

## Notifications

```yaml
notifications:
  sounds-enabled: true
  death-location-chat: true
  death-title: true

  auto-respawn:
    enabled: true
    delay-seconds: 0

  expiration-warning: true
  expiration-warning-seconds: 60

  periodic-reminders: true
  reminder-intervals: [180, 120, 60]

  reminders:
    display:
      chat: true
      actionbar: false
      title: false
      bossbar: false
    bossbar-seconds: 5

  final-countdown: true
  queued-items-notification: true

  # How the death notification is delivered:
  #   auto   — native dialog on 1.21.9+ clients (via ViaVersion), chat otherwise (default)
  #   chat   — always the classic clickable chat message
  #   dialog — prefer the dialog, fall back to chat when unsupported
  death-message-mode: auto

  grave-claim:
    title-enabled: true
    sound-enabled: true
    particles-enabled: true
    sound: UI_TOAST_CHALLENGE_COMPLETE
    particles:
      on-player: TOTEM_OF_UNDYING
      on-grave: END_ROD
```

---

## Performance

```yaml
performance:
  async-thread-pool-size: 2
  max-active-graves-per-player: 10
  batch-packet-sending: true
```

---

## Trust

```yaml
trust:
  enabled: true
  max-trusted-players: 10
```

---

## Debug

```yaml
debug:
  enabled: false
```

When enabled, debug messages are logged with a `[DEBUG]` prefix in the console.

---

## Language Files

All messages use [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting (`<red>`, `<gold>`, `<bold>`, hover/click actions, etc.). Edit `plugins/RelishDeath/lang/en.yml` to customise any message.

The grave hologram text format is also a language key — `hologram.text-format` — so each language can have its own format. `lang/ar.yml` is fully translated; add your own `lang/<code>.yml` and set `language:` to use it.
