# Author an Agent benchmark

Use this reference when the user needs to create or revise the benchmark used
by Agent Optimization. A benchmark is the stable test contract shared by every
variant: the Agent goal, input and output contracts, representative cases, and
evaluation plan.

Design the benchmark before implementing variants. During an optimization
cycle, keep its published version fixed so a score change reflects the Agent
architecture rather than a changed test.

## Define the Agent contract

Write the **goal** as the outcome the Agent must accomplish and the important
constraints on a successful result. Do not prescribe one implementation when
different architectures should be allowed to solve the task differently.

The **Input schema** is the Agent's request contract. It defines the named data
and files every variant receives. The **Output schema** is its result contract.
It defines structured values and generated-file fields that a successful
variant may return. Both are JSON object schemas.

Use `"x-promptic-type": "file"` on a schema field containing files. Declare a
generated artifact in the Output schema and return it with the same field path;
do not treat output files as unrelated attachments.

Across input and expected output, each case supports at most 10 files. Each file
may be at most 25,000,000 bytes, and their combined size may be at most
100,000,000 bytes. Validate these limits before uploading or importing cases.

Only add an Output schema when the result has a meaningful stable structure.
Do not invent fields merely to make a subjective task look deterministic.

## Create representative cases

Cases should cover normal requests, difficult edge cases, and failures that
matter to the user. Include enough variation to distinguish architectures,
not only examples the current implementation already handles.

Each case can contain:

- `input`: the concrete values and files supplied to the Agent;
- `output`: the expected structured values or files, when there is a useful
  canonical answer; and
- `expected_behavior`: case-specific prose describing what a successful Agent
  should do when exact expected output is insufficient.

Use `expected_behavior` for case-specific requirements such as which ambiguity
to resolve, what must be cited, which constraint matters, or what safe behavior
is expected. It is especially useful when several outputs can be valid. Keep
the shared scoring policy in the evaluator instructions instead of copying the
same rubric into every case. Expected output and expected behavior can coexist.

Never expose expected output or expected behavior to the Agent callback. They
are evaluation evidence, not runtime input.

Neither field creates a score by itself. The configured evaluators determine
which expected values and behaviors they inspect and how those become scores.
Likewise, a schema validates the contract; it is not an evaluation plan.

## Choose evaluators

Use the simplest evaluator that measures the intended outcome reliably.

| Evaluator | Use it when | Required setup |
| --- | --- | --- |
| `ClassificationF1` | One or more Output-schema enum fields contain categorical labels and class-level precision/recall matters. | List the enum field paths. Cases need expected values for them. |
| Targeted checks: `ExactMatch`, `ContainsText`, `SemanticSimilarity`, `AIJudge` | An Output field, or the whole response, can be compared with its expected value using one method. | Add one check per field to score, each with its own `field` path, name and weight; omit `field` to score the whole response. `AIJudge` takes optional `instructions`. Repeatable, up to 64 per benchmark with unique names. |
| `CodeFunction` | A deterministic rule decides correctness: totals that must add up, fields that depend on each other, required formats, or checks that need no expected value. | Write `score(row)` in Python or JavaScript; set the score range when raw scores are not 0–1. Repeatable, up to 16 per benchmark with unique names. |
| `VerifierAgent` | Success requires the most flexible, holistic inspection of outputs, generated files, case requirements, or traces. | Define one to eight explicit metrics with instructions and optional scoring weight or threshold, select evidence, and set an investigation budget when the default is unsuitable. |
| `ExpectedBehaviorJudge` | Tool selection, execution order, retries, or other case-specific trace behavior is itself part of correctness. | Write Expected Behavior on each relevant case and ensure variants submit trace IDs. Optionally select a model and configure the fixed `behavior_compliance` metric binding. |

Choose the least complex evaluator that can measure the requirement:

1. Choose `ClassificationF1` for categorical enum fields measured across a
   representative case set.
2. Add one targeted check per Output field when the Output contract
   identifies the values to check and each field can be compared with its
   expected value.
3. Add a `CodeFunction` when a rule spans several fields or inputs, or needs
   arithmetic or a format check, that no single comparison expresses.
4. Add `ExpectedBehaviorJudge` when a case has a narrow execution requirement
   that must be verified from its trace.
5. Choose `VerifierAgent` when evaluation requires a multi-step investigation
   across files, outputs, expected evidence, or traces.

