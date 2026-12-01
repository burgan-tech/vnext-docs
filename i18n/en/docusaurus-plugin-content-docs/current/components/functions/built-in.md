---
sidebar_position: 1
title: Built-in Functions
description: System API — State, Data, View functions; long-polling, ETag
---

# Function APIs

Function APIs provide system-level operations for workflow instances. These built-in functions enable clients to query instance state, retrieve data, and obtain view information without directly accessing the workflow engine internals.

## Table of Contents

1. [Overview](#overview)
2. [State Function](#state-function)
3. [Data Function](#data-function)
4. [View Function](#view-function)
5. [Master Function](#master-function)
6. [Instance Correlation Function](#instance-correlation-function)
7. [File Function](#file-function)
8. [Authorization](#authorization)
9. [Function Metrics](#function-metrics)
10. [Best Practices](#best-practices)
11. [Related Documentation](#related-documentation)

## Overview

The vNext Runtime platform provides three core function APIs that are automatically available for every workflow instance:

| Function | Purpose | Endpoint Pattern |
|----------|---------|------------------|
| **State** | Long-polling for instance state | `GET /{domain}/workflows/{workflow}/instances/{instance}/functions/state` |
| **Data** | Retrieve instance data | `GET /{domain}/workflows/{workflow}/instances/{instance}/functions/data` |
| **View** | Get view content | `GET /{domain}/workflows/{workflow}/instances/{instance}/functions/view` |
| **Instance Correlation** (v0.0.99) | Downward tree of the subflows/subprocesses an instance spawned | `GET /{domain}/workflows/{workflow}/instances/{instance}/functions/instance-correlation` |
| **File** <sup>New</sup> v0.0.100 | Bytes of an `x-storage` file referenced by the instance data | `GET\|HEAD /{domain}/workflows/{workflow}/instances/{instance}/functions/file?file=` |
| **Agent Runs** <sup>New</sup> v0.0.107 *(experimental)* | The instance's AI agent runs and decisions (metadata) — see [`agent-runs`](/docs/components/ai-agent/agent-runs) | `GET /{domain}/workflows/{workflow}/instances/{instance}/functions/agent-runs` |

:::warning[`hierarchy` removed (v0.0.99)]
The old `…/functions/hierarchy` route was removed in v0.0.99 and replaced by [`instance-correlation`](#instance-correlation-function). There is **no alias** — the old path falls through to custom-function resolution and returns `404`.
:::

> **Note:** For Schema Function and custom user-defined functions, see [Custom Functions](/docs/components/functions/custom). System function keys shadow a custom function of the same name; <sup>New</sup> v0.0.100 `file` is now a reserved system name too, so a custom function keyed `file` cannot be called on the instance route.

> **Note (`history: "none"`):** <sup>New</sup> v0.0.100 For an instance whose workflow sets `attributes.history: "none"`, the task-history functions `functions/tasks` and `functions/actions?taskId=` answer `200` with an **empty list** (no task records are written; `actions` does not return `404`). See [Workflow → History mode](/docs/components/workflow#history-mode).

> **Note (running tasks):** <sup>New</sup> v0.0.102 `functions/tasks` no longer lists a task while it is running. The journal row is written once, at completion, with its final `status` (`completed` | `faulted`), `businessStatus`, payloads and timings; rows with `waiting` / `busy` exist only for tasks journaled by older runtimes. A row on a current runtime:
>
> ```json
> { "id": "…", "taskKey": "send-otp", "status": "completed", "businessStatus": "success",
>   "startedAt": "…", "finishedAt": "…", "durationMs": 184.2 }
> ```

:::caution[QueryRoles authorization]
All read functions (**state**, **data**, **view**, **schema**) authorize the caller against the `queryRoles` defined on the instance's **current state** and the flow level. If the caller has no `allow` role, the function returns **`403`**. See [QueryRoles authorization in read functions](#queryroles-authorization-in-read-functions).
:::

These functions enable:
- Real-time state monitoring (long-polling)
- Efficient data retrieval with ETag support
- Dynamic view rendering with platform-specific content

## State Function

The State function provides real-time status information about a workflow instance. It is designed for long-polling scenarios where clients need to monitor instance state changes.

### Endpoint

```http
GET /{domain}/workflows/{workflow}/instances/{instance}/functions/state
```

### Parameters

| Parameter | Location | Type | Required | Description |
|-----------|----------|------|----------|-------------|
| `domain` | Path | string | Yes | Domain name |
| `workflow` | Path | string | Yes | Workflow key |
| `instance` | Path | string | Yes | Instance ID |

### Response

```json
{
  "data": {
    "href": "/core/workflows/oauth-flow/instances/f410f37d-dc4b-4442-af84-e3a4707bd949/functions/data"
  },
  "view": {
    "hasView": true,
    "loadData": true,
    "href": "/core/workflows/oauth-flow/instances/f410f37d-dc4b-4442-af84-e3a4707bd949/functions/view"
  },
  "master": {
    "href": "/core/workflows/oauth-flow/instances/f410f37d-dc4b-4442-af84-e3a4707bd949/functions/master"
  },
  "interaction": {
    "terminateLongPoll": false,
    "fallbackTimeoutSeconds": 120
  },
  "state": "review",
  "stateType": "intermediate",
  "stateSubType": "human",
  "stateLabels": [
    { "label": "İnceleme", "language": "tr-TR" },
    { "label": "Review", "language": "en-US" }
  ],
  "status": "A",
  "activeCorrelations": [
    {
      "href": "/core/workflows/oauth-flow/instances/f410f37d-dc4b-4442-af84-e3a4707bd949/functions/data",
      "correlationId": "corr-123",
      "parentState": "parent-state",
      "subFlowInstanceId": "sub-instance-456",
      "subFlowType": "SubFlow",
      "subFlowDomain": "core",
      "subFlowName": "approval-subflow",
      "subFlowVersion": "1.0.0",
      "isCompleted": false,
      "status": "Running",
      "currentState": "pending-approval"
    }
  ],
  "transitions": [
    {
      "href": "/core/workflows/oauth-flow/instances/f410f37d-dc4b-4442-af84-e3a4707bd949/transitions/approve",
      "name": "approve",
      "labels": [{ "label": "Approve", "language": "en-US" }],
      "target": {
        "key": "approved",
        "stateType": "finish",
        "stateSubType": "success",
        "labels": [{ "label": "Approved", "language": "en-US" }]
      },
      "view": {
        "hasView": false,
        "loadData": true,
        "href": "/core/workflows/oauth-flow/instances/f410f37d-dc4b-4442-af84-e3a4707bd949/functions/view?transitionKey=approve"
      },
      "schema": {
        "hasSchema": true,
        "href": "/core/workflows/oauth-flow/instances/f410f37d-dc4b-4442-af84-e3a4707bd949/functions/schema?transitionKey=approve"
      }
    },
    {
      "href": "/core/workflows/oauth-flow/instances/f410f37d-dc4b-4442-af84-e3a4707bd949/transitions/reject",
      "name": "reject",
      "view": {
        "hasView": false,
        "loadData": true,
        "href": "/core/workflows/oauth-flow/instances/f410f37d-dc4b-4442-af84-e3a4707bd949/functions/view?transitionKey=reject"
      },
      "schema": {
        "hasSchema": true,
        "href": "/core/workflows/oauth-flow/instances/f410f37d-dc4b-4442-af84-e3a4707bd949/functions/schema?transitionKey=reject"
      }
    }
  ],
  "eTag": "W/\"abc123def456\""
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `data` | `object` | Link to retrieve instance data |
| `data.href` | `string` | Data function endpoint URL |
| `view` | `object` | View information for current state |
| `view.hasView` | `boolean` | Whether a view exists for the current state |
| `view.href` | `string` | View function endpoint URL |
| `view.loadData` | `boolean` | Whether view requires instance data |
| `master` | `object` | Link to retrieve the instance's **master schema** — see [Master Function](#master-function) |
| `master.href` | `string` | Master function endpoint URL |
| `interaction` | `object` | Long-poll interaction directive, served when the caller passes the interaction gate (`rule`, else `roles`, else allow). Publication depends on `terminate` — see [Interaction block publication rule](#interaction-block-publication-rule) |
| `interaction.terminateLongPoll` | `boolean` | Always present. `true`: terminate the long-poll and acknowledge via `ack`. `false`: keep polling, using `fallbackTimeoutSeconds` as the long-poll window |
| `interaction.fallbackTimeoutSeconds` | `integer` | Always present. Effective window in seconds (the state's own value or the parent override; default `60`) |
| `interaction.ack` | `object` | Acknowledge endpoint href. Present **only** when `terminateLongPoll` is `true`; in a subflow chain it is rewritten to the polled (top) instance |
| `state` | `string` | Current state of the instance |
| `stateType` | `string` | Displayed state's type, camelCase: `initial`, `intermediate`, `finish`, `subFlow`, `wizard` |
| `stateSubType` (v0.0.99) | `string` | Displayed state's sub type, camelCase: `none`, `success`, `error`, `terminated`, `suspended`, `busy`, `human`, `cancelled`, `timeout`. Describes the active subflow's state while one runs |
| `stateLabels` (v0.0.99) | `array` | Displayed state's `labels` (`[{ label, language }]`, all languages; omitted when none declared) |
| `status` | `string` | Instance status code (A=Active, C=Completed, etc.) |
| `activeCorrelations` | `array` | Active sub-flows and correlations |
| `transitions` | `array` | Available transitions from current state (filtered by role grants in +) |
| `transitions[].labels` (v0.0.99) | `array` | The transition's `labels` (all languages; omitted when none). Also on scheduled entries |
| `transitions[].target` (v0.0.99) | `object` | Target state: `key`, `stateType`, `stateSubType`, `labels`, `subFlow` (only for a subFlow target — the process key). `$self` resolves to the listing state (scheduled: the job's source state). Unresolvable target → `{ key }` only |
| `transitions[].view` | `object` | View info for the transition |
| `transitions[].view.hasView` | `boolean` | Whether a view exists for this transition |
| `transitions[].view.loadData` | `boolean` | <sup>New</sup> v0.0.107 The `loadData` declared on the transition's view binding — `false` opens the form empty. Undeclared → `true` (`false` for a parent-added shared transition); with several view entries, the **first** entry's value — see [A transition view's `loadData`](#a-transition-views-loaddata) |
| `transitions[].schema` | `object` | Schema link for the transition (if defined) |
| `transitions[].schema.hasSchema` | `boolean` | Whether a schema exists for this transition. <sup>New</sup> v0.0.105 Declared-only (`schema` or a non-empty `schemas`), like `hasView` — it can be `true` even when no rule-based `schemas` entry matches this caller; the schema function then answers `404` |
| `transitions[].schema.href` | `string` | Schema function endpoint URL with transitionKey |
| `eTag` | `string` | ETag for cache validation |

:::note[ResponseShapeVersion v14 (v0.0.99)]
v13 shipped in v0.0.98 (the `terminate: false` interaction fix); v14 in v0.0.99 (labels and targets); <sup>New</sup> v0.0.107 v15 (`transitions[].view.loadData` carries the binding's value). Each bump invalidates existing state ETags once. In v0.0.99 **`timeout.target` changed from a string to the same object as `transitions[].target`** (breaking, in place) — read `timeout.target.key`.
:::

### A transition view's `loadData`

<sup>New</sup> v0.0.107 ([#1319](https://github.com/burgan-tech/vnext/pull/1319)) Each `transitions[]` entry answers `view.loadData` with the `loadData` **declared on that transition's view binding**. Before, a transition outside an active subflow always answered `true` — a form declared `loadData: false` opened pre-filled with the record's data — and a parent-added shared transition listed while a subflow runs always answered `false`.

```json
{ "name": "request-info", "view": { "href": ".../functions/view?transitionKey=request-info", "hasView": true, "loadData": false } }
```

| Binding | `hasView` | `loadData` |
|---|---|---|
| `loadData: false` | `true` | `false` |
| `loadData: true` | `true` | `true` |
| no `loadData` | `true` | `true` ¹ |
| no view | `false` | `true` ¹ |
| several view entries | `true` | the **first** entry's |
| subflow's own entry (subflow active) | as the subflow answers | as the subflow answers |
| scheduled entry (`kind: "scheduled"`) | `false` | `false` |

¹ For the instance's own transitions. A shared transition the **parent** adds while a subflow is active answers `false` in both rows (`hasView` stays as shown). This per-path difference is deliberate and unchanged.

- **First-entry rule:** with several view entries the state function does not evaluate their rules; it reports the **first** entry's `loadData` (as for the state's own view link). The view function picks the entry by its rules. If you need a specific value, **give every entry the same `loadData`**; otherwise a form served from a later entry can open empty (or pre-filled) against that entry's declaration.
- **Subflow entries:** an active subflow's own entries carry the subflow runtime's answer, relayed by the parent. Deploy a subflow's domain **before (or with)** its parent's — a subflow still on an older runtime keeps answering `true`, and the parent's cache version bump does not change that.
- `ResponseShapeVersion` moved to **v15**: a long-poller parked behind 304 gets the corrected body once (200).
- The view function's own response does not carry `loadData`; only the state function changed.

### Interaction block publication rule

| `terminate` | When is the block served? | `ack` | Client |
|---|---|---|---|
| `true` | Only while an ack is outstanding (unchanged since v0.0.95) | Present | Stop polling, complete the interaction, `POST …/longpoll/ack` |
| `false` | (v0.0.98) Whenever the instance is in the declaring state | **Absent** — nothing is armed server-side | Keep polling; `fallbackTimeoutSeconds` replaces the client's default long-poll window (default 60 s; declared 120 → poll 120 s) |

```json
"interaction": { "terminateLongPoll": false, "fallbackTimeoutSeconds": 120 }
"interaction": { "terminateLongPoll": true, "fallbackTimeoutSeconds": 60, "ack": { "href": "/api/v1/core/workflows/account-opening/instances/{id}/longpoll/ack" } }
```

v0.0.95–v0.0.97 suppressed the block for `terminate: false` (regression); fixed in v0.0.98.

### Transition filtering by role grants

The `transitions` array returned by the State function is filtered by **transition role grants**. Only transitions for which the caller has an allowed role are included. Roles can be static (e.g. from your identity provider) or the predefined system roles **$InstanceStarter** (the actor who started the instance) and **$PreviousUser** (the actor who triggered the previous transition). Use `view.hasView` and `schema.hasSchema` to avoid unnecessary view or schema requests and 404s.

### Active Correlations

When a workflow has active sub-flows or correlations, they are included in the response:

| Field | Description |
|-------|-------------|
| `correlationId` | Unique correlation identifier |
| `parentState` | Parent workflow state |
| `subFlowInstanceId` | Sub-flow instance ID |
| `subFlowType` | Type of sub-flow (SubFlow, SubProcess) |
| `subFlowDomain` | Domain of the sub-flow |
| `subFlowName` | Name of the sub-flow workflow |
| `subFlowVersion` | Version of the sub-flow |
| `isCompleted` | Whether the sub-flow has completed |
| `status` | Current status of the sub-flow |
| `currentState` | Current state of the sub-flow |

### Use Cases

1. **Long-Polling**: Clients can poll this endpoint to detect state changes
2. **State Monitoring**: Dashboard applications monitoring workflow progress
3. **Transition Discovery**: Dynamically discovering available user actions
4. **Sub-Flow Tracking**: Monitoring progress of parallel sub-workflows

### Subflow completion window

While a **subflow completion** is still propagating to the parent, the **State** response reflects the parent instance **status** correctly so it is not shown as **Completed** too early.

### Telemetry

Structured logging is more uniform across the runtime, and **TaskCoordinator** execution is instrumented with **spans** so you can follow task work in your tracing backend alongside **ParentInstanceId**-style correlation.

### ParentInstanceId in trace and logs

Trace and logging include **ParentInstanceId** when applicable (e.g. subflow, cross-domain trigger). You can correlate logs and traces for child instances with their parent instance id.

### Example Request

```http
GET /core/workflows/oauth-authentication-workflow/instances/f410f37d-dc4b-4442-af84-e3a4707bd949/functions/state HTTP/1.1
Host: api.example.com
Accept: application/json
```

## Data Function

The Data function retrieves the current data of a workflow instance. It supports ETag-based caching for efficient data synchronization.

> **Filtering:** For advanced filtering capabilities including GraphQL-style queries, logical operators, and aggregations, see [Instance Filtering Guide](/docs/how-to/instance-filtering).

### Endpoint

```http
GET /{domain}/workflows/{workflow}/instances/{instance}/functions/data
```

### Parameters

| Parameter | Location | Type | Required | Description |
|-----------|----------|------|----------|-------------|
| `domain` | Path | string | Yes | Domain name |
| `workflow` | Path | string | Yes | Workflow key |
| `instance` | Path | string | Yes | Instance ID |

### Headers

| Header | Type | Required | Description |
|--------|------|----------|-------------|
| `If-None-Match` | string | No | ETag value for conditional request |

### Response (200 OK)

```json
{
  "data": {
    "userId": "user123",
    "amount": 1000,
    "currency": "USD",
    "authentication": {
      "success": true,
      "method": "otp",
      "timestamp": "2025-11-11T10:30:00Z"
    },
    "approval": {
      "status": "pending",
      "requestedAt": "2025-11-11T10:35:00Z"
    }
  },
  "eTag": "W/\"xyz789abc123\"",
  "extensions": {
    "userProfile": {
      "name": "John Doe",
      "email": "john.doe@example.com"
    },
    "accountLimits": {
      "dailyLimit": 5000,
      "remainingLimit": 4000
    }
  }
}
```

### Response (304 Not Modified)

If the `If-None-Match` header matches the current ETag, the server returns:

```http
HTTP/1.1 304 Not Modified
ETag: W/"xyz789abc123"
```

No body is returned, saving bandwidth and processing time.

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `data` | `object` | Current instance data (camelCase properties); see [Field-level visibility](#master-schema-field-level-visibility) when Master schema uses roleGrant |
| `eTag` | `string` | ETag for cache validation |
| `extensions` | `object` | Additional data from registered extensions |

### Instance envelope with metadata

GetInstance and GetInstances responses can include a full **instance envelope**: `id`, `key`, `flow`, `domain`, `flowVersion`, `etag`, `tags`, **metadata** (e.g. `currentState`, `effectiveState`, `status`, `createdAt`, `modifiedAt`, `createdBy`, `modifiedBy`, `createdByBehalfOf`, `modifiedByBehalfOf`), `attributes`, and `extensions`. This provides instance identity and audit information alongside the data payload.

### ETag Support

The Data function implements ETag pattern for efficient caching:

**First Request:**
```http
GET /core/workflows/payment-flow/instances/123/functions/data
```

**Response:**
```http
HTTP/1.1 200 OK
ETag: "W/\"v1\""
Content-Type: application/json

{
  "data": { ... },
  "eTag": "W/\"v1\""
}
```

**Subsequent Request:**
```http
GET /core/workflows/payment-flow/instances/123/functions/data
If-None-Match: "W/\"v1\""
```

**Response (Data Unchanged):**
```http
HTTP/1.1 304 Not Modified
ETag: "W/\"v1\""
```

**Response (Data Changed):**
```http
HTTP/1.1 200 OK
ETag: "W/\"v2\""
Content-Type: application/json

{
  "data": { ...updated data... },
  "eTag": "W/\"v2\""
}
```

#### The ETag covers the instance state

<sup>New</sup> v0.0.105 The data function's representation ETag is now derived from the instance **state** (`effectiveState`) as well as its data fingerprint:

```
etag = h(generation | instanceId | latestDataEtag | effectiveState | flowVersion | callerHash)
```

Before, the ETag tracked data changes only. After a state transition that wrote no data (an automatic hop, for example) the ETag stayed the same, and a client sending `If-None-Match` got `304` and kept using the **previous state's extension output** — extensions can read the current state through `ScriptContext`, so that output was stale (seen in the field as a client replaying the previous state's `nextTransition` and getting `403`). Now a state change moves the ETag and the client gets a `200` with fresh extension output.

- **The body cache is unaffected.** A cached entry holds only the field-filtered `data` payload, and its own validity identity (`dataEtag`) deliberately leaves the state out; a `200` after a data-less hop serves the body from the cache and computes the extension output fresh.
- **Accepted staleness is unchanged:** the ETag tracks data and state, not extension output itself. An extension whose answer depends on anything else (the clock, an external call) can still be served `304` until the next data write, state change or flow migration; clients that need it fresh should not send `If-None-Match`.
- The schema function's ETag already carried `effectiveState`; the data function closed that asymmetry. Existing ETags change once after the upgrade (a one-off `200`).

#### Master Function

Returns the **flow-level master schema** the instance is bound to (`Workflow.Schema`). While the Schema function serves transition-specific input schemas, the Master function serves the schema that defines the **template structure of instance data**. Clients reach it via the `master.href` link in the State function response, without knowing the workflow definition.

```http
GET /{domain}/workflows/{workflow}/instances/{instance}/functions/master
```

- **Subflow forwarding**: when the instance has an active subflow instance, the request forwards to it and returns **its** master schema.
- `queryRoles` authorization matches the other read functions: a denied caller gets **`403`**.
- A workflow without a master schema returns **`404`**.
- (v0.0.99) The master and schema responses carry `labels` — the schema component's `attributes.labels` (omitted when none). The schema/master function cache shape moved to v2. Components cached by an earlier build carry no labels until republish or cache expiry.
- Typical uses: dynamic master-schema discovery (including the filter/sort vocabulary) and applying the master schema's [`x-context-target`](/docs/components/schema#data-context-vocabulary-data-vocab) annotations on every instance read.

## Authorization-aware ETag

When the data endpoints use authorization, the response can vary per caller. From  the ETag strategy distinguishes:

- **etag** — Changes when the **response** (or request context, e.g. authorization) changes. Use for general response caching and `If-None-Match` conditional requests.
- **entityETag** — Changes when the **entity data** changes. Use to detect actual data changes (e.g. for sync or invalidation).

Both values appear in the response body and in headers:

| Body field     | Response header   | Meaning                |
|----------------|-------------------|------------------------|
| `etag`         | `ETag`            | Response/request change |
| `entityEtag`   | `X-Entity-ETag`   | Entity data change      |

**Example response body:**
```json
{
  "etag": "\"Hko5JI4fDcAOOnf-KGFNA7Xo_MpuxcLl1_hg5j2Sua8\"",
  "entityEtag": "\"01KK8Q8N5T6H49T8AENYT6Z6ZQ\""
}
```

**Example response headers:**
```http
ETag: "Hko5JI4fDcAOOnf-KGFNA7Xo_MpuxcLl1_hg5j2Sua8"
X-Entity-ETag: "01KK8Q8N5T6H49T8AENYT6Z6ZQ"
```

### Extensions

Extensions provide additional context data that enriches the instance data:

- Extensions are defined in the view reference configuration
- Each extension fetches data from external sources
- Extension data is merged into the `extensions` object
- Extensions are useful for:
  - User profile information
  - Reference data lookups
  - Real-time calculated values
  - External system data

### Filtering Instance Data

The Data function supports powerful filtering capabilities to query instance data based on attributes. This allows you to filter and retrieve specific instances that match your criteria.

#### Filter Syntax

Filters use the format: `filter=attributes={field}={operator}:{value}`

#### Available Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `eq` | Equal to | `filter=attributes=clientId=eq:122` |
| `ne` | Not equal to | `filter=attributes=status=ne:inactive` |
| `gt` | Greater than | `filter=attributes=amount=gt:100` |
| `ge` | Greater than or equal | `filter=attributes=score=ge:80` |
| `lt` | Less than | `filter=attributes=count=lt:10` |
| `le` | Less than or equal | `filter=attributes=age=le:65` |
| `between` | Between two values | `filter=attributes=amount=between:50,200` |
| `like` | Contains substring | `filter=attributes=name=like:john` |
| `startswith` | Starts with | `filter=attributes=email=startswith:test` |
| `endswith` | Ends with | `filter=attributes=email=endswith:.com` |
| `in` | Value in list | `filter=attributes=status=in:active,pending` |
| `nin` | Value not in list | `filter=attributes=type=nin:test,debug` |

#### Filter Examples

**Single Filter:**
```http
GET /core/workflows/payment-flow/instances/abc-123/functions/data?filter=attributes=amount=gt:1000 HTTP/1.1
Host: api.example.com
Accept: application/json
```

**Multiple Filters (AND logic):**
```http
GET /core/workflows/order-processing/instances/123/functions/data?filter=attributes=status=eq:active&filter=attributes=priority=eq:high HTTP/1.1
Host: api.example.com
Accept: application/json
```

**Range Filter:**
```http
GET /core/workflows/payment-flow/instances/abc-123/functions/data?filter=attributes=amount=between:100,500 HTTP/1.1
Host: api.example.com
Accept: application/json
```

**String Operations:**
```http
GET /core/workflows/customer/instances/123/functions/data?filter=attributes=email=endswith:@company.com HTTP/1.1
Host: api.example.com
Accept: application/json
```

> **Note:** Filtering works on instance attributes and is particularly useful when combined with pagination for large datasets. For more details on instance filtering, see the [Instance Filtering](https://github.com/burgan-tech/vnext-runtime/blob/main/README.md#instance-filtering) section.

### Use Cases

1. **Data Synchronization**: Keep client-side data in sync with server
2. **Efficient Polling**: Use ETag to avoid unnecessary data transfers
3. **View Data Binding**: Populate views with current instance data
4. **Audit and Logging**: Retrieve complete instance state for auditing
5. **Filtered Data Retrieval**: Query specific instances based on attribute values

### Example Request

```http
GET /core/workflows/payment-flow/instances/abc-123/functions/data HTTP/1.1
Host: api.example.com
Accept: application/json
If-None-Match: "W/\"previous-etag\""
```

## View Function

The View function retrieves the appropriate view definition for the current workflow state. It supports platform-specific content, transition-specific views, and **remote (cross-domain) views**: views hosted in another domain can be referenced and used, enabling shared view reuse, versioning, and distribution.

### Endpoint

```http
GET /{domain}/workflows/{workflow}/instances/{instance}/functions/view
```

### Parameters

| Parameter | Location | Type | Required | Description |
|-----------|----------|------|----------|-------------|
| `domain` | Path | string | Yes | Domain name |
| `workflow` | Path | string | Yes | Workflow key |
| `instance` | Path | string | Yes | Instance ID |
| `transitionKey` | Query | string | No | Specific transition to get view for |
| `platform` | Query | string | No | Target platform (mobile, web, tablet, etc.) |

### Response

**Content type:** `content` is typed by view `type`: when `type` is `Json`, `content` is an object or array; when `type` is `Html` (or similar), `content` is a string.

**Json view example:**
```json
{
  "key": "account-type-selection-view",
  "content": {
    "type": "form",
    "title": { "en-US": "Choose Your Account Type" },
    "fields": [...]
  },
  "type": "Json",
  "display": "full-page",
  "label": "Select Account Type"
}
```

**Html view example:** `content` is a string (e.g. `"<div>...</div>"`).

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `key` | `string` | View key identifier |
| `content` | `string` or `object`/`array` | View content: **Json** type → object/array; **Html** and similar → string |
| `type` | `string` | Content type (Json, Html, etc.) |
| `display` | `string` | Display mode (full-page, popup, etc.) |
| `label` | `string` | Localized label for the view (unchanged) |
| `labels` (v0.0.99) | `array` | The view component's `labels` (`[{ label, language }]`, all languages), for local and cross-domain views; omitted when none |

### Query Parameters

#### transitionKey

Specifies which transition's view to retrieve:

- **Provided**: Returns the view defined for that specific transition (if exists)
- **Not provided**: Returns the state view

**Example:**
```http
GET /core/workflows/account-opening/instances/123/functions/view?transitionKey=confirm-creation
```

This returns the confirmation view for the "confirm-creation" transition.

#### platform

Specifies the target platform for view content. Supported values: `web`, `ios`, `android`

The system automatically handles platform-specific content selection:
- If a platform override exists for the requested platform → returns the override content
- If no override exists → returns the original view content
- Client doesn't need to implement platform selection logic

**Example:**
```http
GET /core/workflows/account-opening/instances/123/functions/view?platform=ios
```

The system automatically determines whether to return iOS-specific content or the default content based on the view definition.

### View Selection Logic

The function follows this logic to determine which view to return:

1. **Rule-based views**: If the state or transition defines a `views` array (rule-based view selection), the first matching rule determines the view. See [Rule-Based View Selection](/docs/how-to/view-selection) for details.
2. **Single view / legacy**:
   - If `transitionKey` is provided: use the transition’s view if defined, otherwise the state view.
   - If not: use the state view.
3. **Platform**: If `platform` is provided and the view has a platform override, use that content and display; otherwise use the default.
4. **Language**: Apply Accept-Language and return the matching label from the view’s labels array.

```
1. Does state/transition have "views" array (rule-based)?
   ├─ Yes: Evaluate rules in order; return first matching view (or default entry without rule)
   └─ No: Continue with single view logic below

2. Is transitionKey provided?
   ├─ Yes: Check if transition has a view defined
   │   ├─ Yes: Use transition view
   │   └─ No: Use state view (or return empty if no state view)
   └─ No: Use state view

3. Is platform provided?
   ├─ Yes: Check if view has platform override for this platform
   │   ├─ Yes: Use override content and display settings
   │   └─ No: Use original content and display settings
   └─ No: Use original content and display settings

4. Apply language selection based on Accept-Language header
   └─ Return appropriate label from view's labels array
```

### Use Cases

1. **State View Rendering**: Get the view for the current workflow state (system handles platform selection)
2. **Transition Confirmation**: Client queries with `transitionKey` before transition submission to check if a view exists
3. **Platform-Specific UI**: System automatically serves optimized views for web, iOS, or Android
4. **Multi-Language Support**: Display views in user's preferred language
5. **Wizard Flows**: Retrieve step-by-step input forms

**Important**: The system handles all platform and transition-based view selection logic. The client only needs to:
- Provide the `transitionKey` parameter when checking for transition views before submission
- Optionally provide the `platform` parameter (web/ios/android) for platform-specific content
- The system automatically determines which view content to return

### Example Requests

**Get State View:**
```http
GET /core/workflows/account-opening/instances/123/functions/view HTTP/1.1
Host: api.example.com
Accept: application/json
Accept-Language: en-US
```

**Get Transition View:**
```http
GET /core/workflows/account-opening/instances/123/functions/view?transitionKey=final-confirmation HTTP/1.1
Host: api.example.com
Accept: application/json
```

**Get Mobile-Specific View:**
```http
GET /core/workflows/account-opening/instances/123/functions/view?platform=mobile HTTP/1.1
Host: api.example.com
Accept: application/json
Accept-Language: tr-TR
```

**Get Mobile Transition View:**
```http
GET /core/workflows/account-opening/instances/123/functions/view?transitionKey=submit&platform=mobile HTTP/1.1
Host: api.example.com
Accept: application/json
```

## Schema Function: rule-based `schemas`

<sup>New</sup> v0.0.105 A transition can declare a rule-based **`schemas`** list instead of a single `schema` reference, on the same model as `views` (the first matching `rule` wins, a rule-less entry is the last fallback, `schemas` wins over `schema`). `GET …/instances/{instance}/functions/schema?transitionKey=` then serves the **rule-selected entry**:

| Case | Schema function | `hasSchema` |
|---|---|---|
| Transition declares `schema` | That schema (unchanged) | `true` |
| Transition declares `schemas`, an entry matched | The matched entry's schema | `true` |
| Transition declares `schemas`, no entry matched | `404` (`No schema entry matched for transition {key} in state {state}`) | `true` (declared-only) |
| No schema declared | `404` | `false` |

- **`hasSchema` is declared-only**, like `hasView`: the state function does not evaluate the rules. A client that sees `true` and gets `404` should read it as "no entry matches this caller".
- **Rule context:** workflow, instance, runtime, transition, `body` (the instance's latest data, `{}` when none) and the request headers; no query parameters. A rule can read the caller's roles through `context.Caller`; when the role provider cannot answer, no fallback is served — `503` `Authorization:110006` (transient, retryable).
- **The cache key and ETag cover the request headers.** So that a header-driven rule never gets another header value's entry or a false `304`, the schema function's cache key and ETag hash the non-volatile request headers (`RequestHeaderHash`, shared with the human-task function cache). Tracing ids, transport noise and the conditional / cache-directive headers (`If-None-Match`, `Cache-Control`, …) are excluded — otherwise a revalidating client would never match its own ETag. `x-forwarded-for` / `x-real-ip` stay **in**, because a rule may read them.
- On the write path the same selection validates the transition request: `schemas` declared but no entry matches → `400` `Transition:100025` (the instance keeps its state and is not faulted).

## Human Task Function: `dueBy` and `priority`

<sup>New</sup> v0.0.104 Each row of `GET /api/v1/{domain}/functions/human-task` carries two optional fields next to `title` and `description`, read from the same place — the `humanTask` object at the root of the **leaf** instance's latest data:

| Field | Source | Absent |
|---|---|---|
| `dueBy` | `humanTask.dueBy`: an ISO 8601 date (`2026-11-10`) or date-time (`2026-11-10T09:30:00+03:00`) string; served as a date-time with offset | `null` |
| `priority` | `humanTask.priority`: a JSON number, or a numeric string with a `.` decimal point (`"1.5"`; comma-decimal `"1,5"` reads as absent) | `null` |

A value of the wrong shape (`"next week"`, an object) reads as `null`, never as an error — the row is still listed. **Ordering is unchanged:** the list is still sorted by `createdAt`, newest first; there is no ordering by `dueBy` or `priority`. The response cache key generation moved `human-task:v1` → `v2`, so the cache refills once after deploy. A leaf in a partner domain on an older runtime answers without the fields (`null` for that row).

## Instance Correlation Function

(v0.0.99) Answers *what did this instance spawn, and what did those spawn?* It walks `InstanceCorrelation` rows **parent → child** recursively and returns a tree rooted at the queried instance (never its ancestors). SubFlow (`S`) and SubProcess (`P`) links appear, completed ones included. Replaces the removed `hierarchy` function (no alias; old path → `404`; MCP tool `get_instance_hierarchy` → `get_instance_correlation`; span `Instance.Read/instanceCorrelation`).

```http
GET /{domain}/workflows/{workflow}/instances/{instance}/functions/instance-correlation
```

```json
{
  "root": {
    "id": "29f116ad-…", "key": "order-4711", "flow": "subflow-orchestration-parent", "domain": "core",
    "flowVersion": "1.0.0", "currentState": "parent-subflow-state", "ownState": "parent-subflow-state",
    "status": "B", "isCompleted": false, "href": "/api/v1/core/workflows/subflow-orchestration-parent/instances/29f116ad-…",
    "children": [
      { "id": "b673dbfe-…", "flow": "subflow-orchestration-child", "currentState": "grandchild-initial",
        "ownState": "child-subflow-state", "status": "B", "subFlowType": "S", "isCompleted": false,
        "parentState": "parent-subflow-state", "correlationId": "4367cf1e-…",
        "createdAt": "2026-09-30T11:27:29.869552Z", "stateChangedAt": "2026-09-30T11:27:30.662794Z",
        "href": "/api/v1/core/workflows/subflow-orchestration-child/instances/b673dbfe-…", "children": [] }
    ]
  }
}
```

| Field | Meaning |
|---|---|
| `id`, `key`, `flow`, `domain`, `flowVersion` | The instance and its definition |
| `currentState` | On a child: the correlation's tracked state (deepest active descendant). On the root: its own state |
| `ownState` | Where this node itself is — use it to place nodes |
| `status` | Instance status (`B`, `A`, `C`, `P`, `F`) |
| `subFlowType` | `S` SubFlow / `P` SubProcess; absent on the root |
| `isCompleted`, `completedAt`, `terminalOutcome` | Describe the **link**, not the instance; `terminalOutcome` is `completed` \| `faulted` \| `canceled` |
| `parentState`, `correlationId`, `createdAt`, `stateChangedAt` | Link fields; absent on the root |
| `href` | Link to the node's own instance resource |
| `children[]` | Recursive, same shape |
| `resolved` | Default `true`; `false` = the node is real but its subtree is incomplete |
| `unresolvedReason` | `depth-exceeded` \| `hop-failed` (only that branch truncated; still `200`) \| `instance-missing` \| `hop-unsupported` (partner domain runs an older runtime without the batch route) |

Null fields are omitted. The walk is batched per `(domain, flow, version)` hop and sibling hops run in parallel; a cross-domain branch costs one call to the internal `POST /{domain}/workflows/{workflow}/internal/correlations/batch` route (max 500 ids). Configuration `Workflow:InstanceCorrelation`: `MaxDescentDepth` 20 (1–100), `FanoutParallelism` 8 (1–256), `MaxConcurrentHops` 32 (1–1000). Authorization is the shared `queryRoles` verdict from `authorize?queryRoles=true`.

## File Function

<sup>New</sup> v0.0.100 Returns the file of a master-schema field marked `x-storage`. The instance data only holds a **handle** (`component`, `file`, `name`, `mimeType`, `size`, `eTag`, `owner`) in the file's place; the bytes are read through this function. For the client round trip (write shape, echo rule) see [File Fields (x-storage)](/docs/how-to/file-fields).

```http
GET  /{domain}/workflows/{workflow}/instances/{instance}/functions/file?file={guid}
HEAD /{domain}/workflows/{workflow}/instances/{instance}/functions/file?file={guid}
```

| Parameter | In | Required | Description |
|-----------|----|----------|-------------|
| `workflow` / `instance` | Path | Yes | The handle's `owner.flow` / `owner.instance` |
| `file` | Query | Yes | The handle's `file` GUID. Missing or blank → **`400`** (`Instance:100048`) |
| `If-None-Match` | Header | No | `"<eTag>"`; a match answers **`304`** without a store read |
| `Range` / `If-Range` | Header | No | Partial read: **`206`**, unsatisfiable range **`416`** |

- **This instance's latest data only.** The handle is looked up in the instance's **latest** data (`LatestData`) at its `x-storage` paths: no SubFlow descent, no history rows. The binding and object key come from the record, never from the caller; an invalid stored handle is never sent to the store. Not found → **`404`** (`Instance:100049`).
- **Authorization runs in the engine, in this order:**
  1. The state's `queryRoles` (state override → state → workflow). Denied → **`403`**, decided before the file is located, so a denied caller learns nothing about which files exist.
  2. The `x-roles` grants of the file's path and every ancestor path. Hidden → **`404`**, so existence is not revealed.

  This is a deliberate exception to the rule that the gateway owns the `queryRoles` decision ([see below](#queryroles-authorization-in-read-functions)): a file endpoint can return raw identity documents.
- **Response headers** (`200`): `Content-Type` = the stored `mimeType` (`application/octet-stream` when it does not parse), `ETag: "<eTag>"`, `Accept-Ranges: bytes`, `Cache-Control: private, max-age=31536000, immutable`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy: sandbox; default-src 'none'`.
- **`Content-Disposition`:** `inline` by default; **`attachment`** for active types (`text/html`, `application/xhtml+xml`, `image/svg+xml`, `text/xml`, `application/xml`, `text/javascript`, `application/javascript` and any `+xml`).
- `HEAD` returns headers only. A `Range` slice is taken in memory (the binding reads the whole object).
- Store unreachable → **`503`** (`Instance:100047`); master schema cannot be loaded → **`503`** (`Instance:100050`).

To read a file from a script (service-to-service, no caller authorization) see [Mappings → Reading a file (`GetFileAsync`)](/docs/components/mappings#reading-a-file-getfileasync).

## Authorization

Workflows can define **roles** and **queryRoles** on functions, flows, states, and transitions. The following system function endpoints expose permissions and authorization checks.

### Predefined system roles

Two static system roles are available for instance authorization (e.g. in transition roles, state/flow queryRoles, or Master schema field visibility):

| Role | Description |
|------|-------------|
| **$InstanceStarter** | The actor who started the instance |
| **$PreviousUser** | The actor who triggered the previous transition |

Example in a transition or roleGrant:

```json
{
  "roles": [
    { "role": "$InstanceStarter", "grant": "allow" },
    { "role": "$PreviousUser", "grant": "allow" }
  ]
}
```

### Instance-data JSONPath authorization

**Role** strings in **roleGrant** entries can use **JSONPath-style** expressions so the runtime compares **token** values to values read from **ScriptContext** (including **`Instance.Data`**):

| Prefix | Token compared | Compared to |
|--------|----------------|-------------|
| `$user.<jsonpath>` | **Actor** | Value at `<jsonpath>` in context |
| `$role.<jsonpath>` | **Role** | Value at `<jsonpath>` in context |
| `$userBehalfOf.<jsonpath>` | **Subject** (behalf-of) | Value at `<jsonpath>` in context |

**Additional system roles** for behalf-of semantics:

| Role | Description |
|------|-------------|
| `$InstanceBehalfOfStarter` | Subject (behalf-of) for whoever **started** the instance |
| `$PreviousBehalfOfUser` | Subject (behalf-of) for whoever triggered the **previous** transition |

**Examples** (paths must match your workflow data shape):

```text
$user.$.context.Instance.Data.customer.ownerUserId
$user.$.context.Instance.Data.assignedUsers[*].userId
$userBehalfOf.$.context.Instance.Data.customer.behalfOfUserId
$role.$.context.Instance.Data.permissions.requiredRole
$role.$.context.Transition.Key
```

These patterns are evaluated wherever **available transition** and **data** authorization apply (including **Master** schema field visibility when roles are present).

> **Reference:** [#469](https://github.com/burgan-tech/vnext/issues/469)

### Master schema field-level visibility

The Flow **Master schema** can define **field-level visibility** using a **roleGrant** (`roles`) property on schema properties. Data function and data-returning endpoints (Get Instance, GetInstances, etc.) run the authorize layer and return only fields the caller is allowed to see. Properties without `roles` are visible to all authorized callers. For vocabulary and tooling, see [roles-vocab.json](https://unpkg.com/@burgan-tech/vnext-schema@0.0.37/vocabularies/roles-vocab.json).

### QueryRoles authorization in read functions

Before returning data, the **state**, **data**, **view** and **schema** functions evaluate the caller against the `queryRoles` defined on the instance's **current state**. Evaluation order:

1. If the state defines `queryRoles`, it **overrides the flow (root) level**; otherwise the flow-level `queryRoles` is used.
2. The caller's roles are evaluated as `allow`/`deny` (**DENY always overrides ALLOW**).
3. If the result is not `allow`, the function returns **`403 Forbidden`**.

**(v0.0.99) Leaf-only decision.** With an active SubFlow chain, `authorize?queryRoles=true` decides at the **deepest active leaf only**: parent-stamped `subFlow.overrides.states.<state>.queryRoles` ?? leaf state `queryRoles` ?? leaf workflow `queryRoles`. The root/intermediate levels are no longer ANDed — this loosens access where the root declares `queryRoles` but the leaf declares none; add a parent override or leaf `queryRoles` to keep the restriction. Parent-owned transitions and `?ack=true` are unchanged. Grants may use `allOf`/`anyOf` combinators, and the `permissions` matrix shows them (without `role`). The human-task leaf hop carries the caller's `act_sub`/`sub`.

This lets an instance be opened or closed to different audiences depending on its current state (e.g. while under backoffice review only operator roles can see it). To pre-check whether a role is authorized on a given state, use the **Instance Authorize** (`queryRoles=true`) endpoint below. See [Workflow → Query Roles](/docs/components/workflow#query-roles) and [Authorization](/docs/concepts/authorization).

### Get Flow Permissions

Returns the roles and queryRoles defined for the flow.

```http
GET /api/v1/{domain}/workflows/{workflow}/functions/permissions
```

**Example response:**

```json
{
  "workflow": "account-opening",
  "queryRoles": [{ "role": "morph-idm.viewer", "grant": "allow" }],
  "states": [
    { "key": "account-type-selection", "queryRoles": [] },
    {
      "key": "account-details-input",
      "queryRoles": [
        { "role": "morph-idm.maker", "grant": "allow" },
        { "role": "morph-idm.viewer", "grant": "deny" }
      ]
    }
  ],
  "transitions": [
    { "key": "initiate-account-opening", "target": "account-type-selection", "roles": [] },
    {
      "key": "select-demand-deposit",
      "target": "account-details-input",
      "roles": [
        { "role": "morph-idm.maker", "grant": "allow" },
        { "role": "morph-idm.initiator", "grant": "allow" }
      ]
    }
  ],
  "functions": []
}
```

### Get Instance Permissions

Same response shape as Get Flow Permissions. When the instance is in a subflow, returns the **subflow’s** permissions (subflows are managed from the parent flow).

```http
GET /api/v1/{domain}/workflows/{workflow}/instances/{instanceId}/functions/permissions
```

### Flow Authorize

<sup>New</sup> v0.0.105 The workflow-scoped `authorize` route answers one question: **may this caller start an instance of this flow?** Before a start there is no instance to address, so the instance route cannot answer it; this route answers from the flow's own `startTransition.roles`, and the gateway gates `POST …/instances/start` on it the same way it gates transitions.

```http
GET /api/v1/{domain}/workflows/{workflow}/functions/authorize?type=instance[&version=x][&role=r]
```

| Parameter | Required | Description |
|---|---|---|
| `type` | Yes | What is authorized. `instance` (start a new instance) is the only supported value today; the parameter exists so other workflow-scoped questions can be added. Matched ordinally, no default: missing or unknown → `400` `Authorization:110005` (`AuthorizeUnsupportedType`, the message lists the supported values). Not the instance-list filter `instanceType` (`R`/`S`/`P`) |
| `version` | No | Pins the definition; forward the start request's own `version` so both read the same roles |
| `role` | No | Composed as on the instance route |

**Response 200:** `{ "allowed": true }` — **Response 403:** `{ "allowed": false }` — **400:** `Authorization:110005` — **404:** unknown flow or version. The gateway does not need the start transition's key; the route resolves it.

| Grant | At start |
|---|---|
| Static role | Compared with the caller's roles; DENY wins over ALLOW across the whole set |
| `$Everyone` | Matches every caller |
| `$InstanceStarter`, `$PreviousUser`, `$InstanceBehalfOfStarter`, `$PreviousBehalfOfUser` | **Never match** — there is no instance to compare against |
| `$user.` / `$userBehalfOf.` / `$role.` context references | **Never match** — `Instance.Data` does not exist yet, and the request body is never part of the authorization context |

A grant that never matches neither admits nor refuses. A start transition guarded **only** by `allow $InstanceStarter` is therefore closed to everyone (fail-closed), while `[allow $InstanceStarter, allow maker]` is decided by `maker`. No grants → allowed. `availableIn` and the state gate do not apply. The runtime itself does not check `startTransition.roles` at `POST …/instances/start`; the gateway decides.

Gateway (APISIX check-authorize) rule example — the orchestrator host is environment-specific; forward `version` when the start request carries it:

```csharp
Utils.CallApiGet("http://<orchestrator-host>/api/v1/"+path.var1+"/workflows/"+path.var2+"/functions/authorize?type=instance", header, allHeader).IsSuccessStatusCode == true
```

:::warning[The old `?transitionKey=` example is invalid]
Earlier versions of this page showed the workflow-scoped route with `?transitionKey=…&role=…`. In v0.0.105 this route accepts only `type`, `version` and `role`; a call without `type` returns `400` `Authorization:110005`. For transition permission use the instance route (`…/instances/{instance}/functions/authorize?transitionKey=`).
:::

Example tests: [vnext-example — `StartAuthorizeTests.cs`](https://github.com/burgan-tech/vnext-example/blob/master/tests/Core.IntegrationTests/Tests/RoleMatrixLab/StartAuthorizeTests.cs).

### Instance Authorize

**Response 200:** `{ "allowed": true }` — **Response 403:** `{ "allowed": false }`. With `queryRoles=true`, permission is evaluated against the instance’s current state (flow and state queryRoles). For instances in a subflow, (v0.0.99) only the deepest active leaf decides — the levels above are not ANDed.

```http
GET /api/v1/{domain}/workflows/{workflow}/instances/{instanceId}/functions/authorize?queryRoles=true&role=morph-idm.viewer
```

<sup>New</sup> v0.0.104 **Optional `reason` field.** When the addressed instance could not be loaded, the `403` body carries `reason: "instance-not-found"` — no grant was evaluated:

```json
{ "allowed": false, "reason": "instance-not-found" }
```

`instance-not-found` is the field's only value; an ordinary decision (allow or grant refusal) carries no `reason` and the body stays `{"allowed": true|false}`. For gateways and clients: a `403` with `reason: "instance-not-found"` on a directly addressed instance means the instance does not exist (yet), not that the caller lacks a role.

<sup>New</sup> v0.0.104 **`queryRoles` while a SubFlow child is being created.** A parent commits its SubFlow correlation in its own transaction; the child's row is created afterwards by a post-commit job. In that window the child cannot be loaded and answers with `reason: "instance-not-found"`; the parent then decides with its **own** `queryRoles` resolution (stamped parent override → state `queryRoles` → workflow `queryRoles`), as if it were the leaf — the same view the state function serves in that window. The deciding leaf is the **deepest instance that exists**. Up to v0.0.103 every `queryRoles` probe in the window was refused and the gateway answered `403` to the client's state poll. Only `queryRoles` falls back: a `transitionKey` / `functionKey` forwarded to a missing child stays refused. The fallback reads the `reason` field, so it works across a cross-domain descent too; a child on an older runtime omits it and the previous behaviour applies. It is logged as `WorkflowLogs.AuthorizeLeafMissingFallback` (EventId 50046) and its `Authorization.Decide` span carries `vnext.auth.fallback = leaf-missing`. Example: [vnext-example — `LeafNotCreatedYetTests.cs`](https://github.com/burgan-tech/vnext-example/blob/master/tests/Core.IntegrationTests/Tests/AuthorizationChainLab/LeafNotCreatedYetTests.cs).

### Authorize Query Parameters

| Parameter | Description |
|-----------|-------------|
| `role` | The role to check. |
| `version` | Optional. Pins the workflow definition version; omitted means the instance's own. |
| `transitionKey` | Transition to check (transition-level roles). |
| `functionKey` | Function to check (function-level roles). |
| `queryRoles` | When true, check flow and state queryRoles for the instance’s current state. (v0.0.99) In a subflow chain only the deepest active leaf decides: parent stamp ?? leaf state ?? leaf workflow `queryRoles`. |

## What's New in v0.0.79

- **`correlations` list** in the state response — the full child-correlation set, active **and** completed, ordered by `createdAt`, each entry carrying `isCompleted`, `completedAt`, `terminalOutcome` (`completed`/`faulted`/`canceled`), `currentState`, `stateChangedAt`, `createdAt`. `activeCorrelations` is unchanged.
- **`functions` pointer** in the state response (`{ "hasFunctions": true, "href": ".../functions/catalog" }`) linking to the new built-in **Catalog function** (`GET .../instances/{instance}/functions/catalog`), which returns the workflow's declared functions in declaration order, **role-filtered**, with scope-appropriate hrefs.
- **Well-known transitions listed**: configured `cancel`, `updateData` and `exit` transitions now appear in `transitions` (by configured key, with a `kind` discriminator) and their `roles` filter the list.

> 🚧 Full English translation is pending. See the [Turkish page](/docs/components/functions/built-in) for the complete field tables and behavior notes.

## Function Metrics

(v0.0.99) Custom-function executions are journaled opt-in: set `attributes.executionLog: "E"` on the function (`"D"` or absent = nothing recorded). Read them via `GET /{domain}/functions/{function}/metrics` and `GET /{domain}/workflows/{workflow}/functions/{function}/metrics` (paged: `page`, `pageSize`, `from`, `to`, `succeeded`). Per-instance transition and state attempt metrics live at `…/instances/{instance}/transitions/{transitionKey}/metrics` and `…/instances/{instance}/states/{stateKey}/metrics`. See [Observability](/docs/how-to/observability) → "Metric Endpoints" for response shapes.

## Best Practices

### 1. Use Long-Polling Efficiently

- Implement exponential backoff for failed requests
- Set reasonable polling intervals (3-10 seconds)
- Stop polling when workflow reaches final state
- Use ETag to avoid unnecessary data transfers

### 2. Leverage ETag Caching

- Always send `If-None-Match` header with stored ETag
- Handle 304 responses gracefully
- Update ETags on every successful 200 response
- Use ETags for optimistic locking in transitions

### 3. Use Platform Parameter Correctly

- Send platform parameter (web/ios/android) based on client type
- The system automatically handles platform-specific content selection
- No need to implement fallback logic - system handles it
- Cache platform-specific views appropriately

### 4. Optimize View Rendering

- Pre-fetch views for likely next states
- Cache view definitions locally
- Lazy-load view content when possible
- Implement view render pooling for repeated views

### 5. Monitor Performance

Track metrics for:
- Average response time per function
- Cache hit rate for ETag requests
- Polling interval efficiency
- View rendering performance

### 6. Security Considerations

- Always use HTTPS for function calls
- Include authentication tokens in headers
- Validate view content before rendering (XSS prevention)
- Implement rate limiting on client side
- Use correlation IDs for request tracking

## Related Documentation

- [Custom Functions](/docs/components/functions/custom) - User-defined functions and Schema Function
- [Instance Filtering](/docs/how-to/instance-filtering) - GraphQL-style filtering guide
- [View Management](/docs/components/view) - View definitions and display strategies
- [State Management](/docs/components/workflow) - Understanding workflow states
- [Transition Management](/docs/components/mappings) - Executing transitions
- *Versioning and ETag (Phase 2)* - ETag pattern details