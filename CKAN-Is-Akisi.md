# CKAN İş Akışı

İzmir Açık Veri Portalı (`acikveri.bizizmir.com`) CKAN üzerinde çalışır. Kataloğa SDK, CLI ve MCP üzerinden aynı üç adımla erişilir: ara, incele, sorgula.

## Kavramlar

| Kavram | Örnek | Kullanıldığı yer |
| --- | --- | --- |
| Veri seti (`package`) | `name` slug'ı veya paket UUID'si | `getPackage`, `izmir-cli inspect`, `inspect_dataset` |
| Kaynak (`resource`) | Kaynak UUID'si (`resources[].id`) | `searchDatastore`, `izmir-cli datastore`, `query_datastore` |
| Alan (`field`) | `ILCE`, `ADI`, `TARIH` | `filters`, `fields`, `sort` |

Paket slug'ı ile kaynak UUID'si birbirinin yerine kullanılamaz. Yalnızca `datastore_active: true` olan kaynaklar Datastore üzerinden sorgulanabilir. CSV veya JSON biçiminde olmak tek başına yeterli değildir.

## SDK

```typescript
import { IzmirAPI } from "izmir-open-data-js";

const api = new IzmirAPI({ retry: true });

const arama = await api.ckan.searchPackages("otopark", { rows: 5 });
const paket = await api.ckan.getPackage(arama.results[0].name);
const kaynak = paket.resources.find((r) => r.datastore_active);

if (kaynak) {
    const sonuc = await api.ckan.searchDatastore(kaynak.id, {
        filters: { ILCE: "KONAK" },
        sort: "ADI asc",
        limit: 20,
    });
    console.log(sonuc.total, sonuc.records);
}
```

## CLI

```bash
set -euo pipefail
dataset=$(izmir-cli search otopark --format json | jq -er '.results[0].name')
resource_id=$(izmir-cli inspect "$dataset" --format json \
  | jq -er '[.resources[] | select(.datastore_active)][0].id')
izmir-cli datastore "$resource_id" --filter ILCE=KONAK --sort "ADI asc" --limit 20 --format json
```

## MCP

```text
search_datasets({ query: "otopark", limit: 5 })
inspect_dataset({ dataset: "<results[0].name>" })
query_datastore({ resource_id: "<resources[i].id>", filters: { ILCE: "KONAK" }, limit: 20 })
```

## İpuçları

- Katalog filtresi (`fq`, `--fq`, `--organization`, `--tag`) veri setlerini, Datastore filtresi (`filters`, `--filter`) kayıtları süzer.
- Alan adları büyük/küçük harfe duyarlıdır. Doğru adları `inspect` çıktısındaki `fields[].id` değerinden alın.
- Dağılım için `izmir-cli stats <resource_id> --by ILCE` veya MCP `summarize_datastore` kullanın.
- Tüm kaydı tek seferde almak için `api.ckan.dumpDatastore(id)` kullanılabilir. Büyük kaynaklarda sayfalı sorgu tercih edin.
