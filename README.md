# AI SaaS Platform

A multi-tenant AI platform that combines authentication, organization management, usage-based billing, API-key access, document ingestion, and retrieval-augmented generation (RAG). It exposes a React dashboard and a versioned REST API for both browser users and external applications.

## What

The platform provides:

- **Multi-tenant accounts** with users, organizations, invitations, and organization-scoped data.
- **JWT and API-key authentication** for dashboard users and external developer clients.
- **RAG document workflows**: upload PDF, DOCX, TXT, or Markdown files, chunk and embed content, index it, and retrieve cited answers.
- **Multiple AI providers**: OpenAI, Google Gemini, Anthropic, and Groq.
- **Billing and metering** for API requests, model tokens, usage limits, budgets, and API-key attribution.
- **Caching and rate limiting** backed by Redis.
- **Operations and administration**: request IDs, API schema, Swagger/ReDoc, usage logs, CSV exports, and Django admin.
- **A React web application** for landing, authentication, dashboard, AI queries, API keys, billing, organization settings, and platform administration.

A standalone Python SDK-style client is included at [`ai_saas_client.py`](ai_saas_client.py). It demonstrates API-key usage for RAG queries, document operations, and usage reporting.

## Why

AI applications need more than a model wrapper. This project is intended to be a working foundation for a hosted AI product, with tenant isolation and operational controls built around the RAG service:

- keep document search and model responses separated by organization and API key;
- give users and administrators visibility into requests, tokens, cost, and quotas;
- support provider changes without coupling application endpoints to one AI vendor;
- provide a browser UI and a programmable REST API from the same backend;
- make local development reproducible with Docker Compose, PostgreSQL, and Redis.

## How

### Request flow

1. A browser or external client sends a request to Django REST Framework.
2. Authentication middleware resolves a JWT, cookie JWT, or API key and establishes the organization context.
3. Rate-limit and usage-limit middleware apply tenant and API-key quotas.
4. RAG endpoints load documents, split text into chunks, generate embeddings, and search relevant passages.
5. The selected provider synthesizes an answer from the retrieved passages.
6. Usage and attribution data are recorded for billing and analytics.

### RAG pipeline

```mermaid
flowchart LR
    U[User or API Client] -->|Question / Document| API[Django REST API]
    API --> AUTH[JWT / API Key Auth]
    AUTH --> ORG[Organization Context]
    ORG --> LIMIT[Rate and Usage Limits]

    LIMIT -->|Upload| LOAD[Document Loader]
    LOAD --> CHUNK[Text Chunking]
    CHUNK --> EMBED[Embedding Generation]
    EMBED --> STORE[PostgreSQL / pgvector or Local Vector Index]

    LIMIT -->|Query| RETRIEVE[Similarity Search]
    RETRIEVE --> STORE
    RETRIEVE --> PROMPT[RAG Prompt Assembly]
    PROMPT --> PROVIDER[OpenAI / Gemini / Anthropic / Groq]
    PROVIDER --> ANSWER[Cited Answer + Usage Metadata]
    ANSWER --> API
    API --> U

    LIMIT --> REDIS[(Redis Cache)]
    API --> PG[(PostgreSQL)]
    API --> METRICS[Usage and Billing Records]
```

Core RAG code lives in [`backend/rag`](backend/rag). PostgreSQL stores application and tenant data, Redis provides caching and rate-limit support, and the RAG components handle document loading, chunking, embeddings, retrieval, and provider generation.

## Architecture

```text
Browser / React Dashboard
        |
        | HTTP, cookies or Authorization headers
        v
Vite development proxy -> Django REST API (ASGI/Uvicorn)
                              |
              ----------------+-----------------
              |                |               |
        Accounts and       Billing and      RAG and AI
        Organizations      API Keys         Services
              |                |               |
              ----------------+---------------|
                              |
              +---------------+---------------+
              |                               |
        PostgreSQL 16                     Redis 7
    tenant, billing, usage              cache, limits
```

### Backend modules

| Module | Responsibility |
|---|---|
| `accounts` | Custom user model, JWT authentication, organizations, invitations, and organization settings |
| `billing` | API keys, plans, usage records, limits, cost tracking, and exports |
| `ai_service` | Document and AI query APIs, cache endpoints, and AI service models |
| `rag` | Document parsing, chunking, embeddings, vector retrieval, and provider integrations |
| `middleware` | Request IDs, organization context, authentication, rate limiting, and usage limits |
| `common` | Shared pagination, exceptions, health checks, and administration endpoints |
| `memory` | Graph-style memory support |

### Frontend areas

| Area | Purpose |
|---|---|
| Landing and auth | Public page, login, registration, password reset, email verification |
| Dashboard | Tenant overview and usage information |
| AI | RAG query interface |
| Billing | Billing and usage views |
| API keys | Create and manage developer API keys |
| Organization settings | Tenant and organization configuration |
| Admin console | Platform-level administration |

## Tech stack

### Backend

- Python 3.12
- Django 5.2 and Django REST Framework
- JWT authentication with Simple JWT
- PostgreSQL 16 and Redis 7
- Uvicorn/ASGI
- pgvector support and local/managed vector alternatives
- Sentence Transformers and LangChain text splitters
- OpenAI, Gemini, Anthropic, and Groq SDK integrations
- PyMuPDF and python-docx for document ingestion
- drf-spectacular for OpenAPI 3.0 documentation
- pytest and pytest-django

### Frontend

- React 18
- Vite 5
- React Router 6
- Zustand
- Axios
- Tailwind CSS 4 and Radix UI
- Lucide icons
- Sonner notifications
- Playwright for browser testing

### Infrastructure

- Docker and Docker Compose
- PostgreSQL 16
- Redis 7
- Nginx-compatible static deployment patterns

## Prerequisites

