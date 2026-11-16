# Session 23b — Gateway + Docker

## Status
Completed successfully.

## What I implemented
- Built and ran the LiteLLM gateway using Docker Compose.
- Started the FastAPI application alongside the gateway.
- Verified the gateway at `http://localhost:4000`.
- Verified the application at `http://localhost:8000/docs`.
- Tested the `/health` and `/ask` endpoints through Swagger UI.
- Tested raw HTTP and LangChain clients through the gateway.
- Verified API-key authentication.
- Confirmed both model groups: `shopassist` and `shopassist-backup`.

## Test results
Command:
`uv run pytest tests/test_s23b.py -rs`

Results:
- Run 1: 6 passed in 3.04s
- Run 2: 6 passed in 3.06s
- Final status: All 6 tests passed.

## Key concepts learned
- LLM Gateway and LiteLLM Proxy
- Model groups and fallback routing
- Master-key authentication
- Docker images and containers
- Docker Compose
- Port mapping
- Container-to-container communication using service names

## Completion
S23b completed. Gateway and Docker setup verified.