Judge model selection: evaluators that call an LLM judge (`FieldLevelJudge`,
`VerifierAgent`, and `ExpectedBehaviorJudge` each accept an optional `model`)
may take an explicit judge model, but only models marked `judgeEligible` in the
AI Application's
available-model list can be used. Discover them with `client.models.list()` (or
`promptic models list`) and choose an `id` whose `judgeEligible` is `true`; omit
the model to use the evaluator default. On create, update, and revision-draft
writes, an explicit non-eligible model is rejected with HTTP 400 and code
`invalid_judge_model`, and the error lists the valid model IDs.

### Classification F1

F1 is deterministic and aggregates precision and recall across the benchmark.
Use it for intent, document type, routing, policy category, and similar enum
outputs, especially when class frequencies are imbalanced. Each selected field
needs an expected enum value in every relevant case.

Do not use F1 for generated text, arbitrary extracted strings, continuous
values, or explanations. It measures whether the category is correct, not why
the Agent chose it or whether its execution was appropriate.

### Targeted checks

A targeted check scores one Output field, or the whole response, with one
method, and reports its own score and weight. Use one check per field when the
structured Output contract makes failures decomposable:

| Check | Method | Use it for |
| --- | --- | --- |
| `ExactMatch` | 1 when equal, else 0. Numbers use a small tolerance; lists score the overlap of exactly equal items as F1, in any order. No model call. | IDs, enums, numbers, booleans, and lists of these |
| `ContainsText` | 1 when the expected text appears, ignoring case and surrounding whitespace. No model call. | Required phrases, citations, URLs |
| `SemanticSimilarity` | Embedding similarity from 0 to 1; lists pair items by content, in any order, as a soft F1. Shown as Embedding Similarity. | A cheap, approximate signal for free text |
| `AIJudge` | A model judges whether the value conveys the same essential information as expected, from 0 to 1. Optional `instructions` add domain rules; `model` picks a judge model. | Text, objects, or lists whose correctness needs interpretation |

Embedding similarity is approximate: a negation or a wrong number in otherwise
identical text still scores high, so use `AIJudge` when correctness matters.
`field` is a dotted path such as `vendor.name`; paths into list items such as
`line_items[].amount` are rejected, so target the list (`line_items`) instead.
Object fields are not checked as a whole; add a check per field inside them, or
an `AIJudge` on the object. Omit `field` to compare the whole response. A field
the output omits scores that case 0. Fields with no check are not scored.

This is preferable to holistic judging when it can express the contract: it is
cheaper, easier to calibrate, and reveals exactly which output field regressed.
The dashboard's **Check all fields** adds a default check for every Output
field without one (Exact Match for enums, numbers, integers, booleans and lists
of discrete values; AI Judge for text and other lists).

`FieldLevelJudge` (`field_level_judge`, shown as Schema match) is deprecated.
The SDK warns when one is constructed and rejects it before sending
(`deprecated_evaluator_kind`), and the API rejects adding or changing one.
Agents that already have one keep scoring and may remove it. Never recommend it
or the `FieldScoring` helper for new work. To migrate, replace it with one
targeted check per field it scored: `exact`/`array_exact` becomes `ExactMatch`,
`embedding`/`array_similarity` becomes `SemanticSimilarity`, `contains` becomes
`ContainsText`, and `judge`/`array_judge` becomes `AIJudge` with the field's
judge instructions as `instructions`; carry the field weights over. The
dashboard's **Convert to field checks** does the same, and an API rejection
carries the converted list in `replacement.evaluators`. Settings on paths
inside list items do not carry over.

### Code Function

`CodeFunction` scores each case with a deterministic `score(row)` function in
Python or JavaScript that runs in the platform sandbox, never in the client.
Use it for business rules a field comparison cannot express: line items that
must sum to a total, an end date after a start date, an ID format, a value that
depends on the input, or a requirement that has no expected value at all. It
makes no model call, so it is cheap and repeatable; add one function per rule
so each regression stays diagnosable.

The row holds native JSON values, not text:

| Key | Value |
| --- | --- |
| `id` | Test case identifier |
| `inputs` | The case inputs, always an object keyed by input name |
| `output` | The submitted Agent output, shaped by the Output schema |
| `expected_output` | The case's Expected Output object, or `None`/`null` |
| `expected_behavior` | The case's Expected Behavior text, or `None`/`null` |

