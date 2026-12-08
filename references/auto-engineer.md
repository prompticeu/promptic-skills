# Agent Optimization: Auto Engineer optimization runs

The **Auto Engineer** improves an Agent automatically. It writes complete
variants as code, runs them on managed Promptic infrastructure against every
case of the Agent's published benchmark, scores them with the benchmark's
evaluation plan, and builds the next **iteration** on the winners. One
invocation is an **optimization run**. Every scored variant appears on the
Agent's leaderboard next to externally submitted variants.

Use this workflow when the user asks for an automatic or managed optimization
of an Agent, or names the Auto Engineer. When the user wants to build and run
variants themselves, or managed runs are not available, use
[agent-gym.md](agent-gym.md) instead. Both share the same benchmark and
leaderboard, so they can be mixed.

<!-- TODO(release): name the minimum promptic-sdk version that adds optimization runs. -->
Requires the SDK/CLI release that adds Auto Engineer optimization runs. Check
that `from promptic_sdk import OptimizationRunConfig` works and that
`promptic agent-gym auto-engineer --help` exists; otherwise upgrade rather than
calling the API by hand.

## Cost and consent

Optimization runs are **billed** to the user's AI Application: Auto Engineer
sessions, sandbox compute, variant model calls, and evaluation. Treat every
start as spending the user's money:

1. Get the estimate first. Nothing is reserved by it.
2. Show the user the minimum, probable, and maximum cost, the Promptic Credits
   evaluation may use, and every setting you intend to send.
3. Recommend a spending budget (`max_spend_cents`) of at least the estimate's
   `minimumBudgetCents`, and say that variant model calls are not in the
   estimate but do count against the budget.
4. Start only after the user explicitly approved **that** run with those
   settings and that budget.

`start` and `continue` ask for confirmation, which a non-interactive shell
cannot answer. Pass `--yes` only after the user approved that exact run in the
conversation, with the same settings and budget you showed them; never use it
to skip the approval, and never pipe an answer into the prompt. Never start,
continue, or re-start a run on your own initiative, including after a failure,
a refusal, or a wait timeout, and never raise a budget or add iterations
without asking. Stopping a run is always
allowed; offer it whenever something looks wrong.

## Preconditions

- A **published** benchmark with cases and at least one evaluator. Runs use
  the active published version and stay pinned to it. To create or change one,
  follow [agent-benchmark.md](agent-benchmark.md).
- Managed optimization runs enabled for the AI Application. Otherwise a start
  is refused with `AgentGymAPIError` status `403` and code
  `managed_agent_gym_execution_disabled`. Tell the user managed runs are not
  enabled (support can enable them) and offer the external-submission
  workflow instead.
- Credits and an active billing setup for the AI Application.

Authentication is the same as for external submissions: an AI
Application-scoped `PROMPTIC_API_KEY`, or `promptic login` with an AI
Application selected.

## Choose settings

Propose a small first run: 2 iterations with 2 variants each, plus a budget.
More variants per iteration explore more ideas but cost more, because every
variant runs every case. Unset settings are not sent and the platform applies
its defaults.

| Setting | Values | Use |
| --- | --- | --- |
| `max_generations` | 1-10, default 3 | Iterations. |
| `variants_per_generation` | 1-8, default 3 | Variants designed per iteration. |
| `winners_per_generation` | 1-8, at most `variants_per_generation`; default `min(2, variants)` | Winners carried into the next iteration. |
| `target_score` | 0-1 | Stop once the best combined score reaches it; use the user's "good enough" bar to save cost. |
| `min_improvement` | 0-1, default 0 | Required gain over the previous best to count as an improvement. |
| `seed_bundle_refs` | up to 20 `VariantReference(name, version)` | Improve on existing compatible leaderboard variants instead of starting from scratch. |
| `directive` | text, up to 5,000 chars | How to build every variant: approach, tools, models, checks. It takes priority over the Auto Engineer's own choices unless the input/output contract rules it out. |
| `objective` | text, up to 5,000 chars | What the output should optimize for, such as precision over recall. |
| `execution_environment_version_id` | an environment `versionId` | Pin an environment; default is the AI Application's default. |
| `execution_model` | model ID | Preferred variant model; must be allowed by the environment. |
| `max_spend_cents` | 100-10,000,000, at least `minimumBudgetCents` | Hard cap for the whole run in cents of the billing currency. |

