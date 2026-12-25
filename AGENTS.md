# AGENTS.md — yibai2175-ai

Repository rules for AI coding agents editing this GitHub profile repository.

## 1. Architecture & Key Paths
- `README.md`: Single-file GitHub profile showcase indexing ActionBridge Labs / Yibai Studio live endpoints (`/playground`, `/lab`, `/showcase`, `/claim`), 52-server MCP benchmark metrics, MIT repositories, EN/JP browser tools, and Gumroad storefront links.
- No build pipeline, package manifest, or runtime code lives in this repo.

## 2. Verification Commands
- Preview structural diff before committing: `git diff -- README.md`
- Verify no stray files were added: `git status --short`
- Check Markdown links have non-empty targets: `rg -n '\]\(\)' README.md` (expect no matches)

## 3. Non-Negotiable Invariants
- **Single-source accuracy**: Update metrics, tool counts, and repo claims in `README.md` only when backed by verified test/CI outputs; never fabricate benchmark numbers or badges.
- **Pricing wording**: Keep product offers strictly one-time; never introduce retired monthly subscription wording.
- **Public OPSEC hygiene**: Never commit internal Drive IDs, private emails/drafts, local filesystem paths, credentials, or personal identifying info.
- **Minimal diffs**: Do not rewrite unrelated sections or strip working visual previews and EN/JP links.