Return a finite number or `{"score": number, "reason": str}`. Raw scores are
normalized to 0–1 with `scale_min`/`scale_max` (default 0 and 1) and the
`reason` is shown with each case result. A runtime error, invalid return value,
or timeout fails only that case, with a safe error code, exception type and
line; invalid source or a missing `score` fails every case of that evaluator.
Mark it `required=True` only when a case it cannot score should make the run
ineligible; a low score never counts as a failure.

Generated files reach `output` as artifact references, not file contents, and
execution traces are not passed; use `VerifierAgent` or `ExpectedBehaviorJudge`
for those. Source is limited to 64 KiB, and imports, network, filesystem,
subprocesses and provider credentials are unavailable. Sandbox compute is
billed per batch of up to 100 cases. Probe the function on one sample case
before saving it; see [code-evaluators.md](code-evaluators.md).

Requires a platform deployment with Agent Optimization code functions and
`promptic-sdk` 1.9.0 or later. Check that `from promptic_sdk import CodeFunction`
works before using it, and never promise that an open PR has reached the hosted
service or PyPI.

### Expected Behavior Judge

This is a focused preset, not a general-purpose judge. It inspects the case
input, that case's Expected Behavior, and the submitted execution trace, then
returns the fixed `behavior_compliance` metric. Use it for requirements such as
calling a required tool, inspecting a complete input, validating before a side
effect, ordering actions correctly, or retrying only under stated conditions.

Do not add it merely because traces exist. If several execution paths are
equally valid or only the final result matters, evaluate the outcome instead.
Cases without a concrete execution requirement do not benefit from generic
Expected Behavior prose.

### Verifier Agent

The Verifier Agent is an agent-as-judge for the most complex criteria. It does
not make only one model judgement: it can take multiple investigation turns,
use platform-provided read-only shell and image-inspection tools, open and
search selected evidence, inspect generated artifacts and relevant trace
details, and refine its assessment before returning metric scores.

Use it when correctness requires combining evidence that a field comparison
cannot capture—for example, checking a report against several source files,
reviewing whether a generated artifact is complete and internally consistent,
or judging overall task completion from both the output and execution trace.
Give it one to eight non-overlapping metrics with observable instructions so
qualities such as correctness, completeness, grounding, and usability remain
separately diagnosable.

It is the most flexible evaluator, but also the slowest and most expensive.
Select only evidence relevant to its metrics and keep the investigation budget
proportionate. Do not use it for labels, equality checks, or other rules that a
deterministic evaluator can enforce more reliably.

Practical rules:

- Prefer deterministic field scoring where equality or containment really
  expresses correctness.
- Use semantic or judge scoring only for fields where exact comparison would
  reject valid answers.
- Use `VerifierAgent` for artifact-heavy or open-ended work because it can
  investigate the selected evidence as a whole. Its metrics should name the
  distinct qualities the user actually cares about, such as correctness and
  completeness. Define between one and eight stable snake_case metric keys.
- Use `ExpectedBehaviorJudge` only when the path matters, not merely because traces
  happen to exist. Prefer outcome evaluation when different workflows may be
  equally valid.
- Combine evaluators when they measure distinct dimensions. Avoid scoring the
  same property twice under different names.

Useful combinations include deterministic field checks plus a Verifier Agent
for a generated report, or Classification F1 plus Expected Behavior Judge when
both the label and a mandatory tool workflow matter. Calibrate the complete
plan with a known-good and deliberately weak variant before relying on its
leaderboard ranking.

Classification, targeted check and code function weights control their
contribution to the combined score. Verifier metrics instead define their own weight (up to 10)
and optional normalized threshold directly on `VerifierMetric`; the SDK creates
the platform binding internally.
Verifier evaluators do not have an overall weight. Leave
thresholds unset until there is a defensible acceptance boundary; do not choose
one from gut feeling. Calibrate evaluators against a small set of manually
reviewed cases before trusting leaderboard order.

Verifier evidence can include case input, submitted output (including generated
files), expected behavior, expected output, and execution trace. Select only
what each metric needs. The platform owns shell and image-inspection tools;
they are not evaluator settings. The default investigation budget is 20 steps.
The Expected Behavior Judge always uses case input, Expected Behavior, and the
execution trace with its fixed `behavior_compliance` metric.

Common typed configurations look like this:

```python
from promptic_sdk import (
    AIJudge,
    ClassificationF1,
    ContainsText,
    ExactMatch,
    ExpectedBehaviorJudge,
    SemanticSimilarity,
)

classification = ClassificationF1(field_paths=("currency",))

field_checks = [
    ExactMatch("invoice_number", name="Invoice number", weight=2),
    ExactMatch("vendor.vat_id", name="Vendor VAT ID"),
    AIJudge(
        "summary",
        name="Summary",
        instructions="Check factual equivalence, not writing style.",
    ),
    SemanticSimilarity("line_items", name="Line items"),
    ContainsText("notes", name="Notes cite the PO number"),
]

behavior = ExpectedBehaviorJudge()
```

