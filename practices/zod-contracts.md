# Zod contracts

Request and response shapes are Zod schemas in `packages/contracts`, shared by the API and the web app, and written before either side.

## Rule

- Every request body, query and response is a Zod schema in `packages/contracts`, one file per context, with its TypeScript type inferred from it. `packages/contracts` depends only on `zod`.
- The API validates incoming path params, bodies and queries with those schemas (one validation pipe), and the web app parses responses with them. No second copy of a shape: no per-module DTO classes.
- Every schema that is a body, query or response, and every shape nested in one, is named where it is defined with `.meta({ id })`, using its name from the glossary (`Routine`, `Set`). Array and wrapper aliases, such as `z.array(device)` or `z.object({ routine })`, stay unnamed. API docs generated from the contracts list each named shape once and refer to it by name; one whose input and output differ (a transform or a `.default()`) is listed twice, as `<Name>` and `<Name>Input`.
- What a caller needs to know about a schema or field that its name doesn't say is its `.meta({ description })`, not a doc comment. A note for code readers, such as a check the API makes, stays a comment. A field whose name says enough gets none.
- A new endpoint starts with its contract; the API and the web app are then built against it.
- Controllers stay thin, and a check a schema cannot express belongs in the service: see [Routes in the contracts](routes-in-contracts.md).

## Why

One schema is both the type and the runtime check, on both sides, so the API and the web app cannot drift: a change to a shape breaks the build wherever it is used. Writing it first fixes the interface before either side's details pull it their way. Decorator-based DTOs (`class-validator`) would be a second copy of every shape; keeping the package to `zod` alone keeps it usable from any runtime.

Naming a shape where it is defined, rather than in a registry file, keeps its name beside it, and generated docs show `Routine` instead of an unnamed object repeated in every route that uses it. A description in `.meta` is the only copy, where a doc comment beside it would drift. Both are Zod's own, so the package still depends only on `zod`.
