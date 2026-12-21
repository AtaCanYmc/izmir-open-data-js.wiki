# Katkı ve Sürüm Süreci

Ayrıntılı kurallar: [CONTRIBUTING.md](https://github.com/AtaCanYmc/izmir-open-data-js/blob/main/CONTRIBUTING.md).

## Geliştirme ortamı

```bash
git clone https://github.com/AtaCanYmc/izmir-open-data-js.git
cd izmir-open-data-js
npm ci
make check   # build + lint + test
```

## Testler

| Komut | Kapsam |
| --- | --- |
| `npm test` | Çevrimdışı birim testleri. `fetch` mock'lanır, ağ isteği yapılmaz. |
| `npm run test:coverage` | Kapsam raporu. |
| `LIVE_API_TESTS=1 npm run test:live` | Belediye servislerine canlı istek gönderen entegrasyon testleri. Upstream hataları paket regresyonu sayılmaz. |
| `npx tsc --noEmit` | Tip denetimi (CI ile aynı). |

## Yeni uç nokta ekleme

1. `src/endpoints/<ad>.ts` dosyasını mevcut modül kalıbıyla oluşturun ve yanıt arayüzlerini aynı dosyada dışa aktarın.
2. `src/index.ts` içinde içe aktarın, `public readonly <ad>;` alanını ekleyin ve yapıcıda bağlayın.
3. `tests/api.test.ts` rota sözleşme listesine çağrıyı ekleyin.
4. `docs/ENDPOINTS.md` dosyasını güncelleyin ve `npm run site:build` çalıştırın.

MCP `list_endpoints` yeni metotları otomatik bulur.

## Commit ve dal kuralları

- Conventional Commits: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.
- Dal önekleri: `feat/`, `fix/`, `docs/`, `chore/`. PR hedefi `main`.
- Kod yorumları, hata mesajları ve dokümantasyon Türkçedir. Upstream alan adları (`ENLEM`, `BOYLAM`, `ILCE`) değiştirilmez.

## Sürüm yayını

1. `main` dalına birleşen commit'lerden release-please bir sürüm PR'ı açar ve `CHANGELOG.md` dosyasını günceller.
2. Sürüm PR'ı birleştiğinde etiket oluşturulur ve npm'e OIDC trusted publishing ile `--provenance` bayrağıyla yayımlanır.
3. Homebrew formülü (`Formula/`) npm tarball adresi ve `sha256` değeriyle ayrıca güncellenir.

`package.json` sürümünü veya `CHANGELOG.md` dosyasını elle değiştirmeyin.
