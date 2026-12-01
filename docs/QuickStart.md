# Quick Start

## 1) Install

1. *(Optional)* Install **[PacketEvents](https://github.com/retrooper/packetevents/releases)** for enhanced particles — not required.
2. Place `RelishDeath-*.jar` in `plugins/`.
3. Restart the server. Works on Paper, Purpur, and Folia.

Files created automatically:
- `plugins/RelishDeath/config.yml`
- `plugins/RelishDeath/lang/en.yml`
- `plugins/RelishDeath/relishdeath.db`

## 2) Premium (Optional)

Buy a license key from the store and add it to `config.yml`:

```yaml
license-key: "YOUR_KEY_HERE"
```

Then reload:

```
/rd reload
/rd license
```

Premium unlocks: **Black Market**, **Trust System**, **Economy Integration**.

> **Admin backups and `/rd saves` are free for all server owners** — no license needed.

## 3) Basic Player Commands

```
/rd list          — See your active graves
/rd locate        — Activate particle guidance to your grave
/rd restore       — Reclaim items remotely (needs relishdeath.restore)
```

```
/rd stash         — Claim overflow items
/rd blackmarket   — Browse expired grave items
/bm               — Shortcut for the black market
/rd trust <name>  — Share your grave with another player
```

> `/rd stash` is free — it prevents item loss, so it isn't license-gated.

## 4) Admin Commands

```
/rd saves                         — Browse all death backups
/rd saves <player>                — Filter backups by player
/rd admin restore <player>        — Restore a backup to a player
/rd admin graves <player>         — See a player's active graves
/rd admin cleargraves <player>    — Force-expire a player's graves
/rd admin tp <player>             — Teleport to a player's grave
/rd admin info <player>           — View player stats
/rd reload                        — Reload config and lang
```

## 5) What Players See

When someone dies, a grave spawns with a hologram and particle trail:

![Grave hologram](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/GraveHologram.png)

![Particle path to grave](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/GraveParticlesPath.gif)

The death notification is a native dialog on 1.21.9+ clients (chat on older ones):

![Death dialog](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/DeathDialog.png)

![Death chat message](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/DeathChat.png)

## 6) Key Config Options

```yaml
# config.yml

graves:
  on-expire: black-market   # black-market / stash / drop
  max-per-player: 5

inventory:
  keep-hotbar-on-death: true
  keep-xp-percent: 75
  player-head-drop-percent: 0   # chance to drop victim's head

pvp:
  enabled: true
  mode: grave                    # grave / drop
  inventory:
    player-head-drop-percent: 10
```

See [Configuration Guide](Configuration.md) for all options.
