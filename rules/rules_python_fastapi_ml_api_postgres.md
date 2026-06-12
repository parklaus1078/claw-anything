# Coding Rules: Python (FastAPI) + ML Pipeline + PostgreSQL — Backend API Only

> Framework-specific rules for a pay-as-you-go ML valuation API service. FastAPI backend with tiered ML models (XGBoost/LightGBM/CatBoost ensemble), multi-provider LLM integration (Claude/GPT/Gemini), PostgreSQL for persistence and usage tracking, Docker-based deployment. No frontend — API-only for B2B consumption with OpenAPI documentation.

---

## 1. Project Structure

```
project-root/
├── docker-compose.yml              # Orchestrates all services
├── docker-compose.override.yml     # Local dev overrides (volumes, ports, hot-reload)
├── .env.example                    # Template for required environment variables
├── .gitignore
├── README.md
├── Makefile                        # make dev, make test, make lint, make train, make docs
│
├── src/
│   └── valq/                       # Main Python package (importable as `valq`)
│       ├── __init__.py
│       ├── main.py                 # FastAPI app entry, lifespan events
│       ├── config.py               # Settings via pydantic-settings
│       ├── dependencies.py         # FastAPI dependency injection (DB, auth, rate limiter)
│       │
│       ├── api/                    # Route modules — thin controllers only
│       │   ├── __init__.py
│       │   ├── router.py           # Top-level APIRouter aggregator
│       │   ├── predict.py          # /predict endpoint (valuation prediction)
│       │   ├── batch.py            # /batch endpoint (bulk predictions)
│       │   ├── explain.py          # /explain endpoint (SHAP explanations)
│       │   ├── feedback.py         # /feedback endpoint (human-in-the-loop relabel)
│       │   ├── auth.py             # API key management + OAuth2
│       │   ├── usage.py            # Usage & billing dashboard endpoints
│       │   └── health.py           # Health check + model readiness probe
│       │
│       ├── schemas/                # Pydantic request/response models (API contracts)
│       │   ├── __init__.py
│       │   ├── prediction.py       # PredictionRequest, PredictionResponse, ConfidenceInterval
│       │   ├── batch.py            # BatchRequest, BatchResponse, BatchStatus
│       │   ├── explain.py          # ExplainRequest, ExplainResponse, SHAPValues
│       │   ├── feedback.py         # FeedbackSubmission, ReviewQueueItem
│       │   ├── auth.py             # APIKeyCreate, APIKeyResponse, TokenPayload
│       │   ├── usage.py            # UsageSummary, BillingRecord
│       │   └── common.py           # Pagination, ErrorResponse, envelope wrappers
│       │
│       ├── models/                 # SQLAlchemy ORM models
│       │   ├── __init__.py
│       │   ├── base.py             # DeclarativeBase + TimestampMixin
│       │   ├── api_key.py          # API key storage (hashed)
│       │   ├── usage_log.py        # Per-request usage tracking
│       │   ├── prediction_log.py   # Prediction audit trail
│       │   ├── feedback.py         # Human-in-the-loop feedback records
│       │   └── model_registry.py   # Trained model metadata & versions
│       │
│       ├── services/               # Business logic layer
│       │   ├── __init__.py
│       │   ├── prediction.py       # Orchestrates gate → specialist → meta-learner → calibration
│       │   ├── batch_processor.py  # Async batch prediction processing
│       │   ├── explainer.py        # SHAP explanation generator
│       │   ├── usage_tracker.py    # Usage metering and quota enforcement
│       │   ├── billing.py          # Pay-as-you-go billing logic
│       │   └── feedback_queue.py   # Human review queue management
│       │
│       ├── ml/                     # ML model code — framework-agnostic interfaces
│       │   ├── __init__.py
│       │   ├── gate.py             # TierGate classifier (blue_chip/mid_tier/emerging)
│       │   ├── specialists/        # Per-tier specialist models
│       │   │   ├── __init__.py
│       │   │   ├── blue_chip.py    # XGBoost + LightGBM + CatBoost stacking ensemble
│       │   │   ├── mid_tier.py     # CatBoost regressor
│       │   │   └── emerging.py     # BayesianRidge with wide intervals
│       │   ├── meta_learner.py     # Stacking meta-learner (Ridge)
│       │   ├── calibration.py      # MAPIE conformal prediction wrapper
│       │   ├── registry.py         # Model loading, versioning, hot-swap
│       │   └── protocols.py        # Protocol/ABC for specialist interface
│       │
│       ├── features/               # Feature engineering pipeline
│       │   ├── __init__.py
│       │   ├── tabular.py          # 30+ tabular features from Lee et al.
│       │   ├── llm_expert.py       # LLM synthetic expert estimates (Lever 1)
│       │   ├── llm_qualitative.py  # LLM-derived qualitative scores (Lever 5)
│       │   ├── graph_embed.py      # Node2Vec graph embeddings (Lever 4)
│       │   ├── temporal.py         # Prophet time-series features (Lever 6)
│       │   ├── macro.py            # Macro indicators (FX, KOSPI, luxury index)
│       │   └── pipeline.py         # Feature pipeline orchestrator
│       │
│       ├── llm/                    # Multi-provider LLM abstraction
│       │   ├── __init__.py
│       │   ├── base.py             # LLMProvider protocol
│       │   ├── anthropic.py        # Claude adapter (AsyncAnthropic)
│       │   ├── openai.py           # GPT adapter (AsyncOpenAI)
│       │   ├── google.py           # Gemini adapter
│       │   └── ensemble.py         # Multi-provider median aggregator
│       │
│       ├── core/                   # Cross-cutting concerns
│       │   ├── __init__.py
│       │   ├── logging.py          # Structured JSON logging (structlog)
│       │   ├── exceptions.py       # Custom exception hierarchy
│       │   ├── security.py         # API key hashing, JWT utilities
│       │   ├── rate_limit.py       # Tier-based rate limiting
│       │   └── constants.py        # Application-wide constants
│       │
│       └── db/                     # Database layer
│           ├── __init__.py
│           ├── session.py          # AsyncSession factory, engine setup
│           └── repositories/       # Data access layer
│               ├── __init__.py
│               ├── api_key_repo.py
│               ├── usage_repo.py
│               ├── prediction_repo.py
│               └── feedback_repo.py
│
├── training/                       # Offline training scripts (NOT served by API)
│   ├── __init__.py
│   ├── train_gate.py               # Train the tier gate classifier
│   ├── train_specialists.py        # Train per-tier specialist models
│   ├── train_meta_learner.py       # Train stacking meta-learner
│   ├── calibrate.py                # Fit MAPIE conformal prediction
│   ├── evaluate.py                 # Backtest + stratified evaluation
│   ├── build_graph.py              # Build artist-gallery-auction graph
│   └── data/                       # Data ingestion scripts
│       ├── ingest_artnet.py
│       ├── ingest_seoul_auction.py
│       ├── ingest_k_auction.py
│       ├── ingest_kobis.py
│       └── schemas.py              # Raw data validation schemas
│
├── model_store/                    # Serialized trained models (gitignored)
│   └── .gitkeep
│
├── alembic/                        # Database migrations
│   ├── alembic.ini
│   ├── env.py
│   └── versions/
│
├── tests/
│   ├── conftest.py                 # Shared fixtures (async DB, test client, mock LLM)
│   ├── unit/
│   │   ├── test_gate.py
│   │   ├── test_specialists.py
│   │   ├── test_features.py
│   │   ├── test_calibration.py
│   │   ├── test_usage_tracker.py
│   │   └── test_schemas.py
│   ├── integration/
│   │   ├── test_predict_api.py
│   │   ├── test_batch_api.py
│   │   ├── test_auth_api.py
│   │   └── test_billing.py
│   └── factories/                  # Test data factories (factory_boy)
│       ├── __init__.py
│       ├── artwork.py
│       └── api_key.py
│
├── docs/                           # API documentation supplements
│   ├── api_guide.md                # Human-readable API usage guide
│   └── examples/                   # Request/response examples per endpoint
│       ├── predict.json
│       ├── batch.json
│       └── explain.json
│
├── pyproject.toml                  # All dependencies, ruff/mypy config
├── uv.lock                         # Lockfile (committed)
├── Dockerfile
└── scripts/
    ├── entrypoint.sh               # Container entrypoint (migrations + uvicorn)
    └── seed_dev_data.py            # Seed development database
```

