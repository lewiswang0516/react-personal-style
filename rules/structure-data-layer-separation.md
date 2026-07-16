# Structure: data layer never lives in components

Constant across every era of his code: API/data access is a separate layer, and components never see raw backend shapes.

- Feature-first folders: a feature is a folder with `index.tsx` plus co-located `types.ts`, `hooks/`, and mapper files.
- One data module per domain (`services/secondhand.ts`, `server-actions/bookmarks/`), not per component.
- A mapper/transform layer (`api-mapper.ts`, `transforms.ts`) reshapes backend data into component props. If a component destructures a DB row, that's a violation.
- Pure business logic goes in `lib/domain/`-style pure modules (e.g. `spaced-repetition.ts`), testable without React.
- Layered dependency direction: Page → Feature → Layout → Primitive → UI. Lower layers never import upward.

```
src/components/features/Calendar/
  index.tsx        # component, consumes CalendarDisplayEvent
  api-mapper.ts    # DB shape -> CalendarDisplayEvent
  types.ts         # CalendarDisplayEvent, CalendarEventCategory
  hooks/
```

Fetching itself follows the repo's stack (server actions, TanStack Query, service modules) — the invariant is the separation, not the mechanism.
