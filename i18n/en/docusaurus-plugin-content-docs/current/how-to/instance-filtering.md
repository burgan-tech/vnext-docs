---
sidebar_position: 2
title: Instance Filtering
description: Instance querying, filtering criteria, query patterns
---

# Instance Filtering Guide

## Overview

The vNext workflow system provides powerful filtering capabilities for querying instances. You can filter on both **Instance table columns** and **JSON data fields** using either legacy format or GraphQL-style JSON format.

## Supported Routes

### 1. Workflow instances route (recommended, +)

Use this route for **listing and filtering** workflow instances (including **GetInstancesTask** and integrations that replaced the old workflow-level patterns):

```http
GET /{domain}/workflows/{workflow}/instances?filter={...}
```

### 2. Function/Data route (instance-scoped data)

```http
GET /{domain}/workflows/{workflow}/instances/{instance}/functions/data?filter={...}
```

> **Note:** For **bulk / workflow-level** queries, prefer **`.../instances?filter=...`**. The unscoped `GET .../workflows/{workflow}/functions/data` pattern is not the supported path for **GetInstancesTask** as of  (see *release notes (Phase 3 — Release Notes)*).

Both supported list/filter entry points use the same `filter` query parameter semantics where applicable.

---

## Filter Formats

### Legacy Format

Simple key-value format: `field=operator:value`

### GraphQL Format (Recommended)

JSON-based format with logical operator support: `{"field":{"operator":"value"}}`

> ** breaking change:** The filter parameter must be a **single expression** (one JSON object or string). The previous array format `"filter": ["expr1", "expr2"]` is no longer supported. Use a single expression; combine conditions with `and`/`or` inside that expression (e.g. `{"and":[{"status":{"eq":"Active"}},{"attributes.amount":{"gt":"500"}}]}`).

---

## Filterable Fields

### Instance Table Columns

Direct database columns:

