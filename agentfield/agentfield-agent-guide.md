# AgentField Python Agent — Development Guide

> **Purpose:** This document is the single source of truth for building a Python agent on the AgentField platform. It is written to be dropped into any future agent repo and followed top-to-bottom. Every pattern, command, and code snippet below was verified against the `mssql-agent` codebase.

---

## 1. Purpose & Mental Model

An AgentField deployment is two processes talking to each other:

| Process | What it is | Persistence | How it starts |
|---|---|---|---|
| **Control plane** | `af server` — a Go binary | BoltDB (local) / PostgreSQL (k8s) | `af server` in a terminal |
| **Agent** | Your Python process | Stateless | `af run` or `python main.py` |

On startup the agent registers itself with the control plane. After that, the control plane routes execution requests to the agent over HTTP.

### Two primitives

| Primitive | Sync/Async | Calls AI? | Role |
|---|---|---|---|
| **Skill** | Sync | No | Does I/O — DB queries, file reads, HTTP calls |
| **Reasoner** | Async | Yes (optional) | Orchestrates skills; may call `ai()` for structured LLM output |

### Endpoint naming — read this first

When the control plane exposes your functions, the URL is:

```
http://<control-plane>:<port>/api/v1/execute/<NODE_ID>.<router_prefix>_<function_name>
```

Example: a function `execute_query` on a router with `prefix="db"` in the agent `mssql-agent` becomes:

```
http://localhost:8080/api/v1/execute/mssql-agent.db_execute_query
```

The `<router_prefix>_<function_name>` pattern is **non-obvious** and is the most common source of "endpoint not found" errors. The prefix comes from `AgentRouter(prefix="...")`, the underscore is inserted automatically, and the function name is the Python function name exactly.

---

## 2. Prerequisites

| Tool | Notes |
|---|---|
| Python 3.11+ | Container image is `python:3.11-slim`; match this locally |
| `af` CLI | `go install github.com/agent-field/agentfield/cmd/af@latest` |
| Docker | For building the agent image |
| minikube + kubectl | For k8s deployment |
| An LLM API key | Optional until a reasoner calls `ai()`. Omitting it disables AI gracefully — the agent still starts and skills still work. |

---

## 3. Recommended Project Structure

```
my-repo/                          ← git root
├── docs/                         ← guides, SQL schema files, this file
│   ├── agentfield-agent-guide.md
│   └── schema.sql                ← large static schema DDL (gitignored is fine)
└── <NODE_ID>/                    ← source directory; name MUST match NODE_ID in .env
    ├── .dockerignore             ← keeps .env, venv, __pycache__ out of the image
    ├── .env                      ← GITIGNORED — local secrets & config
    ├── .env.example              ← checked in; template with placeholder values
    ├── .gitignore                ← at minimum: .env, venv/, __pycache__/
    ├── Dockerfile
    ├── main.py                   ← entry point; wires config → Agent → routers → serve
    ├── config.py                 ← pydantic-settings classes; one per domain
    ├── models.py                 ← Pydantic DTOs, enums, error factories
    ├── schema_context.py         ← large static domain context string for AI prompts
    ├── requirements.txt
    ├── k8s/                      ← Kubernetes manifests
    │   ├── namespace.yaml        ← shared `agentfield` namespace (apply once)
    │   ├── configmap.yaml        ← non-secret env vars
    │   ├── secret.yaml           ← GITIGNORED — base64 secrets, created manually
    │   ├── secret.yaml.example   ← checked-in template
    │   ├── deployment.yaml
    │   ├── service.yaml
    │   └── kustomization.yaml    ← resource list; applies namespace globally
    ├── skills/                   ← sync, no-AI work
    │   ├── __init__.py           ← re-exports routers; sets __all__
    │   ├── database.py           ← example: DB connectivity & query execution
    │   └── query_validator.py    ← example: SQL validation & sanitization
    └── reasoners/                ← async, AI-orchestration layer
        ├── __init__.py           ← re-exports routers; sets __all__
        ├── demo.py               ← minimal examples: echo (no AI), sentiment (AI)
        └── query_reasoner.py     ← full example: NL→SQL pipeline
```

**Hard rules:**
- `.env` and `k8s/secret.yaml` must never be committed. Both have dedicated gitignore entries.
- The source directory name must match `NODE_ID`. The control plane uses this for routing.
- `__init__.py` in `skills/` and `reasoners/` re-exports every router. `main.py` imports from `__init__.py`.

