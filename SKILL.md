---
name: react-personal-style
description: Lewis (Zian Wang)'s personal React/TypeScript coding conventions, extracted from his repos (study-pilot, portfolio, uq-easygo, nothing-but-fun). Use when writing or reviewing React/TypeScript code in Lewis's personal projects, or when project conventions are silent. Project-level conventions (AGENTS.md, existing patterns in the repo) always override this skill.
license: Personal use
metadata:
  author: lewiswang0516
  version: "0.1.0"
  extracted-from: study-pilot, lewiswang0516, uq-easygo, nothing-but-fun, kexing-easygo org
---

# Lewis's React Style

Personal conventions distilled from cross-repo analysis (2022 Taro/Redux era through 2026 Next.js App Router era).
Recent repos (study-pilot, portfolio site) carry the most weight.
Rules marked GUARD are anti-patterns found in older code that must not regress.

## Precedence

1. The current repo's own conventions (AGENTS.md, existing code patterns, lint rules) win.
2. This skill fills the gaps when the repo is silent.

Example: pas__unicorn uses TanStack Query + CSS Modules + generated API clients — follow that there, not the server-actions/Tailwind patterns below.

## Rules

| Rule | Priority |
| --- | --- |
| [components-declarations-exports](rules/components-declarations-exports.md) | HIGH |
| [components-props-typing](rules/components-props-typing.md) | HIGH |
| [structure-data-layer-separation](rules/structure-data-layer-separation.md) | HIGH |
| [state-local-first](rules/state-local-first.md) | HIGH |
| [hooks-extract-on-duplication](rules/hooks-extract-on-duplication.md) | MEDIUM |
| [async-stale-request-guard](rules/async-stale-request-guard.md) | HIGH |
| [ts-discriminated-results](rules/ts-discriminated-results.md) | HIGH |
| [errors-surface-not-swallow](rules/errors-surface-not-swallow.md) GUARD | HIGH |
| [styling-semantic-tokens](rules/styling-semantic-tokens.md) | MEDIUM |
| [jsx-ternary-null](rules/jsx-ternary-null.md) | LOW |
| [hygiene-no-dead-code](rules/hygiene-no-dead-code.md) GUARD | HIGH |

## Cross-cutting defaults

- Comments and identifiers in English. Chinese only in user-facing strings when the product targets Chinese users.
- Comments state constraints or "why", never "what". When in doubt, no comment.
- Prettier-formatted, 2-space indent, trailing commas. Always `===`, never `==`.
- Prefer `async/await` over `.then()`. Prefer array methods over index loops; when mutating by index is unavoidable, iterate backwards or filter instead of `splice` in a forward loop.
