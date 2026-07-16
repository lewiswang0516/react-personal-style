# JSX: conditional render with ternary-null, not &&

Conditional rendering uses `cond ? <X /> : null`, never `cond && <X />`.

```tsx
// Good
{meta ? <span className="text-dim">{meta}</span> : null}

// Bad — renders "0" when count is 0
{count && <Badge>{count}</Badge>}
```

Why: `&&` renders falsy left-hand values (`0`, `NaN`, `""`) as text. The ternary form is uniform across his recent code (portfolio site uses it exclusively) and removes the footgun class entirely.

Also: every `.map()` in JSX gets a stable `key` — missing keys were a recurring flaw in his early Taro code.
