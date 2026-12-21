# CLI Tarifleri

Komut ve seçenek referansı için [CLI Dokümantasyonu](https://github.com/AtaCanYmc/izmir-open-data-js/blob/main/docs/CLI.md) sayfasına bakın. Örnekler `jq` gerektirir.

## Çıktı biçimleri

| Biçim | Kullanım |
| --- | --- |
| `table` | Varsayılan. Etkileşimli kullanım, ilk 6 sütun. |
| `json` | Tam sonuç. `--compact` tek satır yazar. |
| `csv` | RFC 4180. Elektronik tabloya aktarma. |
| `ndjson` | Satır başına bir kayıt (`health` ve akış çıktıları). |

Veri stdout'a, hata mesajları stderr'e yazılır. Çıkış kodları: `0` başarı, `1` upstream veya ağ hatası, `2` geçersiz argüman.

## Nöbetçi eczaneleri CSV dosyasına yazma

```bash
izmir-cli get nobetcieczaneler --format csv > nobetci-eczaneler.csv
```

## Hastanelerin adlarını listeleme

```bash
izmir-cli get cbs/hastaneler --format json | jq -r '.onemliyer[].ADI'
```

## Bir kurumun veri setlerini listeleme

```bash
izmir-cli search "" --organization izelman-a-s --limit 50 --format json | jq -r '.results[].name'
```

## İlçeye göre kayıt dağılımı

```bash
izmir-cli stats <resource_id> --by ILCE
```

## Servis sağlığını izleme

```bash
izmir-cli health --format json --timeout 5000
```

Komut, belediye OpenAPI ve CKAN servislerinin yanıt süresini ve beklenen alanlardaki değişiklikleri (şema kayması) raporlar. Genel durum `unhealthy` olduğunda komut `1` koduyla çıkar; zamanlanmış görevlerde bu kodla uyarı üretilebilir. `degraded` durumu `0` ile çıkar.

## Uzun istekleri sınırlama

```bash
izmir-cli datastore <resource_id> --limit 100 --timeout 10000 --format json
```

`Ctrl+C` (`SIGINT`) etkin istekleri iptal eder.
