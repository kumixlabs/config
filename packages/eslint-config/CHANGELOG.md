# @kumix/eslint-config

## 0.1.3

### Patch Changes

- [`edfaaea`](https://github.com/kumixlabs/config/commit/edfaaea2d587f9e72fd04e85cb2b8de4bedebecc) Thanks [@lukmanaviccena](https://github.com/lukmanaviccena)! - Lint `.mts`/`.cts` files (replaces the non-standard `mtsx`), remove the no-op `.tsx` `ecmaFeatures.jsx` override, and drop `typescript-eslint` from the react/vite `dependencies` (already provided by `@kumix/eslint-config`).

## 0.1.2

### Patch Changes

- [`e5138f1`](https://github.com/kumixlabs/config/commit/e5138f1a35e881f640dfed6502faef00f1a14ed4) Thanks [@kumixio](https://github.com/kumixio)! - Remove duplicate presets. `base`/`reactFull`/`viteFull` were aliases of `fast`/`reactFast`/`viteFast`. Use `fast`, `reactFast`, and `viteFast` respectively.

## 0.1.1

### Patch Changes

- [`189383e`](https://github.com/kumixlabs/config/commit/189383eb931723433bc12a046388df87e4a3b3ba) Thanks [@kumixio](https://github.com/kumixio)! - Narrow the private-member `naming-convention` rule to the
  `["property", "accessor", "method"]` selectors so constructor parameter
  properties (`constructor(private foo: string)`) are no longer flagged.
  The leading-underscore requirement still applies to ordinary private
  properties, accessors, and methods.

## 0.1.0

### Minor Changes

- [`96744ad`](https://github.com/kumixlabs/config/commit/96744ad4cef9beae5d3f063f491f5dc6b6e5792b) Thanks [@kumixio](https://github.com/kumixio)! - Initial release of `@kumix/eslint-config`.

  Flat ESLint config (ESLint 9+, ESM-only) focused on type-aware linting, designed to run alongside `@kumix/biome-config` which handles formatting and import sorting. Includes:
  - ESLint recommended rules plus typescript-eslint `strictTypeChecked` and `stylisticTypeChecked`.
  - Turborepo config via `eslint-config-turbo`.
  - Browser, ES2024, and worker globals, with CommonJS handling for `*.cjs` and common config files, and type checking disabled for plain `.js`/`.cjs`/`.mjs`.
  - Custom rules: enforced member accessibility (no `public` keyword) and leading-underscore naming for private members; rules covered by Biome (unused vars, non-null assertions) turned off.

  Exposed as `configs.base` and `configs.fast` (currently aliases of the same config).
