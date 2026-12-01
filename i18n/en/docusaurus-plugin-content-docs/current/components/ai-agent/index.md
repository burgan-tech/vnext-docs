---
id: index
title: AI Agent Overview
sidebar_label: Overview
description: Having an AI agent perform a workflow step with the AiAgent state, the sys-agents component and the Mcp task — concepts and an end-to-end example (experimental, v0.0.107)
---

# AI Agent Overview

:::warning[Experimental — v0.0.107]
The AI Agent features (AiAgent state, `sys-agents` component, Mcp task, `agent-runs` function and the agent `dry-run` endpoint) arrived in v0.0.107 as **experimental**. Contracts may change in later releases; follow the release notes before using them in production flows. Schema support came with `@burgan-tech/vnext-schema@0.0.62`.
:::

An **AiAgent state** (`stateType: 6`) runs an AI agent when the instance enters the state. The agent can call tools, produces a structured (JSON-schema) output and writes that output to the instance data. Then **one of the state's automatic transitions** is selected: the choice is made by the model, a script or the transitions' own rules. While the agent runs, the instance is **Busy**, just as if an `onEntry` task were running; the client loop does not change.

AI Agent consists of four parts:

| Part | Where | Purpose | Reference |
|---|---|---|---|
| `sys-agents` component | `Agents/` folder, flow `sys-agents` | Reusable agent: provider profile, instructions, tools, memory, output schema, budgets (policy), audit | [Agent Component (`sys-agents`)](./agent) |
| The state's `agent` block | Workflow, `stateType: 6` state | Which agent runs, the prompt, the path the output is written to, the decision | [AiAgent State](./state) |
| Transition `description` | Workflow, transition | The "when" text the model sees; never evaluated as a rule | [AiAgent State → Candidates](./state#candidates-and-the-decision) |
| Mcp task (type `24`) | `Tasks/`, flow `sys-tasks` | Calls a single operation of a remote MCP server; the binding of an agent's `kind: 3` tool | [Mcp Task](../tasks/mcp) |

Read and try-out endpoints: [`agent-runs` function and `dry-run`](./agent-runs). Environment configuration (provider profiles, MCP host allow-list, ceilings): [AI Agent Configuration](/docs/configuration/ai-agent).

## When to use

- Classifying free text and branching the flow (complaint / question / fraud report…).
- Calling several services (tasks, MCP servers) and summarizing the result before a decision.
- Producing a draft (reply text, summary) before a human step.

Where the decision must be deterministic, let the agent only **produce data** and let transition rules decide (`decision.mode: rules`). The decision always has a safe exit: `decision.fallback`. The runtime never silently picks a default path.

## Lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Runtime (Orchestration)
    participant P as Provider (LLM)
    participant T as Tools (task / script / MCP)
    C->>R: Transition (e.g. start)
    R-->>C: 200 — instance Busy
    R->>R: Enter AiAgent state, check entry count (maxEntries)
    R->>P: instructions + prompt + output schema (+ decision enum)
    P->>R: tool call
    R->>T: run the tool (does not write instance data)
    T-->>R: result
    R->>P: tool result
    P-->>R: structured output (+ decision, reason)
    R->>R: output + $agent summary → instance data (output.path)
    R->>R: Auto step: selected candidate / rule / fallback
    C->>R: GET …/functions/state (poll)
    R-->>C: new state, status A
```

1. The instance enters the AiAgent state; `RunAgentStep` (order 65) in the pipeline runs the agent. Meanwhile the instance is **Busy**.
2. The agent talks to the model and calls tools within the policy budgets (`maxIterations`, `maxToolCalls`, `maxTokens`, `timeoutSeconds`). Tools **do not write** instance data.
3. The structured output and the `$agent` run summary are added under `agent.output.path` in a single instance-data write.
4. The automatic transition step (order 80) applies the decision: the candidate chosen by the model/script, the transition whose rule holds in `rules` mode, or the `fallback`.
5. The client polls the State Function and sees the new state. It reads the result from the `$agent` summary in the instance data.

## End-to-end example: `ai-agent-lab`

The example below is a simplified version of the [vnext-example `ai-agent-lab`](https://github.com/burgan-tech/vnext-example/tree/master/core/Workflows/ai-agent-lab) flows. It classifies a customer message and selects one of the `is-question` / `is-fraud` candidates.

### 1. Agent component

`core/Agents/ai-agent-lab/ai-triage-agent.json` ([source](https://github.com/burgan-tech/vnext-example/blob/master/core/Agents/ai-agent-lab/ai-triage-agent.json)):

```json
{
  "key": "ai-triage-agent",
  "flow": "sys-agents",
  "flowVersion": "1.0.0",
  "domain": "core",
  "version": "1.0.0",
  "tags": ["ai-agent-lab"],
  "attributes": {
    "provider": "local",
    "instructions": { "text": "You classify customer messages." },
    "model": { "temperature": 0, "maxOutputTokens": 512 },
    "tools": [
      {
        "kind": 2,
        "name": "bump",
        "description": "Adds one to count.",
        "parameters": {
          "type": "object",
          "properties": { "count": { "type": "integer", "default": 41 } },
          "required": ["count"]
        },
        "binding": { "code": { "location": "dynamicExpresso", "encoding": "NAT", "code": "args.count + 1" } }
      },
      {
        "kind": 1,
        "name": "lab_script",
        "description": "Runs the lab script task.",
        "parameters": {
          "type": "object",
          "properties": { "note": { "type": "string", "default": "from-agent" } },
          "required": ["note"]
        },
        "binding": { "task": { "key": "sched-script-task", "domain": "core", "flow": "sys-tasks", "version": "1.0.0" } }
      }
    ],
    "memory": { "mode": "none" },
    "output": {
      "schema": {
        "type": "object",
        "properties": {
          "category": { "type": "string", "enum": ["question", "fraud", "other"] },
          "summary": { "type": "string" }
        },
        "required": ["category"]
      }
    },
    "policy": { "maxIterations": 4, "maxToolCalls": 4, "timeoutSeconds": 30 },
    "audit": { "transcript": "none", "persistToolResults": true }
  }
}
```

`provider: "local"` is a deterministic test provider that never goes to the network (see [`local` provider](/docs/configuration/ai-agent#local-provider)). In a real environment `provider` is the name of a profile defined in the environment (e.g. `bank-llm`); the component never carries an endpoint, model name or key.

### 2. AiAgent state and candidates

The `classifying` state in `core/Workflows/ai-agent-lab/ai-agent-lab.json` ([source](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/ai-agent-lab.json)):

```json
{
  "key": "classifying",
  "stateType": 6,
  "subType": 5,
  "versionStrategy": "Major",
  "labels": [{ "language": "en-US", "label": "Classifying" }],
  "agent": {
    "agent": { "key": "ai-triage-agent", "domain": "core", "flow": "sys-agents", "version": "1.0.0" },
    "prompt": { "template": "<message>{{ data.message }}</message>" },
    "output": { "path": "$.triage" },
    "memory": { "mode": "flow", "maxMessages": 20, "retentionDays": 1 },
    "decision": {
      "mode": "model",
      "fallback": "classify-failed",
      "onExhausted": "too-many",
      "hints": { "is-question": "The customer asks for information." }
    },
    "policy": { "maxEntries": 2 }
  },
  "transitions": [
    { "key": "is-question", "target": "answered", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "en-US", "label": "Is a question" }] },
    { "key": "is-fraud", "target": "escalated", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "en-US", "label": "Is fraud" }],
      "description": "The customer reports fraud." },
    { "key": "classify-failed", "target": "failed", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "en-US", "label": "Classification failed" }] },
    { "key": "too-many", "target": "exhausted", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "en-US", "label": "Entered too often" }] }
  ]
}
```

- All four transitions are **rule-less automatic** transitions (`triggerType: 1`, no `rule`). In a normal state this would be a publish error; in an AiAgent state a rule-less automatic transition is a transition **decided by the agent**.
- `classify-failed` (`fallback`) and `too-many` (`onExhausted`) are **reserved exits**; they are not candidates.
- Candidates: `is-question` and `is-fraud`. The model sees only `{ key, when }`: for `is-question`, `when` = the hint text; for `is-fraud`, the transition's `description`.
- `subType: 5` (Busy) tells the client that the state is busy while it runs.

The lab's other two flows show the other decision modes: [`ai-agent-lab-script.json`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/ai-agent-lab-script.json) (`mode: script`, [`ScriptDecision.csx`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/src/ScriptDecision.csx)) and [`ai-agent-lab-rules.json`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/ai-agent-lab-rules.json) (`mode: rules`, [`CategoryRule.csx`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/src/CategoryRule.csx)). Details: [Decision modes](./state#decision-modes).

### 3. Running it and reading the result

```http
POST /core/workflows/ai-agent-lab/instances/start
Content-Type: application/json

