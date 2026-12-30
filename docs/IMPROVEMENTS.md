# Project analysis & improvement queue — 2026-12-30

Snapshot of `main` @ `a8ae6dc` (three r188). This document records what was
found, what the accompanying PR implements, and what is deliberately left
as follow-ups. Measurements are from a local `npm ci` / `npm run build` /
`npm test` run (Node 22; CI pins Node 24 per `.nvmrc`).

## Strengths worth keeping

- **Serious test culture.** 74 files in `tools/perf/*.test.mjs` plus the
  `tools/qa/*_motion.mjs` / `*_traversal.mjs` suites (580+ checks in the
  first minutes of a local run, all passing at the point sampled), and a
  final `tools/qa/depot_map.mjs --check`. Movement, routing,
  visibility, animation and asset budgets are covered — rare for a game
  repo of this size (292 files in `src/`, ~102k lines).
- **Performance is treated as a feature**: vendor chunk splitting
  (`three` / `postfx` / `rapier` / `nav`), `docs/PERF.md` budgets,
  FastRender, adaptive quality, in-game benchmark.
- **Clean code hygiene in `src/`**: zero `console.log`, zero
  `TODO`/`FIXME` markers.
- Production build works: `npm run build` ≈ 3 s; `dist/` ≈ 130 MB
  (mostly `public/` assets). Largest JS payloads:
  `rapier` 4.33 MB (1.67 MB gzip), main game chunk 2.76 MB (1.06 MB gzip),
  `three` 818 KB, `nav` 766 KB.

## Implemented in the accompanying PR (low risk, no gameplay changes)

| # | Finding | Fix |
| --- | --- | --- |
| 1 | **No CI at all** — no `.github/workflows/`; the only gate was a human remembering `npm test`. A three.js major bump landed without an automated check. | Ready-to-add `.github/workflows/ci.yml` (full text in the Appendix below): Node from `.nvmrc`, `npm ci`, `npm test`, `npm run build` on push to `main` and on pull requests, 20-minute budget because the suite is sequential by design. It is *not* in this PR's commit: the automation that opened the PR lacks the GitHub `workflows` permission to push workflow files, so a maintainer adds the file as-is. |
| 2 | **Node version declared in prose only.** README says Node 24, but there was no `.nvmrc` and no `engines` field, so local error messages and CI could silently drift. | `.nvmrc` (`24`, used by CI) + `engines.node >=22.12.0` (the Vite 8 floor; 24 is the tested version). |
| 3 | **Vulnerable dependencies**: `npm audit` reported 7 vulnerabilities (2 critical) — Vite 8.3.x dev-server RCE (GHSA-p4f5-76q4-ffq7) and `cross-spawn` command injection, plus moderate `semver`. | `npm audit fix` (non-breaking): lockfile only, Vite → 8.4.6. Remaining: 4 moderate findings in the dev-only `@gltf-transform/cli` chain (`glob`/`minimatch`); the only offered fix downgrades that CLI to 3.5.1 (breaking), so it waits for an upstream release. Re-run `npm audit` periodically. |
| 4 | **47 MB of source ZIPs tracked in the repo root** (`Blender_Source_Files_FreeFpsTemplate 2.zip`, both Universal Animation Library archives). They are re-downloadable per `docs/ASSET_SOURCES.md`, nothing in `src/` or `tools/` reads them at build/run time, and the clone is already ~300 MB (`.git`), 119 MB `public/`, 151 MB `docs/`. | Removed from the index (`git rm --cached`, files stay on disk locally) and added `*.zip` (+ `.env*`, `*.log`, `coverage/`, Playwright/Vercel artifacts) to `.gitignore`. **Note:** this stops future bloat; shrinking existing clones needs a one-time history rewrite (`git filter-repo`) or moving assets to GitHub Releases/Git LFS — see follow-ups. |
| 5 | **Metadata drift in `package.json`**: `license: "ISC"` while `LICENSE` is MIT; `repository`/`bugs`/`homepage` pointed at the upstream `cktang88/3d-fps`, not this remote. | License → `MIT`; URLs → `Ulyanique/3d-fps`; added keywords; engines (see #2). |
| 6 | **Full test suite is a long sequential run** (`--test-concurrency=1`), painful for a quick local check. | Added `npm run test:perf` (`tools/perf/*.test.mjs` only) for fast iteration. `npm test` is unchanged. |
| 7 | **Dev/preview servers rejected proxied hostnames** (e.g. preview URLs on `*.e2b.app`): Vite blocks unknown hosts by default, so `npm run dev` was unreachable through a proxy tunnel. | `vite.config.js`: `server`/`preview` bind `0.0.0.0` with `allowedHosts: true` (dev/preview only; never expose the dev server on an untrusted network — it can execute code, cf. #3). |
| 8 | `index.html` had no description/social metadata; no shared editor settings. | Meta description, `theme-color`, Open Graph basics; `.editorconfig` (UTF-8/LF/2-space). No existing files were reformatted. |

## Follow-ups (proposed, not in this PR — each needs its own PR)

1. **Shrink clone size for real.** `git rm --cached` (#4) doesn't rewrite
   history. If clone time matters: run `git filter-repo` to drop the three
   ZIPs (and consider moving `docs/gameplay/*.mp4` ≈ 12 MB and other heavy
   media to GitHub Releases), force-push, and have contributors re-clone.
   Coordinate first — it rewrites every commit hash.
2. **Code-split maps.** There are currently zero dynamic `import()`s in
   `src/`, so all six maps ship in the main 2.76 MB chunk even though
   switching maps already reloads the page (`mapURL()` in
   `src/world/Maps.js`). A per-map dynamic import at that existing reload
   boundary is the natural place to cut first-load JS. Needs care with
   workers/caches that assume one world per page.
3. **Split the largest modules incrementally.** `TidewayStreet.js`
   (6,392 lines), `Character.js` (3,583), `ViewModel.js` (3,011),
   `Level.js` (2,312). These are legible and heavily tested; refactor in
   small, test-covered steps rather than a big-bang rewrite, and only
   where a second contributor would benefit.
4. **Gate the QA/console hooks in production builds.**
   `window.__game` is always assigned (`src/main.js`) and several modules
   read `window.__qaFixedDt` / `__qaSkipRender`. The QA harness relies on
   them today, so gating on `import.meta.env.DEV` must be paired with
   switching the harness to the dev server (or an explicit `?qa=1` flag)
   in the same change — verify with the QA suites before merging.
5. **Profile the test suite.** `npm test` runs sequentially and takes
   several minutes. If any QA file proves independent of shared state,
   parallelising just that file (or sharding in CI) would cut CI time;
   keep `--test-concurrency=1` until that is proven per file.
6. **Keep `npm audit` in CI as a warning.** A non-blocking audit step
   (the 4 remaining moderate devDependency findings in #3) surfaces new
   advisories early without breaking builds on upstream lag.

## Verification for the accompanying PR

- `npm ci` — OK (216 packages).
- `npm run build` — OK (~3 s; pre-existing chunk-size warning for the
  rapier/main chunks remains, see follow-up #2).
- `npm test` — long sequential suite; CI runs it to completion. Locally,
  the first 580+ checks passed before the local timeout stopped the run.
- `npm run dev` — starts on port 5173 and serves through proxied preview
  hostnames (`allowedHosts`).

## Appendix: proposed `.github/workflows/ci.yml`

Add this file as-is (requires the `workflows` permission; see #1 above).

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    # The suite is long and sequential by design (--test-concurrency=1); give it room.
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npm test
      - run: npm run build
```
