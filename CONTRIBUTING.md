# Contributing to Vibe Shield

Thanks for helping vibe coders ship better sites. This repo is instructions
that AI agents follow on behalf of people who may not know the vocabulary —
so clarity is the whole product.

## The one rule

**Plain language first.** If a non-developer can't understand a sentence,
rewrite it. Name the technical term once, then explain it like you'd explain
it to a smart friend.

## Good contributions

- A new security hole AI builders keep producing, with: the pattern, a
  minimal bad example, the exact fix, and how to verify it.
- A fix for a stack not covered yet (new framework, new backend).
- Clearer wording, better examples, dead-link fixes.

## Not a fit

- Product pitches, affiliate links, or "use my SaaS instead" content.
- Fixes that require paid tools when a free path exists.
- Anything with real credentials or user data. Ever.

## How to contribute

1. Open an issue first for anything bigger than a typo, so we agree on shape.
2. Fork, branch, make the change, keep docs in the same structure as the
   existing 36 guides (plain words → how an attacker uses it → check → fix →
   verify → skip-if). If you add or renumber a check, update
   `AGENT-INSTRUCTIONS.md`, `CHECKLIST.md`, `README.md`, the banner, and
   `CHANGELOG.md` in the same PR so counts never disagree.
3. Open a PR and fill in the template.

Small fixes (typos, links) can go straight to a PR.
