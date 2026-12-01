# Languages

All player-facing text lives in `plugins/RelishDeath/lang/<language>.yml` — chat messages, GUI titles and lores, dialog buttons and tooltips, titles/subtitles, and the grave hologram format.

Included languages: `en` (English), `ar` (Arabic — fully translated).

## Switching language

```yaml
# config.yml
language: en
```

Set `language:` to any file present in `plugins/RelishDeath/lang/` and run `/rd reload` (admin) — no restart needed.

## Adding a language

1. Copy `lang/en.yml` to `lang/<code>.yml` (e.g. `es.yml`, `fr.yml`).
2. Translate the **values** — keep the keys identical.
3. Set `language: <code>` in `config.yml` and `/rd reload`.

Missing **keys** fall back to `en`. A file with a YAML parse error also falls back to `en` — check the console for errors after reload.

## What's inside a lang file

| Section | Contents |
|---------|----------|
| `commands.*` | Command replies — list, locate, restore, stash, market, trust, `/rd admin` |
| `death.notification.*` | The death message: title, location, protected summary, action buttons |
| `death.notification.actions.*` | Shared `label` / `hover` / `command` parts — used by **both** the chat message and the native dialog |
| `death.notification.dialog.*` | Dialog-only strings (title/body/close button) |
| `hologram.text-format` | Grave hologram text — MiniMessage with `{countdown}`, `{items}`, `{xp}`, `{cause}`, `{owner}` |
| `market.*`, `queue.*`, `system.*` | Black market, stash queue, and grave lifecycle messages |
| `gui.*`, `backup.*` | Every GUI title, lore line, and empty-state message |
| `notifications.*` | Titles/subtitles for expiry warnings, reminders, respawn |
| `help.*` | The `/rd help` output |

## Formatting

- All strings use [MiniMessage](https://docs.advntr.dev/minimessage/format.html): `<red>`, `<gold>`, `<bold>`, `<click:run_command:'/cmd'>`, `<hover:show_text:'...'>`, `\n` for line breaks.
- Status symbols are part of the strings: `✖` red = failed, `✔` green = success, `⚠` yellow = warning. Keep them when translating.
- Command names (`/rd list`) and placeholders (`{player}`, `{count}`) stay as-is.

## The hologram format

`hologram.text-format` is a lang key — each language can have its own grave hologram format. The legacy `grave-display.text-format` config option still works, but only when customized; it overrides the lang value.

## Arabic note

`ar.yml` is fully translated, but Minecraft **Java Edition's default font has no Arabic glyphs** — text shows as boxes unless players use a resource pack that adds Arabic font support. Bedrock clients render Arabic natively.