### File Naming Rules
- Python files: `snake_case.py`
- One module per concern — no 500+ line files; split when a module exceeds ~300 lines
- Test files mirror source layout: `src/valq/ml/gate.py` → `tests/unit/test_gate.py`
- Never create `utils.py` or `helpers.py` grab-bags; name files after what they do

---

## 2. Docker & Container Conventions

### Service Definitions
- Three containers: `api` (FastAPI), `db` (PostgreSQL), `redis` (cache + rate limit backend)
- No frontend container — this is a backend-only API service
- Use multi-stage Docker builds: build stage (compile deps) → runtime stage (slim image)
- Pin base image versions: `python:3.13-slim`, `postgres:18`, `redis:7-alpine`
- Run as non-root user in production

### Docker Compose Structure
```yaml
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    env_file: .env
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    volumes:
      - ./model_store:/app/model_store:ro   # Mount trained models read-only
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  db:
    image: postgres:18
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]

volumes:
  pgdata:
```

### Key Rules
- `docker-compose.override.yml` for local development (bind mounts for hot-reload, debug ports)
- Health checks on every service — use `depends_on.condition: service_healthy`
- Named volumes for persistent data
- Environment variables via `.env` file, never hardcoded
- Trained models mounted as read-only volumes — never bake models into the Docker image
- Use `restart: unless-stopped` in production

