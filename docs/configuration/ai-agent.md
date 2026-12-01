---
sidebar_position: 8
title: AI Agent Yapılandırması
description: AiAgent state ve Mcp task için Orchestration host ayarları — provider profilleri, MCP host allow-list, maliyet ve gecikme tavanları, dry-run rolleri (experimental, v0.0.107)
---

# AI Agent Yapılandırması

:::warning[Experimental — v0.0.107]
AI Agent ve Mcp task deneysel özelliklerdir; aşağıdaki ayarlar sonraki sürümlerde değişebilir.
:::

AI Agent runtime'ı (`BBT.Workflow.Modules.Agents`: Microsoft Agent Framework, Microsoft.Extensions.AI, OpenAI SDK, ModelContextProtocol) **yalnızca Orchestration host**'ta yüklüdür. Bu sayfadaki `AiAgent` ve `Mcp` bölümleri Orchestration host'un yapılandırmasıdır. Modülün olmadığı bir host'ta her agent koşusu `decision.fallback`'i alır ve her MCP çağrısı `503` döner.

## Örnek

```json
{
  "AiAgent": {
    "Providers": {
      "bank-llm": {
        "Kind": "openai-compatible",
        "Endpoint": "https://llm.internal/v1",
        "Model": "qwen3-32b",
        "ApiKeySecretRef": "vault/workflow-secret/LLM_KEY",
        "StructuredOutput": "jsonSchema"
      },
      "local": { "Kind": "local", "Model": "local" }
    },
    "MaxRunSeconds": 120,
    "MaxIterations": 12,
    "MaxToolCalls": 20,
    "MaxTokens": 100000,
    "MaxConcurrentRuns": 32,
    "MaxSessionBytes": 262144,
    "MaxTranscriptBytes": 1048576,
    "SessionSweepIntervalMinutes": 60,
    "DryRun": { "Roles": [] }
  },
  "Mcp": { "AllowedHosts": ["crm-mcp.internal"] }
}
```

## Provider profilleri

Bir [agent bileşeni](/docs/components/ai-agent/agent) `provider: "bank-llm"` yazdığında runtime `AiAgent:Providers:bank-llm` profilini kullanır. Endpoint, model ve anahtar bileşende değil **profildedir**; böylece aynı bileşen ortamlar arasında değişmeden taşınır ve anahtar domain paketine hiç girmez.

