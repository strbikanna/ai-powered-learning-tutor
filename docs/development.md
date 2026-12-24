# Development setup

## Prerequisites

- Git
- Docker with Docker Compose v2
- Ollama and a locally available model, either through the Compose service or
  an existing Ollama instance

Backend and frontend source directories are scaffolded, but application
behavior and package manifests have not been added yet. This guide currently
sets up only PostgreSQL and Ollama; it does not claim that the API or frontend
can be launched.

## Start local services

From the repository root:

```shell
cp .env.example .env
docker compose up -d
docker compose ps
docker compose exec ollama ollama pull llama3.2
```

Services:

| Service | Local address | Purpose |
| --- | --- | --- |
| PostgreSQL | `localhost:5432` | Local application persistence |
| Ollama | `http://localhost:11434` | Local model runtime |

Set `OLLAMA_BASE_URL` to `http://ollama:11434` when the backend runs in the
Compose network, or `http://localhost:11434` when it runs on the host. A model
must be downloaded before it can be used. `llama3.2` is an example; choose a
model compatible with your available hardware and the application configuration.

The `.env` file is local configuration and must not be committed. Values in
`.env.example` are development defaults, not production credentials.

## Stop and reset

```shell
docker compose down
```

The Compose file keeps PostgreSQL data in a named volume. To remove that data
as well as stop the services, run `docker compose down -v`; this is destructive.

## Application checks

Backend, frontend, migration, and test commands will be documented here when
their package manifests and application code are introduced. The intended
backend test framework is Pytest.

## Langfuse

Langfuse is the planned tracing and monitoring integration. A Langfuse server
is not included in the initial local Compose setup; configure the application
with an approved Langfuse endpoint and credentials when that integration is
implemented. Never put actual keys in tracked files or log them.