---

## 3. Python Version & Tooling

- **Python 3.13** (latest stable; all target dependencies support it)
- **Package manager**: `uv` — pin exact versions, commit `uv.lock`
- **Linter/formatter**: `ruff` (replaces black, isort, flake8) — run after every edit
- **Type checking**: `mypy` with strict mode
- **Task runner**: `Makefile` for common commands

### pyproject.toml Configuration
```toml
[project]
name = "valq"
version = "0.1.0"
requires-python = ">=3.13"

[tool.ruff]
target-version = "py313"
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "W", "I", "N", "UP", "B", "A", "C4", "SIM", "TCH", "RUF"]

[tool.mypy]
python_version = "3.13"
strict = true
plugins = ["pydantic.mypy", "sqlalchemy.ext.mypy.plugin"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
```

---

## 4. FastAPI Backend Conventions

### App Initialization — Use Lifespan
```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    await init_db()
    await load_models()      # Load ML models into memory
    await init_redis()
    yield
    await close_db()
    await close_redis()

app = FastAPI(
    title="ValQ — Cultural Asset Valuation API",
    version="0.1.0",
    lifespan=lifespan,
    docs_url="/docs",
    redoc_url="/redoc",
)
```

### Dependency Injection — Always Use `Depends()`
```python
from fastapi import Depends, Security
from sqlalchemy.ext.asyncio import AsyncSession

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with async_session_factory() as session:
        yield session

async def get_api_key(
    api_key: str = Security(api_key_header),
    db: AsyncSession = Depends(get_db),
) -> APIKeyRecord:
    record = await api_key_repo.verify(db, api_key)
    if record is None:
        raise HTTPException(status_code=401, detail="Invalid API key")
    if record.is_expired:
        raise HTTPException(status_code=401, detail="API key expired")
    return record

async def check_quota(
    key: APIKeyRecord = Depends(get_api_key),
    db: AsyncSession = Depends(get_db),
) -> APIKeyRecord:
    usage = await usage_repo.get_current_period(db, key.id)
    if usage.count >= key.tier.request_limit:
        raise HTTPException(status_code=429, detail="Quota exceeded")
    return key
```

### Route Organization
- Group routes by domain in separate files under `api/`
- Aggregate all routers in `api/router.py` with prefixes and tags
- Always set `response_model` explicitly for type safety and documentation
- Use status codes from `fastapi.status` constants
- Routes are thin controllers: validate input, call service, return response

### Pydantic Models (Schemas)
- Separate `schemas/` (API contracts) from `models/` (ORM)
- Use `model_config = ConfigDict(from_attributes=True)` for ORM-to-schema conversion
- All request bodies must use Pydantic models — never accept raw dicts
- Use `Field()` with `description=` and `examples=` for auto-generated API docs
- Use `json_schema_extra` for endpoint-level request/response examples

```python
from pydantic import BaseModel, Field, ConfigDict

class PredictionRequest(BaseModel):
    asset_type: Literal["art", "film"] = Field(
        description="Type of cultural asset to value"
    )
    artist_name: str = Field(description="Artist or director name")
    title: str = Field(description="Artwork title or film title")
    year: int = Field(ge=1900, le=2030, description="Year of creation")
    medium: str | None = Field(default=None, description="Medium (for art)")
    width_cm: float | None = Field(default=None, ge=0)
    height_cm: float | None = Field(default=None, ge=0)
    auction_house: str | None = Field(default=None)

    model_config = ConfigDict(
        json_schema_extra={
            "examples": [
                {
                    "asset_type": "art",
                    "artist_name": "Lee Ufan",
                    "title": "From Point No. 780132",
                    "year": 1978,
                    "medium": "Oil on canvas",
                    "width_cm": 130.0,
                    "height_cm": 162.0,
                    "auction_house": "Seoul Auction",
                }
            ]
        }
    )

class PredictionResponse(BaseModel):
    prediction_id: str = Field(description="Unique prediction identifier")
    tier: Literal["blue_chip", "mid_tier", "emerging"]
    point_estimate_usd: float
    confidence_interval: ConfidenceInterval
    model_version: str
    created_at: datetime

    model_config = ConfigDict(from_attributes=True)
```

