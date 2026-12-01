<div align="center">

## ⚰️ Death inventory protection, graves & black market for Paper servers

![RelishDeath](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/RelishDeathBanner.webp)

<p>
  <a href="https://relishes.studio/"><img src="https://raw.githubusercontent.com/iM5LB/relishdeath/main/assets/badges/website.png" alt="Relish Plugins" height="56"></a>
  <a href="https://papermc.io/"><img src="https://raw.githubusercontent.com/iM5LB/relishdeath/main/assets/badges/paper.png" alt="Paper" height="56"></a>
  <a href="https://purpurmc.org/"><img src="https://raw.githubusercontent.com/iM5LB/relishdeath/main/assets/badges/purpur.png" alt="Purpur" height="56"></a>
  <a href="https://adoptium.net/"><img src="https://raw.githubusercontent.com/iM5LB/relishdeath/main/assets/badges/java21.png" alt="Java 21" height="56"></a>
  <a href="https://relishes.studio/RelishDeath/#/README.md"><img src="https://raw.githubusercontent.com/iM5LB/relishdeath/main/assets/badges/gitbook.png" alt="Documentation" height="56"></a>
  <a href="https://modrinth.com/plugin/relishdeath"><img src="https://raw.githubusercontent.com/iM5LB/relishdeath/main/assets/badges/modrinth.png" alt="Modrinth" height="56"></a>
  <a href="https://discord.gg/hjKcHavRjT"><img src="https://raw.githubusercontent.com/iM5LB/relishdeath/main/assets/badges/discord-plural.png" alt="Discord" height="56"></a>
  <a href="https://github.com/iM5LB/relishdeath"><img src="https://raw.githubusercontent.com/iM5LB/relishdeath/main/assets/badges/github.png" alt="GitHub" height="56"></a>
  <a href="https://github.com/iM5LB/relishdeath/issues"><img src="https://raw.githubusercontent.com/iM5LB/relishdeath/main/assets/badges/issues.png" alt="Issues" height="56"></a>
  <a href="https://creators.sa/m5lb"><img src="https://raw.githubusercontent.com/iM5LB/relishdeath/main/assets/badges/donate.png" alt="Donate" height="56"></a>
</p>

</div>

---

## 🌟 **Why Choose RelishDeath?**

RelishDeath keeps your items safe when you die — instead of scattering them across the ground, it creates a **grave** at your death location with real server-side entities, a hologram countdown, and particle trails that lead you back. Built for modern Paper servers with performance and reliability in mind.

### ✨ **Key Highlights**

⚰️ **Real graves, not dropped items** — ItemDisplay/TextDisplay entities, Geyser (Bedrock) compatible  
🖥️ **Native death dialogs** — 1.21.9+ players get an interactive dialog; older clients get clickable chat  
🧵 **Folia supported** — fully region-scheduler compatible  
🎯 **Particle guidance** — trails lead you to your grave with live distance  
📦 **Overflow stash** — items that don't fit are stored per-grave, never lost  
🛒 **Black market** — expired graves become purchasable with payouts to the owner  
💾 **Admin backups** — every death saved to SQLite, restorable from `/rd saves`  
🌍 **Translated** — English and Arabic; every string in `lang/*.yml`  

---

## 📋 **Requirements**

| Component | Requirement |
|-----------|-------------|
| **Minecraft** | 1.21+ (dialogs need 1.21.9+ clients via ViaVersion) |
| **Server** | Paper, Purpur, or Paper-based forks — **Folia supported** |
| **Java** | 21+ |
| **Dependencies** | None required — PacketEvents optional (vanilla particle fallback) |
| **Soft Dependencies** | Vault, SellGUI, RelishEconomy, ViaVersion (all optional) |

---

## 🚀 **Features Overview**

### ⚰️ **Grave System**

![Grave hologram](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/GraveHologram.png)

- **ItemDisplay** head, **TextDisplay** owner/countdown/items/XP/cause, **Interaction** for claiming
- **Void-death protection**, private holograms, multi-grave support, per-group expiry timers
- Keep-inventory aware; configurable XP keep percentage

### 🖥️ **Death Dialogs (1.21.9+)**

On supported clients the death message becomes a native dialog — translated to Bedrock forms under Geyser/Floodgate:

![Death dialog](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/DeathDialog.png)

- **Locate / Teleport / Restore / Unlock** buttons — same permissions as chat
- `notifications.death-message-mode`: `auto` / `chat` / `dialog`

### 🎯 **Particle Navigation**

Trails guide players to their graves — auto-activating in range, ground-following, live distance:

![Particle path](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/GraveParticlesPath.gif)

### 🎒 **Stash**

Overflow items stored in per-grave packages — bordered GUI with pagination and Take All, configurable expiry (`stash.expiration-hours`).

### 🛒 **Black Market** ⭐

Expired graves listed for other players to purchase:

![Black Market](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/BlackMarketMain.png)

- Auto-listing on expiry, optional payout to owner minus fee
- Prices use the economy provider's formatting (RelishEconomy symbol + compact values)
- `/blackmarket` and `/bm` root commands — no `/rd` prefix needed

### 💾 **Death Backups**

Every death saved to SQLite — `/rd saves` GUI with per-player filter, inventory viewer, and `/rd admin restore`:

