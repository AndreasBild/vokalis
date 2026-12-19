---
name: optimize-context
description: Audit agent context budgets, eliminate rule bloat, run /learn improvements, and align setup with Antigravity Orchestrator, hooks, and cross-repo skill sharing.
---

# Context Optimization & Recursive Self-Improvement Skill

## 1. Context Budget & Hygiene Audit
1. **Root Kernel Budget:** Keep `AGENTS.md` strictly **<= 35 lines** (~400 tokens) with universal invariants only — zero duplicated skill router tables.
2. **Glob-Triggered Rules (`.agents/rules/*.md`):** Keep 3 focused rules with YAML `trigger: glob` frontmatter (`domain-integrity.md`, `security-privacy.md`, `deployment-pipeline.md`).
3. **Progressive Skills (`.agents/skills/*/SKILL.md`):** Keep 5 distinct, non-overlapping skills (`git-pr-workflow`, `html-development`, `optimize-context`, `schema-verification`, `test-suite`).
4. **Deterministic Hooks (`.agents/hooks.json`):**
   - `SessionStart` (`./scripts/session-start.sh`): Live git branch and dirty-file summary once per session.
   - `PreToolUse` (`./scripts/pre-tool-guard.sh`): Blocks `main` edits/commits/pushes, secret read/write/staging, `git add .`, and `.venv/` or archive reads.
5. **Ignore Parity:** Keep `.geminiignore` aligned with `.gitignore` (secrets, `.venv/`, compressed archives).

## 2. Recursive Self-Improvement (`/learn`) & Execution Patterns
- Route 1-line absolute invariants to `AGENTS.md`, glob-scoped contracts to `.agents/rules/`, procedures to `.agents/skills/`, and hard blocks to `.agents/hooks.json`.
- Use Antigravity **Orchestrator** (plan/execute split across Gemini 4 Neon/Carbon & Hydrogen) for multi-step features, `invoke_subagent` for broad audits, and `.agents/skills.json` `inherits` for cross-project skill sharing.
