---
name: tutor-workflow
description: Design or implement the learning tutor's plan, study, exercise, and answer-evaluation workflows.
---

# Tutor workflow skill

Use this guidance when changing learner-facing tutor behavior.

1. Read `docs/architecture.md` and trace the existing API, application service,
   tutor graph, integration, and persistence code before editing.
2. Keep the workflow explicit: goal to plan, topic selection to explanation and
   questions, exercise generation, then answer evaluation and knowledge-gap
   feedback.
3. Use typed, validated data at boundaries. Keep model prompts and model
   provider wiring out of route handlers.
4. Preserve session ownership and avoid including unrelated learner data in
   model context.
5. Handle model/provider failures as application errors; do not silently claim
   a plan, answer, or evaluation was persisted when it was not.
6. Add or update focused tests for success, invalid input, and relevant failure
   paths using the repository's existing test setup.
7. Check that traces and errors do not expose secrets or unnecessary learner
   data, and update the docs if the workflow contract changes.
