# cofiswarm-mode-sdk

Go library (plus legacy C++ mode headers) that implements Cofiswarm orchestration modes and an HTTP server scaffold for mode services.

Part of [Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/). Author: Bret Kuhne, Coficube LLC.

## What it does

This repository is a self-supporting Go module. Mode services (for example `mode-flat`) import [`pkg/mode`](pkg/mode) and call `NewServer` to serve the shared HTTP contract. The package:

- Loads YAML mode config (`dispatch_url` and `slot_manager_url` are required)
- Loads the agent roster from a swarm config JSON file
- Runs one of four orchestration modes: **flat**, **pipeline**, **cascade**, **router**
- Calls per-agent inference over OpenAI-compatible HTTP (`llama` in-package; `mlx` and `vllm` via sibling backend modules)
- Optionally prepends a RAG context block for targeted agents (`mode_config.rag`)
- Returns a JSON envelope `{ mode, agents, final, meta }` (or SSE for streaming)

### HTTP endpoints (`Server.Handler`)

| Method | Path | Behavior |
|--------|------|----------|
| `GET` | `/healthz` | `200` with body `ok` |
| `GET` | `/v1/info` | JSON: `mode`, `dispatch_url`, `slot_manager_url` |
| `POST` | `/v1/execute` | JSON body `{ "prompt", "mode_config" }` → envelope |
| `POST` | `/v1/execute/stream` | Same body; SSE events (`session`, `token`, `agent_done`, …, `done`) |

Empty `prompt` → `400` `{"error":"empty prompt"}`. Mode names are normalized by lowercasing and stripping a `mode-` prefix (`mode-flat` → `flat`).

### Modes

| Mode | Non-stream (`ExecuteMode`) | Stream (`/v1/execute/stream`) |
|------|----------------------------|-------------------------------|
| `flat` | Fan-out to roster agents in parallel; `final` is null | Streams the **first** healthy agent only, then finishes |
| `pipeline` | Sequential hand-off; last output is `final` | Streams each stage with `stage` events |
| `cascade` | Flat fan-out, then a synthesizer agent (`synthesizer`, default `synthesis`) sets `final` | Streams workers, then `synthesis_start` + synthesizer |
| `router` | Classifier agent (`classifier`, default `foreman`) picks names via `SELECTED: …`; those agents run | Streams classifier, emits `selected`, then selected agents |
| anything else | `StubEnvelope` (`meta.stub=true`, echoes the prompt) | `501` `stream not implemented for mode …` |

Supported inference engines on an agent: `llama` (default), `mlx`, `vllm`. Other engines are skipped / reported unavailable.

### Legacy C++ (not a standalone build)

[`include/cofiswarm/`](include/cofiswarm/) and [`src/`](src/) hold coordinator-era mode registry and prompt helpers (`modes::register_mode`, `mode_module::*`). They `#include` `agent.h` / `json.hpp`, which are **not** in this repository, so these sources do not compile here. See [`docs/MODES-LEGACY.md`](docs/MODES-LEGACY.md).

## How it fits in Cofiswarm

Cofiswarm’s Go repos are self-supporting modules of a larger Go application. This module is the shared mode runtime: dispatch and per-mode binaries depend on it for execute/stream, roster loading, RAG injection, and engine routing. Inference engines themselves live in `cofiswarm-backend-mlx`, `cofiswarm-backend-vllm`, and the in-package llama OpenAI client; the shared `InferenceBackend` interface is `cofiswarm-backend-sdk`.

## Requirements

- Go **1.25.0** or newer (see `go.mod`)
- Network access to fetch module dependencies:
  - `github.com/keepdevops/cofiswarm-backend-sdk`
  - `github.com/keepdevops/cofiswarm-backend-mlx`
  - `github.com/keepdevops/cofiswarm-backend-vllm`
  - `gopkg.in/yaml.v3`
- A reachable agent roster and OpenAI-compatible backends for real inference (not required to build or unit-test)

## Install / build

```bash
git clone https://github.com/keepdevops/cofiswarm-mode-sdk.git
cd cofiswarm-mode-sdk
go build ./...
```

`go build ./...` succeeds (library packages only; there is no `cmd/` binary).

As a dependency:

```bash
go get github.com/keepdevops/cofiswarm-mode-sdk@latest
```

## Usage

