# Security

Report vulnerabilities privately to stevenfackley@gmail.com. Do not open public issues for unpatched vulns.

## Guarantees
- No telemetry SDKs. No static AWS keys. OIDC only.
- Secrets never committed. `.env.example` documents names; real values live in GitHub Secrets.
- Claude Code hook (`.claude/hooks/pre-commit-secret-scan.ps1`, PreToolUse on `git commit`) blocks a commit when any pending change (staged, unstaged or untracked) adds a key pattern. A `git commit` run outside Claude Code is not scanned. `scripts/scan-secrets.ps1` (run by `/ship`) scans every tracked file and every new file that is not ignored, except `.env.example`, `docs/**`, `.claude/**`, `.agents/**`, `skills/**` and the scanner itself. CI's `secret-scan` job uses the same leave-outs.
- Branch protection requires `ci` and `secret-scan` green.

## Dependencies
- Dependabot grouped monthly (minor/patch; majors arrive alone).
- CI fails on `npm audit` high/critical.

## Runtime
- Runs as non-root (`astro:1001`).
- HTTPS termination at edge (EC2 via nginx).
