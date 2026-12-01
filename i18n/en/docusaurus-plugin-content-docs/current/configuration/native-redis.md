---
id: native-redis
sidebar_position: 4
title: Native Redis
sidebar_label: Native Redis
description: Native Redis providers for the runtime's own cache and locks — DistributedCache, DistributedLock, ResourceLock and the Redis section (v0.0.108)
---

# Native Redis Configuration <sup>New</sup> v0.0.108

Since v0.0.108 the runtime's **own** cache and lock traffic goes to Redis directly (Aether's native Redis providers) instead of through the Dapr state and lock components. Caches that domain authors use stay on Dapr. This page describes the two kinds of traffic, the configuration and the differences from Dapr.

:::warning[Breaking]
The orchestration host and the DbMigrator now need a Redis endpoint. Without one they stop at startup with `No Redis endpoint is configured`. Upgrade steps: [Breaking Changes: v0.0.108](/blog/breaking-changes/breaking-changes-v0-0-108).
:::

## Two kinds of traffic

| Traffic | Owner | Store |
|---|---|---|
| **System:** component cache and generation stamps; state / data / schema / human-task function caches; discovery cache; post-commit idempotency; file staging; instance status lock; transition lock scope; sub-item lock; discovery refresh; schema-migration lock; transition resource lock | The platform | `DistributedCache:Provider` / `DistributedLock:Provider`: **native Redis (default)** or Dapr (deprecated) |
| **Domain-facing:** State Store task (type 4), CacheAside task (type 18), a function's `cache` block (`storeName`, `generationKey`) | The domain author | Always the Dapr state store the component names |

Domain-facing caches stay on Dapr on purpose: the author picks the store by name, and a function's `generationKey` stamp is written by the domain's own State Store task. Moving only the reader would hide every generation bump.

## Configuration

```jsonc
"DistributedCache": { "Provider": "redis" },   // redis (default) | dapr (deprecated)
"DistributedLock":  { "Provider": "redis" },   // redis (default) | dapr (deprecated)
"ResourceLock":     { "Provider": "" },        // redis | dapr | postgres; unset follows DistributedLock
"Redis": {                                     // Aether RedisConfiguration; required while a provider is redis
  "Mode": "Standalone",                        // Standalone | Cluster | Sentinel
  "Standalone": { "EndPoints": [ "redis:6379" ] },
  "Password": "", "Ssl": false, "DefaultDatabase": 0
}
```

| Key | Default | Description |
|---|---|---|
| `DistributedCache:Provider` | `redis` | Store for the system cache. `dapr` is the deprecated opt-out |
| `DistributedLock:Provider` | `redis` | Store for the system locks. `dapr` is the deprecated opt-out |
| `ResourceLock:Provider` | follows `DistributedLock:Provider` | `redis`, `dapr` or `postgres`. See [Resource Lock](/docs/how-to/resource-lock) |
| `Redis:Mode` | `Standalone` | `Standalone`, `Cluster` or `Sentinel` |
| `Redis:Standalone:EndPoints` / `Redis:Cluster:EndPoints` | — | List of `host:port` |
| `Redis:Sentinel:Masters` / `Redis:Sentinel:Sentinels` | — | Master name (e.g. `mymaster`) and list of Sentinel `host:port` |
| `Redis:Password` / `Redis:User` | — | Data nodes' credentials (`User`: Redis 6+ ACL user) |
| `Redis:Sentinel:Password` / `Redis:Sentinel:User` | the data nodes' | The Sentinels' own credentials |
| `Redis:Ssl` / `Redis:DefaultDatabase` | `false` / `0` | TLS and database number |

As environment variables:

```bash
Redis__Mode=Sentinel
Redis__Sentinel__Masters__0=mymaster
Redis__Sentinel__Sentinels__0=redis-sentinel:26379
```

Rules:

- **The default needs an endpoint.** The shipped `appsettings.json` carries `Redis:Mode` but no endpoint. A deployment that gives none stops at startup instead of connecting to nothing and failing every cache read. Locally the endpoint comes from `launchSettings.json` (`localhost:6379`) and the compose env files (`vnext-redis:6379`).
- **Sentinel credentials are separate.** Sentinels usually have their own `requirepass`. An empty `Redis:Sentinel:Password` falls back to the data nodes' password. Aether (1.0.46) connects to the Sentinels with their credentials, then to the reported master with the data nodes' credentials, so different passwords work.
- **Passwords come from the secret store.** With `Vault:Enabled` the hosts load the Vault `workflow-secret`. The runtime maps its `redis-password` and `sentinel-password` keys, the ones the Dapr components use, onto `Redis:Password` and `Redis:Sentinel:Password` when those are empty. No new secret key or Vault migration is needed; an explicit `Redis:*` value wins.
- The two providers are independent: the cache can move without the lock. With both on `dapr` no Redis connection is opened.
- One `IConnectionMultiplexer` is registered, however many providers use it.
- An unknown value (`rediss`) stops startup; a typo never picks a store silently.
- The hosts that read these settings are Orchestration and the DbMigrator (lock only). Give both the same `DistributedLock` setting. Inbox, Outbox and Execution use no system cache or lock.

## Differences from the Dapr stores

- **Key space.** Dapr writes `vnext||<key>` hashes; the native provider writes plain `<key>` strings. Neither sees the other's entries. A switch starts with a cold cache (it refills from the database), and old Dapr entries expire with their TTL.
- **Every host of a domain must use the same cache provider.** Invalidation (component publish, generation bump) written to one store is invisible to a reader on the other. During a rolling switch, pods on the old provider can serve a stale component until the rollout finishes; switch in a deployment window or accept that bounded staleness.
- **Resource lock `Extend` works.** `RedisResourceLockService` refreshes a held lease atomically (owner-guarded Lua) and lets the owner re-acquire, like the Postgres store. Keys use the `wfres:` prefix.
- **Expired TTLs.** A write whose absolute expiry has already passed is skipped, as on Dapr.
- **No Dapr sidecar hop.** Cache and lock spans are Aether's `DistributedCache.*` / `DistributedLock.*` (`cache.provider` / `lock.provider` = `redis`). The `cache_store` tag reports `redis` for system caches and `dapr` for the State Store gateway.

## Capacity

Each orchestration pod opens one multiplexed Redis connection and one subscription connection. Add them to the Redis `maxclients` budget next to the Dapr pools.

## Helm

The chart writes the native Redis settings into the orchestrator and db-migrator ConfigMaps from the `global.nativeRedis.*` values ([vnext-helm-charts #48](https://github.com/burgan-tech/vnext-helm-charts/pull/48)). See [Helm Chart § Native Redis](/docs/deployment/helm-chart#native-redis-system-cache-and-locks).

## Related

- [Caching](./caching): component, state function and instance function cache settings
- [Resource Lock](/docs/how-to/resource-lock)
- [Helm Chart](/docs/deployment/helm-chart)
- Runtime doc: [native-redis-providers.md](https://github.com/burgan-tech/vnext/blob/master/docs/runtime/native-redis-providers.md)
