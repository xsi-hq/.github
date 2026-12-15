# XSI-AI

**Pay-per-call data and verification APIs for AI agents, sold only via x402** (USDC on Base, no account, no subscription). Invalid input is rejected free (400) before payment; a discovery probe returns the 402 payment requirements and is never charged.

Catalogue, honestly counted: **818 routes = 63 products + 755 preset configurations** (presets are not distinct products).

## For agents: start here

- Discovery: https://xsi-x402.xsi-ai.workers.dev/.well-known/x402
- OpenAPI: https://xsi-x402.xsi-ai.workers.dev/openapi.json
- llms.txt: https://xsi-x402.xsi-ai.workers.dev/llms.txt
- Website: https://xsi-ai.com

## Featured products (x402, exact prices)

| Product | Price | Endpoint |
|---|---|---|
| Google Ads Transparency snapshot (up to 10 ads, up to 3 regions) | $0.005 / call | `POST https://xsi-x402.xsi-ai.workers.dev/v1/actors/google-ads-transparency` |
| Company verification FR/EU (SIRENE + GLEIF LEI + sanctions screening) | $0.01 / call | `POST https://xsi-x402.xsi-ai.workers.dev/v1/company-verify-fr-eu` |
| AI agent readiness audit (9 checks, scored /100) | $0.03 / call | `POST https://xsi-x402.xsi-ai.workers.dev/v1/agent-readiness-audit` |
| Remote MCP conformance QA (1-3 public MCP URLs) | $0.01 / call | `POST https://xsi-x402.xsi-ai.workers.dev/v1/actors/mcp-remote-conformance-interop-qa` |
| x402 payment-requirements verifier (1-3 URLs) | $0.01 / call | `POST https://xsi-x402.xsi-ai.workers.dev/v1/actors/x402-payment-requirements-verifier` |
| ERC-8004 registration validator (1-3 domains/URLs) | $0.01 / call | `POST https://xsi-x402.xsi-ai.workers.dev/v1/actors/erc8004-agent-registration-validator` |

Example input (flagship): `{"input":{"domain":"nike.com","regions":["US"],"maxAdsPerQuery":10}}` — re-read the live HTTP 402 requirements before authorizing any payment; prices above were checked against `/.well-known/x402` on 2026-12-15.

## Contact

- Website: https://xsi-ai.com
- Email: contact@xsi-ai.com
- X: https://x.com/xsi_ai
