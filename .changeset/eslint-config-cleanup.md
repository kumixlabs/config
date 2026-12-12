---
"@kumix/eslint-config": patch
"@kumix/eslint-config-react": patch
"@kumix/eslint-config-vite": patch
---

Lint `.mts`/`.cts` files (replaces the non-standard `mtsx`), remove the no-op `.tsx` `ecmaFeatures.jsx` override, and drop `typescript-eslint` from the react/vite `dependencies` (already provided by `@kumix/eslint-config`).
