# TS: discriminated unions for fallible results, zod at boundaries

Every fallible operation that doesn't throw returns a discriminated union, discriminated on `success`:

```ts
export type ActionResult<T = undefined> = [T] extends [undefined]
  ? { success: true } | { success: false; error: string }
  : { success: true; data: T } | { success: false; error: string };
```

- The discriminant field is `success` (his repos briefly drifted to `ok` — `success` is canonical).
- Validate external input with zod (`safeParse`) at the boundary; derive TS types from schemas instead of hand-writing duplicates.
- When a data source is untyped (e.g. missing generated DB types), declare a local `type XxxRow = { ... }` and cast once — never `as any`. 59 `as any` casts in two rushed study-pilot files are the documented counter-example; the disciplined local-Row pattern in the same repo is the correct one.
- `unknown` over `any` for genuinely unknown values; narrow with type predicates (`(q): q is NonNullable<typeof q> => q != null`).
