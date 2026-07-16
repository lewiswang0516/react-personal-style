# Hooks: extract on duplication, return named objects

Extract a custom hook when logic is duplicated or non-trivial (~40+ lines of stateful logic), not speculatively.
Co-locate feature hooks in the feature's `hooks/` folder; only promote to a shared location when a second feature needs it.

- Naming: `useXxx`. Declare `UseXxxOptions` / `UseXxxResult` interfaces for anything with more than one param or return field.
- Return a named object (`{ messages, status, send, stop }`), never a tuple.
- Wrap returned functions in `useCallback` with honest dependency arrays. Do not call stateful functions from `useEffect(..., [])` when they close over changing values — a recurring stale-closure bug in his early code.
- Clean up timers/subscriptions in the effect teardown.

```ts
interface UseNoteAutosaveOptions { noteId: string; onError?: (e: Error) => void }
interface UseNoteAutosaveResult { status: "saving" | "saved" | "error"; setDraft: (v: string) => void }

export function useNoteAutosave({ noteId, onError }: UseNoteAutosaveOptions): UseNoteAutosaveResult { ... }
```

Real precedent: `useNoteAutosave` replaced two near-identical 40-line duplicates; `useAnswerSubmission` / `useSessionFinish` each extracted one multi-step flow.
