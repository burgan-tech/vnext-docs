---
id: agent
title: Agent Bileşeni (sys-agents)
sidebar_label: Agent Bileşeni
description: Yeniden kullanılabilir AI agent tanımı — provider profili, talimatlar, tool'lar (task, script, MCP), hafıza, çıktı şeması, policy ve denetim (experimental, v0.0.107)
---

# Agent Bileşeni (`sys-agents`)

:::warning[Experimental — v0.0.107]
`sys-agents` bileşeni deneysel bir özelliktir; sözleşmesi sonraki sürümlerde değişebilir. Şema: `agent-definition.schema.json`, `@burgan-tech/vnext-schema@0.0.62` ile geldi.
:::

Agent bileşeni, bir veya birden çok [AiAgent state](./state)'inin çalıştırdığı **yeniden kullanılabilir agent tanımıdır**: hangi provider profiliyle konuşulacağı, sistem talimatları, modelin çağırabileceği tool'lar, konuşma hafızası, yapılandırılmış çıktının şeması, bütçeler (policy) ve denetim ayarları. Domain'de `sys-agents` flow'unun bir kaydı olarak saklanır; vnext-example'da `core/Agents/` klasöründedir.

Bileşen **hiçbir zaman endpoint, model adı veya anahtar taşımaz.** `provider`, ortamda yapılandırılmış bir profilin adıdır (`AiAgent:Providers:{ad}`); aynı bileşen test ortamında `local`, üretimde kurumsal LLM profiliyle çalışabilir — bkz. [AI Agent Yapılandırması](/docs/configuration/ai-agent).

## JSON örneği

```json
{
  "key": "triage-agent",
  "flow": "sys-agents",
  "flowVersion": "1.0.0",
  "domain": "core",
  "version": "1.0.0",
  "tags": ["triage"],
  "attributes": {
    "provider": "bank-llm",
    "instructions": { "text": "You classify customer messages." },
    "model": { "temperature": 0, "maxOutputTokens": 1024 },
    "tools": [
      {
        "kind": 1,
        "name": "get_customer",
        "description": "Customer by id.",
        "parameters": {
          "type": "object",
          "properties": { "customerId": { "type": "string" } },
          "required": ["customerId"]
        },
        "binding": {
          "task": { "key": "get-customer", "domain": "core", "flow": "sys-tasks", "version": "1.0.0" },
          "mapping": { "location": "./src/GetCustomerTool.csx", "code": "<base64>" }
        }
      },
      {
        "kind": 2,
        "name": "days_since",
        "description": "Days since an ISO date.",
        "parameters": {
          "type": "object",
          "properties": { "date": { "type": "string" } },
          "required": ["date"]
        },
        "binding": {
          "code": { "location": "dynamicExpresso", "encoding": "NAT", "code": "(now - DateTime.Parse(args.date)).TotalDays" }
        }
      },
      {
        "kind": 3,
        "binding": {
          "task": { "key": "crm-mcp", "domain": "core", "flow": "sys-tasks", "version": "1.0.0" },
          "allow": ["search_customer"],
          "prefix": "crm_"
        }
      }
    ],
    "memory": { "mode": "state", "storage": "local", "maxMessages": 40, "retentionDays": 30 },
    "output": {
      "schema": {
        "type": "object",
        "properties": { "category": { "type": "string" } },
        "required": ["category"]
      }
    },
    "policy": {
      "maxIterations": 6,
      "maxToolCalls": 10,
      "maxTokens": 30000,
      "timeoutSeconds": 60,
      "retry": { "maxAttempts": 2, "backoffMs": 500, "on": ["429", "5xx", "timeout"] },
      "onProviderError": "fallback"
    },
    "audit": { "transcript": "none", "persistToolResults": true }
  }
}
```

## Alan referansı

### Üst düzey alanlar

| Alan | Tip | Zorunlu | Açıklama |
|---|---|---|---|
| `key` | string | **Evet** | Agent key'i (`^[a-z0-9-]+$`) |
| `version` | string | **Evet** | `Major.Minor.Patch` |
| `domain` | string | **Evet** | Domain |
| `flow` | string | **Evet** | Her zaman `sys-agents` |
| `flowVersion` | string | **Evet** | Flow sürümü |
| `tags` | string[] | **Evet** | En az bir etiket |
| `attributes` | object | **Evet** | Agent tanımı (aşağıda) |

### `attributes`

