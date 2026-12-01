# Black Market (Premium)

When a grave expires, its contents can be listed on the black market for other players to purchase.

![Black Market](https://github.com/iM5LB/relishdeath/raw/main/docs/assets/BlackMarketMain.png)

## Configuration

```yaml
graves:
  on-expire: black-market

economy:
  enabled: true
  marketplace-enabled: true
  transfer-payment-to-owner: true   # original owner receives the sale proceeds
  marketplace-fee-percent: 10.0     # % fee taken from each transaction
  value-cache-ttl-minutes: 5

  black-market:
    enabled: true
    expiration-hours: -1            # -1 = listings stay until purchased
```

## How It Works

1. A player's grave expires (timer runs out).
2. The grave's items are listed on the black market automatically.
3. Any player with `relishdeath.marketplace.buy` can open the market with `/rd blackmarket`, `/blackmarket`, or `/bm` and purchase the listing.
4. The buyer receives the full contents. If their inventory is full, overflow goes to their stash.
5. If `transfer-payment-to-owner` is `true`, the payment (minus the fee) is sent to the original grave owner.

Prices are displayed using the economy provider's own formatting — with RelishEconomy that means the configured currency symbol and compact values (e.g. `$1.5K`).

## Fallback Behaviour

If the black market is unavailable (economy plugin not found, or free tier), the expire action falls back in order:
1. `black-market` → `stash` → `drop`

## Permissions

| Permission | Description | Default |
|---|---|---|
| `relishdeath.marketplace.buy` | Browse and buy from the black market | `true` |
