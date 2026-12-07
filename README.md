# gar-front-end-data

**What it is:** a JSON-file-backed Express API for the Gulf Coast Radar front end (package name `gcr-front-end-data`). It is deployable to Vercel. The repo also holds about 8,985 cached business JSON files and roughly 30 one-off Node scripts that pulled, merged, de-duplicated and categorized that data in May 2026.
**What it does:** serves business ("entity") lists, single entities, sections, events, specials and happy hours from `data/`. It has write and admin endpoints that change the JSON files on disk, an AI "parse raw business data" endpoint that calls the Anthropic API, and a small admin dashboard page.
**Status:** abandoned snapshot. The last code work was on 2026-05-27. The previous README says it was superseded by `gcr-api-clean` and that nothing current reads from it. In the last month, hard-coded secrets were removed and leaked Google keys were redacted.

## Where it fits

This is an older data layer for the **Gulf Coast Radar** public visitor guide in A NEXT GENT. It was built to feed the `launching-GCR` front end (see `launching-gcr-sections-loader.js` and `SECTIONS-INTEGRATION-GUIDE.md`). Its data came from the `cybercheck-api-database` and `gcr-api-gules` Vercel APIs, three different Supabase projects, and local folders on the owner's Mac. It has no link to the box, Paperclip or the approval flow.

## How it works

**Server** (`server.js`, `PORT` default 3001):
- Uses CORS and JSON, and keeps a 5-minute in-memory cache (`getCache`/`setCache`) that `POST /api/cache/clear` empties.
- Serves `/data/*` as static files and `/dashboard` (`dashboard.html`). `GET /` returns a status JSON.
- Mounts `routes/gcr.js` at `/api/gcr`, and `routes/admin.js` at `/api/admin`, `/api/businesses`, `/api/gcr/menu-editor-data` and `/api/gcr/menu-editor-save`.

**`routes/gcr.js`** (public):
- `GET /sections`
- `GET /entities?type|category&search&featured&limit&offset` (reads `data/entities-index.json`)
- `GET /entity/:slug` and `/entities/:slug` (read `data/entities/<slug>.json`)
- `GET /events`, `/specials`, `/happy-hours` (filter by `slug`)
- `POST /search`
- `GET /settings/:key`
- `GET /entity/:slug/{menu,hours,photos,offers,info,about,amenities}`
- `POST /track`, which is a no-op

Write routes go through `authWrite`, which checks `GCR_WRITE_KEY`: `PATCH /entity/:slug[/section]`, `POST /entity` and `DELETE /entity/:slug`. `writeSection` merges the request body into the JSON file.

**`routes/admin.js`**, guarded by `auth` (also `GCR_WRITE_KEY`):
- Business list, create, update and status.
- Menu-editor read and save.
- `GET /ai-settings`.
- `POST /parse-data`, which sends raw text to the Anthropic Messages API (model string `claude-opus-4-7`) and returns structured business fields. It needs `ANTHROPIC_API_KEY`.

**Data pipeline (one-off scripts, run by hand in May 2026):**
- *Fetch:* `fetch-all-entities.js`, `batch-fetch-entities.js` and `pull-from-cybercheck-api.js` read from the `cybercheck-api-database` API. `sync.js`, `sync-from-gcr-api-gules.js`, `sync-from-apis.js` and `sync-from-old-api.js` read from the `gcr-api-gules` and `cybercheck-api-database` APIs. `pull-from-supabase.js` and `sync-db.js` read Supabase directly.
- *Merge from local Mac folders:* `sync-from-organized-data.js`, `sync-complete-organized.js`, `sync-complete-with-categories.js`, `sync-merged-data.js`, `merge-from-master-final.js`, `load-menus-and-photos.js`, `consolidate-*.js`, `mega-*.js`, `apply-consolidation.js` and `dump-everything.js`.
- *Clean up:* `deduplicate-smart.js` and `final-merge-everything.js`/`final-merge-dryrun.js` match on Google Place ID, then phone + address + name similarity. Also `fix-entity-slugs.js`, `fix-categorization.js`, `apply-category-organization.js`, and the Place ID scripts `add-google-place-ids.js` and `merge-google-place-ids.js`.
- *Front-end config:* `generate-sections-config.js` writes `data/sections.json`, and `configure-launching-gcr-sections.js` writes `data/launching-gcr-sections.json`. `analyze-current-data.js` is a report.
- `RUN-FINAL-MERGE.sh` does `cd` into the owner's Mac folder and runs `final-merge-everything.js`.

