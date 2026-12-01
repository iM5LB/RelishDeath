# Commands

Main command: `/relishdeath`

Aliases: `/rd`, `/rdeath`, `/rl`

Root commands (no `/rd` prefix):
- `/blackmarket` — open the black market
- `/bm` — alias for `/blackmarket`

Notes:
- Most commands accept an optional grave number `[#]`.
- If you omit `[#]`, RelishDeath targets your newest grave.

## Player Commands

| Command | Description |
|---|---|
| `/rd help` | Show help menu |
| `/rd list` | List your active graves |
| `/rd locate [#]` | Show graves and start particle guidance to the selected grave |
| `/rd unlock [#]` | Make your grave public (anyone can claim it) |
| `/rd restore [#]` | Restore items from a grave remotely (requires `relishdeath.restore`) |
| `/rd info` | Plugin info and license status |

## Premium Commands

| Command | Description |
|---|---|
| `/rd stash` | Open your stash packages |
| `/rd blackmarket` | Open the black market |
| `/bm` | Shortcut alias for the black market |
| `/rd trust <player>` | Add a trusted player to your graves |
| `/rd untrust <player>` | Remove a trusted player |

> `/blackmarket` and `/bm` are root commands — they work without the `/rd` prefix and require `relishdeath.marketplace.buy`.

> On Minecraft **1.21.9+** (via ViaVersion), the death notification is shown as a native dialog with action buttons. Force chat or dialog with `notifications.death-message-mode` in `config.yml`.

## Admin Commands

| Command | Description |
|---|---|
| `/rd reload` | Reload config/lang and refresh visuals |
| `/rd saves` | Open the admin death backups GUI (all players) |
| `/rd saves <player>` | Open death backups GUI filtered to a specific player |
| `/rd license` | View license status and premium feature availability |
| `/rd admin restore <player> [#]` | Restore a backup to a player's inventory |
| `/rd admin graves <player>` | List all active graves for a player |
| `/rd admin cleargraves <player>` | Clear all graves for a player (uses configured expire action) |
| `/rd admin tp <player> [#]` | Teleport to a player's grave |
| `/rd admin info <player>` | View a player's active graves, backup count, stash size, and status |

## Permissions

| Permission | Description | Default |
|---|---|---|
| `relishdeath.use` | Basic plugin usage (graves on death) | `true` |
| `relishdeath.restore` | Remote item restoration | `false` |
| `relishdeath.teleport` | Teleport to your grave | `false` |
| `relishdeath.trust` | Trust system commands | `true` |
| `relishdeath.marketplace.buy` | Buy from black market | `true` |
| `relishdeath.admin.reload` | Reload command | `op` |
| `relishdeath.admin.backups` | Admin backups GUI (`/rd saves`) | `op` |
| `relishdeath.admin.manage` | All `/rd admin` subcommands | `op` |
| `relishdeath.admin.license` | License status command | `op` |
| `relishdeath.timer.vip` | Timer group `vip` (30 min) | `false` |
| `relishdeath.timer.premium` | Timer group `premium` (60 min) | `false` |
| `relishdeath.timer.admin` | Timer group `admin` (120 min) | `op` |
| `relishdeath.timer.permanent` | Permanent timer (never expires) | `false` |
