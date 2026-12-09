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
- Current version: `0.2.0`
- Base path: `/v1`
- Local server: `http://localhost:8080`
- Authentication: Bearer JWT (`bearerAuth`)

The root document references service and component files under `v1/`. Bundle the
contract before distributing it or passing it to code generators.

## API Scope

| Area            | Resources                                                     |
| --------------- | ------------------------------------------------------------- |
| Evaluations     | Evaluation definitions and single-turn, multi-turn, and trajectory cases. |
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
result attempt records the target output, score, reasoning, and optional trace.

Each result attempt has a `status`:

- `PASSED` / `FAILED`: the judge scored the attempt against its threshold.
- `ERROR`: the target invocation or the judge failed. `score`, `passed` and
  `reasoning` are `null`, and `errorCode` / `errorMessage` explain the failure.

A failing attempt never fails the whole run. A run finishes `COMPLETED` once
every attempt has been processed, and its `summary` counts `passed`, `failed`
and `errored` attempts. `FAILED` is reserved for run-level failures, such as
unavailable configuration or infrastructure errors.

Traces and outputs are persisted in full, bounded only by a service-side
storage safety limit. Run and result listings return previews of at most
5,000 characters for each trace step `input`/`output` and for the result
`output`, flagging shortened content with `truncated` / `outputTruncated`.
`GET /v1/evaluation-runs/{runId}/results/{resultId}/trace` returns the complete
output, target trace, and judge trace of one attempt.

Trace steps may carry `id`/`parentId` (hierarchy), `status`/`error`,
`usage` (prompt, completion, total and cached tokens), `costUsd`, `ttftMs` and
`toolCalls`. HTTP targets can report the same fields in their response
envelope. Each result exposes `usage.target` and `usage.judge` totals computed
from its traces; `costUsd` sums reported costs and is `null` when none is
reported.

## Catalog and Judge Profiles

`GET /v1/catalog/metrics` describes the metrics an evaluator can apply.
Judge and target profiles are configured in the service environment and never
expose secrets: `GET /v1/catalog/judge-profiles` returns each judge profile and
its provider (`LITELLM`, `OPENAI`, `AZURE_OPENAI` or `OLLAMA`), and
`GET /v1/catalog/target-profiles` returns target profiles by kind. The
`.../{profileName}/models` operations read the model catalogue live from the
provider; an unreachable provider yields status `UNAVAILABLE` with a safe
detail, and HTTP targets yield `UNKNOWN`. `evaluator.profile` references a
judge profile, so the judge does not depend on LiteLLM.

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
  --output /tmp/avh-evalscore-api-0.2.0.yml

openapi-generator-cli validate -i /tmp/avh-evalscore-api-0.2.0.yml
```

The bundle is a single OpenAPI YAML document with resolved references. It is not
generated server code or a client library.
