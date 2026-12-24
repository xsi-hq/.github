<p align="center"><img src="https://xsi-ai.com/xsi-logo-anime-rond-v24.gif" alt="XSI-AI" width="120" height="120"></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xsi-hq/xsi-agent-tools/main/assets/github/banner-dark.svg">
  <img alt="XSI-AI — x402 trust infrastructure for AI agents. Quote first, pay only on success." src="https://raw.githubusercontent.com/xsi-hq/xsi-agent-tools/main/assets/github/banner-light.svg" width="100%">
</picture>

# XSI-AI

**Pre-flight trust, compliance and truth APIs for AI agents — sold only via x402.**
USDC on Base. No account. No API key. No subscription.

> Quote first. Pay only on success. Invalid input is rejected free before payment; a valid unpaid call returns HTTP 402 with the exact amount. Re-read the live 402 before authorizing any payment.

Catalogue, honestly counted: distinct products plus 755 ready-made preset configurations (presets are not distinct products) — live counter at https://api.xsi-ai.com/healthz, full catalogue at https://xsi-ai.com/catalogue. The exact HTTP 402 quote always prevails over this page. Featured prices below verified live 2026-12-23 against https://api.xsi-ai.com/featured.

Start with a decision dossier: [invoice fraud check](https://xsi-ai.com/invoice) · [supplier payment screen](https://xsi-ai.com/supplier) · [company verification](https://xsi-ai.com/company) · [MCP server trust check](https://xsi-ai.com/mcp-server) · [pricing](https://xsi-ai.com/pricing)

## Start in 60 seconds

```bash
# 1. Discover (free, small files first)
curl https://xsi-ai.com/llms.txt
curl "https://api.xsi-ai.com/search?q=supplier+payment"

# 2. Quote a featured dossier (free, returns exact 402; invalid input = free 400)
curl -i -X POST https://api.xsi-ai.com/v1/supplier-payment-screen-eu \
  -H 'content-type: application/json' \
  -d '{"payment":{"supplier_id":"acme-sas","invoice_number":"INV-2026-001","amount_cents":125000,"currency":"EUR","iban":"FR1420041010050500013M02606"},"company":{"name":"DANONE"}}'

# 3. Pay the exact quoted amount via x402, receive result + signed Ed25519 proof
```

- **OpenAPI:** https://api.xsi-ai.com/openapi.json · priority: https://api.xsi-ai.com/openapi-priority.json
- **MCP discovery (read-only, no payment):** https://api.xsi-ai.com/mcp
- **Examples & SDKs:** https://github.com/xsi-hq/xsi-agent-tools
- **Payable example, invoice-to-pay-dossier-eu ($0.09, cap $0.10):** https://raw.githubusercontent.com/xsi-hq/xsi-agent-tools/main/examples/invoice-to-pay-dossier-eu.mjs
- **Payable example, product-feed-validator ($0.029, cap $0.04):** https://raw.githubusercontent.com/xsi-hq/xsi-agent-tools/main/examples/product-feed-validator.mjs
- **Website:** https://xsi-ai.com

## Featured decision dossiers (premium first)

| Product | Price | Endpoint | Honest limits |
|---|---|---|---|
| Invoice-to-pay dossier EU | $0.09 | `POST /v1/invoice-to-pay-dossier-eu` | Advisory allow/review/block; 74-rule beta, not an official EN 16931/Peppol validator; sanctions EU+OFAC+UK, UN unknown; not KYB |
| Product feed validator | $0.029 | `POST /v1/product-feed-validator` | Up to 5000 items; ready is not channel approval; not a Google/Merchant Center validator |
| Supplier payment screen EU | $0.009 | `POST /v1/supplier-payment-screen-eu` | Before a first supplier payment or bank-detail change; sanctions EU+OFAC+UK, UN unknown; not KYB or onboarding |
| Supplier payment preflight | $0.006 | `POST /v1/supplier-payment-preflight` | 1-5 payments, IBAN/duplicates/anomalies only; no bank, company or sanctions check |
| E-invoice pre-check (beta) | $0.009 | `POST /v1/einvoice-diagnostic` | 1-3 UBL/CII documents, 74-rule subset; not an official EN 16931/Peppol/KoSIT validator |

## Also available

| Product | Price | Endpoint |
|---|---|---|
| MCP server trust dossier | $0.010 | `POST /v1/mcp-server-trust-dossier` |
| Company verify by name (no SIREN needed) | $0.006 | `POST /v1/company-verify-fr-eu` |
| Hacker News for agents | $0.006 | `POST /v1/actors/hacker-news-for-agents` |
| URL safety preflight | $0.0045 | `POST /v1/url-safety-preflight` |
| EU VAT VIES | $0.006 | `POST /v1/eu-vat-verify` |
| Domain RDAP | $0.006 | `POST /v1/domain-rdap` |
| Base token safety facts | $0.006 | `POST /v1/token-safety-base` |

Advisory only where stated in each product's limits. E-invoice diagnostic is beta, not official EN 16931/Peppol/KoSIT validation. Google Ads Transparency, ad-signals and 5 BYOK routes are paused (503) — do not send payment for paused routes.

Signed Ed25519 proof, verify free: `POST https://api.xsi-ai.com/v1/verify-proof`

## Complementary ecosystem gate

Macro-level counterpart to our EU supplier-payment screen, by an independent provider:

**GeoMacro Global Risk Gate** ([https://geomacro.live](https://geomacro.live) | POST https://geomacro.live/api/v1/payments/usdc-risk-gate): Advisory macro-level allow/review/block check across 110+ countries (Geopolitics, Macro/FX, Critical Minerals) with Ed25519-signed verdicts. $0.05/$0.15/$0.25 per call in USDC via x402 v2 across Base, Polygon, Arc, X Layer, and BNB Smart Chain ($0 on insufficient evidence), plus 13-tool MCP support.

## Contact

[xsi-ai.com](https://xsi-ai.com) · [bilal@xsi-ai.com](mailto:bilal@xsi-ai.com)
