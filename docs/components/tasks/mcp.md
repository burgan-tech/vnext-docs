---
sidebar_position: 5
title: Mcp Task
description: Uzak bir MCP (Model Context Protocol) sunucusunun tek bir operasyonunu streamable HTTP üzerinden çağıran task (experimental, v0.0.107)
---

# Mcp Task (Type: `24`)

:::warning[Experimental — v0.0.107]
Mcp task deneysel bir özelliktir; sözleşmesi sonraki sürümlerde değişebilir. Şemaya `@burgan-tech/vnext-schema@0.0.62` ile girdi.
:::

Mcp task, uzak bir **MCP (Model Context Protocol) sunucusunun** tek bir operasyonunu streamable HTTP üzerinden çağırır. Çağrı **Orchestration host içinde** yapılır: Execution hop'u ve remote binding yoktur. Her çağrı kısa ömürlü bir MCP client açar ve kapatır.

İki şekilde kullanılır:

- **Tek başına** — `onEntry`, `onExit`, transition `onExecutionTasks` veya bir function içinde, diğer task'lar gibi.
- **Agent tool'u olarak** — bir [agent bileşeninin](../ai-agent/agent) `kind: 3` tool'unun `binding.task`'ı. Bu durumda runtime `operation`'ı ezer: sunucunun tool'larını `listTools` ile keşfeder, modelin seçtiğini `callTool` ile çağırır.

Task **hiçbir zaman kimlik bilgisi taşımaz**: `auth` ve her header değeri, çağrı anında çözülen bir secret'ı (`secretRef`) adlandırır. Endpoint host'u ortamın `Mcp:AllowedHosts` listesinde olmalıdır.

## JSON örneği

```json
{
  "key": "crm-mcp",
  "version": "1.0.0",
  "domain": "core",
  "flow": "sys-tasks",
  "flowVersion": "1.0.0",
  "tags": ["mcp", "crm"],
  "attributes": {
    "type": "24",
    "config": {
      "transport": "http",
      "endpoint": "https://crm-mcp.internal/mcp",
      "auth": { "header": "Authorization", "scheme": "Bearer", "secretRef": "vault/workflow-secret/CRM_MCP_TOKEN" },
      "headers": { "X-Tenant": { "secretRef": "CRM_TENANT" } },
      "operation": "callTool",
      "tool": "search_customer",
      "arguments": { "q": "x" },
      "timeoutSeconds": 20
    }
  }
}
```

## Konfigürasyon alanları