- Docker and Docker Compose, or
- Python 3.12+, PostgreSQL, Redis, Node.js 18+ and npm.
- API keys for at least one supported AI provider.

## Quick start with Docker

From the repository root:

```bash
cd backend
cp .env.example .env 2>/dev/null || true
export OPENAI_API_KEY="your-key"
export GEMINI_API_KEY="your-key"
export ANTHROPIC_API_KEY="your-key"
export GROQ_API_KEY="your-key"

docker compose up --build
```

The Docker Compose stack starts:

- API: `http://localhost:8000`
- PostgreSQL: `localhost:5432`
- Redis: `localhost:6379`

Apply migrations and create an administrator in a second terminal:

```bash
cd backend
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

The API health, schema, and documentation endpoints are:

- Health: `http://localhost:8000/api/health/`
- OpenAPI schema: `http://localhost:8000/api/schema/`
- Swagger: `http://localhost:8000/api/docs/`
- ReDoc: `http://localhost:8000/api/redoc/`
- Django admin: `http://localhost:8000/admin/`

## Run locally without Docker

### 1. Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create `backend/.env`:

```dotenv
DJANGO_SECRET_KEY=replace-with-a-long-random-secret
DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
POSTGRES_DB=saas
POSTGRES_USER=user
POSTGRES_PASSWORD=pass
POSTGRES_HOST=127.0.0.1
POSTGRES_PORT=5432
REDIS_URL=redis://127.0.0.1:6379/0
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
AUTH_COOKIE_SECURE=False

OPENAI_API_KEY=
GEMINI_API_KEY=
ANTHROPIC_API_KEY=
GROQ_API_KEY=
```

Start PostgreSQL and Redis, then run:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 127.0.0.1:8000
```

### 2. Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. Vite proxies `/api`, `/admin`, and `/static` to `http://127.0.0.1:8000`.

## Environment variables

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY` | Django signing and encryption secret |
| `DEBUG` | Enables development behavior; keep `False` in production |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated Django hosts |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | PostgreSQL credentials |
| `POSTGRES_HOST`, `POSTGRES_PORT` | PostgreSQL connection location |
| `REDIS_URL` | Redis cache and limiter connection |
| `CORS_ALLOWED_ORIGINS` | Allowed frontend origins |
| `AUTH_COOKIE_SECURE` | Controls secure JWT cookies |
| `OPENAI_API_KEY` | OpenAI provider credentials |
| `GEMINI_API_KEY` | Google Gemini provider credentials |
| `ANTHROPIC_API_KEY` | Anthropic provider credentials |
| `GROQ_API_KEY` | Groq provider credentials |

Never commit real credentials. The repository ignores `.env` files and key/certificate formats.

## API authentication

The API supports:

- HttpOnly cookie JWT authentication for browser sessions.
- `Authorization: Bearer <jwt>` for JWT access tokens.
- API-key authentication for external clients.

Example API-key header:

```http
Authorization: Bearer <api-key>
```

Generate API keys from the dashboard under API Keys or through the `/api/keys/` endpoints.

## Main API routes

| Route prefix | Purpose |
|---|---|
| `/api/auth/` | Registration, login, token refresh, password reset, and email verification |
| `/api/org/` | Organization membership and organization settings |
| `/api/keys/` | API-key management |
| `/api/billing/` | Usage, budgets, cost, metering, and CSV exports |
| `/api/ai/` | RAG queries, documents, provider operations, and AI services |
| `/api/cache/` | Cache management and analytics |
| `/api/admin/` | Platform administration |
| `/api/health/` | Public health check |
| `/api/docs/` | Swagger UI |
| `/api/redoc/` | ReDoc API documentation |

## Python client example

Install the client dependency and set the target credentials:

```bash
pip install requests
export AI_SAAS_API_KEY="your-api-key"
export AI_SAAS_BASE_URL="http://localhost:8000/api"
python ai_saas_client.py
```

The example client can:

- run RAG queries and display cited passages;
- upload and delete documents;
- list indexed documents;
- retrieve metered usage and export it to CSV.

## Testing

Run the backend test suite with SQLite and in-memory cache settings:

```bash
cd backend
pytest --ds=config.test_settings
```

Build the frontend:

```bash
cd frontend
npm run build
```

Preview the production frontend build:

```bash
npm run preview
```

## Repository layout

```text
.
├── ai_saas_client.py       # External Python API client example
├── backend/
│   ├── accounts/           # Users and organizations
│   ├── ai_service/         # AI and document REST services
│   ├── billing/            # Plans, API keys, usage and costs
│   ├── common/             # Shared core helpers and administration
│   ├── memory/             # Graph/memory support
│   ├── middleware/         # Auth, tenant, rate, and usage middleware
│   ├── rag/                # RAG pipeline and provider integrations
│   ├── config/             # Django settings and URL configuration
│   ├── tests/              # Backend tests
│   ├── docker-compose.yml
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/     # Shared React components
│   │   ├── pages/          # Route-level screens
│   │   ├── services/       # API clients
│   │   └── store/          # Zustand state
│   └── package.json
└── plans/                  # UI and platform integration plans
```

## Design notes

- Django remains the source of truth for tenant, billing, API-key, and usage data.
- Organization context is expected to be resolved before tenant-scoped operations.
- Provider credentials are optional individually; configure the providers you intend to expose.
- Redis is used for cache and operational controls, while PostgreSQL persists durable application state.
- The test configuration replaces PostgreSQL and Redis with SQLite and local-memory cache so tests do not require external services.

## Contributing

1. Create a feature branch from `main`.
2. Add focused backend tests or frontend checks for changed behavior.
3. Run migrations, backend tests, and the frontend build before submitting a pull request.
4. Do not commit secrets, local databases, generated build output, or uploaded documents.