{ "key": "msg-001", "attributes": { "message": "How do I reset my card PIN?" } }
```

While the agent runs, the state shows as `classifying` with status `B` (Busy). The client polls the State Function as usual; when the agent finishes, the instance is in the `answered` state with status `A`. Instance data:

```json
{
  "message": "How do I reset my card PIN?",
  "triage": {
    "category": "question",
    "summary": "classified by the local provider",
    "$agent": {
      "runId": "0c8f3c2e-…",
      "status": "Completed",
      "decision": "is-question",
      "decisionSource": "Model",
      "reason": "…",
      "stopReason": "stop",
      "iterations": 2,
      "attempts": 1,
      "toolCalls": [
        { "name": "bump", "ok": true, "durationMs": 3 },
        { "name": "lab_script", "ok": true, "durationMs": 41 }
      ],
      "usage": { "promptTokens": 0, "completionTokens": 0, "totalTokens": 0 },
      "session": { "scope": "instance", "resumed": false }
    }
  }
}
```

Run details (tool calls, the decision row) are read from the [`agent-runs`](./agent-runs) function:

```http
GET /core/workflows/ai-agent-lab/instances/msg-001/functions/agent-runs
```

The lab's end-to-end tests and expected results: [AiAgentLab README](https://github.com/burgan-tech/vnext-example/blob/master/tests/Core.IntegrationTests/Tests/AiAgentLab/README.md).

## Client side

- **The client loop does not change.** The agent behaves like an `onEntry` task: the transition call returns, the instance is Busy, the client polls the State Function. There is no need to call an agent-specific endpoint.
- **The result is in the instance data.** The output fields under `agent.output.path` and the `$agent` summary are meant for the client. `$agent.status`, `$agent.decision` and `$agent.decisionSource` tell why the instance reached this state.
- **Watch out for stale output.** A run that produces no output (fallback, exhausted) leaves the previous run's output fields in place; `$agent`, however, is fully rewritten on every run. `$agent.runId` and `$agent.status` tell which run the output belongs to.
- **Prompts, tool arguments/results and sessions** are not served from any read endpoint.

## Known limits (v0.0.107)

- Tool approval (`requiresApproval`, `decision.onApprovalRequest`) is **not implemented**; `requiresApproval: true` is rejected at publish.
- The multi-agent modes present in schema 0.0.62 (`agent.mode: sequential | concurrent | handoff`, `agent.agents`), `prompt.messages`, `prompt.context` and `memory.compaction` are **not read** by runtime v0.0.107. Do not use them.
- There is no way to read previous runs from scripts (`ScriptContext.Agent`); rules read `$agent` from the instance data.
- The model sees the instance data as stored: `x-masking` is **not applied** to the prompt. Take this into account before putting personal data in the prompt.
- HTTP tool calls do not yet get an `Idempotency-Key` header.
- The runtime agent module is loaded only on the **Orchestration host**. On a host without the module every run goes to the fallback and every MCP call returns `503`.

## Related

- [AiAgent State](./state)
- [Agent Component (`sys-agents`)](./agent)
- [`agent-runs` and `dry-run`](./agent-runs)
- [Mcp Task](../tasks/mcp)
- [AI Agent Configuration](/docs/configuration/ai-agent)
- [Workflow → `stateType` enum](../workflow)
- [Dapr Conversation Task](../tasks/dapr-conversation) — for a one-shot LLM call without tools
