---
id: json-patch-input
title: JSON Patch Input for updateData
sidebar_label: JSON Patch Input
description: An updateData transition that takes an RFC 6902 JSON Patch document — declaring it, the request shape, add / remove / replace on objects and arrays, field security, sync and async outcomes, retry and error codes
---

# JSON Patch Input for `updateData`

<sup>New</sup> v0.0.109 ([vnext#1233](https://github.com/burgan-tech/vnext/issues/1233))

Every transition body is **merged** into the instance data: a key you send overwrites, a key you do not send
survives, an array is replaced whole, and a `null` never clears an existing key. A merge therefore cannot say
three common things: *remove this key*, *set this value to `null`*, and *change only element 2 of this list*.

A workflow can declare its **`updateData`** transition to take an [RFC 6902](https://www.rfc-editor.org/rfc/rfc6902)
**JSON Patch** document instead. The operations are applied to the stored data at the moment of the write, under
the instance's row lock — never to a copy the client read earlier.

The feature is **opt-in per flow**. A flow that does not declare it behaves exactly as before, and every other
transition keeps the merge.

## Declaring it

```json
"updateData": {
  "key": "update",
  "target": "$self",
  "triggerType": 0,
  "versionStrategy": "Minor",
  "labels": [{ "language": "en", "label": "Update" }],
  "inputFormat": { "type": "json-patch", "scope": "/documents" }
}
```

| Field | Rule |
| --- | --- |
| `inputFormat.type` | `merge` (the default, same as leaving `inputFormat` out) or `json-patch`. |
| Where | `json-patch` is accepted on `updateData` only, and never together with a `mapping` or an `output` block: the patch is applied as sent. |
| `inputFormat.scope` | Optional. A JSON Pointer in camelCase key form (`/documents`, `/profile/address`); every operation's `path` must be **strictly inside** it. Never the root `""`. |

A transition `schema` keeps its meaning: it validates the **result** as the caller sees it (fields hidden from the
caller removed; with a `scope`, only the subtree at the scope), not the list of operations.

## Sending a patch

```http
PATCH /api/v1/{domain}/workflows/{flow}/instances/{instance}/transitions/update?sync=true
Content-Type: application/json-patch+json

[
  { "op": "replace", "path": "/documents/0/title", "value": "Passport (renewed)" },
  { "op": "remove",  "path": "/documents/2" },
  { "op": "add",     "path": "/documents/-", "value": { "title": "Utility bill" } }
]
```

- The body **is** the array — not `{ "attributes": [ … ] }` and not with `x-vnext-payload-mode: raw`. Those are
  refused with `400` `Instance:100064`.
- `Content-Type: application/json-patch+json` is accepted but not required; `application/json` works too. Sent to a
  transition that reads a merge body, that media type is refused with `415` `Instance:100062` — the one change for
  merge callers: a merge body mislabelled `application/json-patch+json` was read as JSON before. Every other media
  type is read as before.
- `sync=true` and `sync=false` both work.

## Operations

Only **`add`**, **`remove`** and **`replace`**. `test`, `move` and `copy` are refused (`400` `Instance:100059`).

| Operation | On an object member | On an array element |
| --- | --- | --- |
| `add` | Creates the member (or replaces it if it exists). The parent must exist. | `/list/2` inserts at index 2 and shifts the rest; `/list/-` appends to the end. |
| `remove` | The member must exist. | Removes element 2 and shifts the rest. |
| `replace` | The member must exist. | The element must exist. |

- Operations run **in order, all or nothing**: if one does not fit, nothing is written.
- A target that does not exist (or, for `add`, a missing parent; an index past the end) is **`409`**
  `Instance:100060`, as the RFC requires.
- `"value": null` stores `null`. This is how you clear a value; `remove` deletes the key.
- **Indexes are positions in the stored array at the moment of the write.** If other writers can change the same
  list, an index you read earlier may point at another element. There is no `test` operation and no `If-Match` in
  this version: model such a list as an object keyed by id when concurrent edits matter.

### Rules on top of the RFC

| Rule | Refused with |
| --- | --- |
| At most 100 operations per document (configurable per environment, never above 1000). | `400` `Instance:100059` |
| A `path` is at most 1 KiB and 32 segments. | `400` `Instance:100059` |
| The root `""` is never a target — instance data is never replaced whole. | `400` `Instance:100059` |
| Path segments are in the stored camelCase form (`firstName`, not `FirstName`). | `400` `Instance:100059` |
| With a `scope`, every path is strictly inside it. | `400` `Instance:100059` |

Error responses name the **operation index and its path**, never a value.

## Field security

What a caller may patch is decided from the operations and the master schema's rules **before any data is read**,
so a refusal says nothing about whether the field exists. Refusals are `400` `Instance:100061`.

| Field rule | A patch may | A patch may not |
| --- | --- | --- |
| `x-roles` the caller does not hold | — | touch the field, anything under it, or any container of it — including appending to or removing from a list whose items hold such a field |
| `x-masking` the caller is not exempt from | overwrite or remove the masked field itself | replace a container of it (that would overwrite a value the caller only saw masked) |
| `x-encryption` (`encrypt` / `hash`) | write it — the value is encrypted or hashed on write | — |
| `x-storage`, `x-computed` | — | touch the field in any way |

A write that touches a masked or encrypted field **always makes a new data version**, even when the result equals
the stored data — so the version history never confirms a guessed value.

## What happens when

| Situation | `sync=true` | `sync=false` |
| --- | --- | --- |
| The patch is malformed, not allowed or does not fit the data | The error is returned (400 / 409); nothing changes | The same check runs **before** the request is accepted: the error is returned and nothing is queued |
| The data changed between the accept and the write so the patch no longer fits | — | The patch is **skipped**: the data is unchanged, the transition is recorded as failed, a warning is logged and the rest of that transition (`onExecute` tasks, automatic transitions) does not run. The instance is **not** faulted. |
| The platform cannot write (database, infrastructure) | `503` `Instance:100066`; nothing written | Recorded as failed, as above |
| Success | The new data is answered | `202`; the data is written by the job |

After a successful patch the rest of the transition works with the **result**: `onExecute` tasks, automatic
transition rules and the sync response all see the new data. The transition history keeps the operations as sent;
when the flow has a master schema with field rules, the history response leaves that body out.

A patch refused at the write **never faults the instance**. A `retry` of a failed JSON Patch `updateData` takes
**no body** — the patch was already applied when the hop ran — and a body is refused with `400` `Instance:100064`.
An empty `attributes` object (`{ "attributes": {} }`) counts as no body.

## Error codes

| Code | HTTP | Meaning |
| --- | --- | --- |
| `Instance:100059` | 400 | Malformed document or operation, unsupported `op`, a limit, the root as target, non-camelCase path, out of `scope`; or the result fails the transition or master schema |
| `Instance:100060` | 409 | An operation does not fit the current data (missing target, index out of range) |
| `Instance:100061` | 400 | An operation the caller may not send (field security) |
| `Instance:100062` | 415 | `application/json-patch+json` sent to a transition that reads a merge body |
| `Instance:100063` | 400 | JSON Patch input is switched off in this environment |
| `Instance:100064` | 400 | The patch is not the top-level array body (envelope, raw mode), or a retry carries a body (an empty `attributes` object counts as none) |
| `Instance:100065` | 503 | The master schema cannot be read, so the field rules are unknown — try again |
| `Instance:100066` | 503 | The write failed for a platform reason; nothing was written — try again |

An array sent to any transition that does **not** declare `json-patch` is still refused with `400`
`Instance:100058`, as before.

## Configuration

| Key | Default | |
| --- | --- | --- |
| `WorkflowExecution:InstanceDataWrite:JsonPatchInput` | `true` | Switch. `false` refuses every JSON Patch request (`Instance:100063`); it is never read as a merge instead. |
| `WorkflowExecution:InstanceDataWrite:JsonPatchMaxOperations` | `100` | Most operations per document (1–1000). |

## Related

- [Instance Data](./instance-data) — versioning and the merge model
- [Workflow → updateData](/docs/components/workflow#updatedata-reserve-transition)
- [Schema roles](./schema-roles) — `x-roles`, `x-masking`, `x-encryption`
