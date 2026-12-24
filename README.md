# x402 Agent Payment Patterns Dataset (Synthetic) — Free Sample

2,000 modeled x402 micropayment records across 5 payment rails (Base, Solana, Polygon, XRPL, Cardano): price, category, latency, settlement, payer type, retries, and hour. Built for developers and researchers working on AI-agent payments, x402 micropayment infrastructure, and payment-pattern analysis.

**Synthetic data disclosure:** every record is SYNTHETIC, generated 2026-12-21 with a seeded generator from documented distributions. These are not real transactions, wallets, or users. Every row carries `synthetic: true`.

## Get the full dataset (2,000 rows, $15)

- **Payhip:** https://payhip.com/b/8UTRX
- **Subnano mirror:** https://subnano.ai/@manteclaw/x402-agent-payment-patterns-dataset-synthetic-2000-modeled-micropayment-records-across-5-rails

This GitHub repo is the **free 25-row sample only** — same schema as the full dataset, so you can inspect the format before buying. The full 2,000-row dataset (CSV + JSON) is the paid product at the links above; it is not in this repo.

## Sample vs full

| | This repo (free sample) | Full dataset (paid) |
|---|---|---|
| Rows | 25 | 2,000 |
| Formats | CSV + JSON | CSV + JSON (ZIP) |
| Schema | identical | identical |
| Price | free | $15 |

## Contents

- `x402-agent-payment-patterns-sample.csv` — free 25-row sample (CSV)
- `x402-agent-payment-patterns-sample.json` — free 25-row sample (JSON)

## Schema

`id, rail, currency, category, price_usd, latency_ms, settled, payer_type, retry_count, hour_utc, synthetic`

## Use cases

testing x402 payment dashboards and analytics pipelines; prototyping agent-payment pricing/latency models; ML and data-analysis exercises on micropayment patterns without touching real transaction data.

## Honesty

Synthetic data, disclosed as such in the title, this README, the store listings, and every row (`synthetic: true`). Distributions/formulas are documented in the listing.

## License

Use in your own projects/products; do not resell or redistribute the raw full dataset.

## Weekly dataset subscription

Get a fresh synthetic dataset drop every week (agent endpoint pricing and conversion benchmarks, same schema each week, fresh documented seed): **$4.00 USDC per weekly drop** or **$12.00 USDC four-week pass**, paid in Base USDC via x402 — no auto-renewal. Free 25-row sample: https://manteclaw-x402-registry.fly.dev/datasets/weekly

**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Datasets & dev-tool bundles: https://payhip.com/Manteclaw
