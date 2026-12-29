# TypeScript and JavaScript

## Always a Turborepo

A JavaScript project is a **Turborepo on pnpm workspaces**, even with a single app: `apps/*` and `packages/*`, as the Folder structure practice lays out. A new package is created only when two apps share it, apart from `packages/config`.

The one exception is a lone web app whose API is in another language and another repo: it keeps its single-package layout, with `src/app` or `src/routes`, `src/core` and `src/modules`.

New code is TypeScript in strict mode. In an existing JavaScript project, allow JavaScript beside it and convert files as phases touch them.

## Defaults for a new project

Suggest these, and let the user change any: NestJS, Prisma and Postgres for the API; React, Vite, TanStack Router and TanStack Query for the web app, or Next.js when pages must be found by search engines; Tailwind; Zod; Vitest and Testcontainers; Playwright for the critical flow; ESLint and Prettier.

An existing project keeps the tools it has when they do the job, such as Biome.

## Root

- `package.json`: private, with `packageManager` pinning pnpm and `engines` naming Node. Its scripts call `turbo run <task>`, except `format`, `db:up` and `deps:*`, which run directly.
- `.node-version`, read by CI.
- `pnpm-workspace.yaml`: `apps/*`, `packages/*`, and the packages allowed to run install scripts.
- `turbo.json`:
  - `build` depends on `^build` and lists its `outputs`; a wrong list restores an empty build from the cache.
  - `lint`, `typecheck` and `test` depend on `^build`, since they read the packages' output.
  - `dev` is `persistent` and not cached. `test` is not cached: it depends on Docker, which Turborepo doesn't see.
  - Code generation (such as Prisma's client) is its own task that the others depend on.
  - Settings that change a build's output are listed in `env`, or the cache serves a build made with the old ones.
- Commit `pnpm-lock.yaml` as the only lockfile.

## Moving an existing project in

1. Move each app with `git mv` into `apps/<name>` in a commit that changes nothing else, so its history follows.
2. Add the root files, delete the old lockfiles and install with pnpm. pnpm hides undeclared dependencies: add each one it reveals to the package that imports it.
3. Fix what names the old paths: CI, Dockerfiles, hosting settings, editor settings. Hosting settings live outside the repo: list them in the report.
4. Extract `packages/contracts` and `packages/domain` only for code that is already duplicated.

Merging several repos keeps each one's history (`git subtree add`), and leaves the old repos untouched.

## Boundary lint

- ESLint: `no-restricted-imports` with a `patterns` group for the modules folder, in a config block whose `files` is `src/core/**`.
- Biome: `style/noRestrictedImports`, in an `overrides` entry that includes `src/core/**`.

Cover both the alias (`@/modules/**`) and relative paths (`**/modules/**`).

## Beside an API in another language

`openapi-typescript` generates the types and `openapi-fetch` is the client. Leave the generated file out of lint and format. The proxy is Vite's `server.proxy` or Next.js `rewrites`.

`temporal-polyfill` covers Temporal wherever the runtime lacks it.
