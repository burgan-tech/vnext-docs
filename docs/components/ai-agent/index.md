---
id: index
title: AI Agent Genel Bakış
sidebar_label: Genel Bakış
description: AiAgent state, sys-agents bileşeni ve Mcp task ile bir workflow adımını yapay zeka agent'ına yaptırma — kavramlar ve uçtan uca örnek (experimental, v0.0.107)
---

# AI Agent Genel Bakış

:::warning[Experimental — v0.0.107]
AI Agent özellikleri (AiAgent state, `sys-agents` bileşeni, Mcp task, `agent-runs` fonksiyonu ve agent `dry-run` ucu) v0.0.107 ile **deneysel** olarak geldi. Sözleşmeler sonraki sürümlerde değişebilir; üretim akışlarında kullanmadan önce sürüm notlarını izleyin. Şema desteği `@burgan-tech/vnext-schema@0.0.62` ile geldi.
:::

Bir **AiAgent state'i** (`stateType: 6`), instance state'e girdiğinde bir yapay zeka agent'ı çalıştırır. Agent tool çağırabilir, yapılandırılmış (JSON şemalı) bir çıktı üretir ve bu çıktıyı instance verisine yazar. Ardından state'in **otomatik transition'larından biri** seçilir: seçimi model, bir script ya da transition'ların kendi kuralları yapar. Agent çalışırken instance, bir `onEntry` task'ı çalışıyormuş gibi **Busy**'dir; istemci döngüsü değişmez.

AI Agent dört parçadan oluşur:

