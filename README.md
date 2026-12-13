# Domain Price Tracker

A dated snapshot of what domain names actually cost — registration, renewal and
transfer — across 19 registrars. Because the number on the pricing page is rarely
the number you pay.

**Last snapshot: 4 December 2026.** Prices change; always confirm at the registrar's
own checkout before you buy.

---

## Why this exists

Three things are consistently hidden from domain buyers:

**1. The `.ai` registry sells in two-year blocks only.**
Anguilla, which runs `.ai`, does not permit a one-year registration, renewal or
transfer. Every `.ai` transaction covers a minimum of two years, up to ten. So a
name quoted at `$85.60/year` is `$171.20` at checkout.

**2. Renewal is often far above the first-year price.**
Across the 19 registrars below, `.ai` renewal ranges from **$79.98** to **$299.98**
a year — a 3.75× spread for the same domain, same registry, same two-year rule.

**3. Cheap registrars are not always cheap after year one.**
GoDaddy lists `$159.98` and renews at `$119.99`. Network Solutions lists `$159.98`
and renews at `$299.98`. Cloudflare lists `$160.00` and renews at `$80.00`.
Reading only the first column tells you the wrong story.

---

## `.ai` prices — 19 registrars, 4 December 2026

| Registrar | Per year | Renewal | Transfer | 2 yrs total |
|---|---|---|---|---|
| OVHcloud | $77.39 | $130.79 | — | $208.18 |
| Spaceship | $79.98 | $79.98 | $79.98 | $239.94 |
| IONOS | $80.00 | $120.00 | $120.00 | $320.00 |
| Porkbun | $82.70 | $82.70 | $165.09 | $248.10 |
| Squarespace Domains | $85.00 | $85.00 | — | $255.00 |
| **Dynadot** | **$85.60** | **$85.60** | **$171.20** | **$256.80** |
| Namecheap | $89.98 | $114.98 | $99.98 | $319.94 |
| Hostinger | $89.99 | $109.99 | $90.00 | $199.98 |
| NameSilo | $99.99 | $99.99 | — | — |
| ClouDNS | $109.99 | $109.99 | — | — |
| Hover | $114.99 | $114.99 | — | — |
| iwantmyname | $125.40 | $152.75 | — | — |
| DomainDiscount24 | $131.65 | $136.53 | — | — |
| AWS Route 53 | $137.00 | $137.00 | — | — |
| GoDaddy | $159.98 | $119.99 | $159.99 | $279.97 |
| Network Solutions | $159.98 | $299.98 | — | — |
| Cloudflare Registrar | $160.00 | $80.00 | — | — |
| one.com | $176.99 | $176.99 | — | — |
| Gandi | $224.12 | $179.76 | — | — |

- Median registration: **$109.99/year**
- Cheapest registration: **$77.39** (OVHcloud) — but it renews at $130.79
- Cheapest *flat* price: **Spaceship $79.98**, Porkbun $82.70, Dynadot $85.60
- Widest renewal gap: **Network Solutions**, $159.98 → $299.98

Raw data: [`data/ai-prices-2026-12.csv`](data/ai-prices-2026-12.csv)

---

## What this does not cover

- **Promotions.** First-year coupons and transfer specials are excluded. Only
  published regular prices are recorded.
- **Taxes.** VAT, GST and ICANN fees are not included; they vary by country.
- **Availability.** A cheap price on an unavailable name is worth nothing.
- **Every TLD.** This snapshot is `.ai`-focused because `.ai` has the most
  misleading pricing. `.com`, `.in`, `.io` and `.co` are stubs in
  [`data/first-year-prices-2026-12.csv`](data/first-year-prices-2026-12.csv).

---

## Method

Prices were read from each registrar's own pricing page or public price feed on
**4 December 2026**, cross-checked against two independent comparison sites.
Where sources disagreed, the registrar's own page was treated as authoritative
and the discrepancy is noted in the `source` column.

No affiliate links, no referral codes, no sponsored placements. If a registrar
offers a lower price to logged-in or bulk customers, that price is not recorded
here — this is the price a new retail customer sees.

---

## Contributing

Corrections are welcome and will be merged with the date you checked them.

1. Open an issue with the registrar, the price you saw and a link or screenshot
2. Or open a PR adding a row to the relevant CSV with today's date in `checked`

Please do not add promotional pricing, and do not add a row without a source.

---

## Maintained by

Compiled by [Ravi Ramaiah](https://www.linkedin.com/in/ravi-ramaiah-b63622a5),
who runs [zrobo.in](https://zrobo.in) — a domain name generator and a small
portfolio of premium names for sale. The prices here are collected for buyers,
not to promote the shop.

Licence: [CC0 1.0](LICENSE) — public domain. Copy it, fork it, use it.
