# TODO

Work items agreed after the site review. Tackle one at a time; each section should
ship on its own without blocking the others.

Recommended order: **0 → 1 → 2 → 3 → 4 → 5** (routing/metadata first because the
creator index and share previews both depend on it).

---

## 0. Share/preview metadata + real 404 statuses

**Why:** every link pasted into Discord/X currently unfurls with no title,
description, or image. `frontend/index.html` has no meta tags, and
`appShellForPath` only injects body markup for `/`. Non-home URLs are an empty
`<div>` until JS runs. On top of that, `router.NoRoute` returns `200` for every
unknown path, so missing entries and bad URLs report success.

### Meta / previews

- [x] Inject head metadata per request. The server replaces the static
      `<title>` in `frontend/index.html` (with a `<!--app-meta-->` / `</head>`
      fallback), so stale dist files still work.
- [x] Default `<meta name="description">`, Open Graph, and Twitter card tags.
- [x] Per-route metadata in `backend/server/metadata.go`:
  - [x] Home: site title + default description/image.
  - [x] Browse (`/series`, `/shorts`, `/shots`, `/songs`): type title + count.
  - [x] Creator (`/:creatorSlug`): creator name + entry count.
  - [x] Entry (`/:creatorSlug/:entrySlug`): entry title, description (entry
        description or generated fallback), and poster image.
  - [x] Episode (`/:creatorSlug/:entrySlug/:episodeSlug`): episode title,
        episode description, and episode/poster image.
- [x] Absolute `og:url`/`og:image` using `PUBLIC_BASE_URL`, falling back to
      `Host` + `X-Forwarded-Proto`.
- [x] `<link rel="canonical">`, including default-episode → entry URL.
- [x] `og:type=video.other`/`video.episode`, poster `/thumb/:assetID`.
- [x] `VideoObject` JSON-LD on entry and episode pages. No nonce needed:
      `application/ld+json` is a non-executed data block, so CSP `script-src`
      doesn't apply, and the output is deterministic so the ETag stays stable.
- [x] Add `<meta name="theme-color">` and `apple-touch-icon`.

### Correct HTTP statuses

- [x] `router.NoRoute` should not blindly return `200`.
  - [x] Unknown `/api/*` paths → JSON `404` (not `index.html`).
  - [x] Unknown asset paths (`/assets/*`, `/images/*`, etc.) → `404`.
  - [x] Valid SPA routes → `200` + shell.
  - [x] Known route shape but missing creator/entry/episode → `404` + shell
        (so the NotFound page still renders).
- [x] Validate `/:creatorSlug` and `/:creatorSlug/:entrySlug[/:episodeSlug]`
      server-side against the catalogue. Added `routeSlug` in Go to match
      `frontend/src/app/watchPaths.ts` (NFKD, strip diacritics, `&` → `and`,
      non-alphanumerics → `-`).
- [x] Keep `/healthz`, `/video/*`, `/thumb/*` behaviour unchanged.
- [x] Add router tests covering: home 200, browse 200, valid entry 200, unknown
      creator 404, unknown entry 404, unknown episode 404, unknown `/api/*` 404,
      unknown static asset 404.
- [x] Fix the client fallback that rendered the default episode for an invalid
      episode slug; it now renders the NotFound page.
- [x] Verify no-JS/no-crawler regressions: direct load of a watch URL contains
      the entry title in `<title>` and per-entry Open Graph tags.

**Done when:** pasting any entry URL into a link-preview debugger shows the
entry title + poster, and bad URLs return an actual 404 without breaking SPA
navigation.

---

## 1. Resume playback + Continue Watching

**Why:** `WatchPage.tsx` only persists volume/mute. For a catalogue meant to be
revisited, remembering where you stopped is the biggest quality-of-life win.

### Progress storage

- [ ] New module `frontend/src/app/playbackProgress.ts`.
- [ ] Schema: versioned localStorage key, map of `episodeId` →
      `{ entryId, positionSeconds, durationSeconds, updatedAt }`.
