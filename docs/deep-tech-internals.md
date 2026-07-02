# DB-Hub — Deep Technical Internals

A complete breakdown of every technology, library, API, architectural pattern, and engineering decision that went into building DB-Hub — from the Python runtime up through Kubernetes.

---

## Python Libraries

### FastAPI
The web framework powering the entire backend. Built on top of **Starlette** (HTTP handling) and **Pydantic** (data validation). Chosen because it auto-generates Swagger/OpenAPI docs at `/docs`, supports async endpoints natively, and enforces request/response validation at the type level. Every route — `databases.py`, `auth.py`, `health.py` — is a FastAPI async endpoint decorated with `@router.get()` or `@router.post()`.

Key patterns used:
- `APIRouter` for modular route grouping
- `Depends()` for dependency injection (auth, DB connections)
- `BackgroundTasks` for fire-and-forget async operations
- `HTTPException` with structured error bodies
- `ORJSONResponse` for high-throughput serialization

### Uvicorn
The **ASGI server** that actually runs FastAPI. Handles incoming HTTP connections and passes them to the FastAPI app via the ASGI interface. Deployed with `--workers 2` in production — two separate Python processes handle requests in parallel, giving true CPU-level concurrency independent of Python's GIL.

ASGI (Asynchronous Server Gateway Interface) is the async successor to WSGI. It allows a single Python process to handle thousands of concurrent connections via an event loop instead of spawning a thread per request.

### Pydantic v2
Data validation and serialization layer. Every response model — `DatabaseRow`, `StatsResponse`, `DecomRequestRow` — is a `BaseModel` subclass. Pydantic v2 uses Rust under the hood (via `pydantic-core`) making it 5-50x faster than v1.

Key behaviors:
- **Type coercion**: if an int field receives `"42"`, Pydantic converts it automatically
- **Strict mode**: explicitly disabled coercion where data integrity matters
- **`model_copy(update={...})`**: creates immutable copies of cached objects (critical for surgical cache invalidation — mutating a shared cached object would corrupt in-flight responses)
- **`pydantic-settings`**: loads environment variables into a typed `Settings` class with field aliases, default values, and validators

### python-dotenv
Loads `.env` files into `os.environ` before the app starts. Config loads three files in priority order:

```
dbcred.env → dbhub.env → .env
```

Loaded with `override=False` (later files don't overwrite earlier ones) and `interpolate=False` (so `$` characters in passwords aren't expanded as shell variables — a subtle but critical flag that prevents credential corruption).

### mysql-connector-python
MySQL client library for connecting to **DBInfo Manager** — NVIDIA's internal database inventory system. Implemented as a connection pool (`MySQLConnectionPool`) with:

- **Pool size**: 30 connections
- **Semaphore gate**: `threading.Semaphore(30)` wraps every pool acquisition — new requests block and wait up to 10 seconds rather than crashing with `PoolError`
- **Parameterized queries**: all SQL uses `%s` placeholders, never f-strings — prevents SQL injection
- **Context manager pattern** (`_get_mysql_conn()`): guarantees `conn.close()` is called even if the query raises an exception

### datadog-api-client
Official Datadog Python SDK. Used the **V2 Metrics Scalar API** (`MetricsApi`, `ScalarFormulaQueryRequest`) to fetch session count metrics across 122K+ databases.

Why Scalar over Timeseries:
- Timeseries returns thousands of data points per metric per database over 30 days
- Scalar returns **one aggregated value per group** (e.g., max sessions over 30 days)
- For 122K databases × multiple metrics, scalar is orders of magnitude cheaper in bandwidth and parse time

Queries issued: `avg:postgresql.connections{*}`, `avg:mysql.performance.com_select{*}`, grouped by `host` and `database_name` tags.

### orjson
A JSON serializer written in **Rust**, used via FastAPI's `ORJSONResponse`. 2-10x faster than Python's built-in `json` module for large payloads. Critical for the `/v1/databases` endpoint which serializes 50K+ database rows on every cache miss.

