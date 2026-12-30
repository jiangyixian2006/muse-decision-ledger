# Muse Decision Ledger（决定台账）

A decision-ledger space for Muse: a searchable record of what was
decided, what was rejected or deferred, and under what conditions a
decision may be revisited — so an agent stops re-proposing ideas the
user already turned down.

为 Muse 做决定台账：记下决定了什么、否决/推迟了什么、什么条件下
可以重议，防止 Agent 反复提议已被否决的方案。

## What it does / 功能

- **Three categories** — rejected / deferred / boundary decisions,
  each entry recording: the decision, what was rejected or deferred,
  why, and the revisit condition.
- **Counts that roll** — total and per-category counts roll digit by
  digit when they change (NumberFlow, respects reduced-motion).
- **Filter + search** — category filter and keyword search with
  smooth list reflow (Motion layout animation); counts always match
  the visible list.
- **Full editing** — add, edit, change category, delete with
  two-step confirmation. The user edits in the space; the agent reads
  changes back and keeps its own ledger file in sync, and vice versa.
- **Agent protocol** — before re-proposing an old idea, the agent
  checks the ledger; new rejections/deferrals are recorded the same
  turn. The ledger owns boundaries, scheduled tasks own timing, goals
  own progress — no duplicated bookkeeping.

## How it works / 原理

The space stores decision records in its own database and exposes
list/create/update/delete actions. The agent mirrors the same records
in a local ledger file: edits made in the space are read back into the
file, and decisions recorded in chat are pushed into the space.

Startup notes (2026-12-30): Motion is loaded as
`LazyMotion + m + domLayout` (layout reflow without pan/drag, strict
mode) instead of the full import; reopening renders the last verified
ledger from local storage immediately, labelled with its saved time,
while revalidating in the background. JS 414,101 → 401,386 B.

## Layout

- `docs/space-design.md` — design spec: UI, data model, action API
  and the agent sync protocol, enough to rebuild an equivalent space.

## Notes and limits

- Built for Muse (full-stack web artifact); the ledger discipline
  ports to other agents, tool names don't.
- Example entries in the spec are generic placeholders; no real
  decisions or personal data are included.

## License

MIT