- [ ] Write on a throttled `timeupdate` (e.g. every 5s, plus `pause`,
      `pagehide`, and route change).
- [ ] Ignore the first few seconds and mark an episode finished above ~95% so
      the end card doesn't resume at the credits.
- [ ] Cap the store (e.g. 200 episodes) and prune oldest.
- [ ] Clear progress when an episode is rewatched from the start (or expose a
      "Start over" action).

### Watch page

- [ ] Resume playback on load when stored progress exists and is not near the
      end. Prefer a small "Resumed from 12:34 · Start over" affordance over
      silent seeking.
- [ ] Handle `loadedmetadata` before seeking (seeking before metadata is a
      common no-op).
- [ ] Handle `ended`: mark complete and clear the resume point.
- [ ] Include playback rate in persistence if/when speed control is added.
- [ ] Don't seek on every re-render or when navigating between episodes; key
      per `episode.id`.

### Continue Watching on home

- [ ] Derive a list from progress store: one card per entry (most recent
      episode), sorted by `updatedAt`, limit ~6.
- [ ] Render at the top of `HomePage`, above the Shows section.
- [ ] Card shows poster, entry title, episode label, remaining time, and a
      thin progress bar.
- [ ] Hide the section entirely when empty (no skeleton flash on first visit).
- [ ] Link to the exact episode URL.
- [ ] Add a way to remove an item from the row (optional, but avoids a stale
      row forever).

**Done when:** watching half an episode, leaving, and returning to the home page
shows it under Continue Watching; opening it resumes near the stored timestamp.

---

## 2. Creator index

**Done as a simplified Top Billing home section plus a `/creators` page** (no
top-bar entry).

- [x] Add `creators` to `CatalogResponse` with `{ slug, name, entryCount }`,
      derived from `Library.byCreatorSlug` and sorted by name.
- [x] Add `CreatorSummary` to the frontend types and `EMPTY_CATALOG`.
- [x] Add `Creators: xx` to the hero/search stats, linking to `/creators`.
- [x] Add the simplified billing list below Songs on the home page:
  - [x] Large uppercase name + entry count, no rank number.
  - [x] No “Also appearing”/ensemble block.
  - [x] 10 random creators per page load, cached with the existing home
        randomization so history back/forward keeps the order.
  - [x] Loading skeleton and empty state.
  - [x] Section title links to `/creators`.
- [x] Add `/creators`, styled like the Shows page:
  - [x] Large page title, eyebrow, count header.
  - [x] All creators alphabetically in the same billing style.
  - [x] Two-column compact layout on desktop, one column on mobile.
  - [x] Route, page title, metadata, canonical, sitemap entry.
- [x] No header/nav entry.
- [x] Add backend tests for sorting, counts, route status, metadata, and sitemap.
- [x] Bump `catalogueCacheVersion` so clients holding the pre-`creators` API
      ETag cannot reuse an old response.

**Done when:** home shows 10 random creators, `/creators` shows all of them, and
the stats count links to the page.

---

## 3. Sorting options for browse pages

**Why:** browse is alphabetical only. With a growing archive, "newest",
"shortest", and "by creator" are the obvious missing controls.

### Data needed

- [ ] Extend `EntrySummary` (`backend/catalog/catalog.go` + frontend types) with:
  - [ ] `episodeCount`
  - [ ] `totalDurationSeconds`
  - [ ] `latestEpisodeDate` (release date of newest episode; empty when unknown)
  - [ ] `earliestEpisodeDate` (optional, useful for "oldest")
- [ ] Decide and document what "newest" means: latest episode release date
      (from metadata cache) vs archive-add date. Release date is available
      today; archive-add would need a sidecar field or file mtime. Use release
      date for v1 and note the limitation.
- [ ] Add Go tests for derived summary fields, including entries with missing
      dates/durations.

### UI

