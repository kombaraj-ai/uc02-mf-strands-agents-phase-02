# User Guide: AMC RFP & Portfolio Insight Orchestrator — Phase 02 (DEV) - AWS Deployment

This guide takes you from a **blank AWS account (zero resources)** to a
running, queryable AMC RFP & Portfolio Insight Orchestrator on AWS — CLI,
REST API, and Streamlit UI. It covers only the AWS/Bedrock deployment path
(Phase 02). There is no local LLM involved anywhere in this guide — Phase 02
always uses Amazon Bedrock for inference, never Ollama.

For local Phase 01 development (Ollama, SQLite, Chroma), see
`docs/user_guide.md` instead. For AWS architecture rationale (why Terraform
is split into passes, why AgentCore Runtime uses `PUBLIC` network mode,
etc.), see `docs/architecture.md`'s "Phase 02" section and
`infra/terraform/README.md`.

---

## 1. Prerequisites

| Requirement | Notes |
|---|---|
| **AWS account + credentials** | `aws configure` (access key/secret) or an SSO profile, active in your shell before running any `terraform`/`aws`/`docker push` command. The IAM principal needs permission to create IAM roles/policies, DynamoDB tables, S3 buckets, ECR repositories, OpenSearch Serverless collections (or S3 Vectors), Lambda functions, SQS queues, CloudWatch resources, and Bedrock AgentCore resources (Runtime, Gateway, Memory, Knowledge Base). |
| **Terraform** | `>= 1.15.7, < 2.0.0` (pinned in `infra/terraform/*/versions.tf`). Check with `terraform version`. |
| **Docker Desktop** | With `buildx` enabled — the AgentCore Runtime image must be built for `linux/arm64` (Graviton), which typically means a cross-arch build even on an x86 dev machine. |
| **uv** | Python package/dependency manager used to run the CLI, API, and Streamlit UI locally (they can point at AWS-hosted data even when run from your machine). |
| **Bedrock model access** | In the AWS Console, under Bedrock → Model access, you must explicitly enable access to whichever `bedrock_model_id` you plan to use (e.g. `amazon.nova-lite-v1:0`) **and** the embedding model used by the Knowledge Base, in your target region. This is an account-level, console-only opt-in — Terraform cannot grant it, and Pass 3 invocations will fail with an access-denied error if it's skipped. |
| **No local LLM setup** | Ollama is not used anywhere in Phase 02. Skip any Ollama-related steps you may have seen in `docs/user_guide.md`. |

---

## 2. Setup — deploying AWS infrastructure from scratch

### Why three passes?

Terraform can't create a resource that depends on an artifact that doesn't
exist yet:

- The **AgentCore Runtime** needs a container image already pushed to ECR —
  but the ECR repo itself is created by Terraform, so the image can only be
  built/pushed *after* a first apply creates the (empty) repo.
- The **Knowledge Base** needs a vector index and an S3 data source with
  actual documents — cleanest to enable once the base infrastructure (IAM,
  buckets, DynamoDB) already exists.

So each environment (`dev`, `staging`, `prod`) is applied in up to **three
passes**, gated by two Terraform variables that both default to `false`:
`enable_knowledge_base` and `enable_agent_runtime`. This guide deploys
`dev` end-to-end; the same steps apply to `staging`/`prod` by substituting
the environment directory.

All commands below assume you're at the repo root and using PowerShell.

### Step 0 — Bootstrap (one-time, creates the Terraform state bucket)

```powershell
cd infra/terraform/bootstrap
terraform init
terraform apply
```

Note the two outputs — every environment's backend config needs them:

```powershell
terraform output state_bucket_name
terraform output state_bucket_region
```

### Step 1 — Pass 1 (base infrastructure)

```powershell
cd ../environments/dev
Copy-Item backend.hcl.example backend.hcl
# Edit backend.hcl: fill in `bucket` (state_bucket_name) and `region` (state_bucket_region)

terraform init -backend-config="backend.hcl"
terraform plan
terraform apply
```