---

## 4. Phase 1 — Scaffold & Local Dev

Open **two terminals**.

**Terminal 1 — control plane:**
```bash
af server
# BoltDB-backed; UI at http://localhost:8080
```

**Terminal 2 — agent:**
```bash
af init <name> --language python   # optional scaffold; creates basic skeleton
cd <name>
python -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                # edit NODE_ID and any keys you need
af run                              # OR: python main.py
```

**Verify wiring** — no AI key required for this test:
```bash
curl -X POST http://localhost:8080/api/v1/execute/mssql-agent.demo_echo \
  -H "Content-Type: application/json" \
  -d '{"input": {"message": "Hello World"}}'
```

If the control plane returns a result with `"echoed": "Hello World"`, the agent is registered and routing correctly.

---

## 5. Phase 2 — Core Files (What Each File Does)

### main.py

The entry point. Responsibilities in order:

1. `load_dotenv()` — loads `.env` into `os.environ`
2. Build `AIConfig` — returns `None` if no API key is found (graceful degradation; skills still work)
3. Construct `Agent` — `callback_url` is `None` locally (auto-detected), set explicitly in k8s
4. `include_router()` for every module
5. `app.serve(auto_port=True, reload=False)`

```python
from dotenv import load_dotenv
from agentfield import Agent, AIConfig
from config import get_settings
from reasoners import reasoners_router
from reasoners.query_reasoner import query_router
from skills import database_router, validator_router

load_dotenv()
settings = get_settings()

def create_ai_config() -> AIConfig | None:
    api_key = settings.ai.get_api_key()
    if not api_key:
        return None                          # ← no crash; AI features just disabled
    return AIConfig(
        model=settings.ai.model,
        api_key=api_key,
        temperature=settings.ai.temperature,
        max_tokens=settings.ai.max_tokens,
    )

ai_config = create_ai_config()

agent_kwargs = {
    "node_id": settings.agentfield.node_id,
    "agentfield_server": settings.agentfield.agentfield_url,
    "version": settings.agentfield.version,
    "dev_mode": settings.agentfield.dev_mode,
    "ai_config": ai_config,
}
if settings.agentfield.callback_url:         # ← None locally; set in k8s
    agent_kwargs["callback_url"] = settings.agentfield.callback_url

app = Agent(**agent_kwargs)

app.include_router(reasoners_router)
app.include_router(query_router)
app.include_router(database_router)
app.include_router(validator_router)

if __name__ == "__main__":
    app.serve(
        port=settings.agentfield.port,
        auto_port=True,
        dev=settings.agentfield.dev_mode,
        reload=False,
    )
```

### config.py

Pydantic-settings classes, one per domain. Key patterns:

- `env_prefix` scopes environment variable names. `AISettings` uses `env_prefix="AI_"` so `AI_MODEL` maps to the `model` field. `MSSQLSettings` uses `env_prefix="MSSQL_"`.
- `AgentFieldSettings` uses **aliases** instead of a prefix for its top-level vars: `Field(alias="AGENTFIELD_SERVER")` maps the env var `AGENTFIELD_SERVER` directly to `agentfield_url`.
- `AISettings.get_api_key()` resolution chain: explicit `AI_API_KEY` → explicit provider match → model-name detection (`"claude"` → anthropic key, `"gpt"` → openai key, etc.) → raw `os.getenv` fallback.
- A domain settings class (e.g. `MSSQLSettings`) can have helper methods: `get_connection_string()` builds the ODBC string, `is_configured()` returns a bool.
- Top-level `Settings` aggregator holds one instance of each sub-settings class.
- `get_settings()` is a lazy singleton — call it anywhere; it loads once.