### Async Everywhere
- All I/O operations must be async (database, HTTP calls, file operations)
- Use `httpx.AsyncClient` for outbound HTTP (LLM APIs, external data sources)
- Use `asyncpg` driver via SQLAlchemy async engine
- Never use synchronous `requests` or `psycopg2` in async routes
- For CPU-bound ML inference, use `asyncio.to_thread()` to avoid blocking the event loop

```python
async def predict(request: PredictionRequest) -> PredictionResponse:
    features = await build_features(request)
    result = await asyncio.to_thread(model_registry.predict, features)
    return PredictionResponse(**result)
```

---

## 5. Database — PostgreSQL

### SQLAlchemy Async Setup
- Use SQLAlchemy 2.0+ async style with `AsyncSession`
- Define all models using `DeclarativeBase` (not legacy `declarative_base()`)
- Use `Mapped[type]` annotations for all columns

```python
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from sqlalchemy import func
from datetime import datetime

class Base(DeclarativeBase):
    pass

class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(
        server_default=func.now(), onupdate=func.now()
    )

class UsageLog(TimestampMixin, Base):
    __tablename__ = "usage_logs"
    id: Mapped[int] = mapped_column(primary_key=True)
    api_key_id: Mapped[int] = mapped_column(ForeignKey("api_keys.id"), index=True)
    endpoint: Mapped[str]
    tokens_used: Mapped[int] = mapped_column(default=0)
    latency_ms: Mapped[int]
    status_code: Mapped[int]
    cost_usd: Mapped[float] = mapped_column(default=0.0)
```

### Alembic Migrations
- Every schema change goes through Alembic — never modify tables manually
- Auto-generate migrations: `alembic revision --autogenerate -m "description"`
- Review generated migrations before applying — autogenerate is not perfect
- Include both `upgrade()` and `downgrade()` — every migration must be reversible
- Run migrations on container startup via entrypoint script

### Repository Pattern
- All database queries live in `db/repositories/` — never query directly in routes or services
- Repositories accept an `AsyncSession` parameter (injected via DI)
- Return domain objects or Pydantic models, not raw Row objects

### PostgreSQL Best Practices
- Index all foreign keys and frequently filtered columns
- Use composite indexes for usage queries (`api_key_id`, `created_at`)
- Partition `usage_logs` and `prediction_logs` by month once they exceed ~10M rows
- Use `EXPLAIN ANALYZE` to verify query plans before deploying
- Connection pooling: set `pool_size=10`, `max_overflow=20` on the async engine

---

## 6. ML Model Architecture

### Model Protocol
All specialist models implement a common protocol:

```python
from typing import Protocol, runtime_checkable
import numpy as np
from numpy.typing import NDArray

@runtime_checkable
class SpecialistModel(Protocol):
    def predict(self, X: NDArray[np.float64]) -> NDArray[np.float64]: ...
    def predict_with_uncertainty(
        self, X: NDArray[np.float64], alpha: float = 0.1
    ) -> tuple[NDArray[np.float64], NDArray[np.float64], NDArray[np.float64]]: ...
    @property
    def version(self) -> str: ...
```

### Model Registry
- Trained models serialized to `model_store/` using `joblib`
- Model registry tracks versions in PostgreSQL (`model_registry` table)
- Models loaded into memory at startup via lifespan
- Support hot-swap: new model version loaded without restart via admin endpoint
- Never pickle raw Python objects — use `joblib` or framework-native serialization (XGBoost `.json`, LightGBM `.txt`)

### Training vs. Serving Separation
- Training code lives in `training/` — completely separate from API serving code
- Training scripts write to `model_store/` and update the model registry
- API code only reads from `model_store/` — never imports training-only dependencies in API code
- CI pipeline: train → evaluate → register → deploy (blue-green model swap)

### Inference Performance
- Wrap CPU-bound `model.predict()` calls in `asyncio.to_thread()`
- Batch predictions when possible — XGBoost/LightGBM are vectorized
- Cache feature computations that are shared across requests (graph embeddings, macro indicators)
- Set inference timeout: 30s per single prediction, 300s per batch

