# Stash

The stash holds overflow items when a player claims a grave but their inventory doesn't have enough free slots.

![Stash GUI](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/PlayerStash.png)

![Taking items from a stash package](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/PlayerStashItemsTake.gif)

## How It Works

- Items are never overwritten in the player's inventory.
- Overflow is saved as **packages** tied to the source grave.
- Players open their stash with `/rd stash` — the GUI uses the shared bordered layout (glass frame, 21 slots per page) with working pagination inside each package.
- A **Take All** button claims a whole package at once; anything that doesn't fit stays stored.
- `/rd stash` opens even when empty, showing the standard "Stash is empty" state like the other GUIs.
- If the inventory is still full when claiming from stash, items remain in the package until there is space.

## Expiration

Stash packages expire after a configured time and are removed:

```yaml
stash:
  expiration-hours: 24
```

Set to `-1` to keep packages indefinitely.

## Notifications

Players are notified when they have queued items in their stash:

```yaml
notifications:
  queued-items-notification: true
```

## Admin Notes

- Admins can view how many stash items a player has with `/rd admin info <player>`.
- Restoring a death backup via `/rd admin restore <player>` also sends overflow to the player's stash if their inventory is full.