| Alan | Tip | Zorunlu | Açıklama |
|---|---|---|---|
| `provider` | string | **Evet** | Provider profil adı (`AiAgent:Providers:{ad}`). Endpoint veya anahtar değildir |
| `instructions` | object | **Evet** | Sistem prompt'u: `text` (satır içi) ya da CLI'ın paketleme sırasında gömdüğü dosya (`location` + `code`, `encoding`: `B64` varsayılan / `NAT`). Instance verisi üzerinde şablon **değildir** |
| `output` | object | **Evet** | `output.schema`: üretilen nesnenin JSON şeması; kökü `"type": "object"` olmalı |
| `policy` | object | **Evet** | Bütçeler ve retry — bkz. [Policy](#policy) |
| `runtime` | string | Hayır | Agent runtime'ı; tek değer `maf` (Microsoft Agent Framework, varsayılan) |
| `model` | object | Hayır | Provider'a giden örnekleme ayarları: `temperature`, `maxOutputTokens` (model çağrısı başına), `topP` |
| `tools` | array | Hayır | Satır içi tool tanımları — bkz. [Tool'lar](#toollar) |
| `memory` | object | Hayır | Varsayılan konuşma hafızası; state ezebilir — bkz. [Hafıza ve oturum devamı](#hafıza-ve-oturum-devamı) |
| `audit` | object | Hayır | Koşu journal'ının ne sakladığı: `transcript` (`none` / `summary` / `full`), `persistToolResults` (bool), `redact` (saklamadan önce maskelenen JSON yolları) |

`output.schema` modele yapılandırılmış çıktı sözleşmesi olarak gider. `decision.mode: model` olan bir state'te runtime bu şemaya aday key'lerinden oluşan zorunlu bir `decision` enum'u ve bir `reason` alanı ekler; bunları şemaya kendiniz yazmayın.

## Tool'lar

Her tool satır içi tanımlanır. Model tool'u `name` ve `description`'a göre seçer, argümanları `parameters` şemasına göre üretir.

| Alan | Tip | Zorunlu | Açıklama |
|---|---|---|---|
| `kind` | integer | **Evet** | `1` task, `2` script, `3` MCP — bkz. [`kind` enum](#tool-kind) |
| `name` | string | kind 1, 2 | Modelin gördüğü ad, `^[a-zA-Z0-9_-]{1,64}$`; agent içinde benzersiz. kind 3'te kullanılmaz |
| `description` | string | kind 1, 2 | Tool'un ne yaptığı; model tool'u buna göre seçer |
| `parameters` | object | kind 1, 2 | Argümanların JSON şeması; kökü `"type": "object"` |
| `binding` | object | **Evet** | Model tool'u çağırınca ne çalışacağı — `kind`'a göre değişir (aşağıda) |
| `roles` | string[] | Hayır | Tool'u görebilecek çağıran rolleri; boşsa herkes |
| `timeoutSeconds` | integer | Hayır | Tool başına timeout |
| `resultMaxChars` | integer | Hayır | Modelin alacağı sonuç karakter sayısı |
| `requiresApproval` | boolean | Hayır | İnsan onayı. v0.0.107'de **uygulanmadı**; `true` publish'te reddedilir |

### `binding` alanları

| Alan | kind | Açıklama |
|---|---|---|
| `task` | 1, 3 | kind 1: çalışacak `sys-tasks` bileşeni. kind 3: bir [Mcp task](../tasks/mcp) (type `24`) |
| `mapping` | 1 | Opsiyonel C# `IMapping`; yoksa argümanlar task gövdesi olur. `input` / `output` ile birlikte kullanılamaz |
| `input` / `output` | 1 | Deklaratif bloklar (task binding'iyle aynı şekil) — bkz. [Deklaratif Mapping'ler](../declarative-mappings). `mapping` ile birlikte kullanılamaz |
| `code` | 2 | Script: `location: "dynamicExpresso"` + `encoding: "NAT"` ifadesi ya da bir C# `IToolHandler` |
| `allow` | 3 | Modele açılacak sunucu tool adları (en az bir). Varsayılan olarak **hiçbir** sunucu tool'u açılmaz |
| `prefix` | 3 | Her sunucu tool adının önüne eklenen önek (`^[a-zA-Z0-9_-]*$`) |
| `discoveryCacheMinutes` | 3 | Sunucunun tool listesinin ne kadar süre yeniden kullanılacağı (varsayılan `10`) |

### Tool türleri nasıl çalışır

**kind 1 — task.** Bir `sys-tasks` bileşeni task motoru üzerinden, kendi DI scope'unda ve script bağlamının paralel bir dalında çalışır. Tool **instance verisine yazmaz**. Argümanlar dal gövdesi olur; `binding.mapping` veya `binding.input` / `binding.output` bunları yeniden şekillendirir. Her çağrı task journal'ına (`InstanceTasks`) bir satır yazar; bu satır [`tasks`](/docs/components/functions/built-in#tasks-fonksiyonu) fonksiyonunda görünür. FanOut task'ı tool olamaz. Bir alt akışı başlatmak için `sync: true` SubProcess task'ı kullanın.

**kind 2 — script.** Dynamic Expresso ifadesi `args` (modelin argümanları), `data` (en güncel instance verisi, salt okunur) ve `now` değişkenlerini görür. C# alternatifi:

```csharp
public class DaysSinceTool : ScriptBase, IToolHandler
{
    public Task<object?> Handler(JsonElement args, ScriptContext context)
    {
        var date = DateTime.Parse(args.GetProperty("date").GetString()!);
        return Task.FromResult<object?>(new { days = (DateTime.UtcNow - date).TotalDays });
    }
}
```

Dönüş değeri JSON'a serileştirilip modele verilir; handler instance verisine yazmamalıdır.

**kind 3 — MCP.** Runtime, bağlı [Mcp task](../tasks/mcp)'ının sunucusundaki tool'ları listeler (`discoveryCacheMinutes` süresince önbellekte) ve çağrıları task motoru üzerinden yapar. Yalnızca `allow` içindeki adlar `prefix` ile modele açılır. Önek sonrası ad çakışmaları atlanır ve loglanır (`30010`). Bu kullanımda runtime Mcp task'ın `operation`'ını `listTools` / `callTool` ile ezer.

## Hafıza ve oturum devamı

`memory` bir AiAgent state'inin konuşmayı girişler arasında sürdürüp sürdürmeyeceğini belirler. State'teki `agent.memory` bileşenin ayarlarını ezer.

| Alan | Tip | Açıklama |
|---|---|---|
| `mode` | string | Kapsam — bkz. [`memory.mode` enum](#memorymode) |
| `key` | string | Anahtar şablonu; `mode: key` ile **zorunlu**, diğer modlarda kullanılamaz |
| `storage` | string | `local`: mesajları runtime saklar. `provider`: konuşmayı provider saklar, yalnızca konuşma id'si tutulur (profilin `SupportsServiceSessions` desteği gerekir) |
| `maxMessages` | integer | Saklanan mesaj sayısı; en eskiler kırpılır (asla bir tool sonucuyla başlamaz) |
| `retentionDays` | integer | Son yazımdan sonra oturumun saklandığı gün |
| `resetOn` | string[] | Oturumu sıfırlayan olaylar: `agentVersionChange` (varsayılan), `instructionsChange` |

- Bir oturum, agent sürümü (varsayılan) veya talimatlar değiştiğinde sıfırlanır (log `30007`).
- `state` ve `flow` oturumları instance'a bağlıdır; instance silinince kaskadla silinir. `key` oturumları instance'lar arasında paylaşılır ve süreleri dolana kadar kalır.
- Yerel mesaj listesi sıkıştırılır ve her yazımda yeni bir rastgele anahtarla AES-256-GCM ile şifrelenir. Satırı silmek içeriği ve anahtarını birlikte yok eder.
- `key` oturumuna eşzamanlı iki yazıcı varsa eski sürümü okuyan kaybeder (log `30008`).
- Süresi dolan oturumlar arka planda temizlenir (`AiAgent:SessionSweepIntervalMinutes`).

Oturumun devam edip etmediği `$agent.session` içinde görülür: `{ "scope": "instance", "resumed": true }`. vnext-example `ai-agent-lab` akışında `memory.mode: flow` olan state'e ikinci girişte `resumed: true` olur.

## Policy

Bileşen policy'si bütçeleri belirler; state `agent.policy` ile bunları **yalnızca daraltabilir**. Tüm değerler ayrıca ortam tavanlarıyla sınırlıdır (`AiAgent:MaxRunSeconds`, `MaxIterations`, `MaxToolCalls`, `MaxTokens`) — tavanı aşan bir değer publish hatasıdır.

| Alan | Tip | Açıklama |
|---|---|---|
| `maxIterations` | integer ≥ 1 | Model tur sayısı |
| `maxToolCalls` | integer ≥ 0 | Tool çağrısı sayısı (`0` tool'ları kapatır) |
| `maxTokens` | integer ≥ 1 | Toplam token |
| `timeoutSeconds` | integer ≥ 1 | Koşunun tamamı için timeout |
| `toolTimeoutSeconds` | integer ≥ 1 | Tool başına timeout |
| `resultMaxChars` | integer ≥ 1 | Modelin alacağı tool sonucu karakter sayısı |
| `maxEntries` | integer ≥ 1 | State'e kaç girişten sonra `decision.onExhausted`'ın alınacağı (genelde state policy'sinde tanımlanır) |
| `retry` | object | Bir koşu içinde provider çağrısı retry'ı: `maxAttempts` (1–5, ilk deneme dahil), `backoffMs`, `on` (`429`, `5xx`, `timeout`) |
| `onProviderError` | string | Retry'lar tükenince: `fallback` (`decision.fallback`'i al) veya `fault` (transition'ı fault et; karar error boundary'nin) |

Bir bütçe aşıldığında koşu `BudgetExceeded`, timeout dolduğunda `Timeout` durumuyla biter ve state `decision.fallback`'i alır.

## Publish doğrulaması

| Kural |
|---|
| `provider` ve `instructions` zorunlu; `runtime` yalnızca `maf` |
| `output.schema` ve her tool'un `parameters`'ı `"type": "object"` olmalı |
| Tool adları `^[a-zA-Z0-9_-]{1,64}$` ve agent içinde benzersiz (kind 3 için önek sonrası ad) |
| kind 1 `binding.task` ister; `binding.mapping` ile `binding.input`/`output` birlikte olamaz |
| kind 2 `binding.code` ister; kod çözülebilir olmalı |
| kind 3 `binding.task` ve boş olmayan `binding.allow` ister |
| Policy değerleri pozitif ve ortam tavanları içinde; `retry.maxAttempts` 1–5 |
| `memory.mode: key` → `memory.key` zorunlu; diğer modlarda `key` yasak |
| `requiresApproval: true` reddedilir (onay henüz yok) |

Task referansları publish'te çözülmez; çözülemeyen bir task tool çağrısını başarısız yapar.

## Enum tabloları

### Tool `kind`

| Değer | Ad | Çalışan |
|---|---|---|
| `1` | Task | Mevcut bir `sys-tasks` bileşeni, task motoru üzerinden |
| `2` | Script | Dynamic Expresso ifadesi veya C# `IToolHandler` |
| `3` | MCP | Bir Mcp task'ın (type `24`) açtığı sunucu tool'ları |

### `memory.mode`

| Değer | Kapsam |
|---|---|
| `none` | Her giriş temiz başlar; oturum satırı yok |
| `state` | Instance + state başına |
| `flow` | Instance başına; flow'un tüm agent state'leri paylaşır |
| `key` | Instance'lar arası; işlenmiş `memory.key` şablonuna göre |

### `memory.storage`

| Değer | Anlamı |
|---|---|
| `local` | Runtime mesajları şifreli saklar (varsayılan) |
| `provider` | Provider konuşmayı saklar; yalnızca id tutulur |

### `audit.transcript`

| Değer | Anlamı |
|---|---|
| `none` | Transcript tutulmaz |
| `summary` | Son cevap ve tool çağrısı özetleri |
| `full` | Her mesaj |

### `policy.onProviderError`

| Değer | Anlamı |
|---|---|
| `fallback` | `decision.fallback` alınır |
| `fault` | Transition fault olur; error boundary karar verir |

## Örnekler

- [`ai-triage-agent.json`](https://github.com/burgan-tech/vnext-example/blob/master/core/Agents/ai-agent-lab/ai-triage-agent.json) — `local` provider, kind 2 (`bump`) ve kind 1 (`lab_script`) tool'ları, `memory: none`, çıktı şeması

## İlgili

- [AI Agent Genel Bakış](/docs/components/ai-agent)
- [AiAgent State](./state)
- [Mcp Task](../tasks/mcp)
- [`agent-runs` ve `dry-run`](./agent-runs)
- [AI Agent Yapılandırması](/docs/configuration/ai-agent)
- [Deklaratif Mapping'ler](../declarative-mappings)