![Death backups](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/DeathBackupsMain.png)

### 🤝 **Trust System** ⭐

`/rd trust <player>` / `/rd untrust <player>` — share grave access, configurable per-group limits.

⭐ = premium feature (license key required)

---

## 🎮 **Commands**

| Command | Permission | Description |
|---|---|---|
| `/rd list` | `relishdeath.use` | Show your active graves |
| `/rd locate [#]` | `relishdeath.use` | Particle guidance to a grave |
| `/rd restore [#]` | `relishdeath.restore` | Restore items remotely |
| `/rd teleport [#]` | `relishdeath.teleport` | Teleport to your grave |
| `/rd unlock [#]` | `relishdeath.use` | Make a grave public |
| `/rd stash` | `relishdeath.use` | Open your stash |
| `/rd trust <player>` ⭐ | `relishdeath.trust` | Trust a player |
| `/rd untrust <player>` ⭐ | `relishdeath.trust` | Remove a trusted player |
| `/rd blackmarket` ⭐ | `relishdeath.marketplace.buy` | Open the black market |
| `/bm` ⭐ | `relishdeath.marketplace.buy` | Shortcut for the black market |
| `/rd info` | `relishdeath.use` | Plugin statistics |
| `/rd help` | — | Command list |

### 👑 **Admin Commands**

| Command | Permission | Description |
|---|---|---|
| `/rd saves [player]` | `relishdeath.admin.backups` | Death backups GUI |
| `/rd admin restore <player> [#]` | `relishdeath.admin.manage` | Restore a backup |
| `/rd admin graves <player>` | `relishdeath.admin.manage` | List a player's graves |
| `/rd admin cleargraves <player>` | `relishdeath.admin.manage` | Force-expire a player's graves |
| `/rd admin tp <player> [#]` | `relishdeath.admin.manage` | Teleport to a player's grave |
| `/rd admin info <player>` | `relishdeath.admin.manage` | Player stats |
| `/rd license` | `relishdeath.admin.license` | License status |
| `/rd reload` | `relishdeath.admin.reload` | Reload config + lang |

---

## 🔑 **Permissions**

| Node | Default | Description |
|---|---|---|
| `relishdeath.use` | true | Basic plugin usage — graves on death |
| `relishdeath.restore` | false | Remote item restoration |
| `relishdeath.teleport` | false | Teleport to your grave |
| `relishdeath.trust` | true | Trust system commands |
| `relishdeath.marketplace.buy` | true | Purchase from the black market |
| `relishdeath.admin.reload` | op | Reload configuration |
| `relishdeath.admin.backups` | op | `/rd saves` backups GUI |
| `relishdeath.admin.manage` | op | All `/rd admin` subcommands |
| `relishdeath.admin.license` | op | `/rd license` status |
| `relishdeath.timer.vip` | false | 30-minute grave timer |
| `relishdeath.timer.premium` | false | 60-minute grave timer |
| `relishdeath.timer.admin` | op | 120-minute grave timer |
| `relishdeath.timer.permanent` | false | Graves never expire |

---

## ⚙️ **Configuration**

```yaml
# plugins/RelishDeath/config.yml
language: en
license-key: ""

timers:
  groups:
    default: 5
    vip: 30
    premium: 60
    admin: 120
    permanent: -1
  continue-offline: true

graves:
  on-expire: black-market   # black-market / stash / drop
  max-per-player: 5

notifications:
  death-message-mode: auto  # auto / chat / dialog

stash:
  expiration-hours: 24

economy:
  enabled: true
  marketplace-enabled: true
  black-market:
    enabled: true
    expiration-hours: -1    # -1 = stays until purchased
```

The grave hologram format lives in the **language files** (`lang/en.yml` → `hologram.text-format`); the legacy `grave-display.text-format` config key still works as a customized override.

---

## 🔌 **Integrations**

- **PacketEvents** — optional; vanilla particle fallback otherwise
- **ViaVersion** — optional; enables native death dialogs for 1.21.9+ clients
- **Vault** — recommended economy layer for the black market
- **RelishEconomy** — optional; built-in currency formatting for prices
- **SellGUI** — optional; item value calculation for listings
- **Geyser/Floodgate** — Bedrock players get graves and dialogs translated automatically
- **Folia** — fully supported via the `SchedulerCompat` layer

---

## 🌍 **Languages**

`en` and `ar` ship fully translated. Copy `lang/en.yml` → `lang/<code>.yml`, translate the values, set `language:` in `config.yml`. The hologram format is a lang key too (`hologram.text-format`).

---

## 📄 **License**

**RelishDeath is proprietary software. All rights reserved.**

### License Types

#### ⏳ Trial Version
- 14-day free trial, requested automatically on first boot — one per device
- Full feature set during the trial

#### ⭐ Premium Version
- Requires a valid license key from [Relish Plugins](https://relishes.studio/?buy=relish-death)
- Pasted into `license-key` in `config.yml`
- Validated on startup and every 30 minutes; license responses are RSA-signed
- Ops are warned in-game during the last 3 days before expiry

For full license terms, see the [LICENSE](https://github.com/iM5LB/relishdeath?tab=License-1-ov-file) file.

---

<div align="center">

**Made with ❤️ by M5LB**

</div>
