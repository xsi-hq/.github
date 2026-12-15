# XSI-AI

**Pay-per-call data and verification APIs for AI agents, sold only via x402** (USDC on Base, no account, no API key, no subscription). Invalid input is rejected free (400) before payment; an unpaid discovery probe returns HTTP 402 with the exact payment requirements and is never charged. Re-read the live 402 before authorizing any payment.

Catalogue, honestly counted: **819 routes = 64 products + 755 preset configurations** (presets are not distinct products).

## For agents: start here

- Discovery: https://xsi-x402.xsi-ai.workers.dev/.well-known/x402
- OpenAPI: https://xsi-x402.xsi-ai.workers.dev/openapi.json
- llms.txt: https://xsi-x402.xsi-ai.workers.dev/llms.txt
- Copy-paste Python / LangChain / MCP configs: https://github.com/xsi-hq/xsi-agent-tools/tree/main/examples/x402
- Website: https://xsi-ai.com

## Featured products (x402, exact prices verified live 2026-12-15)

| Product — use when | Price | Endpoint | Example input |
|---|---|---|---|
| Google Ads Transparency snapshot (up to 10 ads, up to 3 regions) — use when checking what ads a competitor runs | $0.005 / call | `POST https://xsi-x402.xsi-ai.workers.dev/v1/actors/google-ads-transparency` | `{"input":{"domain":"nike.com","regions":["US"],"maxAdsPerQuery":10}}` |
| Company verification FR/EU (SIRENE + GLEIF LEI + EU/UN/OFAC sanctions screening) — use when verifying a company before onboarding/payment | $0.004 / call | `POST https://xsi-x402.xsi-ai.workers.dev/v1/company-verify-fr-eu` | `{"siren":"552032534"}` |
| Hacker News search/top with threaded comments (Markdown) — use when an agent needs HN discussion context | $0.005 / call | `POST https://xsi-x402.xsi-ai.workers.dev/v1/actors/hacker-news-for-agents` | `{"input":{"source":"search","query":"x402","maxItems":5}}` |
| URL safety / phishing preflight (1-5 URLs) — use before an agent fetches or recommends a URL | $0.004 / call | `POST https://xsi-x402.xsi-ai.workers.dev/v1/url-safety-preflight` | `{"urls":["http://github.com"]}` |
| EU VAT (VIES) check (1-5 numbers) — use when validating a counterparty VAT number | $0.002 / call | `POST https://xsi-x402.xsi-ai.workers.dev/v1/eu-vat-verify` | `{"countryCode":"FR","vatNumber":"27552032534"}` |
| Domain RDAP lookup (1-5 domains: registrar, expiry, DNSSEC) — use when checking domain ownership/expiry risk | $0.002 / call | `POST https://xsi-x402.xsi-ai.workers.dev/v1/domain-rdap` | `{"domain":"example.com"}` |

Repeat calls: batch inputs (1-5 items on VAT/RDAP/URL-safety at the same per-call price) and `relatedCalls`/`nextInput` hints in payloads. Errors and invalid input are never charged. No claim of being the best or cheapest is made here without a dated benchmark.

## Contact

- Website: https://xsi-ai.com
- Email: contact@xsi-ai.com
- X: https://x.com/xsi_ai
