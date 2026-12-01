---
id: state
title: AiAgent State
sidebar_label: AiAgent State
description: stateType 6 — girişte bir sys-agents bileşeni çalıştıran, çıktıyı instance verisine yazan ve otomatik transition'lardan birini seçen state (experimental, v0.0.107)
---

# AiAgent State (`stateType: 6`)

:::warning[Experimental — v0.0.107]
AiAgent state deneysel bir özelliktir; sözleşmesi sonraki sürümlerde değişebilir. Şema desteği `@burgan-tech/vnext-schema@0.0.62` ile geldi (`stateType: 6`, state `agent` bloğu, transition `description`). Kavramlar ve uçtan uca örnek için önce [AI Agent Genel Bakış](/docs/components/ai-agent) sayfasını okuyun.
:::

Bir AiAgent state'i, instance state'e girdiğinde bir [`sys-agents`](./agent) bileşenini çalıştırır. Agent tool çağırabilir ve yapılandırılmış bir çıktı döndürür; çıktı `agent.output.path` altına yazılır. Ardından agent'ın kararı state'in **kuralsız otomatik transition'larından** birini seçer. Agent çalışırken instance, bir `onEntry` task'ı çalışırken olduğu gibi **Busy**'dir.

Ne zaman kullanılır: bir workflow adımının sonucu serbest metinden ya da birkaç servis çağrısının yorumundan çıkıyorsa ve bu sonuç akışı dallandıracaksa. Tek seferlik, tool'suz bir LLM çağrısı yeterliyse [Dapr Conversation Task](../tasks/dapr-conversation) daha basittir.

## JSON örneği

```json
{
  "key": "classifying",
  "stateType": 6,
  "subType": 5,
  "versionStrategy": "Major",
  "labels": [{ "language": "tr-TR", "label": "Sınıflandırılıyor" }],
  "agent": {
    "agent": { "key": "triage-agent", "domain": "core", "flow": "sys-agents", "version": "1.0.0" },
    "prompt": { "template": "<message>{{ data.message }}</message>" },
    "output": { "path": "$.triage" },
    "memory": { "mode": "flow" },
    "tools": { "exclude": ["days_since"] },
    "decision": {
      "mode": "model",
      "fallback": "classify-failed",
      "onExhausted": "too-many",
      "hints": { "is-fraud": "The customer reports fraud." }
    },
    "policy": { "timeoutSeconds": 30, "maxEntries": 3 }
  },
  "transitions": [
    { "key": "is-question", "target": "drafting", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "tr-TR", "label": "Soru" }],
      "description": "The customer asks for information." },
    { "key": "is-fraud", "target": "escalated", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "tr-TR", "label": "Dolandırıcılık" }] },
    { "key": "vip", "target": "priority", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "tr-TR", "label": "VIP" }],
      "rule": { "location": "./src/VipRule.csx", "code": "<base64>" } },
    { "key": "classify-failed", "target": "failed", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "tr-TR", "label": "Sınıflandırılamadı" }] },
    { "key": "too-many", "target": "exhausted", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "tr-TR", "label": "Çok fazla giriş" }] }
  ]
}
```

Bu örnekte adaylar `is-question` ve `is-fraud`'dur. `vip` kuralı olduğu için aday değildir ve kendi kuralıyla değerlendirilir (karma mod). `classify-failed` ve `too-many` ayrılmış çıkışlardır.

## Alan referansı

### `agent` bloğu

State'in diğer alanları (`key`, `labels`, `transitions`, `onEntries`…) [Workflow → State Alanları](../workflow#state-alanları) ile aynıdır. AiAgent state'ine özgü alan `agent` bloğudur:

