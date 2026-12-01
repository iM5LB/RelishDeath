# Permissions

## Core

| Permission | Description | Default |
|---|---|---|
| `relishdeath.use` | Basic plugin usage — graves are created on death | `true` |
| `relishdeath.restore` | Remote item restoration without visiting the grave | `false` |
| `relishdeath.teleport` | Teleport to your own grave (`/rd locate`) | `false` |

## Premium

| Permission | Description | Default |
|---|---|---|
| `relishdeath.trust` | Trust system commands (`/rd trust`, `/rd untrust`) | `true` |
| `relishdeath.marketplace.buy` | Purchase items from the black market | `true` |

## Admin

| Permission | Description | Default |
|---|---|---|
| `relishdeath.admin.reload` | Reload configuration and language files | `op` |
| `relishdeath.admin.backups` | Open admin death backups GUI (`/rd saves`) | `op` |
| `relishdeath.admin.manage` | All `/rd admin` subcommands (restore, graves, cleargraves, info, tp) | `op` |
| `relishdeath.admin.license` | View license status (`/rd license`) | `op` |

> **Note:** `admin_recovery` (death backup saves and `/rd admin restore`) is free for all server owners — no premium license required.

## Timer Groups

Players are assigned the highest timer group they have permission for. Groups map to `timers.groups.*` in `config.yml`:

| Permission | Group | Default Duration |
|---|---|---|
| *(everyone)* | `default` | 5 minutes |
| `relishdeath.timer.vip` | `vip` | 30 minutes |
| `relishdeath.timer.premium` | `premium` | 60 minutes |
| `relishdeath.timer.admin` | `admin` | 120 minutes |
| `relishdeath.timer.permanent` | `permanent` | Never expires |

Group durations can be changed in `config.yml` under `timers.groups`.
