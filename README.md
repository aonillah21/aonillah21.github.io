# aonillah21.github.io

Personal portfolio built with **Hugo Extended** (`0.171.0`).

## Branching & Deployment Workflow

```text
development (Hugo source) ─▶ GitHub Actions (hugo --minify --gc) ─▶ build (compiled static site) ─▶ manual merge commit ─▶ master (GitHub Pages root)
```

- **`development`**: Source code (`hugo.yaml`, `data/`, `content/`, `layouts/`, `assets/`, `static/`, `.github/workflows/`). `public/` is excluded via `.gitignore`.
- **`build`**: Compiled static output only (automatically updated by GitHub Actions on pushes to `development`).
- **`master`**: Production branch served by GitHub Pages from `/` (root).

> **Deployment rule:** Always review diffs between `master` and `build`, and merge `build` into `master` using a **merge commit** (avoid Squash and merge or Rebase and merge) so branch ancestry stays intact. Never merge `development` directly into `master`.

## Editing Portfolio Content

- **Profile, hero, marquee, capabilities, skills, contact, footer:** [`data/portfolio.yaml`](data/portfolio.yaml)
- **Projects:** Markdown files under [`content/projects/`](content/projects/)

## Local Development

Requires **Hugo Extended `0.171.0`**:

```powershell
# Preview locally with live reload
hugo server -D

# Production build check (matches CI)
hugo --minify --gc
```

For full step-by-step instructions in Indonesian:
- Local check, build, and GitHub Pages deployment: [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)
- Editing portfolio data, projects, theme, and assets: [CONTENT_GUIDE.md](CONTENT_GUIDE.md)
