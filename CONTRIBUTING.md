# Contributing to Personal Search

Start with the [local workflow](README.md) and the [documentation index](docs/README.md). Use synthetic data for examples and bug reports. The [ChatGPT fixture](internal/integration/testdata/chatgpt_export_valid.json) has two conversations with two messages each. Keep personal exports, ingestion reports, API tokens and raw search responses out of commits and pull requests.

## Choose the boundary to test

| Change | Code | Focused check |
| --- | --- | --- |
| ChatGPT parsing | [Adapter](internal/chatgpt) and [export contract](docs/chatgpt_export_source.md) | `go test ./internal/chatgpt ./internal/ingest` |
| Google imports | [Importer](internal/googlesearch) and [archive contract](docs/google-search.md) | `go test ./internal/googlesearch` |
| Embeddings and storage | [Providers](internal/embed) and [Qdrant client](internal/qdrant) | `go test ./internal/embed ./internal/qdrant` |
| Search, filters and UI | [Server](cmd/server), [embedded page](cmd/server/web/index.html) and [shared types](internal/model) | `go test ./cmd/server ./internal/model ./internal/chatgptsearch` |
| Assistant integration | [Shared MCP implementation](internal/searchmcp) | `go test ./internal/searchmcp` |

For import changes, test repeated records and malformed input. For search changes, check both source selections, inclusive UTC dates and rejection of ChatGPT-only filters on Google queries. For UI changes, try expanding a ChatGPT conversation and inspecting provenance on a Google result.

## Build and verify

From the repository root with Go 1.23.3 or newer, run the checks relevant to your change.

```sh
go build ./...
go test -v ./...
git diff --check
```

Look for skipped tests in the verbose output. For live checks, use a development Qdrant instance. The [Makefile](Makefile) can reuse a reachable instance or start one. Set `QDRANT_RUNTIME=docker` for Docker Compose.

- `make smoke` exercises ingestion and search with fake embeddings.
- `make integration` runs the integration package. `make acceptance` selects the acceptance scenario.
- `make semantic-smoke` compares fake and Ollama embeddings.
- The [live Google test](cmd/server/google_live_test.go) requires explicit opt-in and retains a synthetic collection.

The optional [snapshot test](internal/chatgpt/snapshot_test.go) expects a specific private export. Use synthetic fixtures for portable regression tests.

## Pull requests

Describe the previous behavior, expected result, checks run and any skipped live checks. Call out changes to IDs, model compatibility or collection layout, including whether users need to reimport. For user-facing changes, keep examples and defaults consistent across the five linked READMEs and update the relevant [reference docs](docs/README.md).