Key differences from stdlib `json`:
- Serializes `datetime` objects natively (no need for `.isoformat()`)
- Handles `UUID`, `numpy` types out of the box
- Non-configurable strict mode (no circular reference support — not needed here)

### openpyxl
Reads Excel files. Used by `datadog_sessions.py` to load `cluster_host_map.xlsx` — a mapping from cluster names to hostnames for Datadog tag matching. The Excel file was the source of truth for cluster topology, maintained by the infra team.

### sqlite3 (stdlib)
Python's built-in SQLite library, used for **local state persistence**: decom requests, contact logs, and monthly utilization snapshots. Not used for inventory (that comes from DBInfo MySQL) — only for mutable application state that needs to survive pod restarts.

Configured with:
- **WAL journal mode** (`PRAGMA journal_mode=WAL`): allows concurrent readers while a writer is active — critical on EFS-backed network storage
- **30-second busy timeout** (`PRAGMA busy_timeout=30000`): retries instead of immediately failing on lock contention
- **`RLock` (reentrant lock)**: thread-safe access from FastAPI's thread pool executor

---

## APIs & External Integrations

### Datadog V2 Scalar API
Fetches database session count metrics. The query engine groups metrics by `host` and `database_name` Datadog tags, returning the **max value over a 30-day rolling window**. This classifies databases as:

- **Active**: session count > 0 in last 30 days
- **Stale**: session count = 0 for entire 30-day window
- **No Telemetry**: not monitored by Datadog at all

Results are cached in-memory for 300 seconds with stale-while-revalidate to handle Datadog API latency spikes.

### Helios V2 userInfo API
NVIDIA's internal employee directory API. Endpoint: `GET /api/v2/reports/userInfo?list[]=email`

Returns per-employee:
- `org3` manager name (for escalation chain)
- Full manager chain (for CC on escalation emails)
- `isManager` flag (used to detect if a DB owner has direct reports — affects escalation path)
- Direct reports list
- First name (used for personalized email greetings)

Batched 50 emails per request to stay within rate limits. Results cached per-sprint-cycle to avoid hammering the API during bulk operations.

### ServiceNow Catalog API
Creates decommission tickets via:
```
POST /api/sn_sc/servicecatalog/items/{catalog_sys_id}/order_now
```

This creates a `Request → RITM → SCTask` chain in ServiceNow — the standard ITSM approval workflow. Additional integrations:

- **Ticket status polling**: `GET /api/now/table/sc_req_item/{sys_id}` — polled every 15 minutes by the background sync loop
- **User sys_id resolution**: `GET /api/now/table/sys_user?email={email}` — converts email addresses to ServiceNow internal user IDs
- **Deep link generation**: `urllib.parse.urlencode` builds ServiceNow URLs for the UI's "View Ticket" buttons
- **Auth**: `base64.b64encode(f"{user}:{password}")` for Basic Auth header

### DBInfo MySQL (Read-Only)
NVIDIA's internal database catalog. Queried for: schema names, owner emails, host/cluster mapping, environments (dev/stage/prod), DB types, and current statuses. Connection uses a pooled MySQL client with semaphore backpressure — the pool is read-only by design, preventing accidental writes to the source of truth.

### SMTP (Exchange)
Sends escalation emails via Python's `smtplib`. Uses `STARTTLS` on port 587 for encrypted transport. Email structure:
- `MIMEMultipart("alternative")`: sends both HTML and plain-text versions
- HTML version: NVIDIA-branded template with personalized greeting from Helios first-name lookup
- Recipients: DB owner (To), Org3 manager (CC), skip-level manager (CC on second escalation)

---

## Frontend Technologies

### React 18
Component-based UI. Built as a single-page application (SPA) using functional components exclusively. Key hooks used:

- `useState`: local component state (filters, selected rows, modal visibility)
- `useCallback`: memoized event handlers to prevent unnecessary re-renders in 50K-row tables
- `useEffect`: data fetching on mount and filter change
- `ErrorBoundary` (class component): React requires class components for error boundaries — catches render-time JS errors and shows a graceful fallback instead of a white screen

### TypeScript 5.6
Every component, API call, and data model has TypeScript interfaces. Examples:

```typescript
interface DatabaseRow {
  schema_name: string;
  host: string;
  cluster: string;
  owner_email: string | null;
  session_count: number;
  classification: "Active" | "Stale" | "No Telemetry";
}
```

Catches bugs at compile time — a typo like `row.sesion_count` fails the build rather than silently returning `undefined` in production.

### Vite 5
Build tool and dev server. Hot Module Replacement (HMR) in under 100ms — significantly faster than Webpack's full-bundle rebuild approach. In dev mode, proxies `/v1/` requests to the FastAPI backend on port 8000. Production build outputs optimized static files with content-hash filenames for cache busting.

### Custom CSS (~1000 lines)
No Tailwind, no Bootstrap — hand-written CSS with CSS custom properties:

```css
--nv-green: #76b900;
--nv-dark: #1a1a1a;
--surface: #242424;
```

Covers: NVIDIA green branding, responsive table styles, KPI card grid, modal overlays, toast notifications, loading skeletons. Custom CSS was chosen for full control over NVIDIA brand compliance.

### nginx 1.27
Serves the built React SPA in production. Key configuration:

```nginx
try_files $uri /index.html;  # SPA routing — all paths return index.html
```

Proxies `/v1/` and `/healthz` to the backend Kubernetes service. Custom 502 error page with auto-refresh JavaScript handles cold-start pod initialization: *"DB-Hub is starting up — refreshing in 10 seconds."*

---

## Architecture Patterns & Engineering Decisions

### Stale-While-Revalidate Caching
When the 600-second inventory cache expires, the system serves the **old (stale) data** while rebuilding in the background. This prevents the "cold start stampede" where hundreds of concurrent requests each trigger a separate full rebuild of the 50K-row dataset.

```
Request arrives → cache expired?
  Yes → serve stale data immediately
         spawn background task: rebuild cache
         next request after rebuild: serve fresh data
  No  → serve cached data
```

Multiple TTL tiers:
- Inventory cache: 600s
- Stats cache: 300s
- Page cache: 60s
- Facets cache: 600s

### Semaphore-Gated Connection Pool
MySQL pool capped at 30 connections with a `threading.Semaphore(30)`. When all connections are in use:

```python
acquired = semaphore.acquire(timeout=10)
if not acquired:
    raise HTTPException(503, "DB pool exhausted — try again shortly")
```

This provides **backpressure**: request bursts queue and wait rather than crash immediately. The 10-second timeout gives in-flight queries time to complete before rejecting new ones.

### Soft-Delete Pattern
Decom requests with ServiceNow tickets are **never hard-deleted**. Instead:

```sql
UPDATE decom_requests
SET deleted_at = CURRENT_TIMESTAMP, delete_reason = ?
WHERE id = ?
```

Queries filter with `WHERE deleted_at IS NULL OR deleted_at = ''`. This preserves a complete audit trail — every action ever taken on every database is recoverable for compliance reviews.

### Surgical Cache Invalidation
After a batch-decom action on N databases, instead of invalidating the entire 50K-row cache (which would trigger a full rebuild):

```python
for db_key in affected_keys:
    old_row = inventory_cache[db_key]
    inventory_cache[db_key] = old_row.model_copy(
        update={"status": "Decommission Requested"}
    )
```

`model_copy()` (Pydantic v2) creates a new object — the original cached object is never mutated, preventing race conditions where an in-flight response holds a reference to the old object while another thread updates it.

### Pure ASGI Middleware
Both `SSOHeaderBridge` and `RequestTimingMiddleware` are implemented as **raw ASGI callables** rather than Starlette's `BaseHTTPMiddleware`:

```python
class SSOHeaderBridge:
    def __init__(self, app):
        self.app = app

    async def __call__(self, scope, receive, send):
        if scope["type"] == "http":
            # extract X-Auth-Request-Email, inject X-User-Email
            ...
        await self.app(scope, receive, send)
```

`BaseHTTPMiddleware` creates an `asyncio.Task` per request — under high concurrency this was contributing to connection pool exhaustion. Pure ASGI eliminates the per-request task overhead entirely.

### SQLite WAL Mode + RLock
EFS (AWS Elastic File System) introduces network latency on every SQLite read/write. Mitigations:

- **WAL mode**: multiple readers can read while one writer writes — no full table lock
- **30s busy timeout**: SQLite retries automatically on lock contention rather than raising immediately
- **`threading.RLock`** (reentrant): FastAPI's thread pool can re-enter the lock from the same thread without deadlocking
- **Connection per-operation**: no persistent connection — open, operate, close — prevents stale connection state across EFS reconnects

### Runtime Corruption Recovery
All 14 SQLite public methods wrapped with `_with_corruption_retry()`:

```python
def _with_corruption_retry(func):
    def wrapper(*args, **kwargs):
        try:
            return func(*args, **kwargs)
        except sqlite3.DatabaseError as e:
            if "not a database" in str(e):
                _quarantine_corrupt_db()   # rename to .corrupt.{timestamp}
                _init_fresh_db()           # create new file, run schema migrations
                return func(*args, **kwargs)  # retry once
            raise
    return wrapper
```

Corrupt SQLite files on EFS are quarantined with a timestamp suffix for post-mortem analysis, and the app self-heals without a pod restart.

### Background Async Loop
`sync.py` runs a continuous `asyncio.create_task()` loop firing every 300 seconds. Each cycle:

1. Refresh Datadog session cache
2. Record monthly utilization snapshots (once per calendar month)
3. Check escalation timing — send Helios-personalized emails if thresholds crossed
4. Poll ServiceNow ticket status (every 15 min via counter)
5. Create daily SQLite backups to a timestamped file

Uses `asyncio.get_running_loop().run_in_executor(None, blocking_fn)` for CPU-bound tasks to avoid blocking the event loop.

### Exponential Backoff on SQLite Lock Contention
```python
for attempt in range(max_retries):
    try:
        return execute_query()
    except sqlite3.OperationalError as e:
        if "database is locked" in str(e):
            time.sleep(0.25 * (attempt + 1))  # 0.25s, 0.5s, 0.75s...
            continue
        raise
```

Linear backoff (not exponential) was chosen — the EFS lock window is short and bounded, so progressive linear delays resolved contention faster than an exponential curve in practice.

---

## Deployment & Infrastructure

### Docker
Two Dockerfiles with multi-stage builds:

**Backend** (`python:3.12-slim`):
- Non-root user `1001` — Kubernetes security policy compliance
- `pip install --no-cache-dir` — minimizes image size
- Health check endpoint `/healthz` verified at container startup

**Frontend** (multi-stage):
```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
RUN npm ci && npm run build

# Stage 2: Serve
FROM nginx:1.27-alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
```

Images pushed to GitLab Container Registry on every merge to `main`.

### Kubernetes (EKS on AWS)
Deployed via APE/NVFusion on the `sysdev-prd` cluster (AWS account `730335250402`).

| Component | Config |
|---|---|
| Backend replicas | 1 (Recreate strategy — SQLite single-writer constraint) |
| Frontend replicas | HPA 1–3 (scales on CPU) |
| Strategy | `Recreate` for backend — prevents two pods from writing SQLite simultaneously |
| Probes | `livenessProbe` on `/healthz`, `readinessProbe` waits for cache warm |

### Helm Charts
Deployed via APE's `sysdev-prd` chart. Values files define:
- Image tags (backend + frontend, separately versioned)
- CPU/memory resource limits and requests
- Environment variable injection (from Vault)
- Liveness/readiness probe configs