| Column | Type | Description | Supported Operators |
|--------|------|-------------|---------------------|
| `key` | string | Instance key | eq, ne, like, startswith, endswith, in, nin |
| `flow` | string | Workflow name | eq, ne, like, startswith, endswith, in, nin |
| `status` | string | Instance status | eq, ne, in, nin |
| `effectiveStatus` <sup>New</sup> v0.0.94 | string | Client-observed status — the deepest active SubFlow's status while one runs, otherwise the same as `status`. Accepts names or codes. Filters the **stored column**, not the served `metadata.effectiveStatus`; for "is this flow done?" filter on `status` | eq, ne, in, nin |
| `instanceType` <sup>New</sup> v0.0.94 | string | How the instance was **started**: `Root` / `R`, `SubFlow` / `S`, `SubProcess` / `P`. Stamped once at creation, never updated. Deliberately **not** exposed as the bare name `type` — `type` keeps meaning your own `attributes.type` field | eq, ne, in, nin |
| `currentState` (or `state`) | string | Current state | eq, ne, like, startswith, endswith, in, nin |
| `effectiveState` | string | Effective state name | eq, ne, like, startswith, endswith, in, nin |
| `effectiveStateType` | int | Effective state type code | eq, ne, gt, ge, lt, le, in, nin |
| `effectiveStateSubType` | int | Effective state subtype code (+;: **7** = Cancelled, **8** = Timeout) | eq, ne, gt, ge, lt, le, in, nin |
| `createdAt` | DateTime | Creation time | eq, ne, gt, ge, lt, le, between |
| `modifiedAt` | DateTime | The last time the instance changed. <sup>New</sup> v0.0.104 Moves on every transition and on every data row `updateData` writes — see [Meaning of `modifiedAt`](#meaning-of-modifiedat) | eq, ne, gt, ge, lt, le, between |
| `completedAt` | DateTime | Completion time | eq, ne, gt, ge, lt, le, between |
| `isTransient` | boolean | Transient flag | eq, ne |

#### Meaning of `modifiedAt`

<sup>New</sup> v0.0.104 `modifiedAt` is **the last time the instance changed**:

- **Every transition** stamps it — a same-state one included — whether it leaves the instance Active, Busy, Completed (a `cancel` too) or Faulted. "Transition" means a hop a request, timer, event or chain fires; an internal SubFlow or long-poll resume that rests Busy moves it only through the status projection writes.
- **`updateData`** stamps it with the `EnteredAt` of each data row it writes — its request body or its tasks' output, the last row winning. A change of stage, tags or key (on any transition, `updateData` included) moves it too.
- An `updateData` that changes **nothing** (no data, stage, tags or key) writes nothing and does **not** move it.
- Earlier runtimes moved it only on the set-based status writes, so a finished instance could show a time from before its final transition started.
- **Rows written before the upgrade** keep their old value (no backfill); the new meaning applies from the next change.

:::warning[Re-check consumers]
Consumers that read `modifiedAt` as "the last **status** change" — `modifiedAt` filters and sorts, "idle for X minutes" reports, SLA calculations — should be re-checked: from v0.0.104 the value advances on every transition and every data write.
:::

:::note[Query tokens]
The operators in this table are **query syntax** (the tokens a client sends in the `filter` parameter) and did not change in v0.0.100. A master-schema **declaration** in `x-filterOperators` uses the canonical names instead; see [Schema declaration vs. query token](#schema-declaration-vs-query-token).
:::

### JSON Data Fields (attributes)

Fields stored in the instance's JSON data can be filtered using the `attributes` prefix. However, whether a JSON field is **filterable and sortable** depends on the vocabulary (`x-filterOperators` / `x-sortable`) declared for that field in the **master schema** — see [Schema-Driven Filterability & Sorting](#schema-driven-filterability--sorting).

---

## Schema-Driven Filterability & Sorting

Instance table columns (`key`, `status`, `createdAt` …) are directly filterable/sortable. For **JSON (`attributes.*`) fields**, this capability is determined by the keywords the field carries in the **master schema**. The Data Function and instance-listing endpoints honor this definition:

| Keyword | Effect |
|---------|--------|
| `x-filterOperators` (string[]) | Allowed filter operators. **Empty or absent means the field is not filterable** |
| `x-sortable` (boolean) | When `true`, the field is sortable; absent means not sortable |
| `x-displayFormat` (string) | UI-facing format hint (e.g. `yyyy-MM-dd'T'HH:mm:ssXXX`) — does not affect filtering/sorting |

For keyword definitions, see [Schema → Filter & Sort Vocabulary](/docs/components/schema#filter--sort-vocabulary).

### Schema declaration vs. query token

<sup>New</sup> v0.0.100 — `x-filterOperators` lists **canonical declaration names**: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `between`, `contains`, `startsWith`, `endsWith`, `in`, `nin`, `isNull`, `includes`. A list query maps its incoming token to these names first and then checks the declaration, so declaring a query token (`ge`, `like` …) used to make every filter on that field fail. Since v0.0.100 such a schema is **refused at publish**, and the message names the right declaration.

**Query syntax is unchanged:** clients keep sending tokens such as `ge`, `le`, `ne`, `like`, `startswith`; the runtime maps them as follows.

| Token sent in a query | Name to declare in `x-filterOperators` |
|---|---|
| `eq` | `eq` |
| `ne` | `neq` |
| `gt` / `lt` | `gt` / `lt` |
| `ge` | `gte` |
| `le` | `lte` |
| `between` | `between` |
| `like`, `match` | `contains` |
| `startswith` | `startsWith` |
| `endswith` | `endsWith` |
| `in` / `nin` | `in` / `nin` |
| `isnull` | `isNull` |
| `includes` (GraphQL only) | `includes` |

Publish refuses the following (every placement of `x-filterOperators` is checked: nested `properties`, `items`, `$defs`, combinators):

```
Field 'amount': x-filterOperators value 'ge' is not a declaration name; declare 'gte'.
Field 'amount': x-filterOperators value 'between2' is not an operator. Allowed: eq, neq, gt, gte, lt, lte, between, contains, startsWith, endsWith, in, nin, isNull, includes.
Field 'amount': x-filterOperators lists 'gt' more than once.
Field 'amount': x-filterOperators must be an array of operator names.
```

Case variants (`StartsWith`, `GTE` …) are refused with the "declaration name" message as well.

<sup>New</sup> v0.0.94 — A scalar master-schema field can opt into **physical index preparation** with `x-indexed: true`; once the SQL produced by `wf indexes generate` is applied by a DBA, `attributes.*` filters and sorts on that field run over a stored generated column + index instead of a JSON expression. `x-indexed` does **not** change filterability — that is still governed by `x-filterOperators` / `x-sortable`. See [Attribute Indexes](/docs/how-to/attribute-indexes).

### Type-Operator Relationship

The behavior of an allowed operator depends on the field's JSON Schema `type` (operators are given by their declaration names):

| Schema `type` | Operator category | SQL behavior |
|---|---|---|
| `number` / `integer` | `gt`, `lt`, `gte`, `lte`, `between` | `accessor::numeric {op} @param` |
| `string` + `gt`/`lt`/`gte`/`lte`/`between` | date compare | `accessor::timestamptz {op} @param` |
| `string` + `eq`/`contains`/`startsWith`/`endsWith` | text compare | `accessor ILIKE @param` |
| `boolean` | `eq`, `neq` | equality |
| `array` (JSON array in instance data) | `includes` | `Data @> @param`; single-element array + partial object pattern at the leaf path |

### Rules

1. If `x-filterOperators` is present and non-empty, the field is filterable. Empty or absent means not filterable.
2. If `x-sortable: true`, the field is sortable. Otherwise it is not.
3. Querying a non-filterable field, or using a disallowed operator, raises **`SchemaFilterValidationException`**.
4. For the GraphQL-only `includes` operator on JSON array fields, `includes` must also be listed in the field's `x-filterOperators`. Payload size and nesting depth are bounded by **`InputValidator`** limits.

```json
"startDateTime": {
  "type": "string",
  "format": "date-time",
  "x-filterOperators": ["eq", "gt", "gte", "lt", "lte", "between"],
  "x-sortable": true,
  "x-displayFormat": "yyyy-MM-dd'T'HH:mm:ssXXX"
}
```

---

## Supported Operators

This table lists **query tokens**. To filter an `attributes.*` field, the master schema declares the name in the right-hand column (see [Schema declaration vs. query token](#schema-declaration-vs-query-token)).

| Query token | Description | Example Value | Schema declaration |
|----------|-------------|---------------|--------------------|
| `eq` | Equals | `"1111"` | `eq` |
| `ne` | Not equals | `"test"` | `neq` |
| `gt` | Greater than | `"100"` | `gt` |
| `ge` | Greater than or equal | `"100"` | `gte` |
| `lt` | Less than | `"100"` | `lt` |
| `le` | Less than or equal | `"100"` | `lte` |
| `between` | Between (inclusive) | `["2024-01-01", "2024-12-31"]` | `between` |
| `like` | Contains (case insensitive) | `"workflow"` | `contains` |
| `startswith` | Starts with | `"payment"` | `startsWith` |
| `endswith` | Ends with | `"flow"` | `endsWith` |
| `in` | In list | `["Active", "Busy"]` | `in` |
| `nin` | Not in list | `["Completed", "Faulted"]` | `nin` |
| `isnull` | Null or not null | `true` or `false` | `isNull` |
| `includes` | JSON array contains the given partial object (GraphQL only) | `{"userId":"..."}` | `includes` |

---

## Status Values

The `status` field accepts both code and name:

| Status Name | Code | Description |
|-------------|------|-------------|
| `Active` | `A` | Instance is active |
| `Busy` | `B` | Instance is processing |
| `Completed` | `C` | Instance completed successfully |
| `Faulted` | `F` | Instance encountered an error |
| `Passive` | `P` | Instance is passive |

> **:** Filtering on `status` and `state` (currentState) now works correctly in instance queries.

---

## OrderBy / Sort

Instance list and data endpoints support sorting via the `sort` or `orderBy` query parameter.

### Single field

```
?sort={"field":"createdAt","direction":"desc"}
?orderBy={"field":"status","direction":"asc"}
```

### Multiple fields

```
?sort={"fields":[{"field":"status","direction":"asc"},{"field":"createdAt","direction":"desc"}]}
```

- **direction**: `"asc"` or `"desc"` (case-insensitive). Defaults to `"asc"` if omitted.

### Sortable fields

| Field | Notes |
|-------|-------|
| `createdAt` | Creation timestamp |
| `modifiedAt` | Last-change timestamp (<sup>New</sup> v0.0.104 every transition and data write — see [Meaning of `modifiedAt`](#meaning-of-modifiedat)) |
| `completedAt` | Completion timestamp |
| `status` | Instance status |
| `effectiveStatus` <sup>New</sup> v0.0.94 | Client-observed status (stored column) |
| `instanceType` <sup>New</sup> v0.0.94 | Start origin (`R` / `S` / `P`) |
| `key` | Instance key |
| `currentState` / `state` | Current state (`state` is alias) |
| `attributes.fieldName` | JSON path into instance data; nested paths supported (e.g. `attributes.nested.path`). Only fields carrying **`x-sortable: true`** in the master schema are sortable |

Instance columns are applied in the database; ordering by `attributes.*` uses the latest instance data JSON and is subject to the same schema/security as filtering (see [Schema-Driven Filterability & Sorting](#schema-driven-filterability--sorting)).

---

## GraphQL Format Examples

### 1. Simple Instance Column Filter

```http
GET /banking/workflows/payment-workflow/instances?filter={"key":{"eq":"payment-12345"}}
```

### 2. Multiple Instance Column Filters (AND Logic)

Multiple fields at the same level are combined with AND logic:

```http
GET /banking/workflows/payment-workflow/instances?filter={"status":{"eq":"Active"},"createdAt":{"gt":"2024-01-01"}}
```

### 3. JSON Data Field Filter (attributes)

Filter on JSON data fields using the `attributes` prefix:

```http
GET /banking/workflows/payment-workflow/instances?filter={"attributes":{"customerId":{"eq":"CUST-123"}}}
```

### 4. Mixed Filter (Instance + JSON Fields)

```http
GET /banking/workflows/payment-workflow/instances?filter={"key":{"like":"payment"},"status":{"eq":"Active"},"attributes":{"amount":{"gt":"500"}}}
```

### 5. Date Range Filter

```http
GET /banking/workflows/payment-workflow/instances?filter={"createdAt":{"between":["2024-01-01","2024-01-31"]}}
```

### 6. Status IN Filter

```http
GET /banking/workflows/payment-workflow/instances?filter={"status":{"in":["Active","Busy"]}}
```

### 7. EffectiveState Filters

**Filter by Effective State Name:**
```http
GET /banking/workflows/payment-workflow/instances?filter={"effectiveState":{"eq":"awaiting-approval"}}
```

**Filter by Effective State SubType (Human Tasks):**
```http
GET /approvals/workflows/approval-flow/instances?filter={"effectiveStateSubType":{"eq":"6"}}
```

**Filter by Effective State SubType (Busy Tasks):**
```http
GET /processing/workflows/order-flow/instances?filter={"effectiveStateSubType":{"eq":"5"}}
```

**Combined Status and EffectiveState Filter:**
```http
GET /core/workflows/payment/instances?filter={"status":{"eq":"Active"},"effectiveStateSubType":{"eq":"6"}}
```

**EffectiveState SubType Values:**
- `0` - None
- `1` - Success
- `2` - Error
- `3` - Terminated
- `4` - Suspended
- `5` - Busy (processing in progress)
- `6` - Human (human interaction required)

---

## Logical Operators

### AND Operator

Combines multiple conditions where all must be true:

```json
{
  "and": [
    {"status": {"eq": "Active"}},
    {"attributes": {"amount": {"gt": "500"}}}
  ]
}
```

### OR Operator

Combines multiple conditions where any can be true:

```json
{
  "or": [
    {"key": {"eq": "payment-12345"}},
    {"key": {"eq": "payment-12346"}}
  ]
}
```

### NOT Operator

Negates a condition:

```json
{
  "not": {"status": {"in": ["Completed", "Faulted"]}}
}
```

### Complex Nested Example

```json
{
  "and": [
    {"status": {"eq": "Active"}},
    {
      "or": [
        {"attributes": {"priority": {"eq": "high"}}},
        {"attributes": {"amount": {"gt": "10000"}}}
      ]
    }
  ]
}
```

---

## Group By and Aggregations

### Group By with Count

```http
GET /banking/workflows/payment-workflow/instances?filter={"groupBy":{"field":"attributes.status","aggregations":{"count":true}}}
```

**Response:**
```json
{
  "groups": [
    {"name": "pending", "count": 45},
    {"name": "approved", "count": 123},
    {"name": "rejected", "count": 12}
  ]
}
```

### Group By with Multiple Aggregations

```http
GET /banking/workflows/payment-workflow/instances?filter={"groupBy":{"field":"attributes.currency","aggregations":{"count":true,"sum":"attributes.amount","avg":"attributes.amount","min":"attributes.amount","max":"attributes.amount"}}}
```

**Response:**
```json
{
  "groups": [
    {"name": "USD", "count": 150, "sum": 450000, "avg": 3000, "min": 10, "max": 50000},
    {"name": "EUR", "count": 75, "sum": 180000, "avg": 2400, "min": 50, "max": 25000}
  ]
}
```

### Supported Aggregations

| Aggregation | Description |
|-------------|-------------|
| `count` | Count of items in group |
| `sum` | Sum of numeric field |
| `avg` | Average of numeric field |
| `min` | Minimum value |
| `max` | Maximum value |

---

## Fluent InstanceQuery Builder

In script mappings (`.csx`), prefer the **fluent `InstanceQuery` builder** over hand-concatenated filter/sort JSON. One builder describes every instance query in the platform. It lives in `BBT.Workflow.Filtering`, which is part of the script engine's default imports — no `using` directive needed.

How you end the chain decides what you get:

| Terminal | Produces | Used for |
|---|---|---|
| `.First()` / `.Last()` | A filter resolving exactly **one** instance | Event correlation (`EventMappingResult.Selector`) — see [Event-Driven Workflows](/docs/how-to/event-driven-workflows) |
| `.Build()` | An `InstanceQuerySpec` **list/report** query | `GetInstancesTask.SetFilterSpec(...)`, or wire strings for `DaprServiceTask` |

```csharp
var query = InstanceQuery.Create()
    .Where("currentState", f => f.Eq("active"))
    .Where("attributes.amount", f => f.Ge(1000).Lt(5000))
    .OrGroup(
        q => q.Where("attributes.city", f => f.Eq("London")),
        q => q.Where("attributes.city", f => f.Eq("Paris")))
    .OrderByDescending("createdAt");

getInstancesTask.SetFilterSpec(query.Build());
```

Key points:

- **Fields**: bare names address whitelisted instance columns (`id`, `key`, `flow`, `status`, `currentState`, `effectiveState`, `stage`, `createdAt`, ...); `attributes.`-prefixed dotted paths address instance-data JSON at any depth. Unknown column names throw instead of silently matching nothing.
- **Operators** (`Eq`, `Ne`, `Gt/Ge/Lt/Le`, `Like`, `StartsWith`/`EndsWith`, `In`/`NotIn`, `Between`, `IsNull`, `Includes`) emit the same GraphQL wire JSON documented above. `Includes` (array containment) is a list-query-only feature.
- **Composition**: top-level `Where` calls AND together; `OrGroup(...)` adds OR branches (conditions inside a branch AND together); `Not(...)` negates; operators chained on one field AND together (`f.Ge(18).Lt(65)`).
- **Ordering**: `OrderBy` / `OrderByDescending`; default is `createdAt` ascending. Numeric attributes order numerically.
- **GroupBy + aggregations** (`Count`, `Sum`, `Avg`, `Min`, `Max`) are list-query features; they throw at build time with `First()/Last()`.
- **Guardrails**: `First()/Last()` with zero conditions throws; values are always serialized by the spec — escaping/injection handled for you.
- **Serializers** for raw `DaprServiceTask` wiring: `ToFilterJson()`, `ToSortJson()`, `ToGroupByJson()`, `ToAggregationsJson()`, `ToQueryString(page, pageSize)`.

Prefer `GetInstancesTask` + `SetFilterSpec(query.Build())` for new code — same-domain queries run in-process with no HTTP/Dapr hop.

> 🚧 Full English translation of this section is pending. See the [Turkish page](/docs/how-to/instance-filtering) for the complete operator table, type semantics, and consumption-point examples.

## Best Practices

### 1. Use GraphQL Format for Complex Queries

GraphQL format is more readable and supports logical operators.

**Good:**
```json
{
  "and": [
    {"status": {"eq": "Active"}},
    {"attributes": {"amount": {"gt": "500"}}}
  ]
}
```

### 2. Use Specific Fields for Better Performance

Filter on indexed Instance columns when possible.

**Better Performance:**
```json
{"key": {"eq": "payment-12345"}}
```

**Slower:**
```json
{"attributes": {"unindexedField": {"eq": "value"}}}
```

### 3. Use Status Names for Readability

```json
{"status": {"eq": "Active"}}
```
is equivalent to:
```json
{"status": {"eq": "A"}}
```

### 4. Use Group By for Analytics

When you need statistics, use group by instead of fetching all records.

```json
{
  "groupBy": {
    "field": "attributes.status",
    "aggregations": {"count": true, "sum": "attributes.amount"}
  }
}
```

### 5. Always Use Pagination

Always use `page` and `pageSize` parameters:

```http
GET /banking/workflows/payment-workflow/instances?filter={...}&page=1&pageSize=20
```

<sup>New</sup> v0.0.94 — List queries are now **paginated in the database** (identity paging first, then hydration of the requested page) instead of in memory. The routing is reversible through the `InstanceQueries` configuration section (`IdentityPaging=true`, `LatestJoin=true`, `DisabledSchemas=[]`); disabling it does not remove physical indexes.

---

## Error Handling

:::note[Updated for v0.0.84]
Instance-query parsing is now **fail-closed**: anything the runtime cannot execute exactly as authored (filter, sort, groupBy, aggregation) is rejected up front with HTTP 400, instead of being silently dropped and running unfiltered. The `error.code` shapes below (`invalid_filter`, `unsupported_operator`, `invalid_column`) are superseded by the `Validation:9000xx` codes documented on the [Turkish page](/docs/how-to/instance-filtering) (section "Hata Yönetimi"), with sub-codes such as `filter.unknownOperator` and `sort.invalidJson`. Full English translation of that section is pending.
:::

### Filter value too long — `filter.valueTooLong` <sup>New</sup> v0.0.94

A scalar filter value longer than **1000 characters** (decoded .NET `string.Length`, UTF-16 units) is rejected with HTTP 400 (`Validation:900011`) before the query runs. The limit applies to instance columns and `attributes.*`, including nested/logical conditions and aggregation envelopes; `in` / `nin` / `between` operands are measured **individually**. Values are never truncated and no configuration relaxes the limit; the separate 5000-character total-filter limit still applies. `GetInstancesTask` performs the same check before local and remote dispatch — an oversized operand returns `Result.Fail` and enters the error-boundary chain.

### Schema Filter Validation Error

Querying a field that is **not filterable** in the master schema (`x-filterOperators` empty/absent), or using a **disallowed operator**, raises **`SchemaFilterValidationException`** (`Validation:900010`). The same applies to sorting via `x-sortable`. See [Schema-Driven Filterability & Sorting](#schema-driven-filterability--sorting).

<sup>New</sup> v0.0.108 A filter, sort, `groupBy` or aggregation on an `x-masking` / `x-encryption` path inside an array's `items`, or on any ancestor of one (the array itself included; `includes` matches part of an element), is refused with this code whatever `EnforceMasterSchemaFiltering` says. A query cannot use an element position as a field name (each segment must start with a letter). See [Authorization → Field protection inside array items](/docs/concepts/authorization#field-protection-inside-array-items).

Before v0.0.100 a schema that declared a query token (`ge`, `like` …) in `x-filterOperators` published, and every filter on that field then failed with this error. <sup>New</sup> v0.0.100 catches it at **publish** instead: `Field '<path>': x-filterOperators value 'ge' is not a declaration name; declare 'gte'.` For all publish messages see [Schema declaration vs. query token](#schema-declaration-vs-query-token).

---

## Performance Tips

1. **Use Pagination**: Always use `page` and `pageSize` parameters
2. **Filter on Indexed Columns**: Prefer `key`, `status`, `createdAt` for better performance
3. **Limit Group By Fields**: Use maximum 2-3 fields for optimal performance
4. **Use Date Ranges Wisely**: Narrow date ranges improve query performance
5. **Avoid Wildcard Searches on Large Datasets**: Use `startswith` or `endswith` instead of `like` when possible

:::tip[v0.0.86 — `attributes.*` equality filters are now indexed]
Equality (`eq`) filters on `attributes.*` fields compile to a `@>` containment predicate; a partial GIN index (`jsonb_path_ops`, `WHERE IsLatest = true`) on `InstancesData.Data` now serves it. Previously every such filter was a full table scan.
:::

---

## Related Documentation

- [Function APIs](/docs/components/functions/built-in) - Built-in system functions (State, Data, View)
- [Custom Functions](/docs/components/functions/custom) - User-defined functions
- [Instance Lifecycle](/docs/concepts/instance-data) - Starting and managing instances
- [Schema → Filter & Sort Vocabulary](/docs/components/schema#filter--sort-vocabulary) - `x-filterOperators`, `x-sortable`, `x-displayFormat` definitions