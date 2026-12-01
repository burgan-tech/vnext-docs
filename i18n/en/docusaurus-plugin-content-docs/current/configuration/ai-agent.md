---
sidebar_position: 8
title: AI Agent Configuration
description: Orchestration host settings for the AiAgent state and Mcp task — provider profiles, MCP host allow-list, cost and latency ceilings, dry-run roles (experimental, v0.0.107)
---

# AI Agent Configuration

:::warning[Experimental — v0.0.107]
AI Agent and the Mcp task are experimental features; the settings below may change in later releases.
:::

The AI Agent runtime (`BBT.Workflow.Modules.Agents`: Microsoft Agent Framework, Microsoft.Extensions.AI, OpenAI SDK, ModelContextProtocol) is loaded **only on the Orchestration host**. The `AiAgent` and `Mcp` sections on this page are Orchestration host configuration. On a host without the module, every agent run takes `decision.fallback` and every MCP call returns `503`.

## Example

```json
{
  "AiAgent": {
    "Providers": {
      "bank-llm": {
        "Kind": "openai-compatible",
        "Endpoint": "https://llm.internal/v1",
        "Model": "qwen3-32b",
        "ApiKeySecretRef": "vault/workflow-secret/LLM_KEY",
        "StructuredOutput": "jsonSchema"
      },
      "local": { "Kind": "local", "Model": "local" }
    },
    "MaxRunSeconds": 120,
    "MaxIterations": 12,
    "MaxToolCalls": 20,
    "MaxTokens": 100000,
    "MaxConcurrentRuns": 32,
    "MaxSessionBytes": 262144,
    "MaxTranscriptBytes": 1048576,
    "SessionSweepIntervalMinutes": 60,
    "DryRun": { "Roles": [] }
  },
  "Mcp": { "AllowedHosts": ["crm-mcp.internal"] }
}
```

## Provider profiles

When an [agent component](/docs/components/ai-agent/agent) says `provider: "bank-llm"`, the runtime uses the `AiAgent:Providers:bank-llm` profile. The endpoint, model and key live **in the profile**, not in the component; so the same component moves between environments unchanged and the key never enters the domain package.

| Key | Description |
|---|---|
| `Kind` | `openai-compatible` (an OpenAI-compatible chat completions endpoint) or `local` (network-free, deterministic test provider) |
| `Endpoint` | Base URL for `openai-compatible` (e.g. `https://llm.internal/v1`) |
| `Model` | Model name at the provider |
| `ApiKeySecretRef` | Secret reference of the API key: `store/bundle/key` is read from the Dapr secret store, anything else from configuration (`/` → `:`) |
| `StructuredOutput` | `jsonSchema`: native JSON-schema output mode. `json`: JSON mode + the schema appended to the instructions (for endpoints without native JSON-schema support) |
| `SupportsServiceSessions` | `true` if the profile supports provider-side conversation storage; `memory.storage: provider` requires it |

The OpenAI SDK's own retries are disabled; retry is managed by the agent's `policy.retry`.

### `local` provider

`Kind: local` never goes to the network and gives repeatable results; it is for integration tests and local development (vnext-example `ai-agent-lab` uses it):

1. On the first turn it calls **every tool** offered to the model **once**; it produces the arguments from the tool's `parameters` schema.
2. It then builds the answer from the output schema: for each field `const` → `default` → first `enum` value → empty.

Therefore the `decision` enum always resolves to the **first candidate** and an `enum` field always gets its first value.

## Cost and latency ceilings

Environment ceilings are the upper bound for the `policy` values of agent components and states. A component policy value above a ceiling is a **publish error**.

| Key | Example value | Bounds |
|---|---|---|
| `MaxRunSeconds` | `120` | `policy.timeoutSeconds` — total duration of a run |
| `MaxIterations` | `12` | `policy.maxIterations` — model turns |
| `MaxToolCalls` | `20` | `policy.maxToolCalls` |
| `MaxTokens` | `100000` | `policy.maxTokens` — total tokens per run |
| `MaxConcurrentRuns` | `32` | Concurrent runs per host (bulkhead). When full, a new run does not wait; it takes `decision.fallback` |
| `MaxSessionBytes` | `262144` | Size of a memory session |
| `MaxTranscriptBytes` | `1048576` | Size of a stored transcript |
| `SessionSweepIntervalMinutes` | `60` | Interval for cleaning up expired sessions (in batches of 1000); `0` disables it |

No database connection is held while waiting for the provider. Because an agent run keeps the instance Busy, choose `MaxRunSeconds` in line with your transition/client expectations.

## Dry-run roles

`AiAgent:DryRun:Roles` lists the roles that can call the [`dry-run`](/docs/components/ai-agent/agent-runs#dry-run-endpoint) endpoint. **An empty list (default) disables the endpoint.** Roles are resolved through the [Caller Role Provider](./caller-role-provider).

## MCP host allow-list

`Mcp:AllowedHosts` lists the hosts that [Mcp tasks](/docs/components/tasks/mcp) can call:

| Value | Meaning |
|---|---|
| `["crm-mcp.internal", …]` | Only these hosts |
| `["*"]` | Every host |
| `[]` (empty) | **No** host — all MCP calls are rejected |

The check is made both at publish and **on every call**; a call to a host that is not allowed returns `403`. Do not use `*` in production.

## Database and retention

The agent journal is in four tables in the flow schema and is cascade-deleted when the instance is deleted:

| Table | Row | Read by |
|---|---|---|
| `InstanceAgentRuns` | One run per state entry | [`agent-runs`](/docs/components/ai-agent/agent-runs) |
| `InstanceAgentToolCalls` | Per tool call | `agent-runs?runId=` |
| `InstanceAgentDecisions` | Decision per run | `agent-runs` |
| `AgentSessions` | Session per memory scope (encrypted) | Runtime |

None of them are part of frequently read paths such as instance GET/listing or the State Function. Run rows are **not atomic** with the instance-data write: a crash after the provider call and before commit loses the run rows; the instance stays Busy and stuck-Busy recovery kicks in.

## Observability

| Signal | Source |
|---|---|
| Span `Agent.Run/{state}` | `BBT.Workflow.Agents.Run` |
| A `gen_ai` span per model call | `BBT.Workflow.Agents` (Microsoft.Extensions.AI OpenTelemetry) |
| A task span per kind 1 / kind 3 tool call | Task engine |
| Logs `30001`–`30014` | `WorkflowLogs`, AI Agent region (e.g. `30007` session reset, `30008` session write conflict, `30010` MCP tool name collision, `30012` MCP call failed) |

Both span sources are in the `AdditionalSources` list of the Orchestration telemetry — see [Telemetry](./telemetry).

## Related

- [AI Agent Overview](/docs/components/ai-agent)
- [Agent Component (`sys-agents`)](/docs/components/ai-agent/agent)
- [Mcp Task](/docs/components/tasks/mcp)
- [`agent-runs` and `dry-run`](/docs/components/ai-agent/agent-runs)
