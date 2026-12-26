# Local CI Checks

Before opening or updating a pull request, run the exact checks executed by `.github/workflows/ci.yml`:

```bash
npm ci
npm run lint
npm run build
```

- `npm ci` installs exact dependency versions from `package-lock.json`.
- `npm run lint` runs `oxlint`.
- `npm run build` runs `tsc -b && vite build` (typecheck + production bundle).
