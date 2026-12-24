# Repository instructions

## Project status and design

This repository is an early scaffold. Read `README.md` and the relevant
documents under `docs/` before making architectural changes; distinguish planned
components from code that actually exists.

The target stack is React/TypeScript, FastAPI/Pydantic, Python application
services, LangGraph orchestration, LangChain integrations, Ollama, PostgreSQL,
Langfuse, Pytest, and Docker Compose.

## Implementation guidance

- Keep API transport, application use cases, tutor orchestration, integrations,
  and persistence concerns in their documented boundaries.
- Define and validate structured inputs and outputs at service boundaries.
- Keep secrets and provider configuration on the server; never expose keys in
  frontend code, tracked files, logs, or traces.
- Preserve learner/session ownership when reading or writing persisted data.
- Add focused tests for new behavior using the test framework already in place.
- Check the existing project commands before running tests or adding tooling.
- Keep changes small and update the applicable documentation when behavior or
  setup changes.

If a requested implementation decision is not determined by the existing code
or documentation, call out the uncertainty rather than inventing a production
contract.
