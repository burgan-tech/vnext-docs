---
id: agent-runs
title: agent-runs and dry-run
sidebar_label: agent-runs and dry-run
description: The agent-runs function that reads an instance's agent runs, and the dry-run endpoint that tries an agent component without an instance (experimental, v0.0.107)
---

# `agent-runs` and `dry-run`

:::warning[Experimental — v0.0.107]
These endpoints are part of the experimental AI Agent feature; response shapes may change in later releases.
:::

There are two endpoints:

| Endpoint | Purpose |
|---|---|
| `GET /{domain}/workflows/{workflow}/instances/{instance}/functions/agent-runs` | Lists an instance's agent runs and decisions; returns the tool calls of a single run |
| `POST /{domain}/definitions/agents/{key}/dry-run` | Runs an agent component once with sample data, without an instance |

## `agent-runs` function

Returns the instance's agent runs **newest first**, together with their decisions. It serves metadata only: prompts, outputs, tool arguments and results, transcripts and sessions are **never** returned from this endpoint. The place the client should read for the result is the [`$agent` summary](./state#agent-summary) in the instance data; `agent-runs` is for monitoring and debugging.

### Endpoint

```http
GET /{domain}/workflows/{workflow}/instances/{instance}/functions/agent-runs
GET /{domain}/workflows/{workflow}/instances/{instance}/functions/agent-runs?state=classifying&skip=0&take=20
GET /{domain}/workflows/{workflow}/instances/{instance}/functions/agent-runs?runId={runId}
```

### Parameters

| Parameter | Location | Type | Required | Description |
|---|---|---|---|---|
| `domain` | Path | string | Yes | Domain |
| `workflow` | Path | string | Yes | Workflow key |
| `instance` | Path | string | Yes | Instance id (GUID) or key |
| `state` | Query | string | No | Only the runs of this state |
| `skip` | Query | integer | No | Page start (default `0`) |
| `take` | Query | integer | No | Page size, at most `100` (default `20`) |
| `runId` | Query | GUID | No | If given, a single run and its tool calls are returned (`detail` instead of `items`) |

The function has no role check of its own; in this respect it behaves like the [`tasks`](/docs/components/functions/built-in) function.

### Response — list

```json
{
  "items": [
    {
      "id": "0c8f3c2e-5b1a-4a8e-9f3e-2d7c1b6a9e11",
      "transitionId": "…",
      "state": "classifying",
      "entryNo": 1,
      "agentKey": "ai-triage-agent",
      "agentVersion": "1.0.0",
      "providerKey": "local",
      "model": "local",
      "status": "Completed",
      "failureReason": null,
      "attempts": 1,
      "startedAt": "2026-11-30T10:15:02.114Z",
      "finishedAt": "2026-11-30T10:15:02.301Z",
      "durationMs": 187,
      "iterations": 2,
      "toolCallCount": 2,
      "totalTokens": 0,
      "sessionScopeKey": "i:…:ai-agent-lab",
      "sessionResumed": false,
      "selectedTransition": "is-question",
      "decisionSource": "Model",
      "decisionReason": "…"
    }
  ],
  "detail": null
}
```

### Response — single run (`?runId=`)

```json
{
  "items": null,
  "detail": {
    "run": { "id": "0c8f3c2e-…", "state": "classifying", "entryNo": 1, "status": "Completed", "selectedTransition": "is-question", "…": "…" },
    "toolCalls": [
      {
        "id": "…",
        "sequence": 1,
        "iteration": 1,
        "callId": "call_1",
        "name": "bump",
        "kind": 2,
        "bindingRef": null,
        "status": "Completed",
        "error": null,
        "instanceTaskId": null,
        "startedAt": "2026-11-30T10:15:02.150Z",
        "durationMs": 3
      }
    ]
  }
}
```

### Fields

| Field | Description |
|---|---|
| `entryNo` | Which entry into the state this is (`maxEntries` is counted by it) |
| `status` | Run status: `Running`, `Completed`, `ApprovalRequested`, `Failed`, `Timeout`, `BudgetExceeded` |
| `failureReason` | The reason if the run did not complete |
| `sessionScopeKey` / `sessionResumed` | Scope key of the memory session and whether it was resumed |
| `selectedTransition` | The transition taken. In `rules` mode the winning transition is written back here |
| `decisionSource` | `Model`, `Rules`, `Script`, `Fallback`, `Exhausted`, `ApprovalRequest` |
| `toolCalls[].kind` | `1` task, `2` script, `3` MCP |
| `toolCalls[].status` | `Completed`, `Failed`, `Timeout`, `Rejected`, `ApprovalPending`, `Approved`, `Denied`, `Skipped` |
| `toolCalls[].instanceTaskId` | Always `null` in v0.0.107; the task journal row of a kind 1/3 call is correlated by the hash of the key `agent:{runId}:{tool}:{callId}` |

### Errors

| HTTP | Code | When |
|---|---|---|
| `400` | `Instance:100055` | `runId` is not a GUID |
| `404` | `Instance:100054` | `runId` is not a run of this instance |
| `404` | — | Instance not found |

## `dry-run` endpoint

Runs an agent component once with sample data **without an instance**: no journal, no session, no instance-data write; **every tool returns a stub answer**, so the try-out has no side effects. It is meant for trying the instructions, the output schema and the candidate description without binding them to a workflow.

It is open only to callers with roles in `AiAgent:DryRun:Roles`; if the list is empty (default) the endpoint is disabled — see [AI Agent Configuration](/docs/configuration/ai-agent).

### Request

```http
POST /{domain}/definitions/agents/{key}/dry-run?version=1.0.0
Content-Type: application/json

{
  "prompt": "<message>{{ data.message }}</message>",
  "data": { "message": "Someone used my card without permission." },
  "candidates": [
    { "key": "is-question", "when": "The customer asks for information.", "whenSource": "hint" },
    { "key": "is-fraud", "when": "The customer reports fraud.", "whenSource": "description" }
  ]
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `version` | string | No | Agent version (query or body); if empty, the latest |
| `prompt` | string | **Yes** | User prompt; `{{ data.* }}` placeholders are rendered from `data` |
| `data` | object | No | Sample instance data |
| `candidates` | array | No | `{ key, when }` candidates. If given, a `model` decision is tried; if empty, only output is produced without a decision (as in `rules` mode) |

### Response

```json
{
  "status": "Completed",
  "output": { "category": "fraud", "decision": "is-fraud", "reason": "The customer reports an unauthorized card use." },
  "decision": "is-fraud",
  "reason": "The customer reports an unauthorized card use.",
  "failureReason": null,
  "toolCalls": [ { "name": "get_customer", "kind": 1, "status": "Completed", "durationMs": 0, "…": "…" } ],
  "promptTokens": 412,
  "completionTokens": 38,
  "durationMs": 1240
}
```

`decision` is filled only if the returned value is a candidate. If the component is invalid, the provider profile is not defined or the caller is not authorized, the endpoint returns an error (`403` unauthorized, `400` invalid component).

## Related

- [AI Agent Overview](/docs/components/ai-agent)
- [AiAgent State → `$agent` summary](./state#agent-summary)
- [Agent Component (`sys-agents`)](./agent)
- [Function APIs](/docs/components/functions/built-in)
- [AI Agent Configuration](/docs/configuration/ai-agent)
