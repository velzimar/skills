# Routes in the contracts

Each API route is a constant in `packages/contracts`, beside its schemas, and both the API and the web app bind to it. Builds on [Zod contracts](zod-contracts.md).

## Rule

- A route is a plain object made with `route()`: `{ method, path: '/api/things/:id', auth, status, description?, params?, body?, query?, response }`, the last four Zod schemas (`z.undefined()` for no body). `description` is what a caller needs to know that the route's name doesn't say, written there rather than as a doc comment on the constant, and API docs generated from the routes show it. Each context has a routes object; one `routes` export gathers them.
- The API serves a route only through its own `@Route(routes.x)` decorator, which applies the framework's method decorator with the full path, sets the status, marks a `public` route public and validates each path param, the body and the query with the route's schemas. Controllers have no path prefix. A lint rule (`no-restricted-imports`) bans the framework's own method decorators in controllers, and an integration test checks that the served routes and the contracts' routes are the same set, both ways.
- `auth` is required, `'public'` or `'signedIn'`, so a route without it doesn't compile. Authentication is global: a guard refuses every route without a signed-in session unless its contract makes it `public`, and the contract is the only place a route is made public: no separate `@Public()` decorator. API docs generated from the routes mark `signedIn` routes as needing the session cookie and give `public` ones no security requirement.
- The web app calls through `api.call(routes.x, { params, query, body, signal })`, which fills the path, serialises the query, sends the body and parses the answer with the route's response schema, its `params` typed from the `params` schema's input.
- `params` is a Zod object keyed by the path's param names, such as `z.object({ id, entryId: id })` for `/api/things/:id/entries/:entryId`, with one shared `id` schema (`z.uuid()`) for IDs. `route()` requires it exactly when the path has params and refuses a missing, extra or misspelt key at type-check, so no param goes unvalidated. A malformed param answers 400 with the validation error, the issue's path being the param's name; a well-formed ID that doesn't exist still answers 404. Services don't check a path param's format, and generated API docs show it (`format: uuid`).
- Controllers are thin: let `@Route()` validate, call one service method, present the result. A check a schema cannot express (one needing the domain, or the database) belongs in the service, and fails with the same validation error the pipe would.
- A route that answers a file for the browser to save, such as an export, is in the contracts too and names its `download`: a content type and file name, which `@Route()` sends as `Content-Type` and `Content-Disposition: attachment`. Its `response` describes the file (`z.string()` when it isn't JSON). The web app links to its path instead of calling it, so the browser downloads it with the session cookie, and `api.call` refuses a download route at type-check.

## Why

A path and its schemas live in one place, so a call cannot pair a path with the wrong schema, a route changed on the API is followed by the web app without an edit, and a missing param fails to type-check. The lint rule and the set test catch a route that skips the contract. A library such as ts-rest does the same, but would make the contracts depend on more than `zod`.

Who may call a route is read beside its method and path, and a required field leaves no route's access to a default. With one marker, in the contract, a decorator and the contract can't disagree, so no test is needed to keep two in step.

Path params validated like the body and query leave services one less hand-written check, and tell a caller which param is wrong and why, where a 404 for a malformed ID would only say nothing was found. Matching `params`' keys to the path at type-check keeps a misspelt key from leaving a param unchecked.

A download keeps the same single source, and its `response` schema still lets a test parse a JSON file. Fetching it through `api.call` and saving a blob would hold the whole file in memory, give `api.call` a second, non-JSON way to read answers, and put a download under a timeout and retries made for small JSON calls.
