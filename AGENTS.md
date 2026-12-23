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

## Priority 0 — M3Scale / Machine-Oriented Programming code-entry invariant (owner-locked 2026-12-06)

Every change that enters this repository follows owner invariant **SYNEXIA-OWNER-LOCK-M3SCALE-MOP-1**, kept in the private Synexia convergence workspace. M3Scale is the scaffolding protocol for Machine-Oriented Programming, and FLLDCIM is how the machine moves through it.

- **Downward:** project → module → package → file → code element. Extract cohesive behavior into private atoms so each upstream method reads as a composition of private and public atoms, and keep its contract unchanged. Cohesion matters more than line count.
- **Across:** independent files may be transformed in parallel. The unit of independence is the **sealed contract**: API/ABI, behavior, exceptions, state, ordering, concurrency, serialization and resources. A change that crosses it is widened to the parent and verified there.
- **Upward:** rebuild dependencies from imports, then resolved symbols, then runtime evidence. Exact, normalized-logic, structural and SimHash fingerprints nominate reuse candidates. They never prove equivalence.
- **Code becomes protocol:** an admitted atom states what it requires, guarantees and can affect, and what evidence makes substitution safe. Unrecognized structure is recorded as typed residue, never guessed.
- **Parallel candidates, serial truth:** workers produce candidates and proofs. Only verified changes advance shared state, through serial admission and merge commits. No model or agent certifies its own output.
- **Verification order:** diff → linter → compile → tests → runtime. Results are recorded literally as PASS, FAIL, HOLD or NOT_RUN.
- **History decides:** inventory history and every PR state before changing an owner, preserve the additive superset, and restore lost code from exact history.

Existing license, provenance, custody and repository-specific rules stay in force. This pointer is a policy record, not evidence that any code has already been transformed or verified.
