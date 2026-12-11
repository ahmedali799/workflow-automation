# Workflow Engine: Decisions Log

Design decisions for the core workflow execution engine of the Multi-Tenant Workflow Automation SaaS project. Each entry records what was decided, why, and what it costs. The engine is designed first, as plain logic with no framework, database or queue; Django, tenancy and Celery come later.

## 1. Workflow format: flat steps that point to each other

**Decision.** A workflow is one flat list of steps. Each step has an `id`, a `type` (what to do) and a `config` (the details). Steps point to their successor with `next`; condition steps use `on_true` and `on_false`. A top-level `start` names the first step, and `next: null` ends a path.

**Why.** Nesting is easier for a person to read in a small workflow, but it makes tracking and resuming a step harder, because a step may be buried several levels deep. In a flat list every step sits at the same level and has its own status record, which suits an engine that must track per-step state and resume after failure.

**Cost.** Raw flat JSON is harder for humans to read at scale. This is accepted for now; a visual editor is planned for later.

## 2. Validator rules (checked when a workflow is saved)

These catch mistakes that are always wrong, whatever the user intended.

1. Every `{{ steps.<id> }}` reference must name a real step.
2. Every pointer (`start`, `next`, `on_true`, `on_false`) must lead to a real step.
3. Following the pointers must never lead back to a step already visited (no loops).
4. Every step must be reachable from `start`.
5. `start` must be present.

**Not catchable.** A valid pointer to the wrong step (a mistake of intent) cannot be detected by the validator; that needs testing with sample data. Loops are forbidden for now; deliberate loops (retry-until, per-item processing) would need safeguards such as a maximum count and are deferred.

## 3. Passing data between steps: the notepad

