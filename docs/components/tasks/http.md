---
sidebar_position: 2
title: HTTP Task
description: HTTP istekleri ile REST API çağrısı yapan task
---

# HTTP Task (Type: `6`)

HTTP Task, harici web servislerine HTTP istekleri göndermek için kullanılan görev türüdür. Bu görev türü ile REST API'lere, web servislerine ve diğer HTTP endpoint'lerine çağrı yapabilirsiniz.

## Görev Tanımı

> **Schema:** `task-definition.schema.json`

```json
{
  "key": "get-user-info",
  "version": "1.0.0",
  "domain": "core",
  "flow": "sys-tasks",
  "flowVersion": "1.0.0",
  "tags": ["users", "lookup", "information"],
  "attributes": {
    "type": "6",
    "config": {
      "url": "http://api.example.com/api/users/{userId}",
      "method": "GET",
      "headers": {
        "Content-Type": "application/json"
      },
      "timeoutSeconds": 30,
      "validateSsl": true
    }
  }
}
```

## Konfigürasyon Alanları

| Alan | Tip | Zorunlu | Varsayılan | Açıklama |
|------|-----|---------|------------|----------|
| `url` | string | Evet | - | Hedef URL |
| `method` | string | Evet | - | HTTP metodu (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`) |
| `headers` | object | Hayır | null | HTTP header'ları |
| `body` | object | Hayır | null | Request body (GET dışında) |
| `rawBody` | string | Hayır | null | Gövde metni; JSON'a yeniden serialize edilmeden **olduğu gibi** UTF-8 olarak gönderilir ve `body`'den önce gelir. Boş string yok sayılır (`body`'ye düşülür); `GET` gövde göndermez. Schema 0.0.62 ile validate'den geçer (aşağıdaki "Gövde önceliği" bölümüne bakın) |
| `contentType` | string | Hayır | - | Request body için `Content-Type` header'ı (örn. `application/json`, `application/xml`, `text/plain`). Farklı content-type'lar desteklenir; tanımlandığında body **byte-exact** korunur — imzalanan (signing) gövdeler için önemlidir |
| `timeoutSeconds` | integer | Hayır | 30 | İstek timeout süresi (saniye, minimum: 1) |
| `validateSsl` | boolean | Hayır | true | SSL sertifika doğrulaması |
| `acceptedStatusCodes` | string[] | Hayır | - | Başarılı kabul edilecek HTTP hata kodları. Exact kod (`"403"`, `"404"`) ve wildcard pattern (`"4xx"`, `"40x"`, `"5xx"`) destekler. Eşleşen status code'larda task başarılı sayılır ve ErrorBoundary tetiklenmez. |

## Property Erişimi

`HttpTask` sınıfındaki property'ler ve setter metodları:

| Property | Setter Metodu | Açıklama |
|----------|---------------|----------|
| `Url` | `SetUrl(string url)` | Hedef URL'i değiştirir |
| `Method` | Doğrudan atama | HTTP metodunu değiştirir |
| `Headers` | `SetHeaders(Dictionary<string, string?> headers)` | Tüm header'ları set eder |
| - | `AddHeader(string key, string? value)` | Tekil header ekler/günceller |
| - | `RemoveHeader(string key)` | Tekil header kaldırır |
| `Body` | `SetBody(dynamic body)` | Request body'yi set eder |
| `RawBody` | `SetRawBody(string? raw)` | Gövdeyi olduğu gibi gönderilecek metin olarak set eder; `null` `Body`'ye geri döner |
| `ContentType` | `SetContentType(string? contentType)` | Gövdenin media type'ını set eder; boş/`null` header'a ya da varsayılana (`application/json`) döner |
| `Multipart` | `AddMultipartFile(...)`, `AddMultipartField(...)`, `ClearMultipart()` | `multipart/form-data` parçaları (yalnız script'ten; aşağıya bakın) |
| `TimeoutSeconds` | Read-only | Tanım dosyasında ayarlanır |
| `ValidateSSL` | Read-only | Tanım dosyasında ayarlanır |
| `AcceptedStatusCodes` | Read-only | Tanım dosyasında ayarlanır |

:::info[Header iletimi — v0.0.99]
- **`X-Request-Id`** artık reserved değildir (**fill-if-absent**): mapping'de / `headers`'ta verilen boş olmayan değer olduğu gibi gönderilir; yoksa vNext'in kendi request id'si iletilir. Çağrı başına benzersiz UUID isteyen API'ler için mapping'de `Guid.NewGuid()` ile üretin.
- **Credential başlıkları** `sub`, `act_sub`, `position`, `client_id`, `role` mapping'de verilmemiş ya da boşsa çağıranın isteğinden iletilir; mapping'deki dolu değer kazanır. 1024 karakteri aşan ya da kontrol karakteri içeren değerler ve morph-idm'in çözdüğü roller iletilmez.

Ayrıntı: [Gözlemlenebilirlik → reserved header'lar](/docs/how-to/observability).
:::

## Gövde önceliği ve multipart/form-data

<sup>New</sup> v0.0.107 — HTTP task (type `6` ve deprecated type `22`) artık `multipart/form-data` gövde gönderebilir ([#1355](https://github.com/burgan-tech/vnext/pull/1355)). `Body` / `RawBody` string olarak UTF-8 gönderildiği için bir dosyanın baytları (`0x7F` üstü her bayt yeniden kodlanır) bunlarla taşınamaz; `curl -F "file=@scan.pdf"` gibi yükleme bekleyen bir servise mapping script'i task'ın `InputHandler`'ında **multipart parçaları** ekleyerek ulaşır.

Gövde şu öncelikle seçilir:

1. **Multipart** — en az bir parça eklendiyse istek `multipart/form-data` olarak gönderilir (boundary'yi runtime üretir). `Body`, `RawBody`, `contentType` ve bir `Content-Type` header'ı bu durumda **yok sayılır**.
2. **`rawBody`** — boş değilse olduğu gibi UTF-8 gönderilir.
3. **`body`** — JSON olarak serialize edilir.

`GET` her durumda gövde göndermez.

| Metot | Açıklama |
|---|---|
| `AddMultipartFile(string name, byte[] content, string? fileName = null, string? contentType = null)` | Dosya parçası ekler; baytlar **değişmeden** gönderilir. `fileName` varsayılanı `name`, `contentType` varsayılanı `application/octet-stream`. Geçersiz bir media type script'te hemen `ArgumentException` fırlatır |
| `AddMultipartField(string name, string? value)` | UTF-8 metin parçası ekler; `null` boş değer olarak gönderilir. Parçalar eklendikleri sırayla gider |
| `ClearMultipart()` | Tüm parçaları siler; istek `RawBody` / `Body`'ye geri döner |

```csharp
public Task<ScriptResponse> InputHandler(WorkflowTask task, ScriptContext context)
{
    var http = (HttpTask)task;
    string base64 = context.Instance.Data.document.content;   // base64 dosya içeriği
    http.AddMultipartFile("file", Convert.FromBase64String(base64), "scan.pdf", "application/pdf");
    http.AddMultipartField("source", "factoring");            // isteğe bağlı metin alanları, sırayla
    return Task.FromResult(new ScriptResponse());
}
```

- **Parçalar yalnızca çalışma zamanında vardır.** Task tanımı multipart parça tanımlayamaz; component şeması değişmedi. `x-storage` handle'ı tutan bir script baytları önce `GetFileAsync` ile okur (bkz. [Dosya Alanları](/docs/how-to/file-fields)).
- **Baytlar task journal'a yazılmaz** (journal task referansını ve input handler yanıtını kaydeder). Baytları ayrıca `ScriptResponse`'ta döndüren bir script onları orada saklamış olur.
- **Boyut.** Runtime script'in eklediği parçayı sınırlamaz; çağrı baytları bellekte tutar ve binding'i serialize eden her yol (Remote zarfı, JSON local invoker'lar) base64 olarak (×1,33) bir kez daha tutar. Pratikte dosya bir istek gövdesiyle geldiğinden ilk tavan Kestrel'in 10 MiB istek sınırıdır (base64 ile ≈ 7,5 MiB dosya); Remote yolda zarf ayrıca Dapr sidecar'ının `--max-body-size` sınırından geçer.

:::warning[Remote http yönlendirmesinde rollout sırası]
HTTP task'ları varsayılan olarak Local (Orchestration içinde) çalışır ve ek bir şey gerektirmez. `http`'yi Remote'a yönlendiren bir ortamda **Execution'ı Orchestration'dan önce ya da onunla birlikte** yükseltin: eski bir Execution host'u bilinmeyen `Multipart` üyesini görmez ve isteği **gövdesiz** gönderir. Bkz. [Task Invocation](/docs/configuration/task-invocation).
:::

## Standart Yanıt

```json
{
  "Data": { },
  "StatusCode": 200,
  "IsSuccess": true,
  "ErrorMessage": null,
  "Headers": {
    "content-type": "application/json",
    "content-length": "156"
  },
  "Metadata": {
    "Url": "https://api.example.com/users",
    "Method": "POST",
    "ReasonPhrase": "OK"
  },
  "ExecutionDurationMs": 245,
  "TaskType": "Http"
}
```

### Başarılı Yanıt
- `IsSuccess`: true
- `StatusCode`: 2xx HTTP status kodu
- `Data`: Deserialize edilmiş response verisi
- `Headers`: Response header'ları
- `ExecutionDurationMs`: İstek süresi

### Hatalı Yanıt
- `IsSuccess`: false
- `StatusCode`: HTTP hata kodu (4xx, 5xx)
- `ErrorMessage`: Hata açıklaması
- `Metadata`: Ek hata bilgileri

## Hata Senaryoları

### HTTP Hatası (4xx, 5xx)

```json
{
  "IsSuccess": false,
  "StatusCode": 404,
  "ErrorMessage": "HTTP request failed with status 404: Not Found",
  "Metadata": {
    "Url": "https://api.example.com/users/999",
    "Method": "GET",
    "ReasonPhrase": "Not Found",
    "ResponseContent": "{\"error\": \"User not found\"}"
  }
}
```

### Network Hatası

```json
{
  "IsSuccess": false,
  "ErrorMessage": "The remote name could not be resolved: 'invalid-domain.com'",
  "Metadata": {
    "Url": "https://invalid-domain.com/api",
    "Method": "POST"
  }
}
```

### Timeout Hatası

```json
{
  "IsSuccess": false,
  "ErrorMessage": "HTTP request was cancelled",
  "Metadata": {
    "Url": "https://slow-api.com/endpoint",
    "Method": "GET",
    "Cancelled": true
  }
}
```

## Sık Karşılaşılan Sorunlar

| Problem | Çözüm |
|---------|-------|
| SSL Certificate Error | `validateSsl: false` ayarlayın (sadece development için) |
| Timeout | `timeoutSeconds` değerini artırın |
| 401 Unauthorized | Authorization header'ını kontrol edin |
| JSON Parse Error | Response content-type ve formatını kontrol edin |
