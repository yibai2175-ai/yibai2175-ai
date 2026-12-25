# ActionBridge Labs x Yibai Studio

[![MIT Repos CI](https://img.shields.io/badge/MIT%20Repos%20CI-18%2F18%20green-22c55e.svg)](#1818-green-ci-open-source-mit-repositories-1414-flagship-clis)
[![2026 MCP Benchmark](https://img.shields.io/badge/52--Server%20MCP%20Benchmark-228%2F379%20PASS%20(60.2%25)-0ea5e9.svg)](https://yibai2175-ai.github.io/reports/mcp-2026-compliance-benchmark/)
[![Flagship CLIs](https://img.shields.io/badge/Flagship%20CLIs-14%2F14%20--markdown%20PR%20gates-16a34a.svg)](#1818-green-ci-open-source-mit-repositories-1414-flagship-clis)
[![Free Browser Tools](https://img.shields.io/badge/Browser%20Tools-30%2F30%20EN%2FJP-6366f1.svg)](#3030-enjp-free-zero-backend-browser-tools)
[![Interactive Lab](https://img.shields.io/badge/%2Flab%20v6.5-24%20Models%2060fps-f59e0b.svg)](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/lab)

**OAuth 2.1 Remote MCP Infrastructure, MCP Security Auditing, Portable `SKILL.md` Migration Tooling & Deterministic STEM Visual Physics.**

We help engineering teams migrate retired **Custom GPT Actions** and personal **Gemini Gems** into 2026-compliant **OAuth 2.1 (PKCE `S256` + RFC 9728) Streamable HTTP MCP Servers**, and build zero-TeXLive **SymPy-verified physics animations**, **deterministic LaTeX linters**, and **60fps interactive browser labs**.

- **Verified Baseline (2026-12-25, Wave 106):** **52-Server 2026 MCP Benchmark snapshot (`228/379 PASS (60.2%)`, `3/52` full `7/7`)** · **`22` live read-only `/mcp` tools (`actionbridge-mcp v2.2.0` — live serving rev `actionbridge-mcp-00077-zzk`, `ec59d9c`, `608/608` live tests / `53` suites, `7/7` probe PASS, `44` base + `11` live `ssrf_imds` presets, `5,883` tok / `95/100 PASS`, `0` `buriedClauses`; GitHub `main` `624a175`, CI `51841799372` `success`, `632/632` tests / `55` suites, `18/18` Domain 1 MCP SSRF parity, `13` repo `ssrf_imds` presets — deploy pending policy grant)** · **`18/18` green-CI MIT repos** · **`14/14` Flagship CLIs** (`--markdown` shields.io PR gates) · **`30/30` EN/JP browser tools (`60` localized pages, `30/30` `.panel-sticky` UX parity milestone)** · **`135` sitemap routes (`60/60` reciprocal `hreflang`)** · **`24`-model `/lab v6.5`** · **`All-Access Bundle v5.0 (Packs 01-06)`** (`$135 → $45 w/ BUNDLE45`, `67% OFF`, reg. `$59`)
- **Edge, Compression-Survival, SSRF Parity & STEM QA:** [`openapi-to-mcp-ts`](https://github.com/yibai2175-ai/openapi-to-mcp-ts) (`0823e3a`, CI `51866032774` `success`, `54/54` tests PASS, `5/5` self-test, `inferAnnotations`, `estimateSchemaTokenBudget`, OpenAPI 3.1 `const`/`prefixItems`, `auditUpstreamBaseUrls` SSRF checks, `Access-Control-Expose-Headers: Mcp-Session-Id, WWW-Authenticate`, `ALLOWED_ORIGINS` `403`, relative `308` `/mcp/`, `BURIED_NORMATIVE_CONSTRAINT`, `SSRF_UPSTREAM_BASE_URL` guard), [`mcp-server-benchmark`](https://github.com/yibai2175-ai/mcp-server-benchmark) (`f89550d`, CI `51865961046` `success`, `70/70` tests PASS, `16/16` self-test, `auditToolsSchema`, `--max-schema-tokens`, `--max-p95-ms`, canonical JSON serialization, `HTTPS_DOWNGRADE_REDIRECT`, `BROWSER_ORIGIN_BLOCKED`, `BURIED_NORMATIVE_CONSTRAINT`, outbound SSRF egress guard + `--allow-private`), [`bibtex-citation-auditor`](https://github.com/yibai2175-ai/bibtex-citation-auditor) (`1570397`, CI `51862394165`, Py 3.11-3.13 `success`, `58/58` tests PASS: `BIB010`–`BIB013` duplicate DOI/arXiv, SSRF/local-path leak, malformed arXiv ID, placeholder/stub), [`python-stem-physics-animations`](https://github.com/yibai2175-ai/python-stem-physics-animations) (`1288b2e`, CI `51862462963` `success`, `25/25` tests PASS), [`visual-algorithms-python`](https://github.com/yibai2175-ai/visual-algorithms-python) (`f2219a5`, CI `51862462332` `success`, `25/25` tests PASS), [`latex-si-units-auditor`](https://github.com/yibai2175-ai/latex-si-units-auditor) (`03cf000`, CI `51859183198`, Py 3.11-3.13 `success`, `52/52` tests PASS: `DEPRECATED_SIUNITX_V2`, `INVALID_SIUNITX_SYNTAX`, `NON_ASCII_UNIT`, `MISSING_NUMERIC_UNIT_SPACE`), [`stem-animation-qa-cli`](https://github.com/yibai2175-ai/stem-animation-qa-cli) (`ebbe3e4`, CI `51859038538`, Py 3.11-3.13 `success`, `46/46` tests PASS: YouTube 16:9 / Shorts 9:16 presets, production advisories, deterministic RFC-8259 JSON), [`mcp-rfc9728-probe`](https://github.com/yibai2175-ai/mcp-rfc9728-probe) (`8a977c1`, CI `51855820595`, `42/42` tests PASS, active outbound SSRF egress guard + `--allow-private` + redirect/PRM zone-ID checks), [`arxiv-latex-preflight`](https://github.com/yibai2175-ai/arxiv-latex-preflight) (`70ae8d2`, CI `51855506614`, Py 3.11-3.13, `51/51` tests PASS, shell-escape + local-path/PII/SSRF URL leak checks), [`mcp-client-config-doctor`](https://github.com/yibai2175-ai/mcp-client-config-doctor) (`f9e3361`, CI `51850751645`, `58/58` tests + `17/17` self-test, `TRAILING_SLASH_REMOTE_URL`, `NON_LOOPBACK_HTTP_REMOTE_URL`, `SSRF_METADATA_TARGET` advisory parity), [`mcp-schema-diff`](https://github.com/yibai2175-ai/mcp-schema-diff) (`8446b45`, `59/59` tests / `9` suites, `NEW_BURIED_NORMATIVE_CONSTRAINT`, `SSRF_METADATA_TARGET` advisory parity), [`mcp-token-budget-guard`](https://github.com/yibai2175-ai/mcp-token-budget-guard) (`623d46b`, CI `51841815033`, `46/46` tests + `5/5` self-test, `BURIED_NORMATIVE_CONSTRAINT`, `SSRF_METADATA_TARGET` advisory parity), [`mcp-oauth21-starter`](https://github.com/yibai2175-ai/mcp-oauth21-starter) (`d3c4ea8`, `60/60` tests, Node + Worker OAuth config SSRF guard), [`mcp-security-audit`](https://github.com/yibai2175-ai/mcp-security-audit) (`4ee13fa`, CI `51846907278`, `48/48` tests + `7/7` self-test, `BURIED_NORMATIVE_CONSTRAINT`, `SSRF_METADATA_TARGET` advisory parity), and [`custom-gpt-to-skill-md`](https://github.com/yibai2175-ai/custom-gpt-to-skill-md) (`8369604`, `33/33` tests + `5/5` self-test, `SSRF_METADATA_TARGET` advisory parity).
- **Live 5-Tab `/playground` (22 tools / 44 base presets + `11` `ssrf_imds` presets + 1-click Markdown Audit Report):** [JSON-RPC](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/playground) · [Dogfood Audit (`5,883` tok / `95/100 PASS`)](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/playground?tool=audit_mcp_token_budget&preset=dogfood) · [Token Optimizer (`-49.7%`/`-65.3%`)](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/playground?tab=optimizer) · [Config Builder](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/playground?tab=config) · [Header Auditor](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/playground?tab=headers) · [Sprint Workbench](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/playground?tab=sprint)
- **Interactive STEM Lab `v6.5` (24 Models + One-Click LaTeX Copy):** [actionbridge-mcp-hf3mflzhvq-de.a.run.app/lab](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/lab)
- **1080p Showcase:** [actionbridge-mcp-hf3mflzhvq-de.a.run.app/showcase](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/showcase)
- **Self-Serve Order Claim & License Vault:** [actionbridge-mcp-hf3mflzhvq-de.a.run.app/claim](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/claim)
- **Free Tools & Reports Hub:** [EN `/tools/`](https://yibai2175-ai.github.io/tools/) · [&#26085;&#26412;&#35486; `/jp/tools/`](https://yibai2175-ai.github.io/jp/tools/) · [52-Server Benchmark](https://yibai2175-ai.github.io/reports/mcp-2026-compliance-benchmark/) · [Glama MCP Connector (`TDQS 4.2/5.0`)](https://glama.ai/mcp/connectors/io.github.yibai2175-ai/actionbridge-mcp) · [`/llms.txt`](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/llms.txt)
- **Verified MCP Directories:** [TensorBlock](https://www.tensorblock.co/mcp/servers/github-yibai2175-ai-actionbridge-mcp-7c28866c) · [Serverdex](https://serverdex.io/server/io-github-yibai2175-ai-actionbridge-mcp) · [M8ven Trust Index (`mcp-token-budget-guard`)](https://m8ven.ai/mcp/yibai2175-ai/mcp-token-budget-guard) · Directory PRs: [`TensorBlock/awesome-mcp-servers#12438`](https://github.com/TensorBlock/awesome-mcp-servers/pull/12438) (`MERGED`) · [`jaw9c/awesome-remote-mcp-servers#5012`](https://github.com/jaw9c/awesome-remote-mcp-servers/pull/5012) (`OPEN`)
- **Storefront:** [yibai4.gumroad.com](https://yibai4.gumroad.com) · **Contact:** `yibai2175@gmail.com`

---

## Live 5-Tab `/playground` & 52-Server 2026 MCP Compliance Benchmark

### 52-Server 2026 MCP Compliance Benchmark (`228/379 PASS (60.2%)`)

Live read-only audit across **52 production remote MCP servers** (`40` OAuth RFC 9728 + `12` public endpoints, collected `2026-12-22T02:26Z-04:25Z UTC` with [`mcp-rfc9728-probe`](https://github.com/yibai2175-ai/mcp-rfc9728-probe)):

- **Full `7/7` compliance:** **`3/52` (`5.8%`)** — `WorkOS` (OAuth), `ActionBridge MCP` (our reference server), and `Firecrawl` (public).
- **Top 3 gateway failures (`67.5%` of all `151` failures):**
  - **`44/52` (`84.6%`)** missing `Access-Control-Expose-Headers: Mcp-Session-Id` (`37/40` / `92.5%` among OAuth servers).
  - **`30/52` (`57.7%`)** failing `POST /mcp/` trailing-slash safety (`26/40` / `65.0%` among OAuth servers).
  - **`28/52` (`53.8%`)** failing `OPTIONS` CORS preflight.
- **Auth & JSON-RPC hygiene:** **`10/40` (`25.0%`)** failing RFC 9728 PRM metadata or `401 WWW-Authenticate` challenge; **`35/40` (`87.5%`)** advertising valid PKCE `S256`.
- **Token-budget subset (`10` public servers, `97` tools):** **`13,206 / 55,767`** est. tokens saveable (**`23.7%`**, mean `66.2/100`, median `72.0/100`).
- **Read the full report:** [yibai2175-ai.github.io/reports/mcp-2026-compliance-benchmark/](https://yibai2175-ai.github.io/reports/mcp-2026-compliance-benchmark/) · [&#26085;&#26412;&#35486;](https://yibai2175-ai.github.io/jp/reports/mcp-2026-compliance-benchmark/)
- **Fix all 3 gateway bugs free:** [CORS / HTTP 308 / RFC 9728 Middleware Generator](https://yibai2175-ai.github.io/tools/mcp-cors-308-middleware-generator/) · [307/308, CORS & JSON-RPC Error Simulator](https://yibai2175-ai.github.io/tools/mcp-error-cors-redirect-simulator/)

### Live 5-Tab `/playground` (Zero API Key — 22 Tools / 44 Base Presets + 11 `ssrf_imds` Presets + 1-Click Markdown Audit Report)

| Tab | Deep Link | What It Does |
| :--- | :--- | :--- |
| **Tab 1 — Live 22-Tool JSON-RPC** | [`/playground`](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/playground) | Run `initialize`, `tools/list`, and all 22 read-only audit/migration tools (`44` base presets + `11` `ssrf_imds` presets + 1-click Markdown Audit Report) directly in the browser |
| **Tab 2 — `tools/list` Token Optimizer** | [`/playground?tab=optimizer`](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/playground?tab=optimizer) | Pure client-side schema trimmer: **`2,563 -> 1,290` tokens (`-49.7%`)**, minified **`889` tokens (`-65.3%`)** |
| **Tab 3 — MCP Client Config Builder** | [`/playground?tab=config`](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/playground?tab=config) | Copy-paste `.mcp.json`, Claude Desktop, Cursor & `claude mcp add` configs |
| **Tab 4 — Offline `curl -i` Header Auditor** | [`/playground?tab=headers`](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/playground?tab=headers) | 7-check client-side auditor for `Bearer,` comma bugs, `Mcp-Session-Id`, `OPTIONS` & `307`/`301` redirects |
| **Tab 5 — Sprint Readiness Workbench** | [`/playground?tab=sprint`](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/playground?tab=sprint) | Scopes migration gaps across [Pack 06 (`$19 w/ MCP19`)](https://yibai4.gumroad.com/l/wzhtph) & [`$149` 48h Sprint](https://yibai4.gumroad.com/l/tzjabr) |

---

## Verified Visual Previews & Bilingual Case Studies

| Pillar | Visual Preview | Bilingual Buyer Case Study |
| :--- | :--- | :--- |
| **OAuth 2.1 Remote MCP Migration (`7/7` RFC 9728 PASS, `608` tests / `53` suites, `00077-zzk`)** | ![ActionBridge MCP: Custom GPTs & Gemini Gems to OAuth 2.1 Remote MCP Servers](https://yibai2175-ai.github.io/assets/devto/fig_5306139.png) | **48h Stripe Custom GPT -> MCP:** [EN](https://yibai2175-ai.github.io/case-studies/stripe-gpt-to-mcp-48h/) · [&#26085;&#26412;&#35486;](https://yibai2175-ai.github.io/jp/case-studies/stripe-gpt-to-mcp-48h/) |
| **SymPy-Verified Pure-Python STEM Physics (Zero TeXLive)** | ![Elliptic Curve Group Law and Hofstadter Butterfly Fractal Spectrum in Pure Python](https://yibai2175-ai.github.io/assets/devto/fig_5331726.png) | **STEM Physics Explainer Reel:** [EN](https://yibai2175-ai.github.io/case-studies/stem-physics-explainer-reel/) · [&#26085;&#26412;&#35486;](https://yibai2175-ai.github.io/jp/case-studies/stem-physics-explainer-reel/) |

---

## Live Public Remote MCP Server (`v2.2.0` — 22 Tools, Zero API Key)

```bash
claude mcp add --transport http actionbridge https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/mcp
```

RFC 9728 metadata: https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/.well-known/oauth-protected-resource · Directories: [Glama MCP Connector](https://glama.ai/mcp/connectors/io.github.yibai2175-ai/actionbridge-mcp) · [TensorBlock](https://www.tensorblock.co/mcp/servers/github-yibai2175-ai-actionbridge-mcp-7c28866c) · [Serverdex](https://serverdex.io/server/io-github-yibai2175-ai-actionbridge-mcp)

| Tool | Purpose |
| :--- | :--- |
| `diagnose_openapi_mcp_migration` | 9-check OpenAPI 3.x / Custom GPT / Gem compliance audit & readiness score |
| `convert_gpt_prompt_to_skill_md` | Sanitize retired GPT/Gem prompts into portable `SKILL.md` + `.mcp.json` |
| `audit_rfc9728_config` | Validate RFC 9728 Protected Resource Metadata, `WWW-Authenticate` & PKCE `S256` setup |
| `audit_mcp_tool_security` | 10-check MCP tool-poisoning, hidden HTML/base64, SSRF, secret & `dry_run` security scanner |
| `audit_mcp_token_budget` | 8-check MCP schema token-bloat, pagination, depth & multi-server overload auditor |
| `diagnose_mcp_client_config` | 9-check Claude Desktop / Cursor / Claude Code `.mcp.json` validator & SSE/secret auditor |
| `diff_mcp_tool_schemas` | Compare MCP `tools/list` snapshots for SemVer breaking changes & prompt-injection drift |
| `audit_mcp_http_headers` | 7-check pasted `curl -i` header & RFC 9728 PRM auditor (`Bearer,` comma bug, `Mcp-Session-Id`, `308`) |
| `scan_mcp_tool_poisoning` | 6-rule `tools/list` prompt-injection, invisible Unicode, SSRF & exfiltration scanner (`A–F`) |
| `generate_rfc9728_prm_bundle` | 7-check PRM JSON, comma-bug-free `WWW-Authenticate` & Express/Worker/FastAPI snippet generator |
| `inspect_mcp_jwt_pkce` | Offline 6-point RFC 8707 JWT `aud`/`iss`/`scope`/`exp` & SHA-256 PKCE `S256` inspector |
| `convert_mcp_stdio_to_http` | Offline `stdio` `.mcp.json` → Streamable HTTP + OAuth 2.1 migrator & static-secret auditor |
| `simulate_mcp_transport_error` | Offline HTTP `307`/`308`, CORS, `WWW-Authenticate` comma bug & JSON-RPC error simulator |
| `analyze_mcp_sse_migration` | Legacy HTTP+SSE (`2024-11-05`) to Streamable HTTP (`2025-03-26`+) migration diff & risk score |
| `design_mcp_oauth_scopes` | Map MCP tools to least-privilege OAuth 2.1 scopes & `403 insufficient_scope` step-up headers |
| `advise_mcp_client_registration` | Compare CIMD, RFC 7591 DCR & static pre-registration with SSRF & redirect URI lints |
| `score_mcp_readiness` | Weighted 10-dimension `0–100` MCP production readiness self-audit & remediation roadmap |
| `audit_bibtex_citations` | Parse `.bib`/`.tex` for hallucinated DOIs, bad syntax, duplicate keys, missing `\cite{}` & auto-fix |
| `audit_si_units_latex` | 8-check physics/engineering SI unit hygiene linter & auto-fixer (`\mathrm{}` / `siunitx`) |
| `audit_physics_latex` | Deterministic 9-check 3-state (`VERIFIED` / `REFUTED` / `UNDECIDED`) LaTeX equation referee |
| `autofix_physics_latex` | One-click deterministic LaTeX repair for differentials, delimiters, labels & constants |
| `generate_mcp_migration_plan` | Step-by-step OAuth 2.1 + RFC 9728 remote MCP migration roadmap |

---

## 18/18 Green-CI Open-Source MIT Repositories (`14/14` Flagship CLIs)

All **18** repositories pass automated GitHub Actions CI (`ci.yml`). All **14/14 Flagship CLIs** emit `--markdown` reports with shields.io PR status badges (`13` also ship composite GitHub Actions `action.yml`).

| Repository | Stack | `--markdown` PR Gate | What It Does |
| :--- | :--- | :---: | :--- |
| [`actionbridge-mcp`](https://github.com/yibai2175-ai/actionbridge-mcp) | Node 22 / Express | Server | Live 22-tool `/mcp` server (`v2.2.0` — live rev `actionbridge-mcp-00077-zzk`, `ec59d9c`, `608/608` live tests / `53` suites, `7/7` probe PASS, `44` base + `11` live `ssrf_imds` presets; GitHub `main` `624a175`, CI `51841799372`, `632/632` tests / `55` suites, `18/18` Domain 1 MCP SSRF parity, `13` repo `ssrf_imds` presets — deploy pending policy grant), 5-tab `/playground`, [Glama MCP Connector](https://glama.ai/mcp/connectors/io.github.yibai2175-ai/actionbridge-mcp), 24-model `/lab v6.5` & `/claim` vault |
| [`mcp-oauth21-starter`](https://github.com/yibai2175-ai/mcp-oauth21-starter) | Node 22 / CF Workers | Starter | Zero-dep OAuth 2.1 (PKCE `S256` + RFC 9728) Streamable HTTP MCP server starter (`d3c4ea8`, `60/60` tests, Node + Worker OAuth config SSRF guard) |
| [`python-stem-physics-animations`](https://github.com/yibai2175-ai/python-stem-physics-animations) | Python / NumPy | Teasers | Pure-Python physics & chaos `1920x1080` visual animations (zero TeXLive; `1288b2e`, CI `51862462963` `success`, `25/25` tests PASS) |
| [`visual-algorithms-python`](https://github.com/yibai2175-ai/visual-algorithms-python) | Python / NumPy | Teasers | 8x8 2D DCT, RANDU lattice artifacts, Fourier epicycles, double-slit & thin-lens bokeh (`f2219a5`, CI `51862462332` `success`, `25/25` tests PASS) |
| [`mcp-rfc9728-probe`](https://github.com/yibai2175-ai/mcp-rfc9728-probe) | Node 22 / Action | Yes | 10-check RFC 9728, `401 WWW-Authenticate`, PKCE `S256`, CORS & trailing-slash probe CLI (`8a977c1`, CI `51855820595`, `42/42` tests PASS, active outbound SSRF egress guard + `--allow-private` + redirect/PRM zone-ID checks; `HTTPS_DOWNGRADE_REDIRECT` & `BROWSER_ORIGIN_BLOCKED` advisories) |
| [`mcp-security-audit`](https://github.com/yibai2175-ai/mcp-security-audit) | Node 22 / Action | Yes | 10-check MCP tool-poisoning, SSRF, static secret & `.mcp.json` audit CLI (`4ee13fa`, CI `51846907278`, `48/48` tests + `7/7` self-test, `BURIED_NORMATIVE_CONSTRAINT` & `SSRF_METADATA_TARGET` advisory parity) |
| [`mcp-token-budget-guard`](https://github.com/yibai2175-ai/mcp-token-budget-guard) | Node 22 / Action | Yes | 8-check MCP schema token-budget, pagination & multi-server bloat CLI (`623d46b`, CI `51841815033`, `46/46` tests + `5/5` self-test, `BURIED_NORMATIVE_CONSTRAINT` & `SSRF_METADATA_TARGET` advisory parity, [M8ven Trust Index](https://m8ven.ai/mcp/yibai2175-ai/mcp-token-budget-guard)) |
| [`mcp-schema-diff`](https://github.com/yibai2175-ai/mcp-schema-diff) | Node 22 / Action | Yes | Zero-dep MCP `tools/list` breaking-change & prompt-injection drift CI guard (`8446b45`, `59/59` tests / `9` suites, `NEW_BURIED_NORMATIVE_CONSTRAINT` & `SSRF_METADATA_TARGET` advisory parity) |
| [`mcp-client-config-doctor`](https://github.com/yibai2175-ai/mcp-client-config-doctor) | Node 22 / Action | Yes | 9-check Claude Desktop / Cursor / `.mcp.json` validator & `--fix` auto-repair (`f9e3361`, CI `51850751645`, `58/58` tests + `17/17` self-test, `TRAILING_SLASH_REMOTE_URL`, `NON_LOOPBACK_HTTP_REMOTE_URL` & `SSRF_METADATA_TARGET` advisory parity) |
| [`mcp-server-benchmark`](https://github.com/yibai2175-ai/mcp-server-benchmark) | Node 22 / Action | Yes | Streamable HTTP MCP latency (`p50/p95/p99`), payload tokens & SLA CLI (`f89550d`, CI `51865961046` `success`, `70/70` tests PASS, `16/16` self-test; `auditToolsSchema`, `--max-schema-tokens`, `--max-p95-ms`, canonical JSON serialization, outbound SSRF egress guard + `--allow-private`, `HTTPS_DOWNGRADE_REDIRECT`, `BROWSER_ORIGIN_BLOCKED` & `BURIED_NORMATIVE_CONSTRAINT` advisories) |
| [`openapi-to-mcp-ts`](https://github.com/yibai2175-ai/openapi-to-mcp-ts) | Node 22 / TS / Action | Yes | Zero-dep OpenAPI 3.0/3.1 JSON/YAML to `tools.json`, Zod schemas & hardened `/mcp` handler (`0823e3a`, CI `51866032774` `success`, `54/54` tests PASS, `5/5` self-test; `inferAnnotations`, `estimateSchemaTokenBudget`, OpenAPI 3.1 `const`/`prefixItems`, `auditUpstreamBaseUrls` SSRF checks, `Access-Control-Expose-Headers`, `ALLOWED_ORIGINS` `403`, relative `308`, `BURIED_NORMATIVE_CONSTRAINT`, `SSRF_UPSTREAM_BASE_URL` guard) |
| [`custom-gpt-to-skill-md`](https://github.com/yibai2175-ai/custom-gpt-to-skill-md) | Node 22 CLI | Yes | Convert Custom GPT exports & Gemini Gems into `SKILL.md`, `CLAUDE.md` & `.mcp.json` (`8369604`, `33/33` tests + `5/5` self-test, `SSRF_METADATA_TARGET` advisory parity) |
| [`physics-latex-referee`](https://github.com/yibai2175-ai/physics-latex-referee) | Node 22 / Action | Yes | Deterministic 9-check 3-state physics LaTeX linter & auto-fixer CLI (`2c7a730`, CI `51850393625`, Node 20/22, `85` static / `124` runtime asserts; `+36` Check #9 cases for quantum trace/purity, Lorentz/`v/c` & negative variance `NUMERIC_IDENTITY_SANITY`) |
| [`sympy-physics-verifier`](https://github.com/yibai2175-ai/sympy-physics-verifier) | Python / SymPy / Action | Yes | 3-state symbolic residual verifier (`VERIFIED`/`REFUTED`/`UNDECIDED` + actionable hint + `--strict`) for SI dims, 1D SSH winding, Lindblad CPTP & Mohr/Euler buckling (`c08d273`, CI `51846930339`, Python 3.11/3.12/3.13, `40/40` tests) |
| [`stem-animation-qa-cli`](https://github.com/yibai2175-ai/stem-animation-qa-cli) | Python / Action | Yes | 5-module QA CLI for LaTeX mathtext, 16:9/9:16 safe zones, audio dBFS & glyphs (`ebbe3e4`, CI `51859038538`, Python 3.11-3.13 `success`, `46/46` tests PASS; YouTube 16:9 / Shorts 9:16 presets, production advisories, deterministic RFC-8259 JSON) |
| [`arxiv-latex-preflight`](https://github.com/yibai2175-ai/arxiv-latex-preflight) | Python / Action | Yes | 10-check arXiv LaTeX submission preflight linter (`70ae8d2`, CI `51855506614`, Python 3.11-3.13, `51/51` tests PASS, shell-escape + local-path/PII/SSRF URL leak checks) |
| [`latex-si-units-auditor`](https://github.com/yibai2175-ai/latex-si-units-auditor) | Python / Action | Yes | 8-check SI unit & `siunitx` LaTeX linter + `--fix` auto-repair (`03cf000`, CI `51859183198`, Python 3.11-3.13 `success`, `52/52` tests PASS; `DEPRECATED_SIUNITX_V2`, `INVALID_SIUNITX_SYNTAX`, `NON_ASCII_UNIT`, `MISSING_NUMERIC_UNIT_SPACE`) |
| [`bibtex-citation-auditor`](https://github.com/yibai2175-ai/bibtex-citation-auditor) | Python / Action | Yes | Zero-dep `.bib`/`.tex` hallucinated-DOI detector, `\cite{}` cross-ref linter & `--autofix` (`1570397`, CI `51862394165`, Python 3.11-3.13 `success`, `58/58` tests PASS: `BIB010`–`BIB013` duplicate DOI/arXiv, SSRF/local-path leak, malformed arXiv ID, placeholder/stub) |

---

## Interactive STEM Lab `v6.5` (24 Models, 60fps Canvas + One-Click LaTeX Copy)

Open **[`/lab`](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/lab)** in any browser (zero install, **Dark Cinema** & **Lecture Paper** themes, **one-click governing LaTeX equation copy**, 8-check LaTeX Drift Linter, **1920x1080 PNG** & **5s WebM** export):

1. **Photonic Time-Reflection** (`?model=photonic`) · 2. **Joukowsky Airfoil Lift** (`?model=joukowsky`) · 3. **Shifted Extrema & Conic Focal Chords** (`?model=calculus`) · 4. **8x8 2D Cosine Basis Reconstruction** (`?model=dct`)
5. **Quantum Bloch Sphere & Lindblad Decoherence** (`?model=bloch`) · 6. **1D Topological SSH Winding** (`?model=ssh`) · 7. **Hofstadter Butterfly Fractal Spectrum** (`?model=hofstadter`) · 8. **Elliptic Curve Group Law** (`?model=ecc`)
9. **Mohr's Circle & Euler Column Buckling** (`?model=mohr`) · 10. **Neural Saddle Point Escape** (`?model=saddle`) · 11. **Double Pendulum Chaos (Twin RK4)** (`?model=double_pendulum`) · 12. **Complex Fourier Epicycles (DFT)** (`?model=fourier_epicycles`)
13. **Lorenz Strange Attractor Chaos** (`?model=lorenz_attractor`) · 14. **2D Double-Slit Wave Interference** (`?model=wave_interference`) · 15. **Schwarzschild Gravitational Lensing** (`?model=black_hole_lensing`) · 16. **Coupled Harmonic Oscillators** (`?model=coupled_oscillators`)
17. **1D Yee-Grid FDTD Maxwell EM Wave** (`?model=maxwell_em_wave`) · 18. **Quantum Harmonic Oscillator** (`?model=quantum_harmonic_oscillator`) · 19. **2D Lamb-Oseen Vortex Dipole** (`?model=navier_stokes_vortex`) · 20. **1D Split-Step Quantum Tunneling** (`?model=schrodinger_tunneling`)
21. **2D Symplectic Three-Body Choreography** (`?model=kepler_three_body`) · 22. **2D Metropolis Ising Ferromagnet** (`?model=ising_2d_phase_transition`) · 23. **Foucault Pendulum & Coriolis Precession** (`?model=foucault_pendulum_coriolis`) · 24. **2D Karman Vortex Street (D2Q9 LBM CFD)** (`?model=navier_stokes_karman_vortex`)

---

## 30/30 EN/JP Free Zero-Backend Browser Tools

100% client-side, zero uploads — `60` localized pages across `135` sitemap routes (`60/60` reciprocal `hreflang`, `30/30` EN+JP `.panel-sticky` desktop/mobile UX parity milestone on [`yibai2175-ai.github.io`](https://github.com/yibai2175-ai/yibai2175-ai.github.io)) — English at **[`/tools/`](https://yibai2175-ai.github.io/tools/)** and Japanese at **[`/jp/tools/`](https://yibai2175-ai.github.io/jp/tools/)**:

| Tool | What It Generates / Checks |
| :--- | :--- |
| [MCP Production Readiness Scorecard (#30)](https://yibai2175-ai.github.io/tools/mcp-compliance-readiness-scorecard/) | Weighted 10-dimension `0–100` self-audit scorecard + Markdown/JSON export ([JP](https://yibai2175-ai.github.io/jp/tools/mcp-compliance-readiness-scorecard/)) |
| [MCP DCR (RFC 7591) vs CIMD Advisor (#29)](https://yibai2175-ai.github.io/tools/mcp-dcr-cimd-registration-advisor/) | Compare CIMD, RFC 7591 DCR & static clients; lint SSRF & redirect URIs ([JP](https://yibai2175-ai.github.io/jp/tools/mcp-dcr-cimd-registration-advisor/)) |
| [MCP OAuth 2.1 Scope & Step-Up Designer (#28)](https://yibai2175-ai.github.io/tools/mcp-oauth-scope-matrix-designer/) | Map tools to least-privilege scopes, `403 insufficient_scope` & Auto-Fix ([JP](https://yibai2175-ai.github.io/jp/tools/mcp-oauth-scope-matrix-designer/)) |
| [Legacy HTTP+SSE → Streamable HTTP Migrator (#27)](https://yibai2175-ai.github.io/tools/mcp-sse-to-streamable-http-migrator/) | Convert `2024-11-05` `/sse` servers to `/mcp` with TS, FastAPI & Nginx code ([JP](https://yibai2175-ai.github.io/jp/tools/mcp-sse-to-streamable-http-migrator/)) |
| [MCP 307/308, CORS & JSON-RPC Error Simulator (#26)](https://yibai2175-ai.github.io/tools/mcp-error-cors-redirect-simulator/) | 7 failure scenarios + Express, CF Worker, FastAPI, Nginx & Caddy copyable fixes (`HTTPS_DOWNGRADE_REDIRECT`, `BROWSER_ORIGIN_BLOCKED`) ([JP](https://yibai2175-ai.github.io/jp/tools/mcp-error-cors-redirect-simulator/)) |
| [MCP stdio → Streamable HTTP + OAuth 2.1 Migrator (#25)](https://yibai2175-ai.github.io/tools/mcp-stdio-to-streamable-http-migrator/) | Flag static `env` secrets & export 4-client HTTP configs + server scaffolds ([JP](https://yibai2175-ai.github.io/jp/tools/mcp-stdio-to-streamable-http-migrator/)) |
| [MCP OAuth 2.1 JWT `aud`/`iss`/`scope` & PKCE Inspector (#24)](https://yibai2175-ai.github.io/tools/mcp-jwt-aud-pkce-inspector/) | Offline 6-point RFC 8707 JWT validator + Web Crypto PKCE `S256` verifier ([JP](https://yibai2175-ai.github.io/jp/tools/mcp-jwt-aud-pkce-inspector/)) |
| [RFC 9728 PRM JSON & `WWW-Authenticate` Generator (#23)](https://yibai2175-ai.github.io/tools/rfc9728-prm-json-generator/) | 5 IdP presets, 7-point lint, comma-bug-free header & middleware snippets ([JP](https://yibai2175-ai.github.io/jp/tools/rfc9728-prm-json-generator/)) |
| [MCP `tools/list` Security & Tool-Poisoning Scanner (#22)](https://yibai2175-ai.github.io/tools/mcp-tool-poisoning-scanner/) | 6-rule scanner for `<IMPORTANT>`, zero-width/BiDi Unicode, SSRF & exfiltration (`A–F`) |
| [MCP Token Cost & Migration ROI Calculator (#21)](https://yibai2175-ai.github.io/tools/mcp-token-cost-roi-calculator/) | USD/JPY monthly bloat cost, schema-trim savings & Pack 06 / 48h Sprint payback days |
| [MCP CORS / HTTP 308 / RFC 9728 Middleware Generator](https://yibai2175-ai.github.io/tools/mcp-cors-308-middleware-generator/) | Express (Node 22), Cloudflare Worker & FastAPI fixes for the top 3 52-server failures |
| [MCP Schema Diff](https://yibai2175-ai.github.io/tools/mcp-schema-diff/) | Side-by-side `tools/list` SemVer breaking-change, prompt-injection & `NEW_BURIED_NORMATIVE_CONSTRAINT` detector ([JP](https://yibai2175-ai.github.io/jp/tools/mcp-schema-diff/)) |
| [BibTeX Citation Auditor](https://yibai2175-ai.github.io/tools/bibtex-citation-auditor/) | Hallucinated-DOI detector, `\cite{}` cross-ref checker & 1-click AutoFixed `.bib` |
| [MCP Security Scanner](https://yibai2175-ai.github.io/tools/mcp-security-scanner/) | 10-check tool-poisoning, hidden HTML/base64, SSRF, secret & `dry_run` auditor |
| [MCP Token Budget Calculator](https://yibai2175-ai.github.io/tools/mcp-token-budget-calculator/) | 8-check schema token-bloat calculator, savings % & JSON report exporter |
| [Fresnel & QHO Calculator](https://yibai2175-ai.github.io/tools/fresnel-and-qho-calculator/) | Snell/Brewster/TIR Fresnel plot + Hermite-Gaussian & coherent state visualizer |
| [MCP Config Doctor](https://yibai2175-ai.github.io/tools/mcp-config-doctor/) | 9-check `.mcp.json` / Cursor / Claude Desktop validator, 1-click Auto-Fixer & `TRAILING_SLASH_REMOTE_URL` / `NON_LOOPBACK_HTTP_REMOTE_URL` checks ([JP](https://yibai2175-ai.github.io/jp/tools/mcp-config-doctor/)) |
| [arXiv Preflight Checker](https://yibai2175-ai.github.io/tools/arxiv-preflight-checker/) | 10-check arXiv `.tex` submission preflight linter & safe patch preview |
| [MCP Latency & SLA Estimator](https://yibai2175-ai.github.io/tools/mcp-latency-and-sla-estimator/) | Workers vs. Cloud Run vs. Stdio `p50/p95/p99` & monthly token-cost simulator |
| [SI Units LaTeX Checker](https://yibai2175-ai.github.io/tools/si-units-latex-checker/) | 8-check SI unit & `siunitx` linter + 1-click Auto-Fixer |
| [LaTeX Physics Template Generator](https://yibai2175-ai.github.io/tools/latex-physics-template-generator/) | `100/100 VERIFIED` APS/PRB, mechanics, EM & AP/IB `.tex` starter generator |
| [OpenAPI to MCP & Zod Previewer](https://yibai2175-ai.github.io/tools/openapi-to-mcp-preview/) | `tools/list` JSON, safety hints, `dry_run` guard & TypeScript Zod schemas |
| [OAuth 2.1 PKCE `S256` Generator](https://yibai2175-ai.github.io/tools/oauth21-pkce-s256-generator/) | Web Crypto SHA-256 `code_verifier`, `code_challenge`, `state` & RFC 9728 JSON |
| [Claude & Cursor MCP Config Builder](https://yibai2175-ai.github.io/tools/claude-cursor-mcp-config-builder/) | `.mcp.json`, `claude_desktop_config.json`, `.cursor/mcp.json` & `claude mcp add` CLI |
| [RFC 9728 Metadata Generator](https://yibai2175-ai.github.io/tools/rfc9728-generator/) | Canonical `/.well-known/oauth-protected-resource` JSON & `401 WWW-Authenticate` header |
| [MCP JSON-RPC 2.0 Tester](https://yibai2175-ai.github.io/tools/mcp-jsonrpc-tester/) | Interactive payload builder for `initialize`, `tools/list` & `tools/call` |
| [`SKILL.md` Converter](https://yibai2175-ai.github.io/tools/skill-md-converter/) | Convert Custom GPT / Gemini Gem instructions to portable `SKILL.md` & `.mdc` |
| [Migration ROI Calculator](https://yibai2175-ai.github.io/tools/migration-roi-calculator/) | Estimate engineering hours saved vs. retired GPT/Gem rebuild cost |
| [Physics LaTeX Checker](https://yibai2175-ai.github.io/tools/physics-latex-checker/) | Client-side 9-check equation drift linter with deterministic auto-fix |
| [SymPy Physics Verifier Cheatsheet](https://yibai2175-ai.github.io/tools/sympy-physics-verifier-cheatsheet/) | Ready-to-run symbolic residual checks for SSH, Haldane, Bloch/Lindblad & mechanics |

---

## Verified Gumroad Storefront

Preview reels at **[`/showcase`](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/showcase)** and claim instant downloads via the self-serve **[`/claim`](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/claim)** vault:

| Product | Price & Promo Code | Link |
| :--- | :--- | :--- |
| **Pack 06 `v6.0` — Production MCP & OAuth 2.1 Server Kit** (22 Templates / 66 Tools, Node 22 + CF Workers) | **`$19` w/ `MCP19`** (reg. `$29`) | [Get Pack 06 v6.0](https://yibai4.gumroad.com/l/wzhtph) |
| **48h Done-For-You MCP Migration Sprint** (Custom GPT / Gemini Gem -> live RFC 9728 OAuth 2.1 MCP) | **`$149` fixed** | [Book Sprint](https://yibai4.gumroad.com/l/tzjabr) |
| **All-Access Bundle v5.0 (Packs 01-06)** (22 MCP Templates / 66 Tools + all STEM Suites) | **`$45` w/ `BUNDLE45`** (`$135` value, `67% OFF`, reg. `$59`) | [Get All-Access Bundle v5.0](https://yibai4.gumroad.com/l/hrtmnw) |
| **ActionBridge All-Access Pass** *(Hosted Remote MCP Pro: Pending billing confirmation — redirected here)* | **`$29` one-time** | [Get `$29` Pass](https://yibai4.gumroad.com/l/axmezq) |
| **Free Python STEM & OAuth 2.1 MCP Starter Pack** (Colab sampler + MCP audits + promo codes) | **`$0+`** (Pay what you want) | [Get Free Pack](https://yibai4.gumroad.com/l/adsbb) |
| **Pack 01 `v3.0` — STEM Visual Explainer Kit** (10 dual-theme 1080p pure-Python scenes) | **`$19` w/ `EARLY19`** (reg. `$29`) | [Get Pack 01](https://yibai4.gumroad.com/l/zndgil) |
| **Pack 02 `v3.0` — AI Physics Referee SymPy Suite** (8 SymPy verifiers + LaTeX Referee + arXiv Preflight) | **`$24` one-time** | [Get Pack 02](https://yibai4.gumroad.com/l/lekie) |
| **Pack 03 `v2.0` — Visual Algorithms & Quantum Wave Suite** (7 pure-NumPy scenes incl. DCT & RANDU FFT) | **`$14` w/ `ALGO14`** (reg. `$19`) | [Get Pack 03](https://yibai4.gumroad.com/l/nvhfdx) |
| **Pack 04 `v2.0` — AP/IB/Olympiad Math & Physics Kit** (6 Spring 2027 `.tex` workbooks + PDFs) | **`$14` w/ `CALC14`** (reg. `$19`) | [Get Pack 04](https://yibai4.gumroad.com/l/evgdqu) |
| **Pack 05 `v2.0` — Dual-Theme Motion PPTX Pack** (2 decks, 232 native F5 animations) | **`$9` w/ `DECK9`** (reg. `$15`) | [Get Pack 05](https://yibai4.gumroad.com/l/gngmvv) |

---

*Built by **ActionBridge Labs x Yibai Studio** (`yibai2175@gmail.com`). Open-source repositories are MIT-licensed.*
