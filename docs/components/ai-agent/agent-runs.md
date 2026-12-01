---
id: agent-runs
title: agent-runs ve dry-run
sidebar_label: agent-runs ve dry-run
description: Bir instance'ın agent koşularını okuyan agent-runs fonksiyonu ve bir agent bileşenini instance olmadan deneyen dry-run ucu (experimental, v0.0.107)
---

# `agent-runs` ve `dry-run`

:::warning[Experimental — v0.0.107]
Bu uçlar deneysel AI Agent özelliğinin parçasıdır; yanıt şekilleri sonraki sürümlerde değişebilir.
:::

İki uç vardır:

| Uç | Ne işe yarar |
|---|---|
| `GET /{domain}/workflows/{workflow}/instances/{instance}/functions/agent-runs` | Bir instance'ın agent koşularını ve kararlarını listeler; tek bir koşunun tool çağrılarını verir |
| `POST /{domain}/definitions/agents/{key}/dry-run` | Bir agent bileşenini örnek veriyle, instance olmadan bir kez çalıştırır |

## `agent-runs` fonksiyonu

Instance'ın agent koşularını **en yeniden eskiye** kararlarıyla birlikte döndürür. Yalnızca metadata servis eder: prompt'lar, çıktılar, tool argümanları ve sonuçları, transcript'ler ve oturumlar bu uçtan **hiçbir zaman** dönmez. İstemcinin sonuç için okuması gereken yer instance verisindeki [`$agent` özeti](./state#agent-özeti)dir; `agent-runs` izleme ve hata ayıklama içindir.

### Endpoint

```http
GET /{domain}/workflows/{workflow}/instances/{instance}/functions/agent-runs
GET /{domain}/workflows/{workflow}/instances/{instance}/functions/agent-runs?state=classifying&skip=0&take=20
GET /{domain}/workflows/{workflow}/instances/{instance}/functions/agent-runs?runId={runId}
```

### Parametreler

| Parametre | Konum | Tip | Zorunlu | Açıklama |
|---|---|---|---|---|
| `domain` | Path | string | Evet | Domain |
| `workflow` | Path | string | Evet | Workflow key |
| `instance` | Path | string | Evet | Instance id (GUID) veya key |
| `state` | Query | string | Hayır | Yalnızca bu state'in koşuları |
| `skip` | Query | integer | Hayır | Sayfa başlangıcı (varsayılan `0`) |
| `take` | Query | integer | Hayır | Sayfa boyutu, en fazla `100` (varsayılan `20`) |
| `runId` | Query | GUID | Hayır | Verilirse tek koşu ve tool çağrıları döner (`items` yerine `detail`) |

Fonksiyonun kendi rol kontrolü yoktur; bu açıdan [`tasks`](/docs/components/functions/built-in#tasks-fonksiyonu) fonksiyonu gibi davranır.

### Yanıt — liste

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

### Yanıt — tek koşu (`?runId=`)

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

### Alanlar

| Alan | Açıklama |
|---|---|
| `entryNo` | State'e kaçıncı giriş olduğu (`maxEntries` buna göre sayılır) |
| `status` | Koşu durumu: `Running`, `Completed`, `ApprovalRequested`, `Failed`, `Timeout`, `BudgetExceeded` |
| `failureReason` | Koşu tamamlanmadıysa nedeni |
| `sessionScopeKey` / `sessionResumed` | Hafıza oturumunun kapsam anahtarı ve devam edip etmediği |
| `selectedTransition` | Alınan transition. `rules` modunda kazanan transition buraya geri yazılır |
| `decisionSource` | `Model`, `Rules`, `Script`, `Fallback`, `Exhausted`, `ApprovalRequest` |
| `toolCalls[].kind` | `1` task, `2` script, `3` MCP |
| `toolCalls[].status` | `Completed`, `Failed`, `Timeout`, `Rejected`, `ApprovalPending`, `Approved`, `Denied`, `Skipped` |
| `toolCalls[].instanceTaskId` | v0.0.107'de her zaman `null`; kind 1/3 çağrısının task journal satırı `agent:{runId}:{tool}:{callId}` anahtarının hash'iyle ilişkilendirilir |

### Hatalar

| HTTP | Kod | Ne zaman |
|---|---|---|
| `400` | `Instance:100055` | `runId` bir GUID değil |
| `404` | `Instance:100054` | `runId` bu instance'ın bir koşusu değil |
| `404` | — | Instance bulunamadı |

## `dry-run` ucu

Bir agent bileşenini **instance olmadan** örnek veriyle bir kez çalıştırır: journal yok, oturum yok, instance verisi yazımı yok; **her tool sahte (stub) bir cevap döner**, böylece deneme yan etki üretmez. Talimatları, çıktı şemasını ve aday tarifini bir workflow'a bağlamadan denemek içindir.

Yalnızca `AiAgent:DryRun:Roles` içindeki rollere sahip çağıranlara açıktır; liste boşsa (varsayılan) uç kapalıdır — bkz. [AI Agent Yapılandırması](/docs/configuration/ai-agent).

### İstek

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

| Alan | Tip | Zorunlu | Açıklama |
|---|---|---|---|
| `version` | string | Hayır | Agent sürümü (query veya gövde); boşsa en güncel |
| `prompt` | string | **Evet** | Kullanıcı prompt'u; `{{ data.* }}` yer tutucuları `data` üzerinden işlenir |
| `data` | object | Hayır | Örnek instance verisi |
| `candidates` | array | Hayır | `{ key, when }` adayları. Verilirse `model` kararı denenir; boşsa karar olmadan (`rules` modundaki gibi) yalnızca çıktı üretilir |

### Yanıt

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

`decision` yalnızca dönen değer bir adaysa doludur. Bileşen geçersizse, provider profili tanımlı değilse veya çağıran yetkili değilse uç hata döner (`403` yetkisiz, `400` geçersiz bileşen).

## İlgili

- [AI Agent Genel Bakış](/docs/components/ai-agent)
- [AiAgent State → `$agent` özeti](./state#agent-özeti)
- [Agent Bileşeni (`sys-agents`)](./agent)
- [Function API'leri](/docs/components/functions/built-in)
- [AI Agent Yapılandırması](/docs/configuration/ai-agent)
