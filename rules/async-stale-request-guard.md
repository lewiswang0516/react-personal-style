# Async: guard against stale responses

Any component/hook that fires async requests whose responses set state must guard against out-of-order arrival. His signature idiom is a request-id ref:

```ts
const requestIdRef = useRef(0);

async function load() {
  const requestId = ++requestIdRef.current;
  setLoading(true);
  try {
    const data = await api.getItems(filters);
    if (requestId !== requestIdRef.current) return; // stale — a newer request superseded this one
    setItems(data);
  } finally {
    if (requestId === requestIdRef.current) setLoading(false);
  }
}
```

- Use `AbortController` when the transport supports cancellation (fetch/SSE); keep the ref guard when it doesn't.
- Debounced autosave combines both: debounce timer + request-id guard + teardown that flushes or cancels on unmount.
- Loading state is an explicit machine where it matters: `"saving" | "saved" | "error"`, not a lone boolean, when the UI distinguishes those states.

This pattern appears independently in nothing-but-fun (list filtering) and study-pilot (note autosave) — it is a deliberate habit, keep it.