**Decision.** Each run keeps one notepad with two sections: `trigger` (the data that started the run) and `steps` (each finished step's result, stored under its id). Steps read values with `{{ trigger.amount }}` or `{{ steps.call_crm.crm_id }}`. Before a step runs, the engine fills in its placeholders.

**Why.** One labeled place that holds everything a run knows. Because it is plain data, it can be saved to the database after each step, which is what makes resuming possible.

## 4. Missing values fail the step

**Decision.** If a placeholder cannot be filled in at run time, the step fails with a clear message instead of being skipped.

**Why.** A silent skip lets the workflow continue as if nothing happened, so an email might never be sent and nobody would know why. A loud failure appears in the execution history and can be fixed.

**Split by when it can be found.** A reference to a step id that does not exist is caught at save time (validator rule 1). A reference to a real step that did not run on this path (for example, the unused branch of a condition) can only be found at run time.

## 5. Step statuses

| Status | Meaning |
| --- | --- |
| `pending` | Not reached yet |
| `running` | Real work has begun and its outcome is not yet recorded |
| `retrying` | An attempt failed, retries remain, and the engine is waiting before the next attempt |
| `succeeded` | Finished fine |
| `failed` | Was meant to run and broke, with no retries left |
| `skipped` | The workflow's own logic (a condition) went around it |
| `not_reached` | An earlier step failed and the run stopped before getting here |

**Allowed moves**

| From | To | Cause |
| --- | --- | --- |
| `pending` | `running` | Engine starts the step's real work |
| `pending` | `skipped` | A condition sent the path elsewhere |
| `pending` | `failed` | Placeholders could not be filled in |
| `pending` | `not_reached` | An earlier step failed and the run stopped |
| `running` | `succeeded` | Attempt finished fine |
| `running` | `retrying` | Attempt errored, retries remain |
| `retrying` | `running` | Wait is over, next attempt starts |
| `running` | `failed` | Attempt errored and no retries remain |

`succeeded`, `failed`, `skipped` and `not_reached` are dead ends and never change again.

**Notes**

- `skipped` and `failed` mean different things: skipped is normal (the branch was not taken), failed is a step that was meant to run and broke.
- `pending` to `failed` exists because placeholders are filled in before the step starts. This keeps `running` meaningful: it means real work has begun, so after a crash a `running` step is one whose effects are uncertain.
- The name `not_reached` was chosen over `unreachable` because "unreachable" already means something else in the validator (a step no path can ever lead to).
- `retrying` exists so a dashboard can show "waiting to try again" and so the engine can tell an idle wait apart from a step with an attempt in flight. Each attempt is expected to be recorded separately (start time, end time, error), which gives the retry history.

## 6. Run statuses

| Status | Meaning |
| --- | --- |
| `pending` | Recorded, waiting for a worker |
| `running` | A worker has started it and it is not finished |
| `succeeded` | Finished with no failed step |
| `failed` | A step failed for good and the run stopped |

There is no run-level "retry" status. While a step waits to retry, the run is simply `running`; the detail is on the step. "Try again" is an action a user takes on a failed run, not a state.

## 7. When a step finally fails: stop the run

**Decision.** The whole run stops and later steps become `not_reached`.

**Why.** Continuing could run later steps on top of a broken run (for example, telling the CRM about an order whose confirmation never reached the customer).

**Cost.** A later step that does not actually depend on the failed one is also stopped. A per-step "continue on error" setting is a possible later feature.

## 8. Recovery: resume from the failed step

**Decision.** When a user retries a failed run, the engine resumes from the failed step. It does not restart from the beginning.

**Why.** Restarting repeats the real-world effects of steps that already succeeded (a second payment, a second email). Resuming needs two things saved from the first attempt: which steps succeeded, and the notepad.

**Caveat.** The failed step itself is still risky, because it may have taken effect even though the engine saw an error (see section 9).

## 9. Idempotency and unknown outcomes

**Problem.** If the engine sends a request and never hears back, it cannot tell whether the action happened. Retrying may repeat it.

**Decision.** Attach an idempotency key to each outbound request. The key is built from stable facts, run id plus step id (for example `run-481-send_small_email`), never randomly per attempt. The service remembers keys it has seen and, on a repeat, returns the original result instead of acting again. The same key is reused when resuming the same step. A full re-run is a new run with a new run id, so its keys differ automatically.

**Why not the run id alone.** A run may perform several actions against the same service; a key per run would make the service refuse the second action. The key must identify the action, not the run.

**Limits.**

- The service must support idempotency keys. Where it does not, exactly-once side effects cannot be guaranteed and this must be documented per connector.
- Services remember keys only for a limited window, so a retry after the window can silently repeat the action.
- A service may remember an earlier failure under a key and return it again, so a retry after the user fixed the cause may need a fresh key.

## 10. Idempotency window expiry

**Decision.** Two layers: a conservative global default shorter than the shortest window expected from any service, and a per-connector override where a service documents its own window. For the generic HTTP action the default applies, and the user may set a different value in the step's config.

**After expiry.** The engine does not retry silently and does not force a full re-run. The user is shown a warning that the step's outcome is unknown and a retry could repeat the action, and must confirm. A confirmed retry uses a fresh key. The behavior is the same for every step type for now.

**Why not a forced full re-run.** It repeats the effects of every step that already succeeded, which is the problem resuming was chosen to avoid.

## 11. User recovery actions

**Decision.** For now the only recovery action on a failed run is retry from the failed step. Abandoning needs no action: the run stays `failed` and later steps stay `not_reached`.

**Trade-off.** Some runs with an unknown-outcome step will end up unfinished. This is an accepted limit of the first version.

**Deferred.** Manually marking a step as succeeded would require the user to supply the result values later steps may reference, so it is left for later.

## 12. Deferred and later features

- Per-step "continue on error" setting.
- Per-step caution level for unknown outcomes (money-moving steps versus a thank-you email).
- Deliberate loops with a maximum count.
- Manual "mark step as succeeded" with user-supplied results.
- A visual editor for workflows.

## 13. Open items

- Exact evaluation rules for conditions (for example, comparing times such as `08:30` as text versus numbers).
- The default idempotency window value.
- Per-attempt storage details.
- Tenancy, permissions and the Django/Celery layers, which come after the engine is built.