---

## 7. Feature Engineering Pipeline

### Pipeline Architecture
```python
class FeaturePipeline:
    async def build(self, request: PredictionRequest) -> NDArray[np.float64]:
        tabular, llm_expert, llm_qual, graph, temporal, macro = await asyncio.gather(
            self.tabular_builder.build(request),
            self.llm_expert_builder.build(request),
            self.llm_qual_builder.build(request),
            self.graph_builder.build(request),
            self.temporal_builder.build(request),
            self.macro_builder.build(request),
        )
        return np.concatenate([tabular, llm_expert, llm_qual, graph, temporal, macro])
```

### Feature Builder Rules
- Each feature builder is a separate module in `features/`
- All builders implement an `async def build(request) -> NDArray` interface
- Builders that call external APIs (LLM, macro data) must have timeouts and fallbacks
- Cache expensive features (graph embeddings, macro indicators) in Redis with TTL
- Log feature computation latency for monitoring
- Feature values must be deterministic for the same input (except LLM features — cache those)

### LLM Feature Integration
- Never call LLM APIs from the hot path without caching
- Cache LLM responses keyed by a hash of the input parameters
- Use median of multi-provider estimates (Claude, GPT, Gemini) for robustness
- Set per-request LLM cost budget — fall back to cached/default if budget exceeded

---

## 8. Multi-Provider LLM Abstraction

### Provider Protocol
```python
from typing import Protocol

class LLMProvider(Protocol):
    async def estimate(self, artwork: dict, artist_profile: dict) -> dict:
        """Return {low_usd, mid_usd, high_usd, rationale}."""
        ...

    async def extract_qualitative(self, bio: str, description: str) -> dict:
        """Return structured qualitative features."""
        ...
```

### Implementation Rules
- Each provider in its own module: `llm/anthropic.py`, `llm/openai.py`, `llm/google.py`
- Use async clients: `AsyncAnthropic`, `AsyncOpenAI`, `google.generativeai` (async)
- Set explicit timeouts: 60s for estimates, 30s for qualitative extraction
- Use the cheapest sufficient model for each task
- Handle provider-specific errors and map to common exception types

### Multi-Provider Ensemble
```python
class LLMEnsemble:
    def __init__(self, providers: list[LLMProvider]):
        self.providers = providers

    async def estimate(self, artwork: dict, artist_profile: dict) -> dict:
        results = await asyncio.gather(
            *[p.estimate(artwork, artist_profile) for p in self.providers],
            return_exceptions=True,
        )
        valid = [r for r in results if not isinstance(r, Exception)]
        if not valid:
            raise AllProvidersFailedError()
        mid_values = sorted(r["mid_usd"] for r in valid)
        median_idx = len(mid_values) // 2
        return valid[mid_values.index(mid_values[median_idx])]
```

---

## 9. API Authentication & Authorization

### API Key Authentication (Primary)
- API keys are the primary auth mechanism for B2B partners
- Hash API keys with SHA-256 before storing — never store plaintext
- Generate keys as `valq_<tier>_<random_32_hex>` for easy identification
- Key tiers: `free` (100 req/month), `standard` (10k req/month), `enterprise` (unlimited)

### Rate Limiting
- Use Redis-backed sliding window rate limiter
- Rate limits per API key, not per IP
- Return `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` headers
- Return `429 Too Many Requests` with `Retry-After` header when exceeded

### Usage Metering
- Log every API call to `usage_logs` table: endpoint, tokens used, latency, cost
- Calculate cost per request based on: LLM tokens consumed + compute time
- Expose usage dashboard via `/usage/summary` endpoint
- Monthly billing aggregation: sum of per-request costs

---

## 10. API Documentation

### OpenAPI/Swagger
- FastAPI auto-generates OpenAPI docs — accessible at `/docs` and `/redoc`
- Add descriptions to every route via docstrings or `summary=` / `description=` parameters
- Add examples to all Pydantic schemas using `json_schema_extra`
- Group endpoints with tags: `predictions`, `batch`, `explanations`, `auth`, `usage`, `admin`
- Disable `/docs` and `/redoc` in production via environment flag (serve static OpenAPI JSON instead)

### Response Envelope
- All success responses: `{"data": ..., "meta": {"request_id": str, "latency_ms": int}}`
- All error responses: `{"error": {"code": str, "message": str, "details": dict | null}}`
- Paginated responses: `{"data": [...], "meta": {...}, "pagination": {"total": int, "page": int, "page_size": int}}`