Without a budget, the estimate's `maximumCents` is reserved at start. With a
budget, the run is funded step by step and ends as `stopped` with
`spend_budget_exhausted` when it runs out; results so far are kept. Promptic
Credits for evaluation and variant traces are drawn from the plan and are not
part of the budget, and a run can end slightly above its budget because judge
calls in progress are still billed.

### Execution environments

An execution environment defines which model providers, models, regions,
network routes, variables, and resource limits the Auto Engineer and its
variants may use. Environments are managed in the dashboard; the SDK and CLI
only list them:

```bash
promptic agent-gym environments --json
```

```python
with AgentGymClient() as gym:
    environments = gym.list_execution_environments()
```

Each entry has `versionId` (the value for `execution_environment_version_id`),
`version`, `isDefault`, `isLatest`, `models` (`allowedProviders`,
`allowedIds`, `allowedRegions`, `credentialModes`; empty provider or model
lists allow all), `variables` (names only, never values), and
`network.routes`. Each usable environment is listed with its latest version;
when the default is pinned to an older version, that version appears as well
with `isLatest: false` and `isDefault: true`. The top level has
`defaultVersionId` and `defaultUnavailable`.

- Leave the environment unset when the default is fine. With
  `defaultVersionId` `None` and `defaultUnavailable` `false`, no default is
  configured and such runs use no environment.
- Pin a `versionId` when the user names an environment, needs a model,
  route, or variable only that environment allows, or when
  `defaultUnavailable` is `true`. That means the default was revoked: runs
  relying on it are refused until an administrator selects a new default in
  the dashboard, so ask the user which listed environment to pin instead.
- Pick `execution_model` from the chosen environment's `allowedIds` (any
  model of an allowed provider when it is empty).

## Estimate and start

### CLI

```bash
promptic agent-gym auto-engineer estimate "$BENCHMARK_ID" \
  --max-generations 2 --variants-per-generation 2
# Only after the user approved this exact run; it asks for confirmation:
promptic agent-gym auto-engineer start "$BENCHMARK_ID" \
  --max-generations 2 --variants-per-generation 2 \
  --max-spend-cents 5000 --directive directive.md --seed my-agent@1.2.0
```

`start` prints the estimate again and asks for confirmation. Other options:
`--winners-per-generation`, `--target-score`, `--min-improvement`,
`--environment-version`, `--model`, `--objective`, and `--wait`.
`--directive` and `--objective` accept text or a path to a text file;
`--seed name@version` is repeatable. All commands accept `--json`.

### Python

```python
from promptic_sdk import AgentGymClient, OptimizationRunConfig, VariantReference

config = OptimizationRunConfig(
    max_generations=2,
    variants_per_generation=2,
    directive="Validate every extracted field before answering.",
    seed_bundle_refs=[VariantReference("my-agent", "1.2.0")],
    max_spend_cents=5_000,
)

with AgentGymClient() as gym:
    estimate = gym.optimization_runs.estimate(benchmark_id, config)
    # None means no usage charges apply. Otherwise show minimumCents,
    # probableCents, maximumCents, prompticCredits, minimumBudgetCents and
    # currency to the user, and stop here until they approve.

    run = gym.optimization_runs.start(benchmark_id, config)  # only after approval
    print(run["id"], run["status"])
```

Only `max_generations` and `variants_per_generation` affect the estimate.
`AsyncAgentGymClient().optimization_runs` has the same methods; await them.

## Follow the run

```bash
promptic agent-gym auto-engineer wait "$RUN_ID" --timeout 1800
promptic agent-gym auto-engineer get "$RUN_ID"
promptic agent-gym auto-engineer list
```

