# XSI-AI

**Pay-per-call data and verification APIs for AI agents, sold only via x402** (USDC on Base, no account, no API key, no subscription). Invalid input is rejected free (400) before payment, except a malformed e-invoice XML, which returns a charged rejected diagnostic; an unpaid valid POST returns HTTP 402 with exact payment requirements and is never charged. Re-read the live 402 before authorizing any payment.

Catalogue, honestly counted: **832 routes = 77 distinct products + 755 preset configurations** (presets are not distinct products).

## For agents: start here

- Discovery: https://api.xsi-ai.com/.well-known/x402
- OpenAPI index https://api.xsi-ai.com/openapi.json (45,174 bytes at live verification on 2026-12-21) with per-group specs, all HTTP 200 on 2026-12-21: https://api.xsi-ai.com/openapi.json?group=compliance (13 products) · https://api.xsi-ai.com/openapi.json?group=security (11) · https://api.xsi-ai.com/openapi.json?group=agents (20) · https://api.xsi-ai.com/openapi.json?group=content (14) · https://api.xsi-ai.com/openapi.json?group=enrichment (19) · https://api.xsi-ai.com/openapi.json?group=presets (755 presets) · https://api.xsi-ai.com/openapi.json?group=featured (5) · https://api.xsi-ai.com/openapi.json?group=priority (16) · https://api.xsi-ai.com/openapi.json?group=all (full 832-route spec; prefer per-group specs). Priority shortcut: https://api.xsi-ai.com/openapi-priority.json
- llms.txt: https://xsi-ai.com/llms.txt
- MCP: https://api.xsi-ai.com/mcp — 8 read-only tools: `list_xsi_tools` (`group=all` returns all 77 products, total 77, page/cursor pagination), 5 family tools (compliance 13, security 11, agents 20, content 14, enrichment 19 = 77 products), a presets tool (755 preset configurations) and `estimate_xsi_cost`; no MCP tool executes a product or takes payment
- Copy-paste configs: https://github.com/xsi-hq/xsi-agent-tools/tree/main/examples/x402
- Website: https://xsi-ai.com

## Higher-ticket checks (x402, prices verified live 2026-12-21)

| Product | Price | Endpoint | Limits |
|---|---|---|---|
| Invoice-to-pay dossier EU — 64-rule beta diagnostic plus supplier/IBAN/company/sanctions gate before paying an EU supplier invoice | $0.09 | `POST https://api.xsi-ai.com/v1/invoice-to-pay-dossier-eu` | Advisory only: not KYB, onboarding, payment authorization or an official EN 16931/Peppol/KoSIT validator; UN sanctions unknown; allow only when the IBAN matches a buyer-supplied expected IBAN |
| Supplier payment screen EU — company, IBAN and EU/OFAC/UK sanctions alignment | $0.059 | `POST https://api.xsi-ai.com/v1/supplier-payment-screen-eu` | Advisory only: not KYB or payment authorization; UN sanctions, IBAN holder name and UBOs unknown |
| Product feed validator — up to 5,000 JSON items per call | $0.03 | `POST https://api.xsi-ai.com/v1/product-feed-validator` | JSON only, no feed_text/feed_url input; "ready" is not channel approval; landing pages are not verified; prices are never auto-changed |
| E-invoice pre-check (beta) — UBL/CII XML diagnostic | $0.02 | `POST https://api.xsi-ai.com/v1/einvoice-diagnostic` | Beta; not full EN 16931, Peppol or KoSIT validation; malformed XML returns a charged rejected diagnostic, an invalid envelope is rejected free |
| Supplier payment preflight (lite) — IBAN format/checksum, duplicate and anomaly checks before paying a supplier | $0.009 | `POST https://api.xsi-ai.com/v1/supplier-payment-preflight` | Format/duplicate/anomaly only: no bank, account-holder, company or sanctions check; allow only against a buyer-supplied reference; not a payment authorization |
| Base token safety facts | $0.005 | `POST https://api.xsi-ai.com/v1/token-safety-base` | Facts only, not a trading signal or safety guarantee; honeypot, liquidity and holders not measured; public RPC, no SLA |

## Featured 5 (x402, prices verified live 2026-12-21)

| Product | Price | Endpoint | Example |
|---|---|---|---|
| Company verify by name — no SIREN needed (SIRENE + GLEIF + EU FSF/OFAC/UK; UN unknown, not checked) | $0.004 | `POST https://api.xsi-ai.com/v1/company-verify-fr-eu` | `{"name":"DANONE"}` |
| Hacker News | $0.005 | `POST https://api.xsi-ai.com/v1/actors/hacker-news-for-agents` | see OpenAPI |
| URL safety preflight 1-5 URLs | $0.004 | `POST https://api.xsi-ai.com/v1/url-safety-preflight` | see OpenAPI |
| EU VAT VIES 1-5 | $0.002 | `POST https://api.xsi-ai.com/v1/eu-vat-verify` | see OpenAPI |
| Domain RDAP 1-5 | $0.002 | `POST https://api.xsi-ai.com/v1/domain-rdap` | see OpenAPI |

Google Ads Transparency and ad-signals are paused/not sold (503); 5 BYOK routes are also paused (503) — do not send payment for paused routes. Signed Ed25519 proof, verify free: `POST https://api.xsi-ai.com/v1/verify-proof`, JWKS https://api.xsi-ai.com/.well-known/jwks.json

## Contact
- Website: https://xsi-ai.com
- Email: contact@xsi-ai.com
