---
id: agent
title: Agent Component (sys-agents)
sidebar_label: Agent Component
description: Reusable AI agent definition — provider profile, instructions, tools (task, script, MCP), memory, output schema, policy and audit (experimental, v0.0.107)
---

# Agent Component (`sys-agents`)

:::warning[Experimental — v0.0.107]
The `sys-agents` component is an experimental feature; its contract may change in later releases. Schema: `agent-definition.schema.json`, shipped with `@burgan-tech/vnext-schema@0.0.62`.
:::

The agent component is the **reusable agent definition** run by one or more [AiAgent states](./state): which provider profile to talk to, the system instructions, the tools the model can call, conversation memory, the schema of the structured output, budgets (policy) and audit settings. It is stored in the domain as a record of the `sys-agents` flow; in vnext-example it lives in the `core/Agents/` folder.

The component **never carries an endpoint, model name or key.** `provider` is the name of a profile configured in the environment (`AiAgent:Providers:{name}`); the same component can run with `local` in a test environment and with the corporate LLM profile in production — see [AI Agent Configuration](/docs/configuration/ai-agent).

## JSON example

```json
{
  "key": "triage-agent",
  "flow": "sys-agents",
  "flowVersion": "1.0.0",
  "domain": "core",
  "version": "1.0.0",
  "tags": ["triage"],
  "attributes": {
    "provider": "bank-llm",
    "instructions": { "text": "You classify customer messages." },
    "model": { "temperature": 0, "maxOutputTokens": 1024 },
    "tools": [
      {
        "kind": 1,
        "name": "get_customer",
        "description": "Customer by id.",
        "parameters": {
          "type": "object",
          "properties": { "customerId": { "type": "string" } },
          "required": ["customerId"]
        },
        "binding": {
          "task": { "key": "get-customer", "domain": "core", "flow": "sys-tasks", "version": "1.0.0" },
          "mapping": { "location": "./src/GetCustomerTool.csx", "code": "<base64>" }
        }
      },
      {
        "kind": 2,
        "name": "days_since",
        "description": "Days since an ISO date.",
        "parameters": {
          "type": "object",
          "properties": { "date": { "type": "string" } },
          "required": ["date"]
        },
        "binding": {
          "code": { "location": "dynamicExpresso", "encoding": "NAT", "code": "(now - DateTime.Parse(args.date)).TotalDays" }
        }
      },
      {
        "kind": 3,
        "binding": {
          "task": { "key": "crm-mcp", "domain": "core", "flow": "sys-tasks", "version": "1.0.0" },
          "allow": ["search_customer"],
          "prefix": "crm_"
        }
      }
    ],
    "memory": { "mode": "state", "storage": "local", "maxMessages": 40, "retentionDays": 30 },
    "output": {
      "schema": {
        "type": "object",
        "properties": { "category": { "type": "string" } },
        "required": ["category"]
      }
    },
    "policy": {
      "maxIterations": 6,
      "maxToolCalls": 10,
      "maxTokens": 30000,
      "timeoutSeconds": 60,
      "retry": { "maxAttempts": 2, "backoffMs": 500, "on": ["429", "5xx", "timeout"] },
      "onProviderError": "fallback"
    },
    "audit": { "transcript": "none", "persistToolResults": true }
  }
}
```

## Field reference

### Top-level fields

| Field | Type | Required | Description |
|---|---|---|---|
| `key` | string | **Yes** | Agent key (`^[a-z0-9-]+$`) |
| `version` | string | **Yes** | `Major.Minor.Patch` |
| `domain` | string | **Yes** | Domain |
| `flow` | string | **Yes** | Always `sys-agents` |
| `flowVersion` | string | **Yes** | Flow version |
| `tags` | string[] | **Yes** | At least one tag |
| `attributes` | object | **Yes** | Agent definition (below) |

### `attributes`

