---
sidebar_position: 8
title: Get Instance Task
description: Diğer workflow'lardan tek bir instance'ın tam projeksiyonunu çekme task'ı
---

# GetInstance Task

GetInstance Task (`type: "19"`), hedef workflow'daki **tek bir instance'ın tam projeksiyonunu** — metadata ve data birlikte — döner. `GET /api/v1/{domain}/workflows/{workflow}/instances/{instance}` endpoint'inin task karşılığıdır ve trigger task ailesini tamamlar:

| Task | Tip | Ne döner |
| --- | --- | --- |
| [GetInstances](/docs/components/tasks/get-instances) | `15` | Instance **listesi** (sayfalama/filtreleme ile) |
| [GetInstanceData](/docs/components/tasks/trigger) | `13` | Yalnızca instance **data**'sı |
| **GetInstance** | `19` | Tek instance'ın **tam projeksiyonu** (metadata + data) |

Aynı domain'deki sorgular **in-process** çalışır (HTTP/Dapr atlaması yoktur); farklı domain'e giden sorgular aynı REST endpoint'ini HTTP veya Dapr üzerinden çağırır. Her iki yol da script context'e birebir aynı yanıt şeklini sunar — mapping, instance'ın nerede olduğundan bağımsız tek şekilde yazılır.

:::info[Alan koruması ve header iletimi — v0.0.99]
Task veriyi **çağıranın sunduğu credential** ile okur ve hedef workflow'un master şemasındaki `x-roles` / `x-masking` / `x-encryption` korumalarını uygular — instance GET / liste endpoint'leriyle aynı okuma servisi. Önceden Get* task'leri sistem görünürlüğüyle (`SystemRead`) okuyordu; bu kaldırıldı. Sunulan başlık seti: input mapping'deki başlıklar + mapping'de verilmemiş her credential başlığı (`sub`, `act_sub`, `position`, `client_id`, `role`; 1024 karakteri aşan / kontrol karakteri içeren değerler ve morph-idm'in çözdüğü roller iletilmez). Başka bir kimlikle (ör. servis rolü) okumak için credential'ı input mapping'de verin. <sup>New</sup> v0.0.107 Mapping'de **boş** set edilen credential artık çağırandan doldurulmaz, hedefe hiç gitmez — bkz. [Yetkilendirme → Caller credential on instance calls](/docs/concepts/authorization#caller-credential-on-instance-calls). `X-Request-Id` fill-if-absent iletilir. Ayrıntı: [Schema Tanımı](/docs/how-to/view-consept/schema-tanimi).
:::

:::note[Satır güvenliği (`rowSecurity`) — v0.0.102]
Hedef workflow `attributes.rowSecurity` tanımlıyorsa task, instance GET endpoint'iyle aynı satır kurallarıyla — aynı domain'de ve cross-domain — **task'in sunduğu credential ve header'larla** filtrelenir. Bir kuralın okuduğu header (ör. `x-branch-code`) otomatik iletilmez; task'in input mapping'inde verin, aksi halde o kural hiçbir şey katmaz. Kuralların dışladığı bir instance, bulunmayan bir instance ile aynı `404`'ü döner.

