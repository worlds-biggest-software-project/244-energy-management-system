# Energy Management System — Phased Development Plan

> Project: 244-energy-management-system · Created: 2026-05-29
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the four `data-model-suggestion-*.md` documents. The recommended data model is a **hybrid of Suggestion 1 (Normalized Relational on PostgreSQL) for domain metadata and Suggestion 4 (TimescaleDB hypertables) for high-volume meter readings and time-series**. Suggestion 1's regulatory/audit posture is non-negotiable for ISO 50001, GHG Protocol, and CSRD compliance; Suggestion 4's hypertables are required because the MVP must ingest 15-minute interval data at scale. Selective JSONB columns from Suggestion 2 are used for jurisdiction-variable attributes only.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | Python 3.12 | Energy domain libraries (pyenergyplus, pvlib), ML libraries for anomaly detection (scikit-learn, statsmodels), LLM SDKs, plus first-class libraries for BACnet (`BAC0`), Modbus (`pymodbus`), OPC-UA (`asyncua`), MQTT (`aiomqtt`), and Green Button parsing (`lxml`). EnergyCAP publishes a Python SDK; EnergyStarAPI reference client is Python. Python is the centre of gravity for energy analytics work. |
| API framework | FastAPI 0.115+ | Native OpenAPI 3.1 generation (required by standards.md), Pydantic v2 validation, async/await for high-throughput meter ingestion endpoints, websocket support for live dashboards. |
| Database (relational) | PostgreSQL 16 + TimescaleDB 2.17 | PostgreSQL provides JSONB, RLS for multi-tenancy, GIS for site geocoding, and battle-tested foreign keys for compliance. TimescaleDB extension turns `meter_readings`, `hourly_energy_certificates`, and `weather_observations` into hypertables with native columnar compression (10-20x) and continuous aggregates. Available on Timescale Cloud, self-hosted Docker, AWS RDS, Azure. |
| ORM / query layer | SQLAlchemy 2.0 (async) + Alembic | Async session for FastAPI. Alembic for migrations. Raw SQL escape hatch for TimescaleDB-specific DDL (hypertables, continuous aggregates). |
| Task queue | Celery 5.4 with Redis 7 broker | Bill OCR, Green Button polling, ENERGY STAR sync, OpenADR event handling, anomaly detection batch jobs, report generation. Celery Beat for periodic schedules. Redis doubles as cache layer. |
| Object storage | S3-compatible (boto3 with MinIO for self-host) | Storage for uploaded utility bill PDFs, generated reports, exported SARIF-style anomaly artefacts. Works against AWS S3, MinIO (self-host), Cloudflare R2. |
| Frontend | Next.js 15 (App Router) + React 19 + TypeScript 5 | Server components for fast dashboard loads, streaming for live meter views, App Router for role-based layouts. Talks to FastAPI via generated OpenAPI client. |
| Dashboard charts | Recharts + uPlot | Recharts for standard KPI tiles; uPlot for high-density interval reading time-series (handles 100k+ points smoothly). |
| UI components | shadcn/ui + Tailwind CSS 4 | Accessible primitives, themable for role-based dashboards. |
| LLM provider | Anthropic Claude (Sonnet for batch, Opus 4.7 for narrative reports) via `anthropic` SDK | Required for natural-language querying, ESG narrative generation, anomaly classification. Prompt caching is mandatory for repeated context (building/portfolio metadata). |
| MCP server | `mcp` Python SDK | Expose energy data as MCP tools so external AI agents can query the EMS (early-mover opportunity noted in standards.md). |
| Containerisation | Docker + docker-compose for dev/self-host; Helm chart for k8s | Mirrors the Siemens on-prem/edge/cloud deployment trio described in README.md. |
| Testing | pytest + pytest-asyncio + testcontainers + httpx + Playwright | Testcontainers boots real PostgreSQL+TimescaleDB and Redis for integration tests. Playwright for E2E on the Next.js frontend. |
| Code quality | Ruff (lint+format), mypy (strict on core modules), Bandit (security) | Ruff replaces black/isort/flake8 for speed; mypy strict mode on `app/core`, `app/services`, `app/integrations`. |
| Package management | uv (Python), pnpm (frontend) | uv for fast resolution and reproducible lockfiles; pnpm for workspace efficiency. |
| Auth | OAuth 2.0 + OIDC via Authlib; API keys via per-tenant rotating secrets; JWT (RFC 7519) for sessions | Matches standards.md: OAuth for ENERGY STAR, Green Button, partner integrations; API keys for machine-to-machine; JWTs short-lived (15 min) with refresh tokens. |
| Transport security | TLS 1.3 (RFC 8446) enforced at ingress (Caddy or nginx) | Required by NAESB ESPI v4.0. |
| Real-time messaging | MQTT 5.0 broker (EMQX or Mosquitto) | Edge devices and BMS gateways publish meter readings via MQTT; ingestion worker subscribes. AsyncAPI 2.6 documents topics. |
| BACnet integration | BAC0 (Python BACnet stack) | Pure-Python; supports BACnet/IP, COV subscriptions, polling. |
| Modbus integration | pymodbus 3.7+ | Async support for Modbus TCP and RTU. |
| OPC-UA integration | asyncua | Async OPC-UA client/server. |
| OpenADR integration | OpenLEADR (Python OpenADR 2.0b VEN/VTN) | Apache-2.0 reference implementation. Wrap for OpenADR 3.0 once stable. |
| Green Button parser | Custom lxml-based ATOM/ESPI parser | NAESB REQ.21 v4.0 ATOM feed format; no production-quality Python library exists, so we build one against the public XSD. |
| OCR for bills | Tesseract 5 + LLM extraction fallback (Claude) | Tesseract handles clean PDFs; Claude vision handles low-quality scans with structured-output extraction. |
| Geocoding / timezone | timezonefinder + pgeocode | Auto-derive IANA timezone from lat/long; postal-code → coordinates fallback. |
| Weather data | NOAA NCEI ISD (free), OpenWeatherMap fallback | Required for weather normalisation (ISO 50001 EnPI, IPMVP). |
| Emission factors | EPA eGRID (US), DEFRA (UK), IEA, Climatiq API | Bundled annual datasets shipped with the application; live source-of-truth via Climatiq for granular factors. |
| CI/CD | GitHub Actions | Run lint, type-check, unit, integration (with testcontainers), and Docker build on PR; deploy via separate workflow. |
| Licence | Apache 2.0 | OpenEMS precedent; broadest commercial adoption; compatible with all included dependencies. |

---

## Project Structure

```
energy-management-system/
├── README.md
├── LICENSE                            # Apache 2.0
├── CONTRIBUTING.md
├── pyproject.toml                     # uv + ruff + mypy config
├── uv.lock
├── .python-version                    # 3.12
├── .env.example
├── docker-compose.yml                 # postgres+timescale, redis, mqtt, minio, ems-api, ems-worker, ems-web
├── docker-compose.dev.yml             # dev overrides (hot reload, dev creds)
├── Dockerfile                         # multi-stage: builder, runtime-api, runtime-worker
├── Makefile                           # common dev tasks
├── alembic.ini
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── release.yml
├── deploy/
│   ├── helm/                          # Kubernetes Helm chart for cloud deployment
│   └── edge/                          # docker-compose for industrial edge deployment
├── docs/
│   ├── architecture.md
│   ├── api/                           # generated OpenAPI HTML
│   ├── data-model.md
│   └── standards-mapping.md
├── app/                               # FastAPI service
│   ├── __init__.py
│   ├── main.py                        # FastAPI app entrypoint
│   ├── config.py                      # Pydantic Settings
│   ├── core/                          # cross-cutting infra
│   │   ├── db.py                      # async SQLAlchemy engine + session
│   │   ├── security.py                # JWT, API key, RLS context
│   │   ├── tenancy.py                 # tenant context middleware
│   │   ├── logging.py                 # structured JSON logging
│   │   ├── errors.py                  # exception → HTTP mapping
│   │   ├── pagination.py
│   │   └── audit.py                   # audit log writer
│   ├── models/                        # SQLAlchemy ORM models
│   │   ├── tenant.py
│   │   ├── site.py
│   │   ├── meter.py
│   │   ├── reading.py
│   │   ├── bill.py
│   │   ├── tariff.py
│   │   ├── emission.py
│   │   ├── iso50001.py
│   │   ├── demand_response.py
│   │   ├── anomaly.py
│   │   ├── bacnet.py
│   │   ├── report.py
│   │   └── audit_log.py
│   ├── schemas/                       # Pydantic request/response models
│   │   └── ...                        # one file per domain
│   ├── api/                           # FastAPI routers
│   │   ├── deps.py                    # shared dependencies
│   │   ├── v1/
│   │   │   ├── __init__.py
│   │   │   ├── auth.py
│   │   │   ├── tenants.py
│   │   │   ├── sites.py
│   │   │   ├── buildings.py
│   │   │   ├── meters.py
│   │   │   ├── readings.py
│   │   │   ├── bills.py
│   │   │   ├── tariffs.py
│   │   │   ├── emissions.py
│   │   │   ├── enpi.py
│   │   │   ├── anomalies.py
│   │   │   ├── alerts.py
│   │   │   ├── demand_response.py
│   │   │   ├── reports.py
│   │   │   ├── nlq.py                 # natural-language query
│   │   │   └── webhooks.py
│   ├── services/                      # business logic, transport-agnostic
│   │   ├── emissions/                 # Scope 1/2/3 calculators
│   │   ├── anomaly/                   # rule + ML anomaly engines
│   │   ├── bill_audit/
│   │   ├── enpi/
│   │   ├── reporting/                 # CSRD, CDP, ENERGY STAR generators
│   │   ├── nlq/                       # natural language → SQL + narrative
│   │   ├── capital_planning/
│   │   └── ingestion/
│   ├── integrations/                  # adapters to external systems
│   │   ├── bacnet/
│   │   ├── modbus/
│   │   ├── opcua/
│   │   ├── mqtt/
│   │   ├── green_button/
│   │   ├── energy_star/
│   │   ├── openadr/
│   │   ├── climatiq/
│   │   ├── noaa/
│   │   └── llm/                       # Anthropic client wrapper
│   ├── mcp/                           # MCP server exposing EMS tools
│   │   ├── server.py
│   │   └── tools.py
│   └── workers/                       # Celery
│       ├── celery_app.py
│       ├── beat_schedule.py
│       ├── ingestion_tasks.py
│       ├── bill_tasks.py
│       ├── emission_tasks.py
│       ├── anomaly_tasks.py
│       ├── reporting_tasks.py
│       └── integration_tasks.py
├── migrations/                        # Alembic
│   ├── env.py
│   └── versions/
├── seeds/                             # reference data (emission factors, eGRID, currencies)
│   ├── emission_factors_egrid_2024.csv
│   ├── emission_factors_defra_2025.csv
│   └── currencies_iso4217.csv
├── tests/
│   ├── conftest.py                    # testcontainers fixtures
│   ├── unit/
│   │   └── ...                        # mirrors app/ structure
│   ├── integration/
│   │   └── ...
│   ├── e2e/
│   │   └── playwright/
│   └── fixtures/                      # sample bills, BACnet captures, Green Button feeds
└── web/                               # Next.js frontend
    ├── package.json
    ├── pnpm-lock.yaml
    ├── next.config.ts
    ├── tsconfig.json
    ├── tailwind.config.ts
    ├── src/
    │   ├── app/                       # App Router
    │   │   ├── layout.tsx
    │   │   ├── (auth)/
    │   │   ├── (dashboard)/
    │   │   │   ├── portfolio/
    │   │   │   ├── sites/[siteId]/
    │   │   │   ├── buildings/[buildingId]/
    │   │   │   ├── meters/
    │   │   │   ├── bills/
    │   │   │   ├── emissions/
    │   │   │   ├── anomalies/
    │   │   │   ├── reports/
    │   │   │   └── chat/              # natural-language interface
    │   │   └── api/                   # frontend BFF if needed
    │   ├── components/
    │   ├── lib/
    │   │   ├── api-client/            # generated from OpenAPI
    │   │   └── auth/
    │   └── hooks/
    └── tests/
        └── e2e/
```