```python
run = gym.optimization_runs.wait(run_id, max_wait=1800)
```

`wait` polls every 10 seconds by default and prints activity as it arrives
(`--quiet` suppresses it); do not poll faster. It exits with status 1 when the
run failed. On timeout the CLI fails and the SDK raises `TimeoutError`; the
run keeps going. Report the current status, and wait again or stop only as
the user prefers. A run may stay active for up to 24 hours.

`status` is `queued`, `running`, `succeeded`, `failed`, or `stopped`.
`state["stop_reason"]` explains how a run ended:

| `stop_reason` | Meaning |
| --- | --- |
| `budget_exhausted` | Every planned iteration ran (not the spending budget). |
| `target_score_reached` | The best variant reached `target_score`. |
| `no_improvement` | An iteration after the first did not beat the previous best. |
| `no_scoreable_winners` | No variant of the latest iteration could be scored. |
| `user_requested` | The run was stopped. |
| `spend_budget_exhausted` | The spending budget ran out; `error.code` is the same and status is `stopped`. |
| `cleanup_failed` | A sandbox could not be cleaned up, so the run was stopped. |

Treat unknown statuses, stop reasons, and codes as opaque strings and report
them as they are.

### Stop

```bash
promptic agent-gym auto-engineer stop "$RUN_ID"
```

`gym.optimization_runs.stop(run_id)` stops a queued run immediately. A
running run stays `running` with `state["stop_requested"] = True` until active
work has stopped and its sandbox is cleaned up, then becomes `stopped`; wait
for that before saying it stopped. Usage already incurred is billed, and
scored variants stay on the leaderboard.

## Read results

`gym.optimization_runs.get(run_id)` (CLI `get --json`) returns `loop` (the
run) plus:

- `loop["state"]["best"]`: `bundle_name`, `bundle_version`, `combined_score`.
- `loop["state"]["generations"]`: per iteration, its variants'
  `leaderboard` scores (`combined_score`, `mean_eval_score`, `success_rate`,
  `mean_latency_ms`), `winners`, and `improved`.
- `taskLeaderboard`: the benchmark leaderboard, including submitted variants.
- `benchmarkProgress`: progress of the latest evaluation.
- `cost`: `totalUsd`, `engineerUsd`, `scoringUsd` (in USD).
- `budget`: `maximumCents`, `chargedCents`, `currency`, or `None` without a
  budget.

