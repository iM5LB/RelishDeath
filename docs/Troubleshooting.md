# Troubleshooting

## PacketEvents warning on startup

Not an error — RelishDeath soft-depends on PacketEvents. Without it, particle guidance uses vanilla `Player#spawnParticle` automatically. Install PacketEvents only for the enhanced effects (it does not support Folia).

## Death dialog doesn't open

- Dialogs need a **1.21.9+ client** and **ViaVersion** installed. Without ViaVersion everyone gets the chat message instead — that's the intended fallback.
- Force the style with `notifications.death-message-mode` in `config.yml`: `auto` (default), `chat`, or `dialog`.
- If a dialog "just closes" or errors, check console for `[RelishDeath] ... generated an exception` and report it.

## "Inventory full" when taking stash items

- The stash GUI is paginated — items beyond the first page are under the **next page** arrow inside the package.
- A genuinely full inventory keeps items stored; the message is accurate. Free a slot and take again.
- Stash is **in-memory only** — on shutdown queued items are moved to admin backups (`/rd saves`), so `/rd stash` is empty after a restart by design.

## License / premium features not working

- Check `license-key` in `config.yml` is set and `/rd license` shows the expected status.
- Free features (graves, holograms, particles, backups) always work — premium commands show an upgrade message instead of failing.
- License expiry warnings go to console and online ops during the last 3 days.

## `/rd admin` says "unknown command"

Fixed in 1.0.6 — if you see this, you're running an older jar. Update to `RelishDeath-1.0.6.jar`.

## Arabic text shows as boxes

`lang/ar.yml` is translated, but Minecraft Java's default font has no Arabic glyphs. Players need a resource pack with Arabic font support (common on Arabic servers). Bedrock renders Arabic natively.

## Config not updating after plugin update

The config updater runs on every startup — it fills missing keys and backs up the old file automatically. If a key seems ignored, check for a YAML indentation error in `config.yml`; the file may have failed to parse.

## Language file not applying

- `language:` in `config.yml` must match the filename without `.yml` (e.g. `es` → `lang/es.yml`).
- Invalid YAML falls back to `en` — check console for parse errors after `/rd reload`.
- Missing keys fall back to `en` individually.

## Graves not appearing

- Confirm the player has `relishdeath.use` (default: `true`).
- `graves.max-per-player` may be reached — restore or wait for a grave to expire.
- On Folia, void-death graves can rarely fall back to vanilla handling if the safe-location probe crosses a region boundary.
