# AGENTS.md

A Go server that embeds a Vite + Preact SPA and streams an abridged-anime archive. `readme.md` covers the architecture, env vars, and how to run it. Scripts are in `package.json`.

## Verify

- Frontend: `bun run check` (Biome + `tsc`). If Biome reports problems, run `bun run fix` and then `bun run check` again. Unit tests: `bun test frontend/src`.
- Backend: `go test ./...` from the repo root.
- `bun run build` runs `fix` itself, so it rewrites files. Run it only when you need `frontend/dist`.

## Gotchas

- `go build` and `go test` need `frontend/dist/` to exist, because `frontend/assets.go` uses `//go:embed dist/*`. On a fresh clone, run `bun run build` first.
- `frontend/prerender.tsx` renders `<App initialPathname="/" />` into `dist/app-shell.html`, and the server injects it only for `/` (`backend/server/app_shell.go`). Anything that runs during that first render must not touch `window`, `document`, or catalog data, or prerendering breaks and hydration mismatches.
- Routes are defined twice: once in `frontend/src/lib/router.ts` (client) and once in `backend/server/routes.go` (status codes, 404s, metadata, sitemap). If you add or rename a route shape, change both files and their tests.
- Per-route `<title>`, OG, and canonical tags are built server-side in `backend/server/metadata.go`, not in the SPA.
- CSP and other security headers are in `backend/server/security.go`. A new external origin (scripts, fonts, analytics, media) has to be allowed there or the browser will block it. Executable inline scripts are blocked (no nonce). Non-executed data blocks such as `application/ld+json` are fine.
- With `APP_ENV=development` the server reads `frontend/dist` from disk. In production it uses the embedded copy.
- The catalog loads once at startup from `$ARCHIVE_ROOT/.abridged-video-metadata.json`. Restart the server to pick up archive changes.

## Conventions

- Biome is the formatter and linter (double quotes, spaces). `any` and array-index keys are lint errors.
- `TODO.md` is the work plan. Read it before starting a feature, and tick items off as you finish them.
