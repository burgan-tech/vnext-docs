---
sidebar_position: 6
title: Trigger Task
description: Workflow orchestration ve instance yönetim task'ları
---

# Trigger Task Türleri

İş akışı instance yönetimi için dört ayrı task türü mevcuttur. Her task türü, farklı bir iş akışı etkileşim senaryosunu destekler ve kendi type numarasına sahiptir.

:::info[`sync` varsayılanı `false`'a döndü <sup>New</sup> v0.0.86]
`StartTask` (`11`) ve `DirectTriggerTask` (`12`) için `sync` alanının varsayılan değeri **v0.0.86**'dan itibaren (PR #917, lock-free updateData admission çalışmasının bir parçası) `true`'dan `false`'a değişti: trigger-ailesi bildirimleri artık hedef instance'ın pipeline'ı bitene kadar bloklamak yerine **enqueue edilir**. Eski senkron davranışı isteyen tanımlar `"sync": true`'yu **açıkça** yazmalıdır. `SubProcessTask` (`14`) bu değişiklikten etkilenmedi — varsayılanı zaten `false` idi.
:::

## Task Türleri

Bu sayfada belgelenen dört trigger task'ı (bağlantılar aynı sayfadaki ilgili bölüme gider):

- [**StartTask** (Type: `11`)](#1-starttask-type-11) - Yeni iş akışı instance'ları başlatır
- [**DirectTriggerTask** (Type: `12`)](#2-directtriggertask-type-12) - Mevcut instance'larda transition tetikler
- [**GetInstanceDataTask** (Type: `13`)](#3-getinstancedatatask-type-13) - Instance verilerini alır
- [**SubProcessTask** (Type: `14`)](#4-subprocesstask-type-14) - Bağımsız subprocess instance'ları başlatır

Aynı ailenin sorgu tarafındaki üyeleri ayrı sayfalarda belgelenmiştir:

- [**GetInstances Task** (Type: `15`)](/docs/components/tasks/get-instances) - Filtre ile instance listesi
- [**GetInstance Task** (Type: `19`)](/docs/components/tasks/get-instance) - Tek instance'ın tam projeksiyonu (metadata + data)

:::info[Header iletimi ve alan koruması — v0.0.99]
- **`X-Request-Id`** dört task türünde de **fill-if-absent** iletilir: mapping'deki boş olmayan değer kazanır, yoksa vNext'in kendi request id'si gönderilir. StartTask (`11`) ve SubProcessTask (`14`) **yalnızca** bu kuralı uygular; başka workflow / kimlik başlığı damgalamazlar (v0.0.107'den itibaren credential başlıkları için aşağıdaki kural geçerlidir).
- **DirectTriggerTask** (`12`) ve **GetInstanceDataTask** (`13`) credential başlıklarını (`sub`, `act_sub`, `position`, `client_id`, `role`) mapping vermediyse çağıranın isteğinden iletir (v0.0.107'den itibaren boş bırakılan doldurulmaz); mapping'deki dolu değer kazanır, 1024 karakteri aşan / kontrol karakteri içeren değerler ve morph-idm'in çözdüğü roller iletilmez.
- <sup>New</sup> v0.0.107 (**breaking**) Dört task türünün tümü credential başlıklarını tek kurala göre sunar: mapping'de set edilmeyen anahtar çağırandan doldurulur, **boş** set edilen (`""`, whitespace, `null`) hiç gönderilmez ve artık çağırandan doldurulmaz; `sub` / `act_sub` trace'ten tamamlanmaz. Same-domain StartTask / SubProcessTask child'ı `CreatedBy` = `act_sub`, `CreatedByBehalfOf` = `sub` ile damgalanır. Kural: [Yetkilendirme → Caller credential on instance calls](/docs/concepts/authorization#caller-credential-on-instance-calls).
- **GetInstanceDataTask** veriyi çağıranın sunduğu credential ile okur ve master şemanın `x-roles` / `x-masking` / `x-encryption` korumalarını uygular (önceki sistem görünürlüğü — `SystemRead` — kaldırıldı). Başka bir kimlikle okumak için credential'ı input mapping'de verin. Bkz. [Schema Tanımı](/docs/how-to/view-consept/schema-tanimi).
:::

---

## 1. StartTask (Type: `11`)

Yeni bir iş akışı instance'ı oluşturur.

### Görev Tanımı

> **Schema:** `task-definition.schema.json`

```json
{
  "key": "start-approval-workflow",
  "version": "1.0.0",
  "domain": "core",
  "flow": "sys-tasks",
  "flowVersion": "1.0.0",
  "tags": ["workflow", "instance", "start"],
  "attributes": {
    "type": "11",
    "config": {
      "domain": "approvals",
      "flow": "approval-flow",
      "sync": false,
      "body": {
        "documentId": "doc-12345",
        "requestedBy": "user-123"
      }
    }
  }
}
```

### Konfigürasyon Alanları

| Alan | Tip | Zorunlu | Varsayılan | Açıklama |
|------|-----|---------|------------|----------|
| `domain` | string | Evet | - | Hedef iş akışı domain'i |
| `flow` | string | Evet | - | Hedef iş akışı flow adı |
| `body` | object | Hayır | - | İstekle gönderilecek veri |
| `sync` | boolean | Hayır | **false** <sup>New</sup> v0.0.86 | Senkron çalıştırma — `true` hedef instance'ın pipeline'ı bitene kadar bloklar |
| `version` | string | Hayır | - | Hedef iş akışı versiyonu |
| `key` | string | Hayır | - | Hedef iş akışı key'i |
| `tags` | string[] | Hayır | - | Instance tag'leri |
| `headers` | object | Hayır | - | HTTP header'ları |
| `timeoutSeconds` | integer | Hayır | 30 | Timeout süresi (saniye) |
| `validateSsl` | boolean | Hayır | true | SSL sertifika doğrulaması |
| `acceptedStatusCodes` | string[] | Hayır | - | Başarılı kabul edilecek hata kodları (`"403"`, `"4xx"` vb.) |

### Property Erişimi

| Property | Setter Metodu | Açıklama |
|----------|---------------|----------|
| `TriggerDomain` | `SetDomain(string domain)` | Hedef domain |
| `TriggerFlow` | `SetFlow(string flow)` | Hedef flow adı |
| `Body` | `SetBody(dynamic body)` | İstek body'si |
| `TriggerSync` | `SetSync(bool sync)` | Senkron flag |
| `TriggerVersion` | `SetVersion(string? version)` | Hedef versiyon |
| `TriggerKey` | `SetKey(string key)` | Hedef key |
| `TriggerTags` | `SetTags(string[] tags)` | Tag'ler |
| `Headers` | `SetHeaders(Dictionary<string, string?> headers)` | Tüm header'lar |
| - | `AddHeader(string key, string? value)` | Tekil header ekle |
| - | `RemoveHeader(string key)` | Tekil header kaldır |
| `UseDapr` | `SetUseDapr(bool useDapr)` | Dapr service invocation kullan |
| `ValidateSSL` | `SetValidateSSL(bool validateSSL)` | SSL doğrulama |

### Başarılı Yanıt

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "A"
}
```

---

## 2. DirectTriggerTask (Type: `12`)

Mevcut bir iş akışı instance'ında belirli bir transition'ı yürütür.

### Görev Tanımı

> **Schema:** `task-definition.schema.json`

```json
{
  "key": "trigger-approval-action",
  "version": "1.0.0",
  "domain": "core",
  "flow": "sys-tasks",
  "flowVersion": "1.0.0",
  "tags": ["transition", "trigger"],
  "attributes": {
    "type": "12",
    "config": {
      "domain": "approvals",
      "flow": "approval-flow",
      "transitionName": "approve",
      "instanceId": "550e8400-e29b-41d4-a716-446655440000",
      "body": {
        "approvedBy": "manager123",
        "approvalDate": "2024-01-15T10:30:00Z"
      }
    }
  }
}
```

### Konfigürasyon Alanları

| Alan | Tip | Zorunlu | Varsayılan | Açıklama |
|------|-----|---------|------------|----------|
| `domain` | string | Evet | - | Hedef iş akışı domain'i |
| `flow` | string | Evet | - | Hedef iş akışı flow adı |
| `transitionName` | string | Evet | - | Çalıştırılacak transition adı |
| `key` | string | Koşullu | - | Hedef instance key'i (`instanceId` yoksa kullanılır) |
| `instanceId` | string (uuid) | Koşullu | - | Hedef instance ID'si (öncelikli) |
| `body` | object | Hayır | - | İstekle gönderilecek veri |
| `sync` | boolean | Hayır | **false** <sup>New</sup> v0.0.86 | Senkron çalıştırma — `true` hedef instance'ın pipeline'ı bitene kadar bloklar |
| `version` | string | Hayır | - | ~~Hedef versiyon~~ (Deprecated) |
| `tags` | string[] | Hayır | - | Instance tag'leri |
| `headers` | object | Hayır | - | HTTP header'ları |
| `timeoutSeconds` | integer | Hayır | 30 | Timeout süresi (saniye) |
| `validateSsl` | boolean | Hayır | true | SSL sertifika doğrulaması |
| `acceptedStatusCodes` | string[] | Hayır | - | Başarılı kabul edilecek hata kodları (`"403"`, `"4xx"` vb.) |

:::info
`instanceId` veya `key` alanlarından biri sağlanmalıdır. `instanceId` önceliklidir. İkisi de yoksa mevcut instance ID kullanılır.
:::

### Property Erişimi

| Property | Setter Metodu | Açıklama |
|----------|---------------|----------|
| `TriggerDomain` | `SetDomain(string domain)` | Hedef domain |
| `TriggerFlow` | `SetFlow(string flow)` | Hedef flow adı |
| `TransitionName` | `SetTransitionName(string transitionName)` | Transition adı |
| `TriggerInstanceId` | `SetInstance(string? instanceId)` | Hedef instance ID |
| `TriggerKey` | `SetKey(string? key)` | Hedef instance key |
| `Body` | `SetBody(dynamic body)` | İstek body'si |
| `TriggerSync` | `SetSync(bool sync)` | Senkron flag |
| `TriggerTags` | `SetTags(string[] tags)` | Tag'ler |
| `Headers` | `SetHeaders(Dictionary<string, string?> headers)` | Tüm header'lar |
| - | `AddHeader(string key, string? value)` | Tekil header ekle |
| - | `RemoveHeader(string key)` | Tekil header kaldır |
| `UseDapr` | `SetUseDapr(bool useDapr)` | Dapr service invocation kullan |
| `ValidateSSL` | `SetValidateSSL(bool validateSSL)` | SSL doğrulama |

### Başarılı Yanıt

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "A"
}
```

---

## 3. GetInstanceDataTask (Type: `13`)

Başka bir iş akışı instance'ından veri alır. Opsiyonel extension desteği vardır.

### Görev Tanımı

> **Schema:** `task-definition.schema.json`

```json
{
  "key": "get-user-profile-data",
  "version": "1.0.0",
  "domain": "core",
  "flow": "sys-tasks",
  "flowVersion": "1.0.0",
  "tags": ["instance", "data", "fetch"],
  "attributes": {
    "type": "13",
    "config": {
      "domain": "users",
      "flow": "user-profile",
      "instanceId": "660e8400-e29b-41d4-a716-446655440001",
      "extensions": ["profile", "preferences"]
    }
  }
}
```

### Konfigürasyon Alanları

| Alan | Tip | Zorunlu | Varsayılan | Açıklama |
|------|-----|---------|------------|----------|
| `domain` | string | Evet | - | Hedef iş akışı domain'i |
| `flow` | string | Evet | - | Hedef iş akışı flow adı |
| `key` | string | Koşullu | - | Hedef instance key'i (`instanceId` yoksa kullanılır) |
| `instanceId` | string (uuid) | Koşullu | - | Hedef instance ID'si (öncelikli) |
| `extensions` | string[] | Hayır | - | Alınacak extension'lar |
| `headers` | object | Hayır | - | HTTP header'ları |
| `timeoutSeconds` | integer | Hayır | 30 | Timeout süresi (saniye) |
| `validateSsl` | boolean | Hayır | true | SSL sertifika doğrulaması |
| `acceptedStatusCodes` | string[] | Hayır | - | Başarılı kabul edilecek hata kodları (`"403"`, `"4xx"` vb.) |

:::info
`instanceId` veya `key` alanlarından biri sağlanmalıdır. `instanceId` önceliklidir. İkisi de yoksa mevcut instance ID kullanılır.
:::

### Property Erişimi

| Property | Setter Metodu | Açıklama |
|----------|---------------|----------|
| `TriggerDomain` | `SetDomain(string domain)` | Hedef domain |
| `TriggerFlow` | `SetFlow(string flow)` | Hedef flow adı |
| `TriggerInstanceId` | `SetInstance(string? instanceId)` | Hedef instance ID (GUID ise `TriggerInstanceId`'ye, değilse `TriggerKey`'e atanır) |
| `TriggerKey` | `SetKey(string? key)` | Hedef instance key |
| `Extensions` | `SetExtensions(string[] extensions)` | Extension listesi |
| `Headers` | `SetHeaders(Dictionary<string, string?> headers)` | Tüm header'lar |
| - | `AddHeader(string key, string? value)` | Tekil header ekle |
| - | `RemoveHeader(string key)` | Tekil header kaldır |
| `UseDapr` | `SetUseDapr(bool useDapr)` | Dapr service invocation kullan |
| `ValidateSSL` | `SetValidateSSL(bool validateSSL)` | SSL doğrulama |

### Başarılı Yanıt

```json
{
  "isSuccess": true,
  "data": {
    "userId": "user123",
    "profile": {
      "name": "John Doe",
      "email": "john.doe@example.com"
    },
    "preferences": {
      "language": "tr-TR",
      "theme": "dark"
    }
  }
}
```

---

## 4. SubProcessTask (Type: `14`)

Ana iş akışı ile paralel çalışan bağımsız bir subprocess instance'ı başlatır.

### Görev Tanımı

> **Schema:** `task-definition.schema.json`

```json
{
  "key": "start-audit-subprocess",
  "version": "1.0.0",
  "domain": "core",
  "flow": "sys-tasks",
  "flowVersion": "1.0.0",
  "tags": ["subprocess", "audit"],
  "attributes": {
    "type": "14",
    "config": {
      "domain": "audit",
      "flow": "transaction-audit",
      "key": "txn-audit-001",
      "version": "1.0.0",
      "sync": false,
      "body": {
        "transactionId": "txn-12345",
        "userId": "user-123"
      }
    }
  }
}
```

### Konfigürasyon Alanları

| Alan | Tip | Zorunlu | Varsayılan | Açıklama |
|------|-----|---------|------------|----------|
| `domain` | string | Evet | - | Hedef iş akışı domain'i |
| `flow` | string | Evet | - | Hedef iş akışı flow adı |
| `body` | object | Hayır | - | İstekle gönderilecek veri |
| `sync` | boolean | Hayır | false | `sync` query parametresine pass-through |
| `version` | string | Hayır | - | SubFlow versiyonu |
| `key` | string | Hayır | - | Başlatılacak subprocess instance'ının key'i (instance business key) — hedef iş akışı değildir; iş akışı `flow` ile seçilir |
| `tags` | string[] | Hayır | - | Instance tag'leri |
| `headers` | object | Hayır | - | HTTP header'ları |
| `timeoutSeconds` | integer | Hayır | 30 | Timeout süresi (saniye) |
| `validateSsl` | boolean | Hayır | true | SSL sertifika doğrulaması |
| `acceptedStatusCodes` | string[] | Hayır | - | Başarılı kabul edilecek hata kodları (`"403"`, `"4xx"` vb.) |

### Property Erişimi

| Property | Setter Metodu | Açıklama |
|----------|---------------|----------|
| `TriggerDomain` | `SetDomain(string domain)` | Hedef domain |
| `TriggerFlow` | `SetFlow(string flow)` | Hedef flow adı |
| `Body` | `SetBody(dynamic body)` | İstek body'si |
| `TriggerSync` | `SetSync(bool sync)` | Sync flag |
| `TriggerVersion` | `SetVersion(string version)` | SubFlow versiyonu |
| `TriggerKey` | `SetKey(string? key)` | Yeni subprocess instance'ının key'i |
| `TriggerTags` | `SetTags(string[] tags)` | Tag'ler |
| `Headers` | `SetHeaders(Dictionary<string, string?> headers)` | Tüm header'lar |
| - | `AddHeader(string key, string? value)` | Tekil header ekle |
| - | `RemoveHeader(string key)` | Tekil header kaldır |
| `UseDapr` | `SetUseDapr(bool useDapr)` | Dapr service invocation kullan |
| `ValidateSSL` | `SetValidateSSL(bool validateSSL)` | SSL doğrulama |

### Sync çıktıda child'ın state'i

<sup>New</sup> v0.0.104 Task **sync** çalıştığında (`"sync": true` / `SetSync(true)`) çıktısı child'ın `currentState` ve `effectiveState` alanlarını taşır; output mapping child'ın nerede durduğunu ek bir okuma yapmadan görebilir. Alanın yolu rotaya göre değişir:

```csharp
// SubProcess (sync) OutputHandler
var state = context.Body?.data?.value?.currentState   // aynı domain'de start: çıktı data.value altına sarılır
         ?? context.Body?.data?.currentState;         // cross-domain start: uzak gövde düz geçer (data.*)
```

- Değerler child instance'ın **kendi persisted state'idir** (instance GET'teki `metadata.currentState` / `metadata.effectiveState`); state fonksiyonunun `state` alanı (aktif SubFlow yaprağının state'i) **değildir**. Child başlangıç state'inden otomatik ilerliyorsa değer, **durduğu** state'tir.
- **Async** (`sync: false`, `202`) yanıtta iki alan da yoktur.

Ayrıntı: [Workflow → Sync SubProcess task çıktısında child state'i](/docs/components/workflow). Çalışan örnek: [vnext-example `sync-subprocess-state-lab`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/sync-subprocess-state-lab/src/SspStartChildMapping.csx) (task: [`ssp-start-child.json`](https://github.com/burgan-tech/vnext-example/blob/master/core/Tasks/sync-subprocess-state-lab/ssp-start-child.json)).

:::tip[SubProcess vs StartTask]

- **SubProcess**: Fire-and-forget, bağımsız çalışır, ana iş akışını bloke etmez (`sync` varsayılanı `false`)
- **StartTask**: Varsayılan olarak (v0.0.86'dan itibaren) asenkron enqueue edilir (`sync` varsayılanı `false`); `instanceId` yanıt olarak döner ve gelecekte etkileşim için kullanılabilir. Eski senkron davranış için `"sync": true` açıkça belirtilmelidir.

:::

### Başarılı Yanıt

Başlatılan child'ın id'si, hedef iş akışının aynı domain'de olup olmamasına göre farklı yoldadır:

| Rota | `OutputHandler`'da child id |
|------|-----------------------------|
| Aynı domain | `context.Body.data.value.id` (start çıktısı `data.value` altına sarılır) |
| Cross-domain | `context.Body.data.id` (uzak gövde düz geçer) |

**Aynı domain:**

```json
{
  "isSuccess": true,
  "data": {
    "value": {
      "id": "660e8400-e29b-41d4-a716-446655440001"
    }
  }
}
```

**Cross-domain:**

```json
{
  "isSuccess": true,
  "data": {
    "id": "660e8400-e29b-41d4-a716-446655440001"
  }
}
```

Output mapping'de iki yolu da okuyun:

```csharp
public Task<ScriptResponse> OutputHandler(ScriptContext context)
{
    object childId = null;
    try { childId = context.Body?.data?.value?.id; } catch { }   // aynı domain
    if (childId == null)
    {
        try { childId = context.Body?.data?.id; } catch { }      // cross-domain
    }

    return Task.FromResult(new ScriptResponse
    {
        Data = new { auditSubProcessId = childId?.ToString() }
    });
}
```

Çalışan örnek: [vnext-example `SspStartChildMapping.csx`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/sync-subprocess-state-lab/src/SspStartChildMapping.csx).

---

## Hata Senaryoları

Tüm trigger task'ları aşağıdaki hata yanıtlarını döndürebilir:

### İş Akışı Bulunamadı

```json
{
  "IsSuccess": false,
  "ErrorMessage": "'approvals' domain'inde 'approval-flow' iş akışı bulunamadı",
  "Metadata": {
    "ErrorCode": "WORKFLOW_NOT_FOUND"
  }
}
```

### Instance Bulunamadı

```json
{
  "IsSuccess": false,
  "ErrorMessage": "'550e8400-e29b-41d4-a716-446655440000' instance'ı bulunamadı",
  "Metadata": {
    "ErrorCode": "INSTANCE_NOT_FOUND"
  }
}
```

### Transition Kullanılamıyor

```json
{
  "IsSuccess": false,
  "ErrorMessage": "'approve' transition'ı mevcut state'te kullanılamıyor",
  "Metadata": {
    "ErrorCode": "TRANSITION_NOT_AVAILABLE",
    "CurrentState": "draft"
  }
}
```

## Konfigürasyon vs Dinamik Ayarlama

Task'lar için gerekli alanlar iki şekilde sağlanabilir:

1. **Statik Konfigürasyon**: Task JSON tanımında `config` bölümünde belirtilir
2. **Dinamik Ayarlama**: Mapping'deki InputHandler içinde setter metodları ile runtime'da ayarlanır

**Öncelik Kuralı:** Hem JSON config'te hem de InputHandler'da aynı alan tanımlanmışsa, **InputHandler'da set edilen değer önceliğe sahiptir**.
