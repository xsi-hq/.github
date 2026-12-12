# XSI-Ai

**Public competitor ad data for agencies, developers and AI agents.** Flagship: [Google Ads Transparency](https://xsi-ai.com/tools/google-ads-transparency.html) — real, dated examples for [Nike](https://xsi-ai.com/advertisers/nike) and [Adidas](https://xsi-ai.com/advertisers/adidas).

XSI-AI publishes pay-per-result data tools for AI agents, RAG pipelines and growth teams, as Actors on the [Apify Store](https://apify.com/xsi) and through MCP. Structured data from public and official sources only: you pay only for results, errors are free, and there is no start fee.

- Website: https://xsi-ai.com
- Apify: https://apify.com/xsi
- X: https://x.com/xsi_ai

## Start here

- **MCP:** connect an MCP client to `https://mcp.apify.com?tools=xsi/google-ads-transparency` with your Apify token as a Bearer token, or see the [Google Ads Transparency MCP setup](https://github.com/xsi-hq/google-ads-transparency-mcp#readme). Replace the tool name to call any other Actor below, for example `xsi/agent-readiness-audit`.
- **REST API:** every Actor runs through the Apify API; see the [catalog and examples](https://github.com/xsi-hq/xsi-agent-tools#readme).
- **For AI agents:** the machine-readable catalog is at [xsi-ai.com/llms.txt](https://xsi-ai.com/llms.txt).

## Public tools (20, checked 2026-12-12)

### Ads and AI visibility

| Actor | What it does | Code |
|---|---|---|
| [Google Ads Transparency Center API & Scraper](https://apify.com/xsi/google-ads-transparency) | Get a competitor's Google ads as JSON from the Google Ads Transparency Center. | [repo](https://github.com/xsi-hq/google-ads-transparency-mcp) |
| [Check If a Domain Is Running Google Ads (Clay)](https://apify.com/xsi/ad-signals-clay) | Check if a list of domains is running Google Ads, one row per domain, for Clay or Sheets. | - |
| [Know If ChatGPT Cites Your Brand This Week](https://apify.com/xsi/ai-visibility-tracker) | See whether ChatGPT mentions or cites your brand when it answers your buyers' questions. | - |
| [AI Agent & AI Search Readiness Audit: llms.txt, Schema](https://apify.com/xsi/agent-readiness-audit) | Check whether AI search crawlers and agents can read your site. | - |

### Jobs, companies and pricing

| Actor | What it does |
|---|---|
| [ATS Jobs API](https://apify.com/xsi/ats-jobs-api) | Structured job listings from company career sites and ATS platforms. |
| [Official Company Registries](https://apify.com/xsi/official-company-registries) | Official company records from France's SIRENE registry and GLEIF LEI. |
| [SaaS Pricing Page Extractor](https://apify.com/xsi/saas-pricing-page-extractor) | Turn public SaaS pricing pages into stable JSON: plans, prices, limits and trials. |

### Website and document intelligence

| Actor | What it does |
|---|---|
| [Sitemap URL Extractor: All URLs, Lastmod & Status](https://apify.com/xsi/sitemap-url-extractor) | Extract every URL from a sitemap, with lastmod and optional status checks. |
| [Tech Stack Detector](https://apify.com/xsi/tech-stack-detector) | Detect the technologies behind a website. |
| [PDF to Markdown for AI & RAG](https://apify.com/xsi/pdf-to-markdown) | Convert PDFs to Markdown with tables, OCR and chunks. |
| [Domain Availability Checker (RDAP)](https://apify.com/xsi/domain-rdap-checker) | RDAP lookup, availability and expiry for domains. |
| [Website Brand Kit](https://apify.com/xsi/website-brand-kit) | Extract logo, colors, fonts and social links from a site. |
| [OpenAPI Spec Finder & Breaking-Change Diff](https://apify.com/xsi/openapi-spec-finder-diff) | Find OpenAPI specifications and diff their endpoints and schemas. |
| [Federal Register & eCFR for Agents](https://apify.com/xsi/federal-register-ecfr-for-agents) | Structured US Federal Register and eCFR records for AI agents. |

### Agent infrastructure QA

| Actor | What it does |
|---|---|
| [MCP Tool Change Monitor](https://apify.com/xsi/mcp-tool-change-monitor) | Detect changes in MCP server tools and schemas. |
| [MCP Conformance & Interop QA](https://apify.com/xsi/mcp-remote-conformance-interop-qa) | Auth and staging-vs-prod conformance report for remote MCP servers. |
| [Web Bot Auth Monitor](https://apify.com/xsi/web-bot-auth-identity-monitor) | JWKS, agent card and key-health checks for Web Bot Auth. |
| [Agent Tool Schema Linter](https://apify.com/xsi/agent-tool-schema-linter) | Lint agent tool schemas across strict, MCP, Anthropic and Gemini dialects. |
| [C2PA & AI Disclosure Validator](https://apify.com/xsi/c2pa-ai-disclosure-validator) | Validate Content Credentials, IPTC disclosure and diffs. |
| [x402 Payment Verifier](https://apify.com/xsi/x402-payment-requirements-verifier) | Verify x402 payment requirements, expected vs observed. |

## Contact

- Website: https://xsi-ai.com
- Email: contact@xsi-ai.com
