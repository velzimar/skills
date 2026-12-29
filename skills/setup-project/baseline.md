# Baseline

What the code reaches by the end of phase 0.5, in any language. A line that needs a part the project lacks (an API, a database, a web app) doesn't apply. A line that carries out a code practice the user declined doesn't apply either.

## Structure

- `core/` holds cross-cutting code with no business rules; `modules/<context>/` holds one folder per bounded context. `core` never imports a module, and **lint enforces it**.
- Entry points and route files are thin.
- Code that nothing uses, or that never worked, is gone.

## API

- The contract has one source. Where both sides are TypeScript, it is the shared contracts package. Where they aren't, the API's code generates an OpenAPI file, which is committed; the web app's types are generated from it, and a test fails when the file is stale.
- Input is checked at the edge, by the contract.
- Every error answers one body with a stable code, and one table maps codes to statuses. An unexpected error is logged, and answers without its details.
- The current time comes from an injected clock.
- Every route states who may call it, `public` or `signedIn`, beside its method and path. Leaving it out fails to compile, or stops the app at start where the language can't check it. `signedIn` is refused by one guard before the input is read, and the generated API docs show it. Until sign-in exists, that guard refuses everyone in production.
- The process shuts down cleanly: it finishes open requests, then closes the database.

## Database

- The schema changes only through numbered migrations, committed and never edited once merged. No schema sync at start.
- Postgres runs in Docker with a named volume and a health check. Its port is free of the user's other projects: check the running containers and their compose files.
- Demo data goes in with one command that is safe to run twice.

## Settings

- Settings are read once, in one place, and checked at start: a missing or malformed one stops the app and is named.
- `.env.example` lists every setting, with values that work locally as they are. Files with real values are out of git.
- Development needs nothing hosted.

## Tests

- Integration tests go through HTTP, against a real, throwaway Postgres, with the app wired as in production and only its edges replaced (clock, mail).
- They cover each route's success, its refusals, and the edges of each rule.

## Web app

- Every call goes through one typed client with a timeout.
- The browser calls the API on the page's own origin, through a proxy, so cookies and CORS need no special case.

## Commands

The same names in every project: `dev`, `build`, `test`, `lint`, `typecheck` (where the language has it), `format`, `db:up`, `seed`, `contract` (where a file is generated), `deps:check`, `deps:update`. They live where the stack keeps its scripts, and `CLAUDE.md` lists them.

- One editor task (`.vscode/tasks.json`) starts everything `dev` needs.
- Tool versions are pinned in files that CI reads too, never restated in the workflow.

## CI and upkeep

- CI on pull requests and on the default branch: format check, lint, types, tests, build. It has read-only permissions, and a new push cancels the old run.
- Dependabot, weekly: minor and patch updates grouped, each major alone.
- Line endings are set in `.gitattributes`.
