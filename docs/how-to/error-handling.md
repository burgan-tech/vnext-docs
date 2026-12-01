---
sidebar_position: 1
title: Hata Yönetimi
description: Error boundary, exception handling ve recovery mekanizmaları
---

# Error Boundary

Error Boundary, çok seviyeli hata çözümleme, öncelik tabanlı yürütme ve kurumsal düzeyde hata kurtarma yetenekleri sunan kapsamlı bir hata yönetim sistemidir.

## Genel Bakış

vNext workflow sistemi, üç seviyede hata politikaları tanımlamanıza olanak tanıyan hiyerarşik bir hata yönetimi mekanizması uygular:

1. **Task Seviyesi** - En spesifik, bireysel task yürütmelerine uygulanır
2. **State Seviyesi** - Task seviyesinde bir boundary hatayı işlemediğinde uygulanır
3. **Global Seviye** - Alt seviyede eşleşme olmadığında workflow geneli fallback

> **Önemli:** ErrorBoundary tanımları **task execution** seviyesinde çalışır. Boundary nerede tanımlanırsa tanımlansın (global, state veya task), aksiyonlar task yürütme hatalarına göre alınır.

> **Şema hizalaması:** **errorBoundary** için workflow JSON Şeması (**transition** referanslı **abort** aksiyonları dahil), **vnext-schema** ve [Şema yönetimi](/docs/components/schema) bölümündeki **Ajv2019** doğrulaması kullanıldığında backend doğrulayıcılarıyla uyumludur.

---

## Hata Çözümleme Hiyerarşisi

Task yürütme sırasında bir hata oluştuğunda, sistem error boundary'leri aşağıdaki sırayla değerlendirir:

```
Task-level errorBoundary (en spesifik)
   ↓ (eşleşme yoksa, otomatik olarak sonraki seviyeyi kontrol et)
State-level errorBoundary
   ↓ (eşleşme yoksa, otomatik olarak sonraki seviyeyi kontrol et)
Global-level errorBoundary
   ↓ (hala eşleşme yoksa ya da hiçbir seviyede boundary yoksa)
Unhandled hata: hook durur, incident yazılır, instance Faulted olur
```