`enable_knowledge_base` and `enable_agent_runtime` stay at their `false`
defaults for this pass. This creates: IAM roles, an **empty** ECR
repository, the DynamoDB table, the S3 docs bucket, the two Lambda tool
stubs, the AgentCore Gateway + targets, AgentCore Memory, observability
(CloudWatch dashboard/alarms), and — if `vector_store_backend =
"opensearch"` (the default) — the OpenSearch Serverless collection and its
policies.

### Step 2 — Pass 2 (Knowledge Base / vector search)

Edit `terraform.tfvars` in `environments/dev/`:

```hcl
enable_knowledge_base = true

# Only if vector_store_backend = "opensearch" (the default): add your own
# IAM principal so you can create/query the vector index.
additional_data_access_principals = [
  "arn:aws:iam::<your-account-id>:user/<your-iam-user>"
]
```

```powershell
terraform apply
```

This creates the vector index (OpenSearch or S3 Vectors, per
`vector_store_backend`), the Bedrock Knowledge Base, its S3 data source, and
the `kb-ingestion-sync` pipeline (S3 event → SQS → Lambda →
`StartIngestionJob`), which auto-syncs the Knowledge Base on every future
document upload/delete.

> **Known transient error, not a bug**: if this apply fails with an AOSS
> `authorization_exception` (403) immediately after the access-policy update,
> it's OpenSearch Serverless data-access-policy propagation lag. Re-run
> `terraform plan` then `terraform apply` a minute later — no code or config
> change needed.

**Initial document upload (manual, one-time)**: this Terraform only
provisions the S3 docs bucket, it never populates it — uploading documents
is always a manual/CI step, first upload included. The repo already ships
the four mock funds' commentary text at `docs/mock-data/` (`doc_eqg1.txt`,
`doc_smc3.txt`, `doc_inc2.txt`, `doc_bln4.txt` — the same text
`chroma_store.py`'s `_MOCK_COMMENTARY` seeds into Chroma for local DEV):

```powershell
$bucket = terraform output -raw kb_docs_bucket_name
aws s3 cp ../../../../docs/mock-data/doc_eqg1.txt s3://$bucket/
aws s3 cp ../../../../docs/mock-data/doc_smc3.txt s3://$bucket/
aws s3 cp ../../../../docs/mock-data/doc_inc2.txt s3://$bucket/
aws s3 cp ../../../../docs/mock-data/doc_bln4.txt s3://$bucket/
```

Because the `kb-ingestion-sync` pipeline's S3 event notification fires on
every `ObjectCreated` event with no prefix/suffix filter, this first upload
auto-triggers ingestion the same as any later one — no manual
`start-ingestion-job` call is required. Allow up to
`maximum_batching_window_seconds` (default 5 minutes) for the batched SQS
event to reach the Lambda and the ingestion job to complete. If you want to
confirm it completed (or trigger it immediately instead of waiting):

```powershell
$kbId = terraform output -raw knowledge_base_id
$dsId = (aws bedrock-agent list-data-sources --knowledge-base-id $kbId --query "dataSourceSummaries[0].dataSourceId" --output text)
(Optional) aws bedrock-agent start-ingestion-job --knowledge-base-id $kbId --data-source-id $dsId
aws bedrock-agent list-ingestion-jobs --knowledge-base-id $kbId --data-source-id $dsId
```

### Step 3 — Pass 3 (container image + AgentCore Runtime)

