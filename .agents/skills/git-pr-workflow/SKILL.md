---
name: git-pr-workflow
description: Run the 6-stage git branching, quality gate verification, selective commit staging, PR lifecycle, and post-merge main sync.
---

# Git PR Workflow & Branch Lifecycle Skill

## 1. Six-Stage Lifecycle Execution
1. **Analysis:** Review requirements, tokens (`css/style.css`), DOM handlers (`js/main.js`), and glob rules.
2. **Architecture:** Plan HTML5 landmark structure, verify contrast/a11y, and reuse `:root` tokens.
3. **Branch Isolation:** Never edit or commit on `main` (enforced by `.agents/hooks.json`). Create a topic branch:
   ```bash
   git checkout -b <feat|feature|fix|chore|perf>/<descriptive-name>
   ```
4. **Implementation:** Write clean, complete vanilla code without stubs or placeholders.
5. **Quality Gate:** Run the validation suite:
   ```bash
   ./test.sh
   ```
6. **Selective Staging, PR & Sync:**
   - Never run `git add .` or `git add -A`; never stage `.env` secrets. Stage modified files explicitly:
     ```bash
     git add index.html css/style.css
     git commit -m "feat: add accessibility enhancement to navigation menu"
     git push -u origin <branch-name>
     gh pr create --base main --fill
     ```
   - *(Alternatively use `python3 scripts/create_pr.py`.)*
   - If branch protection permits CLI merge, run `gh pr merge --squash --delete-branch`. If GitHub base branch policy prohibits CLI merge, **never** bypass with `--admin` — report the PR URL for Web UI merge.
   - Once merged, sync local `main` with separate prefix-matchable commands:
     ```bash
     git fetch origin main
     git checkout main
     git merge --ff-only origin/main
     git branch -d <branch-name>
     ```
