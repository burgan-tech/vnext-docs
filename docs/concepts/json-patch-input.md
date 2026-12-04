---
id: json-patch-input
title: updateData için JSON Patch Girdisi
sidebar_label: JSON Patch Girdisi
description: RFC 6902 JSON Patch dokümanı alan bir updateData transition'ı — tanımlama, istek şekli, nesne ve dizilerde add / remove / replace, alan güvenliği, sync ve async sonuçlar, retry ve hata kodları
---

# `updateData` için JSON Patch Girdisi

<sup>New</sup> v0.0.109 ([vnext#1233](https://github.com/burgan-tech/vnext/issues/1233))

Her transition gövdesi instance verisine **merge** edilir: gönderdiğiniz key üzerine yazar, göndermediğiniz key
kalır, bir dizi bütünüyle değiştirilir ve bir `null` mevcut bir key'i asla temizlemez. Bu yüzden merge üç yaygın
isteği ifade edemez: *bu key'i sil*, *bu değeri `null` yap* ve *bu listenin yalnızca 2. elemanını değiştir*.

Bir workflow, **`updateData`** transition'ının bunun yerine bir [RFC 6902](https://www.rfc-editor.org/rfc/rfc6902)
**JSON Patch** dokümanı almasını tanımlayabilir. Operasyonlar, yazma anında, instance'ın satır kilidi altında saklı
veriye uygulanır — istemcinin daha önce okuduğu bir kopyaya asla.

Özellik **flow başına opt-in**'dir. Tanımlamayan bir flow birebir eskisi gibi davranır; diğer her transition
merge'ü korur.

## Tanımlama

```json
"updateData": {
  "key": "update",
  "target": "$self",
  "triggerType": 0,
  "versionStrategy": "Minor",
  "labels": [{ "language": "tr", "label": "Güncelle" }],
  "inputFormat": { "type": "json-patch", "scope": "/documents" }
}
```

| Alan | Kural |
| --- | --- |
| `inputFormat.type` | `merge` (varsayılan, `inputFormat`'ı hiç yazmamakla aynı) ya da `json-patch`. |
| Nerede | `json-patch` yalnız `updateData`'da kabul edilir; `mapping` ya da `output` bloğu ile birlikte asla: patch gönderildiği gibi uygulanır. |
| `inputFormat.scope` | Opsiyonel. camelCase key biçiminde bir JSON Pointer (`/documents`, `/profile/address`); her operasyonun `path`'i bunun **kesinlikle içinde** olmalıdır. Kök `""` olamaz. |

Transition `schema`'sı anlamını korur: operasyon listesini değil, **sonucu** çağıranın gördüğü haliyle doğrular
(çağırandan gizlenen alanlar çıkarılmış; `scope` varsa yalnız scope'taki alt ağaç).

## Patch gönderme

```http
PATCH /api/v1/{domain}/workflows/{flow}/instances/{instance}/transitions/update?sync=true
Content-Type: application/json-patch+json

[
  { "op": "replace", "path": "/documents/0/title", "value": "Pasaport (yenilendi)" },
  { "op": "remove",  "path": "/documents/2" },
  { "op": "add",     "path": "/documents/-", "value": { "title": "Fatura" } }
]
```

- Gövde dizinin **kendisidir** — `{ "attributes": [ … ] }` değil ve `x-vnext-payload-mode: raw` ile değil. Bunlar
  `400` `Instance:100064` ile reddedilir.
- `Content-Type: application/json-patch+json` kabul edilir ama zorunlu değildir; `application/json` da çalışır. Merge
  gövdesi okuyan bir transition'a bu media type ile gelen istek `415` `Instance:100062` ile reddedilir — merge
  kullananlar için tek değişiklik budur: yanlışlıkla `application/json-patch+json` etiketiyle gönderilen bir merge gövdesi
  önceden JSON olarak okunuyordu. Diğer bütün media type'lar eskisi gibi okunur.
- `sync=true` ve `sync=false` ikisi de çalışır.

## Operasyonlar

Yalnız **`add`**, **`remove`** ve **`replace`**. `test`, `move` ve `copy` reddedilir (`400` `Instance:100059`).

| Operasyon | Nesne üyesinde | Dizi elemanında |
| --- | --- | --- |
| `add` | Üyeyi oluşturur (varsa üzerine yazar). Ebeveyn mevcut olmalıdır. | `/list/2` 2. indekse ekler ve gerisini kaydırır; `/list/-` sona ekler. |
| `remove` | Üye mevcut olmalıdır. | 2. elemanı siler ve gerisini kaydırır. |
| `replace` | Üye mevcut olmalıdır. | Eleman mevcut olmalıdır. |

- Operasyonlar **sırayla, ya hep ya hiç** çalışır: biri uymazsa hiçbir şey yazılmaz.
- Mevcut olmayan bir hedef (ya da `add` için olmayan ebeveyn; sonu aşan indeks) RFC'nin istediği gibi **`409`**
  `Instance:100060`'tır.
- `"value": null` `null` saklar. Bir değeri temizlemenin yolu budur; `remove` key'i siler.
- **İndeksler, yazma anında saklı dizideki konumlardır.** Aynı listeyi başka yazanlar değiştirebiliyorsa, daha önce
  okuduğunuz bir indeks başka bir elemanı gösterebilir. Bu sürümde `test` operasyonu ve `If-Match` yoktur: eşzamanlı
  düzenleme önemliyse böyle bir listeyi id ile anahtarlanmış bir nesne olarak modelleyin.

### RFC'nin üstüne eklenen kurallar

| Kural | Ret |
| --- | --- |
| Doküman başına en fazla 100 operasyon (ortam bazında ayarlanabilir, asla 1000'in üstünde değil). | `400` `Instance:100059` |
| Bir `path` en fazla 1 KiB ve 32 segment. | `400` `Instance:100059` |
| Kök `""` asla hedef olamaz — instance verisi asla bütünüyle değiştirilmez. | `400` `Instance:100059` |
| Path segmentleri saklı camelCase biçimindedir (`firstName`, `FirstName` değil). | `400` `Instance:100059` |
| `scope` varsa her path kesinlikle onun içindedir. | `400` `Instance:100059` |

Hata yanıtları **operasyon indeksini ve path'ini** söyler, asla bir değeri değil.

## Alan güvenliği

Bir çağıranın neyi patch'leyebileceği, operasyonlardan ve master şema kurallarından **hiçbir veri okunmadan önce**
belirlenir; bu yüzden bir ret, alanın var olup olmadığı hakkında bir şey söylemez. Retler `400` `Instance:100061`'dir.

| Alan kuralı | Bir patch şunu yapabilir | Bir patch şunu yapamaz |
| --- | --- | --- |
| Çağıranın sahip olmadığı `x-roles` | — | alana, altındaki her şeye ya da onu içeren herhangi bir container'a dokunmak — item'ları böyle bir alan taşıyan bir listeye ekleme ve listeden silme dahil |
| Çağıranın muaf olmadığı `x-masking` | maskeli alanın kendisinin üzerine yazmak ya da onu silmek | onu içeren bir container'ı değiştirmek (çağıranın yalnız maskeli gördüğü bir değerin üzerine yazar) |
| `x-encryption` (`encrypt` / `hash`) | yazmak — değer yazılırken şifrelenir ya da hash'lenir | — |
| `x-storage`, `x-computed` | — | alana herhangi bir şekilde dokunmak |

Maskeli ya da şifreli bir alana dokunan bir yazma, sonuç saklı veriyle aynı olsa bile **her zaman yeni bir veri
versiyonu oluşturur** — böylece versiyon geçmişi tahmin edilen bir değeri asla doğrulamaz.

## Hangi durumda ne olur

| Durum | `sync=true` | `sync=false` |
| --- | --- | --- |
| Patch hatalı, izinsiz ya da veriye uymuyor | Hata döner (400 / 409); hiçbir şey değişmez | Aynı kontrol istek **kabul edilmeden önce** çalışır: hata döner ve hiçbir şey kuyruğa girmez |
| Veri, kabul ile yazma arasında değişti ve patch artık uymuyor | — | Patch **atlanır**: veri değişmez, transition başarısız olarak kaydedilir, bir uyarı loglanır ve o transition'ın geri kalanı (`onExecute` task'ları, otomatik transition'lar) çalışmaz. Instance **fault olmaz**. |
| Platform yazamıyor (veritabanı, altyapı) | `503` `Instance:100066`; hiçbir şey yazılmaz | Yukarıdaki gibi başarısız olarak kaydedilir |
| Başarı | Yeni veri döner | `202`; veriyi job yazar |

Başarılı bir patch'ten sonra transition'ın geri kalanı **sonuçla** çalışır: `onExecute` task'ları, otomatik
transition kuralları ve sync yanıt yeni veriyi görür. Transition geçmişi operasyonları gönderildiği gibi tutar;
flow'un alan kuralları olan bir master şeması varsa geçmiş yanıtı bu gövdeyi göstermez.

Yazma anında reddedilen bir patch **instance'ı asla fault etmez**. Başarısız bir JSON Patch `updateData`'nın
`retry`'ı **gövde almaz** — patch, hop çalıştığında zaten uygulanmıştır — ve bir gövde `400` `Instance:100064` ile
reddedilir. Boş bir `attributes` nesnesi (`{ "attributes": {} }`) gövde sayılmaz.

## Hata kodları

| Kod | HTTP | Anlamı |
| --- | --- | --- |
| `Instance:100059` | 400 | Hatalı doküman ya da operasyon, desteklenmeyen `op`, bir limit, hedef olarak kök, camelCase olmayan path, `scope` dışı; ya da sonuç transition veya master şemaya uymuyor |
| `Instance:100060` | 409 | Bir operasyon mevcut veriye uymuyor (olmayan hedef, aralık dışı indeks) |
| `Instance:100061` | 400 | Çağıranın gönderemeyeceği bir operasyon (alan güvenliği) |
| `Instance:100062` | 415 | `application/json-patch+json`, merge gövdesi okuyan bir transition'a gönderildi |
| `Instance:100063` | 400 | JSON Patch girdisi bu ortamda kapalı |
| `Instance:100064` | 400 | Patch üst seviye dizi gövdesi değil (envelope, raw mod) ya da retry bir gövde taşıyor (boş bir `attributes` nesnesi gövde sayılmaz) |
| `Instance:100065` | 503 | Master şema okunamıyor, alan kuralları bilinmiyor — tekrar deneyin |
| `Instance:100066` | 503 | Yazma platform kaynaklı bir nedenle başarısız oldu; hiçbir şey yazılmadı — tekrar deneyin |

`json-patch` tanımlamayan herhangi bir transition'a gönderilen bir dizi, eskisi gibi `400` `Instance:100058` ile
reddedilir.

## Yapılandırma

| Key | Varsayılan | |
| --- | --- | --- |
| `WorkflowExecution:InstanceDataWrite:JsonPatchInput` | `true` | Anahtar. `false` her JSON Patch isteğini reddeder (`Instance:100063`); asla merge olarak okunmaz. |
| `WorkflowExecution:InstanceDataWrite:JsonPatchMaxOperations` | `100` | Doküman başına en fazla operasyon (1–1000). |

## İlgili

- [Instance Data](./instance-data) — versiyonlama ve merge modeli
- [Workflow → updateData](/docs/components/workflow#updatedata-reserve-transition)
- [Şema rolleri](./schema-roles) — `x-roles`, `x-masking`, `x-encryption`
