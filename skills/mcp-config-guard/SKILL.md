---
name: mcp-config-guard
description: "Audit MCP client configs (.cursor/mcp.json, .vscode/mcp.json, claude_desktop_config.json) and AI agent rules (AGENTS.md, .cursorrules) for supply-chain, secret-leak, SSRF, and prompt-injection risks."
metadata:
  short-description: "Static security linter for MCP server configs and AI agent instruction files across 16 rules (MCP001-MCP016)."
  why: "Prevent hardcoded API secrets, unpinned npx/uvx supply-chain execution, shell injection, SSRF endpoints, and prompt-injection payloads from entering MCP client configs and agent rule files."
  what: "Provides a zero-dependency security audit workflow backed by CraftCamp1/mcp-config-guard CLI, GitHub Action (SARIF 2.1.0), and pre-commit hook."
  how: "Runs static rule checks (MCP001-MCP016) across JSON/YAML MCP manifests and Markdown agent rules with optional safe --fix auto-remediation and CI annotations."
  results: "Produces severity-ranked findings, SARIF reports for GitHub Code Scanning, and hardened MCP configuration templates."
  version: 1.1.1
  updated: '2026-12-06T00:00:00Z'
  jtbd-1: "When auditing .cursor/mcp.json, .vscode/mcp.json, or claude_desktop_config.json before enabling third-party MCP servers."
  jtbd-2: "When adding automated SARIF security scanning for MCP configs and AGENTS.md rules in GitHub Actions or pre-commit."
  jtbd-3: "When hardening stdio and Streamable HTTP MCP server configurations against unpinned package execution and credential exposure."
  audit:
    kind: auditor
    author: CraftCamp1
    category: Security
    trust-score: 95
    last-audited: '2026-12-06'
    permissions:
      file-read: true
      file-write: false
      network: false
      shell: true
---

# MCP Config Guard

Static security, supply-chain, and reliability auditor for Model Context Protocol (MCP) client configurations and AI agent rule files (`AGENTS.md`, `.cursorrules`, `.cursor/rules/*.mdc`).

Source repository: https://github.com/CraftCamp1/mcp-config-guard (MIT, zero runtime dependencies, Node.js >= 20).

## Audited Files

- `.cursor/mcp.json`
- `.vscode/mcp.json`
- `.mcp.json`
- `claude_desktop_config.json`
- `mcp.json`, `mcp_config.json`, `mcp.yaml`, `mcp.yml`
- `AGENTS.md`, `.cursorrules`, `.cursor/rules/*.mdc`

## Quick Start (Canonical Install)

Run a read-only audit against the current repository:

```bash
npx -y github:CraftCamp1/mcp-config-guard .
```

Generate a SARIF 2.1.0 report or JSON output for CI pipelines:

```bash
npx -y github:CraftCamp1/mcp-config-guard . --format sarif > mcp-config-guard.sarif
npx -y github:CraftCamp1/mcp-config-guard . --format json
```

Apply safe auto-fixes (e.g. inserting missing timeouts and safe defaults):

```bash
npx -y github:CraftCamp1/mcp-config-guard . --fix
```

## GitHub Actions CI Integration

```yaml
name: MCP Config Security Audit
on: [push, pull_request]
permissions:
  contents: read
  security-events: write
jobs:
  mcp-config-guard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: CraftCamp1/mcp-config-guard@v1
        with:
          path: .
          fail-on: error
          sarif-file: mcp-config-guard.sarif
      - if: always() && hashFiles('mcp-config-guard.sarif') != ''
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: mcp-config-guard.sarif
          category: mcp-config-guard
```

## Key Security Checks (`MCP001`-`MCP016`)

