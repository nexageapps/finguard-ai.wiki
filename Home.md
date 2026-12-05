# FinGuard AI Wiki

FinGuard AI is an open-source reference implementation for explainable invoice fraud investigation in SAP-connected finance environments. It combines deterministic fraud checks, optional AI-assisted analysis, and a SAP UI5 investigation interface.

> **Demo safety:** Use only synthetic invoice, supplier, employee, and banking data in public demonstrations.

## Documentation

- [Repository overview](https://github.com/nexageapps/finguard-ai#readme)
- [Architecture](https://github.com/nexageapps/finguard-ai/blob/main/docs/ARCHITECTURE.md)
- [Deployment guide](https://github.com/nexageapps/finguard-ai/blob/main/docs/DEPLOYMENT.md)
- [SAP integration](https://github.com/nexageapps/finguard-ai/blob/main/docs/SAP_INTEGRATION.md)
- [Frontend guide](https://github.com/nexageapps/finguard-ai/blob/main/docs/FRONTEND.md)
- [Project structure](https://github.com/nexageapps/finguard-ai/blob/main/docs/PROJECT_STRUCTURE.md)
- [Quick reference](https://github.com/nexageapps/finguard-ai/blob/main/docs/QUICK_REFERENCE.md)

## How Investigation Works

1. An invoice and optional purchase-order data are submitted to FinGuard AI.
2. The document, vendor, detection, and intelligence agents gather evidence.
3. Deterministic fraud rules provide the baseline risk signals.
4. Optional machine-learning and LLM components add classification or narrative support.
5. The risk agent consolidates the evidence into an explainable assessment.
6. The audit agent records investigation events and routes medium or high-risk cases for human review.

## Key Features

- Invoice-to-purchase-order amount comparisons
- Duplicate invoice reference detection
- Supplier bank-account change indicators
- Rule-based and optional machine-learning risk scoring
- Semantic search across fraud advisory content
- LangGraph-based multi-agent investigation workflow
- SAP UI5 dashboard and case review interface
- PostgreSQL and pgvector storage support
- SAP S/4HANA OData integration

## Components

| Component | Purpose |
|---|---|
| `frontend/webapp/` | SAP UI5 investigation interface |
| `backend/main.py` | FastAPI application entry point |
| `ai/agents/` | LangGraph orchestration and specialist agents |
| `shared/` | Shared contracts and fraud detection services |
| `middleware/` | SAP and database integration clients |
| `infra/postgres/` | PostgreSQL and pgvector initialization |

## Quick Start

```bash
git clone https://github.com/nexageapps/finguard-ai.git
cd finguard-ai
python3.12 -m venv .venv
source .venv/bin/activate
make install
make run
```

Open `http://localhost:8000`.

For Docker Compose:

```bash
docker compose up --build
```

See the [deployment guide](https://github.com/nexageapps/finguard-ai/blob/main/docs/DEPLOYMENT.md) for environment and production configuration.

## Demo and Live Service

- [FinGuard AI Hugging Face Space](https://huggingface.co/spaces/HeisenbergLupenix/finguard-ai)
- [GitHub repository](https://github.com/nexageapps/finguard-ai)

FinGuard AI is a reference implementation, not a certified SAP product or an autonomous payment-control system. Human review remains essential for all significant decisions.