### ArgoCD (GitOps)
Watches the `ape-repo/projects/db-hub` repo's `dev` branch. Auto-syncs within 1–2 minutes of a push — no manual `kubectl apply` in production. The ArgoCD Application manifest defines sync policy, prune behavior, and self-heal settings.

### HashiCorp Vault
All secrets (API keys, DB passwords, tokens) stored at path:
```
app/db-hub/db-hub-backend  (namespace: it-dbhub)
```

Vault Agent Injector injects secrets as environment variables at pod startup — the application code reads from `os.environ`, never from files or hardcoded values. Secret rotation is handled at the Vault layer without redeploying the app.

### EFS (Elastic File System)
AWS-managed NFS mounted at `/app/data`. `ReadWriteMany` access mode — multiple pods can mount the volume simultaneously (though only one backend pod writes due to Recreate strategy). SQLite database files persist across pod restarts and node replacements.

Latency characteristics: 1–5ms per operation vs <1ms for local disk — the reason WAL mode and busy timeout are non-negotiable on this setup.

### OAuth2 Proxy / Azure AD SSO
Authentication handled at the **ingress level** — the app itself never sees unauthenticated requests:

1. Browser hits `db-hub.nvidia.com`
2. nginx ingress checks for valid session cookie
3. If missing → redirect to Azure AD login
4. After login → OAuth2 Proxy sets `X-Auth-Request-Email` header
5. `SSOHeaderBridge` middleware maps this to `X-User-Email` for the app

The app trusts `X-User-Email` completely — authorization (role checks, owner validation) happens inside the app, authentication is delegated entirely to Azure AD.

---

## Key Python Engineering Concepts Applied

| Concept | Implementation |
|---|---|
| **Context managers** | `_get_mysql_conn()` — guaranteed `conn.close()` via `__exit__` even on exception |
| **Thread safety** | `RLock` for SQLite, `Semaphore` for MySQL pool, `ThreadPoolExecutor` with 16 workers for blocking I/O |
| **Async/await** | FastAPI async endpoints, `asyncio.create_task` for background loop, `run_in_executor` for blocking calls |
| **Pydantic validation** | All response models are `BaseModel` subclasses; `model_copy()` for immutable cache updates |
| **LRU caching** | `@lru_cache(maxsize=None)` on `get_settings()` — Settings object constructed once per process |
| **Multiple TTL caches** | Inventory 600s, stats 300s, pages 60s, facets 600s — different freshness requirements per data type |
| **Exponential/linear backoff** | SQLite lock contention: `0.25 * (attempt + 1)` seconds per retry |
| **MIME multipart emails** | `MIMEMultipart("alternative")` with HTML + plain-text fallback |
| **URL encoding** | `urllib.parse.urlencode` for ServiceNow deep-link generation |
| **Base64 auth** | `base64.b64encode(f"{user}:{password}".encode())` for ServiceNow Basic Auth header construction |
| **Soft delete** | `deleted_at` + `delete_reason` columns — audit-safe deletion without data loss |
| **Corruption recovery** | Quarantine + reinitialize + retry pattern wrapping all SQLite operations |

---

## Scale & Performance Characteristics

| Metric | Value |
|---|---|
| Databases tracked | 122,000+ |
| Databases with resolved ownership | 100,000+ |
| Stale assets decommissioned | 90,000+ |
| Inventory cache payload size | ~15–20 MB (50K rows serialized) |
| Datadog session cache TTL | 300 seconds |
| MySQL pool size | 30 connections |
| Uvicorn worker processes | 2 |
| ThreadPoolExecutor workers | 16 |
| Background sync interval | 300 seconds |
| ServiceNow poll interval | 900 seconds (15 min) |
| SQLite WAL busy timeout | 30,000 ms |

---

*Built during NVIDIA TPM Internship, Jan–Jul 2026. All architecture decisions made under production constraints: EFS latency, org-scale data volumes, ITSM compliance requirements, and NVIDIA security policy.*