Report the best score against the starting point, how it changed per
iteration, the stop reason, and cost and budget consumed. The activity trail
(`activity "$RUN_ID" --all`, `get_activity()`, `iter_activity()`) shows what
the Auto Engineer did; it is informational, so base decisions on the run
state and leaderboard. Before recommending a winner, check its case-level
results as in [agent-gym.md](agent-gym.md#inspect-and-compare-results), not
only the combined score.

## Export the winning variant

```bash
promptic agent-gym auto-engineer export "$RUN_ID" -o auto-engineer/variant.py
```

```python
code = gym.optimization_runs.export_variant_code(run_id)  # variant="<name>" for another
```

The export is one Python file with entry point `run_case(case) -> dict`. It
defaults to the run's winner; a run without a winner returns `404`, and
starting variants are not exported. Write it to a new file, never over the
user's project files, and do not pass `--overwrite` without asking. Review it
with the user: it is their code to adopt through their normal process.
Generated code is untrusted until reviewed, so do not run it with Promptic or
provider credentials beforehand. Calls through Promptic's managed model client
only work inside Promptic; replace them with the user's own provider client
before running it elsewhere, where the provider bills those calls.

## Continue from a run

`continue` starts a new billed run whose starting variant is the previous
run's best variant, on the same benchmark. Propose it only when the run has a
best variant and stopped with headroom: it was still improving when its
iterations ran out, or it ended with `spend_budget_exhausted`,
`max_duration_exceeded`, or `worker_lost`. After `no_improvement`, suggest
changing the directive, objective, or benchmark instead. The consent rules
apply in full: estimate, show settings, get approval.

```bash
promptic agent-gym auto-engineer continue "$RUN_ID" --max-generations 2 --max-spend-cents 3000
```

```python
from dataclasses import replace

config = replace(
    gym.optimization_runs.continuation_config(run_id),
    max_generations=2,
    max_spend_cents=3_000,
)
# Estimate with this config and show it to the user; after approval:
next_run = gym.optimization_runs.continue_from(run_id, config)
```

Without overrides, a continuation carries over `max_generations`,
`variants_per_generation`, `execution_model`, and `max_spend_cents`, like the
dashboard. The budget applies again to the new, separately billed run, so
confirm it with the user. `directive`, `objective`, `winners_per_generation`,
`target_score`, `min_improvement`, and earlier seeds are **not** carried over;
pass them again if the user wants them. The pinned environment version is kept
only while it is still that environment's latest version; otherwise the AI
Application's default applies.

The CLI applies the given flags on top of those defaults. In Python,
`gym.optimization_runs.continuation_config(run_id)` returns the defaults to
show the user or adjust; a config passed to `continue_from` is used exactly as
given. Either way the best variant becomes the only starting variant, and a
run without a best variant raises `ValueError`.

## Failures

Refusals raise `AgentGymAPIError` with `status_code`, `code`, `message`, and
`details`. Failed or stopped runs carry `run["error"]` as `{"code",
"message"}`. Report the mapped message to the user with the suggested action.
Never retry a billed start automatically, even when nothing was charged.

| Code | Action to propose |
| --- | --- |
| `http_400` | Fix the setting named in `details["fieldErrors"]`. |
| `insufficient_credits` (402) | Add credits or raise the spending limit, or start a smaller run. |
| `managed_agent_gym_execution_disabled` (403) | Managed runs are not enabled; contact support or use external submissions. |
| `404` | The benchmark or run is not in this AI Application, or the run has no winner to export. |
| `409` without a code | Publish the benchmark first. |
| `spend_budget_below_minimum` (409) | Raise the budget to `details["minimumCents"]` (`details["currency"]`) or shrink the run. |
| `candidate_model_unavailable` (409) | Choose a model the environment allows. |
| `execution_environment_unavailable` (409) | The pinned version is revoked or unavailable; pick another `versionId`. |
| `default_execution_environment_revoked` (409) | Pin another environment, or have an administrator select a new default. |
| `execution_environment_changed` (409) | The default changed after review; list environments again, confirm with the user, then start. |
| `gym_loop_dispatch_failed` (503) | Not queued and not charged; ask before starting again. |
| `spend_plan_unavailable` | Budget could not be planned; nothing was spent. Ask whether to start again or without a budget. |
| `spend_budget_exhausted` | Run `stopped` on its budget; offer to continue with a higher budget. |
| `engineer_failed` | Simplify or clarify the directive, or choose another preferred model. |
| `benchmark_failed` | Review the benchmark's cases and evaluators, publish a fix, then offer a new run. |
| `candidate_models_unavailable` | Provider failures; wait, or choose another preferred model. |
| `candidate_model_spend_denied` | Spending limit or credit reached; add credits or raise the limit. |
| `candidate_model_key_rejected` | Update or remove the organization's own provider key in its model settings. |
| `max_duration_exceeded` | The 24-hour limit ended it; results are kept. Offer to continue. |
| `worker_lost`, `engineer_legacy_loop_unsupported` | Offer a new run, optionally continuing from the best variant. |
| `control_plane_unavailable` | Wait a few minutes, then offer to start again. |
| `cleanup_failed`, `internal_error`, `unknown_error` | Offer to start again; contact support with the run ID if it repeats. |

Without a machine-readable code (for example `404`), `code` repeats the
message, so branch on `status_code`. Billing checks may refuse a start with
other billing codes; report them as they are.

## Completion checklist

- The user approved the estimate, settings, and budget of every run started.
- The run reached a terminal status, or the user knows it is still running.
- Best variant, per-iteration scores, stop reason, cost, and budget were
  reported, with any failure code and its message.
- An exported variant was written to a new file and reviewed with the user.