---

## Phase 1: Foundation & Project Skeleton

### Purpose
Stand up a working development environment with the full container stack (PostgreSQL+TimescaleDB, Redis, MQTT, MinIO), a runnable FastAPI app that responds to a health check, a Next.js shell that renders a placeholder page, and CI that runs lint, type-check, and a smoke test. After this phase, any developer can clone the repo, run `make up`, and have the platform booting locally.

### Tasks

#### 1.1 — Repository scaffolding and tooling

**What**: Create the monorepo layout with `pyproject.toml`, `uv.lock`, `pnpm` workspace for `web/`, Ruff and mypy config, pre-commit hooks, `.env.example`, `Makefile`, and an Apache 2.0 LICENSE.

**Design**:
- `pyproject.toml` declares dependencies in groups: `main`, `worker`, `dev`, `test`.
- `[tool.ruff]` enforces `line-length = 100`, target `py312`, rule sets `E,F,I,N,UP,B,A,C4,SIM,RET,ARG,PL,RUF`.
- `[tool.mypy]` strict on `app.core`, `app.services`, `app.integrations`; warn-only elsewhere initially.
- `Makefile` targets: `install`, `up`, `down`, `migrate`, `seed`, `test`, `test-int`, `lint`, `fmt`, `typecheck`, `web-dev`, `web-build`.
- Pre-commit runs `ruff check --fix`, `ruff format`, `mypy app/core`.

**Testing**:
- `Unit: pyproject.toml parses → uv installs without conflict`
- `Unit: ruff check on empty repo → exit 0`
- `Unit: mypy --strict on app/core stub module → exit 0`
- `CI: GitHub Actions workflow runs install + lint + typecheck on push, completes < 3 min`

#### 1.2 — Docker Compose stack

**What**: A `docker-compose.yml` that brings up PostgreSQL 16 with the TimescaleDB extension, Redis 7, EMQX (MQTT 5.0), MinIO (S3), the API service, the Celery worker, the Celery beat scheduler, and the Next.js web app.

**Design**:
- Use `timescale/timescaledb:latest-pg16` image (PostgreSQL 16 + TimescaleDB pre-installed).
- Healthchecks on every service.
- Dedicated network `ems_net`. Named volumes for `postgres_data`, `minio_data`, `mqtt_data`.
- Environment variables loaded from `.env`, with `.env.example` documenting every key.
- `docker-compose.dev.yml` overrides for hot reload (mount source, command `uvicorn app.main:app --reload`).
- Default ports: API 8000, web 3000, postgres 5432, redis 6379, mqtt 1883/8883, minio 9000/9001, mailhog 8025.

**Testing**:
- `Integration: docker compose up -d && wait for healthchecks → all services healthy within 60s`
- `Integration: psql to postgres → SELECT extname FROM pg_extension WHERE extname='timescaledb' returns 'timescaledb'`
- `Integration: redis-cli ping → PONG`
- `Integration: mqtt publish/subscribe round-trip → message received`
- `Integration: mc alias + mb on minio → bucket created`

#### 1.3 — FastAPI app skeleton with health, config, structured logging

**What**: A minimal FastAPI app exposing `GET /healthz` (liveness) and `GET /readyz` (DB + Redis ping), wired with Pydantic Settings for config, structured JSON logging, and OpenAPI documentation served at `/docs`.

**Design**:

```python
# app/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_prefix="EMS_")

    environment: str = "development"
    log_level: str = "INFO"
    database_url: str
    redis_url: str
    mqtt_url: str
    s3_endpoint: str
    s3_access_key: str
    s3_secret_key: str
    s3_bucket_bills: str = "ems-bills"
    jwt_secret: str
    jwt_algorithm: str = "HS256"
    jwt_access_token_expires_minutes: int = 15
    jwt_refresh_token_expires_days: int = 30
    anthropic_api_key: str | None = None
    cors_origins: list[str] = ["http://localhost:3000"]
```

```python
# app/main.py
from fastapi import FastAPI
from app.config import Settings

def create_app(settings: Settings | None = None) -> FastAPI:
    settings = settings or Settings()
    app = FastAPI(
        title="Energy Management System",
        version="0.1.0",
        openapi_url="/openapi.json",
        docs_url="/docs",
    )
    # register middleware, routers, error handlers
    return app

app = create_app()
```

- `GET /healthz` → `{"status": "ok", "version": "0.1.0"}` always 200.
- `GET /readyz` → checks DB connection, Redis ping, returns 503 if either fails.
- Structured logging: each log record JSON with `timestamp`, `level`, `logger`, `message`, `request_id`, `tenant_id`.

**Testing**:
- `Unit: Settings loads from .env → all required fields populated`
- `Unit: missing EMS_DATABASE_URL → ValidationError on Settings init`
- `Integration: GET /healthz → 200 {"status":"ok",...}`
- `Integration: GET /readyz with DB down → 503`
- `Integration: GET /docs → 200 HTML containing 'Energy Management System'`

#### 1.4 — Alembic initialised and first migration (extensions)

**What**: Configure Alembic for async SQLAlchemy and produce migration `0001_extensions.py` that enables `uuid-ossp`, `pgcrypto`, `timescaledb`, `postgis`.

**Design**:
- `alembic.ini` points at `EMS_DATABASE_URL`.
- `migrations/env.py` uses async engine.
- Migration `0001`: `CREATE EXTENSION IF NOT EXISTS` for each.

**Testing**:
- `Integration: alembic upgrade head on empty database → all extensions present`
- `Integration: alembic downgrade base → extensions dropped`

#### 1.5 — Next.js frontend skeleton

**What**: A Next.js 15 app with App Router, Tailwind 4, shadcn/ui initialised, a `/` landing page and `/dashboard` placeholder route, and a generated API client stub.

**Design**:
- Use `pnpm create next-app@latest web --typescript --tailwind --app --eslint --src-dir`.
- Install shadcn/ui via `pnpm dlx shadcn@latest init`.
- Add `openapi-typescript` for generated client; placeholder client file until Phase 2 produces a real schema.
- Layouts: root layout sets fonts and theme provider; `(dashboard)/layout.tsx` includes nav shell.

**Testing**:
- `Unit: pnpm run typecheck → 0 errors`
- `Unit: pnpm run lint → 0 errors`
- `Integration: pnpm run build → completes, .next/ produced`
- `E2E (Playwright): visit / → landing page renders, link to dashboard works`

#### 1.6 — CI pipeline

**What**: GitHub Actions workflow that runs on push and PR: install, lint, typecheck, unit tests (Python + frontend), build Docker images, run integration smoke test against the compose stack.

**Design**:
- Three jobs: `python`, `web`, `docker`.
- Use `astral-sh/setup-uv@v3` and `pnpm/action-setup@v4`.
- Cache uv and pnpm stores keyed on lockfiles.
- Integration job uses `services:` for postgres and redis, but for TimescaleDB-dependent tests uses `docker-compose -f docker-compose.ci.yml up`.