```python
from pydantic import BaseModel
from pydantic.generics import GenericModel
from typing import TypeVar, Generic

T = TypeVar("T")

class Meta(BaseModel):
    request_id: str
    latency_ms: int

class APIResponse(BaseModel, Generic[T]):
    data: T
    meta: Meta

class ErrorDetail(BaseModel):
    code: str
    message: str
    details: dict | None = None

class APIError(BaseModel):
    error: ErrorDetail
```

### Documentation Deliverables
- Auto-generated OpenAPI 3.1 JSON/YAML at `/openapi.json`
- Human-readable API guide in `docs/api_guide.md`
- Per-endpoint request/response examples in `docs/examples/`
- SDK-ready: OpenAPI spec must be valid for client generation (openapi-generator, Fern, etc.)
- Versioning: API version in URL prefix (`/v1/predict`) — never break existing endpoints

---

## 11. Error Handling

### Exception Hierarchy
```python
class ValQError(Exception):
    def __init__(self, message: str, status_code: int = 500, code: str = "INTERNAL_ERROR"):
        self.message = message
        self.status_code = status_code
        self.code = code

class NotFoundError(ValQError):
    def __init__(self, resource: str, resource_id: str | int):
        super().__init__(f"{resource} {resource_id} not found", 404, "NOT_FOUND")

class QuotaExceededError(ValQError):
    def __init__(self, limit: int, reset_at: datetime):
        super().__init__(
            f"Monthly quota of {limit} requests exceeded",
            429,
            "QUOTA_EXCEEDED",
        )
        self.reset_at = reset_at

class ModelNotReadyError(ValQError):
    def __init__(self):
        super().__init__("Model is loading, try again shortly", 503, "MODEL_NOT_READY")

class AllProvidersFailedError(ValQError):
    def __init__(self):
        super().__init__("All LLM providers failed", 503, "LLM_UNAVAILABLE")

class InsufficientDataError(ValQError):
    def __init__(self, artist: str):
        super().__init__(
            f"Insufficient comparable data for {artist}", 422, "INSUFFICIENT_DATA"
        )
```

### Global Handler
```python
@app.exception_handler(ValQError)
async def valq_error_handler(request: Request, exc: ValQError):
    return JSONResponse(
        status_code=exc.status_code,
        content={"error": {"code": exc.code, "message": exc.message, "details": None}},
    )
```

### Rules
- Never silently ignore errors — always log with context
- Chain exceptions with `from exc` in all except blocks that re-raise
- Capture `as exc` in every except block for logging
- Never use bare `except:` — always specify the exception type
- Map LLM provider errors to `ValQError` subtypes at the adapter boundary

---

## 12. Testing

### Backend Testing
- **Framework**: `pytest` + `pytest-asyncio` (asyncio_mode = "auto")
- **Database**: Use a separate test PostgreSQL database (via Docker Compose `test` profile)
- **Fixtures**: Shared in `tests/conftest.py` — async DB session, test client, mock LLM providers
- **Factories**: Use `factory_boy` for generating test data
- **Coverage target**: 80%+ for services and ML modules, 70%+ overall

### Test Fixture Pattern
```python
@pytest_asyncio.fixture
async def db_session():
    async with test_engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    async with async_test_session() as session:
        yield session
    async with test_engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)

@pytest_asyncio.fixture
async def client(db_session):
    app.dependency_overrides[get_db] = lambda: db_session
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
        yield c

@pytest.fixture
def mock_model_registry(monkeypatch):
    """Replace real ML models with deterministic mocks for API tests."""
    mock = MockModelRegistry()
    monkeypatch.setattr("valq.dependencies.model_registry", mock)
    return mock
```

### ML Model Testing
- Unit test each specialist model independently with known inputs/outputs
- Test the gate classifier with examples from each tier
- Test conformal prediction coverage on a held-out calibration set
- Integration test: full predict pipeline end-to-end with test database
- Never mock ML models in integration tests — use real models trained on test data

### LLM Testing
- Mock LLM providers in unit and API tests — never call real APIs in tests
- Use recorded responses (cassettes) for integration tests with LLM providers
- Test provider failover: mock one provider failing, verify ensemble degrades gracefully
- Test cost tracking: verify usage logs record correct token counts

---

## 13. Configuration & Environment Variables

