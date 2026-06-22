# Go Design Patterns Demos — Learning Workspace

This repository is a personal Go/Golang learning workspace for practicing design patterns, small service boundaries, adapter-style code, worker pools, and streaming-related package design. It is not production software.

## Learning Goals

- Practice Go implementations of common design patterns.
- Compare small standalone examples with larger web/API examples.
- Study adapters, repositories, factories, builders, abstract factories, and worker pools.
- Explore how package boundaries affect testability and reuse.
- Keep multiple small Go modules organized as one learning collection.

## Tech Stack

- Go / Golang
- Chi router in web/API examples
- MySQL/MariaDB and PostgreSQL driver examples
- Docker Compose for local database experiments
- Worker-pool and streaming package examples
- `ffmpeg`/HLS-oriented abstractions in the streamer demos

## Application Domain

The workspace contains several independent examples:

| Folder | Shape | What it demonstrates |
| --- | --- | --- |
| [`Simple Examples`](./Simple%20Examples/) | small standalone programs | adapter, factory, abstract factory, fluent builder, worker pool |
| [`go-breeders`](./go-breeders/) | Go web app module | repository pattern, adapters, factories/builders, local DB-backed handlers |
| [`go-breeders-remote`](./go-breeders-remote/) | Go API module | remote service/API version of the breeders example |
| [`go-workerpool`](./go-workerpool/) | small module/app | worker-pool based processing example |
| [`streamer`](./streamer/) | reusable package module | streaming/HLS-oriented package design, encoders, worker pools, tests |

## Architecture Overview

- The repository root is a catalog/workspace, not a single Go module.
- Some child folders are independent Go modules with their own `go.mod`.
- `Simple Examples` contains tiny single-file examples rather than a module.
- The breeders examples demonstrate larger pattern composition in web/API code.
- The streamer examples demonstrate reusable package boundaries and testable worker-pool behavior.

## Project Structure

```text
go-design-patterns/
├── Simple Examples/       # minimal design-pattern demos
├── go-breeders/           # web app using patterns around pets/breeders
├── go-breeders-remote/    # API/remote variant
├── go-workerpool/         # worker-pool app/package demo
└── streamer/              # streaming package demo
```

## Running Locally

Run Go commands from the specific module or example you want to study.

```bash
cd streamer
go test ./...
```

```bash
cd go-breeders
go test ./...
```

```bash
cd "Simple Examples/factory"
go run .
```

Some examples need local services such as MariaDB/MySQL via Docker Compose.

## Tests

- Run tests per module with `go test ./...`.
- Some simple examples are runnable demos without tests.
- DB-backed examples may require local Docker/database setup depending on the package.

## Configuration / Secrets

- Demo database passwords appear in local Docker Compose and default DSN strings.
- Those values are course/local-learning defaults only; do not reuse them in production.
- `streamer/enc.key` is local key material and should not be committed.
- Keep generated media, local keys, DB data, and IDE files out of version control.

## Notes For Future Study

- Compare simple pattern examples with the larger breeders implementations.
- Identify where interfaces improve testability and where they add unnecessary complexity.
- Add tests to the simple examples if they become more than demonstrations.
- Study package boundaries between `streamer`, app code, and adapter code.
- Consider adding a root `go.work` only if cross-module development becomes useful.

## Git / Remote Publishing

- Intended GitHub repository: `spleen1334/go-design-patterns-demos`.
- Publish as a learning workspace containing multiple independent examples/modules.
- Keep local keys and generated files out of the public repository.

## Suggested GitHub Topics

- go
- golang
- learning-project
- design-patterns
- adapter-pattern
- factory-pattern
- builder-pattern
- abstract-factory
- repository-pattern
- worker-pool
- streaming
- hls
- chi-router
- docker-compose

## Status

- Personal learning workspace.
- Multiple demos/modules.
- Educational code only, not production software.