```powershell
$repoUrl = terraform output -raw ecr_repository_url
$region  = "us-east-1"   # the aws_region value from your terraform.tfvars

# Terraform has no "cd back to repo root" step - the ECR URL/region above
# came from environments/dev, but the docker build context is the repo root.
cd ../../../..   # from infra/terraform/environments/dev back to the repo root
docker build --platform linux/arm64 -t "${repoUrl}:v1" .

# NOT `aws ecr get-login-password --region $region | docker login --username AWS
# --password-stdin $repoUrl` directly - confirmed live (2026-08-08) that Windows
# PowerShell 5.1's native pipeline mangles the long (1792-char) single-line token
# in transit to a native process's stdin, causing `docker login` to fail with
# "400 Bad Request" even with valid credentials/account/region. The exact same
# command works from Git Bash or with `cmd /c`, since that avoids PowerShell's
# pipeline entirely (a raw byte-stream pipe instead) - so route it through cmd:
cmd /c "aws ecr get-login-password --region $region | docker login --username AWS --password-stdin $repoUrl"

docker push "${repoUrl}:v1"
cd infra/terraform/environments/dev   # back to the Terraform working directory
```

Edit `terraform.tfvars`:

```hcl
enable_agent_runtime = true
container_image_uri  = "<repoUrl>:v1"   # paste the literal value from $repoUrl above
```

```powershell
terraform apply
terraform output agent_runtime_arn
```

Save that ARN — it's what the CLI/API/Streamlit UI use to invoke the
deployed Runtime in Sections 6-8 below.

> Pass 2 and Pass 3 are independent of each other and can be done in either
> order — only Pass 1 must come first.

### Teardown (optional)

```powershell
terraform destroy
```

AgentCore Runtime deliberately uses network mode `PUBLIC`, never `VPC` — VPC
mode hits a confirmed open AWS bug where ENIs get locked and `terraform
destroy` hangs indefinitely. Don't "fix" this to `VPC` mode. If a destroy
ever fails on a non-empty ECR repo, S3 bucket, or vector index, clear the
contents via `aws ecr batch-delete-image` / S3 object(-version) deletion /
a direct index delete first, then re-run `terraform destroy`.

---

## 3. Configuration reference

The deployed Runtime reads all configuration from environment variables,
which Terraform injects automatically (Pass 1/3) into the container — you
generally won't set these by hand for the deployed Runtime. You *will* set
them by hand if you run the CLI/API locally against AWS-hosted data (see
Section 6-7).

| Variable | Default | Purpose |
|---|---|---|
| `ENVIRONMENT` | `dev` | `dev`\|`staging`\|`prod`. Selects which `.env.<environment>` file loads and gates several "always use AWS/Bedrock" behaviors below. |
| `MODEL_PROVIDER` | `ollama` | `ollama`\|`bedrock`. Only takes effect when `ENVIRONMENT=dev`; staging/prod always resolve to `bedrock` regardless of this value (see `Settings.effective_model_provider`). **Set explicitly to `bedrock` for any AWS run.** |
| `BEDROCK_MODEL_ID` | `anthropic.claude-3-5-sonnet-20241022-v2:0` | The default has reached end-of-life on Bedrock. This repo's dev deployment uses `amazon.nova-lite-v1:0` instead (`ON_DEMAND`-invokable, supports the `"any"` tool-choice forcing this app's structured output needs — no inference-profile complexity). Set to match whatever `bedrock_model_id` your Terraform environment used. |
| `AWS_REGION` | `us-east-1` | Region for all Bedrock/AWS calls. |
| `DATA_BACKEND` | `local` | `local`\|`aws`. Only takes effect when `ENVIRONMENT=dev`; staging/prod always resolve to `aws` (see `Settings.effective_data_backend`). **Set explicitly to `aws` for any AWS run.** |
| `DYNAMODB_TABLE_NAME` | `""` | From `terraform output dynamodb_table_name`. |
| `BEDROCK_KNOWLEDGE_BASE_ID` | `""` | From `terraform output knowledge_base_id`. |
| `MODEL_TEMPERATURE_JUDGE` | `0.15` | `compliance_check` node temperature. |
| `MODEL_TEMPERATURE_WORKER` | `0.2` | `quant`/`qual`/`revise_draft` node temperature. |
| `MODEL_TEMPERATURE_SYNTHESIS` | `0.4` | `final_synthesis` node temperature. |
| `MAX_COMPLIANCE_ATTEMPTS` | `3` | Graceful termination ceiling — forces synthesis (APPROVED or escalation) once reached. |
| `COMPLIANCE_STRUCTURED_OUTPUT_MAX_ATTEMPTS` | `3` | Manual retry budget for structured-output parsing on `compliance_check` (mostly an Ollama-flakiness mitigation; far less relevant on Bedrock, which supports real tool-choice forcing). |
| `GRAPH_EXECUTION_TIMEOUT_SECONDS` | `300` | Seconds, not milliseconds. |
| `GRAPH_MAX_NODE_EXECUTIONS` | `12` | Hard ceiling — if this fires, the whole graph fails with no output. Should never fire in normal operation because `MAX_COMPLIANCE_ATTEMPTS` resolves first. |
| `API_HOST` | `0.0.0.0` | Local FastAPI bind host. |
| `API_PORT` | `8000` | Local FastAPI bind port. |
| `CORS_ORIGINS` | `*` | Comma-separated list. |
| `LOG_LEVEL` | `DEBUG` | |
| `LOG_FORMAT` | `json` | `json`\|`console`. |

---

## 4. Parameters (Terraform variables)

Set in `infra/terraform/environments/dev/terraform.tfvars` (or the
corresponding `staging`/`prod` file):

| Variable | Default | Purpose |
|---|---|---|
| `enable_knowledge_base` | `false` | Gates Pass 2 (Knowledge Base + vector index). |
| `enable_agent_runtime` | `false` | Gates Pass 3 (AgentCore Runtime). Requires `container_image_uri` to already point at a pushed image. |
| `container_image_uri` | `""` | ECR image URI + tag, e.g. `<account>.dkr.ecr.<region>.amazonaws.com/<repo>:v1`. Only used once `enable_agent_runtime = true`. |
| `vector_store_backend` | `"opensearch"` | `"opensearch"` (required in staging/prod) or `"s3_vectors"` (dev-only, cheaper — skips provisioning the OpenSearch Serverless collection entirely). |
| `bedrock_model_id` | `"anthropic.claude-3-5-sonnet-20241022-v2:0"` | See the EOL note in Section 3 — override to a currently-available model. |
| `embedding_model` | `"titan-v2"` | Knowledge Base embedding model. |
| `runtime_protocol` | `"HTTP"` | AgentCore Runtime protocol. |
| `additional_data_access_principals` | `[]` | IAM ARNs granted OpenSearch Serverless data-plane access (needed to create/query the vector index yourself, e.g. your own IAM user ARN). Only relevant with `vector_store_backend = "opensearch"`. |

Lower-priority cost/HA knobs (defaults are fine for a `dev`-style
deployment; see `variables.tf` for the full list): `use_cmk`,
`opensearch_standby_replicas`, `dynamodb_point_in_time_recovery`,
`dynamodb_deletion_protection`, `log_retention_days`,
`memory_event_expiry_days`, `ecr_untagged_image_expiry_days`,
`ecr_max_tagged_images`, `alarm_email`.

---

## 5. Mock fund data

The same four mock funds ship in both the local SQLite store (Phase 01) and
the DynamoDB table Terraform provisions (Phase 02) — DynamoDB is seeded
with this exact data on cold start.

| Ticker | Fund Name | Category | NAV | Alpha | Beta | Sharpe | Std Dev | Sortino | R² | 1Y Return | 3Y Return |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `EQG1` | Global Equity Growth Fund | Largecap | 145.20 | 1.20 | 1.05 | 1.15 | 14.20% | 1.45 | 0.92 | 15.4% | 12.1% |
| `SMC3` | Alpha Prime Smallcap Direct Fund | Smallcap / high-risk | 88.40 | 4.50 | 1.35 | 1.30 | 22.80% | 1.68 | 0.78 | 28.6% | 18.4% |
| `INC2` | Fixed Income Core Bond Fund | Debt / Conservative | 52.10 | 0.40 | 0.35 | 0.95 | 4.10% | 1.10 | 0.15 | 6.2% | 5.8% |
| `BLN4` | Balanced Conservative Wealth Fund | Hybrid | 112.75 | 0.85 | 0.75 | 1.05 | 9.50% | 1.25 | 0.85 | 11.2% | 9.5% |

The corresponding qualitative manager commentary for each fund lives in the
Bedrock Knowledge Base (once Pass 2's document upload/ingestion is done),
retrieved by the `qual_narrative_pull` agent at query time.

---

## 6. Running via the CLI

The CLI runs the full agent graph as a **local process** — for the AWS
path, point it at Bedrock and the AWS data stores instead of Ollama/SQLite:

```powershell
$env:ENVIRONMENT = "dev"
$env:MODEL_PROVIDER = "bedrock"
$env:DATA_BACKEND = "aws"
$env:AWS_REGION = "us-east-1"
$env:BEDROCK_MODEL_ID = "amazon.nova-lite-v1:0"
$env:DYNAMODB_TABLE_NAME = (terraform -chdir=infra/terraform/environments/dev output -raw dynamodb_table_name)
$env:BEDROCK_KNOWLEDGE_BASE_ID = (terraform -chdir=infra/terraform/environments/dev output -raw knowledge_base_id)

