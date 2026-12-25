# AVH Evalscore API

AVH Evalscore is an experimental OpenAPI REST contract for authoring
reproducible LLM evaluations, scheduling their asynchronous execution, and
inspecting immutable results and invocation traces.

This directory contains contract source only. Backend implementation, generated
server stubs, generated clients, Python tooling, and virtual environments belong
to consumer repositories.

## Contract Source

- Root document: `openapi-rest.yml`
- API metadata: `metadata.yml`
- Current version: `0.4.0`
- Base path: `/v1`
- Local server: `http://localhost:8080`
- Authentication: Bearer JWT (`bearerAuth`)

The root document references service and component files under `v1/`. Bundle the
contract before distributing it or passing it to code generators.

## API Scope

| Area            | Resources                                                     |
| --------------- | ------------------------------------------------------------- |
| Evaluations     | Scorecard-based evaluation definitions, single-turn, multi-turn, and trajectory cases, plus JSONL case import/export. |
| Evaluation Runs | Asynchronous runs, immutable result attempts, and cancellation requests. |
| Catalog         | Supported metrics and configured judge and target profiles with their live model catalogues. |
| Health          | Unauthenticated liveness and readiness probes. |

All operations except the health probes are secured by the global Bearer JWT requirement. Error responses
use `application/problem+json` and the shared RFC 9457 Problem Details schema
from `apis/commons/rest/v1/components/errors.yml`.

## Execution Rules

`POST /v1/evaluations/{evaluationId}/runs` captures the current evaluation
definition and its cases, then returns `202 Accepted` while execution proceeds
asynchronously. The resulting run retains its immutable snapshot, and each
result attempt records the target output, weighted aggregate score,
per-metric scores and reasoning, and execution traces.

Each evaluation definition has a `scorecard` containing one or more metrics and
an optional judge. The judge is required when any metric has `requiresJudge`
in `GET /v1/catalog/metrics`; creating or updating an evaluation without it is
rejected with `422`. Scorecards with only deterministic metrics (for example
`EXACT_MATCH`, `PATTERN_MATCH` or `TOOL_PERMISSION`) may omit it, and their judge usage totals are zero. Every
metric has its own threshold, positive weight, and parameters. A scorecard
contains 1 to 100 metrics. The weighted aggregate score
is informational; an attempt passes only when every configured metric meets
its threshold. Trajectory constraints remain an additional required check for
trajectory cases.

Each result attempt has a `status` and a `metricScores` entry for every
configured metric:

- `PASSED` / `FAILED`: every metric was evaluated; `PASSED` means all metrics
  and trajectory constraints passed.
- `ERROR`: the target invocation or at least one metric evaluation failed. The
  aggregate `score` and `passed` are `null`; completed metric results, per-metric
  judge costs and traces are retained, and the failed metric reports its error.

A failing attempt never fails the whole run. A run finishes `COMPLETED` once
every attempt has been processed, and its `summary` counts `passed`, `failed`
and `errored` attempts. `FAILED` is reserved for run-level failures, such as
unavailable configuration or infrastructure errors.

Traces and outputs are persisted in full, bounded only by a service-side
storage safety limit. Run and result listings return previews of at most
5,000 characters for each trace step `input`/`output` and for the result
`output`, flagging shortened content with `truncated` / `outputTruncated`.
`GET /v1/evaluation-runs/{runId}/results/{resultId}/trace` returns the complete
output, target trace, and judge traces for each metric of one attempt.

Trace steps may carry `id`/`parentId` (hierarchy), `status`/`error`,
`usage` (prompt, completion, total and cached tokens), `costUsd`, `ttftMs` and
`toolCalls`. HTTP targets can report the same fields in their response
envelope. Each result exposes `usage.target` and `usage.judge` totals computed
from its traces; judge totals include all metric judge traces. `costUsd` sums
reported costs and is `null` when none is reported.

## Agent Targets and Orchestration

