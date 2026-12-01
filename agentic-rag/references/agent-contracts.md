# Agent and CLI runtime contracts

Use this reference with [AGENTS.md](../AGENTS.md), [INSTA.md](../INSTA.md),
and the selected task. Runtime source and configuration loaders establish
behavior; this page records the boundaries that coding tools must preserve.

## Discovery and execution

| File | Contract |
|---|---|
| [insta.yaml](../insta.yaml) | Executable configuration for the existing CLI: runtime, settings, services, task operations, effects, and lifecycle. |
| [deploy-opensearch.json](../deploy-opensearch.json) | Instaclustr deployment request, copied unchanged from the working rag-retrieval integration and consumed by the CLI's OpenSearch provider. |
| [insta.schema.json](../insta.schema.json) | Schema for the CLI manifest, retained from the working integration. |
| [lab.json](lab.json) | Task IDs, learning sequence, dependencies, guides, source directories, and related references. It is documentation metadata, not an alternate task runner. |
| [AGENTS.md](../AGENTS.md) | Repository-wide workflow and routing for coding tools. |
| [CLAUDE.md](../CLAUDE.md) | Pointer to the same repository guidance for direct Claude Code sessions. |

The compatibility baseline is the inspected
[insta-cli revision](https://github.com/davidvonthenen/insta-cli/tree/fe70410423d9b857d244738779eb70be32d3b437)
and [working rag-retrieval integration](https://github.com/davidvonthenen/labs-mirror/tree/1eec4a321d1f7e5d44e8cd414a7de86ffe9cb35a/rag-retrieval).
The CLI's configured upstream is `davidvonthenen/labs-mirror`, branch `main`.
Updating a local working copy or a different repository does not change
what a later `insta new` downloads. See the CLI's
[catalog](https://github.com/davidvonthenen/insta-cli/blob/fe70410423d9b857d244738779eb70be32d3b437/internal/bootstrap/catalog.go)
and [INSTA.md](../INSTA.md) before selecting a project source.

The manifest declares Python 3.12, the existing
[support requirements](../support/requirements.txt), and an OpenSearch platform
using provider `instaclustr-opensearch` with `deploy-opensearch.json`.
The default `provision` mode creates a cluster and waits for readiness before
starting local MCP/expert processes. It does not populate indexes. The existing
ingest operations require user-supplied data before corpus validation or
research queries. `insta down` stops services, then destroys only the cluster
owned by the stack. Explicit attach mode retains the existing cluster.

## Runtime and configuration

Managed execution runs the editable checkout in the CLI's Python environment.
The original development-container path runs the workspace packaged into its
image. The native/local-model guide is a third path with its own model weights
and data setup. Keep the selected path's source, environment, and network
namespace explicit.

The CLI resolves shell values before stack secrets/settings, platform outputs,
and manifest defaults; it does not read `.env`. Use its configuration workflow
or export values before starting it. The OpenSearch provider records its
connection and credentials; the CLI injects resolved application values into
managed service, task, and coding-session subprocesses. It does not mutate the
parent shell or write connection settings to `.env`. Management credentials
are shell-only and excluded from the application subprocess environment.
Direct component execution supports
dotenv without overriding process values. The component's configuration
loader selects its local file before the lab-root fallback.

| Setting | Meaning |
|---|---|
| `INSTACLUSTR_PROVISION_USERNAME`, `INSTACLUSTR_PROVISION_API_KEY` | Shell-only management credentials for provisioning and teardown; different from the application connection. |
| `opensearch.mode` | `provision` by default; use `attach` explicitly for an existing cluster. |
| `OPENSEARCH_HOST`, `OPENSEARCH_PORT`, `OPENSEARCH_USER` | Provider-supplied application connection after provisioning; manually configured for attach mode. The host is a hostname without scheme or port. |
| `OPENSEARCH_PASSWORD` | The password environment variable for both managed and direct execution. Managed provisioning supplies the provider's password; attach and direct execution use the configured value. |
| `OPENSEARCH_NEWS_INDEX` | News corpus; source default `agenticrag-technews-vector-chunks`. |
| `OPENSEARCH_FINANCIALS_INDEX` | Filing corpus; source default `agenticrag-finfile-vector-chunks`. |
| `OPENSEARCH_INDEX` | Fallback override for isolated component execution; the corresponding scoped key takes precedence. Do not set it globally to one index for both experts. |
| `EMBEDDING_MODEL` | Ingestion and query encoder; defaults to `sentence-transformers/all-MiniLM-L6-v2` (384 dimensions). It must match the corpus encoder, not merely its vector dimension. |
| `USE_EXTERNAL_OPENAI`, `OPENAI_API_KEY`, `OPENAI_MODEL` | OpenAI profile for both model roles. |
| `USE_EXTERNAL_AI`, `EXTERNAL_ORCH_*`, `EXTERNAL_LLM_*` | External compatible endpoints for planning/review and generation; set `USE_EXTERNAL_OPENAI=false` for this profile. |
| `TAVILY_API_KEY`, `FINNHUB_API_KEY` | News and market-data provider credentials. Presence does not prove provider access. |
| `AUDIT_LOG_PATH` | Component-specific audit destination; leave component defaults intact unless changing that component deliberately. |

The manifest leaves the scoped index settings without defaults so the CLI does
not rename the canonical workshop indexes with generated project/stack suffixes.
The source loaders and operation metadata retain the names above. Set explicit
scoped overrides when different names are needed, and verify the target before
ingestion. A new cluster does not contain either index or its documents.

Shell and saved connection overrides take precedence over provider outputs.
Stale endpoint values can block deployment publication/readiness, and stale
user/password values can mask generated credentials. Leave explicit connection
overrides unset when provisioning; follow [INSTA.md](../INSTA.md). Do not add a
second password environment variable to work around stale settings.

The existing OpenSearch clients always use HTTPS. `OPENSEARCH_SSL` controls
certificate verification in those clients; setting it to `false` does not
switch their protocol to HTTP. Inspect the
[News connection](../scripts/news-agent/src/common/opensearch_client.py) and
[Financial connection](../scripts/financials-agent/src/common/opensearch_client.py)
when selecting a local endpoint.

## Services and transport probes

Each command runs in a separate process from its component directory. All
three agent components name their Python package `src`; loading them into one
interpreter can reuse the wrong package from Python's import cache.

| Service | Directory and existing module | Readiness observation |
|---|---|---|
| Tavily MCP | `scripts/news-agent`: `python -m src.tavily_mcp_server` | Streamable HTTP initialization at `http://127.0.0.1:8765/mcp`. |
| Financial MCP | `scripts/financials-agent`: `python -m src.financials_agent.finnhub_server` | Streamable HTTP initialization at `http://127.0.0.1:8766/mcp`. |
| News Expert | `scripts/news-agent`: `python -m src.news_agent` | `/health` and `/.well-known/agent-card.json` on port 9001. |
| Financial Expert | `scripts/financials-agent`: `python -m src.financials_agent` | `/health` and `/.well-known/agent-card.json` on port 9002. |
| Orchestrator | `scripts/orchestrator-agent`: `python -m src.host_agent` | Structured HTTP 400 for a valid request with `stream:true` at port 10000 `/v1/chat/completions`. |

The Orchestrator has no `/health` or `/v1/models` route. Its streaming rejection
is a deliberate transport probe before model execution, not a research query.
The generic CLI probes check the expected HTTP status. The lab readiness helper
also checks the response structure, corpus metadata, and MCP tool discovery.
MCP initialization or tool listing does not call Tavily or Finnhub.

`insta up` ensures the platform only. Ingest both corpora and run both
`validate-corpus` operations before using `insta task start` and the manifest's
service dependencies to start selected managed tasks. Keep foreground
server processes outside one-shot task operations. The CLI retains ownership
of processes it starts; stop them through its lifecycle rather than adopting
or killing unrelated processes on the same ports.

The specialist, Orchestrator and client tasks require the OpenSearch platform,
so the CLI performs its platform-readiness preflight before those task commands.
That preflight is separate from the Python verifier's JSON scope below, including
the introduction helper's configuration/dependency checks.

## Read-only validation contract

From the lab root in the selected configured Python environment:

```bash
python support/verify_runtime.py introduction
```

**Expected:** exactly one JSON result on stdout. Exit `0` means all checks in
the selected scope passed; exit `1` means at least one required check failed.
Select the corresponding existing task ID for later checks:
`news-agent`, `financials-agent`, `orchestrator-agent`, or `client`.

The result has this shape; values shown are field descriptions, not a captured
successful run:

```json
{
  "ok": false,
  "task": "introduction",
  "scope": "description of the checks performed",
  "checks": [
    {"name": "check name", "status": "failed", "detail": "finding"}
  ],
  "errors": [
    {"check": "check name", "message": "failure explanation"}
  ]
}
```

| Selected task | What its checks establish |
|---|---|
| `introduction` | Required Python/dependency availability and effective configuration from the actual component loaders. |
| `news-agent` | News settings, health/index agreement, Agent Card, nonempty corpus/vector mapping, and expected MCP tools. |
| `financials-agent` | Financial settings, health/index agreement, Agent Card, nonempty corpus/vector mapping, keyword symbol field, and expected MCP tools. |
| `orchestrator-agent` | Both specialist scopes and the Orchestrator's structured streaming-rejection response. |
| `client` | The same dependencies reached through the existing client's fixed loopback endpoint. |

These checks do not generate embeddings, invoke provider tools, call model
generation, delegate a research question, or verify audit persistence. They
cannot establish credential acceptance, evidence relevance, answer quality,
or semantic support for a claim. Use the task's behavioral exercises after
readiness passes. The existing setup validator can perform paid model-parameter
checks separately; see the managed `model-check` operation and its declared
effects in [insta.yaml](../insta.yaml).

## Query and evidence contracts

The existing specialist clients run `python -m src.query --question ...`
from their respective component directories. Pass user text as an argv value,
not interpolated shell syntax. Their output is human-readable A2A progress and
answer text, not the readiness helper's JSON envelope. The client at
`scripts/client/client.py` is interactive, sends the full conversation, and
uses a fixed demo session label. It is not a multi-user authentication system.

Client requests use the Orchestrator's OpenAI-compatible subset. The server
accepts `max_completion_tokens` and `temperature` fields without using them as
internal model configuration overrides. It rejects streaming, echoes the
public `model` label, and returns placeholder token-usage counters.

| Evidence | What it supports | What it does not establish |
|---|---|---|
| Healthy process or Agent Card | Service identity/configuration or transport availability. | Reachable dependencies or a supported answer. |
| Nonempty corpus and vector mapping | Indexed records and expected field structure. | Correct encoder identity, relevant retrieval, or current evidence. |
| MCP tool list | Exposed tool contracts. | Accepted credentials or a successful provider request. |
| HTTP 200 or terminal A2A task | A response completed at that transport boundary. | Release approval; a response may clarify, withhold, or report an evidence gap. |
| `H#`, `W#`, `F#`, `M#` citations | References to a component's request-scoped evidence registry. | Claim-level entailment or globally unique citation identity. |
| Audit ID or valid hash chain | Record association or local consistency. | Complete logging, immutable external attestation, or answer correctness. |

News uses `H#` for historical and `W#` for current reporting. Financial uses
`F#` for filings and `M#` for market or identity evidence. The Orchestrator
normalizes specialist text; it does not receive a universal structured facts
schema from every expert. Preserve those boundaries when adapting consumers.

## Data effects and acceptance

Normal queries read the prepared corpora, may download the embedding model,
call external inference/tools, and append local audit records. Ingestion is a
separate data-changing operation. News replaces chunks for the selected
dataset and can recreate an entire index; Financial replaces chunks matching
incoming filing paths. Neither operation is a read-only readiness check or a
transactional corpus swap.

Provisioning and teardown are separate platform changes. A newly provisioned
cluster starts empty, and the lab includes neither corpus dataset. The managed
`down` lifecycle deletes the stack's owned cluster and its indexed data after
stopping local services; attached clusters and local input/audit files remain.
If service shutdown fails, the current CLI aborts before provider deletion;
the lab manifest cannot override that behavior. Preserve ownership and retry
cleanup after resolving the service error.

The default guidance retains all three governance switches. Advisory model
review records concerns but does not override a deterministic pass. Financial
currently warns and keeps its answer after an audit append failure; News and
Orchestrator can withhold with release checks enabled. See
[architecture.md](../architecture.md) for these implementation details and
[agent-evals.md](agent-evals.md) for coding-tool evaluation cases.

Report structural checks, mocked tests, live readiness, provider/model checks,
and behavioral answer evaluation separately. Passing one layer does not imply
that the remaining layers were executed.
