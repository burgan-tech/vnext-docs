---
id: native-redis
sidebar_position: 4
title: Native Redis
sidebar_label: Native Redis
description: Runtime'ın kendi cache ve kilitleri için native Redis sağlayıcıları — DistributedCache, DistributedLock, ResourceLock ve Redis bölümü (v0.0.108)
---

# Native Redis Yapılandırması <sup>New</sup> v0.0.108

v0.0.108 ile runtime'ın **kendi** cache ve kilit trafiği Dapr state / lock bileşenleri yerine doğrudan Redis'e (Aether'in native Redis sağlayıcıları) gider. Domain yazarının kullandığı cache'ler Dapr'da kalır. Bu sayfa iki trafiği, yapılandırmayı ve Dapr'dan farkları anlatır.

:::warning[Breaking]
Orchestration host'u ve DbMigrator artık bir Redis endpoint'i ister. Endpoint yoksa startup'ta `No Redis endpoint is configured` hatasıyla dururlar. Geçiş adımları: [Breaking Changes: v0.0.108](/blog/breaking-changes/breaking-changes-v0-0-108).
:::

## İki tür trafik

| Trafik | Sahibi | Depo |
|---|---|---|
| **Sistem:** component cache ve generation damgaları; state / data / schema / human-task function cache'leri; discovery cache; post-commit idempotency; dosya staging; instance status lock; transition lock scope; sub-item lock; discovery yenileme; schema migration kilidi; transition resource lock | Platform | `DistributedCache:Provider` / `DistributedLock:Provider`: **native Redis (varsayılan)** veya Dapr (deprecated) |
| **Domain'e açık:** State Store task (type 4), CacheAside task (type 18), function `cache` bloğu (`storeName`, `generationKey`) | Domain yazarı | Her zaman component'in adını verdiği Dapr state store |

Domain'e açık cache'ler bilerek Dapr'da kalır: store'u yazar adıyla seçer ve bir function'ın `generationKey` damgasını domain'in kendi State Store task'ı yazar. Yalnız okuyucuyu taşımak her generation artışını gizlerdi.

## Yapılandırma

```jsonc
"DistributedCache": { "Provider": "redis" },   // redis (varsayılan) | dapr (deprecated)
"DistributedLock":  { "Provider": "redis" },   // redis (varsayılan) | dapr (deprecated)
"ResourceLock":     { "Provider": "" },        // redis | dapr | postgres; boşsa DistributedLock'u izler
"Redis": {                                     // Aether RedisConfiguration; bir sağlayıcı redis iken zorunlu
  "Mode": "Standalone",                        // Standalone | Cluster | Sentinel
  "Standalone": { "EndPoints": [ "redis:6379" ] },
  "Password": "", "Ssl": false, "DefaultDatabase": 0
}
```

| Anahtar | Varsayılan | Açıklama |
|---|---|---|
| `DistributedCache:Provider` | `redis` | Sistem cache'inin deposu. `dapr` deprecated geri dönüş ayarıdır |
| `DistributedLock:Provider` | `redis` | Sistem kilitlerinin deposu. `dapr` deprecated geri dönüş ayarıdır |
| `ResourceLock:Provider` | `DistributedLock:Provider`'ı izler | `redis`, `dapr` veya `postgres`. Bkz. [Kaynak Kilitleme § Kilit sağlayıcısı](/docs/how-to/resource-lock#kilit-sağlayıcısı) |
| `Redis:Mode` | `Standalone` | `Standalone`, `Cluster` veya `Sentinel` |
| `Redis:Standalone:EndPoints` / `Redis:Cluster:EndPoints` | — | `host:port` listesi |
| `Redis:Sentinel:Masters` / `Redis:Sentinel:Sentinels` | — | Master adı (ör. `mymaster`) ve Sentinel `host:port` listesi |
| `Redis:Password` / `Redis:User` | — | Veri düğümlerinin kimlik bilgisi (`User`: Redis 6+ ACL kullanıcısı) |
| `Redis:Sentinel:Password` / `Redis:Sentinel:User` | veri düğümlerinin değeri | Sentinel'lerin kendi kimlik bilgisi |
| `Redis:Ssl` / `Redis:DefaultDatabase` | `false` / `0` | TLS ve veritabanı numarası |

Ortam değişkeni olarak:

```bash
Redis__Mode=Sentinel
Redis__Sentinel__Masters__0=mymaster
Redis__Sentinel__Sentinels__0=redis-sentinel:26379
```

Kurallar:

- **Varsayılan bir endpoint ister.** Dağıtılan `appsettings.json` `Redis:Mode` taşır ama endpoint taşımaz. Endpoint vermeyen bir deployment, hiçbir yere bağlanıp her cache okumasında hata vermek yerine startup'ta durur. Lokalde endpoint `launchSettings.json`'dan (`localhost:6379`) ve compose env dosyalarından (`vnext-redis:6379`) gelir.
- **Sentinel kimlik bilgileri ayrıdır.** Sentinel'lerin genelde kendi `requirepass`'i vardır. `Redis:Sentinel:Password` boşsa veri düğümlerinin parolası kullanılır. Aether (1.0.46) önce Sentinel'lere kendi kimlik bilgisiyle, sonra bildirilen master'a veri düğümlerinin kimlik bilgisiyle bağlanır; farklı parolalar çalışır.
- **Parolalar secret store'dan gelir.** `Vault:Enabled` iken host'lar Vault'taki `workflow-secret`'ı yükler. Runtime, Dapr bileşenlerinin de kullandığı `redis-password` ve `sentinel-password` anahtarlarını `Redis:Password` ve `Redis:Sentinel:Password` boşsa bunlara eşler. Yeni secret anahtarı ya da Vault migration'ı gerekmez; açıkça verilen bir `Redis:*` değeri kazanır.
- İki sağlayıcı bağımsızdır: cache kilitten ayrı taşınabilir. İkisi de `dapr` iken hiç Redis bağlantısı açılmaz.
- Kaç sağlayıcı kullanırsa kullansın tek bir `IConnectionMultiplexer` kaydedilir.
- Bilinmeyen bir değer (`rediss`) startup'ı durdurur; yazım hatası sessizce bir depo seçmez.
- Bu ayarları okuyan host'lar Orchestration ve DbMigrator'dır (DbMigrator yalnız kilit). İkisine aynı `DistributedLock` ayarını verin. Inbox, Outbox ve Execution sistem cache'i ya da kilidi kullanmaz.

## Dapr depolarından farklar

- **Anahtar alanı.** Dapr `vnext||<key>` hash'leri yazar, native sağlayıcı düz `<key>` string'leri yazar. İkisi birbirinin girdilerini görmez. Geçiş boş bir cache ile başlar (veritabanından dolar), eski Dapr girdileri TTL ile düşer.
- **Bir domain'in bütün host'ları aynı cache sağlayıcısını kullanmalı.** Bir store'a yazılan invalidation (component publish, generation artışı) diğer store'daki okuyucuya görünmez. Rolling geçişte eski sağlayıcıdaki pod'lar rollout bitene kadar eski bir component sunabilir; geçişi bir deployment penceresinde yapın ya da bu sınırlı bayatlığı kabul edin.
- **Resource lock `Extend` çalışır.** `RedisResourceLockService` tutulan lease'i atomik olarak yeniler (sahip korumalı Lua) ve sahibin yeniden almasına izin verir; Postgres deposuyla aynıdır. Anahtarlar `wfres:` önekini kullanır.
- **Süresi geçmiş TTL'ler.** Mutlak bitiş zamanı geçmiş bir yazma, Dapr'daki gibi atlanır.
- **Dapr sidecar atlaması yok.** Cache ve kilit span'ları Aether'in `DistributedCache.*` / `DistributedLock.*` span'larıdır (`cache.provider` / `lock.provider` = `redis`). `cache_store` etiketi sistem cache'leri için `redis`, State Store gateway için `dapr` raporlar.

## Kapasite

Her orchestration pod'u bir multiplexed Redis bağlantısı ve bir subscription bağlantısı açar. Bunları Dapr havuzlarının yanında Redis `maxclients` bütçesine ekleyin.

## Helm

Chart, native Redis ayarlarını `global.nativeRedis.*` değerleriyle orchestrator ve db-migrator ConfigMap'lerine yazar ([vnext-helm-charts #48](https://github.com/burgan-tech/vnext-helm-charts/pull/48)). Bkz. [Helm Chart § Native Redis](/docs/deployment/helm-chart#native-redis-system-cache-and-locks).

## İlgili

- [Caching](./caching): component, state function ve instance function cache ayarları
- [Kaynak Kilitleme](/docs/how-to/resource-lock)
- [Helm Chart](/docs/deployment/helm-chart)
- Runtime dokümanı: [native-redis-providers.md](https://github.com/burgan-tech/vnext/blob/master/docs/runtime/native-redis-providers.md)