```python
class AgentFieldSettings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="", env_file=".env", extra="ignore")

    agentfield_url: str = Field(default="http://localhost:8080", alias="AGENTFIELD_SERVER")
    node_id: str = Field(default="mssql-agent")
    port: int = Field(default=8001)
    callback_url: Optional[str] = Field(default=None, alias="CALLBACK_URL")
    dev_mode: bool = Field(default=True, alias="DEV_MODE")
    # ...

class AISettings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="AI_", env_file=".env", extra="ignore")

    model: str = Field(default="anthropic/claude-3-5-sonnet-20241022")
    openrouter_api_key: Optional[str] = Field(default=None, alias="OPENROUTER_API_KEY")
    # ... other provider keys

    def get_api_key(self) -> Optional[str]:
        # resolution chain: explicit → provider → model-name → env fallback
        ...

class MSSQLSettings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="MSSQL_", env_file=".env", extra="ignore")
    server: Optional[str] = Field(default=None)
    # ...

class Settings(BaseSettings):
    agentfield: AgentFieldSettings = Field(default_factory=AgentFieldSettings)
    ai: AISettings = Field(default_factory=AISettings)
    mssql: MSSQLSettings = Field(default_factory=MSSQLSettings)
    security: SecuritySettings = Field(default_factory=SecuritySettings)

_settings: Optional[Settings] = None

def get_settings() -> Settings:
    global _settings
    if _settings is None:
        _settings = Settings.load()
    return _settings
```

### models.py

Pydantic DTOs shared across skills and reasoners. Patterns to follow:

- **Enums** inherit from `(str, Enum)`. This gives automatic JSON serialization — no `.value` needed in responses.
  ```python
  class QueryType(str, Enum):
      SELECT = "SELECT"
      INSERT = "INSERT"
      # ...
  ```
- **Error factories** on `ErrorResponse` — class methods that construct well-shaped errors:
  ```python
  @classmethod
  def from_exception(cls, error: Exception, code: ErrorCode = ErrorCode.UNKNOWN_ERROR):
      return cls(code=code, message=str(error), details={"exception_type": type(error).__name__})
  ```
- Skills and reasoners return **plain dicts** (via `.model_dump()`), not Pydantic model instances. The SDK serializes dicts; returning a model directly will fail.

### skills/\*.py — The Sync Work Layer

Router creation:
```python
from agentfield import AgentRouter

database_router = AgentRouter(prefix="db", tags=["database"])
```

Decorator: `@router.skill()` on a **sync** function. Internal helpers are plain functions — do NOT decorate them.

```python
@database_router.skill()
def test_connection() -> dict[str, Any]:
    ...
```

Context manager pattern for resource cleanup (connections, file handles, etc.):
```python
@contextmanager
def get_connection(timeout: Optional[int] = None) -> Generator[pyodbc.Connection, None, None]:
    conn = None
    try:
        conn = pyodbc.connect(connection_string, timeout=query_timeout, autocommit=False)
        conn.timeout = query_timeout
        yield conn
    finally:
        if conn:
            conn.close()
```

Skills that reasoners need to call must be **importable as plain functions**. In `query_reasoner.py`:
```python
from skills.database import execute_query          # direct import, not HTTP
from skills.query_validator import validate_query, sanitize_query
```

### reasoners/\*.py — The Async AI Layer

Router creation is identical; the decorator changes:
```python
query_router = AgentRouter(prefix="query", tags=["sql", "ai"])

@query_router.reasoner()
async def execute_prompt(prompt: str, ...) -> dict[str, Any]:
    ...
```

Calling AI — `await router.ai(system=..., user=..., schema=PydanticModel)`:
```python
generated = await query_router.ai(
    system=SQL_GENERATION_SYSTEM_PROMPT,
    user=user_prompt,
    schema=GeneratedSQL,           # ← Pydantic model; Field descriptions become LLM prompt
)
# generated is an instance of GeneratedSQL; access fields directly
print(generated.query)
```

Observability notes — `router.app.note(msg, tags=[])`:
```python
query_router.app.note(
    f"Query returned {row_count} rows",
    tags=["execution", "success"]
)
```

---

## 6. Phase 3 — Implement Skills & Reasoners

### Skills walkthrough — `database.py`

`database.py` is the canonical skill file. It demonstrates every pattern in one place:

1. **Router** with a meaningful prefix (`"db"`).
2. **Context manager** (`get_connection`) for connection lifecycle — always yields, always closes in `finally`.
3. **Decorated skill functions** that return `dict` via `.model_dump()` on success or `{"error": error.model_dump()}` on failure.
4. **Direct callability from reasoners** — `execute_query` is a normal function that happens to also be a skill. A reasoner imports and calls it directly; no HTTP round-trip.
5. **Helper functions without decorators** — `_get_connection_string()`, `_get_timeout()` are internal. The leading underscore is convention; the key point is no `@router.skill()`.

### Reasoners walkthrough — `query_reasoner.py` `execute_prompt()`

This is the 5-step NL→SQL pipeline. Each step maps to a clear block in the code:

