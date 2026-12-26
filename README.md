# Pitch to the Panel

A prototype for evaluating a startup pitch through multiple reviewer perspectives. The workflow separates the initial evaluation, follow-up questions, and verdict so a founder can see how the assessment develops.

## What to inspect

- [Next.js frontend](./frontend/) presents the pitch and evaluation workflow.
- [FastAPI application](./backend/main.py) defines the API, streaming responses, summary approval, and follow-up actions.
- [Orchestrator](./backend/orchestrator.py) coordinates the assessment rounds and verdict.
- [Prompt definitions](./backend/prompts.py) contain the reviewer and evaluation instructions.

The [frontend package](./frontend/package.json) and [backend requirements](./backend/requirements.txt) list the dependencies. Running model-backed evaluations requires credentials for the provider you configure.
