# Admin Backups

RelishDeath automatically saves a death backup every time a player's grave is successfully created. These backups let admins recover a player's lost items at any time.

![Death backups](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/DeathBackupsMain.png)

![Backup inventory view](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/DeathBackupsPlayer.gif)

> **Backups are free** — no premium license is required.

---

## Viewing Backups

```
/rd saves                  — Open the GUI showing all players' backups
/rd saves <player>         — Open the GUI filtered to a specific player
```

Requires permission: `relishdeath.admin.backups`

---

## Restoring via Command

```
/rd admin restore <player> [#]
```

- Restores the most recent backup (or backup `#` if specified) directly into the player's inventory.
- The target player must be online.
- If their inventory is full, overflow items go to their stash.

Requires permission: `relishdeath.admin.manage`

---

## Other Admin Commands

```
/rd admin graves <player>         — List all active graves for a player
/rd admin cleargraves <player>    — Force-expire all graves for a player
/rd admin tp <player> [#]         — Teleport to a player's grave
/rd admin info <player>           — View grave count, backup count, stash size, and online status
```

See [Commands](Commands.md) for the full reference.

---

## Configuration

```yaml
backups:
  # Auto-delete backups older than this many hours. Use -1 to keep forever.
  auto-delete-hours: 168   # 7 days

  # Max backups stored per player. Use -1 for unlimited.
  max-per-player: 10
```

Cleanup runs automatically:
- On every new backup creation (trims extras for that player).
- On plugin startup (removes globally expired backups).

---

## Storage

Backups are stored in SQLite at:

```
plugins/RelishDeath/relishdeath.db
```
