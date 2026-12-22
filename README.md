# ActionBridge Labs x Yibai Studio

[![MIT Repos CI](https://img.shields.io/badge/MIT%20Repos%20CI-18%2F18%20green-22c55e.svg)](#1818-green-ci-open-source-mit-repositories)
[![RFC 9728 Probe](https://img.shields.io/badge/RFC%209728%20Probe-7%2F7%20PASS-0ea5e9.svg)](https://github.com/yibai2175-ai/mcp-rfc9728-probe)
[![ActionBridge Tests](https://img.shields.io/badge/ActionBridge%20Tests-56%2F56%20passing-16a34a.svg)](https://github.com/yibai2175-ai/actionbridge-mcp)
[![Free Browser Tools](https://img.shields.io/badge/Browser%20Tools-19%2F19%20verified-6366f1.svg)](#1919-browser-verified-free-zero-backend-tools)
[![Case Studies](https://img.shields.io/badge/Buyer%20Case%20Studies-2%20bilingual%20(EN%2FJP)-f59e0b.svg)](#verified-visual-previews--case-studies)

**OAuth 2.1 Remote MCP Infrastructure, MCP Security Auditing, Portable `SKILL.md` Migration Tooling & Deterministic STEM Visual Physics.**

We help engineering teams migrate retired **Custom GPT Actions** and personal **Gemini Gems** into 2026-compliant **OAuth 2.1 (PKCE `S256` + RFC 9728) Streamable HTTP MCP Servers**, and build zero-TeXLive **SymPy-verified physics animations**, **deterministic LaTeX linters**, and **60fps interactive browser labs**.

- **Verified Engineering Proof:** **`18/18` green-CI MIT repos** · **`7/7` RFC 9728 probe PASS** · **`56/56` ActionBridge tests** · **`19/19` browser-verified free tools** · **`2` bilingual buyer case studies**
- **Workbench:** https://actionbridge-mcp-hf3mflzhvq-de.a.run.app
- **Interactive STEM Lab `v6.5` (24 Models):** https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/lab
- **1080p Showcase:** https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/showcase
- **Order Claim & License Vault:** https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/claim
- **84-Page GEO Hub & `19/19` Free Tools:** [yibai2175-ai.github.io/tools/](https://yibai2175-ai.github.io/tools/) | [JP Tools (`/jp/tools/`)](https://yibai2175-ai.github.io/jp/tools/) | [Guides Hub](https://yibai2175-ai.github.io/guides/) | [`/llms.txt`](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/llms.txt)
- **Storefront:** [yibai4.gumroad.com](https://yibai4.gumroad.com)
- **Contact:** `yibai2175@gmail.com`

---

## Live Playground, 40-Server 2026 Benchmark & Free Middleware Generator

- **Live MCP Playground (12 Tools, Zero Key):** [actionbridge-mcp-hf3mflzhvq-de.a.run.app/playground](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/playground) — run JSON-RPC 2.0 `initialize`, `tools/list`, and all 12 read-only audit tools directly in the browser (`7/7` RFC 9728 PASS).
- **40-Server 2026 MCP Compliance Benchmark:** [yibai2175-ai.github.io/reports/mcp-2026-compliance-benchmark/](https://yibai2175-ai.github.io/reports/mcp-2026-compliance-benchmark/) — empirical live probe across **40 remote MCP servers** (28 OAuth, 12 public; **`182/286` PASS = `63.6%`**, **`3/40` perfect `7/7`**: `ActionBridge MCP`, `WorkOS`, `Firecrawl`; **`85.0%`** (`34/40`) missing `Mcp-Session-Id` expose header, **`57.5%`** (`23/40`) failing `OPTIONS` preflight, **`55.0%`** (`22/40`) failing `/mcp/` trailing-slash safety; **`23.7%`** saveable token bloat across the 10-public-server subset, mean `66.2/100`, median `72.0/100`).
- **Free CORS / HTTP 308 / RFC 9728 Middleware Generator:** [yibai2175-ai.github.io/tools/mcp-cors-308-middleware-generator/](https://yibai2175-ai.github.io/tools/mcp-cors-308-middleware-generator/) — copy-paste Express (Node 22), Cloudflare Worker, and FastAPI/Starlette fixes.
- **Verified Gumroad Offerings:** [Pack 06 — Production MCP & OAuth 2.1 Server Kit](https://yibai4.gumroad.com/l/wzhtph) · [48h MCP Migration Sprint](https://yibai4.gumroad.com/l/tzjabr) · [All-Access Mega-Bundle](https://yibai4.gumroad.com/l/hrtmnw)

---

## Verified Visual Previews & Case Studies

| Pillar | Visual Preview | Bilingual Buyer Case Study |
| :--- | :--- | :--- |
| **OAuth 2.1 Remote MCP Migration (`7/7` RFC 9728 PASS, `56/56` tests)** | ![ActionBridge MCP: Custom GPTs & Gemini Gems to OAuth 2.1 Remote MCP Servers](https://yibai2175-ai.github.io/assets/devto/fig_5306139.png) | **48h Stripe Custom GPT → MCP:** [English](https://yibai2175-ai.github.io/case-studies/stripe-gpt-to-mcp-48h/) · [Japanese](https://yibai2175-ai.github.io/jp/case-studies/stripe-gpt-to-mcp-48h/) |
| **SymPy-Verified Pure-Python STEM Physics (Zero TeXLive)** | ![Elliptic Curve Group Law and Hofstadter Butterfly Fractal Spectrum in Pure Python](https://yibai2175-ai.github.io/assets/devto/fig_5331726.png) | **STEM Physics Explainer Reel:** [English](https://yibai2175-ai.github.io/case-studies/stem-physics-explainer-reel/) · [Japanese](https://yibai2175-ai.github.io/jp/case-studies/stem-physics-explainer-reel/) |

---

## Live Public Remote MCP Server (`v2.2.0` — Zero API Key)

Connect directly via Streamable HTTP at **`https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/mcp`**:

```bash
claude mcp add --transport http actionbridge https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/mcp
```

Exposes **12 deterministic read-only tools**:

| Tool | Purpose |
| :--- | :--- |
| `diagnose_openapi_mcp_migration` | 9-check OpenAPI 3.x / Custom GPT / Gem compliance audit & readiness score |
| `convert_gpt_prompt_to_skill_md` | Sanitize retired GPT/Gem prompts into portable `SKILL.md` + `.mcp.json` |
| `audit_rfc9728_config` | Validate RFC 9728 Protected Resource Metadata, `WWW-Authenticate` & PKCE `S256` setup |
| `audit_mcp_tool_security` | 10-check MCP tool-poisoning, hidden HTML/base64, SSRF, secret & `dry_run` security scanner |
| `audit_mcp_token_budget` | 8-check MCP schema token-bloat, pagination, depth & multi-server overload auditor |
| `diagnose_mcp_client_config` | 9-check Claude Desktop / Cursor / Claude Code `.mcp.json` validator & SSE/secret auditor |
| `diff_mcp_tool_schemas` | Compare MCP `tools/list` snapshots for SemVer breaking changes & prompt-injection drift |
| `audit_bibtex_citations` | Parse `.bib`/`.tex` for hallucinated DOIs, bad syntax, duplicate keys, missing `\cite{}` & auto-fix |
| `audit_si_units_latex` | 8-check physics/engineering SI unit hygiene linter & auto-fixer (`\mathrm{}` / `siunitx`) |
| `audit_physics_latex` | Deterministic 9-check 3-state (`VERIFIED` / `REFUTED` / `UNDECIDED`) LaTeX equation referee |
| `autofix_physics_latex` | One-click deterministic LaTeX repair for differentials, delimiters, labels & constants |
| `generate_mcp_migration_plan` | Step-by-step OAuth 2.1 + RFC 9728 remote MCP migration roadmap |

RFC 9728 metadata: https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/.well-known/oauth-protected-resource

---

## 18/18 Green-CI Open-Source MIT Repositories

Every repository below runs automated GitHub Actions CI (`ci.yml`) on push/PR and embeds verified live previews in its `README.md`.

| Repository | Stack | What It Does |
| :--- | :--- | :--- |
| [`actionbridge-mcp`](https://github.com/yibai2175-ai/actionbridge-mcp) | Node 22 / Express | Live 12-tool `/mcp` server (`v2.2.0`), 24-model `/lab v6.5`, BYOK workbench & OpenAPI linter |
| [`mcp-schema-diff`](https://github.com/yibai2175-ai/mcp-schema-diff) | Node 22 / Action | Zero-dep MCP `tools/list` breaking-change & prompt-injection drift CI guard (`v1.0.0`, CI green) |
| [`bibtex-citation-auditor`](https://github.com/yibai2175-ai/bibtex-citation-auditor) | Python / Action | Zero-dep `.bib`/`.tex` hallucinated-DOI detector, `\cite{}` cross-ref linter & `--autofix` (`v1.0.0`, CI green) |
| [`mcp-security-audit`](https://github.com/yibai2175-ai/mcp-security-audit) | Node 22 / Action | 10-check MCP tool-poisoning, SSRF, static secret & `.mcp.json` audit CLI (`v1.0.0`) |
| [`mcp-token-budget-guard`](https://github.com/yibai2175-ai/mcp-token-budget-guard) | Node 22 / Action | 8-check MCP schema token-budget, pagination & multi-server bloat CLI (`v1.0.0`) |
| [`mcp-client-config-doctor`](https://github.com/yibai2175-ai/mcp-client-config-doctor) | Node 22 / Action | 9-check Claude Desktop / Cursor / `.mcp.json` validator & `--fix` auto-repair (`v1.0.0`) |
| [`mcp-server-benchmark`](https://github.com/yibai2175-ai/mcp-server-benchmark) | Node 22 / Action | Streamable HTTP MCP latency (`p50/p95/p99`), payload tokens & SLA CLI (`v1.0.0`) |
| [`openapi-to-mcp-ts`](https://github.com/yibai2175-ai/openapi-to-mcp-ts) | Node 22 / TS / Action | Zero-dependency OpenAPI 3.0/3.1 JSON/YAML to `tools.json`, Zod schemas & `/mcp` handler (`v1.0.0`) |
| [`custom-gpt-to-skill-md`](https://github.com/yibai2175-ai/custom-gpt-to-skill-md) | Node 22 CLI | Convert Custom GPT exports & Gemini Gems into `SKILL.md`, `CLAUDE.md`, Cursor `.mdc` & `.mcp.json` |
| [`mcp-rfc9728-probe`](https://github.com/yibai2175-ai/mcp-rfc9728-probe) | Node 22 / Action | Probe remote MCP endpoints for RFC 9728 metadata, `401 WWW-Authenticate`, PKCE `S256` & CORS |
| [`mcp-oauth21-starter`](https://github.com/yibai2175-ai/mcp-oauth21-starter) | Node 22 / CF Workers | Zero-dependency OAuth 2.1 (PKCE `S256` + RFC 9728) Streamable HTTP MCP server starter |
| [`physics-latex-referee`](https://github.com/yibai2175-ai/physics-latex-referee) | Node 22 / Action | Deterministic 9-check 3-state physics LaTeX linter, auto-fixer CLI & GitHub Action |
| [`sympy-physics-verifier`](https://github.com/yibai2175-ai/sympy-physics-verifier) | Python / SymPy / Action | Symbolic verifier for SI dims, 1D SSH winding, Lindblad CPTP & Mohr/Euler buckling (`v1.0.0`) |
| [`stem-animation-qa-cli`](https://github.com/yibai2175-ai/stem-animation-qa-cli) | Python / Action | 5-module QA CLI for LaTeX mathtext, 16:9/9:16 safe zones, audio dBFS & glyphs (`v1.0.0`, CI green `df404c6`) |
| [`arxiv-latex-preflight`](https://github.com/yibai2175-ai/arxiv-latex-preflight) | Python / Action | 10-check arXiv LaTeX submission preflight linter & GitHub Action (`v1.0.0`) |
| [`latex-si-units-auditor`](https://github.com/yibai2175-ai/latex-si-units-auditor) | Python / Action | 8-check SI unit & `siunitx` LaTeX linter + `--fix` auto-repair (`v1.0.0`) |
| [`python-stem-physics-animations`](https://github.com/yibai2175-ai/python-stem-physics-animations) | Python / NumPy / SymPy | Parametric pure-Python physics & math visual animations (zero TeXLive, `v1.3.0`) |
| [`visual-algorithms-python`](https://github.com/yibai2175-ai/visual-algorithms-python) | Python / NumPy | 8x8 2D DCT, Fourier epicycles, double-slit wave interference & quantum phasors (`v1.2.0`) |

---

## Interactive STEM Lab `v6.5` (24 Models, 60fps Canvas)

Open **[`/lab`](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/lab)** in any browser (zero install, **Dark Cinema** & **Lecture Paper** themes, `?model=&theme=` deep links, **1920x1080 PNG** & **5s WebM** export):

1. **Photonic Time-Reflection** (`?model=photonic`)
2. **Joukowsky Airfoil Lift** (`?model=joukowsky`)
3. **Shifted Extrema & Conic Focal Chords** (`?model=calculus`)
4. **8x8 2D Cosine Basis Reconstruction** (`?model=dct`)
5. **Quantum Bloch Sphere & Lindblad Decoherence** (`?model=bloch`)
6. **1D Topological SSH Winding & `N=16` Edge Zero-Modes** (`?model=ssh`)
7. **Hofstadter Butterfly Fractal Spectrum** (`?model=hofstadter`)
8. **Elliptic Curve Group Law (`y^2 = x^3 + ax + b`)** (`?model=ecc`)
9. **Mohr's Circle & Euler Column Buckling** (`?model=mohr`)
10. **Neural Saddle Point Escape (SGD vs. Momentum)** (`?model=saddle`)
11. **Double Pendulum Chaos (Twin RK4)** (`?model=double_pendulum`)
12. **Complex Fourier Epicycles (DFT `N=1..32`)** (`?model=fourier_epicycles`)
13. **Lorenz Strange Attractor Chaos (Twin RK4)** (`?model=lorenz_attractor`)
14. **2D Double-Slit Optical & Quantum Wave Interference** (`?model=wave_interference`)
15. **Schwarzschild Gravitational Lensing & Photon Sphere (RK4 Binet)** (`?model=black_hole_lensing`)
16. **Coupled Harmonic Oscillators, Normal Modes & Beats** (`?model=coupled_oscillators`)
17. **1D Yee-Grid FDTD Maxwell EM Wave & Dielectric Slab** (`?model=maxwell_em_wave`)
18. **Quantum Harmonic Oscillator Eigenstates & Coherent State** (`?model=quantum_harmonic_oscillator`)
19. **2D Lamb-Oseen Vortex Dipole & Co-Rotating Merger** (`?model=navier_stokes_vortex`)
20. **1D Unitary Split-Step Quantum Tunneling Barrier** (`?model=schrodinger_tunneling`)
21. **2D Symplectic Three-Body Choreography (Figure-8 / L4-L5)** (`?model=kepler_three_body`)
22. **2D Metropolis Ising Ferromagnet Phase Transition** (`?model=ising_2d_phase_transition`)
23. **Foucault Pendulum & Coriolis Precession (RK4 Rotating Frame)** (`?model=foucault_pendulum_coriolis`)
24. **2D Karman Vortex Street (D2Q9 BGK Lattice-Boltzmann CFD)** (`?model=navier_stokes_karman_vortex`)

---

## 19/19 Browser-Verified Free Zero-Backend Tools

Available in English at **[`/tools/`](https://yibai2175-ai.github.io/tools/)** and Japanese at **[`/jp/tools/`](https://yibai2175-ai.github.io/jp/tools/)** (100% client-side, zero uploads):

| Tool | What It Generates / Checks |
| :--- | :--- |
| [MCP Schema Diff](https://yibai2175-ai.github.io/tools/mcp-schema-diff/) | Side-by-side `tools/list` SemVer breaking-change & prompt-injection drift detector |
| [BibTeX Citation Auditor](https://yibai2175-ai.github.io/tools/bibtex-citation-auditor/) | Hallucinated-DOI detector, `\cite{}` cross-ref checker & 1-click AutoFixed `.bib` |
| [MCP Security Scanner](https://yibai2175-ai.github.io/tools/mcp-security-scanner/) | 10-check tool-poisoning, hidden HTML/base64, SSRF, secret & `dry_run` auditor |
| [MCP Token Budget Calculator](https://yibai2175-ai.github.io/tools/mcp-token-budget-calculator/) | 8-check schema token-bloat calculator, savings % & JSON report exporter |
| [Fresnel & QHO Calculator](https://yibai2175-ai.github.io/tools/fresnel-and-qho-calculator/) | Snell/Brewster/TIR Fresnel plot + Hermite-Gaussian & coherent state visualizer |
| [MCP Config Doctor](https://yibai2175-ai.github.io/tools/mcp-config-doctor/) | 9-check `.mcp.json` / Cursor / Claude Desktop validator & 1-click Auto-Fixer |
| [arXiv Preflight Checker](https://yibai2175-ai.github.io/tools/arxiv-preflight-checker/) | 10-check arXiv `.tex` submission preflight linter & safe patch preview |
| [MCP Latency & SLA Estimator](https://yibai2175-ai.github.io/tools/mcp-latency-and-sla-estimator/) | Workers vs. Cloud Run vs. Stdio `p50/p95/p99` & monthly token-cost simulator |
| [SI Units LaTeX Checker](https://yibai2175-ai.github.io/tools/si-units-latex-checker/) | 8-check SI unit & `siunitx` linter + 1-click Auto-Fixer |
| [LaTeX Physics Template Generator](https://yibai2175-ai.github.io/tools/latex-physics-template-generator/) | `100/100 VERIFIED` APS/PRB, mechanics, EM & AP/IB `.tex` starter generator |
| [OpenAPI to MCP & Zod Previewer](https://yibai2175-ai.github.io/tools/openapi-to-mcp-preview/) | `tools/list` JSON, safety hints, `dry_run` guard & TypeScript Zod schemas |
| [OAuth 2.1 PKCE `S256` Generator](https://yibai2175-ai.github.io/tools/oauth21-pkce-s256-generator/) | Web Crypto SHA-256 `code_verifier`, `code_challenge`, `state`, auth URL & RFC 9728 JSON |
| [Claude & Cursor MCP Config Builder](https://yibai2175-ai.github.io/tools/claude-cursor-mcp-config-builder/) | `.mcp.json`, `claude_desktop_config.json`, `.cursor/mcp.json` & `claude mcp add` CLI |
| [RFC 9728 Metadata Generator](https://yibai2175-ai.github.io/tools/rfc9728-generator/) | Canonical `/.well-known/oauth-protected-resource` JSON & `401 WWW-Authenticate` header |
| [MCP JSON-RPC 2.0 Tester](https://yibai2175-ai.github.io/tools/mcp-jsonrpc-tester/) | Interactive payload builder for `initialize`, `tools/list` & `tools/call` |
| [`SKILL.md` Converter](https://yibai2175-ai.github.io/tools/skill-md-converter/) | Convert Custom GPT / Gemini Gem instructions to portable `SKILL.md` & `.mdc` |
| [Migration ROI Calculator](https://yibai2175-ai.github.io/tools/migration-roi-calculator/) | Estimate engineering hours saved vs. retired GPT/Gem rebuild cost |
| [Physics LaTeX Checker](https://yibai2175-ai.github.io/tools/physics-latex-checker/) | Client-side 9-check equation drift linter with deterministic auto-fix |
| [SymPy Physics Verifier Cheatsheet](https://yibai2175-ai.github.io/tools/sympy-physics-verifier-cheatsheet/) | Ready-to-run symbolic residual checks for SSH, Haldane, Bloch/Lindblad & mechanics |

---

## Complete 12-SKU Storefront (Gumroad)

Preview everything at **[`/showcase`](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/showcase)** and claim instant downloads via **[`/claim`](https://actionbridge-mcp-hf3mflzhvq-de.a.run.app/claim)**:

| # | Product | Price & Promo Code | Link |
| :--- | :--- | :--- | :--- |
| 1 | **Pack 06 `v6.0` — Production MCP & OAuth 2.1 Server Kit** (22 Templates / 66 Tools, Node 22 + CF Workers) | **`$19` w/ `MCP19`** (reg. `$29`) | [Get Pack 06 v6.0](https://yibai4.gumroad.com/l/wzhtph) |
| 2 | **48h Custom GPT / Gemini Gem -> MCP Migration Sprint** (Done-for-you 1 bridge + RFC 9728 verification) | **`$149` fixed** | [Book Sprint](https://yibai4.gumroad.com/l/tzjabr) |
| 3 | **ActionBridge Migration & BYOK Portal Pass** (Full export bundle + 1 permanent `/p/:slug` portal) | **`$29` one-time** | [Get Pass](https://yibai4.gumroad.com/l/axmezq) |
| 4 | **ActionBridge Hosted Remote MCP Pro** (Up to 10 live `/mcp/:slug` endpoints + 10 BYOK portals) | **`$19/mo`** | [Get Pro](https://yibai4.gumroad.com/l/yjrbd) |
| 5 | **All-Access Mega-Bundle `v5.0`** (Packs 01-06: 22 MCP Templates / 66 Tools + STEM Suites) | **`$45` w/ `BUNDLE45`** (reg. `$59`) | [Get Bundle v5.0](https://yibai4.gumroad.com/l/hrtmnw) |
| 6 | **Pack 01 `v3.0` — STEM Visual Explainer Kit** (10 dual-theme 1080p pure-Python scenes) | **`$19` w/ `EARLY19`** (reg. `$29`) | [Get Pack 01 v3.0](https://yibai4.gumroad.com/l/zndgil) |
| 7 | **Pack 02 `v3.0` — AI Physics Referee SymPy Suite** (8 SymPy verifiers + LaTeX Referee + arXiv Preflight) | **`$24` one-time** | [Get Pack 02 v3.0](https://yibai4.gumroad.com/l/lekie) |
| 8 | **Pack 03 `v2.0` — Visual Algorithms & Quantum Wave Suite** (7 pure-NumPy scenes) | **`$14` w/ `ALGO14`** (reg. `$19`) | [Get Pack 03 v2.0](https://yibai4.gumroad.com/l/nvhfdx) |
| 9 | **Pack 04 `v2.0` — AP/IB/Olympiad Math & Physics Kit** (6 Spring 2027 `.tex` workbooks + PDFs) | **`$14` w/ `CALC14`** (reg. `$19`) | [Get Pack 04 v2.0](https://yibai4.gumroad.com/l/evgdqu) |
| 10 | **Pack 05 `v2.0` — Dual-Theme Motion PPTX Pack** (2 decks, 232 native F5 animations) | **`$9` w/ `DECK9`** (reg. `$15`) | [Get Pack 05 v2.0](https://yibai4.gumroad.com/l/gngmvv) |
| 11 | **Free Python STEM & OAuth 2.1 MCP Starter Pack `v4.0`** (8-Scene Colab + MCP audits + promo codes) | **`$0+`** (Pay what you want) | [Get Free Pack v4.0](https://yibai4.gumroad.com/l/adsbb) |
| 12 | **48h Custom Equation-Driven STEM Animation** (SymPy-verified 1080p reel, `16:9` / `9:16`) | **`$79`** (15s) / **`$149`** (30-45s) | [Commission Reel](https://yibai4.gumroad.com/l/kodakm) |

---

*Built by **ActionBridge Labs x Yibai Studio** (`yibai2175@gmail.com`). Open-source repositories are MIT-licensed.*