Pass these objects in `evaluators=[...]`, for example
`evaluators=[classification, *field_checks, behavior]`. The first positional
argument of a targeted check is `field`; omit it (or pass `None`) to score the
whole response. Names must be unique across targeted checks and code
functions. `name`, `description`, `weight`, `required`, `threshold`, `id`, and
`enabled` work as on other evaluators. Targeted checks require `promptic-sdk`
1.8.0 or later.

Code functions take the source as a string; read it from a file you keep next
to the benchmark definition:

```python
from pathlib import Path

from promptic_sdk import CodeFunction

line_items = CodeFunction(
    Path("checks/line_items.py").read_text(encoding="utf-8"),
    name="Line items sum to total",
    weight=2,
)
positive_total = CodeFunction(
    "function score(row) { return (row.output?.total ?? 0) > 0 ? 1 : 0 }",
    "javascript",
    name="Positive total",
)
```

```python
# checks/line_items.py
def score(row):
    output = row["output"] or {}
    total = sum(item.get("amount", 0) for item in output.get("line_items") or [])
    if abs(total - output.get("total", 0)) < 0.01:
        return {"score": 1.0, "reason": "Line items sum to the total"}
    return {"score": 0.0, "reason": f"Line items sum to {total:.2f}"}
```

In `agent.json`, targeted checks use kinds `exact_match`, `contains_text`,
`semantic_similarity`, and `ai_judge` with an optional `field`; `ai_judge` also
accepts `instructions` and `model`. As entries of the `evaluators` list:

```json
[
  {"kind": "exact_match", "name": "Invoice number", "field": "invoice_number", "weight": 2},
  {"kind": "ai_judge", "name": "Summary", "field": "summary", "instructions": "Check factual equivalence, not writing style."}
]
```

A code function entry uses kind `code_function` with either
inline `source` or a `sourceFile` path relative to the configuration file;
`language` defaults to `python`, and `scaleMin`, `scaleMax`, `weight`,
`required`, `id`, `description`, and `enabled` are optional (`threshold` is
rejected):

```json
{"kind": "code_function", "name": "Line items sum to total", "sourceFile": "checks/line_items.py", "weight": 2}
```

## Configure a benchmark with Python

With an AI Application-scoped API key, `AgentGymClient()` can infer the AI
Application for `benchmarks.create()` and `benchmarks.list()`. With a login
access token, pass `ai_application_id="<ai-application-uuid>"` to the client or
set `PROMPTIC_AI_APPLICATION_ID`. Do not use the deprecated `workspace_id` name
in new examples. Inference needs the SDK and API versions that support it.

```python
from pathlib import Path

from promptic_sdk import (
    AgentGymClient,
    BenchmarkCase,
    BenchmarkFile,
    EvidenceKind,
    EvidencePolicy,
    VerifierAgent,
    VerifierMetric,
)

with AgentGymClient() as gym:
    benchmark = gym.benchmarks.create(
        name="Invoice extraction Agent",
        goal=(
            "Extract the requested invoice fields and produce a review report "
            "that cites unresolved ambiguities."
        ),
        input_schema={
            "type": "object",
            "properties": {
                "document": {"type": "array", "x-promptic-type": "file"},
            },
            "required": ["document"],
        },
        output_schema={
            "type": "object",
            "properties": {
                "invoice_number": {"type": "string"},
                "currency": {"type": "string", "enum": ["EUR", "USD", "GBP"]},
                "report": {"type": "array", "x-promptic-type": "file"},
            },
            "required": ["invoice_number", "currency", "report"],
        },
        evaluators=[
            VerifierAgent(
                instructions="Inspect the selected evidence and score each metric.",
                metrics=(
                    VerifierMetric(
                        "correctness",
                        "Correctness",
                        "Check extracted values against the document.",
                        weight=2,
                        threshold=0.8,
                    ),
                    VerifierMetric(
                        "report_quality",
                        "Report quality",
                        "Check that the report explains and cites ambiguities.",
                    ),
                ),
                evidence=EvidencePolicy(
                    selected=(
                        EvidenceKind.CASE_INPUT,
                        EvidenceKind.SUBMITTED_OUTPUT,
                        EvidenceKind.EXPECTED_BEHAVIOR,
                        EvidenceKind.EXPECTED_OUTPUT,
                    ),
                ),
            )
        ],
    )

    benchmark.cases.add(
        title="Invoice with ambiguous identifier",
        input={"document": [BenchmarkFile(Path("fixtures/invoice.pdf"))]},
        output={
            "invoice_number": "INV-1042",
            "currency": "EUR",
            "report": [BenchmarkFile(Path("fixtures/expected-report.pdf"))],
        },
        expected_behavior=(
            "Use the invoice identifier, not the nearby purchase-order number, "
            "and explain the ambiguity in the report."
        ),
    )
    benchmark.publish()
```

