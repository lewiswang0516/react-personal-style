# Props typing: interface for reusable, inline for local

Reusable components get a named `interface XxxProps` declared immediately above the component.
Small single-use/local components may use an inline object-literal type in the signature.
Default values via destructuring, never `defaultProps`.

```tsx
// Reusable — named interface
interface CalendarViewProps {
  events: CalendarDisplayEvent[];
  counts: { homework: number; weekly: number };
}
export function CalendarView({ events, counts }: CalendarViewProps) { ... }

// Small local — inline type is fine
export function ModeToggle({
  current,
  offset = "bottom-6",
}: {
  current: "ask" | "portfolio";
  offset?: string;
}) { ... }
```

General TS split: `interface` for object shapes (extend when related), `type` for unions and derived types.
Domain values are literal unions (`status: "idle" | "streaming"`), not strings or enums.
Prefer `import type { ... }` for type-only imports.