### Required Environment Variables
```bash
# .env.example
# Database
POSTGRES_HOST=db
POSTGRES_PORT=5432
POSTGRES_USER=valq
POSTGRES_PASSWORD=           # Set in .env, never commit
POSTGRES_DB=valq

# Redis
REDIS_URL=redis://redis:6379/0

# LLM APIs
ANTHROPIC_API_KEY=           # Set in .env, never commit
OPENAI_API_KEY=              # Set in .env, never commit
GOOGLE_API_KEY=              # Set in .env, never commit

# API Security
API_KEY_SALT=                # Set in .env, never commit

# Model Store
MODEL_STORE_PATH=/app/model_store

# Environment
ENVIRONMENT=development      # development | staging | production
LOG_LEVEL=INFO
```

### Backend Configuration via pydantic-settings
```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    postgres_host: str = "db"
    postgres_port: int = 5432
    postgres_user: str
    postgres_password: str
    postgres_db: str
    redis_url: str = "redis://redis:6379/0"
    anthropic_api_key: str
    openai_api_key: str
    google_api_key: str
    api_key_salt: str
    model_store_path: str = "/app/model_store"
    environment: str = "development"
    log_level: str = "INFO"

    @property
    def database_url(self) -> str:
        return (
            f"postgresql+asyncpg://{self.postgres_user}:{self.postgres_password}"
            f"@{self.postgres_host}:{self.postgres_port}/{self.postgres_db}"
        )

    model_config = SettingsConfigDict(env_file=".env")
```

---

## 14. Security Considerations

### API Security
- Enable CORS with explicit allowed origins — never use `allow_origins=["*"]` in production
- Rate limit all endpoints (Redis-backed sliding window)
- Validate all path/query parameters with Pydantic types
- API keys transmitted via `X-API-Key` header — never in query strings or request body
- TLS required in production (terminate at load balancer or Nginx)

### ML-Specific Security
- Sanitize all input before passing to LLM prompts (prompt injection prevention)
- Validate prediction inputs against expected ranges — reject obviously malicious payloads
- Log all predictions for audit trail
- Never expose internal model parameters or weights via the API
- Rate limit explain/SHAP endpoints separately (they are compute-expensive)

### Secret Management
- Never hardcode secrets — use environment variables
- Provide `.env.example` template with empty values
- In production: use a secrets manager (AWS Secrets Manager, HashiCorp Vault)
- API keys hashed with SHA-256 + salt before database storage
- Rotate API key salt periodically — requires re-hashing all active keys

---

## 15. Performance Patterns

### API Performance
- Connection pooling for PostgreSQL (`pool_size=10`, `max_overflow=20`) and Redis
- Cache expensive computations in Redis: graph embeddings (TTL 24h), macro indicators (TTL 1h), LLM responses (TTL 7d)
- Paginate all list endpoints — never return unbounded result sets
- Use database indexes on all foreign keys and frequently queried columns
- Set response timeout middleware: 30s for single predictions, 300s for batch

### ML Inference Performance
- Load models into memory at startup — never read from disk per-request
- Use `asyncio.to_thread()` for CPU-bound model inference
- Batch requests when possible — gradient boosting models are vectorized
- Pre-compute and cache feature values that don't change per-request (graph embeddings, macro)
- Monitor P50/P95/P99 inference latency per tier

### Database Performance
- Composite index on `(api_key_id, created_at)` for usage queries
- Partition `usage_logs` by month for large-scale deployments
- Use `EXPLAIN ANALYZE` to verify query plans
- Implement connection pooling via PgBouncer in production (optional container)

---

## 16. Logging & Observability

### Structured Logging
- Use `structlog` for JSON-formatted logs
- Include `request_id`, `api_key_id`, `endpoint`, `tier` fields in every log entry
- Log LLM API latency and token usage for cost monitoring
- Log ML inference latency per tier for performance monitoring
- Use log levels consistently: DEBUG for dev, INFO for request lifecycle, ERROR for failures

### Health Checks
- `/health` returns service status + dependency checks (DB, Redis, model readiness)
- `/health/ready` returns whether ML models are loaded and ready for inference
- Docker health checks on every container

### Metrics to Track
- Requests per second by endpoint and tier
- P50/P95/P99 latency by endpoint
- LLM token usage and cost per provider
- Model prediction distribution (detect drift)
- Error rate by type (4xx vs 5xx)
- Quota utilization per API key

---

## 17. Build & Deployment

### CI Pipeline (GitHub Actions recommended)
1. **Lint & Type Check**: `ruff check .`, `ruff format --check .`, `mypy src/`
2. **Test**: `pytest --cov=valq --cov-fail-under=70`
3. **Build**: `docker compose build`
4. **Push**: Push image to container registry

