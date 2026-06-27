# CLAUDE.md

## Project Overview

Task board application for managing tasks.

## Git Operations

### Push on Every Change

After every code change, commit and push to GitHub immediately:

```bash
git add <changed-files>
git commit -m "description of change"
git push origin main
```

- Never batch multiple unrelated changes into one commit
- Commit messages should describe the "why", not just the "what"
- Push immediately after committing — do not let local commits accumulate

### Commit Message Format

```
<type>: <short description>

<optional body explaining why, not what>
```

Types: `feat`, `fix`, `refactor`, `style`, `docs`, `test`, `chore`

### Branch Strategy

- `main` is the default working branch
- For significant features, create a feature branch and open a PR

## Development Notes

- Working directory: `c:\Users\tmytn\OneDrive\ドキュメント\task-board`
- Platform: Windows 11, PowerShell primary shell
