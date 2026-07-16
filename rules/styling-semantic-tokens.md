# Styling: semantic tokens, hand-rolled variants

Colors always come from named semantic tokens (`text-ink`, `bg-surface`, `border-hairline`, `bg-canvas`), never raw hex or default-palette utilities. Define tokens once (Tailwind `@theme` / CSS custom properties) and support dark mode at the token level.

Variant components use plain lookup objects composed with `cn()` (`twMerge(clsx(...))`) — no cva/class-variance-authority:

```tsx
const variants = { primary: "bg-action text-white", ghost: "text-ink hover:bg-soft" };
const sizes = { sm: "h-8 px-3 text-sm", md: "h-10 px-4" };

<button className={cn(baseStyles, variants[variant], sizes[size], className)} />
```

- Conditional classes via `cn()`, not template-literal ternaries (legacy habit).
- Arbitrary values are banned for sizing/spacing/radius/typography just as for color: no `text-[40px]`, `rounded-[8px]`, `tracking-[-0.024em]`, `max-w-[1300px]`. Use scale utilities or define a token. If a design value genuinely isn't on the scale, add it to the theme once — never inline it. (Settled decision 2026-07; existing arbitrary values in study-pilot are debt, not precedent.)
- In repos with a different styling stack (CSS Modules + design-token custom properties, e.g. pas__unicorn), the invariant carries over: tokens only, no hard-coded values.