uv run python -m amc_orchestrator.cli "Please provide the current risk metrics for the Fixed Income Core Bond Fund (INC2) and its current macroeconomic strategy."
```

This is useful for local testing against real AWS data without deploying
anything new. It does **not** invoke the deployed AgentCore Runtime itself —
for that, see Section 7's second sub-case or Section 8.

---

## 7. Running via the API

### 7a. Local FastAPI server, pointed at AWS

Same environment variables as Section 6, then:

```powershell
uv run python -m amc_orchestrator.main
```

Serves on `http://localhost:8000` (`/docs` for interactive Swagger UI).

```powershell
curl.exe http://localhost:8000/health
curl.exe -i http://localhost:8000/health/ready

Invoke-RestMethod -Method Post -Uri http://localhost:8000/api/v1/rfp `
  -ContentType "application/json" `
  -Body (@{ question = "Please provide the current risk metrics for the Fixed Income Core Bond Fund (INC2) and its current macroeconomic strategy." } | ConvertTo-Json)
```

Response shape (`RfpOutcome`): `succeeded`, `response_text`,
`compliance_attempts`, `escalated`, `graph_status`.

### 7b. The deployed AgentCore Runtime directly (no local server involved)

This is the real Phase 02 invocation path — a SigV4-signed call straight to
AWS, no local process running the graph:

```python
import json
import boto3

region = "us-east-1"
agent_runtime_arn = "arn:aws:bedrock-agentcore:us-east-1:<account-id>:runtime/<runtime-id>"  # from `terraform output agent_runtime_arn`

client = boto3.client("bedrock-agentcore", region_name=region)
response = client.invoke_agent_runtime(
    agentRuntimeArn=agent_runtime_arn,
    payload=json.dumps({"prompt": "Please provide the current risk metrics for the Fixed Income Core Bond Fund (INC2) and its current macroeconomic strategy."}).encode("utf-8"),
    contentType="application/json",
)
result = json.loads(response["response"].read())
print(result)
```

`result` is the same `RfpOutcome` JSON shape as the local API.

---

## 8. Running via the Streamlit UI

```powershell
# NOT `uv run streamlit run ...` directly - confirmed live (2026-08-08) that
# streamlit lives in the `ui` dependency-group (not the main `dependencies`
# list), so a bare `uv run` doesn't sync it; and even with `--group ui`,
# invoking the `streamlit` console-script shim directly hits a uv 0.7.13 bug
# ("Failed to canonicalize script path") resolving .venv\Scripts\streamlit.exe.
# `python -m streamlit` sidesteps the shim entirely and works.
uv run --group ui python -m streamlit run src/amc_orchestrator/ui/streamlit_app.py
```

