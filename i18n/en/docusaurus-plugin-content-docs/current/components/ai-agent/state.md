---
id: state
title: AiAgent State
sidebar_label: AiAgent State
description: stateType 6 — a state that runs a sys-agents component on entry, writes the output to instance data and selects one of the automatic transitions (experimental, v0.0.107)
---

# AiAgent State (`stateType: 6`)

:::warning[Experimental — v0.0.107]
The AiAgent state is an experimental feature; its contract may change in later releases. Schema support came with `@burgan-tech/vnext-schema@0.0.62` (`stateType: 6`, the state `agent` block, transition `description`). For concepts and an end-to-end example, read the [AI Agent Overview](/docs/components/ai-agent) page first.
:::

An AiAgent state runs a [`sys-agents`](./agent) component when the instance enters the state. The agent can call tools and returns a structured output; the output is written under `agent.output.path`. Then the agent's decision selects one of the state's **rule-less automatic transitions**. While the agent runs, the instance is **Busy**, as it is while an `onEntry` task runs.

When to use it: when the outcome of a workflow step comes from free text or from interpreting several service calls, and that outcome branches the flow. If a one-shot LLM call without tools is enough, the [Dapr Conversation Task](../tasks/dapr-conversation) is simpler.

## JSON example

```json
{
  "key": "classifying",
  "stateType": 6,
  "subType": 5,
  "versionStrategy": "Major",
  "labels": [{ "language": "en-US", "label": "Classifying" }],
  "agent": {
    "agent": { "key": "triage-agent", "domain": "core", "flow": "sys-agents", "version": "1.0.0" },
    "prompt": { "template": "<message>{{ data.message }}</message>" },
    "output": { "path": "$.triage" },
    "memory": { "mode": "flow" },
    "tools": { "exclude": ["days_since"] },
    "decision": {
      "mode": "model",
      "fallback": "classify-failed",
      "onExhausted": "too-many",
      "hints": { "is-fraud": "The customer reports fraud." }
    },
    "policy": { "timeoutSeconds": 30, "maxEntries": 3 }
  },
  "transitions": [
    { "key": "is-question", "target": "drafting", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "en-US", "label": "Question" }],
      "description": "The customer asks for information." },
    { "key": "is-fraud", "target": "escalated", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "en-US", "label": "Fraud" }] },
    { "key": "vip", "target": "priority", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "en-US", "label": "VIP" }],
      "rule": { "location": "./src/VipRule.csx", "code": "<base64>" } },
    { "key": "classify-failed", "target": "failed", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "en-US", "label": "Could not classify" }] },
    { "key": "too-many", "target": "exhausted", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "en-US", "label": "Too many entries" }] }
  ]
}
```

In this example the candidates are `is-question` and `is-fraud`. `vip` has a rule, so it is not a candidate and is evaluated by its own rule (mixed mode). `classify-failed` and `too-many` are reserved exits.

## Field reference

### `agent` block

The state's other fields (`key`, `labels`, `transitions`, `onEntries`…) are the same as in [Workflow → State Fields](../workflow). The field specific to the AiAgent state is the `agent` block:

| Field | Type | Required | Description |
|---|---|---|---|
| `agent` | reference | **Yes** | The [`sys-agents`](./agent) component to run (`key`, `domain`, `flow: sys-agents`, `version`) |
| `prompt` | object | **Yes** | User prompt: `template`, or `location` + `code` (C# `IAgentPromptMapping` or a Dynamic Expresso expression) — see [Prompt](#prompt) |
| `output` | object | **Yes** | `output.path`: the JSON path where the output and the `$agent` summary are merged. Must start with `$.` (e.g. `$.triage`) |
| `decision` | object | **Yes** | How the next transition is selected — see [`decision` fields](#decision-fields) |
| `memory` | object | No | Overrides the component's memory settings for this state (`mode`, `key`, `storage`, `maxMessages`, `retentionDays`, `resetOn`) — see [Agent → Memory](./agent#memory-and-session-resumption) |
| `tools` | object | No | `tools.exclude`: tool names hidden from the model in this state |
| `policy` | object | No | **Only narrows** the component's policy: budgets can be lowered, not raised; environment ceilings always apply. Additionally `maxEntries`: after how many entries into the state `decision.onExhausted` is taken — see [Agent → Policy](./agent#policy) |

:::note[Fields in the schema that v0.0.107 does not read]
`@burgan-tech/vnext-schema@0.0.62` also recognizes the `agent.mode` (`single` / `sequential` / `concurrent` / `handoff`), `agent.agents`, `prompt.messages`, `prompt.context` and `memory.compaction` fields for upcoming features. Runtime v0.0.107 **does not read** these fields; if you define them, they are silently ignored.
:::

### Prompt

| Field | Type | Description |
|---|---|---|
| `template` | string | Inline template. Placeholders: `{{ data.* }}` (latest instance data), `{{ body.* }}` (transition payload), `{{ instance.id }}`, `{{ instance.key }}`, `{{ state }}`. String values are printed as is, other values as JSON |
| `location` + `code` | string | C# `IAgentPromptMapping` (`Task<string> Handler(ScriptContext context)`), or a Dynamic Expresso expression returning a string with `location: "dynamicExpresso"` + `encoding: "NAT"` |
| `encoding` | string | Encoding of `code`: `B64` (default) or `NAT` |

One of `template` or `code` is required. Wrapping user data in tags such as `<message>…</message>` helps the model read it as data rather than instructions. Dynamic Expresso variables (`data`, `input`, `instance`, `now`, `user`, `context`): [Declarative Mappings](../declarative-mappings).

### `decision` fields

| Field | Type | Required | Description |
|---|---|---|---|
| `mode` | string | No | Who decides: `model` (default), `script`, `rules` — see [Decision modes](#decision-modes) |
| `fallback` | string | **Yes** | The automatic transition taken when the run cannot decide: error, timeout, budget exceeded, a decision that is not a candidate, no free slot in the bulkhead. Must be a **rule-less automatic** transition of the state |
| `onExhausted` | string \| null | No | The automatic transition taken when `policy.maxEntries` is exceeded. In this case the provider is **not called** |
| `onApprovalRequest` | string \| null | No | The transition taken when a tool requests human approval. Approval is **not implemented** in v0.0.107 |
| `exclude` | string[] | No | Automatic transition keys removed from the candidate set |
| `hints` | object | No | Candidate key → "when" text. Overrides the transition `description`. Every key must be a candidate (publish check) |
| `hintsMapping` | object \| null | No | C# `IAgentDecisionHintMapping` that produces the "when" texts. C# only (Dynamic Expresso is not supported) |
| `mapping` | object \| null | Conditional | **Required** for `mode: script`. C# `IAgentDecisionMapping`, or an expression with `location: "dynamicExpresso"` that returns a candidate key |

### Transition `description`

The new `description` field on transitions (optional, string) describes **when** the transition applies. In an AiAgent state it is the text the model sees for the candidate; it is never evaluated as a rule. In other state types it is for documentation only.

## Candidates and the decision

**Candidates** are the state's **own rule-less automatic transitions** (`triggerType: 1`, no `rule`), minus:

- the reserved exits: `decision.fallback`, `decision.onApprovalRequest`, `decision.onExhausted`,
- the keys in `decision.exclude`.

An automatic transition with a rule is **never a candidate**; it keeps being evaluated by its own rule (mixed mode). Shared transitions do not run automatically, so they are not candidates.

The "when" text for each candidate is resolved in this order; the first found wins:

1. the `decision.hintsMapping` result
2. `decision.hints[key]`
3. the transition `description`
4. the transition's first `label`
5. the transition `key`

The model sees only `{ key, when }`; it **does not see** the target state.

### Decision modes

| `mode` | Who decides | How |
|---|---|---|
| `model` (default) | The model | A required `decision` enum made of the candidate keys and a `reason` field are added to the output schema. At least **two candidates** are required (publish check) |
| `script` | `decision.mapping` | A C# `IAgentDecisionMapping` or a Dynamic Expresso expression returns a candidate key. `null` = no decision → `fallback` |
| `rules` | The transitions' rules | The agent only produces data. Every candidate must carry a rule; that is, apart from the reserved exits there **can be no rule-less automatic transition** (publish check). Rules read the agent output from the instance data |

The C# interface in `script` mode:

```csharp
public class ScriptDecision : ScriptBase, IAgentDecisionMapping
{
    public Task<string?> Handler(AgentRunOutcome outcome, IReadOnlyList<AgentCandidate> candidates, ScriptContext context)
    {
        // outcome: Completed, Output, ModelDecision, Reason, FailureReason
        // candidates: Key, When, WhenSource (hintsMapping | hint | description | label | key)
        var data = context.Instance.Data as IDictionary<string, object>;
        return Task.FromResult(data?["pick"]?.ToString());
    }
}
```

The same decision can also be made with an inline expression using `location: "dynamicExpresso"` (`encoding: "NAT"`); the expression returns a candidate key as a string (`null` = fallback). Variables: `data`, `input`, `instance`, `now`, `user`, `context`, plus `outcome` and `candidates`. Comparing JSON values requires `AsDouble()` / `AsInt32()` / `AsBoolean()`.

In `rules` mode a rule reads the output the agent wrote ([`CategoryRule.csx`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/src/CategoryRule.csx)):

```csharp
public class CategoryRule : ScriptBase, IConditionMapping
{
    public Task<bool> Handler(ScriptContext context)
    {
        var data = context.Instance.Data as IDictionary<string, object>;
        var triage = data?["triage"] as IDictionary<string, object>;
        return Task.FromResult(triage?["category"]?.ToString() == "question");
    }
}
```

### When the fallback is taken

`fallback` is taken in the following cases; the runtime **does not pick** a silent default:

- the run failed or timed out,
- a budget was exceeded (`maxIterations`, `maxToolCalls`, `maxTokens`),
- the returned decision is not a candidate (including `null` in `script` mode),
- there is no free slot in the bulkhead (`AiAgent:MaxConcurrentRuns`),
- in `rules` mode no rule held (the fallback is evaluated last).

If `policy.onProviderError: fault` is set, a provider error (after retries are exhausted) **faults** the transition instead of taking the fallback, and the state's [error boundary](/docs/how-to/error-handling) decides.

If `policy.maxEntries` is set and the state has been entered more times than that, `decision.onExhausted` is taken without calling the provider (`$agent.status: BudgetExceeded`, `decisionSource: Exhausted`).

### How the decision reaches the transition

`RunAgentStep` (pipeline order 65) does not request the next transition itself; it leaves the decision in the hop context and the automatic transition step (order 80) picks the winner. Evaluation order in an AiAgent state: transitions with rules and candidates in the usual order, **reserved exits last**.

| Decision in the hop | Rule-less candidate | Reserved exit |
|---|---|---|
| None (e.g. `updateData`) | Not satisfied | Not satisfied |
| `model` / `script` | Satisfied only if selected | Satisfied only if selected |
| `rules`, completed run | (none) | Fallback satisfied, evaluated last |

- If a failed run's decision is a reserved exit, that exit is taken **on its own**; no rule is evaluated over data the agent never produced.
- **If there is no decision in the hop, nothing the agent decides fires.** `updateData` does not run the agent; therefore its Auto step does not take the fallback either.
- In an AiAgent state `triggerKind: 10` (default automatic transition) can only be the `fallback`; otherwise it would fire every time the agent did not run.
- In `rules` mode the winning transition is written back to the run's decision row in the same unit of work (visible in [`agent-runs`](./agent-runs)); `$agent.decision` stays `""`, because the winner is selected after the write.

## Publish validation

When the workflow is published, AiAgent states are validated with these rules (for the agent component's own rules see [Agent → Publish validation](./agent#publish-validation)):

| Rule | Error when |
|---|---|
| `agent`, `prompt` (`template` or mapping), `output.path` (with `$.`), `decision`, `decision.fallback` are required | Missing |
| Every reserved exit (`fallback`, `onExhausted`, `onApprovalRequest`) must be a rule-less automatic transition of the state | It has a rule, is not automatic or does not exist |
| `mode: model` requires at least two candidates | Candidates < 2 (with a single candidate use `rules`) |
| `mode: rules` accepts no candidates | There is a rule-less automatic transition other than the reserved exits (give each a rule or `exclude` it) |
| `mode: script` requires `decision.mapping` | Missing |
| `hints` keys must be candidates | A key is not a candidate |
| `triggerKind: 10` can only be the fallback | It is another transition |
| `subType` can only be `0` (None) or `5` (Busy) | Another subtype is given |
| An AiAgent state cannot carry `subFlow`; the `agent` block is only allowed on `stateType: 6` | Otherwise |

## Enum tables

### `decision.mode`

| Value | Meaning |
|---|---|
| `model` | The model selects among the candidates (default) |
| `script` | `decision.mapping` selects (C# `IAgentDecisionMapping` or Dynamic Expresso) |
| `rules` | The transitions' rules select based on the agent output |

### `$agent.status` (run status)

| Value | Meaning |
|---|---|
| `Completed` | The model gave its final answer |
| `Failed` | The run failed (provider error, invalid output…) |
| `Timeout` | `timeoutSeconds` elapsed |
| `BudgetExceeded` | A budget or `maxEntries` was exceeded |
| `ApprovalRequested` | A tool requested approval (does not occur in v0.0.107) |
| `Running` | The run is in progress (seen only in the journal row) |

### `$agent.decisionSource`

| Value | Meaning |
|---|---|
| `Model` | The model selected |
| `Script` | The decision script selected |
| `Rules` | A transition rule selected |
| `Fallback` | The run could not decide; `fallback` was taken |
| `Exhausted` | `maxEntries` was exceeded; `onExhausted` was taken |
| `ApprovalRequest` | Approval was requested; `onApprovalRequest` was taken (does not occur in v0.0.107) |

## `$agent` summary

Every run writes the structured output and the `$agent` summary under `output.path`:

| Field | Type | Description |
|---|---|---|
| `runId` | string (GUID) | Run id — details via [`agent-runs?runId=`](./agent-runs) |
| `status` | string | Run status (enum above) |
| `decision` | string | Selected transition key; `""` in `rules` mode |
| `decisionSource` | string | Source of the decision (enum above) |
| `reason` | string | The model's `reason` or the fallback reason |
| `stopReason` | string | Why the run ended (failure reason or the model's finish reason) |
| `iterations` | integer | Number of model turns |
| `attempts` | integer | Provider call attempts (including retries) |
| `toolCalls` | array | `[{ name, ok, durationMs }]` |
| `usage` | object | `{ promptTokens, completionTokens, totalTokens }` |
| `session` | object | `{ scope, resumed }` — `scope`: `none`, `instance` (`state`/`flow` memory) or `key` |

Every run rewrites **every field** of `$agent` with a non-null value (`""`, `[]`, `session.scope: "none"`), because `null` in instance data does not clear a stored key. A run that produces no output (failed, fallback, exhausted), however, leaves the previous run's **output** fields in place; `$agent.runId` and `$agent.status` tell which run they belong to.

## Examples

- [`ai-agent-lab.json`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/ai-agent-lab.json) — `mode: model`, `memory: flow`, `maxEntries` + `onExhausted`, `hints` and `description`
- [`ai-agent-lab-script.json`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/ai-agent-lab-script.json) — `mode: script`, `tools.exclude`, [`ScriptDecision.csx`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/src/ScriptDecision.csx)
- [`ai-agent-lab-rules.json`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/ai-agent-lab-rules.json) — `mode: rules`, [`CategoryRule.csx`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/src/CategoryRule.csx), [`NeverRule.csx`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/src/NeverRule.csx)

## Related

- [AI Agent Overview](/docs/components/ai-agent)
- [Agent Component (`sys-agents`)](./agent)
- [`agent-runs` and `dry-run`](./agent-runs)
- [Workflow → Transition Fields](../workflow)
- [Automatic Transition Order](../workflow)
- [AI Agent Configuration](/docs/configuration/ai-agent)
