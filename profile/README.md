# XSI-AI

**Pay-per-call data and verification APIs for AI agents, sold only via x402** (USDC on Base, no account, no API key, no subscription). Invalid input is rejected free (400) before payment, except a malformed e-invoice XML, which returns a charged rejected diagnostic; an unpaid valid POST returns HTTP 402 with exact payment requirements and is never charged. Re-read the live 402 before authorizing any payment.

Catalogue, honestly counted: **830 routes = 75 distinct products + 755 preset configurations** (presets are not distinct products).

## For agents: start here

- Discovery: https://api.xsi-ai.com/.well-known/x402
- OpenAPI priority: https://api.xsi-ai.com/openapi-priority.json
- llms.txt: https://xsi-ai.com/llms.txt
- MCP: https://api.xsi-ai.com/mcp
- Copy-paste configs: https://github.com/xsi-hq/xsi-agent-tools/tree/main/examples/x402
- Website: https://xsi-ai.com

## Higher-ticket checks (x402, prices verified live 2026-12-21)

| Product | Price | Endpoint | Limits |
|---|---|---|---|
| Supplier payment preflight — IBAN format/checksum and invoice consistency before paying a supplier | $0.05 | `POST https://api.xsi-ai.com/v1/supplier-payment-preflight` | Format only: no bank or account-holder verification; the decision returned is not a payment authorization |
| Product feed validator — up to 5,000 items per call | $0.09 | `POST https://api.xsi-ai.com/v1/product-feed-validator` | "Ready" is not channel approval; landing pages are not verified; prices are never auto-changed |
| Base token safety facts | $0.02 | `POST https://api.xsi-ai.com/v1/token-safety-base` | Facts only, not a trading signal |
| E-invoice pre-check (beta) — UBL/CII XML, 59-rule subset | $0.02 | `POST https://api.xsi-ai.com/v1/einvoice-diagnostic` | Beta; not full EN 16931, Peppol or KoSIT validation; malformed XML returns a charged rejected diagnostic, an invalid envelope is rejected free |

## Featured 5 (x402, prices verified live 2026-12-20)

| Product | Price | Endpoint | Example |
|---|---|---|---|
| Company verify by name — no SIREN needed (SIRENE + GLEIF + EU FSF/OFAC; UN unknown, not checked) | $0.004 | `POST https://api.xsi-ai.com/v1/company-verify-fr-eu` | `{"name":"DANONE"}` |
| Hacker News | $0.005 | `POST https://api.xsi-ai.com/v1/actors/hacker-news-for-agents` | see OpenAPI |
| URL safety preflight 1-5 URLs | $0.004 | `POST https://api.xsi-ai.com/v1/url-safety-preflight` | see OpenAPI |
| EU VAT VIES 1-5 | $0.002 | `POST https://api.xsi-ai.com/v1/eu-vat-verify` | see OpenAPI |
| Domain RDAP 1-5 | $0.002 | `POST https://api.xsi-ai.com/v1/domain-rdap` | see OpenAPI |

Google Ads Transparency and ad-signals are paused/not sold (503). Signed Ed25519 proof, verify free: `POST https://api.xsi-ai.com/v1/verify-proof`, JWKS https://api.xsi-ai.com/.well-known/jwks.json

## Contact
- Website: https://xsi-ai.com
- Email: contact@xsi-ai.com
