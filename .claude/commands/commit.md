---
description: Analyze code changes, create atomic commits with clear messages, and maintain clean git history. Security check required before commit.
allowed-tools: Bash(git:*), Read, Glob, Grep
argument-hint: [task name or commit message hint]
model: opus
---

# Git Commit Manager

**Core Principles**: Security first → Atomic commits → Clear messages

---

## Current Git Status (Auto-collected)

- **Changed files**: !`git status --short`
- **Current branch**: !`git branch --show-current`
- **Recent 5 commits**: !`git log --oneline -5`
- **Staged changes**: !`git diff --cached --stat`
- **Unstaged changes**: !`git diff --stat`

---

## User-Provided Task/Hint

> $ARGUMENTS

---

## Security Checklist (Required Before Commit)

### Never Commit These Files
| Category | Pattern | Risk |
|----------|---------|:----:|
| **Environment** | `.env*`, `*.env`, `.env.*.local` | HIGH |
| **Credentials** | `*credentials*.json`, `*secret*.json`, `*.pem`, `*.key` | HIGH |
| **Cloud** | `terraform.tfstate*`, `*-service-account.json`, `.dev.vars` | HIGH |

### Secret Patterns in Code (Regex)
| Target | Pattern |
|--------|---------|
| AWS Access Key | `AKIA[0-9A-Z]{16}` |
| GitHub Token | `ghp_[0-9a-zA-Z]{36}` |
| Private Key | `-----BEGIN (RSA\|EC)?PRIVATE KEY-----` |

### If Sensitive Data Found
1. Unstage: `git reset HEAD <file>`
2. If already pushed: Rotate keys/tokens immediately → Clean history with `git filter-repo`

---

## Commit Message Rules

### Basic Structure
```
{type}({scope}): {summary (50 chars max)}

{body - explain why and context}

Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>
```

### Commit Types
| Type | Purpose | Type | Purpose |
|------|---------|------|---------|
| `feat` | New feature | `fix` | Bug fix |
| `refactor` | Code improvement | `style` | Style changes |
| `docs` | Documentation | `test` | Add tests |
| `chore` | Build/config | `hotfix` | Urgent fix |

### Special Commits
- **Revert**: `revert: {reverted commit summary}`
- **Breaking**: `feat!: {change}` or `BREAKING CHANGE:` in body

---

## Workflow

### Standard Process

1. **Analyze changes** - Review "Current Git Status" above to understand changes
2. **Security check** - Scan for sensitive files/patterns (never commit these files)
3. **Logical grouping** - Determine atomic commit units
4. **Stage** - `git add` only related files
5. **Write commit message** - Follow the rules above
6. **Execute commit** - Use HEREDOC format
7. **Verify result** - `git log -1` to confirm

### Commit Example (HEREDOC)
```bash
git commit -m "$(cat <<'EOF'
feat(editor): add drag and drop component

Enable repositioning elements via mouse drag in the editor.
Uses react-dnd library.

Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>
EOF
)"
```

### Commit Principles
| Principle | Description |
|-----------|-------------|
| **Separate by feature** | Different features = separate commits |
| **Separate by type** | Don't mix fix, feat, refactor |
| **Separate by scope** | Split frontend/backend changes |
| **Atomic commits** | Each commit shouldn't break the build |

---

## Error Handling

| Situation | Command |
|-----------|---------|
| Undo commit (before push) | `git reset --soft HEAD~1` |
| Undo completely (before push) | `git reset --hard HEAD~1` |
| Revert (after push) | `git revert <commit-hash>` |
| Amend message only | `git commit --amend -m "new message"` |

---

## Git Safety Protocol (Important)

- **NEVER** modify git config
- **NEVER** run destructive commands (push --force, hard reset) without user request
- **NEVER** skip hooks (--no-verify, --no-gpg-sign) unless explicitly requested
- **NEVER** force push to main/master (warn if requested)
- **AVOID** git commit --amend (use only when conditions are met)

---

**Remember**: Security first, atomic commits, clear messages