| Parça | Nerede | Ne işe yarar | Referans |
|---|---|---|---|
| `sys-agents` bileşeni | `Agents/` klasörü, flow `sys-agents` | Yeniden kullanılabilir agent: provider profili, talimatlar, tool'lar, hafıza, çıktı şeması, bütçe (policy), denetim | [Agent Bileşeni (`sys-agents`)](./agent) |
| State'in `agent` bloğu | Workflow, `stateType: 6` state | Hangi agent'ın çalışacağı, prompt, çıktının yazılacağı yol, karar | [AiAgent State](./state) |
| Transition `description` | Workflow, transition | Modelin gördüğü "ne zaman" metni; kural olarak değerlendirilmez | [AiAgent State → Adaylar](./state#adaylar-ve-karar) |
| Mcp task (type `24`) | `Tasks/`, flow `sys-tasks` | Uzak bir MCP sunucusunun tek bir operasyonunu çağırır; agent'ın `kind: 3` tool'unun bağlamasıdır | [Mcp Task](../tasks/mcp) |

Okuma ve deneme uçları: [`agent-runs` fonksiyonu ve `dry-run`](./agent-runs). Ortam yapılandırması (provider profilleri, MCP host allow-list, tavanlar): [AI Agent Yapılandırması](/docs/configuration/ai-agent).

## Ne zaman kullanılır

- Serbest metni sınıflandırıp akışı dallandırmak (şikâyet / soru / dolandırıcılık bildirimi…).
- Bir karar vermeden önce birkaç servisi (task'lar, MCP sunucuları) çağırıp sonucu özetlemek.
- Bir insan adımından önce taslak (cevap metni, özet) üretmek.

Kararın deterministik olması gereken yerlerde agent yalnızca **veri üretsin**, kararı transition kuralları versin (`decision.mode: rules`). Kararın her zaman güvenli bir çıkışı vardır: `decision.fallback`. Runtime sessizce varsayılan bir yol seçmez.

## Yaşam döngüsü

```mermaid
sequenceDiagram
    participant C as İstemci
    participant R as Runtime (Orchestration)
    participant P as Provider (LLM)
    participant T as Tool'lar (task / script / MCP)
    C->>R: Transition (ör. start)
    R-->>C: 200 — instance Busy
    R->>R: AiAgent state'ine giriş, giriş sayısı kontrolü (maxEntries)
    R->>P: instructions + prompt + çıktı şeması (+ decision enum)
    P->>R: tool çağrısı
    R->>T: tool'u çalıştır (instance verisine yazmaz)
    T-->>R: sonuç
    R->>P: tool sonucu
    P-->>R: yapılandırılmış çıktı (+ decision, reason)
    R->>R: çıktı + $agent özeti → instance data (output.path)
    R->>R: Auto adımı: seçilen aday / kural / fallback
    C->>R: GET …/functions/state (poll)
    R-->>C: yeni state, status A
```

1. Instance AiAgent state'ine girer; pipeline'daki `RunAgentStep` (sıra 65) agent'ı çalıştırır. Bu sırada instance **Busy**'dir.
2. Agent, policy bütçeleri (`maxIterations`, `maxToolCalls`, `maxTokens`, `timeoutSeconds`) içinde modelle konuşur ve tool çağırır. Tool'lar instance verisine **yazmaz**.
3. Yapılandırılmış çıktı ve `$agent` çalışma özeti `agent.output.path` altına tek bir instance-data yazımıyla eklenir.
4. Otomatik transition adımı (sıra 80) kararı uygular: modelin/script'in seçtiği aday, `rules` modunda kuralı sağlanan transition ya da `fallback`.
5. İstemci State Function'ı poll ederek yeni state'i görür. Sonucu instance verisindeki `$agent` özetinden okur.

## Uçtan uca örnek: `ai-agent-lab`

Aşağıdaki örnek [vnext-example `ai-agent-lab`](https://github.com/burgan-tech/vnext-example/tree/master/core/Workflows/ai-agent-lab) akışlarının sadeleştirilmiş halidir. Bir müşteri mesajını sınıflandırır ve `is-question` / `is-fraud` adaylarından birini seçer.

### 1. Agent bileşeni

`core/Agents/ai-agent-lab/ai-triage-agent.json` ([kaynak](https://github.com/burgan-tech/vnext-example/blob/master/core/Agents/ai-agent-lab/ai-triage-agent.json)):

```json
{
  "key": "ai-triage-agent",
  "flow": "sys-agents",
  "flowVersion": "1.0.0",
  "domain": "core",
  "version": "1.0.0",
  "tags": ["ai-agent-lab"],
  "attributes": {
    "provider": "local",
    "instructions": { "text": "You classify customer messages." },
    "model": { "temperature": 0, "maxOutputTokens": 512 },
    "tools": [
      {
        "kind": 2,
        "name": "bump",
        "description": "Adds one to count.",
        "parameters": {
          "type": "object",
          "properties": { "count": { "type": "integer", "default": 41 } },
          "required": ["count"]
        },
        "binding": { "code": { "location": "dynamicExpresso", "encoding": "NAT", "code": "args.count + 1" } }
      },
      {
        "kind": 1,
        "name": "lab_script",
        "description": "Runs the lab script task.",
        "parameters": {
          "type": "object",
          "properties": { "note": { "type": "string", "default": "from-agent" } },
          "required": ["note"]
        },
        "binding": { "task": { "key": "sched-script-task", "domain": "core", "flow": "sys-tasks", "version": "1.0.0" } }
      }
    ],
    "memory": { "mode": "none" },
    "output": {
      "schema": {
        "type": "object",
        "properties": {
          "category": { "type": "string", "enum": ["question", "fraud", "other"] },
          "summary": { "type": "string" }
        },
        "required": ["category"]
      }
    },
    "policy": { "maxIterations": 4, "maxToolCalls": 4, "timeoutSeconds": 30 },
    "audit": { "transcript": "none", "persistToolResults": true }
  }
}
```

`provider: "local"` ağa çıkmayan deterministik test sağlayıcısıdır (bkz. [`local` provider](/docs/configuration/ai-agent#local-provider)). Gerçek bir ortamda `provider`, ortamda tanımlı bir profil adıdır (ör. `bank-llm`); bileşen hiçbir zaman endpoint, model adı veya anahtar taşımaz.

### 2. AiAgent state'i ve adaylar

`core/Workflows/ai-agent-lab/ai-agent-lab.json` ([kaynak](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/ai-agent-lab.json)) içindeki `classifying` state'i:

```json
{
  "key": "classifying",
  "stateType": 6,
  "subType": 5,
  "versionStrategy": "Major",
  "labels": [{ "language": "en-US", "label": "Classifying" }],
  "agent": {
    "agent": { "key": "ai-triage-agent", "domain": "core", "flow": "sys-agents", "version": "1.0.0" },
    "prompt": { "template": "<message>{{ data.message }}</message>" },
    "output": { "path": "$.triage" },
    "memory": { "mode": "flow", "maxMessages": 20, "retentionDays": 1 },
    "decision": {
      "mode": "model",
      "fallback": "classify-failed",
      "onExhausted": "too-many",
      "hints": { "is-question": "The customer asks for information." }
    },
    "policy": { "maxEntries": 2 }
  },
  "transitions": [
    { "key": "is-question", "target": "answered", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "en-US", "label": "Is a question" }] },
    { "key": "is-fraud", "target": "escalated", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "en-US", "label": "Is fraud" }],
      "description": "The customer reports fraud." },
    { "key": "classify-failed", "target": "failed", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "en-US", "label": "Classification failed" }] },
    { "key": "too-many", "target": "exhausted", "triggerType": 1, "versionStrategy": "Minor",
      "labels": [{ "language": "en-US", "label": "Entered too often" }] }
  ]
}
```

- Dört transition da **kuralsız otomatik** transition'dır (`triggerType: 1`, `rule` yok). Normal bir state'te bu publish hatası olurdu; AiAgent state'inde kuralsız otomatik transition **agent'ın karar verdiği** bir transition'dır.
- `classify-failed` (`fallback`) ve `too-many` (`onExhausted`) **ayrılmış çıkışlardır**; aday değildir.
- Adaylar: `is-question` ve `is-fraud`. Model yalnızca `{ key, when }` görür: `is-question` için `when` = hint metni, `is-fraud` için transition `description`'ı.
- `subType: 5` (Busy) state'in çalışırken meşgul olduğunu istemciye anlatır.

Aynı lab'ın diğer iki akışı diğer karar modlarını gösterir: [`ai-agent-lab-script.json`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/ai-agent-lab-script.json) (`mode: script`, [`ScriptDecision.csx`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/src/ScriptDecision.csx)) ve [`ai-agent-lab-rules.json`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/ai-agent-lab-rules.json) (`mode: rules`, [`CategoryRule.csx`](https://github.com/burgan-tech/vnext-example/blob/master/core/Workflows/ai-agent-lab/src/CategoryRule.csx)). Ayrıntılar: [Karar modları](./state#karar-modları).

### 3. Çalıştırma ve sonucu okuma

```http
POST /core/workflows/ai-agent-lab/instances/start
Content-Type: application/json

{ "key": "msg-001", "attributes": { "message": "How do I reset my card PIN?" } }
```

Agent çalışırken state `classifying`, durum `B` (Busy) görünür. İstemci her zamanki gibi State Function'ı poll eder; agent bitince instance `answered` state'inde `A` durumundadır. Instance verisi:

```json
{
  "message": "How do I reset my card PIN?",
  "triage": {
    "category": "question",
    "summary": "classified by the local provider",
    "$agent": {
      "runId": "0c8f3c2e-…",
      "status": "Completed",
      "decision": "is-question",
      "decisionSource": "Model",
      "reason": "…",
      "stopReason": "stop",
      "iterations": 2,
      "attempts": 1,
      "toolCalls": [
        { "name": "bump", "ok": true, "durationMs": 3 },
        { "name": "lab_script", "ok": true, "durationMs": 41 }
      ],
      "usage": { "promptTokens": 0, "completionTokens": 0, "totalTokens": 0 },
      "session": { "scope": "instance", "resumed": false }
    }
  }
}
```

Koşunun ayrıntısı (tool çağrıları, karar satırı) [`agent-runs`](./agent-runs) fonksiyonundan okunur:

```http
GET /core/workflows/ai-agent-lab/instances/msg-001/functions/agent-runs
```

Lab'ın uçtan uca testleri ve beklenen sonuçları: [AiAgentLab README](https://github.com/burgan-tech/vnext-example/blob/master/tests/Core.IntegrationTests/Tests/AiAgentLab/README.md).

## İstemci tarafı

- **İstemci döngüsü değişmez.** Agent bir `onEntry` task'ı gibi davranır: transition çağrısı döner, instance Busy'dir, istemci State Function'ı poll eder. Agent'a özel bir uç çağırmaya gerek yoktur.
- **Sonuç instance verisindedir.** `agent.output.path` altındaki çıktı alanları ve `$agent` özeti istemciye yöneliktir. `$agent.status`, `$agent.decision` ve `$agent.decisionSource` neden bu state'e gelindiğini söyler.
- **Eski çıktıya dikkat.** Çıktı üretmeyen bir koşu (fallback, exhausted) önceki koşunun çıktı alanlarını yerinde bırakır; `$agent` ise her koşuda tamamen yeniden yazılır. Çıktının hangi koşuya ait olduğunu `$agent.runId` ve `$agent.status` söyler.
- **Prompt'lar, tool argümanları/sonuçları ve oturumlar** hiçbir okuma ucundan servis edilmez.

## Bilinen sınırlar (v0.0.107)

- Tool onayı (`requiresApproval`, `decision.onApprovalRequest`) **uygulanmadı**; `requiresApproval: true` publish'te reddedilir.
- Şema 0.0.62'de bulunan çoklu agent modları (`agent.mode: sequential | concurrent | handoff`, `agent.agents`), `prompt.messages`, `prompt.context` ve `memory.compaction` runtime v0.0.107 tarafından **okunmaz**. Kullanmayın.
- Script'lerden önceki koşuları okumak (`ScriptContext.Agent`) yoktur; kurallar `$agent`'ı instance verisinden okur.
- Model, instance verisini saklandığı haliyle görür: `x-masking` prompt'a **uygulanmaz**. Kişisel veriyi prompt'a koymadan önce bunu değerlendirin.
- HTTP tool çağrılarına henüz `Idempotency-Key` header'ı eklenmez.
- Runtime ajan modülü yalnızca **Orchestration host**'ta yüklüdür. Modül olmayan bir host'ta her koşu fallback'e gider, her MCP çağrısı `503` döner.

## İlgili

- [AiAgent State](./state)
- [Agent Bileşeni (`sys-agents`)](./agent)
- [`agent-runs` ve `dry-run`](./agent-runs)
- [Mcp Task](../tasks/mcp)
- [AI Agent Yapılandırması](/docs/configuration/ai-agent)
- [Workflow → `stateType` enum](../workflow#statetype-enum-değerleri)
- [Dapr Conversation Task](../tasks/dapr-conversation) — tek seferlik, tool'suz LLM çağrısı için
