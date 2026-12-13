# Deploy Checklist: Conjigul Community Hub

**Date:** 2026-06-16 | **Deployer:** Michael

Stack: Node/Express static server · Helmet + express-rate-limit · vanilla JS frontend (localStorage) · Docker. No database, no feature flags, no backend API.

---

## Pre-Deploy

- [ ] `node scripts/health-check.js` passes (core files + form markers present)
- [ ] `node server.js` boots clean — logs `conjigul running at http://localhost:3000`, no errors
- [ ] Open http://localhost:3000 and confirm the page loads (not just the server log)
- [ ] **CSP image fix verified** — upload a picture and confirm it renders (the `img-src data:`/`blob:` fix; a broken-image icon means CSP regressed)
- [ ] Add a friend, remove a picture, remove a friend — all persist across refresh
- [ ] Search box filters the gallery by title
- [ ] No console errors in browser DevTools
- [ ] Changes committed and pushed to git
- [ ] `PORT` env var set for the target host (defaults to 3000)
- [ ] Rollback plan: keep previous image tag / last known-good commit hash noted below

## Deploy

- [ ] Build image: `docker build -t conjigul .`
- [ ] Run container: `docker compose up -d` (or `docker run -p 3000:3000 conjigul`)
- [ ] Confirm `/health` returns `{"status":"ok"}` through the load balancer / proxy
- [ ] Smoke test the live URL: page loads, add-picture works, add-friend works
- [ ] Verify `trust proxy` is correct for your proxy (rate-limit needs the real client IP)

## Post-Deploy

- [ ] `/health` green for 5+ minutes
- [ ] Static assets (styles.css, app.js) load with 200s and `Cache-Control` (1h maxAge)
- [ ] Rate limiter active (100 req/min/IP) — `/health` still exempt and responsive
- [ ] Update README / changelog with this release
- [ ] Note the deployed commit hash for fast rollback

## Rollback Triggers

- `/health` fails or returns non-200 for > 1 min → roll back
- Page returns 5xx or blank on load → roll back
- Uploaded images don't render (CSP regression) → roll back
- Static assets 404 (bad build / wrong publicDir) → roll back

**Rollback:** `docker compose down && docker compose up -d` on the previous image tag, or redeploy the last known-good commit.

---

### Notes for this deploy
- Last known-good commit: `__________`
- Previous image tag: `__________`
- This release includes: Helmet CSP fix allowing `data:`/`blob:` images so uploaded photos render.
