---
sidebar_position: 1
title: Tasks Genel Bakış
description: vNext task türleri, re-usable yapısı ve görev referans mekanizması
---

# Task (Görev) Belgesi

Görevler (Tasks), iş akışı çalışma zamanında belirli işlemleri gerçekleştiren **bağımsız ve yeniden kullanılabilir** bileşenlerdir. Her görev kendi özel amacına göre farklı türlerde tanımlanabilir ve iş akışının farklı noktalarında çalıştırılabilir.

:::tip[Re-usable Yapı]
Görevler bağımsız bir iş akışı olarak saklanır. Kullanılacakları noktaya **referans** olarak tanımlanırlar.
Her bir etki alanı dağıtımında `sys-tasks` adında bir flow oluşur. Domain içerisinde kullanılan tüm görevler bu flow'da birer kayıt örneğidir.

**Input ve output mapping'leri task tanımının parçası değildir.** Mapping'ler, görevin kullanıldığı yapıda (transition, state entry/exit, function vb.) ayrıca belirtilir.
:::

## Task Tanım Şablonu

Her task tanımı `task-definition.schema.json` şemasına uyar. Zorunlu alanlar:

> **Schema:** `task-definition.schema.json`

```json
{
  "key": "task-key-name",
  "version": "1.0.0",
  "domain": "core",
  "flow": "sys-tasks",
  "flowVersion": "1.0.0",
  "tags": ["tag1", "tag2"],
  "attributes": {
    "type": "6",
    "config": {
      // task türüne göre değişir
    }
  }
}
```

### Üst Düzey Alanlar

| Alan | Tip | Zorunlu | Açıklama |
|------|-----|---------|----------|
| `key` | string | Evet | Task tanımlayıcı anahtarı (`^[a-z0-9-]+$` pattern) |
| `version` | string | Evet | Versiyon (Major.Minor.Patch formatı) |
| `domain` | string | Evet | Domain tanımlayıcısı |
| `flow` | string | Evet | Her zaman `sys-tasks` |
| `flowVersion` | string | Evet | Flow versiyonu |
| `tags` | string[] | Evet | Task etiketleri (en az 1) |
| `attributes.type` | string | Evet | Task türü numarası |
| `attributes.config` | object | Evet | Task türüne göre konfigürasyon |

## Görev Türleri

Runtime toplamda **24 task türü** çalıştırır. `@burgan-tech/vnext-schema@0.0.62` paketindeki `task-definition.schema.json` bunların **hepsini** tanımlar (type `23` Python 0.0.59 ile, type `24` Mcp 0.0.62 ile şemaya girdi):