## What's inside

| Path | What it contains |
|---|---|
| `server.js` | Express entry point |
| `routes/gcr.js` | Public read and write API |
| `routes/admin.js` | Admin and dashboard API, AI parse endpoint |
| `dashboard.html` | "GCR Business Dashboard - AI Powered": lists entities, edits a business, calls `/api/admin/parse-data` |
| `data/entities/` | 8,985 JSON files, one per business (slugs, some UUID slugs) |
| `data/entities-index.json` | 8,984-entry index (about 4 MB) used by the list and search endpoints |
| `data/sections.json`, `data/launching-gcr-sections.json` | Category/section config for the front end |
| `data/events.json`, `specials.json`, `happy-hours.json`, `settings.json`, `dump-everything-index.json` | Global lists, settings (empty GA4/Meta pixel IDs) and the dump index |
| `all-slugs.json` | About 22 MB list of slugs from the batch fetch |
| `*.js` at root (about 30) | The fetch, merge and clean-up scripts listed above |
| `RUN-FINAL-MERGE.sh` | Wrapper for the final merge |
| `DEPLOYMENT-STATUS.md`, `SECTIONS-INTEGRATION-GUIDE.md` | May 2026 notes: "5,580 entities synced", the category breakdown and endpoint docs |
| `vercel.json` | Routes everything to `server.js` via `@vercel/node` |
| `package.json` | Deps: express, cors, node-fetch, cheerio. Scripts `start`, `dev`, `sync` |
| `node_modules/` | Committed dependencies (648 files) |

## Run / deploy

```bash
npm install
npm start          # node server.js on PORT (default 3001)
npm run dev        # node --watch server.js
npm run sync       # node sync.js – re-pull from the gcr-api-gules API
```

- Deploy: Vercel, via `vercel.json`.
- Env vars: `PORT`, `GCR_WRITE_KEY`, `ANTHROPIC_API_KEY`, `SUPABASE_URL`, `SUPABASE_KEY` (sync-db.js), `SUPABASE_SERVICE_ROLE_KEY` (pull-from-supabase.js). The 2026-11-16 commit message also names `DATABASE_URL` and `GOOGLE_MAPS_API_KEY`.

## Last month

- 2026-11-11: two README commits.
- 2026-11-16: "Remove hardcoded secrets; read them from the environment". `pull-from-supabase.js` now reads the service-role key from the environment. The commit message says the old values are still in git history and must be rotated.
- 2026-11-17: "Redact leaked Google API keys from data dump URLs" (PR #1, from branch `chore/redact-leaked-credentials`).

Other branches: `docs/product-readme` and `claude/repo-code-analysis-y4n1k7`.

## Gaps and risks

- **Writes are open by default.** If `GCR_WRITE_KEY` is not set, every write, delete and admin route is unauthenticated. `POST /api/admin/parse-data` has no auth at all and spends Anthropic credits.
- **Writes don't persist on Vercel.** The write endpoints change files on the serverless filesystem, so changes are lost.
- **Missing data folders.** Only `data/entities/` exists. The `menus/`, `hours/`, `photos/`, `offers/`, `info/`, `about/` and `amenities/` folders the routes read are not committed, so those endpoints return 404.
- **Machine-specific scripts.** Most merge scripts and `RUN-FINAL-MERGE.sh` hard-code paths under `/Users/owner/...` on the owner's Mac, so they cannot be re-run elsewhere.
- **Hard-coded URLs.** Three different Supabase project URLs (in `pull-from-supabase.js` and `sync-db.js`) and two Vercel API URLs are written into the scripts.
- **Data quality.** The counts disagree: the docs say 5,580 entities, the index has 8,984. Some slugs are junk (`-menu`, UUIDs).
- **Bulk files committed.** `node_modules/` and the 22 MB `all-slugs.json` are in the repo.
- **Secrets in history.** Credentials were committed before 2026-11-16. A scan of the current tree found no live keys. Rotation is still needed for the Supabase service-role key, the database password and the Google Maps key named in that commit.
- Superseded by `gcr-api-clean`, according to the previous README.
