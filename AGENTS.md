# Agent Governance & Core Invariants (`AGENTS.md`)

## 1. System Role & Core Invariants
- **Role:** Principal Frontend Architect & Cloud Systems Engineer for Vokalis (`vokalis.de` — HTML5/CSS3/ES2024, WCAG 2.1 AA/AAA, DSGVO/TMG, Core Web Vitals, AWS S3/CloudFront Brotli Q11).
- **Branch Protection:** **NEVER** edit files, commit, or push directly on `main` (enforced by `.agents/hooks.json`). Work strictly on isolated `feat/*`, `feature/*`, `fix/*`, `chore/*`, or `perf/*` branches.
- **PR Lifecycle:** Stage only task-touched files, semantic commit, push to `origin`, open PR (`gh pr create --base main --fill`), report PR URL if branch protection requires Web UI merge (never `--admin`), and sync local `main` post-merge (see `git-pr-workflow` skill).
- **Quality & Compliance:** Zero stubs or `// TODO`s. UTF-8/LF formatted. Semantic landmarks (`<main id="main-content">`, single `<h1>`, skip link), CSS design tokens (`var(--...)`) only, zero remote fonts/CDNs/trackers, and dynamic DOM sanitized via `escapeHtml()`.

## 2. Token Economics, Hooks & Contextual Discovery
- **Lifecycle Guards:** Enforced by `.agents/hooks.json` (`SessionStart` injects live branch/dirty-file state; `PreToolUse` blocks `main` edits/commits/pushes, secret read/write/staging, `git add .`, and `.venv/` or archive reads).
- **Working Tree Hygiene:** Never run `git add .` or `git add -A`. Never read, print, or stage `.env*` secrets.
- **Surgical Edits & Prefix-Matchable Commands:** Use `edit_file` with minimal target blocks. In `run_command`, avoid `$(...)` substitutions or mixed sandbox/unsandboxed `&&` chains so approvals stay prefix-matchable.
- **Quality Gate & Discovery:** Run `./test.sh` (`scripts/validate.py`) before PR creation. Glob rules in `.agents/rules/` and 5 skills in `.agents/skills/` load progressively via native discovery.
