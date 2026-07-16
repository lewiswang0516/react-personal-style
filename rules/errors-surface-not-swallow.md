# GUARD — Errors: surface, never swallow

The dominant flaw in his 2022-2025 code was `catch (error) { console.error(...); return emptyDefault }` — failures degraded silently into empty UI. His recent code fixed this; never regress.

- Data layer: throw, or return a typed failure (`ActionResult`). Never return an empty default that is indistinguishable from a real empty result.
- Hooks: report failures via an `onError` callback (typed error object with enough context: stage, message, id) so the caller decides toast vs log.
- Components: every failed user action produces visible feedback (toast/inline error), plus error reporting where the project has it.
- Expected outcomes (cancellation, validation rejection, not-found fallback) are not errors — handle them as normal flow, don't report them.

```ts
// Bad — legacy pattern, looks safe, hides outages
catch (error) {
  console.error("fetch failed:", error);
  return { items: [], total: 0 };
}

// Good
catch (error) {
  onError?.({ stage: "persist", message: toMessage(error), questionId });
  return { success: false, error: toMessage(error) };
}
```
