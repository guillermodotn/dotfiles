---
name: git-workflow
description: Git conventions — conventional commits, GitLab MR workflow, branch strategy
---

## Git Workflow

### Commit Messages
- Use conventional commits: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`
- Keep subject line under 72 characters
- Use imperative mood ("add feature" not "added feature")
- Body is optional — use for "why", not "what"

### Branching
- Feature branches from `main` or `develop`
- Branch names: `feat/short-description`, `fix/issue-id`
- Rebase onto target before merging

### GitLab
- Remote is at `gitlab.cee.redhat.com`
- Use `glab` CLI for MR operations
- MR titles follow conventional commit format
- MR descriptions include a Summary section with bullet points

### Review
- Self-review diff before pushing
- Check for accidental debug code, secrets, or TODO leftovers
- Run linter and tests before pushing