v0.0.102 ile task hedef flow'un tanımını arar; arama başarısız olursa task de o hatayla başarısız olur — `rowSecurity` olsun ya da olmasın: `Instance:100052` (409, geçersiz varsayılan sürüm pointer'ı), `Instance:100053` (503, sürüm registry'si okunamıyor), `Instance:100051` (404, flow sürümü aktive edilmemiş). Ayrıntı: [Satır Güvenliği](/docs/concepts/row-security).
:::

## Görev Tanımı

> **Schema:** `task-definition.schema.json`

```json
{
  "key": "fetch-order-instance",
  "version": "1.0.0",
  "domain": "core",
  "flow": "sys-tasks",
  "flowVersion": "1.0.0",
  "tags": ["data-fetch", "workflow-communication"],
  "attributes": {
    "type": "19",
    "config": {
      "domain": "sales",
      "flow": "order-workflow",
      "key": "ORDER-001",
      "extensions": []
    }
  }
}
```

## Konfigürasyon Alanları

| Alan                  | Tip      | Zorunlu | Varsayılan | Açıklama                                                    |
| --------------------- | -------- | ------- | ---------- | ----------------------------------------------------------- |
| `domain`              | string   | Evet    | -          | Hedef workflow domain'i                                     |
| `flow`                | string   | Evet    | -          | Hedef workflow adı                                          |
| `key`                 | string   | Hayır   | -          | Hedef instance'ın business key'i                            |
| `instanceId`          | string   | Hayır   | -          | Hedef instance ID'si (GUID formatında)                      |
| `extensions`          | string[] | Hayır   | -          | Zenginleştirme için dahil edilecek data extension'ları      |
| `useDapr`             | boolean  | Hayır   | false      | Doğrudan HTTP yerine Dapr servis çağrısı kullan             |
| `headers`             | object   | Hayır   | -          | HTTP header'ları                                            |
| `timeoutSeconds`      | integer  | Hayır   | 30         | Timeout süresi (saniye, minimum: 1)                         |
| `validateSsl`         | boolean  | Hayır   | true       | SSL sertifika doğrulaması                                   |
| `acceptedStatusCodes` | string[] | Hayır   | -          | Başarılı kabul edilecek hata kodları (`"403"`, `"4xx"` vb.) |

> **Not:** Hedef instance `key` veya `instanceId` ile belirtilir. Bu değerler çoğunlukla statik konfigürasyon yerine input mapping içinde dinamik olarak atanır.

## Property Erişimi

| Property        | Setter Metodu                                     | Açıklama                          |
| --------------- | ------------------------------------------------- | --------------------------------- |
| `TriggerDomain` | `SetDomain(string domain)`                        | Hedef domain                      |
| `TriggerFlow`   | `SetFlow(string flow)`                            | Hedef flow                        |
| `Key`           | `SetKey(string? key)`                             | Hedef instance business key'i     |
| `InstanceId`    | `SetInstanceId(string? instanceId)`               | Hedef instance ID'si              |
| `Extensions`    | `SetExtensions(List<string>? extensions)`         | Data extension listesi            |
| `Headers`       | `SetHeaders(Dictionary<string, string?> headers)` | Tüm header'lar                    |
| -               | `AddHeader(string key, string? value)`            | Tekil header ekle                 |
| -               | `RemoveHeader(string key)`                        | Tekil header kaldır               |
| `UseDapr`       | `SetUseDapr(bool useDapr)`                        | Dapr service invocation           |
| `ValidateSSL`   | `SetValidateSSL(bool validateSSL)`                | SSL doğrulama                     |

Input mapping örneği:

```csharp
public class FetchOrderInstanceMapping : ScriptBase, IMapping
{
    public Task<ScriptResponse> InputHandler(WorkflowTask task, ScriptContext context)
    {
        var getInstanceTask = task as GetInstanceTask;
        getInstanceTask.SetDomain("sales");
        getInstanceTask.SetFlow("order-workflow");
        getInstanceTask.SetKey(context.Instance.Data.orderKey);
        return Task.FromResult(new ScriptResponse());
    }

    public Task<ScriptResponse> OutputHandler(ScriptContext context)
    {
        var order = context.Body?.data;
        return Task.FromResult(new ScriptResponse { Data = new { order } });
    }
}
```

## Standart Yanıt

```json
{
  "id": "01ARZ3NDEKTSV4RRFFQ69G5FAV",
  "key": "ORDER-001",
  "flow": "order-workflow",
  "domain": "sales",
  "status": "A",
  "currentState": "active",
  "createdAt": "2026-07-15T09:30:00Z",
  "modifiedAt": "2026-07-20T14:05:00Z",
  "data": {
    "orderId": "ORDER-001",
    "status": "pending",
    "amount": 1500
  },
  "extensions": {}
}
```

### Yanıt Alanları

| Alan            | Açıklama                                        |
| --------------- | ----------------------------------------------- |
| `id`            | Instance ID'si                                  |
| `key`           | Instance business key'i                         |
| `flow`/`domain` | Instance'ın ait olduğu workflow ve domain       |
| `status`        | Instance durumu                                 |
| `currentState`  | Instance'ın bulunduğu state                     |
| `createdAt` / `modifiedAt` | Oluşturma / son değişiklik zamanı    |
| `data`          | Instance veri nesnesi                           |
| `extensions`    | Extension verileri (istendiyse)                 |

## İlgili Sayfalar

- [GetInstances Task](/docs/components/tasks/get-instances) — sayfalama ve filtreleme ile instance listesi
- [Trigger Task Ailesi](/docs/components/tasks/trigger) — StartFlow, TriggerTransition, GetInstanceData, SubProcess
- [Cache-Aside Task](/docs/components/tasks/cache-aside) — GetInstance'ı `sourceTask` olarak kullanarak instance projeksiyonunu cache'lemek için
- [Instance Filtreleme Kılavuzu](/docs/how-to/instance-filtering)
