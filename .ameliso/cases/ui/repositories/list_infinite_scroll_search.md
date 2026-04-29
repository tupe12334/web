---
title: "Repositories page: infinite scroll, lazy load, global search"
description: "Verify repositories list page supports infinite scroll, lazy loading of repo rows, and a search box that finds any repo across the full account dataset — not only repos already rendered in the DOM."
tags:
  - ui
  - repositories
  - infinite-scroll
  - lazy-load
  - search
priority: medium
created_at: 2026-04-29
updated_at: 2026-04-29
---

## Preconditions
- User signed in.
- Account linked to GitHub install with > 1 page worth of repos (e.g. 100+).

## Steps

### Infinite scroll
1. Navigate to repositories page.
2. Observe initial page renders only first batch of repos (e.g. 20–50), not full list.
3. Scroll to bottom of list.
4. Confirm next batch auto-loads (no "Load more" click required).
5. Continue scrolling until end of list.
6. Confirm end-of-list indicator shown, no duplicate rows, no infinite spinner.

### Lazy loading
7. On initial load, open DevTools → Network. Confirm only first batch fetched.
8. Scroll triggers additional paginated requests (cursor / page_token forwarded).
9. Per-row heavy data (avatars, last-sync badges) load lazily, not all upfront.
10. Scrolling back up does not refetch already-loaded batches (cache or virtualized list).

### Global search (across full dataset, not only rendered)
11. Without scrolling, type in search box a repo name known to live deep in list (not yet rendered).
12. Confirm result appears — search hits server, not only client-side filter of loaded rows.
13. Clear search → list restores to top with infinite scroll behavior intact.
14. Search partial substring → matches across all repos in account.
15. Search non-existent name → empty state shown.

### Edge cases
- Slow network: skeleton rows visible while batch loads.
- API error mid-scroll: inline retry, prior rows preserved.
- Account with 0 repos: empty state, search disabled or returns empty.
- Search while a batch fetch is in flight: search supersedes, no race / stale render.

## Expected
- Initial payload small (lazy).
- Scroll fetches next page seamlessly.
- Search queries server across entire repo set, returns matches not yet present in DOM.
- No duplicates, no missing repos, no full-list preload.