| Field | Type | Required | Description |
|---|---|---|---|
| `provider` | string | **Yes** | Provider profile name (`AiAgent:Providers:{name}`). Not an endpoint or a key |
| `instructions` | object | **Yes** | System prompt: `text` (inline) or a file embedded by the CLI at packaging time (`location` + `code`, `encoding`: `B64` default / `NAT`). It is **not** a template over instance data |
| `output` | object | **Yes** | `output.schema`: JSON schema of the produced object; its root must be `"type": "object"` |
| `policy` | object | **Yes** | Budgets and retry — see [Policy](#policy) |
| `runtime` | string | No | Agent runtime; the only value is `maf` (Microsoft Agent Framework, default) |
| `model` | object | No | Sampling settings sent to the provider: `temperature`, `maxOutputTokens` (per model call), `topP` |
| `tools` | array | No | Inline tool definitions — see [Tools](#tools) |
| `memory` | object | No | Default conversation memory; the state can override it — see [Memory and session resumption](#memory-and-session-resumption) |
| `audit` | object | No | What the run journal stores: `transcript` (`none` / `summary` / `full`), `persistToolResults` (bool), `redact` (JSON paths masked before storing) |

`output.schema` is sent to the model as the structured output contract. In a state with `decision.mode: model`, the runtime adds a required `decision` enum made of the candidate keys and a `reason` field to this schema; do not write them into the schema yourself.

## Tools

Every tool is defined inline. The model selects a tool by its `name` and `description` and produces arguments according to the `parameters` schema.

| Field | Type | Required | Description |
|---|---|---|---|
| `kind` | integer | **Yes** | `1` task, `2` script, `3` MCP — see [`kind` enum](#tool-kind) |
| `name` | string | kind 1, 2 | The name the model sees, `^[a-zA-Z0-9_-]{1,64}$`; unique within the agent. Not used for kind 3 |
| `description` | string | kind 1, 2 | What the tool does; the model selects the tool based on it |
| `parameters` | object | kind 1, 2 | JSON schema of the arguments; root `"type": "object"` |
| `binding` | object | **Yes** | What runs when the model calls the tool — depends on `kind` (below) |
| `roles` | string[] | No | Caller roles that can see the tool; if empty, everyone |
| `timeoutSeconds` | integer | No | Per-tool timeout |
| `resultMaxChars` | integer | No | Number of result characters the model receives |
| `requiresApproval` | boolean | No | Human approval. **Not implemented** in v0.0.107; `true` is rejected at publish |

### `binding` fields

| Field | kind | Description |
|---|---|---|
| `task` | 1, 3 | kind 1: the `sys-tasks` component to run. kind 3: an [Mcp task](../tasks/mcp) (type `24`) |
| `mapping` | 1 | Optional C# `IMapping`; without it the arguments become the task body. Cannot be used together with `input` / `output` |
| `input` / `output` | 1 | Declarative blocks (same shape as a task binding) — see [Declarative Mappings](../declarative-mappings). Cannot be used together with `mapping` |
| `code` | 2 | Script: a `location: "dynamicExpresso"` + `encoding: "NAT"` expression or a C# `IToolHandler` |
| `allow` | 3 | Server tool names exposed to the model (at least one). By default **no** server tool is exposed |
| `prefix` | 3 | Prefix prepended to every server tool name (`^[a-zA-Z0-9_-]*$`) |
| `discoveryCacheMinutes` | 3 | How long the server's tool list is reused (default `10`) |

### How tool kinds work

**kind 1 — task.** A `sys-tasks` component runs through the task engine, in its own DI scope and in a parallel branch of the script context. The tool **does not write** instance data. The arguments become the branch body; `binding.mapping` or `binding.input` / `binding.output` reshape them. Every call writes a row to the task journal (`InstanceTasks`); that row is visible in the [`tasks`](/docs/components/functions/built-in) function. A FanOut task cannot be a tool. To start a subflow, use a SubProcess task with `sync: true`.

**kind 2 — script.** The Dynamic Expresso expression sees the variables `args` (the model's arguments), `data` (latest instance data, read-only) and `now`. C# alternative:

```csharp
public class DaysSinceTool : ScriptBase, IToolHandler
{
    public Task<object?> Handler(JsonElement args, ScriptContext context)
    {
        var date = DateTime.Parse(args.GetProperty("date").GetString()!);
        return Task.FromResult<object?>(new { days = (DateTime.UtcNow - date).TotalDays });
    }
}
```

The return value is serialized to JSON and given to the model; the handler must not write instance data.

**kind 3 — MCP.** The runtime lists the tools on the server of the bound [Mcp task](../tasks/mcp) (cached for `discoveryCacheMinutes`) and makes calls through the task engine. Only the names in `allow` are exposed to the model, with `prefix`. Name collisions after prefixing are skipped and logged (`30010`). In this usage the runtime overrides the Mcp task's `operation` with `listTools` / `callTool`.

## Memory and session resumption

`memory` determines whether an AiAgent state continues the conversation across entries. The state's `agent.memory` overrides the component's settings.

| Field | Type | Description |
|---|---|---|
| `mode` | string | Scope — see [`memory.mode` enum](#memorymode) |
| `key` | string | Key template; **required** with `mode: key`, not allowed in other modes |
| `storage` | string | `local`: the runtime stores the messages. `provider`: the provider stores the conversation, only the conversation id is kept (requires the profile's `SupportsServiceSessions` support) |
| `maxMessages` | integer | Number of stored messages; the oldest are trimmed (never starting with a tool result) |
| `retentionDays` | integer | Days the session is kept after the last write |
| `resetOn` | string[] | Events that reset the session: `agentVersionChange` (default), `instructionsChange` |

- A session is reset when the agent version (default) or the instructions change (log `30007`).
- `state` and `flow` sessions are bound to the instance; they are cascade-deleted when the instance is deleted. `key` sessions are shared across instances and remain until they expire.
- The local message list is compressed and encrypted with AES-256-GCM using a new random key on every write. Deleting the row destroys the content and its key together.
- If there are two concurrent writers to a `key` session, the one that read the older version loses (log `30008`).
- Expired sessions are cleaned up in the background (`AiAgent:SessionSweepIntervalMinutes`).

Whether the session was resumed is visible in `$agent.session`: `{ "scope": "instance", "resumed": true }`. In the vnext-example `ai-agent-lab` flow, the second entry into the state with `memory.mode: flow` yields `resumed: true`.

## Policy

The component policy sets the budgets; the state can **only narrow** them with `agent.policy`. All values are additionally bounded by the environment ceilings (`AiAgent:MaxRunSeconds`, `MaxIterations`, `MaxToolCalls`, `MaxTokens`) — a value above a ceiling is a publish error.

| Field | Type | Description |
|---|---|---|
| `maxIterations` | integer ≥ 1 | Number of model turns |
| `maxToolCalls` | integer ≥ 0 | Number of tool calls (`0` disables tools) |
| `maxTokens` | integer ≥ 1 | Total tokens |
| `timeoutSeconds` | integer ≥ 1 | Timeout for the whole run |
| `toolTimeoutSeconds` | integer ≥ 1 | Per-tool timeout |
| `resultMaxChars` | integer ≥ 1 | Number of tool result characters the model receives |
| `maxEntries` | integer ≥ 1 | After how many entries into the state `decision.onExhausted` is taken (usually defined in the state policy) |
| `retry` | object | Provider call retry within a run: `maxAttempts` (1–5, including the first attempt), `backoffMs`, `on` (`429`, `5xx`, `timeout`) |
| `onProviderError` | string | When retries are exhausted: `fallback` (take `decision.fallback`) or `fault` (fault the transition; the error boundary decides) |

When a budget is exceeded the run ends with status `BudgetExceeded`, when the timeout elapses with `Timeout`, and the state takes `decision.fallback`.

## Publish validation

| Rule |
|---|
| `provider` and `instructions` are required; `runtime` can only be `maf` |
| `output.schema` and every tool's `parameters` must be `"type": "object"` |
| Tool names match `^[a-zA-Z0-9_-]{1,64}$` and are unique within the agent (for kind 3, the name after prefixing) |
| kind 1 requires `binding.task`; `binding.mapping` and `binding.input`/`output` cannot coexist |
| kind 2 requires `binding.code`; the code must be decodable |
| kind 3 requires `binding.task` and a non-empty `binding.allow` |
| Policy values are positive and within environment ceilings; `retry.maxAttempts` 1–5 |
| `memory.mode: key` → `memory.key` required; `key` forbidden in other modes |
| `requiresApproval: true` is rejected (no approval yet) |

Task references are not resolved at publish; a task that cannot be resolved makes the tool call fail.

## Enum tables

### Tool `kind`

| Value | Name | What runs |
|---|---|---|
| `1` | Task | An existing `sys-tasks` component, through the task engine |
| `2` | Script | A Dynamic Expresso expression or C# `IToolHandler` |
| `3` | MCP | Server tools exposed by an Mcp task (type `24`) |

### `memory.mode`

| Value | Scope |
|---|---|
| `none` | Every entry starts clean; no session row |
| `state` | Per instance + state |
| `flow` | Per instance; shared by all agent states of the flow |
| `key` | Across instances; by the rendered `memory.key` template |

### `memory.storage`

| Value | Meaning |
|---|---|
| `local` | The runtime stores messages encrypted (default) |
| `provider` | The provider stores the conversation; only the id is kept |

### `audit.transcript`

| Value | Meaning |
|---|---|
| `none` | No transcript is kept |
| `summary` | Final answer and tool call summaries |
| `full` | Every message |

### `policy.onProviderError`

| Value | Meaning |
|---|---|
| `fallback` | `decision.fallback` is taken |
| `fault` | The transition faults; the error boundary decides |

## Examples

- [`ai-triage-agent.json`](https://github.com/burgan-tech/vnext-example/blob/master/core/Agents/ai-agent-lab/ai-triage-agent.json) — `local` provider, kind 2 (`bump`) and kind 1 (`lab_script`) tools, `memory: none`, output schema

## Related

- [AI Agent Overview](/docs/components/ai-agent)
- [AiAgent State](./state)
- [Mcp Task](../tasks/mcp)
- [`agent-runs` and `dry-run`](./agent-runs)
- [AI Agent Configuration](/docs/configuration/ai-agent)
- [Declarative Mappings](../declarative-mappings)