| Step | What happens | Code pattern |
|---|---|---|
| 1 — Generate | AI produces structured SQL | `await query_router.ai(system=..., user=..., schema=GeneratedSQL)` |
| 2 — Note | Log the generation for observability | `query_router.app.note(...)` |
| 3 — Validate | Run safety checks (no DROP, no injection, table ACLs) | `validate_query(generated.query)` — direct skill call |
| 4 — Sanitize | Add `TOP` limits, strip semicolons | `sanitize_query(generated.query, max_rows=...)` — direct skill call |
| 5 — Execute | Run against the database | `execute_query(query=final_query, ...)` — direct skill call |

The `GeneratedSQL` schema is critical — **Pydantic Field descriptions become part of the LLM prompt**:
```python
class GeneratedSQL(BaseModel):
    query: str = Field(
        description="The generated SQL query. Must be valid T-SQL syntax for SQL Server."
    )
    confidence: float = Field(
        ge=0.0, le=1.0,
        description="Confidence score from 0.0 to 1.0 indicating how well the query matches the user's intent"
    )
    # ...
```
Write your Field descriptions as instructions to the LLM.

The `execute` parameter on `execute_prompt` is a **testing lever**: pass `execute=false` to get AI-generated SQL without touching the database. Use this to isolate AI generation issues from DB connectivity issues.

### Demo reasoners — `demo.py`

Two minimal examples. Use these as smoke tests before building domain reasoners.

**`echo` — no AI, proves wiring:**
```python
@demo_router.reasoner()
async def echo(message: str) -> dict:
    return {"original": message, "echoed": message, "length": len(message)}
```

**`analyze_sentiment` — minimal AI with structured output:**
```python
class SentimentAnalysis(BaseModel):
    sentiment: str = Field(description="positive, negative, or neutral")
    confidence: float = Field(ge=0.0, le=1.0, description="Confidence score")
    key_phrases: list[str] = Field(description="Important phrases from the text")
    reasoning: str = Field(description="Explanation of the analysis")

@demo_router.reasoner()
async def analyze_sentiment(text: str) -> dict:
    result = await demo_router.ai(
        system="You are a sentiment analysis expert.",
        user=f"Analyze the sentiment of this text: {text}",
        schema=SentimentAnalysis
    )
    demo_router.app.note(
        f"Analyzed sentiment: {result.sentiment} (confidence: {result.confidence})",
        tags=["sentiment", "analysis"]
    )
    return result.model_dump()
```

### `__init__.py` export pattern

Every `skills/__init__.py` and `reasoners/__init__.py` follows this shape:
```python
from .database import database_router
from .query_validator import validator_router

__all__ = ["database_router", "validator_router"]
```

`main.py` then imports from the package, not from individual modules:
```python
from skills import database_router, validator_router
```

### `schema_context.py` — Large static domain context

For domains with a big schema (a database, an API surface, a data dictionary), embed it as a module-level string:
```python
WWI_SCHEMA = """
## Database: WideWorldImporters
[Sales].[Customers] (663 rows) - Customer information
  PK: CustomerID int
  ...
"""
```

Import and inject into system prompts:
```python
from schema_context import WWI_SCHEMA

SQL_GENERATION_SYSTEM_PROMPT = f"""You are an expert T-SQL query generator.

## Database Schema
{WWI_SCHEMA}
..."""
```

This keeps the prompt context out of every function signature and in one maintainable place.

---

## 7. Phase 4 — Configuration & Secrets

### Local vs k8s — side by side

| Variable | Local (`.env`) | k8s (ConfigMap or Secret) | Why |
|---|---|---|---|
| `AGENTFIELD_SERVER` | `http://localhost:8080` | `http://agentfield-control-plane:8080` | k8s uses service DNS, not localhost |
| `NODE_ID` | `mssql-agent` | `mssql-agent` | Same everywhere |
| `CALLBACK_URL` | _(omit — auto-detected)_ | `http://mssql-agent:8001` | Must match the Service name + port exactly |
| `DEV_MODE` | `true` | `false` | Disables verbose logging in production |
| `MSSQL_SERVER` | `localhost` (or your host IP) | `172.21.32.1` (or your cluster-visible IP) | Pods can't reach `localhost` on the host |
| `MSSQL_USER` | in `.env` | **Secret** | Credential |
| `MSSQL_PASSWORD` | in `.env` | **Secret** | Credential |
| `OPENROUTER_API_KEY` | in `.env` | **Secret** | Credential |
| `AI_MODEL` | `anthropic/claude-3-5-sonnet-20241022` | `openrouter/google/gemini-2.0-flash-001` | Different models for cost/availability in k8s |

