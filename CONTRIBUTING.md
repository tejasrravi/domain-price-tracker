# Contributing

Corrections and new snapshots are welcome.

## Adding a price

1. Read the price from the registrar's own pricing page — not a comparison site.
2. Add a row to the relevant CSV in `data/`.
3. Set `checked` to today's date in `YYYY-MM-DD`.
4. Set `source` to the registrar's domain.
5. Open a pull request.

## Rules

- **No promotional pricing.** First-year coupons, transfer specials and
  logged-in discounts are excluded. This tracks the regular retail price.
- **No row without a source.** A price with no `source` will be rejected.
- **No affiliate or referral links.** This repository earns nothing from
  registrars and should stay that way.
- **Note disagreements.** If a comparison site says something different, record
  the registrar's own figure and mention the discrepancy in your PR.

## Adding a TLD

Open an issue first. Each TLD needs at least five registrars to be useful, and
some registries have term rules worth documenting (`.ai` requires two years).
