---
sidebar_position: 5
title: Mcp Task
description: Task that calls a single operation of a remote MCP (Model Context Protocol) server over streamable HTTP (experimental, v0.0.107)
---

# Mcp Task (Type: `24`)

:::warning[Experimental — v0.0.107]
The Mcp task is an experimental feature; its contract may change in later releases. It entered the schema with `@burgan-tech/vnext-schema@0.0.62`.
:::

The Mcp task calls a single operation of a remote **MCP (Model Context Protocol) server** over streamable HTTP. The call is made **inside the Orchestration host**: there is no Execution hop and no remote binding. Every call opens and closes a short-lived MCP client.

It is used in two ways:

- **Standalone** — in `onEntry`, `onExit`, transition `onExecutionTasks` or inside a function, like other tasks.
- **As an agent tool** — the `binding.task` of a `kind: 3` tool of an [agent component](../ai-agent/agent). In this case the runtime overrides `operation`: it discovers the server's tools with `listTools` and calls the one the model selects with `callTool`.

The task **never carries credentials**: `auth` and every header value name a secret (`secretRef`) resolved at call time. The endpoint host must be in the environment's `Mcp:AllowedHosts` list.

## JSON example

```json
{
  "key": "crm-mcp",
  "version": "1.0.0",
  "domain": "core",
  "flow": "sys-tasks",
  "flowVersion": "1.0.0",
  "tags": ["mcp", "crm"],
  "attributes": {
    "type": "24",
    "config": {
      "transport": "http",
      "endpoint": "https://crm-mcp.internal/mcp",
      "auth": { "header": "Authorization", "scheme": "Bearer", "secretRef": "vault/workflow-secret/CRM_MCP_TOKEN" },
      "headers": { "X-Tenant": { "secretRef": "CRM_TENANT" } },
      "operation": "callTool",
      "tool": "search_customer",
      "arguments": { "q": "x" },
      "timeoutSeconds": 20
    }
  }
}
```

## Configuration fields

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `endpoint` | string (URI) | **Yes** | - | Absolute `http(s)` URL of the MCP server. The host must be in `Mcp:AllowedHosts` (checked at publish and on every call) |
| `transport` | string | No | `http` | MCP transport; only streamable HTTP (`http`) is supported |
| `auth` | object | No | - | Authorization header built from a secret: `{header}: {scheme} {secret}`. Fields: `header` (default `Authorization`), `scheme` (e.g. `Bearer`, optional), `secretRef` (**required**) |
| `headers` | object | No | - | Additional request headers; every value is `{ "secretRef": "…" }`. A plain-text value is a **publish error** |
| `operation` | string | No | `callTool` | The MCP operation to run — see [`operation` enum](#operation) |
| `tool` | string | Conditional | - | `callTool`: server tool name. If missing, the call fails with `400` |
| `uri` | string | Conditional | - | `readResource`: resource URI (required) |
| `prompt` | string | Conditional | - | `getPrompt`: prompt name (required) |
| `arguments` | object | No | - | Static call arguments. The input mapping (`SetArguments`) or the agent replaces them |
| `timeoutSeconds` | integer | No | `20` | Per-call timeout, `1`–`120` |

The config is closed (`additionalProperties: false`).

### `secretRef` formats

| Format | Read from |
|---|---|
| `store/bundle/key` (e.g. `vault/workflow-secret/CRM_MCP_TOKEN`) | Dapr secret store (script secret cache) |
| Anything else (e.g. `CRM_TENANT`) | Configuration; `/` → `:` mapping (Vault is loaded at startup) |

## Enum tables

### `operation`

| Value | What it does | Required field | Result (`TaskInvocationResult.Data`) |
|---|---|---|---|
| `callTool` | Calls a server tool | `tool` | The tool's `structuredContent`; otherwise `{ "text": … }` from the text blocks. If the tool reports `isError`, the task fails with `422` |
| `listTools` | Lists the server's tools | - | `[{ name, description, inputSchema }]` |
| `readResource` | Reads a resource | `uri` | Protocol objects |
| `listResources` | Lists resources | - | Array of protocol objects |
| `getPrompt` | Fetches a prompt | `prompt` | Protocol objects |
| `listPrompts` | Lists prompts | - | Array of protocol objects |

### `transport`

| Value | Meaning |
|---|---|
| `http` | MCP streamable HTTP (the only supported transport) |

## Errors

| HTTP | When |
|---|---|
| `400` | No `tool` for `callTool` |
| `403` | The endpoint host is not in `Mcp:AllowedHosts` |
| `408` | `timeoutSeconds` elapsed |
| `422` | The server tool reported `isError` |
| `500` | The secret could not be resolved |
| `502` | Transport error |
| `503` | MCP is not available on this host (the agent module is loaded only on the Orchestration host) |

Failed calls are logged with `30012` (`McpCallFailed`). A task failure is handled by the [error boundary](/docs/how-to/error-handling), as with other tasks.

## Mapping

The Mcp task uses the standard `IMapping` contract. `InputHandler` can change the arguments; `OutputHandler` reads the result through `context.Body`:

```csharp
public class SearchCustomerMapping : IMapping
{
    public Task<ScriptResponse> InputHandler(WorkflowTask task, ScriptContext context)
    {
        ((McpTask)task).SetArguments(new { q = context.Instance.Data.customerName });
        return Task.FromResult(new ScriptResponse());
    }

    public Task<ScriptResponse> OutputHandler(ScriptContext context) =>
        Task.FromResult(new ScriptResponse { Data = new { crm = context.Body?.data } });
}
```

Declarative `input` / `output` blocks can be used as well — see [Declarative Mappings](../declarative-mappings).

## Configuration

```json
"Mcp": { "AllowedHosts": ["crm-mcp.internal"] }
```

`*` allows every host; if the list is empty, **no** host is allowed. Details: [AI Agent Configuration](/docs/configuration/ai-agent#mcp-host-allow-list).

## Examples

vnext-example `ai-agent-lab` does not use an MCP server yet (the lab runs without network using the deterministic `local` provider). Usage as an agent tool: [Agent Component → JSON example](../ai-agent/agent#json-example) (`crm-mcp`, `allow`, `prefix`).

## Related

- [Agent Component (`sys-agents`)](../ai-agent/agent)
- [AiAgent State](../ai-agent/state)
- [AI Agent Configuration](/docs/configuration/ai-agent)
- [Tasks Overview](/docs/components/tasks)