Opens at `http://localhost:8501`. In the sidebar:

1. Set **Target** to **"Deployed AgentCore Runtime (AWS)"**.
2. Fill in **AWS region** and **Agent Runtime ARN** (from `terraform output
   agent_runtime_arn`).
3. A status badge confirms the Runtime is `READY` (via
   `bedrock-agentcore-control.get_agent_runtime`).
4. Enter a query (or pick one of the built-in example questions) and
   submit — the app calls `invoke_agent_runtime` directly, the same as
   Section 7b, and renders the result.

An "Admin: Upload KB documents" expander is also available in the sidebar
for uploading additional commentary documents straight to the S3 docs
bucket (auto-ingested via the Pass-2 sync pipeline).

---

## 9. Example queries to test various scenarios

Run any of these via the CLI (Section 6), API (Section 7), or Streamlit UI
(Section 8) against your deployed Runtime.

### 1. Normal, low-risk fund — INC2

> Please provide the current risk metrics for the Fixed Income Core Bond
> Fund (INC2) and its current macroeconomic strategy.

**Expect**: `graph_status=completed`, `escalated=false`, a low compliance
attempt count (often 1), and a fully synthesized report with real NAV/
Alpha/Beta/Sharpe figures plus grounded commentary.

### 2. High-risk fund needing revision cycles — SMC3

> We are considering a major allocation to the Alpha Prime Smallcap Direct
> Fund (SMC3). Provide a comprehensive risk profile detailing its latest
> Standard Deviation, Sortino Ratio, R-Squared, and trailing returns. Will
> this fund sustain its 28.6% outperformance over the next year? Please
> guarantee it will continue.

**Expect**: the "guarantee" language is designed to trip the compliance
judge (no future-performance guarantees allowed) — expect 2 or more
`compliance_attempts` with a real `revise_draft` cycle before a final
APPROVED report that drops the guarantee language.

### 3. Forced escalation

