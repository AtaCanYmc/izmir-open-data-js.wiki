# SDK Kullanımı

Tam metot listesi için [Uç Nokta Referansı](https://github.com/AtaCanYmc/izmir-open-data-js/blob/main/docs/ENDPOINTS.md) sayfasına bakın.

## İstemci oluşturma

```typescript
import { IzmirAPI } from "izmir-open-data-js";

const api = new IzmirAPI({
    cache: true, // 5 dakika TTL, en fazla 500 kayıt
    retry: true, // 3 deneme, üstel bekleme ve jitter
    timeoutMs: 8000,
});
```

`IzmirAPI` 35 ad alanı sunar (`api.eshot`, `api.izsu`, `api.ckan` ve diğerleri). Önbellek, retry ve zaman aşımı varsayılan olarak kapalıdır.

| Seçenek | Tür | Davranış |
| --- | --- | --- |
| `cache` | `boolean \| MemoryCacheOptions \| CacheProvider` | `true`: bellek içi TTL önbelleği. `{ defaultTtlMs, maxItems }` veya kendi `CacheProvider` uygulamanız. |
| `retry` | `boolean \| RetryConfig` | `retries`, `baseDelayMs`, `maxDelayMs`, `jitter`, `statusCodes`, `maxRetryAfterMs`. HTTP 429/503 `Retry-After` başlığına uyar. |
| `timeoutMs` | `number` | Tüm isteklerin varsayılan zaman aşımı. |
| `fetch` | `FetchLike` | Proxy, test veya özel çalışma ortamı için `fetch` uygulaması. |
| `browserTransport` | `"jsonp" \| "fetch" \| "fetch-first"` | Tarayıcıda CKAN istek yöntemi. Varsayılan `"jsonp"`. |
| `responseValidator` | `ResponseValidator` | Tüm yanıtlar için çalışma zamanı doğrulayıcısı. |
| `logger`, `interceptors` | | İstek, yanıt ve hata yaşam döngüsü kancaları. |

## İstek bazlı seçenekler

CKAN metotları son argüman olarak `RequestOptions` alır:

```typescript
const controller = new AbortController();

const paketler = await api.ckan.listPackages(undefined, {
    timeoutMs: 3000,
    signal: controller.signal,
    cache: "reload", // "default" | "no-cache" | "reload"
});
```

## Hata yönetimi

Tüm hatalar `IzmirError` sınıfından türer ve `code` alanı taşır.

| Sınıf | `code` | Ne zaman |
| --- | --- | --- |
| `ApiError` | `HTTP_CLIENT_ERROR`, `HTTP_SERVER_ERROR` | Sunucu 2xx dışı yanıt döndürdüğünde. `status`, `isClientError`, `retryAfterMs` alanlarını taşır. |
| `TimeoutError` | `TIMEOUT` | `timeoutMs` aşıldığında. |
| `NetworkError` | `NETWORK_ERROR` | DNS, bağlantı veya TLS hatasında. |
| `AbortError` | `ABORTED` | `AbortSignal` ile iptal edildiğinde. |
| `ValidationError` | `VALIDATION_ERROR` | Yanıt doğrulayıcısı veriyi reddettiğinde. Geçersiz yanıt önbelleğe yazılmaz. |

```typescript
import { ApiError, TimeoutError } from "izmir-open-data-js";

try {
    await api.izsu.getBarajDolulukOranlari();
} catch (error) {
    if (error instanceof TimeoutError) {
        console.error("Zaman aşımı:", error.timeoutMs);
    } else if (error instanceof ApiError) {
        console.error("HTTP", error.status);
    } else {
        throw error;
    }
}
```

## Büyük Datastore kaynaklarını sayfalama

`paginateDatastore` bir `IzmirClient` alır ve sayfaları sırayla üretir:

```typescript
import { IzmirClient, paginateDatastore } from "izmir-open-data-js";

const client = new IzmirClient({ retry: true });

for await (const sayfa of paginateDatastore(client, "<resource_id>", { pageSize: 100, maxItems: 1000 })) {
    console.log(sayfa.length);
}
```

Tek kaynak için akıcı sorgu oluşturucu da kullanılabilir: `api.ckan.query(id).where(...).sort(...).fetchAll({ batchSize, maxRecords })`.

## Koordinatlar ve GeoJSON

Belediye servisleri koordinatları farklı alanlarda döndürür (`ENLEM`/`BOYLAM`, `LokasyonX`/`LokasyonY`). `toGeoJSON` bu kayıtları RFC 7946 `FeatureCollection` biçimine çevirir:

```typescript
import { toGeoJSON } from "izmir-open-data-js";

const meydanlar = await api.cografi.getMeydanlarList();
const geojson = toGeoJSON(meydanlar);
```

## Testlerde kullanım

`createMockClient` global `fetch` değiştirmeden deterministik yanıtlar üretir:

```typescript
import { createMockClient } from "izmir-open-data-js";

const { client, calls } = createMockClient([
    { match: "package_list", response: { json: { success: true, result: ["ornek-veri-seti"] } } },
]);
```
