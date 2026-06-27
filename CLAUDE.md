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

## Deploy

- **URL:** https://tmytnk0914-creator.github.io/task-board/
- **Method:** GitHub Actions (`peaceiris/actions-gh-pages`) → `gh-pages` branch
- Push to `main` triggers automatic deployment

## Tech Stack

| Layer | Technology |
|---|---|
| UI framework | React 18 |
| Build tool | Vite 5 |
| Language | JavaScript (JSX) |
| Styling | Plain CSS (per-component `.css` files) |
| State | `useState` / `useEffect` (no external store) |
| Persistence | `localStorage` |
| CI/CD | GitHub Actions |
| Hosting | GitHub Pages |

## Naming Conventions

### Components
- PascalCase for component files and function names: `TaskItem.jsx`, `function TaskItem()`
- One component per file

### CSS
- kebab-case for class names: `.task-item`, `.add-btn`, `.empty-message`
- Component styles live in a same-named `.css` file: `App.jsx` → `App.css`

### Variables & Functions
- camelCase: `inputValue`, `addTask`, `toggleTask`, `deleteTask`
- Event handlers prefixed with `handle`: `handleKeyDown`
- Boolean state prefixed with a descriptive adjective: `completed`

### Constants
- SCREAMING_SNAKE_CASE for module-level constants: `STORAGE_KEY`

## Development Notes

- Working directory: `c:\Users\tmytn\OneDrive\ドキュメント\task-board`
- Platform: Windows 11, PowerShell primary shell
- Dev server: `npm run dev` → http://localhost:5173