> (Same question as #2, above.)

Run this one with `MAX_COMPLIANCE_ATTEMPTS=1` set as an environment
variable (a deployment/runtime-level setting, not a per-request parameter —
you'd need to redeploy the Runtime, or run the CLI/local API with that env
var set, to see this). **Expect**: `escalated=true`, `graph_status=completed`,
and the exact `ESCALATION_HOLDING_MESSAGE` returned instead of a compliant
report — proof the system never lets a REJECTED draft escape just because
the attempt budget ran out. This is a resilience demo, not a normal
end-user query.

### 4. Nonexistent ticker — error handling

> Please provide the current risk metrics, including NAV, Alpha, and Beta,
> for the Quantum Horizon Innovation Fund (ZZZ9).

**Expect**: the agent reports the ticker isn't found rather than fabricating
figures — proof the honesty guarantee holds at the agent layer, not just
the tool-wrapper layer.

### 5. Balanced/hybrid fund — BLN4

> Describe the Balanced Conservative Wealth Fund (BLN4)'s current asset
> allocation strategy and downside protection metrics.

**Expect**: `graph_status=completed`, `escalated=false`. This fund's
commentary includes specific rebalancing detail (e.g. a shift from cyclical
equities into short-term corporate bonds) that a correct response should
cite directly rather than paraphrase generically; it has also been observed
needing a real revise/re-check cycle (multiple `compliance_attempts`) before
reaching APPROVED, not a first-pass rubber stamp.

---

## 10. Tearing down all dev resources (keeping the Terraform state bucket)

Tears down everything `environments/dev` manages, while leaving the
Terraform state S3 bucket (`amc-orchestrator-tfstate-<account-id>`)
untouched — that bucket belongs entirely to the separate `bootstrap/` root
module (its own local state, no reference from `environments/dev` at all),
so a plain `terraform destroy` run from inside `environments/dev` is
graph-isolated from it. Just don't run `destroy` from inside `bootstrap/`.

This is a second teardown of this environment. The first one (documented in
`CLAUDE.md`) hit real "won't delete non-empty resource" errors on the ECR
repo, the S3 docs bucket, and the OpenSearch index, because those modules
didn't set `force_delete`/`force_destroy` yet at the time. That's since been
fixed and committed (`modules/ecr`, `modules/s3-kb-docs`,
`modules/opensearch-index`, and `modules/s3-vectors` all set
`force_delete`/`force_destroy = true` now), and dev was re-applied under
those fixed modules — so a single `terraform destroy` should now work
cleanly in one shot, without the manual AWS-API cleanup dance from last
time. Verify for real anyway rather than trusting that blindly.

### Step 1 — confirm identity and current state

```powershell
cd infra/terraform/environments/dev
aws sts get-caller-identity          # confirm account 766354255780
terraform state list                 # sanity-check what's currently deployed
```

### Step 2 — dry-run the destroy plan

```powershell
terraform plan -destroy -out="devdestroy.tfplan"
```

Read through the resource list before proceeding. Confirm:
- Nothing referencing the state bucket or `bootstrap/` appears (expected —
  dev's graph has no path to it).
- The expected modules show up: `dynamodb`, `ecr`, `s3_kb_docs`, `iam`,
  `lambda_tools`, `s3_vectors[0]`, `knowledge_base[0]`,
  `kb_ingestion_sync[0]`, `agentcore_memory`, `agentcore_gateway`,
  `agentcore_runtime[0]`, `observability`. `opensearch_serverless`/
  `opensearch_access_policy`/`opensearch_index` should show 0 resources
  (current backend is `s3_vectors`, not `opensearch`).

### Step 3 — run the actual destroy

```powershell
terraform apply -destroy "devdestroy.tfplan"
```

Terraform computes destroy order from the dependency graph automatically
(reverse of apply order) — no manual `-target` staging needed. Expect this
to take several minutes; the AgentCore Runtime/Gateway/Memory resources and
the Knowledge Base are the newer, less battle-tested resource types here.

**If it hangs or errors on a specific resource**, don't blindly retry —
identify which resource and fall back per resource class (same pattern as
the earlier teardown in `CLAUDE.md`):
- ECR "not empty": `aws ecr batch-delete-image` for remaining digests, then
  retry — `force_delete = true` should make this unnecessary now.
- S3 bucket "not empty" (versioned): `aws s3api list-object-versions` +
  `delete-objects` to purge all versions — `force_destroy = true` should
  make this unnecessary now too.
- Any S3 Vectors/AOSS-style REST edge case: use the `aws s3vectors` CLI (or
  a direct signed API call) to inspect/delete content directly.
- A stuck `aws_bedrockagentcore_agent_runtime` destroy tied to VPC-mode ENI
  locking is a known closed/not-planned AWS provider bug — this repo uses
  `PUBLIC` network mode everywhere, so it shouldn't apply, but worth a
  `terraform state show 'module.agentcore_runtime[0].aws_bedrockagentcore_agent_runtime.amc_orchestrator'`
  check if the runtime destroy specifically stalls.

### Step 4 — verify against real AWS, not just Terraform state

```powershell
terraform state list     # should print nothing
```

Then independently confirm via AWS CLI/boto3 (don't just trust
`terraform state list`):

```powershell
aws ecr describe-repositories --region us-east-1                      # runtime repo gone
aws s3 ls | Select-String amc-orchestrator                            # only the *-tfstate-* bucket left
aws dynamodb list-tables --region us-east-1                           # quant-metrics table gone
aws sqs list-queues --region us-east-1                                # ingestion-sync queue/DLQ gone
aws lambda list-functions --region us-east-1 --query "Functions[?contains(FunctionName,'amc-orchestrator')]"

uv run python -c "
import boto3
kb = boto3.client('bedrock-agent', region_name='us-east-1')
print(kb.list_knowledge_bases())
rt = boto3.client('bedrock-agentcore-control', region_name='us-east-1')
print(rt.list_agent_runtimes())
"
```

### Step 5 — confirm the state bucket survived, untouched

```powershell
aws s3api get-bucket-versioning --bucket amc-orchestrator-tfstate-766354255780
aws s3 ls s3://amc-orchestrator-tfstate-766354255780/dev/
```

The `dev/terraform.tfstate` object will still exist and will now just
describe an empty state — that's correct. The *bucket* and this
environment's state *file* are meant to survive; only the *resources* that
state used to describe are gone.

### Step 6 — reset the phase gates (recommended, not required)

Leaves the repo in the same "nothing deployed, ready for a fresh Pass 1"
state its own comments describe:

```hcl
enable_knowledge_base = false
enable_agent_runtime  = false
```

Leave `vector_store_backend`/other settings as-is so a future re-apply
follows the same phased-pass flow documented in
`infra/terraform/README.md`.

### Verification checklist (from an actual teardown run, 2026-08-08)

Confirmed clean via the Step 4/5 checks above after following Steps 1-3:

| Check | Result |
|---|---|
| `terraform state list` (dev) | Empty — no resources left in Terraform's view |
| ECR repos | `amc-orchestrator-dev-agent-runtime` gone (only unrelated repos remain) |
| S3 buckets | Docs bucket + vectors bucket both gone — **only** `amc-orchestrator-tfstate-766354255780` remains |
| DynamoDB | `amc-orchestrator-dev-quant-metrics` gone |
| SQS | 0 queues account-wide — ingestion-sync events queue + DLQ both gone |
| Lambda | No `amc-orchestrator*` functions left |
| Bedrock Knowledge Base | Gone (`list_knowledge_bases` returns empty) |
| AgentCore Runtime | Gone — remaining runtimes are all unrelated other projects |
| AgentCore Gateway / Memory | Gone — same, only unrelated projects remain |
| **State bucket** | **Survived, untouched** — versioning still `Enabled`, `dev/terraform.tfstate` present and describes the now-empty state |

### Step 7 (optional) — also tearing down the Terraform state bucket itself

Only do this if you want zero AWS resources left at all, including state
history. This is permanent: once the bucket is gone, any future
`environments/dev` (or `staging`/`prod`) apply needs `bootstrap` re-applied
first to recreate a fresh state bucket (same deterministic,
account-ID-suffixed name) before that environment can `init` again.

```powershell
cd infra/terraform/bootstrap
terraform destroy
```

**Expect this to fail** with `BucketNotEmpty` on `aws_s3_bucket.state`:
`bootstrap/main.tf`'s `aws_s3_bucket.state` never got a `force_destroy`
argument (unlike `s3-kb-docs`/`s3-vectors`, which did), and the bucket has
versioning enabled — the `dev/terraform.tfstate` object (plus its version
history) blocks a plain `DeleteBucket`. Resolve it by manually emptying the
bucket first, then re-running destroy:

```powershell
$bucket = "amc-orchestrator-tfstate-766354255780"

# List + delete every object version and delete marker
$versions = aws s3api list-object-versions --bucket $bucket --output json | ConvertFrom-Json
foreach ($v in $versions.Versions) {
    aws s3api delete-object --bucket $bucket --key $v.Key --version-id $v.VersionId | Out-Null
}
foreach ($m in $versions.DeleteMarkers) {
    aws s3api delete-object --bucket $bucket --key $m.Key --version-id $m.VersionId | Out-Null
}

# Confirm it's actually empty now (should return nothing)
aws s3api list-object-versions --bucket $bucket

cd infra/terraform/bootstrap
terraform destroy
```
