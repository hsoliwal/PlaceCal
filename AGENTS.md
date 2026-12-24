## AI Agent Configuration

This file configures AI coding assistants for PlaceCal. Review the context file at @doc/ai/context.md

## Verification Rules

- **Never claim a fix worked until you've actually verified it** - Take a screenshot, look at it carefully, and compare before/after.
- **When the user says something is wrong, believe them** - Trust the user over your assumptions.
- **Debug properly** - If a fix doesn't work, investigate why rather than assuming it did.

## Environment Config

Staging runs its own `config/environments/staging.rb`, a near-duplicate of `production.rb`. Shared logging lives in `config/log_config.rb` (called from both); other production env config (caching, mailers, storage) still must be mirrored in `staging.rb` or it won't reach staging.

## Development URLs

The admin interface uses a subdomain. Access it at:

- **Admin**: http://admin.lvh.me:3000
- **Public site**: http://lvh.me:3000

Note: `lvh.me` resolves to localhost but allows subdomain routing to work.

## Visual Verification

Claude Code's preview tools (`preview_screenshot`, `preview_snapshot`, etc.) do NOT work with `lvh.me` URLs. Use the **Chrome integration** (Claude in Chrome MCP tools) for visual verification instead — navigate to `lvh.me:3000` in a real browser tab.

## Development Server

You can restart the dev server whenever needed without prompting. Use:

```bash
pkill -9 -f "rails|puma|foreman" 2>/dev/null
rm -rf tmp/cache/assets  # if asset issues
bin/dev > /tmp/placecal-dev.log 2>&1 &
```

<!-- m3scale-mop-lock:begin -->
## M3Scale protocol for Machine-Oriented Programming

M3Scale is the scaffolding protocol for Machine-Oriented Programming. FLLDCIM is how the machine moves through it. Apply this protocol to source transformations in this repository.

1. Inventory the project, module, package, file and code element. Identify the observable contract before editing. Extract cohesive private atoms where the caller can compose them while preserving results, effects, evaluation order, exceptions and resource ownership.
2. Prepare independent files in parallel from a sealed baseline. Apply passes serially within each file. Give each pass a bound and record its fixed point, refusal or remaining obligation.
3. Resolve dependencies and affected consumers, including same-package calls and relevant runtime bindings. Use normalized logic hashes, structural hashes and SimHash to nominate reuse. Record pattern roles and the evidence for substitution.
4. Before accepting the combined edits, check each consumer assumption against its provider’s declared guarantees. Bind the combined verification result to the exact source revisions and dependency context. Hold changes with stale or incomplete evidence. Use the repository’s existing review and verification gates for publication.

Policy ID `SYNEXIA-MOP-SDK-CORE-INVARIANTS-1`. Canonical clause SHA-256 `9e649643fd9672b47f0536c4df4394f7bf4b25cce39c4513ae2f439527e80a73` at Synexia revision `43223a4d8673a6c9325de94c28685ee19d27f562`. This local instruction records adoption. Verification of a particular transformation requires its own evidence.
<!-- m3scale-mop-lock:end -->
