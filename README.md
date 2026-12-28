# schemagpt_streamlit

Streamlit resume and demo apps (healthcare, LLM, RAG, etc.).

## Setup

- **With uv (recommended):** `uv sync` (or `uv lock` then `uv sync`). Use Python 3.11 (pinned in `.python-version`): the locked `onnxruntime` has no wheels for newer versions.
- **With pip:** `pip install -r requirements.txt`

Optional: Neo4j support via `uv sync --extra neo4j` or `pip install langchain-neo4j`.
