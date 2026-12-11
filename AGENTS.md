# axiom-thoughts

A writing site built with Astro (+ React components).

## Build and deploy
- `npm ci`, then `npm run dev` or `npm run build` (output in `dist/`).
- `npm run check` validates post frontmatter; it also runs automatically before every build.
- **Pushing to `main` deploys** to GitHub Pages (`.github/workflows/deploy.yml`). Needs explicit approval.

## Project notes
- `README.md` is still the Astro starter text; don't rely on it.
- Don't commit `dist/` or `.astro/` changes by hand; they are build output.

## Rules
- Follow `~/.codex/AGENTS.md` (workflow, close-out, disk budget). These notes only add project specifics.
- Branch work goes in `~/Projects/.worktrees/<repo>/<task>`, not in the main checkout.
