successfully downloaded text file (SHA: 411c4574fbee855b742c4bcb296c0e7f7db76640)
<p align="center"><img src="https://xsi-ai.com/xsi-logo-anime-rond-v24.gif" alt="XSI-AI" width="120" height="120"></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xsi-hq/xsi-agent-tools/main/assets/github/banner-dark.svg">
  <img alt="XSI-AI — x402 trust infrastructure for AI agents. Quote first, pay only on success." src="https://raw.githubusercontent.com/xsi-hq/xsi-agent-tools/main/assets/github/banner-light.svg" width="100%">
</picture>

# XSI-AI

**Pre-flight trust, compliance and truth APIs for AI agents — sold only via x402.**
USDC on Base. No account. No API key. No subscription.

> Quote first. Pay only on success. Invalid input is rejected free before payment; a valid unpaid call returns HTTP 402 with the exact amount. Re-read the live 402 before authorizing any payment.

Catalogue, honestly counted: 1590 routes = 860 distinct products + 730 export-QA preset routes (presets are not distinct products) — live counter at https://api.xsi-ai.com/healthz, full catalogue at https://xsi-ai.com/catalogue. The exact HTTP 402 quote always prevails over this page. Featured prices below verified live 2026-12-28 against https://api.xsi-ai.com/featured.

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
- **Payable example, product-feed-validator ($0.010, cap $0.04):** https://raw.githubusercontent.com/xsi-hq/xsi-agent-tools/main/examples/product-feed-validator.mjs
- **Website:** https://xsi-ai.com

## Featured decision dossiers (premium first)

| Product | Price | Endpoint | Honest limits |
|---|---|---|---|
| Career Site Jobs API | $0.009 | `POST /v1/actors/ats-jobs-api` | 413,109 open jobs / 18,001 active career sites counted 2026-12-27 08:44 CET, partial index; full search + only-new on Apify $1.50/1,000 until 2027-01-09; free 10-job sample https://jobs-index.xsi-ai.com/free-search?q=engineer&country=BE |
| Invoice-to-pay dossier EU | $0.09 | `POST /v1/invoice-to-pay-dossier-eu` | Advisory allow/review/block; 74-rule beta, not an official EN 16931/Peppol validator; sanctions EU+OFAC+UK, UN unknown; not KYB |
| Product feed validator | $0.010 | `POST /v1/product-feed-validator` | Up to 5000 items; ready is not channel approval; not a Google/Merchant Center validator |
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


## Paid Apify Actors and GitHub Actions

These Actors are paid on Apify, pay per event. A buyer without a Base USDC wallet can run them from GitHub Actions with their own Apify token.

Apify profile: https://apify.com/xsi
Public site: https://xsi-ai.com

Public catalog of the paid Apify Actors and their GitHub Actions: https://github.com/xsi-hq/paid-apify-catalog
Public catalog page: https://xsi-hq.github.io/paid-apify-catalog/