The equivalent CLI workflow stores the same fields in `agent.json`, then runs:

```bash
promptic agent-gym apply agent.json
promptic agent-gym status <benchmark-id>
```

`apply` publishes the first version when the configuration contains cases.
Later authoring changes remain in a draft; inspect them with `promptic
agent-gym draft <benchmark-id>` and publish them with `promptic agent-gym
publish-draft <benchmark-id>` only after the revised contract is coherent.

## Understand benchmark versions

A published benchmark version is immutable. Editing the goal, schemas, cases,
or evaluators creates or updates a draft; it does not alter the version used by
existing runs. The current published version remains active until the draft is
complete and explicitly published.

```bash
promptic agent-gym revisions <benchmark-id>
promptic agent-gym draft <benchmark-id>
promptic agent-gym publish-draft <benchmark-id>
```

Schema changes can make existing cases invalid. Resolve every reported draft
conflict with `resolve-draft`, edit the affected cases, or abandon the draft.
Never weaken the schema automatically merely to make publication succeed.

Publishing a draft can make existing variant results outdated in two different
ways:

| Published change | Existing prediction evidence | Required action |
| --- | --- | --- |
| Evaluators, metric bindings, thresholds, instructions, model, or evidence policy only | Still execution-current, but scored with the old evaluation plan | Re-evaluate the existing run. Do not rerun the Agent. |
| Goal, cases, Input/Output contract, or other execution inputs | No longer execution-current for the new version | Run and submit the variant again against the new version. |

For an evaluator-only change:

```bash
promptic agent-gym reevaluate <benchmark-id> <run-id>
```

The Python equivalent is `gym.reevaluate_run(benchmark_id, run_id)`. It creates
a new immutable evaluation operation over the existing predictions. It does
not create a new Agent execution.

When execution inputs changed, create a new submission against the active
version and execute every frozen case again. The prior run remains useful as
history, but it should not be treated as current for the new benchmark version.

`retry-scoring` is not re-evaluation. Use it only to recover a failed scoring
dispatch for the same predictions and evaluation plan. Use `reevaluate` after
an evaluator-only version change, and resubmit after an execution-affecting
change.

Only compare or rank runs whose execution and evaluation versions are
compatible. If a benchmark change intentionally changes what success means,
establish a new baseline under that version.

## Calibrate before optimizing variants

Do not trust a newly written evaluation plan solely because its configuration
is valid. Calibrate it as a workflow:

1. Publish the initial benchmark version.
2. Submit a known baseline and, when practical, a deliberately weak or
   previously rejected implementation.
3. Inspect aggregate scores, the lowest-scoring cases, each evaluator's
   reasoning, and any unexpected passes.
4. Compare those judgements with a human review. Look for false positives,
   false negatives, vague metric boundaries, hidden overlap between metrics,
   and thresholds unsupported by examples.
5. Revise the benchmark draft. After evaluator-only changes, publish and
   re-evaluate the same runs. After changing cases or contracts, rerun the
   calibration variants.
6. Begin architecture optimization only when the evaluation ranks the known
   examples for the right reasons.

Calibration may produce several benchmark versions. Treat those as benchmark
development, not as evidence that one Agent architecture improved.

## Review the benchmark before optimizing

- Every Input-schema field is data the Agent genuinely receives.
- Every submitted structured value or artifact has a matching Output-schema
  field.
- Cases contain expected output where a canonical answer exists and
  case-specific expected behavior where it does not tell the whole story.
- Each evaluator has the evidence it needs and measures a distinct property.
- Judge instructions describe observable success, not the implementation the
  author happens to prefer.
- A human has reviewed representative evaluator results for obvious false
  positives, false negatives, and rubric ambiguity.
- The benchmark is published before the baseline variant is run.