Her seviyede, kurallar **priority** değerine göre değerlendirilir (düşük sayı = yüksek öncelik). Hiçbir seviyede boundary tanımlı değilse ne olduğu için bkz. [Boundary tanımlı değilse](#boundary-tanımlı-değilse).

---

## ErrorBoundary Yapısı

```json
{
  "errorBoundary": {
    "onError": [
      {
        "action": 0,
        "errorTypes": ["ValidationException"],
        "errorCodes": ["Task:400007"],
        "transition": "error-state",
        "priority": 10,
        "retryPolicy": {
          "maxRetries": 3,
          "initialDelay": "PT5S",
          "backoffType": 1,
          "backoffMultiplier": 2.0,
          "maxDelay": "PT1M",
          "useJitter": true
        },
        "logOnly": false
      }
    ]
  }
}
```

### Özellikler

| Özellik | Tip | Açıklama |
|---------|-----|----------|
| `onError` | array | Öncelik sırasına göre değerlendirilen hata yönetim kuralları |

> **Not:** `onTimeout` özelliği şemada mevcut ancak **henüz implemente edilmemiştir**.

---

## Error Handler Rule

`onError` dizisindeki her kural, belirli hataların nasıl yönetileceğini tanımlar.

### Özellikler

| Özellik | Tip | Zorunlu | Varsayılan | Açıklama |
|---------|-----|---------|------------|----------|
| `action` | int | Evet | - | Alınacak aksiyon (Hata Aksiyonları'na bakın) |
| `errorTypes` | string[] | Hayır | `["*"]` | Eşleştirilecek exception tip isimleri |
| `errorCodes` | string[] | Hayır | `["*"]` | Eşleştirilecek hata kodları |
| `transition` | string | Hayır | - | Tetiklenecek transition key'i |
| `priority` | int | Hayır | 100 | Kural önceliği (düşük = yüksek öncelik) |
| `retryPolicy` | object | Hayır | - | Yeniden deneme yapılandırması |
| `logOnly` | boolean | Hayır | false | Sadece logla, akışı etkileme |

### Hata Eşleştirme

- **errorTypes**: Exception sınıf isimleri (örn. `ValidationException`, `TimeoutException`)
- **errorCodes**: `Kategori:Kod` veya sadece `Kod` formatında hata kodları (örn. `Task:400007`, `500`)
- Boş dizi veya `["*"]` tüm hataları eşleştirir

:::warning[`errorTypes` artık uzak (Remote) çağrı yolunda da eşleşir — v0.0.94]
v0.0.94 öncesinde Execution servisine devredilen (Remote) bir task'ın hatası için `errorTypes` kuralları **hiç eşleşmiyordu**: `ExceptionType` metadata anahtarı Dapr round-trip'inde camelCase'e dönüşüyor ve ordinal arama boşa düşüyordu (aynı task Local'de `Rollback`, Remote'ta `boundaryAction: null` üretiyordu). v0.0.94 ile metadata/header anahtarları case-insensitive okunur; **daha önce sessizce eşleşmeyen `errorTypes` kuralları artık Remote yolda da tetiklenir**. `errorTypes` içeren kurallarınızı gözden geçirin — beklemediğiniz `Retry` / `Rollback` / `Abort` aksiyonları görebilirsiniz. Ayrıntı: [Task Invocation Yapılandırması](/docs/configuration/task-invocation).
:::

:::note[`GetInstancesTask` filtre doğrulaması — v0.0.94]
`GetInstancesTask`, filtresini hem lokal hem uzak dispatch **öncesinde** doğrular; 1000 karakterden uzun bir skaler filtre operandı (`filter.valueTooLong`, `Validation:900011`) `Result.Fail` döner ve error boundary zincirine girer — `Abort` altında instance **Faulted** olabilir. Mapping veya fluent `InstanceQuery` ile üretilen değerler de bu sınıra tabidir. Bkz. [Instance Filtering → Hata Yönetimi](/docs/how-to/instance-filtering#hata-yönetimi).
:::

**Retry ve kural eşlemesi:** Retry artık **kural tabanlı eşleme** (error-aware retry) ile çözülür. Hata, retry uygulanmadan önce uygun kurala eşlenir; altyapı kaynaklı hatalar boundary'e yanlış dahil edilmez ve retry davranışı eşleşen kurala göre tutarlıdır.

### Öncelik Sistemi

- Düşük değerler önce değerlendirilir
- Varsayılan öncelik: `100`
- Wildcard kuralları için: `999`
- Önerilen aralıklar:
  - Kritik handler'lar: `1-10`
  - Spesifik handler'lar: `10-50`
  - Genel handler'lar: `50-100`
  - Fallback handler'lar: `100-999`

---

## Hata Aksiyonları

| Kod | Aksiyon | Açıklama |
|-----|---------|----------|
| `0` | **Abort** | Yürütmeyi durdur, isteğe bağlı olarak error transition tetikle |
| `1` | **Retry** | Yapılandırılmış retry policy ile task'ı yeniden dene |
| `2` | **Rollback** | Compensation state'e geri al |
| `3` | **Ignore** | Hatayı yoksay ve hook'taki sonraki task'a devam et; incident yazmaz |
| `4` | **Notify** | Bildirim gönder ve isteğe bağlı olarak transition yap |
| `5` | **Log** | Hatayı logla ve hook'taki sonraki task'a devam et (`Ignore` ile aynı akış); incident yazmaz |

<sup>New</sup> v0.0.107 `Ignore` ve `Log` artık hook'un (`onExecutionTasks`, `onEntries`, `onExits`) **kalan task'larını çalıştırır** ve hook tamamlanır; önceden hook'un geri kalanı sessizce atlanıyordu. Sonraki task'ların durmasına güvenen bir hook `Abort` veya sonraki task'larda bir koşul kullanmalıdır. Tek başarısızlıkları `Ignore` / `Log` ile geçilen bir function veya extension da artık `TaskExecutionFailed` ile düşmek yerine **başarılı** döner ([#1312](https://github.com/burgan-tech/vnext/pull/1312)).

---

## Boundary tanımlı değilse

<sup>New</sup> v0.0.107 Bir task iş hatası döndürdüğünde (başarısız yanıt) task'ta, state'inde ve workflow'da **hiç `errorBoundary` tanımlı değilse** hata **unhandled** sayılır ([#1312](https://github.com/burgan-tech/vnext/pull/1312)):

- Hook o task'ta **durur**; aynı hook'taki sonraki task'lar çalışmaz, aynı `order`'daki (paralel) kardeş task'lar iptal edilir.
- Task'a atanmış bir [incident](/docs/concepts/incidents) yazılır; `boundaryAction` **`null`** olur — tanımlı olup hiçbir kuralı eşleşmeyen bir boundary ile aynı sonuç.
- Instance **Faulted** olur; [`POST …/retry`](/docs/api-reference/rest-api) ile yeniden çalıştırılabilir.
- Function veya extension içinde ise yanıt `TaskExecutionFailed` yerine task'ın **kendi hatasını** döner.

Otomatik transition'lar böyle bir hatayı **ele almaz**: state'te otomatik transition tanımlı olması hatanın "handle edildiği" anlamına gelmez. v0.0.106'ya kadar transition, task başarılıymış gibi tamamlanıyor, incident yazılmıyor ve aynı hook'taki sonraki task'lar sessizce atlanıyordu.

Beklenen bir hatanın akışı durdurmaması için task'a (veya state'e / workflow'a) açıkça boundary tanımlayın:

**Hatayı tolere et (opt-out)** — transition'ın v0.0.106'daki gibi tamamlanmasını istiyorsanız `Ignore` (`3`) veya `Log` (`5`) tanımlayın; hook kalan task'larla devam eder, incident yazılmaz:

```json
"errorBoundary": { "onError": [ { "action": 3, "errorCodes": ["*"], "priority": 999 } ] }
```

**Hatayı başka bir state'e yönlendir** — `Rollback` (`2`) veya `Notify` (`4`) ile birlikte `transition`:

```json
"errorBoundary": { "onError": [ { "action": 4, "errorCodes": ["404"], "transition": "not-found" } ] }
```

| Durum | Sonuç |
|---|---|
| Hiçbir seviyede boundary yok | Hook durur, incident (`boundaryAction: null`), instance Faulted |
| Boundary var, hiçbir kural eşleşmiyor | Aynı: incident (`boundaryAction: null`), instance Faulted |
| `Ignore` / `Log` eşleşti | Hook kalan task'larla devam eder, incident yazılmaz |
| `Rollback` / `Notify` + `transition` eşleşti | Instance hedef transition'a yönlendirilir |
| `Abort` eşleşti | Yürütme durur; `transition` verilmişse o transition tetiklenir |

---

## Retry Policy

`Retry` aksiyonu için yeniden deneme davranışını yapılandırın.

```json
{
  "retryPolicy": {
    "maxRetries": 3,
    "initialDelay": "PT5S",
    "backoffType": 1,
    "backoffMultiplier": 2.0,
    "maxDelay": "PT1M",
    "useJitter": true
  }
}
```

### Özellikler

| Özellik | Tip | Varsayılan | Açıklama |
|---------|-----|------------|----------|
| `maxRetries` | int | 3 | Maksimum yeniden deneme sayısı |
| `initialDelay` | string | - | İlk gecikme (ISO 8601 süre) |
| `backoffType` | int | 1 | 0: Sabit, 1: Üstel |
| `backoffMultiplier` | number | 2.0 | Üstel backoff için çarpan |
| `maxDelay` | string | - | Yeniden denemeler arası maksimum gecikme (ISO 8601 süre) |
| `useJitter` | boolean | true | Thundering herd'ü önlemek için rastgele jitter ekle |

### Backoff Tipleri

| Kod | Tip | Açıklama |
|-----|-----|----------|
| `0` | Sabit (Fixed) | Her yeniden denemede aynı gecikme |
| `1` | Üstel (Exponential) | Her yeniden denemede gecikme ikiye katlanır (veya çarpılır) |

### Süre Formatı (ISO 8601)

- `PT5S` - 5 saniye
- `PT30S` - 30 saniye
- `PT1M` - 1 dakika
- `PT5M` - 5 dakika
- `PT1H` - 1 saat

### Incident kaydı ile ilişki <sup>New</sup> v0.0.92

Bir error boundary bir aksiyon aldığında (retry tükendiğinde dahil), bu **tek bir incident** satırı olarak `InstanceIncidents` tablosuna kalıcı şekilde kaydedilir — satır boundary'nin kendi verdict'ini taşır: `boundaryAction` (`Abort`, `Retry`, `Rollback`, `Notify`, `Log`, `Ignore`) ve `boundaryLevel` (`Task`/`State`/`Global`) alanlarıyla, hangi kuralın eşleştiğini gösterir. `ignore` ve `log` aksiyonları incident yazmaz.

:::info[Bilinen sınır]
Incident'ın `retryCount` alanı **her zaman `0`** döner — çözülmüş retry policy'si execution engine tarafından action result'a eklenmiyor. Gerçek deneme sayısını izlemek isterseniz task'ınızın mapping'inden instance data'ya yazın. Incident modeli, retry semantiği ve okuma endpoint'leri için bkz. [Instance Incidents](/docs/concepts/incidents).
:::

---

## Lock conflict'i yönlendirme

<sup>New</sup> v0.0.106 Error boundary yalnızca task hatalarını değil, **resource-lock conflict**'ini de ele alabilir. `onConflict: "Abort"` olan bir `resourceLock` kilidi alamadığında üretilen `Execution:200010` hatası için state veya global seviyede, `transition` belirten bir kural tanımlanırsa instance **fault edilmez**, o transition'a yönlendirilir:

```json
{
  "errorBoundary": {
    "onError": [
      {
        "action": 0,
        "errorCodes": ["Execution:200010"],
        "transition": "wait-for-lock",
        "priority": 10
      }
    ]
  }
}
```

- Değerlendirme sırası task hatalarıyla aynıdır: önce state, sonra global (task seviyesi boundary'ler lock conflict'i görmez — hata bir task'tan gelmez).
- Kilit adımı state'ten çıkmadan önce çalıştığı için instance aynı state'tedir; hedef transition otomatik bir zincir adımı gibi çalışır. Yönlendirme bir incident (`errorLayer: Pipeline`) yazar; yönlendirme tamamlanınca incident çözülür.
- Bugün yalnızca `Execution:200010` bu yolla yönlendirilebilir; diğer pipeline-adımı hataları eskisi gibi fault eder.

Publish doğrulaması:

| Kural | Sonuç |
|---|---|
| `Execution:200010` / `Execution:200014` adını veren bir kuralda `Retry` (`action: 1`) | **Hata** — kilit hâlâ başkasındayken her deneme aynı şekilde düşer |
| Lock kodu ele alan state boundary'si o state'ten erişilemeyen bir transition'a yönlendiriyor | **Hata** (diğer kurallarda **uyarı**) |
| Boundary hedefi transition kendi `resourceLock`'unu tanımlıyor | **Uyarı** — ErrorBoundary profili resource-lock adımını atlar |

Alternatif: instance'ı hiç ilerletmeden çağırana yeniden denetmek için `onConflict: "Reject"` kullanılır (`409 Execution:200014`). Ayrıntı: [Kaynak Kilitleme → Conflict politikaları](/docs/how-to/resource-lock#conflict-politikaları).

---

## Örnekler

### 1. Global Seviye ErrorBoundary

Workflow geneli hata yönetimi için workflow `attributes` seviyesinde tanımlayın:

```json
{
  "key": "payment-workflow",
  "domain": "banking",
  "version": "1.0.0",
  "attributes": {
    "type": "F",
    "errorBoundary": {
      "onError": [
        {
          "action": 0,
          "errorCodes": ["*"],
          "transition": "error-state",
          "priority": 999
        }
      ]
    },
    "states": [...]
  }
}
```

### 2. State Seviyesi ErrorBoundary

State'e özgü hata yönetimi için state seviyesinde tanımlayın:

```json
{
  "key": "processing",
  "stateType": 2,
  "versionStrategy": "Minor",
  "labels": [...],
  "errorBoundary": {
    "onError": [
      {
        "action": 1,
        "errorTypes": ["TransientException"],
        "priority": 10,
        "retryPolicy": {
          "maxRetries": 5,
          "initialDelay": "PT10S",
          "backoffType": 1,
          "backoffMultiplier": 2.0,
          "maxDelay": "PT5M",
          "useJitter": true
        }
      },
      {
        "action": 0,
        "errorCodes": ["*"],
        "transition": "failed",
        "priority": 100
      }
    ]
  },
  "transitions": [...]
}
```

### 3. Task Seviyesi ErrorBoundary

Task'a özgü hata yönetimi için task execution seviyesinde tanımlayın:

```json
{
  "onExecutionTasks": [
    {
      "order": 1,
      "task": {
        "key": "call-external-api",
        "domain": "core",
        "version": "1.0.0",
        "flow": "sys-tasks"
      },
      "mapping": {
        "key": "api-call-mapping",
        "domain": "core",
        "flow": "sys-mappings",
        "version": "1.0.0"
      },
      "errorBoundary": {
        "onError": [
          {
            "action": 1,
            "errorCodes": ["Task:503", "Task:504"],
            "priority": 1,
            "retryPolicy": {
              "maxRetries": 3,
              "initialDelay": "PT5S",
              "backoffType": 1,
              "backoffMultiplier": 2.0
            }
          },
          {
            "action": 3,
            "errorCodes": ["Task:404"],
            "priority": 2,
            "logOnly": true
          }
        ]
      }
    }
  ]
}
```

### 4. Öncelikli Çoklu Kurallar

```json
{
  "errorBoundary": {
    "onError": [
      {
        "_comment": "Validation hatalarını yönet - hemen durdur",
        "action": 0,
        "errorTypes": ["ValidationException"],
        "transition": "validation-failed",
        "priority": 1
      },
      {
        "_comment": "Geçici hataları yeniden dene",
        "action": 1,
        "errorCodes": ["Task:503", "Task:504", "Task:429"],
        "priority": 10,
        "retryPolicy": {
          "maxRetries": 5,
          "initialDelay": "PT5S",
          "backoffType": 1
        }
      },
      {
        "_comment": "Kritik olmayan hataları logla ve yoksay",
        "action": 5,
        "errorCodes": ["Task:204"],
        "priority": 20,
        "logOnly": true
      },
      {
        "_comment": "Fallback - error transition ile durdur",
        "action": 0,
        "errorCodes": ["*"],
        "transition": "error-state",
        "priority": 999
      }
    ]
  }
}
```

### 5. Jitter ile Üstel Backoff

```json
{
  "errorBoundary": {
    "onError": [
      {
        "action": 1,
        "errorTypes": ["*"],
        "priority": 100,
        "retryPolicy": {
          "maxRetries": 5,
          "initialDelay": "PT1S",
          "backoffType": 1,
          "backoffMultiplier": 2.0,
          "maxDelay": "PT30S",
          "useJitter": true
        }
      }
    ]
  }
}
```

Jitter ile yeniden deneme gecikmeleri (yaklaşık):
1. ~1s (+ rastgele 0-500ms)
2. ~2s (+ rastgele 0-1000ms)
3. ~4s (+ rastgele 0-2000ms)
4. ~8s (+ rastgele 0-4000ms)
5. ~16s (+ rastgele 0-8000ms, 30s'de sınırlanır)

---

## En İyi Uygulamalar

### 1. Önceliği Akıllıca Kullanın

```json
{
  "onError": [
    { "action": 0, "errorTypes": ["ValidationException"], "priority": 1 },
    { "action": 1, "errorCodes": ["Task:503"], "priority": 10 },
    { "action": 0, "errorCodes": ["*"], "priority": 999 }
  ]
}
```

### 2. Her Zaman Fallback Ekleyin

Yüksek öncelik numaralı wildcard kuralını fallback olarak ekleyin:

```json
{
  "action": 0,
  "errorCodes": ["*"],
  "transition": "error-state",
  "priority": 999
}
```

### 3. Uygun Retry Policy Kullanın

- **Geçici hatalar** (503, 504, 429): Üstel backoff ile yeniden dene
- **Validation hataları**: Hemen durdur, yeniden deneme yok
- **İş hataları**: Hata yönetimi state'ine yönlendir

### 4. Hiyerarşiden Yararlanın

- **Task seviyesi**: Harici API çağrıları için spesifik retry policy'ler
- **State seviyesi**: State operasyonları için ortak hata yönetimi
- **Global seviye**: İşlenmeyen hatalar için fallback ve bildirim

### 5. Debugging için logOnly Kullanın

```json
{
  "action": 5,
  "errorCodes": ["*"],
  "priority": 1,
  "logOnly": true
}
```

---

## İlgili Dökümanlar

- [Workflow Tanımı](/docs/components/workflow) - Workflow yapısı ve bileşenleri
- [Workflow](/docs/components/workflow) - State tanımları ve tipleri
- [Task Yönetimi](/docs/components/tasks/) - Task tipleri ve yürütme
- [Transition Yönetimi](/docs/components/mappings) - Mappings ve transition'lar
- [Instance Incidents](/docs/concepts/incidents) - Incident kaydı, retry semantiği ve okuma endpoint'leri