- [pdf-to-markdown-action](https://github.com/xsi-hq/pdf-to-markdown-action) runs [xsi/pdf-to-markdown](https://apify.com/xsi/pdf-to-markdown). The buyer uses their own Apify token and pays on Apify.
- [sitemap-url-extractor-action](https://github.com/xsi-hq/sitemap-url-extractor-action) runs [xsi/sitemap-url-extractor](https://apify.com/xsi/sitemap-url-extractor). The buyer uses their own Apify token and pays on Apify.
- [ats-jobs-api-action](https://github.com/xsi-hq/ats-jobs-api-action) runs [xsi/ats-jobs-api](https://apify.com/xsi/ats-jobs-api). The buyer uses their own Apify token and pays on Apify. Career-site jobs search: 413,109 open jobs / 18,001 active career sites, 9 ATS platforms (counted 27 Dec 2026 08:44 CET), $1.50/1,000 jobs returned (price test until 9 Jan 2027), only-new alerts.
- [tech-stack-detector-action](https://github.com/xsi-hq/tech-stack-detector-action) runs [xsi/tech-stack-detector](https://apify.com/xsi/tech-stack-detector). The buyer uses their own Apify token and pays on Apify.
- [domain-rdap-checker-action](https://github.com/xsi-hq/domain-rdap-checker-action) runs [xsi/domain-rdap-checker](https://apify.com/xsi/domain-rdap-checker). The buyer uses their own Apify token and pays on Apify.
- [website-brand-kit-action](https://github.com/xsi-hq/website-brand-kit-action) runs [xsi/website-brand-kit](https://apify.com/xsi/website-brand-kit). The buyer uses their own Apify token and pays on Apify.
- [saas-pricing-page-extractor-action](https://github.com/xsi-hq/saas-pricing-page-extractor-action) runs [xsi/saas-pricing-page-extractor](https://apify.com/xsi/saas-pricing-page-extractor). The buyer uses their own Apify token and pays on Apify.
- [official-company-registries-action](https://github.com/xsi-hq/official-company-registries-action) runs [xsi/official-company-registries](https://apify.com/xsi/official-company-registries). The buyer uses their own Apify token and pays on Apify.
- [agent-readiness-audit-action](https://github.com/xsi-hq/agent-readiness-audit-action) runs [xsi/agent-readiness-audit](https://apify.com/xsi/agent-readiness-audit). The buyer uses their own Apify token and pays on Apify.
- [web-bot-auth-identity-monitor-action](https://github.com/xsi-hq/web-bot-auth-identity-monitor-action) runs [xsi/web-bot-auth-identity-monitor](https://apify.com/xsi/web-bot-auth-identity-monitor). The buyer uses their own Apify token and pays on Apify.
- [mcp-remote-conformance-interop-qa-action](https://github.com/xsi-hq/mcp-remote-conformance-interop-qa-action) runs [xsi/mcp-remote-conformance-interop-qa](https://apify.com/xsi/mcp-remote-conformance-interop-qa). The buyer uses their own Apify token and pays on Apify.
- [erc8004-agent-registration-validator-action](https://github.com/xsi-hq/erc8004-agent-registration-validator-action) runs [xsi/erc8004-agent-registration-validator](https://apify.com/xsi/erc8004-agent-registration-validator). The buyer uses their own Apify token and pays on Apify.
- [agents-md-validator-action](https://github.com/xsi-hq/agents-md-validator-action) runs [xsi/agents-md-validator](https://apify.com/xsi/agents-md-validator). The buyer uses their own Apify token and pays on Apify.
- [agent-skills-discovery-action](https://github.com/xsi-hq/agent-skills-discovery-action) runs [xsi/agent-skills-discovery](https://apify.com/xsi/agent-skills-discovery). The buyer uses their own Apify token and pays on Apify.
- [mcp-server-card-validator-action](https://github.com/xsi-hq/mcp-server-card-validator-action) runs [xsi/mcp-server-card-validator](https://apify.com/xsi/mcp-server-card-validator). The buyer uses their own Apify token and pays on Apify.
- [oauth-protected-resource-validator-action](https://github.com/xsi-hq/oauth-protected-resource-validator-action) runs [xsi/oauth-protected-resource-validator](https://apify.com/xsi/oauth-protected-resource-validator). The buyer uses their own Apify token and pays on Apify.
- [c2pa-ai-disclosure-validator-action](https://github.com/xsi-hq/c2pa-ai-disclosure-validator-action) runs [xsi/c2pa-ai-disclosure-validator](https://apify.com/xsi/c2pa-ai-disclosure-validator). The buyer uses their own Apify token and pays on Apify.
- [x402-payment-requirements-verifier-action](https://github.com/xsi-hq/x402-payment-requirements-verifier-action) runs [xsi/x402-payment-requirements-verifier](https://apify.com/xsi/x402-payment-requirements-verifier). The buyer uses their own Apify token and pays on Apify.
- [agent-tool-schema-linter-action](https://github.com/xsi-hq/agent-tool-schema-linter-action) runs [xsi/agent-tool-schema-linter](https://apify.com/xsi/agent-tool-schema-linter). The buyer uses their own Apify token and pays on Apify.
- [mcp-tool-change-monitor-action](https://github.com/xsi-hq/mcp-tool-change-monitor-action) runs [xsi/mcp-tool-change-monitor](https://apify.com/xsi/mcp-tool-change-monitor). The buyer uses their own Apify token and pays on Apify.
- [openapi-spec-finder-diff-action](https://github.com/xsi-hq/openapi-spec-finder-diff-action) runs [xsi/openapi-spec-finder-diff](https://apify.com/xsi/openapi-spec-finder-diff). The buyer uses their own Apify token and pays on Apify.
- [federal-register-ecfr-for-agents-action](https://github.com/xsi-hq/federal-register-ecfr-for-agents-action) runs [xsi/federal-register-ecfr-for-agents](https://apify.com/xsi/federal-register-ecfr-for-agents). The buyer uses their own Apify token and pays on Apify.

## Contact

[xsi-ai.com](https://xsi-ai.com) · [bilal@xsi-ai.com](mailto:bilal@xsi-ai.com)
