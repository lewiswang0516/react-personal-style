# State: local first, global stores small and justified

`useState` for local UI state. A global store (zustand) only for state that is cross-component or must survive navigation/reload — and keep each store small (his stores are 35-109 lines).

- Store files: `xxx-store.ts`, hook named `useXxxStore`.
- Persist with explicit `name`, `version`, and `partialize`; choose sessionStorage vs localStorage deliberately and say why.
- In store updates, return the same `state` reference for no-op updates to skip re-renders.
- No React Context for app data state — Context is for cross-cutting providers (theme, i18n) only. Every context ships a guard hook that throws "must be used within Provider".
- GUARD: never perform UI side effects (toast, navigation, modals) inside reducers/store updaters. Side effects belong in components or hooks. (Recurring flaw in his 2022 Redux code.)

```ts
// Good — no-op skip inside a zustand set
set((state) => {
  if (state.answers[id] === answer) return state;
  return { answers: { ...state.answers, [id]: answer } };
});
```
