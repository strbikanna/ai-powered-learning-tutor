# Architecture

This document describes the target design and scaffold. Module files are
placeholders; application behavior and API contracts have not been implemented.

## Repository layout

```text
backend/
├── app/
│   ├── api/                 # FastAPI endpoints
│   ├── core/                # Configuration and shared utilities
│   ├── models/              # Pydantic schemas and data models
│   ├── services/            # Application use cases and business logic
│   ├── agents/
│   │   └── tutor/
│   │       ├── graph.py     # LangGraph definition
│   │       ├── state.py     # Workflow state
│   │       ├── nodes.py     # Workflow nodes
│   │       └── prompts.py   # Agent prompts
│   ├── integrations/
│   │   ├── llm/             # LangChain and Ollama integration
│   │   └── observability/   # Langfuse integration
│   └── main.py              # FastAPI application entry point
└── tests/                   # Pytest tests
frontend/                    # React and TypeScript application
docs/                        # Architecture and development documentation
```

The `backend/app` package and its tutor module files, `backend/tests`, and the
`frontend/src` directory are present as scaffolding. Package manifests and
working application code are intentionally not included until their contracts
and setup are defined.

## Responsibility boundaries

- **API:** Validate external input and output with Pydantic, call application
  use cases, and translate expected errors into HTTP responses. Keep workflow
  decisions and database queries out of route handlers.
- **Application services:** Coordinate the user-facing use cases: goal
  submission, plan retrieval, topic study, question answering, exercise
  generation, and answer evaluation.
- **Tutor graph:** Represent the AI workflow as explicit state and nodes.
  Keep orchestration and conditional transitions here; keep provider-specific
  model setup in integrations.
- **Integrations:** Encapsulate LangChain/Ollama model access and Langfuse
  tracing so that the application layer does not depend on provider wiring.
- **Persistence:** Store learning plans, sessions, and conversation data in
  PostgreSQL. Associate persisted records with the learner/session that owns
  them.
- **Frontend:** Call the API and render learning state. Do not put model
  credentials or server-side orchestration in browser code.

## Tutor workflow

1. Accept a learning goal and validate it at the API boundary.
2. Generate an ordered plan with topics and learning outcomes; persist the plan.
3. Load the selected topic and relevant session context for explanation and
   follow-up questions.
4. Generate exercises that correspond to the studied topic and plan.
5. Evaluate submitted answers, return actionable feedback, and record
   identified knowledge gaps for future study.

Each AI-backed operation should have clear input and output schemas, handle
provider failures without losing persisted learner data, and emit a trace that
can be correlated with the relevant operation without logging secrets.
