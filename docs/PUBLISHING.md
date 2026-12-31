# Publishing TendHome

## Repositories and live location

- Source: `https://github.com/Emmanuel-Esomojumi/tendhome` on `main`.
- Portfolio: `https://github.com/Emmanuel-Esomojumi/emmanuel-esomojumi-portfolio` on `main`.
- Live demo: `https://emmanuel-esomojumi.github.io/emmanuel-esomojumi-portfolio/tendhome/`.
- Keep `index.html`, `style.css`, and `app.js` in sync with the portfolio copy under `public/tendhome/`.
- Add a project record in `src/data/portfolio.ts`, matching case study in `src/data/case-studies.ts`, ID in `FEATURED_IDS` in `src/components/FeaturedProjects.tsx`, a README table row, and custom artwork in `src/components/ProjectArtwork.tsx`.

## Release path

1. Read this file and check both repositories' Git status. Fetch and inspect portfolio `origin/main` before preparing changes.
2. Commit and push the app source to `main`.
3. Copy the three runtime files to `public/tendhome/`. Add the portfolio project with `stage: "Live demo"` and `featured: true`; the case-study slug must match its project ID.
4. Run `npm run build` in the portfolio. Stage only this project's intended files, commit, and push `main` without force.
5. Follow the new Pages run with `gh run list --repo Emmanuel-Esomojumi/emmanuel-esomojumi-portfolio --limit 5`, then `gh run watch <run-id> --repo Emmanuel-Esomojumi/emmanuel-esomojumi-portfolio --exit-status`.

If the remote advances, fetch and inspect before rebasing. Keep the newest portfolio content, reapply only this project's changes, rebuild, and push normally.

## First-release checks

- `node --check app.js` passed after the final source update.
- The portfolio build generated `/projects/tendhome` as a static case study.
- The existing portfolio lint issue also applies here: `Contact.tsx:256` reports an unescaped apostrophe and `postcss.config.mjs` reports a warning. These unrelated files are untouched.
- The GitHub Pages workflow has a non-blocking Node.js 20 to 24 runner warning; deployment still succeeds.

## Workspace Git note

If Git reports `detected dubious ownership` for this new Windows workspace repo, use a command-scoped exception:

```powershell
git -c safe.directory=C:/black_hole/tendhome -C C:\black_hole\tendhome status --short --branch
```

Do not change global Git safety settings.

## Visual refresh notes (2026-12-31)

- `refinement.css` adds the violet-and-copper home-workshop look, bigger type and touch controls, and roomier task rows without changing the routine and completion data model.
- Active, due-soon, and completed controls still use the same local task state; recurring tasks continue to advance when checked off.
- Publish `index.html`, `style.css`, `refinement.css`, and `app.js` together. Check the script with `node --check app.js`, then rebuild and publish the portfolio copy.
