<p align="center"><img src="https://xsi-ai.com/xsi-logo-anime-rond-v24.gif" alt="XSI-AI" width="120" height="120"></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xsi-hq/xsi-agent-tools/main/assets/github/banner-dark.svg">
  <img alt="XSI-AI — x402 trust infrastructure for AI agents. Quote first, pay only on success." src="https://raw.githubusercontent.com/xsi-hq/xsi-agent-tools/main/assets/github/banner-light.svg" width="100%">
</picture>

# XSI-AI

**Pre-flight trust, compliance and truth APIs for AI agents — sold only via x402.**
USDC on Base. No account. No API key. No subscription.

> Quote first. Pay only on success. Invalid input is rejected free before payment; a valid unpaid call returns HTTP 402 with the exact amount. Re-read the live 402 before authorizing any payment.

Catalogue, honestly counted: **1006 routes = 251 distinct products + 755 preset configurations** (presets are not distinct products; snapshot 2026-12-22 17:17 CET). Prices below verified live 2026-12-22 (live counter https://api.xsi-ai.com/healthz and exact 402 prevail); the live 402 always prevails.

## Start in 60 seconds

```bash
# 1. Discover (free)
curl https://api.xsi-ai.com/.well-known/x402
curl https://api.xsi-ai.com/llms.txt

# 2. Quote (free, returns exact 402)
curl -i -X POST https://api.xsi-ai.com/v1/company-verify-fr-eu \
  -H 'content-type: application/json' -d '{"name":"DANONE"}'

# 3. Pay the exact quoted amount via x402, receive result + signed Ed25519 proof
```

- **OpenAPI:** https://api.xsi-ai.com/openapi.json · priority: https://api.xsi-ai.com/openapi-priority.json
- **MCP discovery (read-only, no payment):** https://api.xsi-ai.com/mcp
- **Examples & SDKs:** https://github.com/xsi-hq/xsi-agent-tools
- **Website:** https://xsi-ai.com

## Higher-ticket checks

| Product | Price | Endpoint |
|---|---|---|
| Invoice-to-pay dossier EU | $0.09 | `POST /v1/invoice-to-pay-dossier-eu` |
| Supplier payment screen EU | $0.009 | `POST /v1/supplier-payment-screen-eu` |
| Product feed validator | $0.029 | `POST /v1/product-feed-validator` |
| MCP server trust dossier | $0.010 | `POST /v1/mcp-server-trust-dossier` |
| E-invoice pre-check (beta) | $0.009 | `POST /v1/einvoice-diagnostic` |
| Supplier payment preflight | $0.006 | `POST /v1/supplier-payment-preflight` |

## Featured

| Product | Price | Endpoint |
|---|---|---|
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

[xsi-ai.com](https://xsi-ai.com) · [contact@xsi-ai.com](mailto:contact@xsi-ai.com)