### ConfigMap vs Secret — the rule

> If it's an API key, a password, or any credential → **Secret**. Everything else → **ConfigMap**.

### Base64 encoding — the `-n` matters

```bash
echo -n 'your-value' | base64
#        ^^  -n suppresses the trailing newline
#        Without -n, the decoded value has a \n at the end → auth failures
```

### `secret.yaml.example` (the template — checked in)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mssql-agent-secrets
  namespace: agentfield
type: Opaque
data:
  OPENROUTER_API_KEY: <base64-encoded-openrouter-api-key>
  MSSQL_USER: <base64-encoded-mssql-user>
  MSSQL_PASSWORD: <base64-encoded-mssql-password>
```

Copy to `secret.yaml`, replace placeholders with actual base64 values. `secret.yaml` is in `.gitignore`.

---

## 8. Phase 5 — Docker Build

### Dockerfile walkthrough

```dockerfile
FROM python:3.11-slim                                     # match Python version exactly

# System deps — agent-specific. This block changes per domain.
# mssql-agent needs: curl (healthcheck), ODBC drivers
RUN apt-get update && apt-get install -y \
    curl \
    gnupg2 \
    unixodbc \
    unixodbc-dev \
    && curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg \
    && echo "deb [arch=amd64 signed-by=/usr/share/keyrings/microsoft-prod.gpg] https://packages.microsoft.com/debian/11/prod bullseye main" > /etc/apt/sources.list.d/mssql-release.list \
    && apt-get update \
    && ACCEPT_EULA=Y apt-get install -y msodbcsql18 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Layer-caching: copy requirements first, install, THEN copy source.
# Changing a .py file will not invalidate the pip layer.
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .                                                  # .dockerignore keeps .env & venv out

EXPOSE 8001                                               # default agent port

# /health is auto-provided by the SDK. Do NOT implement it manually.
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -f http://localhost:8001/health || exit 1

CMD ["python", "main.py"]
```

### `.dockerignore` — what stays out of the image

```
__pycache__
*.pyc
*.pyo
.env
.env.*
!.env.example        # the example IS included (documentation)
*.log
.git
.gitignore
k8s/secret.yaml      # secrets never in the image
*.md
.venv
venv
```

### Build

Run from the source directory (the one containing `Dockerfile`):
```bash
docker build -t mssql-agent:latest .
```

---

## 9. Phase 6 — Deploy to Minikube

### Step-by-step

```bash
# 1. Push image into minikube's local registry (no external registry needed)
minikube image load mssql-agent:latest

# 2. Create the shared namespace (once per cluster, not once per agent)
kubectl apply -f k8s/namespace.yaml

# 3. Create secret.yaml from the example template
cp k8s/secret.yaml.example k8s/secret.yaml
# Edit k8s/secret.yaml — replace placeholders with real base64 values

# 4. Apply everything via kustomize
kubectl apply -k k8s/

# 5. Verify
kubectl get pods -n agentfield
```

### Manifest-by-manifest

**`namespace.yaml`** — shared across all agents in the cluster:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: agentfield
  labels:
    app.kubernetes.io/name: agentfield
```
Apply once. Do not create a per-agent namespace.

**`configmap.yaml`** — non-secret environment variables:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mssql-agent-config
  namespace: agentfield
data:
  AGENTFIELD_SERVER: "http://agentfield-control-plane:8080"
  NODE_ID: "mssql-agent"
  PORT: "8001"
  CALLBACK_URL: "http://mssql-agent:8001"   # ← must match Service name + port exactly
  DEV_MODE: "false"
  AI_MODEL: "openrouter/google/gemini-2.0-flash-001"
  MSSQL_SERVER: "172.21.32.1"
  # ... other non-secret vars