| Alan | Tip | Zorunlu | Varsayılan | Açıklama |
|---|---|---|---|---|
| `endpoint` | string (URI) | **Evet** | - | MCP sunucusunun mutlak `http(s)` URL'i. Host `Mcp:AllowedHosts` içinde olmalı (publish'te ve her çağrıda kontrol edilir) |
| `transport` | string | Hayır | `http` | MCP transport'u; yalnızca streamable HTTP (`http`) desteklenir |
| `auth` | object | Hayır | - | Bir secret'tan kurulan yetkilendirme header'ı: `{header}: {scheme} {secret}`. Alanlar: `header` (varsayılan `Authorization`), `scheme` (ör. `Bearer`, opsiyonel), `secretRef` (**zorunlu**) |
| `headers` | object | Hayır | - | Ek istek header'ları; her değer `{ "secretRef": "…" }`. Düz metin değer **publish hatasıdır** |
| `operation` | string | Hayır | `callTool` | Çalışacak MCP operasyonu — bkz. [`operation` enum](#operation) |
| `tool` | string | Koşullu | - | `callTool`: sunucu tool adı. Yoksa çağrı `400` ile başarısız olur |
| `uri` | string | Koşullu | - | `readResource`: kaynak URI'si (zorunlu) |
| `prompt` | string | Koşullu | - | `getPrompt`: prompt adı (zorunlu) |
| `arguments` | object | Hayır | - | Statik çağrı argümanları. Input mapping (`SetArguments`) veya agent bunları değiştirir |
| `timeoutSeconds` | integer | Hayır | `20` | Çağrı başına timeout, `1`–`120` |

Config kapalıdır (`additionalProperties: false`).

### `secretRef` biçimleri

| Biçim | Okunduğu yer |
|---|---|
| `store/bundle/key` (ör. `vault/workflow-secret/CRM_MCP_TOKEN`) | Dapr secret store (script secret cache'i) |
| Diğer her şey (ör. `CRM_TENANT`) | Yapılandırma; `/` → `:` eşlenir (Vault başlangıçta yüklenir) |

## Enum tabloları

### `operation`

| Değer | Ne yapar | Gerekli alan | Sonuç (`TaskInvocationResult.Data`) |
|---|---|---|---|
| `callTool` | Bir sunucu tool'unu çağırır | `tool` | Tool'un `structuredContent`'i; yoksa metin bloklarından `{ "text": … }`. Tool `isError` bildirirse task `422` ile başarısız olur |
| `listTools` | Sunucunun tool'larını listeler | - | `[{ name, description, inputSchema }]` |
| `readResource` | Bir kaynağı okur | `uri` | Protokol nesneleri |
| `listResources` | Kaynakları listeler | - | Protokol nesneleri dizisi |
| `getPrompt` | Bir prompt'u getirir | `prompt` | Protokol nesneleri |
| `listPrompts` | Prompt'ları listeler | - | Protokol nesneleri dizisi |

### `transport`

| Değer | Anlamı |
|---|---|
| `http` | MCP streamable HTTP (tek desteklenen transport) |

## Hatalar

| HTTP | Ne zaman |
|---|---|
| `400` | `callTool` için `tool` yok |
| `403` | Endpoint host'u `Mcp:AllowedHosts`'ta değil |
| `408` | `timeoutSeconds` doldu |
| `422` | Sunucu tool'u `isError` bildirdi |
| `500` | Secret çözülemedi |
| `502` | Transport hatası |
| `503` | MCP bu host'ta mevcut değil (ajan modülü yalnızca Orchestration host'ta yüklüdür) |

Başarısız çağrılar `30012` (`McpCallFailed`) ile loglanır. Task hatası diğer task'larda olduğu gibi [error boundary](/docs/how-to/error-handling) ile ele alınır.

## Mapping

Mcp task standart `IMapping` sözleşmesini kullanır. `InputHandler` argümanları değiştirebilir; `OutputHandler` sonucu `context.Body` üzerinden okur:

```csharp
public class SearchCustomerMapping : IMapping
{
    public Task<ScriptResponse> InputHandler(WorkflowTask task, ScriptContext context)
    {
        ((McpTask)task).SetArguments(new { q = context.Instance.Data.customerName });
        return Task.FromResult(new ScriptResponse());
    }

    public Task<ScriptResponse> OutputHandler(ScriptContext context) =>
        Task.FromResult(new ScriptResponse { Data = new { crm = context.Body?.data } });
}
```

Deklaratif `input` / `output` blokları da kullanılabilir — bkz. [Deklaratif Mapping'ler](../declarative-mappings).

## Yapılandırma

```json
"Mcp": { "AllowedHosts": ["crm-mcp.internal"] }
```

`*` her host'a izin verir; liste boşsa **hiçbir** host'a izin verilmez. Ayrıntı: [AI Agent Yapılandırması](/docs/configuration/ai-agent#mcp-host-allow-list).

## Örnekler

vnext-example `ai-agent-lab` henüz bir MCP sunucusu kullanmaz (lab deterministik `local` provider ile ağsız çalışır). Bir agent tool'u olarak kullanım: [Agent Bileşeni → JSON örneği](../ai-agent/agent#json-örneği) (`crm-mcp`, `allow`, `prefix`).

## İlgili

- [Agent Bileşeni (`sys-agents`)](../ai-agent/agent)
- [AiAgent State](../ai-agent/state)
- [AI Agent Yapılandırması](/docs/configuration/ai-agent)
- [Tasks Genel Bakış](/docs/components/tasks)
