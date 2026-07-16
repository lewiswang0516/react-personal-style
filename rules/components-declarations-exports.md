# Components: function declarations, disciplined exports

Exported components are function declarations, never arrow consts and never `React.FC`.
Arrow functions are only for handlers, inline `.map` callbacks, and hook callbacks.

Components use named exports — always. `export default function` exists only where the framework requires it (Next.js pages/layouts/route files).
This is a settled decision (2026-07): the study-pilot default-export-barrel style is legacy; do not follow it in new code.

File naming: PascalCase for feature/primitive component files (`Calendar/index.tsx`, `Button.tsx`); kebab-case for lib/util/store files. Pick one casing per folder and never mix (`CodeBlock.tsx` and `code-block.tsx` in the same folder is a bug).

```tsx
// Good — route entry
export default async function CalendarPage() { ... }

// Good — shared component
export function Reveal({ delay = 0, y = 24 }: RevealProps) { ... }

// Bad — legacy style (nothing-but-fun era), do not write new code like this
const SecondHand: React.FC = () => { ... };
export default SecondHand;
```

Why: function declarations hoist, name themselves in stack traces, and `React.FC` adds nothing since implicit-children was removed. This was a deliberate migration in his recent repos (0 `React.FC` in study-pilot/portfolio vs 44 in the older codebase).
