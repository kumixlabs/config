# AGENTS.md

Bun monorepo containing shared development configurations (ESLint, Biome, TypeScript) and a private MCP helper server. Turborepo orchestrates tasks, Biome lints/formats, and Vitest runs tests.

## Quick Rules

- Engines: `node >= 24`, `bun >= 1.5.0`.
- Bun version is pinned by `packageManager` in root `package.json`; CI reads it. Never set `bun-version` in workflows or actions.
- `typescript` is a root-only devDependency, pinned to `6.0.3` through `workspaces.catalog` (`"typescript": "catalog:"`). Packages do not declare it; use the root `tsc` via `bun run build` / `types:check`. Stay on 6.x: the ESLint packages run `typescript-eslint` type-aware linting, which needs the TypeScript JS compiler API that TS 7 (native) does not ship.
- Never edit `bun.lock` by hand — run `bun install`.

## Package Architecture

Every package is located in `packages/`. No `apps/` directories exist yet.

- **Build-reliant packages** (use `tsc` to build):
  - `@kumix/eslint-config` — Base ESLint flat config. Built with `tsc -p tsconfig.build.json`.
  - `@kumix/eslint-config-react` — React ESLint preset. Built with `tsc -p tsconfig.build.json`. Depends on `@kumix/eslint-config`.
  - `@kumix/eslint-config-vite` — Vite and React Refresh preset. Built with `tsc -p tsconfig.build.json`. Depends on `@kumix/eslint-config` & `-react`.
  - `@kumix/mcp` — Private Model Context Protocol server. Built with `tsc`.
- **Config-only packages** (no build step, ship raw configs from root):
  - `@kumix/tsconfig` — TypeScript base & platform-specific configs.
  - `@kumix/biome-config` — Shared Biome config rules (`base.jsonc`).

Internal packages reference each other via `"workspace:*"` protocol.

## Commands

Run all command scripts from the workspace root:

- `bun run build` — Builds all packages via turbo (depends on `^build`).
- `bun run types:check` — Runs `tsc --noEmit` on packages (depends on `^build`).
- `bun run lint` — Runs Biome checks over the codebase (no turbo task). Does not write.
- `bun run lint:fix` — Runs Biome checks with `--write --unsafe`.
- `bun run format` / `bun run format:check` — Formats / checks formatting via Biome.
- `bun run test` — Runs Vitest unit tests (depends on `^build` and own `build`).
- `bun run clean:all` — Clears cache files, node_modules, build outputs, and lock files.

### Verifying Changes

- **Test one package:** `bunx turbo run test --filter=@kumix/eslint-config`
- **MCP Server execution check:** `@kumix/mcp` test script runs its executable output with `--test` to verify load behavior against the compiled `dist/index.js`. Turbo's `test` task depends on `build`, so `bun run test` handles it; only build manually when running `bun run test` from inside `packages/mcp`. Vitest tests for the eslint packages run against `src/` directly and do not require a build first.

## Pipeline (turbo.json)

`build` and `types:check` depend on `^build`. `test`, `test:coverage`, and `start` depend on `^build` and their own `build`.

## CI & Publishing

- **CI Pipeline:** Pull request validation (`lint.yml`) runs the following sequence: `build -> lint -> types:check -> test`. Bun comes from `packageManager`.
- **Releasing:** Triggered automatically via push to `main` with package updates. The release workflow uses Changesets and checks out with `fetch-depth: 0` so tags exist. Do not invoke `bun run release` locally.
- **`scripts/publish.sh`:** Idempotent — skips packages whose exact local version is already on the registry (`npm view pkg@version`). Tags are created only after every package published successfully.
- **Changesets Quirks:**
  - `@kumix/mcp` is ignored in Changesets config (never versioned or published).
  - `updateInternalDependencies` is set to `"patch"`. A change to `@kumix/eslint-config` will trigger automatic version updates across all React and Vite ESLint presets.
- **Dependabot:** Weekly npm updates at the root (single `bun.lock` covers all workspaces) and GitHub Actions updates.

## Commit Convention

Commitlint enforces Conventional Commits with types `feat`, `feature`, `fix`, `perf`, `refactor`, `revert`, `docs`, `build`, `test`, `ci`, `style`, `chore`.

## Operational Gotchas

- **No tsup/bundlers:** Package compilation relies strictly on `tsc`.
- **No lint task in turbo:** Biome acts directly on the workspace layout.
- **Tests are type-checked, not linted or built:** Each build package's `tsconfig.json` covers `src/` + `test/`; `tsconfig.build.json` adds `rootDir: src` and excludes `test/`. Biome skips `test/` (`!!**/test` is a force-ignore in `@kumix/biome-config/base.jsonc`), so lint-staged is a no-op on staged test files.
- **Git hooks:** pre-commit runs lint-staged (Biome on staged files), commit-msg runs commitlint.