**Testing**:
- `CI: clean PR → all jobs pass, total runtime < 8 min`
- `CI: introduce ruff violation → python job fails with line reference`

### Definition of Done
- `make up` brings the entire stack healthy on a fresh machine.
- `GET /healthz` and `GET /readyz` return 200 once DB and Redis are reachable.
- `alembic upgrade head` succeeds on a clean DB.
- CI green on initial PR.
- Repository public-ready: README badge, LICENSE present, CONTRIBUTING.md stub.

---

## Phase 2: Identity, Tenancy & Core Domain Tables

### Purpose
Implement multi-tenant identity (tenants, users, API keys, OAuth), the core organisational model (sites → buildings → systems → equipment), and the meter/utility-provider catalogue. All endpoints enforce tenant isolation via PostgreSQL Row-Level Security and JWT/API-key authentication. After this phase, an admin can register a tenant, create users, define sites and buildings, and register meters via the API.

### Tasks

#### 2.1 — Tenant and user models with RLS

**What**: Implement `tenants`, `users`, `api_keys` tables exactly as specified in `data-model-suggestion-1.md` (Organisation & Tenancy section), plus PostgreSQL Row-Level Security policies that enforce `tenant_id = current_setting('app.tenant_id')::uuid` on every domain table.

**Design**:
- Alembic migration `0002_tenants_users.py` creates `tenants`, `users`, `api_keys` (additional table: `id`, `tenant_id`, `name`, `key_hash`, `prefix`, `last_used_at`, `expires_at`, `scopes JSONB`, `is_active`, `created_at`).
- SQLAlchemy `TenantMixin` base sets `tenant_id` and applies RLS policy generator.
- Migration `0003_rls.py` applies `ALTER TABLE … ENABLE ROW LEVEL SECURITY` and `CREATE POLICY tenant_isolation USING (tenant_id = current_setting('app.tenant_id', true)::uuid)`.
- `core/tenancy.py` middleware reads tenant id from JWT/API key, executes `SET LOCAL app.tenant_id = '<uuid>'` at session start.

**Testing**:
- `Unit: TenantMixin subclass auto-adds tenant_id column`
- `Integration: session for tenant A inserts row → session for tenant B sees 0 rows`
- `Integration: session without tenant context → SELECT returns 0 rows on RLS-protected table`
- `Integration: privileged migration role bypasses RLS (BYPASSRLS) → schema operations succeed`

#### 2.2 — Authentication: password, JWT, API keys, OAuth2

**What**: Endpoints for registration, login, refresh, logout, plus API-key creation and OAuth 2.0 / OIDC support (Authlib) so partners can use ENERGY STAR-style flows.

**Design**:
- `POST /v1/auth/register` (admin-only or first-user bootstrap) → creates tenant + admin user.
- `POST /v1/auth/login` → password verify (argon2id via `passlib`), issue access JWT (15 min) and refresh JWT (30 d, stored as hashed record in `refresh_tokens`).
- `POST /v1/auth/refresh` → new access token.
- `POST /v1/auth/logout` → revoke refresh token row.
- `POST /v1/api-keys` → returns one-time plaintext key `emsk_<prefix>_<random>` (e.g., `emsk_t123_AbCdEf...`); only hash stored. Client uses `Authorization: Bearer emsk_...` or `X-API-Key:`.
- JWT payload: `{sub: user_id, tenant: tenant_id, role, scopes, iat, exp, jti}`.
- OAuth: `/oauth/authorize`, `/oauth/token` for partner integrations; PKCE required.

**Testing**:
- `Unit: hash + verify password round-trip`
- `Unit: JWT encode + decode with rotating secret → claims preserved`
- `Integration: register → login → /v1/me returns user`
- `Integration: invalid password → 401 with generic error`
- `Integration: expired access token → 401, refresh works`
- `Integration: API key auth → tenant context set correctly`
- `Integration: OAuth authorization code flow with PKCE → access token issued`

#### 2.3 — Site, building, system, equipment

**What**: CRUD endpoints and data model for the asset hierarchy, plus automatic timezone derivation from coordinates.

**Design**:
- Alembic `0004_assets.py` creates `sites`, `buildings`, `systems`, `equipment` per Suggestion 1.
- Pydantic schemas with shared `BaseModel` enforcing snake_case keys.
- On site create/update with `latitude`/`longitude`, server fills `timezone` via `timezonefinder` if not provided.
- Endpoints:
  - `GET /v1/sites`, `POST /v1/sites`, `GET /v1/sites/{id}`, `PATCH /v1/sites/{id}`, `DELETE /v1/sites/{id}` (soft delete).
  - Mirror set for buildings (nested under `/v1/sites/{site_id}/buildings` as a convenience, plus flat top-level).
  - Same for systems and equipment.
- ENERGY STAR property type list shipped as enum from `seeds/energy_star_property_types.json`.

**Testing**:
- `Unit: site latitude/longitude → timezone resolves to 'America/Chicago' for Austin coords`
- `Unit: site validation rejects invalid ISO 3166-1 alpha-2 country code`
- `Integration: create site → returns 201 with id; GET retrieves identical payload`
- `Integration: tenant A cannot read tenant B's site → 404`
- `Integration: cascade soft-delete site → child buildings inactive`

#### 2.4 — Meters and utility providers

**What**: Meter and utility provider catalogue, with validation that commodity-unit pairs are consistent (e.g., electricity meters use kWh/kW, gas uses therms/m³).

**Design**:
- Alembic `0005_meters.py` creates `utility_providers`, `meters`.
- `meter.commodity` enum: `electricity, natural_gas, water, steam, chilled_water, fuel_oil, propane, solar, wind, district_heat`.
- Commodity→allowed units map enforced in Pydantic validator.
- Default `interval_seconds` populated from `is_interval_meter` and `protocol`.

**Testing**:
- `Unit: meter with commodity=electricity and unit=therms → ValidationError`
- `Unit: meter with protocol=bacnet requires protocol_address`
- `Integration: list meters filtered by building, by commodity`
- `Integration: bulk create meters from CSV-shaped payload → 200 with per-row results`

#### 2.5 — Audit log infrastructure

**What**: `audit_log` table and SQLAlchemy event hooks that capture every insert, update, delete on RLS-protected tables.

**Design**:
- Migration `0006_audit_log.py` per Suggestion 1.
- Use SQLAlchemy `event.listen(Session, 'after_flush', ...)` to capture changes into an outbox, flushed at commit.
- Captured fields: actor user_id (or `'system'`), tenant_id, action, entity_type, entity_id, old_values, new_values, request_id, ip_address.

**Testing**:
- `Unit: update on site changes single field → audit row with diff of that field only`
- `Integration: failed transaction → no audit entry`
- `Integration: bulk insert of 1000 readings → audit row count appropriate (one bulk entry, not 1000)`

### Definition of Done
- All migrations run cleanly forward and backward.
- All endpoints documented in `/docs` (OpenAPI).
- Postman/Bruno collection committed under `docs/api/`.
- 90%+ unit-test coverage on `app/models` and `app/services/identity`.
- Tenant isolation cannot be bypassed; pen test of cross-tenant read attempts produces only 404 or 0 rows.

---

## Phase 3: Meter Readings, Time-Series Ingestion & Bill Capture

### Purpose
This is the heart of the platform. Implement TimescaleDB hypertables for meter readings; ingestion APIs for IoT/MQTT, Green Button XML, and CSV upload; utility bill upload with OCR; and the tariff catalogue for cost calculation. After this phase, the platform can ingest real meter data and utility bills, calculate costs, and visualise consumption.

### Tasks

#### 3.1 — Meter readings hypertable + continuous aggregates

**What**: Create `meter_readings` as a TimescaleDB hypertable partitioned by `reading_timestamp`, with continuous aggregates for hourly, daily, and monthly summaries.

