# Agentic Customer Support & Order Management

A tool-using customer support agent built with LangGraph, Ollama, FastAPI, Streamlit, and SQLite. It demonstrates multi-step LLM orchestration with tools, customer-scoped order lookup, support ticket creation, and human-reviewed refund requests.

## Why this project?

The goal is to demonstrate an AI application beyond a basic chatbot:
- Tool calling and conditional agent workflows with LangGraph.
- Stateful multi-step interactions.
- Database-backed tools.
- Guarded actions and human approval for refund requests.
- API and UI interfaces.
- Automated tests for core database behavior.

## Features

- Look up demo orders using both order ID and customer email.
- Explain the return policy.
- Open support tickets.
- Submit refund requests for staff review.
- Never automatically approve or pay refunds.
- Arabic-first system instructions.
- FastAPI backend and Streamlit chat interface.
- Local LLM inference through Ollama.

## Architecture

```text
User
 |
 v
Streamlit UI / FastAPI
 |
 v
LangGraph Assistant
 |       \
 |        \ tool call
 |         v
 |      ToolNode
 |         |
 v         v
Ollama   SQLite tools
             |
       Orders / Tickets /
       Refund Requests
             |
       Staff approval
```

## Tech stack

Python, LangGraph, LangChain Core, Ollama, FastAPI, Streamlit, SQLite, Pydantic, Pytest.

## Setup

Python 3.10+ is recommended.

```bash
git clone https://github.com/YOUR_USERNAME/agentic-customer-support.git
cd agentic-customer-support

python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

Copy `.env.example` to `.env` and adjust the model if needed.

Install Ollama from https://ollama.com, then:

```bash
ollama pull qwen2.5:7b
```

Make sure the Ollama service is running.

## Run the Streamlit app

```bash
streamlit run app/ui.py
```

Demo customer email: `demo@example.com`

Demo order IDs:
- `ORD-1001` — delivered
- `ORD-1002` — shipped

Try:
- "ما حالة الطلب ORD-1001؟"
- "ما سياسة الاسترجاع؟"
- "عايز أفتح تذكرة بخصوص الطلب ORD-1001"

The email must match the demo order record for lookup.

## Run the API

```bash
uvicorn app.api:app --reload
```

Open `http://127.0.0.1:8000/docs`.

Example request:

```json
{
  "customer_email": "demo@example.com",
  "message": "ما حالة الطلب ORD-1001؟"
}
```

Send it to `POST /chat`.

## Tests

```bash
pytest -q
```

## Safety and design notes

- Order lookup requires both order ID and customer email.
- The demo UI/API accepts an email supplied by the caller; this is not identity verification.
- Refund submission only creates a pending request. It does not issue money or approve a refund.
- The admin approval endpoint is intentionally a demo endpoint and is NOT protected by authentication. Do not expose it publicly.
- Do not connect this demo to real customer accounts, payment systems, or production order databases without authentication, authorization, audit logs, rate limits, and human approval controls.
- The sample database contains fictional records only.

## Limitations

- Uses a local Ollama model; model quality and tool-call reliability vary.
- The chat endpoint currently starts a fresh graph run per request; persistent conversation checkpoints are a future enhancement.
- No production authentication, authorization, monitoring, or deployment hardening is included.
- The refund policy and orders are demo data, not a real store policy.
- LLM output must be reviewed; this is a portfolio prototype, not a production customer support service.

## Future improvements

- Add LangGraph SQLite checkpointing for persistent conversation state.
- Add authenticated user sessions and role-based admin access.
- Add tool-call and task-success evaluation datasets.
- Add structured logs, tracing, latency and token-cost monitoring.
- Add Docker and CI workflows.
- Integrate a sandbox CRM/order API.

## License

Add a license only after deciding how you want others to reuse this project.
