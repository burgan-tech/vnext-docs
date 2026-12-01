---
sidebar_position: 2
title: Instance Filtering
description: Instance sorgulama, filtreleme kriterleri, query patterns
---

# Instance Filtreleme Kılavuzu

## Genel Bakış

vNext workflow sistemi, instance'ları sorgulamak için güçlü filtreleme yetenekleri sağlar. Hem **Instance tablo kolonları** hem de **JSON veri alanları** üzerinde legacy format veya GraphQL-stil JSON format kullanarak filtreleme yapabilirsiniz.

## Desteklenen Route'lar

### 1. Workflow instances route (önerilen, +)

**GetInstancesTask** ve workflow düzeyinde listeleme için bu route kullanılmalıdır:

```http
GET /{domain}/workflows/{workflow}/instances?filter={...}
```

### 2. Function/Data route (instance kapsamlı veri)

```http
GET /{domain}/workflows/{workflow}/instances/{instance}/functions/data?filter={...}
```

> **Not:** **Toplu / workflow düzeyi** sorgular için **`.../instances?filter=...`** tercih edin. **GetInstancesTask** için  itibarıyla kapsamsız `GET .../workflows/{workflow}/functions/data` yolu desteklenmez (*sürüm notları (Phase 3 — Release Notes)*).

Uygun olduğu yerlerde her iki giriş noktası da aynı `filter` sorgu parametresi semantiğini kullanır.

---

## Filtre Formatları

### Legacy Format

Basit anahtar-değer formatı: `field=operator:value`

### GraphQL Format (Önerilen)

Mantıksal operatör desteği olan JSON tabanlı format: `{"field":{"operator":"value"}}`

> ** breaking change:** Filter parametresi **tek bir ifade** (tek JSON nesnesi veya string) olmalıdır. Önceki dizi formatı `"filter": ["expr1", "expr2"]` artık desteklenmemektedir. Tek ifade kullanın; koşulları bu ifade içinde `and`/`or` ile birleştirin (örn. `{"and":[{"status":{"eq":"Active"}},{"attributes.amount":{"gt":"500"}}]}`).

---

## Filtrelenebilir Alanlar

### Instance Tablo Kolonları

Doğrudan veritabanı kolonları:

| Kolon | Tip | Açıklama | Desteklenen Operatörler |
|-------|-----|----------|-------------------------|
| `key` | string | Instance anahtarı | eq, ne, like, startswith, endswith, in, nin |
| `flow` | string | Workflow adı | eq, ne, like, startswith, endswith, in, nin |
| `status` | string | Instance durumu | eq, ne, in, nin |
| `effectiveStatus` <sup>New</sup> v0.0.94 | string | Instance'ın dışarıya görünen durumu — aktif bir SubFlow varken en derin aktif çocuğun durumu, aksi halde `status` ile aynı. İsim veya kod kabul eder (`Active` / `A`). **Saklanan kolonu filtreler**, servis edilen `metadata.effectiveStatus` değerini değil; "akış bitti mi?" sorusu için `status` kullanın | eq, ne, in, nin |
| `instanceType` <sup>New</sup> v0.0.94 | string | Instance'ın **nasıl başlatıldığı**: `Root` / `R`, `SubFlow` / `S`, `SubProcess` / `P`. Oluşturulurken bir kez damgalanır, değişmez. Çıplak `type` adı **kullanılmaz** — `type` her zaman sizin `attributes.type` alanınız anlamına gelir | eq, ne, in, nin |
| `currentState` (veya `state`) | string | Mevcut state | eq, ne, like, startswith, endswith, in, nin |
| `effectiveState` | string | Etkin state adı | eq, ne, like, startswith, endswith, in, nin |
| `effectiveStateType` | int | Etkin state tipi kodu | eq, ne, gt, ge, lt, le, in, nin |
| `effectiveStateSubType` | int | Etkin state alt tipi kodu (+;: **7** = İptal, **8** = Zaman aşımı) | eq, ne, gt, ge, lt, le, in, nin |
| `createdAt` | DateTime | Oluşturulma zamanı | eq, ne, gt, ge, lt, le, between |
| `modifiedAt` | DateTime | Instance'ın son değiştiği an. <sup>New</sup> v0.0.104 Her transition'da ve `updateData`'nın yazdığı her data satırında hareket eder — bkz. [`modifiedAt` anlamı](#modifiedat-anlamı) | eq, ne, gt, ge, lt, le, between |
| `completedAt` | DateTime | Tamamlanma zamanı | eq, ne, gt, ge, lt, le, between |
| `isTransient` | boolean | Geçici işaret | eq, ne |

#### `modifiedAt` anlamı

<sup>New</sup> v0.0.104 `modifiedAt` **instance'ın son değiştiği andır**:

- **Her transition** onu günceller — aynı state'te kalan transition dahil; instance'ı Active, Busy, Completed (`cancel` dahil) veya Faulted bıraksa da. "Transition", bir istek, timer, event veya zincirin ateşlediği hop'tur; Busy'de dinlenen dahili bir SubFlow veya long-poll resume'u onu yalnızca status projeksiyon yazımlarıyla hareket ettirir.
- **`updateData`** onu yazdığı **her data satırının** `EnteredAt` değeriyle günceller — istek gövdesi ya da task output'u; son satır kazanır. Stage, tags veya key değiştiğinde de (her transition'da, `updateData` dahil) güncellenir.
- Hiçbir şeyi (data, stage, tags, key) **değiştirmeyen** bir `updateData` hiçbir şey yazmaz ve `modifiedAt`'i **hareket ettirmez**.
- Önceki runtime'lar onu yalnızca set-based status yazımlarında güncelliyordu; bu yüzden tamamlanmış bir instance, son transition'ı başlamadan önceki bir zamanı gösterebiliyordu.
- **Yükseltme öncesi satırlar** eski değerlerini korur (backfill yapılmaz); yeni anlam ilk değişiklikten itibaren uygulanır.