### Library (mode service)

```go
package main

import (
	"net/http"

	"github.com/keepdevops/cofiswarm-mode-sdk/pkg/mode"
)

func main() {
	// Typical deploy path: $XDG_CONFIG_HOME/cofiswarm/<mode>/<mode>.yaml
	srv, err := mode.NewServer("mode-flat", "/path/to/mode-flat.yaml")
	if err != nil {
		panic(err)
	}
	http.ListenAndServe(srv.Addr(), srv.Handler())
}
```

Default listen address when `listen` is omitted: `:8020`.

### Commands verified in this environment

```bash
go build ./...
go test ./...
make test
# make test runs:
./test/scripts/assert-layout.sh mode-sdk
```

Results here: `go build ./...` OK; `go test ./...` OK (`pkg/mode`); `make test` prints `ok: standalone layout for mode-sdk`.

Smoke against a local server with a YAML config that sets `dispatch_url`, `slot_manager_url`, and `swarm_config_path` (agents on closed ports):

- `GET /healthz` → `200 ok`
- `GET /v1/info` → mode + configured URLs
- `POST /v1/execute` with a prompt → envelope with `[unavailable: … not healthy]` per agent when no backend is up
- `POST /v1/execute/stream` → SSE `session` then `error` (`no healthy agent for stream`) when nothing is healthy
- empty prompt → `400`

## Configuration

YAML fields (`LoadConfig`):

| Field | Required | Notes |
|-------|----------|--------|
| `dispatch_url` | yes | Also overridable via `COFISWARM_DISPATCH_URL` |
| `slot_manager_url` | yes | Also `COFISWARM_SLOT_MANAGER_URL` |
| `mode` | no | Defaults to the name passed to `NewServer` |
| `listen` | no | Default `:8020` |
| `swarm_config_path` | no | Roster JSON; else `COFISWARM_SWARM_CONFIG`, else `$XDG_CONFIG_HOME/cofiswarm/config/swarm-config.json` (or `~/.config/cofiswarm/...`) |
| `infer_host` | no | Default `127.0.0.1`; override with `COFISWARM_AGENT_HOST` |
| `kvpool_url` | no | Env: `COFISWARM_KVPOOL_URL` |
| `agent_registry_url` | no | Env: `COFISWARM_AGENT_REGISTRY_URL` |
| `default_max_tokens` | no | Falls back to `256` when unset/zero |

Roster JSON shape: `{ "agents": [ { "name", "port", "engine"|"backend", "model", "system_prompt", "max_tokens" } ] }`.

Per-request `mode_config` (JSON on execute): optional `max_tokens`, `agents` (name filter / pipeline order), `synthesizer`, `classifier`, `max_select`, and `rag: { block, agents }`.

Path helpers in [`internal/xdgpath`](internal/xdgpath) resolve under XDG dirs (`XDG_CONFIG_HOME` / `XDG_DATA_HOME` / `XDG_STATE_HOME`), not a system-wide FHS tree. The test sandbox under `test/standalone/` is XDG-shaped; source `test/scripts/env.sh` to point the XDG vars at it.

## Status / limitations

- **No shipped binary.** Consumers wire `NewServer` themselves.
- **Stub path.** Unknown modes, missing roster files, or zero reachable agents return `StubEnvelope` / stub meta (`meta.stub`, often `infer_error`) instead of failing the HTTP status on `/v1/execute`.
- **Flat stream is single-agent.** `StreamFlat` breaks after the first healthy agent; non-stream `flat` still fans out to all.
- **MLX is host-local.** Non-`127.0.0.1`/`localhost` `infer_host` errors for `mlx` agents.
- **vLLM needs `model`.** Agents with `engine`/`backend` `vllm` and an empty `model` fail loudly.
- **C++ tree is incomplete here.** Headers reference `agent.h` and `json.hpp` outside this repo; `docs/MODES-LEGACY.md` describes an older coordinator archive build that is not present in this tree.
- **Layout check is structural.** `assert-layout.sh` only verifies `test/standalone/` directories for role `mode-sdk`.
- **No CI workflow** in this repository.
- Module version file: `VERSION` is `v1.2.4` (informational; Go consumers use module versions/tags).

## License

Apache License 2.0. See [LICENSE](LICENSE).

Copyright 2026 Bret Kuhne, Coficube LLC.