### Production Deployment
- Run Alembic migrations before starting the API: `alembic upgrade head`
- Use Nginx or cloud load balancer for TLS termination
- Enable gzip compression for API responses
- Model deployment: upload new model to `model_store/`, call admin endpoint to hot-swap
- Blue-green deployment: new model version runs alongside old, switched via feature flag

### Dockerfile Pattern
```dockerfile
# Build stage
FROM python:3.13-slim AS builder
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN pip install uv && uv sync --frozen --no-dev

# Runtime stage
FROM python:3.13-slim
WORKDIR /app
RUN useradd --create-home appuser
COPY --from=builder /app/.venv /app/.venv
COPY src/ ./src/
COPY alembic/ ./alembic/
COPY alembic/alembic.ini ./
COPY scripts/entrypoint.sh ./
ENV PATH="/app/.venv/bin:$PATH"
USER appuser
ENTRYPOINT ["./entrypoint.sh"]
CMD ["uvicorn", "valq.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 18. .gitignore Essentials

```gitignore
# Python
__pycache__/
*.py[cod]
*.egg-info/
dist/
.venv/

# Environment
.env
!.env.example

# ML artifacts
model_store/*.joblib
model_store/*.json
model_store/*.txt
!model_store/.gitkeep

# Database
*.db
*.db-wal
*.db-shm

# IDE
.idea/
.vscode/
*.swp

# Testing
.coverage
htmlcov/
.pytest_cache/
.mypy_cache/

# OS
.DS_Store
Thumbs.db

# Docker
docker-compose.override.yml

# Logs
logs/
*.log
```

---

## 19. Version Summary

| Technology | Version | Notes |
|---|---|---|
| Python | 3.13 | Latest stable; all deps support it |
| FastAPI | 0.136+ | Latest stable |
| SQLAlchemy | 2.0.49 | Async-first with `Mapped` annotations |
| Alembic | 1.14+ | Migration management |
| Pydantic | 2.13+ | V2 with `model_config` |
| pydantic-settings | 2.8+ | Environment-based configuration |
| PostgreSQL | 18 | Latest stable |
| Redis | 7 | Rate limiting + cache |
| XGBoost | 3.2 | Latest stable |
| LightGBM | 4.6 | Latest stable |
| CatBoost | 1.2.10 | Latest stable |
| scikit-learn | 1.8 | Latest stable (requires Python >=3.11) |
| MAPIE | 1.3 | Conformal prediction |
| Prophet | 1.3 | Time-series decomposition |
| node2vec | 0.5 | Graph embeddings |
| NetworkX | 3.4+ | Graph construction |
| SHAP | 0.51 | Model interpretability |
| Anthropic SDK | 0.102+ | Claude API (AsyncAnthropic) |
| OpenAI SDK | 1.80+ | GPT API (AsyncOpenAI) |
| google-generativeai | 0.8+ | Gemini API |
| pandas | 2.2+ | Data manipulation |
| NumPy | 2.2+ | Numerical computation |
| httpx | 0.28+ | Async HTTP client |
| structlog | 24.4+ | Structured JSON logging |
| joblib | 1.4+ | Model serialization |
| ruff | 0.11+ | Linter/formatter |
| mypy | 1.15+ | Type checking |
| pytest | 8.3+ | Testing framework |
| pytest-asyncio | 0.25+ | Async test support |
| factory-boy | 3.3+ | Test data factories |
| Docker Compose | 2.x | Container orchestration |
| uv | 0.7+ | Package manager |

---

## 20. Anti-Patterns to Avoid

- **Never call LLM APIs synchronously** — always async with timeout
- **Never load ML models per-request** — load at startup, serve from memory
- **Never expose model internals** (weights, architecture details) via API
- **Never store API keys in plaintext** — always hash with salt
- **Never return unbounded result sets** — paginate everything
- **Never inline SQL** — use SQLAlchemy ORM or repository layer
- **Never mix training code with serving code** — keep `training/` separate from `src/valq/`
- **Never bake trained models into Docker images** — mount as volumes
- **Never use `eval()` or `exec()` on user input**
- **Never skip exception chaining** — always use `from exc`
- **Never use bare `except:`** — always specify the exception type with `as exc`
- **Never commit `.env` files** — only `.env.example` with empty values
- **Never use `requests` in async code** — use `httpx.AsyncClient`
- **Never run formatter only at the end** — run `ruff format .` after every edit

---

**Version**: v1.0.0
**Last updated**: 2026-05-14
