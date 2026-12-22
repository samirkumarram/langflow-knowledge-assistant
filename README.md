# Knowledge Assistant — Langflow

## Overview

This project implements a visual Knowledge Assistant using Langflow. It calls the existing FastAPI RAG service to retrieve answers from internal knowledge documents and return citations.

The FastAPI service remains responsible for API-key authentication, PII redaction and knowledge retrieval. Langflow acts as the orchestration and user interaction layer.

## Architecture

```text
User
  |
  v
Langflow Agent
  |
  v
Knowledge Base Search Tool
  |
  v
FastAPI /ask
  |
  v
RAG Service
  |
  v
Answer + Citations
```

## Requirements

- Docker and Docker Compose
- Running FastAPI RAG service
- Ollama running on the WSL host
- Langflow API key for external API calls

## Start Langflow

1. Copy `.env.example` to `.env`.
2. Set a strong `LANGFLOW_SUPERUSER_PASSWORD` in `.env`.
3. Start the container:

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
```

4. Open Langflow at `http://127.0.0.1:7860`.
5. Sign in using the configured superuser credentials.

## FastAPI Integration

The custom **Knowledge Base Search** component calls:

`http://172.20.0.1:8000/ask`

It sends:
- The user's question as JSON.
- The `X-API-Key` header using the Langflow global variable `RAG_API_KEY`.

FastAPI handles authentication, PII redaction, document retrieval and citations.

## Workflow

The exported workflow is available in:

`knowledge-assistant-flow.json`

The workflow uses:
- Langflow Agent
- Ollama Chat Model
- Custom Knowledge Base Search component

The Agent uses the knowledge base search tool to answer questions from internal documents. It is instructed to use retrieved information, include source citations and avoid inventing answers.

## API Test

The workflow can be invoked through the Langflow API:

```bash
curl -X POST "http://127.0.0.1:7860/api/v2/workflows" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $LANGFLOW_API_KEY" \
  -d '{
    "flow_id": "39804502-1925-4c7a-9a0e-9bde0ff225e6",
    "input_value": "How many paid leave days are available annually?"
  }'
```

### Example Test Result

Question: How many paid leave days are available annually?

Answer: Employees receive **20 days of paid leave annually**.

Citations:
- `policy_01.txt`
- `policy_20.txt`

## Technology Choice Memo

See `technology-choice-memo.pdf` for the technology comparison and decision matrix covering:

- Plain Python / FastAPI
- LangGraph
- n8n
- Langflow

## Security

- Never commit `.env` files or API keys.
- Keep Langflow bound to localhost unless secure remote access is configured.
- Use strong superuser and API credentials.
- FastAPI remains responsible for API-key validation and PII redaction.
- Review official Langflow security advisories before upgrading.

## Project Files

```text
langflow/
├── docker-compose.yml
├── .env.example
├── .gitignore
├── README.md
├── knowledge-assistant-flow.json
└── technology-choice-memo.pdf
```