A `LITELLM` target may define sampling `parameters` (`temperature`,
`maxTokens`, `topP`, `seed`) and a `toolset` of simulated function tools. With
a toolset, the target runs as an agent: every tool call is answered with the
first configured response whose `arguments` match the call (each configured
argument must be equal; unlisted arguments are ignored), or with
`defaultOutput`. Unknown tools, invalid JSON arguments and calls without a
matching response are returned to the model as errors and recorded as failed
`TOOL` steps. The loop stops when the model replies without tool calls; if
`maxAgentTurns` model calls (default 5) are reached while tools are still
requested, the attempt is `ERROR` and its trace is kept. No real system is
called, so orchestration is reproducible and has no side effects. The trace
contains an `AGENT` step whose children are the `MODEL` and `TOOL` steps.

Every attempt with a target trace exposes a deterministic `efficiency` report:
model and tool calls, redundant tool calls (same name and arguments as an
earlier call), detected loops (consecutive repetitions of a tool-call
sequence), total tokens, cost, latency and TTFT.

The `AGENT` metric family scores orchestration from the target trace: tool
selection, arguments, permissions, plans, step efficiency, loops and task or
goal completion. `TOOL_CORRECTNESS`, `TOOL_PERMISSION` and
`AGENT_LOOP_DETECTION` are deterministic. `DECISION_QUALITY` asks the judge to
audit every `MODEL` step that requested tools or answered; its metric result
includes a `decisionAudit` with a verdict per step (`OPTIMAL`, `ACCEPTABLE`,
`SUBOPTIMAL`, `WRONG`) and its score is the mean verdict value.
`GET /v1/catalog/metrics` lists the case kinds, fields and parameters each
metric needs.

## Evaluation Case JSONL

`POST /v1/evaluations/{evaluationId}/cases:import` atomically appends cases from
`application/x-ndjson`. Each non-empty line is one JSON case object. Imports are
limited to 5 MiB and 1,000 records. If parsing or validation fails, no cases are
added and the Problem Details response identifies invalid line numbers.

`GET /v1/evaluations/{evaluationId}/cases:export` returns every case as
`application/x-ndjson`, one create-request-shaped JSON object per line. Export
omits server-generated IDs and timestamps, so the file can be imported again;
re-import creates new IDs. Exports larger than the import limits must be split
into several JSONL documents before re-importing. Case records can include
`variables`, `context`, `retrievalContext`, `expectedTools` and `tags`; these
fields are stored even when a target does not currently use them.

## Catalog and Judge Profiles

`GET /v1/catalog/metrics` describes each supported metric's family, case kinds,
required case fields, parameters and judge requirements.
Judge and target profiles are configured in the service environment and never
expose secrets: `GET /v1/catalog/judge-profiles` returns each judge profile and
its provider (`LITELLM`, `OPENAI`, `AZURE_OPENAI` or `OLLAMA`), and
`GET /v1/catalog/target-profiles` returns target profiles by kind. The
`.../{profileName}/models` operations read the model catalogue live from the
provider; an unreachable provider yields status `UNAVAILABLE` with a safe
detail, and HTTP targets yield `UNKNOWN`. When present, the evaluation's `scorecard.judge`
selects a configured judge profile and model; the profile defines the provider,
so the judge does not depend on LiteLLM.

## Health

`GET /health/live` reports that the process is running. `GET /health/ready`
checks dependencies (the database) and returns `503` when one is down. Both are
unauthenticated.

`POST /v1/evaluation-runs/{runId}/cancellations` requests cancellation only for
runs that have not reached a terminal state.

## Validate Locally

Run from the repository root:

```bash
npx --yes @redocly/cli@1.34.20 lint apis/avh-evalscore/rest/openapi-rest.yml

npx --yes @redocly/cli@1.34.20 bundle \
  apis/avh-evalscore/rest/openapi-rest.yml \
  --output /tmp/avh-evalscore-api-0.4.0.yml

openapi-generator-cli validate -i /tmp/avh-evalscore-api-0.4.0.yml
```

The bundle is a single OpenAPI YAML document with resolved references. It is not
generated server code or a client library.