| Alan | Tip | Zorunlu | Açıklama |
|---|---|---|---|
| `agent` | reference | **Evet** | Çalışacak [`sys-agents`](./agent) bileşeni (`key`, `domain`, `flow: sys-agents`, `version`) |
| `prompt` | object | **Evet** | Kullanıcı prompt'u: `template`, ya da `location` + `code` (C# `IAgentPromptMapping` veya Dynamic Expresso ifadesi) — bkz. [Prompt](#prompt) |
| `output` | object | **Evet** | `output.path`: çıktının ve `$agent` özetinin birleştirileceği JSON yolu. `$.` ile başlamalı (ör. `$.triage`) |
| `decision` | object | **Evet** | Sonraki transition'ın nasıl seçileceği — bkz. [`decision` alanları](#decision-alanları) |
| `memory` | object | Hayır | Bileşenin hafıza ayarlarını bu state için ezer (`mode`, `key`, `storage`, `maxMessages`, `retentionDays`, `resetOn`) — bkz. [Agent → Hafıza](./agent#hafıza-ve-oturum-devamı) |
| `tools` | object | Hayır | `tools.exclude`: bu state'te modelden gizlenecek tool adları |
| `policy` | object | Hayır | Bileşenin policy'sini **yalnızca daraltır**: bütçeler düşürülebilir, yükseltilemez; ortam tavanları her zaman geçerlidir. Ek olarak `maxEntries`: state'e kaç kez girildikten sonra `decision.onExhausted`'ın alınacağı — bkz. [Agent → Policy](./agent#policy) |

:::note[Şemada olup v0.0.107'de okunmayan alanlar]
`@burgan-tech/vnext-schema@0.0.62`, ileride gelecek özellikler için `agent.mode` (`single` / `sequential` / `concurrent` / `handoff`), `agent.agents`, `prompt.messages`, `prompt.context` ve `memory.compaction` alanlarını da tanır. Runtime v0.0.107 bu alanları **okumaz**; tanımlarsanız sessizce yok sayılırlar.
:::

### Prompt

| Alan | Tip | Açıklama |
|---|---|---|
| `template` | string | Satır içi şablon. Yer tutucular: `{{ data.* }}` (en güncel instance verisi), `{{ body.* }}` (transition payload'ı), `{{ instance.id }}`, `{{ instance.key }}`, `{{ state }}`. String değerler olduğu gibi, diğer değerler JSON olarak basılır |
| `location` + `code` | string | C# `IAgentPromptMapping` (`Task<string> Handler(ScriptContext context)`), ya da `location: "dynamicExpresso"` + `encoding: "NAT"` ile string döndüren bir Dynamic Expresso ifadesi |
| `encoding` | string | `code`'un kodlaması: `B64` (varsayılan) veya `NAT` |

`template` ile `code`'dan biri zorunludur. Kullanıcı verisini `<message>…</message>` gibi etiketlerle sarmak, modelin onu talimat değil veri olarak okumasına yardım eder. Dynamic Expresso değişkenleri (`data`, `input`, `instance`, `now`, `user`, `context`): [Deklaratif Mapping'ler](../declarative-mappings).

### `decision` alanları

| Alan | Tip | Zorunlu | Açıklama |
|---|---|---|---|
| `mode` | string | Hayır | Kararı kim verir: `model` (varsayılan), `script`, `rules` — bkz. [Karar modları](#karar-modları) |
| `fallback` | string | **Evet** | Koşu karar veremediğinde alınan otomatik transition: hata, zaman aşımı, bütçe aşımı, aday olmayan karar, bulkhead'de boş yer yok. State'in **kuralsız otomatik** bir transition'ı olmalı |
| `onExhausted` | string \| null | Hayır | `policy.maxEntries` aşıldığında alınan otomatik transition. Bu durumda provider **çağrılmaz** |
| `onApprovalRequest` | string \| null | Hayır | Bir tool insan onayı istediğinde alınacak transition. v0.0.107'de onay **uygulanmadı** |
| `exclude` | string[] | Hayır | Aday kümesinden çıkarılacak otomatik transition key'leri |
| `hints` | object | Hayır | Aday key'i → "ne zaman" metni. Transition `description`'ını ezer. Her key bir aday olmalı (publish kontrolü) |
| `hintsMapping` | object \| null | Hayır | "Ne zaman" metinlerini üreten C# `IAgentDecisionHintMapping`. Yalnızca C# (Dynamic Expresso desteklenmez) |
| `mapping` | object \| null | Koşullu | `mode: script` için **zorunlu**. C# `IAgentDecisionMapping`, ya da `location: "dynamicExpresso"` ile bir aday key'i döndüren ifade |

### Transition `description`

Transition'lardaki yeni `description` alanı (opsiyonel, string) transition'ın **ne zaman** geçerli olduğunu anlatır. AiAgent state'inde modelin aday için gördüğü metindir; hiçbir zaman kural olarak değerlendirilmez. Diğer state tiplerinde yalnızca belgeleme amaçlıdır.

## Adaylar ve karar

**Adaylar**, state'in **kendi kuralsız otomatik transition'larıdır** (`triggerType: 1`, `rule` yok), eksi:

- ayrılmış çıkışlar: `decision.fallback`, `decision.onApprovalRequest`, `decision.onExhausted`,
- `decision.exclude` içindeki key'ler.

Kurallı bir otomatik transition **hiçbir zaman aday değildir**; kendi kuralıyla değerlendirilmeye devam eder (karma mod). Shared transition'lar otomatik çalışmadığı için aday değildir.

Her aday için "ne zaman" metni şu sırayla bulunur, ilk bulunan kazanır:

1. `decision.hintsMapping` sonucu
2. `decision.hints[key]`
3. transition `description`
4. transition'ın ilk `label`'ı
5. transition `key`'i

Model yalnızca `{ key, when }` görür; hedef state'i **görmez**.

### Karar modları

| `mode` | Kim karar verir | Nasıl |
|---|---|---|
| `model` (varsayılan) | Model | Çıktı şemasına aday key'lerinden oluşan zorunlu bir `decision` enum'u ve bir `reason` alanı eklenir. En az **iki aday** gerekir (publish kontrolü) |
| `script` | `decision.mapping` | C# `IAgentDecisionMapping` ya da Dynamic Expresso ifadesi bir aday key'i döndürür. `null` = karar yok → `fallback` |
| `rules` | Transition'ların kuralları | Agent yalnızca veri üretir. Her aday kural taşımalıdır; yani ayrılmış çıkışlar dışında **kuralsız otomatik transition olamaz** (publish kontrolü). Kurallar agent çıktısını instance verisinden okur |

`script` modunda C# arayüzü:

```csharp
public class ScriptDecision : ScriptBase, IAgentDecisionMapping
{
    public Task<string?> Handler(AgentRunOutcome outcome, IReadOnlyList<AgentCandidate> candidates, ScriptContext context)
    {
        // outcome: Completed, Output, ModelDecision, Reason, FailureReason
        // candidates: Key, When, WhenSource (hintsMapping | hint | description | label | key)
        var data = context.Instance.Data as IDictionary<string, object>;
        return Task.FromResult(data?["pick"]?.ToString());
    }
}
```

`location: "dynamicExpresso"` (`encoding: "NAT"`) ile aynı karar satır içi bir ifadeyle de verilebilir; ifade bir aday key'i string olarak döndürür (`null` = fallback). Değişkenler: `data`, `input`, `instance`, `now`, `user`, `context` ve ek olarak `outcome` ile `candidates`. JSON değerlerini karşılaştırmak için `AsDouble()` / `AsInt32()` / `AsBoolean()` gerekir.

`rules` modunda bir kural, agent'ın yazdığı çıktıyı okur ([`CategoryRule.csx`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/src/CategoryRule.csx)):

```csharp
public class CategoryRule : ScriptBase, IConditionMapping
{
    public Task<bool> Handler(ScriptContext context)
    {
        var data = context.Instance.Data as IDictionary<string, object>;
        var triage = data?["triage"] as IDictionary<string, object>;
        return Task.FromResult(triage?["category"]?.ToString() == "question");
    }
}
```

### Fallback ne zaman alınır

`fallback` şu durumlarda alınır; runtime sessiz bir varsayılan **seçmez**:

- koşu hata verdi veya zaman aşımına uğradı,
- bir bütçe aşıldı (`maxIterations`, `maxToolCalls`, `maxTokens`),
- dönen karar bir aday değil (`script` modunda `null` dahil),
- bulkhead'de (`AiAgent:MaxConcurrentRuns`) boş yer yok,
- `rules` modunda hiçbir kural sağlanmadı (fallback en son değerlendirilir).

`policy.onProviderError: fault` tanımlıysa provider hatası (retry'lar tükendikten sonra) fallback yerine transition'ı **fault** eder ve kararı state'in [error boundary](/docs/how-to/error-handling)'si verir.

`policy.maxEntries` tanımlıysa ve state'e bu sayıdan fazla girildiyse provider çağrılmadan `decision.onExhausted` alınır (`$agent.status: BudgetExceeded`, `decisionSource: Exhausted`).

### Kararın transition'a ulaşması

`RunAgentStep` (pipeline sırası 65) sonraki transition'ı kendisi istemez; kararı hop bağlamına bırakır ve otomatik transition adımı (sıra 80) kazananı seçer. AiAgent state'inde değerlendirme sırası: kurallı transition'lar ve adaylar her zamanki sırada, **ayrılmış çıkışlar en son**.

| Hop içindeki karar | Kuralsız aday | Ayrılmış çıkış |
|---|---|---|
| Yok (ör. `updateData`) | Sağlanmaz | Sağlanmaz |
| `model` / `script` | Yalnızca seçildiyse sağlanır | Yalnızca seçildiyse sağlanır |
| `rules`, tamamlanmış koşu | (yoktur) | Fallback sağlanır, en son değerlendirilir |

- Başarısız bir koşunun kararı bir ayrılmış çıkışsa o çıkış **tek başına** alınır; agent'ın hiç üretmediği veri üzerinde kural değerlendirilmez.
- **Hop'ta karar yoksa agent'ın karar verdiği hiçbir şey ateşlenmez.** `updateData` agent'ı çalıştırmaz; bu yüzden onun Auto adımı fallback'i de almaz.
- AiAgent state'inde `triggerKind: 10` (varsayılan otomatik transition) yalnızca `fallback` olabilir; aksi halde agent çalışmadığı her durumda ateşlenirdi.
- `rules` modunda kazanan transition aynı iş biriminde koşunun karar satırına geri yazılır ([`agent-runs`](./agent-runs)'ta görünür); `$agent.decision` ise `""` kalır, çünkü kazanan yazımdan sonra seçilir.

## Publish doğrulaması

Workflow publish edilirken AiAgent state'leri şu kurallarla doğrulanır (agent bileşeninin kendi kuralları için bkz. [Agent → Publish doğrulaması](./agent#publish-doğrulaması)):

| Kural | Hata ne zaman |
|---|---|
| `agent`, `prompt` (`template` veya mapping), `output.path` (`$.` ile), `decision`, `decision.fallback` zorunlu | Eksikse |
| Her ayrılmış çıkış (`fallback`, `onExhausted`, `onApprovalRequest`) state'in kuralsız otomatik transition'ı olmalı | Kurallıysa, otomatik değilse veya yoksa |
| `mode: model` en az iki aday ister | Adaylar < 2 ise (tek aday varsa `rules` kullanın) |
| `mode: rules` aday kabul etmez | Ayrılmış çıkışlar dışında kuralsız otomatik transition varsa (her birine kural verin ya da `exclude` edin) |
| `mode: script` `decision.mapping` ister | Eksikse |
| `hints` key'leri aday olmalı | Aday olmayan bir key varsa |
| `triggerKind: 10` yalnızca fallback olabilir | Başka bir transition ise |
| `subType` yalnızca `0` (None) veya `5` (Busy) olabilir | Başka bir alt tip verilirse |
| AiAgent state'i `subFlow` taşıyamaz; `agent` bloğu yalnızca `stateType: 6`'da | Tersi durumda |

## Enum tabloları

### `decision.mode`

| Değer | Anlamı |
|---|---|
| `model` | Model adaylar arasından seçer (varsayılan) |
| `script` | `decision.mapping` seçer (C# `IAgentDecisionMapping` veya Dynamic Expresso) |
| `rules` | Transition'ların kuralları agent çıktısı üzerinden seçer |

### `$agent.status` (koşu durumu)

| Değer | Anlamı |
|---|---|
| `Completed` | Model son cevabı verdi |
| `Failed` | Koşu hata verdi (provider hatası, geçersiz çıktı…) |
| `Timeout` | `timeoutSeconds` doldu |
| `BudgetExceeded` | Bir bütçe ya da `maxEntries` aşıldı |
| `ApprovalRequested` | Bir tool onay istedi (v0.0.107'de oluşmaz) |
| `Running` | Koşu sürüyor (yalnızca journal satırında görülür) |

### `$agent.decisionSource`

| Değer | Anlamı |
|---|---|
| `Model` | Model seçti |
| `Script` | Karar script'i seçti |
| `Rules` | Bir transition kuralı seçti |
| `Fallback` | Koşu karar veremedi, `fallback` alındı |
| `Exhausted` | `maxEntries` aşıldı, `onExhausted` alındı |
| `ApprovalRequest` | Onay istendi, `onApprovalRequest` alındı (v0.0.107'de oluşmaz) |

## `$agent` özeti

Her koşu `output.path` altına yapılandırılmış çıktıyı ve `$agent` özetini yazar:

| Alan | Tip | Açıklama |
|---|---|---|
| `runId` | string (GUID) | Koşu kimliği — [`agent-runs?runId=`](./agent-runs) ile ayrıntı |
| `status` | string | Koşu durumu (yukarıdaki enum) |
| `decision` | string | Seçilen transition key'i; `rules` modunda `""` |
| `decisionSource` | string | Kararın kaynağı (yukarıdaki enum) |
| `reason` | string | Modelin `reason`'ı ya da fallback nedeni |
| `stopReason` | string | Koşunun bitiş nedeni (hata nedeni veya modelin finish reason'ı) |
| `iterations` | integer | Model tur sayısı |
| `attempts` | integer | Provider çağrı denemesi (retry dahil) |
| `toolCalls` | array | `[{ name, ok, durationMs }]` |
| `usage` | object | `{ promptTokens, completionTokens, totalTokens }` |
| `session` | object | `{ scope, resumed }` — `scope`: `none`, `instance` (`state`/`flow` hafızası) veya `key` |

Her koşu `$agent`'ın **her alanını** null olmayan bir değerle yeniden yazar (`""`, `[]`, `session.scope: "none"`), çünkü instance verisinde `null` saklı bir key'i temizlemez. Çıktı üretmeyen bir koşu (failed, fallback, exhausted) ise önceki koşunun **çıktı** alanlarını yerinde bırakır; hangi koşuya ait olduklarını `$agent.runId` ve `$agent.status` söyler.

## Örnekler

- [`ai-agent-lab.json`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/ai-agent-lab.json) — `mode: model`, `memory: flow`, `maxEntries` + `onExhausted`, `hints` ve `description`
- [`ai-agent-lab-script.json`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/ai-agent-lab-script.json) — `mode: script`, `tools.exclude`, [`ScriptDecision.csx`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/src/ScriptDecision.csx)
- [`ai-agent-lab-rules.json`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/ai-agent-lab-rules.json) — `mode: rules`, [`CategoryRule.csx`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/src/CategoryRule.csx), [`NeverRule.csx`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/src/NeverRule.csx)

## İlgili

- [AI Agent Genel Bakış](/docs/components/ai-agent)
- [Agent Bileşeni (`sys-agents`)](./agent)
- [`agent-runs` ve `dry-run`](./agent-runs)
- [Workflow → Transition Alanları](../workflow#transition-alanları)
- [Otomatik Transition Sırası](../workflow#otomatik-transition-sırası)
- [AI Agent Yapılandırması](/docs/configuration/ai-agent)