| # | Görev Türü | Açıklama | Detay |
|---|---|---|---|
| 1 | **DaprHttpEndpoint** | Dapr HTTP endpoint çağrısı | [DaprHttpEndpoint](./dapr-http-endpoint) |
| 2 | **DaprBinding** | Dapr binding (input/output) | [DaprBinding](./dapr-binding) |
| 3 | **DaprService** | Dapr service invocation çağrıları | [DaprService](./dapr-service) |
| 4 | **DaprPubSub** | Dapr pub/sub mesajlaşma | [DaprPubSub](./dapr-pubsub) |
| 5 | **HumanTask** | İnsan müdahalesi gerektiren görev | *(detay belgesi sonraki phase'de)* |
| 6 | **HttpTask** | HTTP web servis çağrıları | [HTTP](./http) |
| 7 | **ScriptTask** | C# Roslyn script çalıştırma | [Script](./script) |
| 8 | **ConditionTask** | Koşullu mantık ve branch kararı | *(detay belgesi sonraki phase'de)* |
| 9 | **TimerTask** | Zamanlayıcı görevi | *(detay belgesi sonraki phase'de)* |
| 10 | **NotificationTask** | Bildirim gönderme | [Notification](./notification) |
| 11 | **StartFlowTask** | Yeni instance başlatma | [Trigger](./trigger) |
| 12 | **TriggerTransitionTask** | Mevcut instance üzerinde transition tetikleme | [Trigger](./trigger) |
| 13 | **GetInstanceDataTask** | Tek bir instance'ın verisini çekme | [Trigger](./trigger) |
| 14 | **SubProcessTask** | SubProcess çalıştırma | [Trigger](./trigger) |
| 15 | **GetInstancesTask** | Filtre ile birden fazla instance çekme | [GetInstances](./get-instances) |
| 16 | **SoapTask** | SOAP 1.1 / 1.2 web servis çağrısı | [Soap](./soap) |
| 17 | **StateStoreTask** | Dapr state store ile cache (get/set/delete) | [StateStore](./state-store) |
| 18 | **CacheAsideTask** | Read-through cache (miss'te sourceTask çalıştırıp cache'ler) | [CacheAside](./cache-aside) |
| 19 | **GetInstanceTask** | Tek bir instance'ın tam projeksiyonunu (metadata + data) çekme | [GetInstance](./get-instance) |
| 20 | **DaprConversationTask** | Dapr Conversation ile LLM/AI sağlayıcı çağrısı | [DaprConversation](./dapr-conversation) |
| 21 | **FanOutTask** | Çalışma zamanında çözülen koleksiyonun her elemanı için iç task'ı paralel çalıştırma | [Fan-Out](./fan-out) |
| 22 | **ExternalHttpTask** — *deprecated* v0.0.94 | HTTP çağrısını doğrudan Orchestrator içinde yürütme. v0.0.94'ten itibaren type `6` HTTP task varsayılan olarak zaten orchestrator-local çalışır (`Workflow:TaskInvocation`); yeni tanımlarda `6` kullanın | [External HTTP](./external-http) |
| 23 | **PythonTask** — *v0.0.103'te değişti* | Domain'in kendi Python runtime container'ındaki isimli bir handler'ı Dapr üzerinden çağırır (`handler`, `input`, `timeoutSeconds`) | [Python](./python) |
| 24 | **McpTask** — <sup>New</sup> v0.0.107 *experimental* | Uzak bir MCP sunucusunun tek bir operasyonunu streamable HTTP ile Orchestrator içinde çağırır; agent'ın `kind: 3` tool bağlaması | [Mcp](./mcp) |

:::note[Şema sürümüne göre task türleri]
`@burgan-tech/vnext-schema@0.0.55`–`0.0.58` paketlerindeki `task-definition.schema.json`, `attributes.type` enum'ında `1`–`22` değerlerini içerir; `23` (Python) enum'da yoktur — `npm run validate` Python task tanımını reddeder. **0.0.59** ile `23` enum'a ve handler kontratıyla (`handler` zorunlu, `script` / `executionMode` reddedilir) şemaya eklendi. Type `22` (External HTTP) 0.0.55 ile şemaya eklendi, ancak v0.0.94'ten beri **deprecated**'dır — yeni tanımlarda type `6` HTTP task kullanın. 0.0.54 ve öncesi şemalar yalnızca `1`–`21` değerlerini içerir. Ayrıntı: [External HTTP Task](./external-http), [Python Task](./python).
:::

:::info[Orchestrator-local çalışan task türleri — v0.0.94]
v0.0.94'ten itibaren `http` (6), `daprservice` (3), `soap` (16) ve `statestore` (17) task türleri varsayılan olarak Execution'a gitmeden **doğrudan Orchestrator process'i içinde** çalışır (`Workflow:TaskInvocation:Modes`, tip başına `Local` / `Remote`; task tanımındaki `invocation` override'ı > tip modu > `DefaultMode`). `FanOutTask` (21) her zaman orchestrator-local'dir; `ExternalHttpTask` (22) bu yüzden gereksizleşmiş ve **deprecated** edilmiştir; `PythonTask` (23) v0.0.103'ten itibaren Execution'a hiç gitmez: Orchestrator domain'in Python runtime container'ını Dapr ile doğrudan çağırır ([Python Task](./python)). `CacheAsideTask` (18) v0.0.99'dan itibaren ayrı bir `cacheaside` modu olmadan Orchestrator'da çalışır; cache I/O'su `statestore` modunu, `sourceTask` ise kendi tipinin modunu izler (`Modes:cacheaside` kaldırıldı). Orchestrator sidecar'ı artık bir Dapr `state` bileşenine ihtiyaç duyar. Ayrıntı: [Task Invocation Yapılandırması](../../configuration/task-invocation).
:::

## Görev Kullanımı

Görevler diğer modüller tarafından referans verilerek kullanılır. Her görev kullanımında `order` ve `task` referansı tanımlanır.

### Örnek Görev Referansı

```json
"onExecutionTasks": [
  {
    "order": 1,
    "task": {
      "key": "invalidate-cache",
      "domain": "core",
      "flow": "sys-tasks",
      "version": "1.0.0"
    }
  }
]
```

### Çalıştırma Sırası
- `order` değerleri kendi aralarında gruplanır
- Aynı sırada olanlar **paralel** çalıştırılır
- Farklı sıradakiler **sıralı** çalıştırılır

#### Response slot'u ve `variableKey`

v0.0.99'dan itibaren her task girişi (workflow `onEntries` / `onExits` / transition `onExecutionTasks`, function `onExecutionTasks`) opsiyonel bir **`variableKey`** alanı taşıyabilir. Bu alan, task yanıtının script bağlamında hangi **slot** altında tutulacağını belirler.

| Alan | Tip | Zorunlu | Açıklama |
|------|-----|---------|----------|
| `variableKey` | string | Hayır | Yanıt slot'unun adı. Format `^[A-Za-z_][A-Za-z0-9_]*$`, en fazla 100 karakter. **Verbatim** kullanılır |

- **Etkin slot** = `variableKey ?? camelCase(task.key)` — ör. `send-notification` → `sendNotification`.
- Workflow script'lerinde `context.TaskResponse["primaryChild"]`, function script'lerinde `context.OutputResponse["primaryChild"]` ile okunur.

**Publish kuralları:**

- Geçersiz biçim reddedilir: `... variableKey 'x' is not a valid response slot name: use letters, digits and '_', starting with a letter or '_' (max 100 characters).`
- **Workflow**'larda çakışma **order bazında** kontrol edilir: aynı `order`'da paralel koşan iki giriş aynı etkin slot'a düşüyorsa publish reddedilir (`…run in parallel at order N and both file their response under 'slot'; … Give one of them a distinct 'variableKey' or a different order.`).
- **Function**'larda çakışma, `order`'dan bağımsız olarak **tüm** `onExecutionTasks` üzerinde kontrol edilir.
- Aynı task'ı `variableKey` vermeden aynı `order`'da iki kez kullanan tanımlar artık publish'te reddedilir (önceden çalışma anında `Parallel tasks produced conflicting output for key '...'` hatasıyla düşüyordu).

**Birleştirme (slot-aware merge) semantiği:**

- Sonraki bir `order`, önceki bir order'ın slot'unu yeniden yazarsa değer **üzerine yazılır** (paralel grup olarak yazsa bile — önceden hata fırlatıyordu).
- Yalnızca **aynı turda** (aynı `order`) iki dalın aynı slot'a **farklı** payload yazması çakışmadır: hata fırlatılır ve hiçbir şey uygulanmaz.
- Paralel bir task içinde, devralınan bir değerin yerinde (in-place) mutasyonu merge tarafından görülmez.
- ExternalHttp task'ı da artık slot'a uyar.
- Extension task girişleri yanıtlarını extension'ın kendi anahtarı altına yazar; orada `variableKey` yok sayılır.

**Örnek — aynı SubProcess başlatma task'ını aynı `order`'da iki kez çalıştırmak:**

```json
"onExecutionTasks": [
  {
    "order": 1,
    "task": { "key": "start-child", "domain": "core", "version": "1.0.0", "flow": "sys-tasks" },
    "variableKey": "primaryChild",
    "mapping": { "location": "./src/mappings/start-primary-child.csx", "code": "<base64>" }
  },
  {
    "order": 1,
    "task": { "key": "start-child", "domain": "core", "version": "1.0.0", "flow": "sys-tasks" },
    "variableKey": "secondaryChild",
    "mapping": { "location": "./src/mappings/start-secondary-child.csx", "code": "<base64>" }
  }
]
```

Sonraki order'daki bir mapping, iki yanıtı ayrı ayrı okur: `context.TaskResponse["primaryChild"]` ve `context.TaskResponse["secondaryChild"]`.

### Veri Yönetimi
- Task'ların çalışma sonucunda output data'sı varsa master data'yı patch version olarak yükseltir

### Görev Çalıştırma Noktaları

**İş akışı içinde:**
- `Transition.OnExecutionTasks`: Geçiş tetiklendiğinde çalışır
- `State.OnEntries`: Bir aşamaya ilk girişte çalışır
- `State.OnExits`: Bir aşamadan ilk çıkışta çalışır

**İş akışı dışında:**
- `Functions.OnExecutionTasks`: Platform servisleri içinde çalışır
- `Extensions.OnExecutionTasks`: İş akışı kayıt örneği görevleri
