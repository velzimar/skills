# Go

## Layout

```
main.go                       starts the API
cmd/<job>                     seed; openapi, which writes openapi.json
internal/app                  puts core and the modules together
internal/core/<job>           config, clock, database, domainerr, httpapi
internal/modules/<context>    its types, service.go, routes.go
migrations/                   numbered SQL files, embedded in the binary
test/                         integration tests
```

No repository layer over an ORM and no DTO folder: add a file only when it holds a rule.

## Defaults for a new project

Huma for the contract, on the standard library's router; Postgres through pgx, with GORM if the user wants an ORM; goose for migrations; testcontainers-go; golangci-lint. An existing project keeps its router: Huma has adapters for the common ones.

## The practices in Go

| Practice                | In Go                                                                                                                                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Folder structure        | The layout above, with `internal/` in place of `packages/`.                                                                                                                                             |
| Zod contracts           | A route's input and output structs are the contract, with rules as Huma tags; `openapi.json` is generated from them.                                                                                    |
| Routes in the contracts | One `Register` helper in `core/httpapi` is the only way to add a route; `forbidigo` bans Huma's own. Who may call it (`Public` or `SignedIn`) is a required argument, whose zero value panics at start. |
| Client ids              | UUIDv7 from `google/uuid`; `deleted_at` columns.                                                                                                                                                        |
| Temporal                | `time.Time` in UTC, from a `Clock` interface in `core/clock`; `time.Now()` only there.                                                                                                                  |
| One error body          | `domainerr.Error` with a code and no HTTP; the status table is in `core/httpapi`. Replace Huma's own error constructor too, so validation failures answer the same.                                     |
| Timeout and retry       | A `context` deadline on every outgoing call; `http.Server` timeouts set.                                                                                                                                |
| Tests                   | `test/`, one container per run started in `TestMain`, tables emptied between tests, requests through `httptest`.                                                                                        |

## Tooling

- Commands: a `package.json` that only names scripts when a JavaScript repo sits beside it, so both answer to the same names; otherwise a `Makefile` or `Taskfile.yml`, whichever the user's machine can run.
- golangci-lint runs at a pinned version through `go run …@<version>`, so nothing is installed by hand. Boundaries are `depguard` rules: `internal/core/**` may not import modules or `internal/app`, and `domainerr` may not import `net/http`.
- CI adds `test -z "$(gofmt -l .)"` and `go mod tidy -diff`.
- `misspell` flags text that isn't English: leave it off when the product's text is in another language.

## Known traps

- On Windows, Testcontainers' cleanup container needs `TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE=/var/run/docker.sock`; set it in the test harness when `runtime.GOOS` is `windows`.
- Huma answers a failed validation with 422 by default; decide on 400 or 422 once, in `core/httpapi`.
- A path parameter in an embedded, unexported struct is silently left empty: declare it on the input struct itself.
- pgx reads `timestamptz` in the machine's zone: set the codec's scan location to UTC.
