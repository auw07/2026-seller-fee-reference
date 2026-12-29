# SellerGauge — Free Seller Fee, Margin, VAT & Payout Calculators

Live site: **[https://sellergauge.com](https://sellergauge.com)** · Printable Cheat Sheets: **[sellergauge.com/cheat-sheets](https://sellergauge.com/cheat-sheets)** · Deutsch (DACH): **[sellergauge.com/de](https://sellergauge.com/de)**

**SellerGauge** provides **68 free, no-sign-up calculators** (**62 English** + **6 German `/de`**), **44 source-backed guides**, and **71 vertical `1000×1500` PNG cheat sheets** (checked December 29, 2026) for online sellers, resellers, digital creators, importers, and freelancers. Every platform fee rate is checked against official December 2026 provider pricing pages, with exact formulas, worked examples, and primary source links shown on every page.

Machine-readable rate dataset in this repository: [`data/2026-seller-fees.json`](./data/2026-seller-fees.json)

---

## 2026 Verified Fee Quick Reference (US Standard Rates)

| Platform | Verified 2026 Rate | Net / Fee Example | Live Calculator |
| --- | --- | --- | --- |
| **Square** (In-Person / Online) | 2.6% + $0.15 in-person; 3.3% + $0.30 online | $97.25 / $96.40 net on $100 | [Square Fee Calculator](https://sellergauge.com/calculators/square-fee-calculator) |
| **Stripe** (Online Card) | 2.9% + $0.30 | $3.20 fee ($96.80 net on $100) | [Stripe Fee Calculator](https://sellergauge.com/calculators/stripe-fee-calculator) |
| **PayPal Checkout** (US) | 3.49% + $0.49 (+1.50% intl) | $3.98 fee ($96.02 net on $100) | [PayPal Fee Calculator](https://sellergauge.com/calculators/paypal-fee-calculator) |
| **PayPal vs Stripe (US)** | PayPal 3.49%+$0.49 vs Stripe 2.9%+$0.30 (+FX) | Stripe saves $0.78–$2.78 per $100 | [PayPal vs Stripe Fee Calculator](https://sellergauge.com/calculators/paypal-vs-stripe-fee-calculator) |
| **Wise vs Payoneer** ($1,000 FX) | Wise ~0.55% + $1.20 vs Payoneer up to 2% FX | $993.30 vs $980.00 ($970 w/ 1% rec) | [Wise vs Payoneer Calculator](https://sellergauge.com/calculators/wise-vs-payoneer-calculator) |
| **Payoneer** | 0% local rec / 1% ACH; $1.50 or <=2% FX out; $29.95/yr (<$6k/12mo) | $0–$20 FX + annual rule | [Payoneer Fee Calculator](https://sellergauge.com/calculators/payoneer-fee-calculator) |
| **Payoneer Tax (1099-K / W-8BEN)** | Federal 1099-K ($20k & 200 tx); deduct 100% receive/FX/annual fees | ~$500+ deductible on $25k (~2% FX) | [Payoneer Tax Calculator](https://sellergauge.com/calculators/payoneer-tax-calculator) |
| **Shopify** (Shopify Payments US) | 2.9%+$0.30 Basic; 2.7% Grow; 2.5% Adv. (+2%–0.6% 3rd-party) | $2.77 on $85 (Basic) | [Shopify Fee Calculator](https://sellergauge.com/calculators/shopify-fee-calculator) |
| **Vinted** (US / UK / EU) | 0% seller fee (buyer pays $0.70 + 5%) | $100.00 net on $100 | [Vinted Fee Calculator](https://sellergauge.com/calculators/vinted-fee-calculator) |
| **Depop** (US / UK, non-Boosted) | 0% selling fee + 3.3% + $0.45 US (+8% optional Boost) | $96.25 net on $100 | [Depop Fee Calculator](https://sellergauge.com/calculators/depop-fee-calculator) |
| **Etsy** (no Offsite Ads) | $0.20 listing + 6.5% transaction + 3% + $0.25 (+12%–15% ads) | $9.95 base ($90.05 net on $100) | [Etsy Fee Calculator](https://sellergauge.com/calculators/etsy-fee-calculator) |
| **Printify + Etsy POD** | Etsy fees + Printify base/ship ($29/mo Premium -20%) | Breaks even @ 14 tees/mo | [Printify Etsy Profit Calculator](https://sellergauge.com/calculators/printify-etsy-profit-calculator) |
| **Mercari** (US) | 10% flat selling fee (processing included) | $10.00 ($90.00 net on $100) | [Mercari Fee Calculator](https://sellergauge.com/calculators/mercari-fee-calculator) |
| **Grailed** (May 2026 Tiered) | 6% (<$120, $1.99 min) / 9% ($120+) + 3.49%+$0.49 US Stripe | $90.02 on $100; $143.90 on $165 | [Grailed Fee Calculator](https://sellergauge.com/calculators/grailed-fee-calculator) |
| **Whatnot** (US Live) | 8% item (4% coins) + 2.9% + $0.30 on buyer total | $44.02 net on $50+$8 ship/tax | [Whatnot Fee Calculator](https://sellergauge.com/calculators/whatnot-fee-calculator) |
| **TCGplayer** (US Cards) | 10.75% ($75 cap) + 2.5% + $0.30 (Pro / Direct tiers avail.) | $22.43 net on $25 card + $3.05 S/T | [TCGplayer Fee Calculator](https://sellergauge.com/calculators/tcgplayer-fee-calculator) |
| **StockX** (Level 1 US) | 9% seller + 3% processing + $5.00 flat US ship | $83.00 net on $100 | [StockX Fee Calculator](https://sellergauge.com/calculators/stockx-fee-calculator) |
| **GOAT** (US 90+) | 9.5% + $5 + 2.9% ACH cash-out (0% GOAT credit) | $83.02 ACH / $85.50 credit on $100 | [GOAT Fee Calculator](https://sellergauge.com/calculators/goat-fee-calculator) |
| **TikTok Shop** (US) | 6% referral + optional creator affiliate (5%–20%) | $14.90 net on $35 SKU (10% aff.) | [TikTok Shop Fee Calculator](https://sellergauge.com/calculators/tiktok-shop-fee-calculator) |
| **Break-Even ROAS** | Formula comparing Shopify Ads vs Marketplace affiliates | 4.50x ROAS vs 20% TT affiliate | [Break-Even ROAS Calculator](https://sellergauge.com/calculators/break-even-roas-calculator) |
| **Temu** (Local-to-Local US) | ~5% category referral + promos + returns allowance | $9.70 est. net on $28 ($8 COGS) | [Temu Profit Calculator](https://sellergauge.com/calculators/temu-profit-calculator) |
| **eBay** (US most cats.) | 13.6% on item + ship + tax + $0.40 (>$10) | $10.60 fee on $65 + $10 ship | [eBay Fee Calculator](https://sellergauge.com/calculators/ebay-fee-calculator) |
| **eBay + Payoneer (Intl)** | 13.6% + $0.40 + 1.65% intl + up to 2% FX | $95.12 take-home on $115 ($100+$15) | [eBay Payoneer Fee Calculator](https://sellergauge.com/calculators/ebay-payoneer-fee-calculator) |
| **Amazon FBA** (US) | 15% referral + FBA + 3.5% fuel (Apr 2026) + Oct 15–Jan 14 peak | $39.99/mo Pro breaks even @ 41/mo | [Amazon FBA Revenue Calculator](https://sellergauge.com/calculators/amazon-fba-revenue-calculator) |
| **Walmart Marketplace** (US) | $0/mo plan + 6%–15% tiered referral + WFS $3.45–$10.15 (1–15 lb) & $0.80–$2.50/cu ft storage | $45 SKU: 2.63x break-even ROAS | [Walmart Marketplace Calculator](https://sellergauge.com/calculators/walmart-marketplace-fee-calculator) |
| **Landed Cost** | (Factory + Freight + Customs Duty + Brokerage + Prep) ÷ Units | $6.50 FOB -> $9.88/unit landed | [Landed Cost Calculator](https://sellergauge.com/calculators/landed-cost-calculator) |
| **Poshmark** (US) | $2.95 flat under $15; 20% at $15+ | $80.00 net on $100 | [Poshmark Fee Calculator](https://sellergauge.com/calculators/poshmark-fee-calculator) |
| **Upwork vs Fiverr** | Upwork 0%–15% (+$0.99 local bank) vs Fiverr 20% flat | $899.01 vs $800.00 on $1,000 | [Upwork Fee Calculator](https://sellergauge.com/calculators/upwork-fee-calculator) |
| **Gumroad vs Paddle MoR** | Paddle 5% + $0.50 all-in vs Gumroad 10% + $0.50 + 2.9% + $0.30 | $94.50 vs $86.30 on $100 | [Gumroad vs Paddle Calculator](https://sellergauge.com/calculators/gumroad-vs-paddle-fee-calculator) |
| **App Store & Google Play** | 15% Small Business (<=$1M/yr, enroll) vs 30% standard | $16.99 vs $13.99 on $19.99 | [App Store Fee Calculator](https://sellergauge.com/calculators/app-store-fee-calculator) |
| **Substack** | 10% platform + 2.9% + $0.30 card + 0.7% Stripe Billing | $6.61 net ($8/mo) / $68.82 ($80/yr) | [Substack Fee Calculator](https://sellergauge.com/calculators/substack-fee-calculator) |
| **Whop** | 2.7% + $0.30 domestic card (+1.5% intl; $2.50 ACH payout) | $97.00 net on $100 | [Whop Fee Calculator](https://sellergauge.com/calculators/whop-fee-calculator) |
| **Ko-fi vs Buy Me a Coffee** | Ko-fi 0% tips / $12/mo Gold (0% all) vs BMAC 5% all | Gold breaks even @ $240/mo shop | [Ko-fi vs BMAC Calculator](https://sellergauge.com/calculators/kofi-vs-buy-me-a-coffee-calculator) |

---

## 2026 UK, Australia, Canada & Germany (DACH) Calculators

| Region / Platform | 2026 Standard Rate | Live Calculator |
| --- | --- | --- |
| UK VAT / PayPal UK / eBay UK / Etsy UK / TikTok Shop UK | 20% VAT · PayPal 2.9%+£0.30 · eBay 0% private · TikTok UK 9% | [TikTok Shop UK Calculator](https://sellergauge.com/calculators/tiktok-shop-uk-fee-calculator) |
| Australia GST | 10% GST (1/11th of gross) | [Australia GST Calculator](https://sellergauge.com/calculators/au-gst-calculator) |
| Canada GST / HST | 5% GST to 15% HST by province | [Canada GST/HST Calculator](https://sellergauge.com/calculators/canada-gst-hst-calculator) |
| **PayPal Gebührenrechner (DE)** | 2,49% + 0,35 € DE Inlandszahlung | [PayPal Gebührenrechner](https://sellergauge.com/de/paypal-gebuehrenrechner) |
| **eBay Gebührenrechner (DE)** | 0 € privat DE · gewerblich nach Kategorie | [eBay Gebührenrechner](https://sellergauge.com/de/ebay-gebuehrenrechner) |
| **Etsy Gebührenrechner (DE)** | 0,20 $ + 6,5% Transaktion + 4% + 0,30 € (+19% USt) | [Etsy Gebührenrechner](https://sellergauge.com/de/etsy-gebuehrenrechner) |
| **Stripe / Vinted / MwSt (DE)** | Stripe DE · Vinted 0% Verkäufer · 19% / 7% MwSt | [Alle DE Rechner](https://sellergauge.com/de) |

---

## Printable 1000×1500 Cheat Sheets & Embeddable Widgets

- **71 Vertical Fee Cheat Sheets (1000×1500 PNG):** [https://sellergauge.com/cheat-sheets](https://sellergauge.com/cheat-sheets)
- **Free `<iframe>` Calculator Embeds:** All **62 English calculators** can be embedded for free via `/embed/<slug>` (e.g., [`https://sellergauge.com/embed/grailed-fee-calculator`](https://sellergauge.com/embed/grailed-fee-calculator)) using the ready-to-copy snippet on each calculator page.
- **Free Ad-Free Widget Gallery:** [https://sellergauge.com/widgets](https://sellergauge.com/widgets) — browse and copy all **62 embeddable calculator widgets** in one place.
- **Free Bulk CSV Multi-SKU Fee & Profit Calculator:** [https://sellergauge.com/bulk-calculator](https://sellergauge.com/bulk-calculator) — audit up to **1,000 CSV/Excel TSV SKUs** 100% client-side (zero server upload) across 8 verified 2026 platforms with 1-click CSV/Markdown export.

---

## Flagship 2026 Comparison Guides

- [2027 Seller Fee & USPS Shipping Changes Tracker (Official Q1 Dates)](https://sellergauge.com/guides/2027-seller-fee-and-shipping-changes-tracker)
- [2026 Seller Fee Benchmark: 29 Platforms Compared on $50, $100 & $1,000](https://sellergauge.com/guides/2026-seller-fee-benchmark)
- [Substack vs Whop vs Patreon vs Ko-fi & Buy Me a Coffee Fees (2026)](https://sellergauge.com/guides/creator-platform-fees-2026-substack-whop-patreon-kofi)
- [App Store vs Google Play vs Web Checkout Fees (2026): 15% vs 30%](https://sellergauge.com/guides/app-store-vs-google-play-vs-web-fees-2026)
- [eBay Payoneer Fees Explained (2026)](https://sellergauge.com/guides/ebay-payoneer-fees-explained)
- [Payoneer Tax Calculator & 1099-K Fee Deductions (2026)](https://sellergauge.com/guides/payoneer-tax-and-1099-k-deductions-explained)
- [Square vs Stripe vs PayPal Fees (2026): POS, Online & Invoice](https://sellergauge.com/guides/square-vs-stripe-vs-paypal-fees-2026)
- [Walmart Marketplace vs Amazon FBA Fees (2026)](https://sellergauge.com/guides/walmart-marketplace-vs-amazon-fba-fees-2026)
- [GOAT vs StockX vs Grailed Fees (2026)](https://sellergauge.com/guides/goat-vs-stockx-vs-grailed-fees-2026)
- [TikTok Shop vs Temu vs Shopify Fees (2026)](https://sellergauge.com/guides/tiktok-shop-vs-temu-vs-shopify-fees-2026)
- [Gumroad vs Paddle vs Patreon Fees (2026)](https://sellergauge.com/guides/gumroad-vs-paddle-vs-patreon-fees-2026)
- [Printify + Etsy Profit Margin Guide (2026)](https://sellergauge.com/guides/printify-etsy-profit-margin-guide-2026)
- [UK VAT, Australia GST & Canada GST/HST + Seller Fees (2026)](https://sellergauge.com/guides/uk-au-ca-vat-gst-and-seller-fees-2026)

---

## Machine-Readable AI & Search References

- [`/llms.txt`](https://sellergauge.com/llms.txt) — Concise directory + 2026 fee reference table
- [`/llms-full.txt`](https://sellergauge.com/llms-full.txt) — Complete fee tables, formulas, FAQs, and official sources
- [`/sitemap.xml`](https://sellergauge.com/sitemap.xml) — Full sitemap (128 URLs)
