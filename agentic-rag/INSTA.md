# Run Agentic RAG with insta

[insta.yaml](insta.yaml) is the executable contract for the existing Go CLI.
It runs the workshop's Python modules from this working tree, in Python 3.12.
The five [task pages](README.md#tasks) remain the learning sequence.
[AGENTS.md](AGENTS.md) routes coding tools to those same pages and sources.

## Select the lab source

For an existing `insta` project, review local edits and stop its services before
updating the lab source in the project root. Preserve its `.insta/` directory,
configuration, virtual environment, data, and logs. The CLI will ask to review
a changed executable manifest through its existing approval mechanism.

For a new project, put this lab under `agentic-rag/` in the repository used by
the installed CLI before running `insta new`. The inspected CLI revision
`fe70410423d9b857d244738779eb70be32d3b437` reads
`davidvonthenen/labs-mirror`, branch `main`, and already lists `agentic-rag`.
Updating only `instaclustr/labs`, or modifying a local working copy, does not
change what that CLI downloads. No CLI source change is needed for the provisioning-only startup and ingestion workflow.

A lab checkout without `.insta` project state can be used directly by a
coding editor; follow the direct-session section below.

## Prepare the managed workspace

Install Python 3.12 with `venv`, Git, Make, and the existing `insta` binary. The
unchanged CLI's managed services use POSIX process supervision; use its
supported macOS/Linux environment, or Linux in WSL where appropriate.
`insta new` installs [support/requirements.txt](support/requirements.txt) into
its managed virtual environment. That includes local query-embedding libraries;
external inference does not eliminate the embedding-model download on first use.

Load `INSTACLUSTR_PROVISION_USERNAME` and `INSTACLUSTR_PROVISION_API_KEY` into
the invoking shell through your credential manager before configuration and
deployment. These are Instaclustr management credentials, kept shell-only by
the CLI; they are different from the generated OpenSearch application login.
Keep them available for platform operations, including eventual teardown.
Leave the application `OPENSEARCH_HOST`, `OPENSEARCH_USER`, and
`OPENSEARCH_PASSWORD` unset for provisioning; the CLI supplies them after creation.

```bash
insta lab list
insta new my-agentic-rag --lab agentic-rag
cd my-agentic-rag
insta config set opensearch.mode provision
insta config
insta config set TAVILY_API_KEY
insta config set FINNHUB_API_KEY
```

**Expected:** a project with five tasks, a Python 3.12 environment, and saved
application configuration. Secret setters prompt without echo; do not put key
values in command arguments. In provision mode, `insta config` checks the
management credentials and asks for the default OpenAI provider settings.

The manifest declares the CLI's `instaclustr-opensearch` provider and
[deploy-opensearch.json](deploy-opensearch.json), copied unchanged from the
[working rag-retrieval lab](https://github.com/davidvonthenen/labs-mirror/blob/1eec4a321d1f7e5d44e8cd414a7de86ffe9cb35a/rag-retrieval/deploy-opensearch.json).
The existing [CLI OpenSearch provider](https://github.com/davidvonthenen/insta-cli/blob/fe70410423d9b857d244738779eb70be32d3b437/internal/platform/opensearch.go)
performs deployment; the lab adds no separate provisioning implementation.
Review that request's cloud, region, and node configuration before deployment.
`insta up` creates the Instaclustr cluster, waits for readiness, records its
connection, and leaves all five local application services stopped on a fresh
stack. The CLI gives the cluster a project/stack-specific name. This creates a billable cloud resource.

**A newly provisioned cluster is empty.** After deployment, populate the two
expert indexes with the existing ingestion operations described below:

| Expert | Source default | Optional override |
| --- | --- | --- |
| News | `agenticrag-technews-vector-chunks` | `OPENSEARCH_NEWS_INDEX` |
| Financial | `agenticrag-finfile-vector-chunks` | `OPENSEARCH_FINANCIALS_INDEX` |

The index keys intentionally have no manifest defaults. The current CLI
suffixes `OPENSEARCH_*INDEX` defaults when creating a project; the Python
defaults and declared query fallbacks instead retain the workshop names above.
For different index names, set each override explicitly with `insta config set`.
Both ingesters and query encoders default to
`sentence-transformers/all-MiniLM-L6-v2` (384 dimensions). The ingestion
defaults are 512 characters, 128 characters of overlap, and a CLI batch size
of 16. Keep the encoder consistent with the stored vectors. A previous
embedding model or chunking profile requires rebuilding both corpora; do not
mix vectors from different models. For existing owned or attached indexes,
use fresh scoped index names and ingest the complete authorized datasets.
Only recreate an existing index with explicit authorization; never overwrite
shared corpora. Clear stale shell/stack `EMBEDDING_MODEL` overrides before
using the new defaults. Shared indexes may be queried only with their original
encoder; use an explicit matching override when necessary.

`OPENSEARCH_PASSWORD` is the password environment variable for both managed
and direct execution. The CLI stores the provider's
credentials and supplies `OPENSEARCH_HOST`, `OPENSEARCH_USER`, and
`OPENSEARCH_PASSWORD`, together with `OPENSEARCH_PORT` and `OPENSEARCH_SSL`, to
managed service, task, and coding-session processes. The source always uses HTTPS,
and `OPENSEARCH_SSL` controls certificate verification. The managed manifest requires
it to remain `true` so the CLI's own index probes and the source agree on transport.

For Nebius or another OpenAI-compatible API, configure the existing two-role
settings through individual setters instead of the OpenAI-oriented wizard:

```bash
insta config set opensearch.mode provision
insta config set USE_EXTERNAL_OPENAI false
insta config set EXTERNAL_ORCH_URL
insta config set EXTERNAL_ORCH_API_KEY
insta config set EXTERNAL_ORCH_MODEL
insta config set EXTERNAL_LLM_URL
insta config set EXTERNAL_LLM_API_KEY
insta config set EXTERNAL_LLM_MODEL
```

**Expected:** both external roles have an API base URL, key and accessible
model. Set `EXTERNAL_ORCH_MAX_TOKENS` and `EXTERNAL_LLM_MAX_TOKENS` to values
your endpoint supports. The unchanged application sends its existing SDK
parameters; a provider claiming OpenAI compatibility does not prove it accepts
all of them. [Task 1](tasks/introduction.md) explains the provider profiles.

The CLI does not read `.env`. Its precedence is shell settings, saved stack
settings/secrets, provider outputs/secrets, then manifest defaults. Its root
`.env` is a compatibility marker: deployment does not write connection values
there or export them into your parent shell. Subsequent managed commands
resolve the saved provider connection for their child processes. Direct Python
sessions use dotenv as described below.

## Validate and start in workshop order

Supply the corpus inputs before invoking ingestion; they are **not included
in the lab**:

- News: `scripts/news-agent/ai_media_dataset_20250911-1000lines.csv`, with the
  `title` and `content` columns expected by the existing ingester.
- Financial: converted `.md` filings beneath
  `scripts/financials-agent/quarterly_filings/`, with the issuer metadata and
  optional sidecars described in its ingestion source and task reference.

Use data authorized for this project and keep the selected embedding model
consistent for ingestion and querying. If those inputs are unavailable, stop
before corpus validation and research queries; cluster readiness does not
provide the missing documents. No data download or ingestion runs implicitly.

```bash
insta up
insta task run introduction validate
insta task run introduction model-check
insta task run news-agent ingest
insta task run financials-agent ingest
insta task run news-agent validate-corpus
insta task run financials-agent validate-corpus
insta task start news-agent
insta task run news-agent validate
insta task run news-agent query
insta task start financials-agent
insta task run financials-agent validate
insta task run financials-agent query
insta task start orchestrator-agent
insta task run orchestrator-agent validate
insta task run client validate
insta task run client query
```

**Expected:** inspect each result before advancing. `insta up` completes
platform provisioning without starting any application service. Ingest creates
and fills each expert's index. Both `validate-corpus` operations check count, text/source mapping, vector
dimension (384 for MiniLM), and the Financial keyword symbol field. They cannot
prove model identity or chunking provenance. Both checks must pass before any
`task start`; they require no running application services. A
successful ingest process alone is not proof of a populated index. Each explicit
`insta task start` starts the selected services and their dependencies. The CLI
checks declared service prerequisites for `validate` and `query`; it does not
automatically start them or enforce this ingestion-before-start sequence.
Do not run `task start` until both corpus checks pass. `client query` opens the
existing interactive client in a terminal, so do not combine it with `--json`.

`model-check` deliberately runs the existing setup validator, which can send
paid model requests. The two specialist `query` operations use the same sample
questions as their Makefiles; they can call model and data providers. The
interactive client's questions can exercise both experts. Follow task
checkpoints to inspect evidence, citations, release outcomes and audits.

The new `validate` operations perform only the scope reported in their JSON:
configuration checks, local protocol discovery, and read-only corpus checks.
They do not generate answers or call Tavily/Finnhub tools. The CLI's service
probe checks HTTP status; the Python verifier checks the corresponding response
shape as well. The specialist, Orchestrator and client tasks require the platform, so the CLI
checks its readiness before those task commands. The introduction helper
reports configuration/dependency checks. Neither layer is proof of
factual answer quality.

The CLI may use its own summary model around an operation. To keep validation
free of model calls, disable that separate feature before running it:

```bash
insta config set summary.enabled false
```

**Expected:** CLI task narration stops invoking its summary model. This does not
disable the application's model calls during `model-check` or `query`.

Subsequent `insta up` calls reconcile the recorded platform; they do not start
or stop application services, ingest data, or run workshop queries. If updating
an existing stack that already has services running, stop them before changing
the encoder or ingesting. For a fresh stack, `insta task status` should show no
recorded running services after `insta up`.
`insta task status <task-id>` reports task/service state. After the session:

```bash
insta down
```

**Expected:** owned services stop in reverse dependency order, then the CLI
deletes the OpenSearch cluster it provisioned, including its indexed data.
Local source, configuration, input files, and audit files remain. An explicitly
attached cluster is retained. Do not treat `insta down` as a process-only pause.
The existing `insta task stop <task-id>` stops only services exclusively owned
by that task; shared or stack-owned services remain. `insta down` can be called
while services are running; the CLI attempts to stop all owned services before
deleting the cluster. If a stop fails, the CLI returns before calling the
provider deletion API. This is enforced in the CLI's
[`Down` implementation](https://github.com/davidvonthenen/insta-cli/blob/main/internal/cli/lifecycle.go),
not configurable by changing the lab's lifecycle. Resolve the stop failure and
retry `insta down`; preserve the ownership journal. Failure-tolerant deletion
would require a CLI change. Do not remove service records or bypass ownership
checks to force deletion.
Keep task ports available; the CLI will not adopt or stop unrelated processes
occupying them.

### Optional: attach an existing cluster

For an authorized existing HTTPS instance, choose attach mode in a fresh
project or a stack without a recorded owned cluster, then supply its connection:

```bash
insta config set opensearch.mode attach
insta config set OPENSEARCH_HOST
insta config set OPENSEARCH_USER
insta config set OPENSEARCH_PASSWORD
```

**Expected:** the next `insta up` records and uses that connection without
creating a cluster. Set `OPENSEARCH_PORT` if it differs from the source default
of `9200`; keep `OPENSEARCH_SSL=true`. For pre-populated shared workshop indexes,
skip ingestion and run both `validate-corpus` operations before starting any
application services. Set the embedding model to the encoder actually used
by those indexes if it differs from the default. `insta down` stops managed
services and preserves the attached cluster. Do not switch a recorded owned
cluster to attach mode to bypass its teardown contract.

## Use a coding assistant

```bash
insta exec
```

**Expected:** the CLI's coding workflow can read this lab's instructions and
selected task blueprint and receives the resolved application connection in
its child environment. `insta exec -i` opens its native Codex terminal;
`insta exec --task news-agent` supplies the News task context. The inspected
CLI implements Codex; its Claude Code backend remains a stub. Claude Code and
other editors can use the source and instructions directly.

Ask the assistant to read `AGENTS.md` and select either the workshop flow or
the [adaptation workflow](USING_THE_TEMPLATE.md). No repository Skill activation
is required. Prefer declared `insta task` operations in a managed project.
For a custom specialist question, use the existing `python -m src.query
--question ...` from that specialist's directory in the configured environment;
the task runner does not forward arbitrary question arguments. Supply user text
as an argv value, not by constructing a shell or Make expression.

## Direct editor or native session

Open the lab checkout in Codex, Claude Code, or another editor. Point the
assistant at `AGENTS.md`; `CLAUDE.md` delegates to the same instructions.
Prepare the external-inference environment from the lab root:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r support/requirements.txt
python -m pip check
cp -n .env.example .env
```

**Expected:** an isolated environment and a local configuration template;
`cp -n` preserves an existing `.env`. Edit `.env` privately with the existing
OpenSearch connection and provider credentials before proceeding. Use the same
virtual environment in each terminal. A separately opened editor or shell does
not receive a managed stack's provider outputs; use `insta exec` for automatic
connection injection into the coding session. This direct path uses configured
hosted corpora and external inference; the separate
[native local-model guide](references/NATIVE_SETUP.md)
has different infrastructure and ingestion requirements.

```bash
python support/verify_runtime.py introduction
python support/validate_setup.py --native --env-file .env
```

**Expected:** configuration checks and then the explicitly requested paid
model checks. Missing configuration or failed model compatibility must be
resolved before the exercises.

For a newly populated private cluster, run both ingesters from their own
component directories and check both corpora before starting services:

```bash
(cd scripts/news-agent && make ingest)
(cd scripts/financials-agent && make ingest)
python support/verify_runtime.py news-agent --corpus-only
python support/verify_runtime.py financials-agent --corpus-only
```

**Expected:** both indexes have positive counts and a 384-dimensional vector mapping for the default encoder (positive dimensions only for custom encoders). For
shared pre-populated corpora, skip both ingest commands and perform the checks
using the original encoder. Run the existing foreground commands in separate
terminals, each starting at the lab root with the same virtual environment selected:

| Service | Command |
| --- | --- |
| Tavily MCP | `cd scripts/news-agent && make mcp` |
| News Expert | `cd scripts/news-agent && make agent` |
| Finnhub MCP | `cd scripts/financials-agent && make mcp` |
| Financial Expert | `cd scripts/financials-agent && make agent` |
| Orchestrator | `cd scripts/orchestrator-agent && make agent` |
| Interactive client | `cd scripts/client && make client` |

The three configuration loaders preserve exported variables first, then their
existing component `.env` behavior, and now fall back to the lab-root `.env`.
Avoid shared `APP_URL`, `OPENSEARCH_INDEX`, or `AUDIT_LOG_PATH` overrides that
would collapse distinct component endpoints, corpora or logs.

The original [container workshop](tasks/introduction.md) remains available.
Its published image contains a separate code copy; host edits do not change
that copy. Use this native managed/direct path when editing the local
source, or explicitly work inside the container's own checkout. Do not mix
evidence from those two copies when reporting a change as tested.

## Custom corpora and checks

The manifest exposes each expert's existing `ingest` operation for deliberate
use with project source data. The lab contains neither the news CSV nor filing
Markdown. Follow [the adaptation guide](USING_THE_TEMPLATE.md) and each
ingestion source before invoking it. New provisioned clusters require ingestion
before corpus checks and research queries. Ingestion replaces matching source
chunks; the original container/shared-corpus walkthrough skips it.

Offline checks, from the lab root:

```bash
python -m pip install -r support/requirements-test.txt
python scripts/validate_lab.py
python -m unittest discover -s support/tests -p 'test_*.py' -v
```

**Expected:** schema/source/navigation checks and integration regression tests
pass. [VALIDATION_REPORT.md](VALIDATION_REPORT.md) records the verification
performed for the lab and the live checks that remain to run.
