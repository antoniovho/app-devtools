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
- Current version: `0.9.0`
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
| Experiments     | Multi-variant experiments over one evaluation dataset and their statistical leaderboard. |
| Comparisons     | Evaluation baselines, run-to-run comparisons and quality gate policies. |
| Prompts         | Local registry of prompts with immutable, versioned message templates. |
| Catalog         | Supported metrics and configured judge and target profiles with their live model and prompt catalogues. |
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

## Prompts

`POST /v1/prompts` creates a prompt with a unique name (`409` on conflict) and
its version 1. `POST /v1/prompts/{promptId}/versions` appends an immutable
version with the next number; `PATCH` only changes the name and description.
Each version holds ordered template messages (`system`, `user`, `assistant`)
with `{{variable}}` placeholders, the derived `variables`, an `origin`
(`MANUAL`, `OPTIMIZER`, `IMPORTED`), optional notes, the author (token subject)
and the `contentSha256` of the canonical messages.

A `LITELLM` target may reference a prompt with `prompt`
(`source`, `promptId`, optional `version`):

- `LOCAL`: Evalscore renders the template with the case `variables` (values
  that are not strings are rendered as JSON) and sends its messages before the
  case messages. Scheduling a run fails with `422` when a case lacks a
  template variable.
- `LITELLM`: the gateway of the target profile applies the prompt with the
  pinned version and the case variables. Scheduling fails with `502` when the
  gateway cannot resolve it.

Without `version`, the latest version is resolved when the run is scheduled.
Every run records the resolved version, content and hash in `promptSnapshot`,
so results stay traceable to the exact prompt even if new versions appear.
`GET /v1/catalog/target-profiles/{targetKind}/{profileName}/prompts` and
`.../prompts/{promptId}` browse the gateway registry read-only; profiles that
cannot expose prompts return status `UNKNOWN`.

## Experiments

`POST /v1/experiments` runs the cases and scorecard of one evaluation once per
variant (2 to 10 named targets) and returns `202`. `baselineVariant` names the
reference variant; `repetitions` overrides the evaluation repetitions (1 to 10).
Each variant gets its own run, so prompts are pinned and snapshotted exactly as
in a regular run. The optional `arena.criteria` adds a pairwise arena judged by
the scorecard judge (required): once every run is terminal, the judge picks the
best output among the variants for each case and attempt. `status` is derived
from the runs and the arena (`RUNNING`, `COMPLETED`, `FAILED`).

`GET /v1/experiments/{experimentId}/leaderboard` returns `409` while the
experiment is running. For each variant it reports:

- attempt counts, pass rate, `passAtK` and `passHatK` (`k` = repetitions);
  `ERROR` attempts count as not passed;
- mean score and per-metric means with 95% percentile bootstrap intervals over
  cases (1,000 resamples, seed derived from the experiment id, so the response
  is reproducible); `ERROR` attempts are excluded from scores;
- mean and total target cost, and p50/p95 trace latency;
- Bradley-Terry Elo (`ratingSource` `ARENA` or per-case `SCORE` duels),
  wins/losses/ties and Pareto membership over score, cost and latency;
- `comparison`: paired bootstrap of the score delta against the baseline with
  interval, p-value and significance (null for the baseline);
- `toolConfusion`: expected versus chosen tool counts for cases with
  `expectedTools`.

## Comparisons and Gates

`PUT /v1/evaluations/{evaluationId}/baseline` stores a `COMPLETED` run of the
same evaluation as reference (`409` if not completed, `422` if it belongs to
another evaluation). `PUT .../gate-policy` stores the quality gate:
`minPassRate`, `maxScoreDrop` (absolute), `maxCostIncrease` (relative),
`requiredMetrics` (must pass in every counted attempt) and `errorPolicy`
(`FAIL` counts `ERROR` attempts as failures, `EXCLUDE` ignores them). Both
resources support `GET` and `DELETE`.

`GET /v1/evaluation-runs/{runId}/comparison` compares a run with
`baselineRunId` or, by default, the evaluation baseline. It returns both run
statistics and deltas, per-metric and per-case changes (`REGRESSION`,
`IMPROVEMENT`, `UNCHANGED`, `ADDED`, `REMOVED`), the paired bootstrap
significance and the gate verdict when a policy exists.
`GET /v1/evaluation-runs/{runId}/gate` returns `PASS` or `FAIL` with one check
per rule; checks that cannot be evaluated (no baseline, unknown cost) are
`SKIPPED` and do not fail the gate.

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
  --output /tmp/avh-evalscore-api-0.9.0.yml

openapi-generator-cli validate -i /tmp/avh-evalscore-api-0.9.0.yml
```

The bundle is a single OpenAPI YAML document with resolved references. It is not
generated server code or a client library.


### Phase 8 · prompt optimization (0.8.0)

`POST /v1/prompt-optimizations` accepts `sourceRunId`, optional `metricIds`,
`iterations` (1–10), `maxCandidates` (1–5), and `randomSeed`. The source run must
be COMPLETED with a LOCAL prompt snapshot, a configured scorecard judge, and at
least two distinct cases with failed selected metrics. GEPA reuses the captured
target, cases and weighted scorecard; reflection and mutation use the configured
judge. A remote registry reference must first be imported as a LOCAL prompt to
make its message semantics explicit.

Jobs progress PENDING → RUNNING → COMPLETED/FAILED. GET detail and paginated GET
collection expose their status. The worker has a 30-minute execution deadline;
expired claims can be recovered. Candidate versions are published atomically in
a separate LOCAL prompt, with OPTIMIZER origin and preserved template variables.
Invalid mutations are discarded without invoking the target or publishing a version.
If no valid alternative survives, the base prompt is retained and explicitly reported
by `changedFromBase: false`.
No automatic promotion or improvement claim is made.

`POST /v1/prompt-optimizations/{optimizationId}/experiments` accepts a name and
optional repetitions (1–10). It schedules the original baseline and all candidates
against the **full original dataset and scorecard**, regardless of later evaluation
edits. This is a new experiment on each request; holdout data is still needed for an
independent assessment of generalization.

The phase 6–8 extensions are included in the published 0.9.0 contract. A new
contract PR can be bundled locally for consumer generation before release;
consumers should pin the published version and checksum after publication.

## Phase 9: imported traces

Contract 0.9.0 adds normalized or LiteLLM generic_api chat completion ingestion,
immutable per-batch grouping and content-based deduplication, filtered reads, and
case-to-trace bindings for offline runs. JWT is accepted throughout; an ingestion
key optionally authorizes POST /v1/traces only. Replayed runs expose executionMode
and traceBindings, use one attempt per case and never invoke the target. Judge-based
metrics still require a judge. Failed or empty final responses become ERROR results.

## Consumer documentation

The [Evalscore repository](https://github.com/antoniovho/avh-evalscore) contains the
backend and web workspace. Its READMEs describe installation, contract checksum
pinning, generated server/client code and validation. The frontend documentation
phase adds `docs/user-guide.md` for the evaluation, prompt, calibration and offline
trace workflows; review it with the stacked frontend PRs before merging.

Backend package versions and contract versions are independent. Frontend-only
changes using existing endpoints do not require a contract release. This README
update changes no OpenAPI schemas, generated artifacts or release metadata.
