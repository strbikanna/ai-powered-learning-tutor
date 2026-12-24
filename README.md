# AI-Powered Learning Tutor

An AI tutor that turns a learner's goal into a structured plan, teaches selected
topics, generates practice, and evaluates answers to uncover knowledge gaps.

> **Project status:** The repository contains the documented application
> structure and local-service setup. Tutor behavior, API contracts, and user
> interface features have not been implemented yet.

## Intended learner experience

1. Define a learning goal.
2. Receive an AI-generated, structured learning plan.
3. Select a topic from the plan.
4. Read an explanation and ask follow-up questions.
5. Practice with AI-generated exercises.
6. Submit answers for feedback and identification of knowledge gaps.

## Architecture

| Component | Technology | Responsibility |
| --- | --- | --- |
| Frontend | React, TypeScript | Goals, plans, topic study, chat, and exercises |
| API | FastAPI, Pydantic | REST endpoints and request/response validation |
| Application layer | Python | Coordinates use cases and business logic |
| Agent orchestration | LangGraph | Tutor workflow state, nodes, and conditional decisions |
| LLM integration | LangChain | Prompts, model integration, and tool definitions |
| LLM runtime | Ollama | Runs local language models |
| Persistence | PostgreSQL | Learning plans, sessions, and conversation data |
| Observability | Langfuse | Traces and monitors AI executions |
| Testing | Pytest | Backend, API, and AI workflow tests |
| Local infrastructure | Docker Compose | Runs local development dependencies |

See [the architecture guide](docs/architecture.md) for the proposed backend
layout and workflow boundaries.

## Local development services

Requirements: Docker with the Compose plugin and the Ollama Docker image
requirements (including sufficient disk space for your selected model).

```shell
cp .env.example .env
docker compose up -d
docker compose exec ollama ollama pull llama3.2
```

PostgreSQL is available on `localhost:5432` and Ollama on
`http://localhost:11434`. The example database credentials are for local
development only. Do not reuse them outside your machine.

Configuration and current scaffold status are described in
[the development guide](docs/development.md). Application install, run, and
test commands are not available yet because package manifests and application
behavior have not been added.

## Project guidance

- [Architecture](docs/architecture.md)
- [Development setup](docs/development.md)
- [Repository instructions for Copilot](.github/copilot-instructions.md)