:::warning[Tüketicileri kontrol edin]
`modifiedAt`'i "son **status** değişikliği" olarak okuyan tüketiciler — `modifiedAt` filtreleri/sıralamaları, "X dakikadır hareketsiz" raporları, SLA hesapları — v0.0.104 sonrası değerin her transition'da ve her data yazımında ilerlediğini hesaba katarak tekrar kontrol edilmelidir.
:::

:::note[Sorgu token'ları]
Bu tablodaki operatörler **sorgu sözdizimidir** (istemcinin `filter` parametresinde gönderdiği token'lar) ve v0.0.100 ile değişmedi. Master şemada `x-filterOperators` ile yapılan **beyan** ise kanonik adlarla yazılır; eşleme için bkz. [Şema beyanı ve sorgu token'ı](#şema-beyanı-ve-sorgu-tokenı).
:::

### JSON Veri Alanları (attributes)

Instance'ın JSON verisinde saklanan alanlar `attributes` prefix'i ile filtrelenebilir. Ancak bir JSON alanının **filtrelenebilir ve sıralanabilir** olması, **master şemada** o alan için tanımlı vocabulary'e (`x-filterOperators` / `x-sortable`) bağlıdır — bkz. [Şema-Tabanlı Filtrelenebilirlik ve Sıralama](#şema-tabanlı-filtrelenebilirlik-ve-sıralama).

---

## Şema-Tabanlı Filtrelenebilirlik ve Sıralama

Instance tablo kolonları (`key`, `status`, `createdAt` …) doğrudan filtrelenebilir/sıralanabilir. Buna karşılık **JSON (`attributes.*`) alanları** için bu yetenek, **master şemadaki** alan tanımının taşıdığı vocabulary keyword'leri ile belirlenir. Data Function ve instance listeleme endpoint'leri bu tanıma göre çalışır:

| Keyword | Etki |
|---------|------|
| `x-filterOperators` (string[]) | Alanda izin verilen filtre operatörleri. **Boş veya yok ise alan filtrelenemez** |
| `x-sortable` (boolean) | `true` ise alan sıralanabilir; yok ise sıralanamaz |
| `x-displayFormat` (string) | UI'a yönelik format ipucu (örn. `yyyy-MM-dd'T'HH:mm:ssXXX`) — filtreleme/sıralamayı etkilemez |

Keyword tanımları için bkz. [Schema → Filtreleme & Sıralama Vocabulary'si](/docs/components/schema#filtreleme--sıralama-vocabularysi) ve [Schema Tanımı](/docs/how-to/view-consept/schema-tanimi).

### Şema beyanı ve sorgu token'ı

<sup>New</sup> v0.0.100 — `x-filterOperators` içinde **kanonik beyan adları** yazılır: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `between`, `contains`, `startsWith`, `endsWith`, `in`, `nin`, `isNull`, `includes`. Liste sorgusu, gelen token'ı önce bu adlara eşler, sonra beyanla karşılaştırır. Bu yüzden şemaya sorgu token'ı (`ge`, `like` …) yazmak, o alandaki her filtrenin reddedilmesine yol açıyordu; v0.0.100 ile böyle bir şema artık **publish'te reddedilir** ve hata mesajı doğru adı söyler.

**Sorgu sözdizimi değişmedi:** istemciler `ge`, `le`, `ne`, `like`, `startswith` gibi token'ları göndermeye devam eder; runtime bunları aşağıdaki tabloya göre eşler.

| Sorguda gönderilen token | Şemada beyan edilecek ad (`x-filterOperators`) |
|---|---|
| `eq` | `eq` |
| `ne` | `neq` |
| `gt` / `lt` | `gt` / `lt` |
| `ge` | `gte` |
| `le` | `lte` |
| `between` | `between` |
| `like`, `match` | `contains` |
| `startswith` | `startsWith` |
| `endswith` | `endsWith` |
| `in` / `nin` | `in` / `nin` |
| `isnull` | `isNull` |
| `includes` (yalnız GraphQL) | `includes` |

Publish'te şu durumlar reddedilir (kontrol `x-filterOperators`'ın yazıldığı her yerde yapılır: iç içe `properties`, `items`, `$defs`, kombinatörler):

```
Field 'amount': x-filterOperators value 'ge' is not a declaration name; declare 'gte'.
Field 'amount': x-filterOperators value 'between2' is not an operator. Allowed: eq, neq, gt, gte, lt, lte, between, contains, startsWith, endsWith, in, nin, isNull, includes.
Field 'amount': x-filterOperators lists 'gt' more than once.
Field 'amount': x-filterOperators must be an array of operator names.
```

Büyük/küçük harf varyantları da (`StartsWith`, `GTE` …) "declaration name" hatasıyla reddedilir.

<sup>New</sup> v0.0.94 — Master şemadaki bir skaler alan `x-indexed: true` ile **fiziksel index hazırlığına** dahil edilebilir; `wf indexes generate` ile üretilen SQL DBA tarafından uygulandığında `attributes.*` filtre ve sıralamaları JSON ifadesi yerine stored generated column + index üzerinden çalışır. `x-indexed` filtrelenebilirliği **değiştirmez** — yetki yine `x-filterOperators` / `x-sortable` ile belirlenir. Bkz. [Attribute Index'leri](/docs/how-to/attribute-indexes).

### Tip-Operatör İlişkisi

İzin verilen operatörlerin davranışı, alanın JSON Schema `type` değerine göre değişir (operatörler beyan adlarıyla yazılmıştır):

| Schema `type` | Operatör kategorisi | SQL davranışı |
|---|---|---|
| `number` / `integer` | `gt`, `lt`, `gte`, `lte`, `between` | `accessor::numeric {op} @param` |
| `string` + `gt`/`lt`/`gte`/`lte`/`between` | tarih karşılaştırma | `accessor::timestamptz {op} @param` |
| `string` + `eq`/`contains`/`startsWith`/`endsWith` | metin karşılaştırma | `accessor ILIKE @param` |
| `boolean` | `eq`, `neq` | equality |
| `array` (instance verisinde JSON dizi) | `includes` | `Data @> @param`; yaprak yolda tek elemanlı dizi + kısmi nesne deseni |

### Kurallar

1. `x-filterOperators` mevcut ve dolu ise alan filtrelenebilir. Boş veya yok ise alan filtrelenemez.
2. `x-sortable: true` ise alan sıralanabilir. Tanımlı değilse sıralanabilir değildir.
3. Filtrelenemez bir alan sorgulandığında veya izin verilmeyen bir operatör kullanıldığında **`SchemaFilterValidationException`** fırlatılır.
4. JSON dizisi alanlarında kullanılan GraphQL-only `includes` operatörü için, ilgili alanın `x-filterOperators` listesinde `includes` tanımlı olmalıdır (diğer operatörler gibi). Yük boyutu ve iç içe derinlik **`InputValidator`** limitleriyle sınırlıdır.

```json
"startDateTime": {
  "type": "string",
  "format": "date-time",
  "x-filterOperators": ["eq", "gt", "gte", "lt", "lte", "between"],
  "x-sortable": true,
  "x-displayFormat": "yyyy-MM-dd'T'HH:mm:ssXXX"
}
```

---

## Desteklenen Operatörler

Bu tablo **sorgu token'larını** listeler. Bir `attributes.*` alanını filtrelemek için master şemada sağdaki **beyan adı** yazılmalıdır (bkz. [Şema beyanı ve sorgu token'ı](#şema-beyanı-ve-sorgu-tokenı)).

| Sorgu token'ı | Açıklama | Örnek Değer | Şema beyanı |
|----------|----------|-------------|-------------|
| `eq` | Eşittir | `"1111"` | `eq` |
| `ne` | Eşit değildir | `"test"` | `neq` |
| `gt` | Büyüktür | `"100"` | `gt` |
| `ge` | Büyük veya eşittir | `"100"` | `gte` |
| `lt` | Küçüktür | `"100"` | `lt` |
| `le` | Küçük veya eşittir | `"100"` | `lte` |
| `between` | Arasında (dahil) | `["2024-01-01", "2024-12-31"]` | `between` |
| `like` | İçerir (büyük/küçük harf duyarsız) | `"workflow"` | `contains` |
| `startswith` | İle başlar | `"payment"` | `startsWith` |
| `endswith` | İle biter | `"flow"` | `endsWith` |
| `in` | Listede | `["Active", "Busy"]` | `in` |
| `nin` | Listede değil | `["Completed", "Faulted"]` | `nin` |
| `isnull` | Null veya null değil | `true` veya `false` | `isNull` |
| `includes` | JSON dizisi verilen kısmi nesneyi içerir (yalnız GraphQL) | `{"userId":"..."}` | `includes` |

---

## Status Değerleri

`status` alanı hem kod hem de isim kabul eder:

| Status İsmi | Kod | Açıklama |
|-------------|-----|----------|
| `Active` | `A` | Instance aktif |
| `Busy` | `B` | Instance işlem yapıyor |
| `Completed` | `C` | Instance başarıyla tamamlandı |
| `Faulted` | `F` | Instance hata aldı |
| `Passive` | `P` | Instance pasif |

> **:** `status` ve `state` (currentState) üzerinde filtreleme artık instance sorgularında doğru çalışmaktadır.

`effectiveStatus` <sup>New</sup> v0.0.94 aynı isim/kod tablosunu kullanır. `instanceType` <sup>New</sup> v0.0.94 için değerler `Root` / `R`, `SubFlow` / `S`, `SubProcess` / `P`'dir; her iki kolon da yalnızca `eq`, `ne`, `in`, `nin` kabul eder.

---

## OrderBy / Sort

Instance listesi ve data endpoint'leri `sort` veya `orderBy` query parametresi ile sıralama destekler.

### Tek alan

```
?sort={"field":"createdAt","direction":"desc"}
?orderBy={"field":"status","direction":"asc"}
```

### Çoklu alan

```
?sort={"fields":[{"field":"status","direction":"asc"},{"field":"createdAt","direction":"desc"}]}
```

- **direction**: `"asc"` veya `"desc"` (büyük/küçük harf duyarsız). Verilmezse varsayılan `"asc"`.

### Sıralanabilir alanlar

| Alan | Notlar |
|------|--------|
| `createdAt` | Oluşturulma zamanı |
| `modifiedAt` | Son değişiklik zamanı (<sup>New</sup> v0.0.104 her transition ve data yazımı — bkz. [`modifiedAt` anlamı](#modifiedat-anlamı)) |
| `completedAt` | Tamamlanma zamanı |
| `status` | Instance durumu |
| `effectiveStatus` <sup>New</sup> v0.0.94 | Dışarıya görünen durum (saklanan kolon) |
| `instanceType` <sup>New</sup> v0.0.94 | Başlatılma türü (`R` / `S` / `P`) |
| `key` | Instance anahtarı |
| `currentState` / `state` | Mevcut state (`state` alias) |
| `attributes.fieldName` | Instance verisine JSON yolu; iç içe yollar desteklenir (örn. `attributes.nested.path`). Yalnızca master şemada **`x-sortable: true`** taşıyan alanlar sıralanabilir |

Instance kolonları veritabanında uygulanır; `attributes.*` sıralaması en güncel instance verisi JSON'u kullanır ve filtreleme ile aynı şema/güvenlik kurallarına tabidir (bkz. [Şema-Tabanlı Filtrelenebilirlik ve Sıralama](#şema-tabanlı-filtrelenebilirlik-ve-sıralama)).

---

## GraphQL Format Örnekleri

### 1. Basit Instance Kolon Filtresi

```http
GET /banking/workflows/payment-workflow/instances?filter={"key":{"eq":"payment-12345"}}
```

### 2. Çoklu Instance Kolon Filtreleri (AND Mantığı)

Aynı seviyedeki birden fazla alan AND mantığı ile birleştirilir:

```http
GET /banking/workflows/payment-workflow/instances?filter={"status":{"eq":"Active"},"createdAt":{"gt":"2024-01-01"}}
```

### 3. JSON Veri Alanı Filtresi (attributes)

`attributes` prefix'i kullanarak JSON veri alanlarını filtreleyin:

```http
GET /banking/workflows/payment-workflow/instances?filter={"attributes":{"customerId":{"eq":"CUST-123"}}}
```

### 4. Karışık Filtre (Instance + JSON Alanları)

```http
GET /banking/workflows/payment-workflow/instances?filter={"key":{"like":"payment"},"status":{"eq":"Active"},"attributes":{"amount":{"gt":"500"}}}
```

### 5. Tarih Aralığı Filtresi

```http
GET /banking/workflows/payment-workflow/instances?filter={"createdAt":{"between":["2024-01-01","2024-01-31"]}}
```

### 6. Status IN Filtresi

```http
GET /banking/workflows/payment-workflow/instances?filter={"status":{"in":["Active","Busy"]}}
```

### 7. EffectiveState Filtreleri

**Etkin State Adına Göre Filtreleme:**
```http
GET /banking/workflows/payment-workflow/instances?filter={"effectiveState":{"eq":"awaiting-approval"}}
```

**Etkin State Alt Tipine Göre Filtreleme (İnsan Görevleri):**
```http
GET /approvals/workflows/approval-flow/instances?filter={"effectiveStateSubType":{"eq":"6"}}
```

**Etkin State Alt Tipine Göre Filtreleme (Meşgul Görevler):**
```http
GET /processing/workflows/order-flow/instances?filter={"effectiveStateSubType":{"eq":"5"}}
```

**Birleşik Status ve EffectiveState Filtresi:**
```http
GET /core/workflows/payment/instances?filter={"status":{"eq":"Active"},"effectiveStateSubType":{"eq":"6"}}
```

**EffectiveState Alt Tip Değerleri:**
- `0` - Yok (None)
- `1` - Başarı (Success)
- `2` - Hata (Error)
- `3` - Sonlandırıldı (Terminated)
- `4` - Askıya Alındı (Suspended)
- `5` - Meşgul (Busy) - işlem devam ediyor
- `6` - İnsan (Human) - insan etkileşimi gerekli

---

## Mantıksal Operatörler

### AND Operatörü

Tüm koşulların doğru olması gereken birden fazla koşulu birleştirir:

```json
{
  "and": [
    {"status": {"eq": "Active"}},
    {"attributes": {"amount": {"gt": "500"}}}
  ]
}
```

### OR Operatörü

Herhangi birinin doğru olabileceği birden fazla koşulu birleştirir:

```json
{
  "or": [
    {"key": {"eq": "payment-12345"}},
    {"key": {"eq": "payment-12346"}}
  ]
}
```

### NOT Operatörü

Bir koşulu tersine çevirir:

```json
{
  "not": {"status": {"in": ["Completed", "Faulted"]}}
}
```

### Karmaşık İç İçe Örnek

```json
{
  "and": [
    {"status": {"eq": "Active"}},
    {
      "or": [
        {"attributes": {"priority": {"eq": "high"}}},
        {"attributes": {"amount": {"gt": "10000"}}}
      ]
    }
  ]
}
```

---

## Group By ve Aggregations

### Group By ile Count

```http
GET /banking/workflows/payment-workflow/instances?filter={"groupBy":{"field":"attributes.status","aggregations":{"count":true}}}
```

**Yanıt:**
```json
{
  "groups": [
    {"name": "pending", "count": 45},
    {"name": "approved", "count": 123},
    {"name": "rejected", "count": 12}
  ]
}
```

### Group By ile Çoklu Aggregation

```http
GET /banking/workflows/payment-workflow/instances?filter={"groupBy":{"field":"attributes.currency","aggregations":{"count":true,"sum":"attributes.amount","avg":"attributes.amount","min":"attributes.amount","max":"attributes.amount"}}}
```

**Yanıt:**
```json
{
  "groups": [
    {"name": "USD", "count": 150, "sum": 450000, "avg": 3000, "min": 10, "max": 50000},
    {"name": "EUR", "count": 75, "sum": 180000, "avg": 2400, "min": 50, "max": 25000}
  ]
}
```

### Desteklenen Aggregation'lar

| Aggregation | Açıklama |
|-------------|----------|
| `count` | Gruptaki öğe sayısı |
| `sum` | Sayısal alanın toplamı |
| `avg` | Sayısal alanın ortalaması |
| `min` | Minimum değer |
| `max` | Maksimum değer |

---

## Fluent InstanceQuery Builder

Script mapping'lerde (`.csx`) filter/sort JSON'ını elle string birleştirmek yerine **fluent `InstanceQuery` builder'ı** kullanılır. Tek bir builder, platformdaki tüm instance sorgularını tanımlar. `BBT.Workflow.Filtering` namespace'indedir ve script engine'in varsayılan import'larına dahildir — `.csx` dosyalarınızda `using` gerektirmez.

### Tek builder, iki terminal

Zinciri **nasıl bitirdiğiniz** ne elde ettiğinizi belirler:

| Terminal | Üretir | Kullanım yeri |
|---|---|---|
| `.First()` / `.Last()` | Tam olarak **bir** instance çözen filtre | Event korelasyonu (`EventMappingResult.Selector`) — bkz. [Event-Driven Workflow'lar](/docs/how-to/event-driven-workflows) |
| `.Build()` | `InstanceQuerySpec` — **liste/rapor** sorgusu | `GetInstancesTask.SetFilterSpec(...)` veya `DaprServiceTask` için wire string'leri |

Terminalden önceki her şey (`Where`, `OrGroup`, `Not`, `OrderBy`) iki kullanım için de aynıdır.

### Filtrelenebilir alanlar

İki tür alan vardır; geçilen isimle ayrışırlar:

- **Instance kolonları** — çıplak isimler, whitelist'lidir: `id`, `key`, `flow`, `status`, `effectiveStatus` <sup>New</sup> v0.0.94, `instanceType` <sup>New</sup> v0.0.94, `currentState` (veya `state`), `effectiveState`, `effectiveStateType`, `effectiveStateSubType`, `stage`, `createdAt`, `modifiedAt`, `completedAt`. `status`, `effectiveStatus` ve `instanceType` isim veya kod kabul eder (`Active` / `A`, `SubFlow` / `S`); `.First()` / `.Last()` seçici terminalinde isim çözümü yoktur — orada kodu geçin. Yazım hatası sessizce boş sonuç dönmek yerine **hata fırlatır**.
- **Instance-data attribute'ları** — `attributes.` önekiyle, iç içe alanlar için noktalı: `attributes.amount`, `attributes.address.city`, `attributes.employment.department.name`. Her derinlik çalışır.

### Operatör referansı

Her operatörün fluent çağrısı ve ürettiği wire JSON (yukarıdaki [Desteklenen Operatörler](#desteklenen-operatörler) ile birebir aynıdır):

| Operatör | Fluent çağrı | Wire JSON |
|---|---|---|
| Eşit | `.Where("attributes.status", f => f.Eq("active"))` | `{"attributes":{"status":{"eq":"active"}}}` |
| Eşit değil | `.Where("attributes.status", f => f.Ne("cancelled"))` | `{"attributes":{"status":{"ne":"cancelled"}}}` |
| Büyük | `.Where("attributes.amount", f => f.Gt(1000))` | `{"attributes":{"amount":{"gt":1000}}}` |
| Büyük eşit | `.Where("attributes.age", f => f.Ge(18))` | `{"attributes":{"age":{"ge":18}}}` |
| Küçük | `.Where("attributes.amount", f => f.Lt(500))` | `{"attributes":{"amount":{"lt":500}}}` |
| Küçük eşit | `.Where("attributes.age", f => f.Le(65))` | `{"attributes":{"age":{"le":65}}}` |
| İçerir (case-insensitive) | `.Where("attributes.name", f => f.Like("Ada"))` | `{"attributes":{"name":{"like":"Ada"}}}` |
| İle başlar | `.Where("attributes.email", f => f.StartsWith("info"))` | `{"attributes":{"email":{"startswith":"info"}}}` |
| İle biter | `.Where("attributes.email", f => f.EndsWith("@x.com"))` | `{"attributes":{"email":{"endswith":"@x.com"}}}` |
| Liste içinde | `.Where("attributes.city", f => f.In("London", "Paris"))` | `{"attributes":{"city":{"in":["London","Paris"]}}}` |
| Liste dışında | `.Where("attributes.city", f => f.NotIn("Rome"))` | `{"attributes":{"city":{"nin":["Rome"]}}}` |
| Aralıkta (dahil) | `.Where("attributes.age", f => f.Between(18, 65))` | `{"attributes":{"age":{"between":[18,65]}}}` |
| Null / null değil | `.Where("attributes.phone", f => f.IsNull(false))` | `{"attributes":{"phone":{"isNull":false}}}` |
| Dizi içinde nesne | `.Where("attributes.participants", f => f.Includes(new { userId }))` | `{"attributes":{"participants":{"includes":{"userId":"..."}}}}` |

Notlar:

- `Includes`, bir JSON **dizisinin** elemanlarından birinin verilen kısmi objeyi içerip içermediğini kontrol eder (PostgreSQL `jsonb @>`). Yalnızca **liste sorgusu** özelliğidir — `First()/Last()` build aşamasında reddeder.
- Aralık operatörlerine tarihleri ISO-8601 string olarak geçin: `f.Ge("2026-07-01T00:00:00Z")`.

### Koşul birleştirme

**AND** — her üst seviye `Where` (ve `OrGroup`/`Not`) mantıksal AND olarak birleşir:

```csharp
InstanceQuery.Create()
    .Where("attributes.scopeGroup", f => f.Eq("bireysel-3"))
    .Where("currentState",          f => f.Eq("complete"))
// -> scopeGroup = "bireysel-3" AND currentState = "complete"
```

**OR** — `OrGroup` dallar alır; en az bir dal eşleşmelidir. Bir dal birden fazla koşul içerebilir; dal içinde AND'lenir:

```csharp
.OrGroup(
    q => q.Where("attributes.limitKey", f => f.Eq(p.limitKey))
          .Where("attributes.amount",   f => f.Eq(p.amount)),
    q => q.Where("attributes.scopeGroup", f => f.Eq(p.scopeGroup))
          .Where("attributes.scope",      f => f.Eq(p.scope)))
// -> (limitKey AND amount) OR (scopeGroup AND scope)
```

**NOT** — iç grubu olumsuzlar:

```csharp
.Not(q => q.Where("attributes.status", f => f.Eq("cancelled")))
```

**Aynı alanda birden fazla operatör** — zincirlenir, AND'lenir:

```csharp
.Where("attributes.age", f => f.Ge(18).Lt(65))
// -> age >= 18 AND age < 65
```

Gruplar serbestçe iç içe geçebilir; koşullar düz C# olduğu için `if` ile **koşullu olarak** da eklenebilir.

### Sıralama ve First/Last

```csharp
.OrderBy("createdAt")                            // artan
.OrderByDescending("attributes.startDateTime")   // azalan; iç içe attribute çalışır
```

- Hiçbir şey belirtilmezse varsayılan sıralama `createdAt` artan yönlüdür.
- `First()` etkin sıralamada en üstteki satırı, `Last()` en alttakini alır. "En yeni eşleşen instance" = `.OrderBy("createdAt").Last()` veya `.OrderByDescending("createdAt").First()` — aynı sonuç.
- Sayısal attribute'lar **sayısal** sıralanır (9 < 20 < 100), metin olarak değil.

### Tip semantiği (tekil çözümleme motoru)

`First()/Last()` motoru, geçilen operandın .NET tipine göre karşılaştırır:

| Geçilen operand | Nasıl karşılaştırılır |
|---|---|
| `Eq(30)`, `In(1, 2, 3)` — gerçek sayı/tarih | Tipli — `Eq(30)` saklanan `30.0` ile eşleşir |
| `Eq("123")`, `Eq("2026-04-27")` — string (sayı/tarih görünümlü olsa da) | **Metin** — ID ve kodlar için güvenli |
| `Gt("2026-07-01T00:00:00Z")`, `Between("2026-01-01", "2026-12-31")` | Aralık sınırları problanır: tarih benzeri string'ler timestamp, sayısal string'ler sayı olarak karşılaştırılır |
| `Gt("M")` — düz string | Metin — alfabetik aralıklar çalışır |

Pratik kural: **sayıları sayı, tarihleri ISO string, tanımlayıcıları string** olarak geçin.

### GroupBy ve Aggregation'lar (yalnız liste sorguları)

```csharp
var spec = InstanceQuery.Create()
    .Where("attributes.scopeGroup", f => f.Eq(scopeGroup))
    .GroupBy("attributes.limitKey")     // bir veya daha fazla alan
    .Sum("attributes.amount")           // aggregation'lar: Count(), Sum, Avg, Min, Max
    .Count()
    .Build();
```

- Gruplu sorgular instance yerine `GroupSummary` öğeleri döner.
- Gruplarken aggregation'lar groupBy'ın **içine** yerleşir; motorun desteklediği tek kombinasyon budur.
- `GroupBy` ve aggregation'lar `First()/Last()` ile **build aşamasında hata fırlatır** — liste özellikleridir.

### Build-time korumaları

| Kural | Sonuç |
|---|---|
| Sıfır koşulla `First()/Last()` | Hata — filtresiz tekil çözümlemeye izin verilmez |
| Sıfır koşulla `Build()` | Geçerli — liste/rapor için match-all olabilir |
| `First()/Last()` ile `Includes` | Hata — liste özelliği |
| `First()/Last()` ile `GroupBy`/aggregation | Hata — liste özelliği |
| Bilinmeyen kolon adı | Hata — kolonlar whitelist'lidir |
| Operatörsüz `Where` | Hata — en az bir operatör gerekli |

Değerler her zaman spec tarafından serialize edilir, asla string birleştirilmez — escaping ve injection sizin yerinize yönetilir.

### Tüketim noktaları

Aynı fluent dilin üç tüketim noktası vardır:

**1. Event Selector** — terminal `First()/Last()`. `action=transition` için payload'da key yokken `IEventMapping` içinde kullanılır. Detay: [Event-Driven Workflow'lar](/docs/how-to/event-driven-workflows).

**2. GetInstancesTask** — terminal `Build()` → `SetFilterSpec(...)` (**önerilen**). JSON yok, query string yok, endpoint URL'i yok; platform spec'i wire formatına kendisi çevirir. Aynı domain'e giden sorgular **in-process** çalışır. Detay ve örnek: [GetInstances Task → Fluent Filtreleme](/docs/components/tasks/get-instances#fluent-filtreleme-setfilterspec).

**3. DaprServiceTask** — terminal `Build()` → wire string'leri. Instances liste endpoint'i zaten GraphQL-stil filter string'leri kabul eder; spec bunları tip güvenli üretir:

```csharp
var spec = InstanceQuery.Create()
    .Where("status", f => f.Eq("A"))
    .OrderBy("attributes.startDateTime")
    .Build();

serviceTask.SetQueryString(
    "pageSize=100"
    + "&filter=" + Uri.EscapeDataString(spec.ToFilterJson())
    + "&sort="   + Uri.EscapeDataString(spec.ToSortJson()));
// Veya tek çağrıyla: serviceTask.SetQueryString(spec.ToQueryString(page: 1, pageSize: 100));
```

`InstanceQuerySpec` serializer'ları:

| Serializer | Ürettiği | Query parametresi |
|---|---|---|
| `ToFilterJson()` | GraphQL wire JSON filtresi (null = match-all) | `filter` |
| `ToSortJson()` | `{"fields":[{"field":"createdAt","direction":"desc"}]}` | `sort` |
| `ToGroupByJson()` | `{"fields":[...],"aggregations":{...}}` | `groupBy` |
| `ToAggregationsJson()` | Bağımsız aggregation'lar (yalnız groupBy yokken) | `aggregations` |
| `ToFilterRequestJson()` | Filtre veya groupBy/aggregation zarfı — `GetInstancesTask`'ın dahili kullandığı | `filter` |
| `ToQueryString(page, pageSize)` | Yukarıdakilerin tamamını içeren URL-encoded query string | hepsi |

**Hangisini kullanmalı?**

| Durum | Kullanın |
|---|---|
| Event transition, payload'da business key var | `InstanceKey` — selector gerekmez |
| Event transition, payload'da key yok | `Selector` + `First()/Last()` |
| Task instance listesine ihtiyaç duyuyor (yeni kod) | `GetInstancesTask` + `SetFilterSpec(query.Build())` |
| Task ham HTTP/Dapr liste endpoint'ini çağırmak zorunda (mevcut entegrasyonlar) | `DaprServiceTask` + `spec.ToFilterJson()/ToSortJson()/ToQueryString()` |

## En İyi Uygulamalar

### 1. Kompleks Sorgular için GraphQL Format Kullanın

GraphQL formatı daha okunabilir ve mantıksal operatörleri destekler.

**İyi:**
```json
{
  "and": [
    {"status": {"eq": "Active"}},
    {"attributes": {"amount": {"gt": "500"}}}
  ]
}
```

### 2. Daha İyi Performans için Spesifik Alanlar Kullanın

Mümkün olduğunda indekslenmiş Instance kolonlarını filtreleyin.

**Daha İyi Performans:**
```json
{"key": {"eq": "payment-12345"}}
```

**Daha Yavaş:**
```json
{"attributes": {"indekslenmemişAlan": {"eq": "değer"}}}
```

### 3. Okunabilirlik için Status İsimleri Kullanın

```json
{"status": {"eq": "Active"}}
```
şuna eşittir:
```json
{"status": {"eq": "A"}}
```

### 4. Analitik için Group By Kullanın

İstatistiklere ihtiyacınız olduğunda, tüm kayıtları çekmek yerine group by kullanın.

```json
{
  "groupBy": {
    "field": "attributes.status",
    "aggregations": {"count": true, "sum": "attributes.amount"}
  }
}
```

### 5. Daima Sayfalama Kullanın

Her zaman `page` ve `pageSize` parametrelerini kullanın:

```http
GET /banking/workflows/payment-workflow/instances?filter={...}&page=1&pageSize=20
```

<sup>New</sup> v0.0.94 — Liste sorguları artık **veritabanı tarafında sayfalanır**: runtime önce yalnızca kimlikleri (identity paging) seçer, ardından istenen sayfayı hydrate eder; önceden sonuç kümesi bellekte sayfalanıyordu. Yönlendirme `InstanceQueries` konfigürasyonu ile geri alınabilir (`IdentityPaging=true`, `LatestJoin=true`, `DisabledSchemas=[]`); devre dışı bırakmak fiziksel index'leri kaldırmaz.

---

## Hata Yönetimi

<sup>New</sup> v0.0.84 itibarıyla instance-query parsing **fail-closed** çalışır: runtime'ın tam olarak yazıldığı gibi çalıştıramadığı bir filtre, sıralama, groupBy veya aggregation **baştan reddedilir** (HTTP 400). Önceden bu tür girdiler sessizce yoksayılır ve sorgu yine de (genelde daha geniş bir sonuç kümesiyle) çalışırdı.

### Filtre hataları — `Validation:900011`

| Alt kod | Anlamı |
|---------|--------|
| `filter.unknownOperator` | Tanınmayan operatör — düzeltme ipucuyla birlikte döner (`gte`→`ge`, `lte`→`le`, `neq`/`notequals`→`ne`, `equals`→`eq`, `contains`→`like`, `notin`→`nin`, `null`→`isNull`) |
| `filter.unrecognizedFormat` | Bozuk/eksik JSON |
| `filter.unknownProperty` | Zarf içinde tanınmayan alan adı (`filter`, `groupBy`, `aggregations`, `orderBy` dışında) |
| `filter.noOperator` | Alan verilmiş ama operatör yok (`{"amount":{}}`) |
| `filter.emptyLogicalOperator` | Boş mantıksal operatör (`{"and":[]}`) |
| `filter.legacyNotAggregatable` | Legacy `field=operator:value` formatı groupBy/aggregation ile birlikte kullanılmış |
| `filter.valueTooLong` <sup>New</sup> v0.0.94 | Skaler filtre değeri **1000 karakterden** (decode sonrası .NET `string.Length`, UTF-16 birimi) uzun. Instance kolonları ve `attributes.*` için, iç içe/mantıksal koşullar ve aggregation zarfları dahil geçerlidir; `in` / `nin` / `between` operandları **tek tek** ölçülür (liste toplamı 1000'i aşabilir). Değer asla kesilmez; ayrı 5000 karakterlik toplam filtre limiti de geçerlidir. Konfigürasyonla gevşetilemez |

Desteklenen wire operatörleri: `between`, `endswith`, `eq`, `ge`, `gt`, `in`, `includes`, `isNull`, `le`, `like`, `lt`, `match`, `ne`, `nin`, `startswith`. `{}` ve `{"attributes":{}}` **geçerlidir** — boş filtre "kısıtlama yok" anlamına gelir.

### Sıralama hataları — `Validation:900012`

| Alt kod | Anlamı |
|---------|--------|
| `sort.invalidJson` | JSON olmayan değer — **`"-field"` kısayolu artık desteklenmez**, hiçbir zaman gerçek anlamda çalışmamıştı (sessizce yoksayılıyordu). JSON forma geçin: `sort={"field":"createdAt","direction":"desc"}` |
| `sort.invalidDirection` | `asc`/`desc` dışında bir değer |
| `sort.unknownField` | Tanınmayan Instance kolonu — JSON alanları için `attributes.` prefix'i gerekir |
| `sort.unsafePath` | `attributes.` sonrası her segment `^[a-zA-Z0-9_]+$` ile eşleşmeli |

`GetInstancesTask`'ta `"sort": "-CreatedAt"` gibi bir kısayol artık `Result.Fail` döner — error boundary tetiklenir ve `Abort` kuralı altında **instance `Faulted` olabilir**. Migrasyon: `"sort": "{\"field\":\"createdAt\",\"direction\":\"desc\"}"`.

Aynı şey <sup>New</sup> v0.0.94 `filter.valueTooLong` için de geçerlidir: `GetInstancesTask` operand uzunluğunu hem lokal hem uzak dispatch öncesinde doğrular; mapping veya fluent `InstanceQuery` ile üretilmiş 1000 karakterden uzun bir değer `Result.Fail` döner ve error boundary zincirine girer. Örnek `400` gövdesi:

```json
{
  "error": {
    "code": "Validation:900011",
    "message": "Value too long: 1001 characters. Maximum allowed: 1000",
    "validationErrors": [
      { "members": ["filter.attributes.reference.eq"], "message": "Value too long: 1001 characters. Maximum allowed: 1000" }
    ]
  }
}
```

`members`, hatalı operandın filtre içindeki yolunu (`filter.<alan>.<operatör>`) gösterir; alt kod (`filter.valueTooLong`) loglarda ve `GetInstancesTask` sonucunda taşınır, HTTP gövdesinde yalnızca mesaj yer alır.

### GroupBy / Aggregation hataları

`Validation:900013` (`InstanceGroupByInvalid`) ve `Validation:900014` (`InstanceAggregationInvalid`), sırasıyla geçersiz `groupBy` ve `aggregations` girdilerinde döner.

### Şema Filtre Doğrulama Hatası — `Validation:900010`

Master şemada **filtrelenemez** bir alan (`x-filterOperators` boş/yok) sorgulandığında veya alan için **izin verilmeyen bir operatör** kullanıldığında **`SchemaFilterValidationException`** fırlatılır. Aynı kural sıralama için `x-sortable` üzerinden geçerlidir. Bu, bir **master-schema policy** reddidir — yukarıdaki grammar hatalarından ayrıdır ve drift alarmı olarak loglanmaz. Bkz. [Şema-Tabanlı Filtrelenebilirlik ve Sıralama](#şema-tabanlı-filtrelenebilirlik-ve-sıralama).

<sup>New</sup> v0.0.108 Bir dizinin `items`'ı içindeki `x-masking` / `x-encryption` yolunda ya da onun bir atasında (dizinin kendisi dahil; `includes` bir elemanın parçasıyla eşleşir) filtre, sıralama, `groupBy` veya aggregation, `EnforceMasterSchemaFiltering` ne derse desin bu kodla reddedilir. Sorguda eleman konumu alan adı olarak kullanılamaz (her segment bir harfle başlamalı). Bkz. [Yetkilendirme → Field protection inside array items](/docs/concepts/authorization#field-protection-inside-array-items).

v0.0.100 öncesinde `x-filterOperators` içine sorgu token'ı (`ge`, `like` …) yazılmış bir şema publish ediliyor, ardından o alandaki her filtre bu hatayla reddediliyordu. <sup>New</sup> v0.0.100 ile bu durum sorgu anında değil **publish'te** yakalanır: `Field '<yol>': x-filterOperators value 'ge' is not a declaration name; declare 'gte'.` Tüm publish mesajları için bkz. [Şema beyanı ve sorgu token'ı](#şema-beyanı-ve-sorgu-tokenı).

:::note
Tüm red nedenleri tek seferde (en fazla 20 tanesi) döner — çağıran tek round-trip'te düzeltebilir.
:::

---

## Performans İpuçları

1. **Sayfalama Kullanın**: Daima `page` ve `pageSize` parametrelerini kullanın
2. **İndeksli Kolonlarda Filtreleyin**: Daha iyi performans için `key`, `status`, `createdAt` tercih edin
3. **Group By Alanlarını Sınırlayın**: Optimal performans için maksimum 2-3 alanda group by yapın
4. **Tarih Aralıklarını Akıllıca Kullanın**: Dar tarih aralıkları sorgu performansını artırır
5. **Büyük Veri Setlerinde Wildcard Aramadan Kaçının**: Mümkün olduğunda `like` yerine `startswith` veya `endswith` kullanın

:::tip[v0.0.86 — `attributes.*` eşitlik filtreleri artık indeksli]
`attributes.` altındaki alanlara **eşitlik** (`eq`) filtreleri `@>` containment predicate'i üretir; bu predicate'i karşılamak için `InstancesData.Data` üzerinde `IsLatest = true` koşullu, `jsonb_path_ops` opsiyonlu kısmi bir **GIN index** eklendi. Öncesinde her `attributes.*` eşitlik filtresi tam tablo taramasıydı.
:::

---

## İlgili Dökümanlar

- [Function API'leri](/docs/components/functions/built-in) - Yerleşik sistem fonksiyonları (State, Data, View)
- [Custom Functions](/docs/components/functions/custom) - Kullanıcı tanımlı fonksiyonlar
- [Instance Data](/docs/concepts/instance-data) - Instance veri yapısı ve yaşam döngüsü
- [Schema → Filtreleme & Sıralama Vocabulary'si](/docs/components/schema#filtreleme--sıralama-vocabularysi) - `x-filterOperators`, `x-sortable`, `x-displayFormat` tanımları
- [Schema Tanımı](/docs/how-to/view-consept/schema-tanimi) - tasarımcı bakışıyla `x-*` uzantıları