# Introduction: execution and configuration reference

The [introduction task](../tasks/introduction.md) teaches the original
development-container workshop. [INSTA.md](../INSTA.md) gives the managed or
direct-native path that executes edits in the local source tree.

| Interface | Canonical source | Meaning |
| --- | --- | --- |
| CLI runtime, tasks and lifecycle | [insta.yaml](../insta.yaml) | Existing `insta` manifest v1; Python 3.12; ensures OpenSearch without starting local application services and destroys only owned clusters on teardown. |
| OpenSearch deployment | [deploy-opensearch.json](../deploy-opensearch.json) | Instaclustr request consumed by the existing CLI's OpenSearch provider. |
| Task navigation | [lab.json](lab.json) | Five human task pages and their focused references. |
| Native configuration | [.env.example](../.env.example) | Manual connection and external-model settings for direct sessions, distinct source indexes and loopback ports. |
| Original container | [Compose](../scripts/introduction/docker-compose.yaml) | Published runtime image containing its own source copy. |
| Read-only verifier | [verify_runtime.py](../support/verify_runtime.py) | One positional task ID; JSON with explicit scope, checks and errors. |
| Existing model validator | [validate_setup.py](../support/validate_setup.py) | Captures real SDK parameters; full run can make paid provider requests. |
| Application dependencies | [requirements.txt](../support/requirements.txt) | Existing runtime requirements, unchanged by the integration. |

Managed configuration resolves shell variables, saved stack settings/secrets,
provider outputs/secrets, then manifest defaults. After provisioning, the CLI
supplies `OPENSEARCH_HOST`, `OPENSEARCH_USER`, and `OPENSEARCH_PASSWORD` to managed
child processes along with the provider's port/TLS settings. It does not write
dotenv or export values to the parent shell. Direct Python loads the first
existing explicit/component/root
dotenv file without overriding process variables. See each specialist's
`load_settings()` and the [agent contracts](agent-contracts.md).

Follow [INSTA.md](../INSTA.md) to configure management credentials and run
`insta up` before the managed checks. The new cluster is empty; supply the
news CSV and converted filings, then run their existing ingestion operations
before asking research questions. The original
container walkthrough instead assumes an existing shared corpus and skips
ingestion. Keep those data assumptions separate.

The setup validator's `--skip-models` and `--inspect-model-requests` paths
deliberately return exit `2` when otherwise successful: they are incomplete
readiness checks. Do not convert that into success. The validator's historical
OpenSearch and container checks are disabled in this snapshot, so its success
does not establish corpus availability. The task-specific read-only verifier
checks corpora and protocol discovery after the relevant services start.
Managed tasks also have a CLI platform-readiness preflight, distinct from the
Python helper's reported checks; run `insta up` first.

The verifier's exit `0` means its named checks passed. It does not establish
provider authentication, query-embedding compatibility, retrieved evidence
quality, or a correct released answer. Those require the relevant workshop
exercises. [Troubleshooting](../troubleshooting/introduction.md).