```

**`secret.yaml`** — base64-encoded credentials only. Gitignored. Created manually per machine from `secret.yaml.example`.

**`deployment.yaml`** — the pod spec:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mssql-agent
  namespace: agentfield
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mssql-agent
  template:
    metadata:
      labels:
        app: mssql-agent
    spec:
      containers:
        - name: mssql-agent
          image: mssql-agent:latest
          imagePullPolicy: Never           # ← required for minikube; image is local only
          ports:
            - containerPort: 8001
          envFrom:                         # ← merges ConfigMap + Secret into env
            - configMapRef:
                name: mssql-agent-config
            - secretRef:
                name: mssql-agent-secrets
          resources:
            requests:
              memory: "256Mi"
              cpu: "100m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:                   # /health is SDK-provided; do not implement
            httpGet:
              path: /health
              port: 8001
            initialDelaySeconds: 10
            periodSeconds: 30
          readinessProbe:
            httpGet:
              path: /health
              port: 8001
            initialDelaySeconds: 5
            periodSeconds: 10
```

**`service.yaml`** — makes the pod reachable by DNS name inside the cluster:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: mssql-agent                       # ← this name IS the DNS name used in CALLBACK_URL
  namespace: agentfield
spec:
  type: ClusterIP
  ports:
    - port: 8001
      targetPort: 8001
      protocol: TCP
  selector:
    app: mssql-agent                      # ← must match Deployment's pod labels
```

**`kustomization.yaml`** — resource list; `namespace: agentfield` is applied to every resource automatically:
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: agentfield
resources:
  - namespace.yaml
  - configmap.yaml
  - deployment.yaml
  - service.yaml
  - secret.yaml
```

---

## 10. Phase 7 — Verify & Debug

### Ordered verification checklist

Run these in order. Each one isolates a different layer. Stop at the first failure.

```bash
# 1. Pod is running
kubectl get pods -n agentfield

# 2. Startup logs show successful registration with control plane
kubectl logs -f deployment/mssql-agent -n agentfield

# 3. Health endpoint responds from inside the pod
kubectl exec -n agentfield $(kubectl get pods -n agentfield -o name | head -1) -- curl -s http://localhost:8001/health

# 4. Test a skill directly (no AI required)
curl -X POST http://localhost:8080/api/v1/execute/mssql-agent.db_test_connection \
  -H "Content-Type: application/json" \
  -d '{}'

# 5. Test a reasoner with execute=false (AI only, no DB) to isolate layers
curl -X POST http://localhost:8080/api/v1/execute/mssql-agent.query_execute_prompt \
  -H "Content-Type: application/json" \
  -d '{"input": {"prompt": "list all customers", "execute": false}}'
```

### Common failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| `CrashLoopBackOff` | Missing or malformed secret | Check `kubectl logs`; verify `secret.yaml` exists and all keys are base64-encoded with `-n` |
| `CALLBACK_URL mismatch` | Service name in ConfigMap doesn't match `service.yaml` `metadata.name` | They must be byte-for-byte identical: `http://<service-name>:<port>` |
| `imagePullPolicy` error | Minikube can't find the image | Set `imagePullPolicy: Never` in deployment.yaml; run `minikube image load` |
| Base64 decode errors | Encoded with a trailing newline | Re-encode with `echo -n 'value' | base64` |
| Skill works locally but not in k8s | Host IP not reachable from pods | Use the host's minikube-visible IP (e.g. `minikube ssh -- host.docker.internal` or `172.21.32.1`), not `localhost` |

### Teardown

```bash
kubectl delete -k k8s/
```

---

## 11. Quick Reference Cheat Sheet

```bash
# --- LOCAL DEV ---
af server                                                          # start control plane
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python main.py                                                     # start agent

# --- TEST (local) ---
curl -X POST http://localhost:8080/api/v1/execute/<NODE_ID>.demo_echo \
  -H "Content-Type: application/json" -d '{"input":{"message":"hi"}}'

# --- DOCKER ---
docker build -t <name>:latest .
docker run --env-file .env -p 8001:8001 <name>:latest

# --- MINIKUBE ---
minikube image load <name>:latest
kubectl apply -f k8s/namespace.yaml                                # once per cluster
cp k8s/secret.yaml.example k8s/secret.yaml                         # fill in base64 values
kubectl apply -k k8s/
kubectl get pods -n agentfield
kubectl logs -f deployment/<name> -n agentfield
kubectl exec -n agentfield $(kubectl get pods -n agentfield -o name | head -1) -- curl http://localhost:8001/health
kubectl delete -k k8s/                                             # teardown

# --- BASE64 ENCODING ---
echo -n 'value' | base64                                           # encode (no trailing newline)
echo 'dGVzdA==' | base64 --decode                                  # decode / verify
```