| Anahtar | Açıklama |
|---|---|
| `Kind` | `openai-compatible` (OpenAI uyumlu bir chat completions endpoint'i) veya `local` (ağsız, deterministik test sağlayıcısı) |
| `Endpoint` | `openai-compatible` için taban URL (ör. `https://llm.internal/v1`) |
| `Model` | Provider'daki model adı |
| `ApiKeySecretRef` | API anahtarının secret referansı: `store/bundle/key` Dapr secret store'dan, diğer her şey yapılandırmadan (`/` → `:`) okunur |
| `StructuredOutput` | `jsonSchema`: yerel JSON-schema çıktı modu. `json`: JSON modu + şemanın talimatlara eklenmesi (yerel JSON-schema desteklemeyen endpoint'ler için) |
| `SupportsServiceSessions` | Profil provider tarafında konuşma saklamayı destekliyorsa `true`; `memory.storage: provider` bunu gerektirir |

OpenAI SDK'nın kendi retry'ları kapalıdır; retry'ı agent'ın `policy.retry`'ı yönetir.

### `local` provider

`Kind: local` ağa hiç çıkmaz ve tekrarlanabilir sonuç verir; entegrasyon testleri ve yerel geliştirme içindir (vnext-example `ai-agent-lab` bunu kullanır):

1. İlk turda modele sunulan **her tool'u bir kez** çağırır; argümanları tool'un `parameters` şemasından üretir.
2. Ardından cevabı çıktı şemasından kurar: her alan için `const` → `default` → ilk `enum` değeri → boş.

Bu yüzden `decision` enum'u her zaman **ilk adaya** çözülür ve bir `enum` alanı her zaman ilk değerini alır.

## Maliyet ve gecikme tavanları

Ortam tavanları, agent bileşenlerinin ve state'lerin `policy` değerleri için üst sınırdır. Tavanı aşan bir bileşen policy değeri **publish hatasıdır**.

| Anahtar | Örnek değer | Sınırladığı |
|---|---|---|
| `MaxRunSeconds` | `120` | `policy.timeoutSeconds` — bir koşunun toplam süresi |
| `MaxIterations` | `12` | `policy.maxIterations` — model turu |
| `MaxToolCalls` | `20` | `policy.maxToolCalls` |
| `MaxTokens` | `100000` | `policy.maxTokens` — koşu başına toplam token |
| `MaxConcurrentRuns` | `32` | Host başına eşzamanlı koşu (bulkhead). Doluysa yeni koşu beklemez, `decision.fallback`'i alır |
| `MaxSessionBytes` | `262144` | Bir hafıza oturumunun boyutu |
| `MaxTranscriptBytes` | `1048576` | Saklanan transcript boyutu |
| `SessionSweepIntervalMinutes` | `60` | Süresi dolan oturumların temizlenme aralığı (1000'lik partiler); `0` kapatır |

Provider beklenirken veritabanı bağlantısı tutulmaz. Agent koşusu instance'ı Busy tuttuğu için `MaxRunSeconds`'ı transition/istemci beklentilerinizle uyumlu seçin.

## Dry-run rolleri

`AiAgent:DryRun:Roles`, [`dry-run`](/docs/components/ai-agent/agent-runs#dry-run-ucu) ucunu çağırabilecek rolleri listeler. **Boş liste (varsayılan) ucu kapatır.** Roller [Caller Role Provider](./caller-role-provider) üzerinden çözülür.

## MCP host allow-list

`Mcp:AllowedHosts`, [Mcp task](/docs/components/tasks/mcp)'ların çağırabileceği host'ları listeler:

| Değer | Anlamı |
|---|---|
| `["crm-mcp.internal", …]` | Yalnızca bu host'lar |
| `["*"]` | Her host |
| `[]` (boş) | **Hiçbir** host — tüm MCP çağrıları reddedilir |

Kontrol hem publish'te hem **her çağrıda** yapılır; izin verilmeyen host'a çağrı `403` döner. Üretimde `*` kullanmayın.

## Veritabanı ve saklama

Agent journal'ı flow şemasında dört tablodadır ve instance silinince kaskadla silinir:

| Tablo | Satır | Okuyan |
|---|---|---|
| `InstanceAgentRuns` | State girişi başına bir koşu | [`agent-runs`](/docs/components/ai-agent/agent-runs) |
| `InstanceAgentToolCalls` | Tool çağrısı başına | `agent-runs?runId=` |
| `InstanceAgentDecisions` | Koşu başına karar | `agent-runs` |
| `AgentSessions` | Hafıza kapsamı başına oturum (şifreli) | Runtime |

Hiçbiri instance GET/listeleme veya State Function gibi sık okunan yollara dahil değildir. Koşu satırları instance-data yazımıyla **atomik değildir**: provider çağrısından sonra, commit'ten önce bir çökme koşu satırlarını kaybettirir; instance Busy kalır ve takılı-Busy kurtarması devreye girer.

## Gözlemlenebilirlik

| Sinyal | Kaynak |
|---|---|
| Span `Agent.Run/{state}` | `BBT.Workflow.Agents.Run` |
| Model çağrısı başına `gen_ai` span'i | `BBT.Workflow.Agents` (Microsoft.Extensions.AI OpenTelemetry) |
| kind 1 / kind 3 tool çağrısı başına task span'i | Task motoru |
| Loglar `30001`–`30014` | `WorkflowLogs`, AI Agent bölgesi (ör. `30007` oturum sıfırlandı, `30008` oturum yazma çakışması, `30010` MCP tool adı çakışması, `30012` MCP çağrısı başarısız) |

Her iki span kaynağı da Orchestration telemetrisinin `AdditionalSources` listesindedir — bkz. [Telemetry](./telemetry).

## İlgili

- [AI Agent Genel Bakış](/docs/components/ai-agent)
- [Agent Bileşeni (`sys-agents`)](/docs/components/ai-agent/agent)
- [Mcp Task](/docs/components/tasks/mcp)
- [`agent-runs` ve `dry-run`](/docs/components/ai-agent/agent-runs)