- [ ] Sort control on `BrowsePage` (and creator pages?):
  - [ ] Title A–Z (default)
  - [ ] Title Z–A
  - [ ] Newest first
  - [ ] Oldest first
  - [ ] Creator A–Z
  - [ ] Longest first
  - [ ] Shortest first
- [ ] Persist selection in the URL (`?sort=newest`) so it survives back/forward
      and is shareable. Fall back to A–Z for invalid values.
- [ ] Put the control in the header row next to the result count.
- [ ] Reset to page top only when the sort changes (cards may reorder).
- [ ] Make the control keyboard-accessible and labelled.
- [ ] Show `episodeCount` / total runtime on series cards while here (currently
      series cards hide duration entirely).
- [ ] Ensure `BrowseSection`/`BrowseCard` animation delays still behave when the
      list reorders (key by entry id, reset visible count on sort change).

**Done when:** every browse page can switch sort order, the choice is reflected
in the URL, and reloading preserves it.

---

## 4. Related section on the watch page

**Why:** once someone finishes an entry, there is nowhere to go except back.
Related entries keep the session alive without accounts or recommendations infra.

- [ ] v1 ranking (client-side is fine, the full catalogue is already in `App`):
  1. Same creator, different entry.
  2. Same type (shows → shows, shots → shots, etc.).
  3. Same subtype (AMV ↔ AMV).
  - [ ] Exclude the current entry.
- [ ] Limit to ~4–8 cards; reuse `BrowseCard` / `BrowseSection` styles.
- [ ] Place below the description and above (or below) the episode grid for
      series.
- [ ] Give the section a stable heading ("More from [Creator]", "More like this").
- [ ] Only render when there are matches; no empty shell.
- [ ] Make it cheap: pass the already-loaded catalogue summaries into
      `WatchPage` from `App.tsx` rather than adding a fetch, unless a dedicated
      `/api/entry/:id/related` endpoint is preferred.
- [ ] When tags/genres land later, fold them into the ranking. Leave a TODO.
- [ ] Test with an entry whose creator has only one title.

**Done when:** a watch page for a creator with multiple entries shows their
other work, and a one-off entry shows a sensible type-based fallback.

---

## 5. Recently added section on the home page

**Done.** `backend/catalog/recent.go` builds `recentlyAdded` (12 items) into
`/api/catalog`; `RecentlyAdded.tsx` renders it above Shows.

- [x] "Added" = video file mtime (decided over release date). Copies that
      preserve mtime (`rsync -a`, `cp -p`) will rank as old.
- [x] Shorts and one-shots appear as entries; songs/AMVs are excluded.
- [x] A series whose episodes all landed within 48h shows as one "New series"
      card; otherwise each new episode is its own card linking to the episode.
- [x] One row on multi-column layouts (column count measured), 6 stacked on
      mobile. Hidden when empty.
- [ ] Optional: show the added date ("2 weeks ago") on cards; `addedAt` is
      already in the API.
- [ ] Optional: "View all" page.

---

## Backend ops

- [x] Compression at nginx (gzip/brotli); no Go middleware needed.
- [x] Cache-Control, ETags, 304s, and media revalidation.
- [x] HTTP server timeouts + graceful shutdown.
- [x] Real 404/414/413 statuses and server-side route validation.
- [x] Structured logging, request IDs, panic recovery, generic 500 bodies.
- [x] Request body/URI caps.
- [x] App-layer security headers (CSP, COOP, CORP, Permissions-Policy).
- [x] `robots.txt` and cache-tagged `sitemap.xml`.
- [ ] Catalogue reload (skipped for now).
- [ ] Startup/config validation.
- [ ] Test hardening/fuzzing.

## Follow-ups not in this batch

- Native `<track>` subtitles + `.vtt` output from `abridged-convert`.
- Autoplay rejection handling (iOS/Safari).
- Next/previous episode + end-of-video up-next.
- Playback speed, keyboard shortcuts, Media Session.
- Watchlist/favourites.
- Tags/genres + shareable `/search` results page.
- About/disclaimer page.