1. **Credential Exposure:** Flags hardcoded API tokens, bearer keys, and secrets instead of `${input:...}` or environment variable interpolation.
2. **Supply-Chain Pinning:** Flags unpinned `npx` / `uvx` / `docker` server invocations lacking explicit package versions or commit refs.
3. **Command & Shell Injection:** Detects unsafe shell wrappers (`sh -c`, `cmd /c`, unescaped interpolation) in stdio server commands.
4. **Transport & SSRF Hardening:** Flags plaintext `http://` remote endpoints, localhost/metadata URLs, and missing request timeouts.
5. **Agent Rule Integrity:** Detects hidden Unicode control characters, covert exfiltration directives, and prompt-injection patterns in `AGENTS.md` and `.cursorrules`.

## Verified Zero-Key / OAuth Streamable HTTP MCP Examples

When migrating away from risky unpinned local stdio wrappers, prefer TLS-only Streamable HTTP endpoints with OAuth 2.1 or VS Code `inputs` prompts. Example audited hosted endpoints (Apify MCP Registry, `$0` start):

| Server Slug | Capability | Tools | Endpoint |
| :--- | :--- | :--- | :--- |
| `ats-career-jobs-mcp` | Career Site ATS Jobs Scraper (Greenhouse, Lever, Ashby, Workable) | `extract_company_jobs, detect_company_ats, search_jobs_across_companies` | `https://mcp.apify.com/?actors=salmon_chaparral/ats-career-jobs-mcp` |
| `domain-contact-tech-enricher` | B2B Domain Contact, DNS MX/SPF/DMARC & Tech-Stack Enricher | `enrich_domain, verify_email_hygiene, detect_tech_stack` | `https://mcp.apify.com/?actors=salmon_chaparral/domain-contact-tech-enricher` |
| `shopify-store-intel` | Shopify Store Leads, 120+ App/Pixel Detector & Product Catalog API | `profile_shopify_store, detect_shopify_apps, extract_shopify_products` | `https://mcp.apify.com/?actors=salmon_chaparral/shopify-store-intel` |
| `seo-llms-auditor` | llms.txt, robots.txt AI Crawler & Technical SEO/GEO/AEO Auditor | `audit_page_seo, audit_ai_readiness, extract_sitemap_urls` | `https://mcp.apify.com/?actors=salmon_chaparral/seo-llms-auditor` |
| `mobile-app-store-intel` | Apple App Store & Google Play Reviews, Charts & ASO Intelligence | `search_mobile_apps, get_app_profile, get_app_reviews, get_app_store_charts` | `https://mcp.apify.com/?actors=salmon_chaparral/mobile-app-store-intel` |
| `news-rss-article-mcp` | Google News, RSS/Atom Feeds, Hacker News & Full-Text Markdown | `search_google_news, read_rss_feeds, search_hacker_news, extract_article_markdown` | `https://mcp.apify.com/?actors=salmon_chaparral/news-rss-article-mcp` |
| `prediction-markets-mcp` | Polymarket, Kalshi, Manifold & Metaculus Live Odds & L2 Orderbooks | `search_prediction_markets, get_market_orderbook, compare_cross_venue_odds, get_top_movers_and_volume` | `https://mcp.apify.com/?actors=salmon_chaparral/prediction-markets-mcp` |
| `sec-edgar-filings-mcp` | SEC EDGAR 10-K/10-Q/8-K Filings, XBRL Financials, Form 4 & Form D | `get_company_filings, get_xbrl_financials, get_insider_form4_trades, search_formd_funding, search_sec_filings_fulltext` | `https://mcp.apify.com/?actors=salmon_chaparral/sec-edgar-filings-mcp` |
| `substack-podcast-intel` | Substack Newsletters & Apple Podcasts Charts, Reviews & Host Emails | `search_substack_publications, get_substack_posts, search_podcasts_with_contacts, get_podcast_reviews_and_charts` | `https://mcp.apify.com/?actors=salmon_chaparral/substack-podcast-intel` |
| `extension-plugin-intel` | Chrome Web Store, Firefox AMO, VS Code & WordPress Plugin Intelligence | `search_extensions_plugins, get_extension_details, get_extension_reviews, compare_niche_opportunities` | `https://mcp.apify.com/?actors=salmon_chaparral/extension-plugin-intel` |

Docs & 0-warning config builder: https://craftcamp1.github.io/mcp-config-guard/
