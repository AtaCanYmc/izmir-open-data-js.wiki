# Sorun Giderme

## `npm error could not determine executable to run`

`npx -y izmir-open-data-js` komutu bu hatayı verir; paket `izmir-cli` ve `izmir-mcp` olmak üzere iki çalıştırılabilir dosya içerir. Komut adını açıkça verin:

```bash
npx -y -p izmir-open-data-js izmir-mcp
npx izmir-cli get nobetcieczaneler
```

## `Cannot use import statement outside a module`

Paket yalnızca ESM olarak yayımlanır ve örnekler `import` sözdizimi kullanır. Kendi projenizde `package.json` dosyasına `"type": "module"` ekleyin veya dosyayı `.mjs` / `.mts` uzantısıyla çalıştırın.

## `npm warn EBADENGINE` veya CLI başlangıçta hata veriyor

Paket `engines.node` alanında `>=22.12.0` belirtir. CLI bağımlılığı `commander` da aynı sürümü ister. `node --version` çıktısını kontrol edin ve Node.js 22.12 veya üzerine geçin.

## `ApiError` (HTTP 5xx) veya `NetworkError`

Belediye servisleri zaman zaman yanıt vermez veya yavaşlar. Bu durum paket hatası değildir.

- Servis durumunu kontrol edin: `izmir-cli health`.
- Geçici hatalar için `retry: true` kullanın.
- Uzun bekleyen istekler için `timeoutMs` tanımlayın.

## HTTP 429

Sunucu hız sınırı uyguluyor. `retry` etkinse istemci `Retry-After` başlığına uyar. Tekrarlanan sorgular için `cache: true` kullanın.

## Tarayıcıda CORS hatası

CKAN istekleri tarayıcıda varsayılan olarak JSONP kullanır. `browserTransport: "fetch"` ayarlandıysa ve sunucu CORS başlığı döndürmüyorsa istek engellenir. `"jsonp"` veya `"fetch-first"` kullanın. OpenAPI (`openapi.izmir.bel.tr`) uç noktaları için CORS davranışı sunucuya bağlıdır; gerekirse kendi sunucu tarafı vekilinizi `fetch` seçeneğiyle bağlayın.

## `datastore` boş sonuç veya `Not found` döndürüyor

- Paket slug'ı değil, kaynak UUID'si verdiğinizden emin olun (`inspect` çıktısındaki `resources[].id`).
- Kaynağın `datastore_active: true` olduğunu kontrol edin.
- Filtre alan adlarının büyük/küçük harf yazımını `fields[].id` ile karşılaştırın.

Ayrıntılar için [[CKAN İş Akışı|CKAN-Is-Akisi]] sayfasına bakın.

## MCP `RESPONSE_TOO_LARGE`

Araç yanıtı 64 KiB sınırını aştı. Veri kesilmez; `limit` değerini düşürün veya `fields` ile daha az alan isteyin.

## MCP sunucusu istemcide görünmüyor

- Yapılandırma dosyasındaki JSON sözdizimini doğrulayın.
- İstemciyi tamamen kapatıp yeniden açın.
- Komutu terminalde çalıştırın: `npx -y -p izmir-open-data-js izmir-mcp` stderr'e başlangıç mesajı yazar ve stdin'i bekler.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) ile araç listesini kontrol edin.

## Hâlâ çözülmediyse

[Hata bildirimi](https://github.com/AtaCanYmc/izmir-open-data-js/issues/new/choose) açın. Paket sürümünü, Node.js sürümünü, çalıştırdığınız komutu ve hata çıktısını ekleyin. Güvenlik açıklarını [güvenlik politikası](https://github.com/AtaCanYmc/izmir-open-data-js/blob/main/SECURITY.md) üzerinden özel olarak bildirin.