**Design**:
- Migration `0007_meter_readings.py` (raw SQL because Alembic doesn't model TimescaleDB DDL):

```sql
CREATE TABLE meter_readings (
    tenant_id        UUID NOT NULL,
    meter_id         UUID NOT NULL,
    reading_timestamp TIMESTAMPTZ NOT NULL,
    reading_value    DOUBLE PRECISION NOT NULL,
    demand_value_kw  DOUBLE PRECISION,
    quality_flag     SMALLINT NOT NULL DEFAULT 0,   -- 0=actual,1=estimated,2=interpolated,3=manual
    source           SMALLINT NOT NULL,             -- 0=iot,1=green_button,2=manual,3=bill,4=api
    PRIMARY KEY (meter_id, reading_timestamp)
);

SELECT create_hypertable('meter_readings', 'reading_timestamp',
    chunk_time_interval => INTERVAL '7 days',
    if_not_exists => TRUE);

ALTER TABLE meter_readings SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'meter_id, tenant_id'
);
SELECT add_compression_policy('meter_readings', INTERVAL '30 days');
SELECT add_retention_policy('meter_readings', INTERVAL '10 years');

CREATE MATERIALIZED VIEW meter_readings_hourly
WITH (timescaledb.continuous) AS
SELECT
    meter_id,
    tenant_id,
    time_bucket('1 hour', reading_timestamp) AS bucket,
    SUM(reading_value) AS total_value,
    MAX(demand_value_kw) AS peak_demand_kw,
    COUNT(*) AS sample_count
FROM meter_readings
GROUP BY meter_id, tenant_id, bucket
WITH NO DATA;

SELECT add_continuous_aggregate_policy('meter_readings_hourly',
    start_offset => INTERVAL '7 days',
    end_offset   => INTERVAL '1 hour',
    schedule_interval => INTERVAL '15 minutes');

-- meter_readings_daily and meter_readings_monthly defined similarly
```

- API: `POST /v1/meters/{meter_id}/readings` (bulk; accepts up to 10 000 rows per call), `GET /v1/meters/{meter_id}/readings?start=&end=&aggregation=raw|hourly|daily|monthly`.
- Sources: meter ID and timestamp form natural dedup key; on conflict (meter_id, reading_timestamp), upsert with `quality_flag` precedence rule (actual > estimated > interpolated > manual; never overwrite higher-quality with lower).

**Testing**:
- `Integration: insert 1M readings across 100 meters → query last 24h aggregates < 500 ms`
- `Integration: insert duplicate (meter, timestamp) with actual vs estimated → actual retained`
- `Integration: continuous aggregate refreshes after 15 min → hourly bucket matches manual SUM`
- `Integration: compression on chunk older than 30 days → chunk shows as compressed in chunk_compression_stats`
- `Unit: aggregation=hourly with 1-day range → 24 buckets returned`

#### 3.2 — MQTT ingestion worker

**What**: A Celery worker that subscribes to MQTT topics, parses payloads, and writes to `meter_readings`.

**Design**:
- Topic schema: `ems/{tenant_slug}/meter/{meter_code}/reading`; payload JSON `{ts: ISO8601, value: number, demand_kw?: number, quality?: string}`.
- AsyncAPI 2.6 spec checked in under `docs/asyncapi/ingestion.yaml`.
- Worker uses `aiomqtt` in an asyncio loop, batches reads with a 1s/1000-row window, then inserts via `COPY`.
- Authentication: MQTT broker validates client cert or username/password mapped to tenant; topic ACL enforces tenant scope.
- Dead-letter topic `ems/_dlq/readings` for unparseable payloads.

**Testing**:
- `Integration: publish 100 messages → 100 rows persisted within 5s`
- `Integration: malformed JSON → message routed to DLQ, ingestion continues`
- `Integration: unknown meter_code → 1 error row, others succeed`
- `Load test: 1000 msg/s sustained for 60s → no message loss, p95 ingest latency < 2s`

#### 3.3 — Green Button (NAESB ESPI v4.0) ingestion

**What**: Parser and OAuth client for NAESB REQ.21 ESPI v4.0 ATOM feed that pulls smart meter data from utilities supporting Green Button Connect My Data.

**Design**:
- `app/integrations/green_button/` contains:
  - `oauth.py`: OAuth 2.0 client with PKCE for utility data custodian flow.
  - `feed_parser.py`: `lxml`-based ATOM parser; maps ESPI `<IntervalBlock>` and `<IntervalReading>` to internal `MeterReadingDTO`. Uses NAESB REQ.21 XSDs committed under `seeds/espi/`.
  - `client.py`: `GreenButtonClient.fetch_subscription(subscription_id, start, end)` returns async iterator of readings.
- `green_button_subscriptions` table (additive migration): subscription_id, utility_provider_id, meter_id, oauth_token (encrypted), refresh_token, scope, last_polled_at, next_poll_at.
- Celery beat job `poll_green_button_subscriptions` every 15 minutes.

**Testing**:
- `Unit: parse fixture ESPI feed (sample from green-button GitHub) → 96 readings extracted, correct timestamps in tenant TZ`
- `Unit: ESPI feed with kWh and W power readings → demand_kw populated correctly`
- `Integration (mocked utility): full subscription poll → readings persisted, last_polled_at advanced`
- `Integration: OAuth token expired → refresh attempted, then succeeds`

#### 3.4 — Tariff catalogue and rate engine

**What**: Implement `tariffs` and `tariff_rate_components` per Suggestion 1, plus a `RateEngine.calculate_cost(readings, tariff, period)` service that supports flat, tiered, TOU, and demand rates.

**Design**:

```python
@dataclass
class ReadingWindow:
    start: datetime
    end: datetime
    consumption: Decimal       # in meter unit
    peak_demand_kw: Decimal | None

@dataclass
class CostBreakdown:
    energy_charge: Decimal
    demand_charge: Decimal
    fixed_charge: Decimal
    taxes_and_fees: Decimal
    total: Decimal
    currency: str
    components: list["LineItem"]

class RateEngine:
    def calculate_cost(
        self,
        readings: list[ReadingWindow],
        tariff_id: UUID,
        period_start: date,
        period_end: date,
    ) -> CostBreakdown: ...
```

- TOU windows specified per component: `tou_period`, `season`, `weekday_mask`, `start_hour`, `end_hour`.
- For tiered rates, components ordered by `tier_min` and applied sequentially.
- Engine is pure function; results cached by `(tariff_id, hash(readings))` for 1h in Redis.

**Testing**:
- `Unit: flat-rate 1000 kWh @ $0.10 → $100`
- `Unit: tiered rate (500 @ $0.08, remainder @ $0.12) for 1200 kWh → $124`
- `Unit: TOU 100 kWh peak ($0.15) + 200 kWh off-peak ($0.05) → $25`
- `Unit: demand 50 kW @ $12/kW → $600`
- `Unit: tariff valid 2024 only, period 2025 → raises TariffNotApplicable`
- `Integration: calculate cost from real meter_readings_hourly + tiered tariff → matches hand calculation`

#### 3.5 — Utility bill upload and OCR pipeline

**What**: Upload endpoint for PDF/image bills, async OCR + LLM extraction, persisted as `utility_bills` rows linked to meters and tariffs.

**Design**:
- `POST /v1/bills/upload` accepts `multipart/form-data` (PDF/JPG/PNG up to 10MB), stores to S3 under `s3://{bucket}/{tenant_id}/bills/{uuid}.{ext}`, returns 202 + `bill_processing_id`.
- Celery task `process_bill(bill_processing_id)`:
  1. Download from S3.
  2. Tesseract OCR for clean PDFs (text-bearing PDF detected by PyMuPDF heuristic).
  3. If OCR confidence < 0.6 OR fields missing, fall back to Claude vision with structured-output schema (Pydantic `UtilityBillExtraction`).
  4. Map extracted utility account number → existing meter; create draft `utility_bills` row with `bill_status='pending'`.
  5. Run rate-engine cross-check against meter readings for same period; flag if cost variance > 5%.
- LLM extraction schema:

```python
class UtilityBillExtraction(BaseModel):
    utility_account_number: str
    bill_period_start: date
    bill_period_end: date
    statement_date: date | None
    total_consumption: Decimal
    consumption_unit: str            # one of allowed units
    peak_demand_kw: Decimal | None
    energy_charge: Decimal | None
    demand_charge: Decimal | None
    fixed_charge: Decimal | None
    taxes_and_fees: Decimal | None
    total_cost: Decimal
    currency_code: str               # ISO 4217
    line_items: list[BillLineItem]
```

- EDI 810/867 importer scaffolded for future expansion (skip implementation now; provide stub).

**Testing**:
- `Unit: PyMuPDF heuristic on text PDF → use_tesseract=True`
- `Unit: PyMuPDF heuristic on scanned PDF → use_tesseract=False (vision fallback)`
- `Unit: extraction schema validates real ConEdison sample`
- `Integration (mocked Claude): bad-quality PDF → vision path invoked, fields populated`
- `Integration: upload sample bill → bill row created in 'pending' status within 30s`
- `Integration: cost variance > 5% → anomaly_flag=True with note`
- `E2E: full upload → status reaches 'validated' → visible in API`

### Definition of Done
- Ingest 1 million meter readings via MQTT in < 30 minutes on dev hardware.
- Continuous aggregates auto-refresh and serve dashboard queries in < 500ms p95.
- Upload a real utility bill PDF and see it processed into structured data within 60 seconds.
- All ingestion paths feed the same `meter_readings` table; downstream services don't care about source.

---

## Phase 4: Carbon, Emissions & ENERGY STAR Integration

### Purpose
Deliver the regulatory-grade GHG accounting engine that is the project's primary differentiator vs. monitoring-only competitors. Implement Scope 1, 2 (location- and market-based), and 3 calculation, hourly 24/7 CFE matching, and ENERGY STAR Portfolio Manager sync. After this phase, a sustainability manager can produce an audit-ready GHG inventory and benchmark every building against ENERGY STAR.

### Tasks

#### 4.1 — Emission factor catalogue and seed data

**What**: Implement `emission_factor_sources`, `emission_factors` tables and seed eGRID 2024 (US), DEFRA 2025 (UK), IEA 2025 (global) datasets.

**Design**:
- Migration `0008_emission_factors.py` per Suggestion 1.
- Seeds in `seeds/emission_factors/` as CSV; `python -m app.seeds.load_emission_factors` ingests on first boot.
- Time-versioned: each factor has `valid_from`/`valid_to`; queries always select factor active at consumption period.
- Climatiq adapter (`app/integrations/climatiq/`) for live lookup when a factor is not bundled.

**Testing**:
- `Unit: query factor for commodity=electricity, region=CAMX, date=2024-06-01 → eGRID 2024 row returned`
- `Unit: query for unsupported region → fallback to country default`
- `Integration: Climatiq lookup (mocked) → factor persisted with source_id=climatiq`

#### 4.2 — Scope 1, 2 calculation engine

**What**: Service that computes emissions per building/meter per period.

**Design**:

```python
class EmissionsCalculator:
    async def calculate_scope_2(
        self,
        meter_id: UUID,
        period_start: date,
        period_end: date,
        method: Literal["location_based", "market_based"],
    ) -> EmissionCalculation: ...

    async def calculate_scope_1(
        self,
        meter_id: UUID,            # gas, fuel oil, propane, refrigerant
        period_start: date,
        period_end: date,
    ) -> EmissionCalculation: ...

    async def calculate_building_inventory(
        self,
        building_id: UUID,
        period_start: date,
        period_end: date,
    ) -> BuildingInventory: ...
```

- Location-based Scope 2: grid average emission factor for the meter's region × hourly consumption.
- Market-based Scope 2: applies certificate retirements (RECs/GOs) and residual mix; if `hourly_energy_certificates` rows exist, uses those, else residual mix factor.
- Aggregations stored in `emission_calculations` with `methodology` set per call.
- Quality scoring (1-5 per GHG Protocol) calculated from data source: actual reading=5, estimated=4, interpolated=3, bill-derived=3, manual=2, default factor=1.

**Testing**:
- `Unit: 10 000 kWh in CAMX region with 0.4 kg CO2e/kWh factor → 4 000 kg CO2e`
- `Unit: location vs market: market includes contractual instruments → different result`
- `Unit: missing factor for region → graceful default + lower quality_score`
- `Integration: full building inventory across electricity + gas → Scope 1 + Scope 2 totals match summed meter outputs`
- `Integration: emission factor revision (valid_to set) and recalc → uses historical factor for historical period`

#### 4.3 — Hourly 24/7 CFE matching

**What**: Implement `hourly_energy_certificates` table and matching service that aligns hourly consumption with hourly EAC/GO certificates per the GHG Protocol Scope 2 (2026) revision.

**Design**:
- Migration `0009_hourly_certificates.py`; hypertable on `hour_timestamp`.
- `POST /v1/certificates` bulk import.
- Matching algorithm: for each hour, certificate of same grid region matched to consumption (greedy, FIFO by certificate issuance date).
- Output: per-hour `matched_kwh`, `unmatched_kwh`, residual-mix emissions for unmatched portion.
- Dashboard metric: 24/7 CFE score = (sum matched hours) / (sum consumption hours).

**Testing**:
- `Unit: building consumes 100 kWh each hour for 24h; 80 kWh solar certificates for first 10 hours → 24/7 CFE = 10/24 (80%/100% per matched hour)`
- `Unit: cross-region certificates rejected → unmatched`
- `Integration: real one-week portfolio → score calculated, residual emissions reasonable`

#### 4.4 — Scope 3 spend-based and activity-based modules

**What**: Spend-based Scope 3 calculator for Categories 1 (Purchased Goods), 4 (Upstream Transport), 6 (Business Travel), 7 (Employee Commuting); activity-based fallback when data available.

**Design**:
- New tables: `scope3_activities` (id, tenant_id, category SMALLINT, sub_activity VARCHAR, spend_amount DECIMAL, currency, quantity, unit, period_start, period_end, supplier_name).
- Calculator looks up emission factor by category + sub-activity + region; falls back to global average per EXIOBASE 3 (bundled subset).
- LLM extraction tool: upload expense CSVs; Claude classifies line items into Scope 3 categories.

**Testing**:
- `Unit: $10 000 in 'office_supplies' US → ~3.2 t CO2e using EXIOBASE`
- `Unit: 1 000 km flight short-haul economy → 0.16 t CO2e via DEFRA`
- `Integration: upload expense CSV → categorised lines with confidence scores`

#### 4.5 — ENERGY STAR Portfolio Manager integration

**What**: Bidirectional sync between EMS buildings/meters and ENERGY STAR Portfolio Manager via its REST API.

**Design**:
- `app/integrations/energy_star/` client wraps Portfolio Manager API (XML/JSON, OAuth2).
- `energy_star_submissions` table per Suggestion 1.
- Workflows:
  - `POST /v1/buildings/{id}/energy-star/link` → push building metadata, get back `property_id`.
  - Celery beat job `sync_energy_star_meters` (daily): for each linked meter, push month-aggregated consumption.
  - `GET /v1/buildings/{id}/energy-star/score` → returns latest score from PM.
- Handle ENERGY STAR's quirks: PropertyUses, MeterAssociations, BuildingUseDetails XML structures.

**Testing**:
- `Unit: convert internal building → PM Property XML matches schema`
- `Integration (mocked PM): link building → property_id stored`
- `Integration (mocked PM): push monthly consumption → submission state advances`
- `Integration (against PM sandbox): full happy path completes`

#### 4.6 — Carbon dashboard widgets and API

**What**: API endpoints feeding the dashboard's carbon and energy KPIs.

**Design**:
- `GET /v1/portfolio/summary?period_start=&period_end=` returns `{total_kwh, total_cost, scope1_co2e_kg, scope2_co2e_kg, scope3_co2e_kg, cfe_score, by_building: [...]}`.
- `GET /v1/buildings/{id}/emissions?...` per-building breakdown.
- `GET /v1/portfolio/intensity` returns kWh/m² and kgCO2e/m².
- All endpoints support period comparison via `compare_period_start`/`compare_period_end`.

**Testing**:
- `Integration: portfolio summary with 5 buildings → correct totals, comparison delta accurate`
- `Integration: timezone correctness: building in Tokyo, query in UTC → daily aggregates respect building TZ`

### Definition of Done
- Generate a Scope 1 + 2 inventory for a 5-building portfolio in < 5 seconds.
- ENERGY STAR sync round-trip succeeds against the public sandbox.
- 24/7 CFE matching produces correct hourly residual mix on a 1-week fixture.
- All calculations are reproducible from stored emission factors (re-running yields identical results).

---

## Phase 5: Anomaly Detection, Bill Auditing & Alerts

### Purpose
Deliver the AI-native anomaly detection that competitors flagged as a key differentiator. Implement a pluggable detection pipeline (rule-based + statistical + ML), bill-audit rules that catch utility billing errors, and a multi-channel alerting system (email, webhook, SMS).

### Tasks

#### 5.1 — Anomaly framework (engine + storage)

**What**: Core anomaly detection framework with pluggable detectors, persistence to the `anomalies` table, and lifecycle management (open → acknowledged → resolved / false_positive).

**Design**:

```python
class AnomalyDetector(Protocol):
    name: str
    async def detect(
        self,
        context: DetectionContext,
    ) -> list[AnomalyCandidate]: ...

@dataclass
class DetectionContext:
    tenant_id: UUID
    meter_id: UUID | None
    building_id: UUID | None
    window_start: datetime
    window_end: datetime
    db: AsyncSession

@dataclass
class AnomalyCandidate:
    anomaly_type: str
    severity: Literal["info", "warning", "critical"]
    description: str
    expected_value: Decimal | None
    actual_value: Decimal | None
    deviation_pct: Decimal | None
    metadata: dict
```

- Celery beat job runs detectors hourly per tenant; deduplication by `(meter_id, anomaly_type, hour_bucket)`.
- API: `GET/PATCH /v1/anomalies`, with filters by status, severity, building, type.

**Testing**:
- `Unit: dedup across runs → same candidate doesn't create new row within 1h`
- `Unit: lifecycle transitions enforced (cannot go from resolved → open without admin)`
- `Integration: detector raises exception → captured in logs, others still run`

#### 5.2 — Statistical and ML anomaly detectors

**What**: Three built-in detectors:
1. **ThresholdDetector**: hard upper/lower bounds per meter (configured via `alert_rules`).
2. **STLResidualDetector**: STL decomposition (statsmodels) flags points where residual exceeds k×σ.
3. **MLForecastDetector**: Prophet (or scikit-learn `GradientBoostingRegressor`) trained on past 90 days predicts next 24h; flags actuals outside 95% PI.

**Design**:
- Models persisted per meter in `ml_models` table: `meter_id`, `model_type`, `trained_at`, `model_blob` (pickle or ONNX), `metrics` JSONB.
- Retraining job nightly per meter with sufficient history.
- Confidence scoring: each anomaly gets `0..1` confidence; thresholds configurable per tenant.

**Testing**:
- `Unit: STL detector on synthetic series with injected spike at hour 50 → anomaly at hour 50, severity=warning`
- `Unit: ML detector trained on weekly seasonal series → forecasts within 5% MAPE on holdout`
- `Integration: fixture: real meter with known equipment failure event → anomaly raised within 2 hours of event`

#### 5.3 — Bill audit rules

**What**: Detector that compares utility bills against meter readings and prior bills, flagging:
- Cost variance > 5% from rate engine recalculation.
- Consumption deviation > 25% vs prior 12-month average for same period.
- Demand spike: peak_demand_kw > 130% of historical max.
- Tariff misapplication (energy_charge / consumption ≠ tariff rate component).

**Design**:
- `BillAuditDetector` runs on `utility_bills.status` transition `pending → validated`.
- Each rule logs an anomaly with `anomaly_type='billing_error'` and detailed `description`.
- LLM optional: when discrepancy is large, ask Claude to summarise the most likely cause and suggested investigation.

**Testing**:
- `Unit: bill with rate $0.15 but tariff says $0.12 → tariff_misapplication anomaly raised`
- `Unit: consumption 50% above same month last year (no degree-day change) → consumption_spike anomaly`
- `Integration: ConEd sample bill with known $200 overcharge → flagged`

#### 5.4 — Alert rules and notifications

**What**: Alert rule engine that maps anomalies and threshold breaches to notifications via email, webhook, and (optionally) SMS.

**Design**:
- `alert_rules.condition_config` schema (Pydantic):

```python
class ConditionConfig(BaseModel):
    rule_type: Literal["threshold", "deviation", "schedule", "ml_anomaly"]
    threshold_value: Decimal | None = None
    deviation_pct: Decimal | None = None
    comparison: Literal["gt", "lt", "abs_diff_gt"] | None = None
    severity_filter: list[str] = ["warning", "critical"]
    cron_expression: str | None = None     # for schedule rules
    cool_down_minutes: int = 60
```

- Notification channels:
  - `email` via SMTP (SendGrid / SES configurable).
  - `webhook` posts signed JSON (HMAC SHA-256 in `X-EMS-Signature`) per webhook target; retries with exponential backoff up to 5 attempts.
  - `sms` via Twilio (optional, enterprise tier).
- `alert_notifications` table tracks every send with delivery status.

**Testing**:
- `Unit: threshold rule with cool_down 60min → second event in cool-down period does not notify`
- `Unit: webhook signature verifies against shared secret`
- `Integration (mocked SMTP): critical anomaly → email sent with templated body`
- `Integration (mocked webhook): notification → POST received, HMAC valid`
- `Integration: webhook returns 500 5x → marked failed after retries; alert raised to admin`

### Definition of Done
- Inject a synthetic consumption spike into a meter feed → anomaly visible in API within 1 hour.
- Upload a deliberately overcharged bill → billing_error anomaly + email notification.
- Webhook target receives signed payload; signature verification documented in `/docs/webhooks.md`.

---

## Phase 6: ISO 50001, Capital Planning & Reporting Engine

### Purpose
Operationalise the regulatory and compliance value: ISO 50001 EnPI/baselines, capital investment ROI modelling, and CSRD/CDP/ENERGY STAR report generation. After this phase, an energy manager can prepare for an ISO 50001 audit from the platform without spreadsheets.

### Tasks

#### 6.1 — ISO 50001 tables and endpoints

**What**: Implement `energy_baselines`, `energy_performance_indicators`, `energy_objectives`, `energy_action_plans` per Suggestion 1, plus endpoints to manage and calculate.

**Design**:
- Baseline derivation service: given site_id + period + normalisation variable (degree-days, production, occupancy), compute baseline consumption and persist.
- EnPI calculator: configurable formula (e.g., `kWh / m²`, `kWh / unit_produced`, `kWh / HDD`); periodic recalculation via Celery.
- Action plan tracking: includes `verification_method` (IPMVP Option A/B/C/D) and verified savings post-implementation.

**Testing**:
- `Unit: HDD-normalised baseline calculated → degree-day data fetched from NOAA; matches manual calc`
- `Integration: create objective + action plan + completion → verified savings rolled up`
- `Integration: ISO 50001 audit report export → all required PDCA artefacts present`

#### 6.2 — Capital investment ROI engine

**What**: Service that models the ROI of efficiency measures (LED retrofit, VFD, insulation, HVAC upgrade) given current tariff, consumption profile, and carbon price.

**Design**:

```python
class MeasureLibrary:
    """Catalogue of pre-defined ECMs with savings algorithms."""

class ROIRequest(BaseModel):
    building_id: UUID
    measure_type: Literal["led_retrofit", "vfd", "insulation", "hvac_upgrade", "custom"]
    capital_cost: Decimal
    parameters: dict           # measure-specific (e.g., {"fixture_count": 200, "wattage_before": 75, "wattage_after": 18})
    carbon_price_per_tonne: Decimal | None = None

class ROIResult(BaseModel):
    annual_energy_savings_kwh: Decimal
    annual_cost_savings: Decimal
    annual_co2e_savings_kg: Decimal
    simple_payback_years: Decimal
    npv: Decimal
    irr: Decimal
    sensitivity: dict          # {tariff +10%: NPV, weather +1°C: NPV, ...}
```

- `POST /v1/buildings/{id}/roi` computes synchronously for fast measures, queues a Celery task for complex measures requiring hourly simulation (e.g., HVAC).
- LLM-assisted recommendation: `POST /v1/buildings/{id}/recommendations` returns top 5 ECMs sorted by NPV with rationale paragraphs.

**Testing**:
- `Unit: LED retrofit 200 fixtures 75W→18W, 4000 hrs/yr, $0.12/kWh → savings ~22 800 kWh, ~$2 736/yr`
- `Unit: IRR computed correctly for known cash-flow series`
- `Integration: LLM recommendations for fixture building → 5 measures returned, NPV-ordered, citations to source data`

#### 6.3 — Report generation engine

**What**: Templated report generation for CSRD/ESRS E1, CDP Climate, ENERGY STAR Statement of Performance, internal monthly reports, and ISO 50001 management review.

**Design**:
- Templates in `app/services/reporting/templates/` using Jinja2 + WeasyPrint (PDF) and python-docx (DOCX) outputs.
- `POST /v1/reports` body: `{report_type, period_start, period_end, scope: portfolio|site|building, target_ids, narrative_mode: "none"|"summary"|"full"}` → returns `report_id`; background task generates and uploads to S3.
- `GET /v1/reports/{id}` returns status and download URL.
- Narrative generation uses Claude (Opus for full, Sonnet for summary) with prompt-cached portfolio context.
- CSRD generator outputs both the human PDF and an XBRL-tagged ESEF package per ESRS E1 datapoints.

**Testing**:
- `Unit: render CSRD template with fixture data → PDF generated, XBRL tags include E1-1 to E1-9 datapoints`
- `Unit: CDP template renders all 16 Climate Change questions with portfolio data`
- `Integration: full pipeline generate → S3 upload → download URL valid for 24h`
- `Integration: narrative_mode='full' → Claude called once with cached context; subsequent calls in same run reuse cache`

#### 6.4 — Natural language query (NLQ)

**What**: Conversational interface where users ask questions like *"which buildings missed our 2025 intensity targets and why?"* and receive data-backed answers.

**Design**:
- `POST /v1/nlq` body `{question, conversation_id?, scope_filters?}` → streamed response with intermediate "tool use" markers.
- Implementation: Claude function-calling with tools:
  - `query_portfolio_summary(period, group_by)`.
  - `query_building_consumption(building_id, period, granularity)`.
  - `query_emissions(scope, period, region?, building_id?)`.
  - `query_anomalies(filters)`.
  - `query_enpi(site_id, period)`.
  - `query_bills(filters)`.
  - `compute_correlation(meter_id, exogenous: weather|occupancy)`.
- Tools are thin wrappers around existing API endpoints; results are JSON. System prompt enforces "must cite sources" and "do not hallucinate values."
- Conversation memory persisted in `nlq_conversations` table.

**Testing**:
- `Unit: tool dispatch with synthetic Claude response → correct internal function called with parsed args`
- `Integration (mocked Claude): question about 2025 portfolio → tools called, response includes numeric facts`
- `Integration (real Claude, gated): "show top 3 worst-performing buildings by EUI" → returns ranked list with kWh/m² values matching DB`

### Definition of Done
- Generate a sample CSRD report for a 10-building portfolio in < 60 seconds.
- ROI calculation matches hand-calculated reference within 0.5%.
- NLQ can answer the 20 reference questions in `tests/fixtures/nlq_questions.yaml` with >95% accuracy.

---

## Phase 7: BMS & Industrial Protocol Integration

### Purpose
Connect the platform to real building and industrial equipment via BACnet, Modbus, OPC-UA, and SunSpec — the integration moat that separates serious EMS platforms from spreadsheet replacements. After this phase, the platform can discover devices, subscribe to live data points, and feed BMS data directly into the same ingestion pipeline.

### Tasks

#### 7.1 — BACnet device + point management

**What**: Implement `bacnet_devices` and `bacnet_points` tables (per Suggestion 1), plus discovery, mapping, and polling.

**Design**:
- BAC0 used as the BACnet stack; runs in a dedicated Celery worker container with host networking (BACnet/IP requires UDP broadcast).
- `POST /v1/bacnet/discover` triggers a Who-Is broadcast, returns discovered devices; admin selects which to onboard.
- `POST /v1/bacnet/devices/{id}/points` lists object types (analog inputs, accumulators, etc.) and allows mapping to a logical meter.
- Polling: per-point `polling_interval_seconds`; COV subscriptions where supported.
- All polled values flow into `meter_readings` if mapped to a meter; otherwise into `bacnet_point_values` (separate hypertable) for raw point history.

**Testing**:
- `Unit: BAC0 fixture device → Who-Is parsed into expected device dict`
- `Integration (against BAC0 simulated device): discover → device persisted; read analog input → value returned`
- `Integration: COV subscription → updates received within 1s of value change in simulator`

#### 7.2 — Modbus and OPC-UA gateways

**What**: Generic Modbus TCP/RTU and OPC-UA adapters with template registry maps (including SunSpec for solar).

**Design**:
- `app/integrations/modbus/`:
  - `client.py` wraps `pymodbus` async client.
  - `templates/` YAML files describe register maps (e.g., `sunspec_inverter.yaml`, `acuvim_ii.yaml`).
  - Template format: `{address, register_type, data_type, scale, unit, point_name}`.
- `app/integrations/opcua/`:
  - `client.py` uses `asyncua` for browse, subscribe, read.
  - Node mappings stored in `opcua_subscriptions` table.
- Both adapters write to the same ingestion pipeline.

**Testing**:
- `Unit: Modbus template parses; register read returns scaled value`
- `Unit: SunSpec inverter template → returns AC power, DC power, total energy`
- `Integration (Modbus simulator): connect → poll 10 registers → values match`
- `Integration (OPC-UA test server): browse → subscribe → notification received`

#### 7.3 — Maintenance work order trigger (CMMS hook)

**What**: When a critical equipment anomaly is raised, optionally create a work order in an external CMMS via webhook (or as an outbound REST call).

**Design**:
- `cmms_integrations` table: tenant_id, vendor (`generic_webhook`, `fiix`, `maximo`, `upkeep`), endpoint_url, auth_config (encrypted), enabled.
- Anomaly resolution rule: when `anomaly.severity='critical'` AND `equipment_id` set AND CMMS integration active → enqueue work-order POST.
- Webhook payload schema:

```json
{
  "ems_anomaly_id": "uuid",
  "building": {"id": "uuid", "name": "Tower A"},
  "equipment": {"id": "uuid", "name": "Chiller 2", "type": "chiller"},
  "description": "Chiller 2 power draw exceeded baseline by 40% during morning startup",
  "severity": "critical",
  "detected_at": "2026-05-30T08:14:22Z",
  "suggested_action": "Inspect refrigerant charge and condenser approach",
  "ems_link": "https://ems.example.com/anomalies/abc..."
}
```

**Testing**:
- `Integration (mocked Fiix endpoint): critical anomaly → POST received with correct payload`
- `Integration: vendor=generic_webhook → custom URL receives signed payload`

### Definition of Done
- BACnet simulator round-trip: discover device, map an analog input to a meter, see values arrive in `meter_readings` within 5 minutes.
- Modbus solar inverter polling correctly populates daily kWh generated.
- Critical anomaly → CMMS webhook fires within 60 seconds.

---

## Phase 8: Demand Response (OpenADR), DER & Autonomous Control

### Purpose
Position the platform as a participant in grid flexibility programmes — a feature gap most commercial EMS platforms can't fill. Add OpenADR 2.0/3.0 VEN, DER aggregation (solar/battery/EV), and autonomous AI-driven setpoint optimisation.

### Tasks

#### 8.1 — OpenADR 2.0b VEN

**What**: Embed OpenLEADR-based VEN that registers with utility VTNs, receives demand-response events, and persists them per Suggestion 1.

**Design**:
- `demand_response_programmes` and `demand_response_events` tables per Suggestion 1.
- VEN runs in dedicated worker; events stored on receipt and exposed via API.
- Opt-in/opt-out logic configurable per programme.
- Webhook fired on event receipt so external controllers can act.

**Testing**:
- `Integration (OpenADR mock VTN): registration → event delivered → row persisted with correct signal_type`
- `Integration: opt-out posted → response sent to VTN`

#### 8.2 — OCPP 2.0.1 EV charger integration

**What**: OCPP 2.0.1 central system supporting smart charging, with charger registration and live session monitoring.

**Design**:
- Use `ocpp` Python library; runs as a WebSocket server on a dedicated port.
- `ev_chargers` table: id, building_id, vendor, model, serial, ocpp_version, last_seen_at, connector_count.
- `charging_sessions` table (hypertable): charger_id, connector_id, session_id, start, end, energy_kwh, peak_kw, cost.
- Smart charging schedules issued to chargers based on DR events and tariff TOU windows.

**Testing**:
- `Integration (OCPP simulator): boot notification → charger registered`
- `Integration: start transaction → session row created; meter values streamed`
- `Integration: DR event active → reduced charging schedule sent`

#### 8.3 — DER aggregation (solar + battery)

**What**: Aggregate on-site generation and storage assets via SunSpec/Modbus and present unified DER dashboard.

**Design**:
- Extends Phase 7 Modbus template usage for SunSpec inverters and battery systems.
- Battery state tracked separately: SoC, charge/discharge limits, schedules.
- `der_dispatch_plans` table for forward-looking dispatch schedules (battery to charge from solar, discharge during peak).
- Optimisation service (linear programme via `pulp` or `cvxpy`) generates dispatch plan to minimise demand charges given forecasted load, tariff TOU, solar forecast, and battery limits.

**Testing**:
- `Unit: LP for 24h with simple tariff + solar forecast → plan minimises demand charge`
- `Integration: dispatch plan applied → battery setpoints written via Modbus`

#### 8.4 — Autonomous control loop (HVAC setpoint optimisation)

**What**: Closed-loop control that adjusts HVAC setpoints in response to DR events, occupancy, and weather forecasts, with hard guard rails.

**Design**:
- `control_policies` table per building/system: setpoint min/max, allowed daily deviation, override schedule, kill switch.
- Policy engine evaluates every 5 minutes: target setpoint = base_setpoint + DR_offset + ML_optimisation_offset, clamped to guard rails.
- Setpoints written via BACnet (Phase 7) using `write_property` with priority array level 8 (per BACnet convention for energy management).
- Audit log captures every setpoint change with reasoning ("DR event active: +2°F to cooling setpoint until 16:00").
- Kill switch: any user with `operator` role can immediately revert to base setpoints.

**Testing**:
- `Unit: policy with DR event active → offset applied; outside event → offset zero`
- `Unit: requested setpoint outside guard rails → clamped, audit notes clamp`
- `Integration: simulated DR event → BACnet write observed; revert at event end`
- `Integration: kill switch → all overrides released within 30s`

### Definition of Done
- Successfully register with a public OpenADR test VTN and receive events.
- Battery dispatch plan generated and applied to a simulated battery for a 24h window with measurable peak-demand reduction.
- Autonomous control loop respects all guard rails; chaos test with random DR events does not exceed bounds.

---

## Phase 9: Frontend Dashboards & UX

### Purpose
Deliver the role-based dashboards, drill-downs, charts, anomaly workflow, NLQ chat, and report builder that make the platform usable by non-developer personas. The frontend pulls everything through the OpenAPI client and adds zero business logic.

### Tasks

#### 9.1 — Auth, layout, and navigation

**What**: Login/register/forgot-password pages, role-based dashboard shell, top nav, side nav, tenant switcher.

**Design**:
- Auth handled via NextAuth (Auth.js) with JWT credentials provider talking to FastAPI.
- Role gates: `operator`, `energy_manager`, `sustainability_manager`, `admin`, `viewer`; each role sees a different default dashboard.
- shadcn/ui components throughout; dark/light theme toggle.

**Testing**:
- `E2E (Playwright): login → land on role-appropriate dashboard`
- `E2E: viewer role cannot access /reports/new → redirected with toast`

#### 9.2 — Portfolio and building dashboards

**What**: Default landing dashboards showing KPI tiles, time-series charts, and a portfolio map.

**Design**:
- Portfolio page: total kWh, total cost, Scope 1+2 CO2e, intensity (kWh/m², kgCO2e/m²), 24/7 CFE score; period selector (last 30 days, MTD, YTD, last year); list of sites with sparklines.
- Building page: hourly consumption uPlot chart (raw + baseline), bill list, meter list, top anomalies, ROI recommendations card.
- Live readings widget (websocket) on building detail.

**Testing**:
- `E2E: portfolio page loads in < 2s with 100 buildings, 5 years of monthly aggregates`
- `E2E: change period → all tiles recompute consistently`
- `E2E: live readings websocket → new MQTT publish reflected on screen within 3s`

#### 9.3 — Bill, meter, anomaly workflows

**What**: List, detail, and action UIs for bills (upload, validate, approve, dispute), meters (configure, view history), anomalies (triage, acknowledge, resolve).

**Design**:
- Drag-and-drop bill upload with progress.
- Anomaly Kanban: Open / Investigating / Resolved columns; click to see detail, evidence chart, comments, related anomalies.
- Bill detail view shows side-by-side: raw PDF preview + parsed fields + audit findings.

**Testing**:
- `E2E: upload bill → status changes from pending → validated within 60s`
- `E2E: acknowledge anomaly → moves Kanban column; audit log updated`

#### 9.4 — NLQ chat interface

**What**: ChatGPT-style chat panel where users ask questions; responses stream with citations to underlying data.

**Design**:
- Server-side route that proxies to `/v1/nlq` and forwards the SSE stream.
- Citations rendered as inline pill buttons linking to source view (e.g., a chart filtered to the relevant period).
- Conversation history persisted; users can revisit prior chats.

**Testing**:
- `E2E: ask "what was total electricity cost last month" → response shows number with citation link`
- `E2E: click citation → navigates to filtered chart view`

#### 9.5 — Report builder and ISO 50001 audit pack

**What**: Wizard to create reports (select type, period, scope, narrative level), preview, generate, download.

**Design**:
- Multi-step form (shadcn `Stepper`).
- Preview renders draft inline before generation.
- ISO 50001 audit pack: one-click "Generate audit pack" produces a ZIP with EnPI trend reports, baseline justifications, action plan status, anomaly logs.

**Testing**:
- `E2E: create CSRD report → file downloaded; PDF opens; contains expected sections`
- `E2E: ISO audit pack → ZIP contains 7 expected files`

### Definition of Done
- All MVP user flows reachable by every role.
- Lighthouse performance >85, accessibility >95 on key pages.
- Axe-core no critical violations.
- Visual regression suite (Playwright + screenshot diffing) green.

---

## Phase 10: MCP Server, Public API Hardening & Developer Experience

### Purpose
Deliver the early-mover MCP server identified in standards.md so AI agents can plug directly into EMS data, finalise the public API surface, and publish SDKs. This is the "developer platform" pillar from the README.

### Tasks

#### 10.1 — MCP server

**What**: A Model Context Protocol server (stdio + HTTP transports) that exposes EMS read tools to AI agents using the same scopes as API keys.

**Design**:
- `app/mcp/server.py` registers tools:
  - `list_buildings`, `get_building`, `list_meters`, `get_consumption`, `get_emissions`, `list_anomalies`, `get_enpi`, `run_nlq` (escape hatch), `generate_report`.
- Each tool has a JSON Schema declared via the `mcp` SDK; same Pydantic schemas reused.
- Authentication: API key passed as header on HTTP transport; per-key scopes enforced.
- Deployable as standalone process and discoverable via well-known URL.

**Testing**:
- `Integration (mcp client): list_tools → all tools enumerated with schemas`
- `Integration: call list_buildings with API key → results returned`
- `Integration: API key lacking 'mcp:read' scope → 403`

#### 10.2 — Public OpenAPI 3.1 spec polish + SDK generation

**What**: Finalise OpenAPI tags, descriptions, examples; produce TypeScript and Python SDKs.

**Design**:
- Every endpoint has summary, description, request and response examples.
- `make sdk` regenerates `web/src/lib/api-client/` (openapi-typescript) and `sdks/python/` (openapi-python-client).
- Spec published as static site under `/docs/api/index.html` via Redoc.

**Testing**:
- `CI: spec lint via Spectral → no errors`
- `CI: generated TypeScript SDK compiles cleanly`
- `CI: generated Python SDK installs and `import ems_sdk` succeeds`

#### 10.3 — Rate limiting, idempotency, webhooks signing

**What**: Production hardening on the public API.

**Design**:
- Rate limit middleware: per-API-key (default 100 req/min, configurable per tier) using Redis token-bucket.
- Idempotency: `Idempotency-Key` header on POST endpoints stored in Redis for 24h, replays return cached result.
- Webhooks: signed with HMAC-SHA256, signature in `X-EMS-Signature: t=<ts>,v1=<hex>` header. Verification helper in SDKs.

**Testing**:
- `Integration: 101 requests in 60s → 429 on 101st with Retry-After header`
- `Integration: POST + Idempotency-Key twice → second returns cached 201, no duplicate row`
- `Unit: signature verification accepts within 5min skew, rejects outside`

#### 10.4 — Documentation site

**What**: Public docs site with quickstart, API reference, integration guides (BACnet, Green Button, ENERGY STAR), and MCP usage.

**Design**:
- Built with Mintlify or Docusaurus under `docs/site/`.
- Auto-publishes on tag via GitHub Actions to GitHub Pages.

**Testing**:
- `CI: docs build → no broken links, no orphan pages`
- `Manual: walk through quickstart on fresh machine → up and running in < 15 min`

### Definition of Done
- An external developer can use the published TypeScript SDK to ingest readings and pull emissions in < 30 lines of code.
- MCP server passes Anthropic's official MCP client conformance suite.
- All public APIs return consistent error shape, support pagination, idempotency, and rate limiting.

---

## Phase 11: Observability, Security & Production Readiness

### Purpose
Make the platform safe to operate at scale: structured tracing, metrics, alerting on its own infrastructure, security hardening, and deployment automation for the three target modes (self-host, edge, cloud).

### Tasks

#### 11.1 — OpenTelemetry tracing + Prometheus metrics

**What**: Instrument FastAPI, Celery, and integrations with OpenTelemetry; export traces to OTLP collector and metrics to Prometheus.

**Design**:
- Auto-instrumentation via `opentelemetry-instrumentation-fastapi`, `opentelemetry-instrumentation-sqlalchemy`, `opentelemetry-instrumentation-celery`, `opentelemetry-instrumentation-redis`.
- Custom spans for ingestion batches, anomaly detector runs, report generation, LLM calls (with token counts as attributes).
- Grafana dashboards committed under `deploy/grafana/`.

**Testing**:
- `Integration: traced request → span tree includes API → DB → external HTTP`
- `Integration: Prometheus metrics endpoint exposes ems_readings_ingested_total, ems_anomaly_detector_duration_seconds`

#### 11.2 — Security review and hardening

**What**: Address OWASP Top 10, NIST CSF 2.0 alignment, dependency scanning, secrets management.

**Design**:
- Bandit + pip-audit + Trivy run in CI; fail on high/critical.
- Secrets via environment or external secret manager (Vault/AWS Secrets Manager); never in DB.
- Encryption at rest: PG TDE optional via cloud provider; sensitive columns (`oauth_token`, `cmms auth_config`) encrypted at application layer with `cryptography` Fernet (key from env/KMS).
- CSP headers, HSTS, secure cookies on web; CORS strict; CSRF tokens on state-changing routes (Next.js).
- Audit log immutability: enforced via PG trigger preventing UPDATE/DELETE except by admin role.

**Testing**:
- `CI: Bandit, pip-audit, Trivy all green`
- `Pen test (manual): cross-tenant data access attempts via every endpoint → all denied`
- `Pen test: SSRF in URL fields → blocked by allowlist`
- `Test: tamper with audit_log → DB trigger raises`

#### 11.3 — Backup, restore, and migration tooling

**What**: Documented and tested backup/restore procedure, plus an export/import tool for moving a tenant between deployments.

**Design**:
- `tools/backup.py`: dumps PG (excluding hypertable compressed chunks separately), object storage manifest, Redis state (only for queued tasks).
- `tools/restore.py`: opposite direction with consistency checks.
- `tools/tenant-export.py`: produces tarball of one tenant's data (uses RLS session to scope queries).

**Testing**:
- `Integration: backup → drop DB → restore → all data intact, anomaly detection rules still fire`
- `Integration: export tenant A → import into fresh deployment → all entities reachable for that tenant`

#### 11.4 — Deployment artefacts

**What**: Helm chart for Kubernetes, docker-compose for self-host, and a slimmed edge bundle that runs API+worker+Postgres on a single ARM device.

**Design**:
- Helm chart parameterises replicas, resource limits, ingress, storage class, external Postgres/Redis vs in-cluster.
- Edge bundle uses SQLite-incompatible features carefully avoided; alternatively, runs full Postgres+TimescaleDB on ARM via official multi-arch image.
- GitHub Actions release workflow: tag → build multi-arch images → push to ghcr.io → update Helm chart values → create release.

**Testing**:
- `Integration: helm install on kind → all pods Ready within 5 min; smoke test passes`
- `Integration: edge compose on RPi 5 → boots; ingests 100 readings; produces emissions report`

#### 11.5 — Performance and load testing

**What**: Locust-based load tests for ingestion, query, and report endpoints; published baselines.

**Design**:
- `tests/load/` contains scenarios: ingest_mqtt, ingest_rest_batch, query_portfolio_summary, generate_report.
- Targets: 5 000 readings/sec sustained ingestion, p95 portfolio summary < 800 ms for 100-building portfolio, 99th anomaly detection latency < 30s after data arrival.

**Testing**:
- `Load: ingest_mqtt scenario meets target → CI artefact published`
- `Load: query scenario regression > 20% → CI fails`

### Definition of Done
- All security scans pass; pen test report has zero high/critical findings.
- Backup/restore drill rehearsed and documented.
- Helm chart installs cleanly on a kind cluster; edge bundle boots on Raspberry Pi 5.
- Published performance baselines met or exceeded.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Project Skeleton
    │
Phase 2: Identity, Tenancy & Core Domain
    │
Phase 3: Meter Readings, Time-Series Ingestion & Bills
    │
    ├── Phase 4: Carbon, Emissions & ENERGY STAR    ───┐
    │       │                                          │
    │       └── Phase 6: ISO 50001, Capital, Reporting │
    │                                                  │
    ├── Phase 5: Anomalies, Bill Audit & Alerts       │ (can run alongside 4, 7)
    │                                                  │
    └── Phase 7: BMS & Industrial Protocols            │
            │                                          │
            └── Phase 8: Demand Response & Autonomous  │
                                                       │
            Phase 9: Frontend Dashboards ◄─────────────┘ (begins after 4 stable; iterates with 5, 6, 8)
                    │
                    └── Phase 10: MCP, Public API, SDKs (requires stable 4–6, 9)
                                │
                                └── Phase 11: Observability, Security, Production
```

Parallelism opportunities once Phase 3 lands:
- **Phases 4, 5, 7** can be developed concurrently by separate workstreams.
- **Phase 9 (frontend)** can begin in parallel with 4 against stubbed endpoints; iterates as 5/6/8 ship.
- **Phase 10** depends on a stable public API; begin once 4 and 6 stabilise.
- **Phase 11** runs continuously from Phase 1 forward (security in CI, observability seeded early) but the dedicated production-readiness work happens last.

---

## Definition of Done (per phase)

Every phase is considered complete only when **all** of the following hold:

1. All tasks for the phase are implemented and merged to `main`.
2. All unit tests pass; new code is covered ≥85% by line.
3. All integration tests for the phase pass against the testcontainers stack.
4. `ruff check` and `ruff format --check` pass with zero violations.
5. `mypy` passes in strict mode on the phase's modules.
6. `bandit` and `pip-audit` report no new high/critical findings.
7. `docker compose build` succeeds for all images.
8. `alembic upgrade head` runs cleanly forward and downgrade runs cleanly back for all phase migrations.
9. New API endpoints appear in `/openapi.json` with descriptions, examples, and tags; Spectral lint clean.
10. New configuration options documented in `.env.example` and `docs/configuration.md`.
11. New external integrations have a fixture-based test pack committed under `tests/fixtures/`.
12. Feature works end-to-end against a fresh `make up` environment, verified by a documented manual smoke script.
13. CHANGELOG.md updated.
14. README, architecture diagram, and standards-mapping docs reflect new capabilities.
