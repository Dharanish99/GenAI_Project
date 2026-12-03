# Multi-document legal analysis prototype
A React UI and FastAPI backend for uploading documents, requesting structured analysis, visualizing relationships and asking questions. The backend integrates Neo4j and Chroma with an LLM provider.
## Source map
- [Application startup](backend/api/main.py) and [API routes](backend/api/routes.py) for uploads, features, diagrams and chat.
- [Ingestion and analysis](backend/core) and [provider/database connectors](backend/dependencies).
## Local entry points
The frontend package provides `npm run dev`. Inspect and configure the backend dependencies, database connections and provider environment using the source, then start `uvicorn backend.api.main:app --reload` from the repo root. Use a synthetic document. Validate startup, input limits and one query path before offering a public demo.
## Next steps
Document supported documents, add mock fixtures and test recovery when a service is unavailable. Outputs are a research prototype and need human review.
