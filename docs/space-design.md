# Decision ledger space design spec

The ledger is a full-stack web space (Muse artifact) backed by its own
database. Its source is not part of this repo; this spec is enough to
rebuild an equivalent. Example entries are generic placeholders
(e.g. "Rejected: self-hosting the blog — revisit if traffic grows").

## UI

- **Header counts**: total entries plus rejected / deferred / boundary
  counts, rolling digit by digit on change (NumberFlow,
  `respectMotionPreference`); a "showing N" line tracks filtering.
- **Filter + search**: category filter chips (aria-pressed) and a
  keyword search box; the list reflows with Motion layout animation
  (140–240 ms, transform/opacity only, instant under reduced-motion).
  Exiting cards are inert — not clickable, not focusable, out of the
  accessibility tree.
- **Cards**: title row always mounted; detail (decision / rejected /
  why / revisit condition, date) mounts on expand, with edit,
  change-category and delete actions. Delete requires two-step
  confirmation. Cards are memoized; off-screen cards use
  `content-visibility: auto`. No virtualization at this scale
  (dozens of entries); revisit around 150–200 entries.
- **Add/edit form**: category, title, decision, rejected/deferred
  item, why, revisit condition. Form state must not re-render the
  whole list per keystroke (memoized cards, deferred search value).
- Inline boot skeleton shaped like the final layout; reopening shows
  the last verified ledger from local storage immediately, labelled
  with its saved time, while revalidating — skeleton only when there
  is no cached copy. Failed revalidation keeps the cache and offers
  retry; add/edit/delete write through to the cache.

## Data model

- `decisions[]`: id, category (rejected/deferred/boundary), title,
  decision, rejected, why, revisit condition, date, updated-at.

## Actions (server API)

- `listDecisions()` — all records, grouped counts derivable client-side.
- `createDecision(entry)` / `updateDecision(id, entry)` /
  `deleteDecision(id)` — plain CRUD; the UI owns confirmation.

## Agent sync protocol (important)

- The agent keeps a mirrored ledger file. Before re-proposing any old
  idea, it checks the ledger first — a rejected idea stays rejected
  until its revisit condition is met or the user reopens it.
- New rejections/deferrals/boundary decisions from chat are recorded
  the same turn in both the file and the space; edits the user makes
  in the space are read back into the file.
- Division of labor: scheduled tasks own execution timing, goals own
  progress, the ledger owns boundaries. Do not maintain the same fact
  in two places.

## Startup budget (2026-12-30)

- Motion via `LazyMotion(strict) + m + domLayout` (layout without
  pan/drag), never the full `motion` import. Note: some Motion
  versions do not export `domLayout`; compose it from `domAnimation`
  plus the public projection-node feature, or fall back to `domMax`
  and accept the drag code. JS 414,101 → 401,386 B.
- First paint: 4 requests (HTML/CSS/JS + one `listDecisions`);
  reopening is skeleton-free from cache plus one background check.
- Verify with byte/request/mounted-node counts, not wall-clock timings.
