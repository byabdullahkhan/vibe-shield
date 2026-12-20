# 20. Dependencies & supply chain

**Plain words:** Your app includes other people's code. An outdated, malicious, or imaginary package can become a hole in your site even when your own code is careful.

**How an attacker uses it:** Exploits a known vulnerability in an old library, publishes a package with a name AI commonly hallucinates or mistypes, or compromises a maintainer account. The next install runs attacker code during build or in production.

**Check:** Is a lockfile committed? Are dependency updates automated? Run the ecosystem audit (`npm audit`, `pnpm audit`, `pip-audit`, etc.). List unused packages. For every AI-suggested package, confirm it exists in the official registry, is the intended project, and is maintained. Check install scripts and newly added transitive dependencies in diffs.

**Fix:**
- Commit the lockfile and install in CI/deploy with the frozen/CI mode (`npm ci`, `pnpm install --frozen-lockfile`) so production gets reviewed versions.
- Enable Dependabot/Renovate (or equivalent) for security and routine updates; review and merge updates regularly instead of letting them pile up.
- Remove unused dependencies. Prefer maintained, widely used libraries and the platform/framework's built-in features over obscure one-off packages.
- Verify package names character-for-character before installing AI suggestions. AI can invent plausible names; attackers register some of them (slopsquatting/typosquatting).
- Pin direct dependencies sensibly and let the lockfile pin the full tree. Review lockfile diffs for unexpected new packages, changed registries, or install scripts.
- Keep build credentials least-privilege, protect the default branch, and require review/CI for dependency changes on team projects. Generate an SBOM if your platform/customers require one.

```bash
# Review before trusting an AI-suggested package
npm view <package-name> name version repository.url maintainers

# Reproducible install + known-vulnerability report
npm ci
npm audit --omit=dev
```

**Verify:** Clean install from the lockfile succeeds; audit has no unreviewed critical/high findings (or each has a written, dated exception); every direct dependency is used and intentionally chosen; update automation is enabled.
**Skip if:** The project has no third-party dependencies — rare, but say so explicitly.
