# GUARD — Hygiene: no dead code, no debug leftovers, no duplicates

Recurring flaws in his 2022-2025 repos, all fixed in recent work. Enforce as hard gates:

- No `console.log` in shipped code. Debug logging is removed before commit (his own study-pilot commit: "技术债清理...残留 console").
- No commented-out code. Delete it — git remembers. (Legacy repos had entire commented-out thunks and duplicated commented blocks copy-pasted across three reducers.)
- No copy-paste duplicates: a byte-identical hook defined in two files, near-duplicate service modules (`rental.ts`/`rentals.ts`), or a shared constant re-inlined as a magic literal (the `EASE` tuple defined in one file and inlined in two others). Extract on second use.
- No transitional names in permanent identifiers: `RestaurantFiltersNew` must be renamed when it replaces the old one, not shipped.
- No hardcoded secrets/placeholder values (dev IPs, personal URLs, test openids) — env vars or config.
- Unused params prefixed `_` only as a last resort; prefer removing them.
