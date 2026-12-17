# EvoAgent multi-agent workspace

This is the final source-code entry point for the course project. The application plans tasks from user requests, runs participating agents with controlled tools, and saves published artifacts, execution receipts and optional independent reviews.

## Final version

- Main repository: [JunlangHuang004/evo-agent-platform](https://github.com/JunlangHuang004/evo-agent-platform).
- Selected source: [buluu97/evo-agent-platform, latest-1124](https://github.com/buluu97/evo-agent-platform/tree/latest-1124), commit `0c942fa53e697e409f0fc4c2f03941f0a37b0463`.
- Runtime: `delivery-v9-local-react`. The final runtime uses a local ReAct execution loop and direct provider requests. CrewAI belongs to earlier experiments and is not a runtime dependency.
- Integration and historical branch heads: [final version record](docs/submission/final-version.md).

The application lives at the repository root. Original development branches and commit authors remain available. Historical tests retain the source versions on which they were executed.

## Requirements

Use Python 3.12 and a running Docker engine. The file sandbox uses POSIX filesystem operations, so run the server on Linux or macOS. On Windows, use a Linux environment such as WSL2 with Docker Desktop integration enabled.

Docker provides isolated Python, JavaScript and Chromium execution without host execution fallback. Model access requires a locally configured DeepSeek API key. Web search additionally requires a SerpAPI key when a task uses search.

## Setup and start

Run these commands in the repository root in a Linux/macOS shell or WSL2:

```sh
git clone https://github.com/JunlangHuang004/evo-agent-platform.git
cd evo-agent-platform
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
cp config-deepseek/.env.example config-deepseek/.env
```

Edit `config-deepseek/.env` and fill `LLM_API_KEY` locally. Fill `SERPAPI_API_KEY` only if web search is needed. Real configuration and generated runtime data are ignored by Git.

Prepare execution images and start the server:

```sh
docker pull python:3.11-alpine
docker build -t evo-agent-browser:1.64.1 docker/browser
python server.py --port 8100
```

Open [http://127.0.0.1:8100](http://127.0.0.1:8100). Keep the server and Docker running. Use `--port 8102` if 8100 is occupied. The HTTP service binds to localhost and is intended for local use.

For a custom container deployment, the browser runner, workspaces and evidence directories must use paths visible to the Docker daemon. An arbitrary path visible only inside the server container will not work for nested Docker bind mounts. The commands above run the server in the host Linux environment.

## Use the workbench

1. Choose a team or create a custom team. Configure role prompts and capability profiles as needed.
2. Select participating agents and send the request in task mode. Answer clarification questions and operation approvals in the UI.
3. Inspect the task board and tool receipts. Continue related follow-up tasks in the same team's group channel to carry forward authorized artifacts and prior context.
4. Download published files or the ZIP bundle. Keep the exported relative file layout when opening a generated application.

Execution status and product acceptance are separate records. Completed execution and downloadable files can still have an unassessed product verdict when no independent review was performed. Use actual review and test evidence when reporting acceptance.

Ordinary adapter requests disable thinking. Reviews and repeated tool errors use low-effort thinking. Per-agent/channel memory records experience and adoption; implemented recall does not by itself establish measured improvement.

## Local verification

The offline suite uses fixtures and mocks and does not require funded model calls:

```sh
python -m unittest discover -s tests -q
```

Check UI JavaScript syntax using the prepared browser image:

```sh
docker run --rm -v "$PWD/web:/web:ro" evo-agent-browser:1.64.1 node --check /web/app.js
```

Real model tasks and Mid/Final Test runs are separate from offline checks. The workbench offers original Mid-Test inputs under its sample/evaluation controls. Raw execution records and generated products remain local unless exported.

## Source layout

- `server.py`: HTTP API and local web server.
- `live/platform.py`: planning, scheduling, collaboration, memory and publication.
- `live/model.py`: local agent execution loop and provider adapter.
- `live/runtime.py`: working context, checkpoints and budgets.
- `vendor/backend/`: adapted tools, isolated execution, artifact snapshots and persistence.
- `web/`: workbench UI.
- `fixtures/mid_test/`: original test inputs.
- `tests/`: offline regression tests.
- `.platform/`: ignored local state, workspaces and execution records.

## Development and evidence

The repository retains backend, evaluation, workflow, Mid-Test archive and CrewAI experiment histories. [PR #1](https://github.com/JunlangHuang004/evo-agent-platform/pull/1) records an earlier cross-repository contribution. The final contribution report should map account aliases to members while preserving original commit authors.

The [8099 Mid-Test archive](https://github.com/JunlangHuang004/evo-agent-platform/tree/midtest-protocol-and-profile/reports/midtest-8099-20261123) belongs to that earlier version and is not a six-case acceptance claim for this final snapshot. The [archived source README](docs/archive/README-latest1124-source.md) preserves historical notes; its old paths, dependencies and measurements describe earlier experiments.
