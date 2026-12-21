# MCP Kurulumu

`izmir-mcp`, stdio üzerinden çalışan bir Model Context Protocol sunucusudur. Araç şemaları ve sınırlar için [MCP Dokümantasyonu](https://github.com/AtaCanYmc/izmir-open-data-js/blob/main/docs/MCP.md) sayfasına bakın.

## Başlatma komutu

Paket iki çalıştırılabilir dosya içerdiği için `npx` çağrısında `-p` ile paket adı, ardından `izmir-mcp` verilmelidir:

```bash
npx -y -p izmir-open-data-js izmir-mcp
```

Global kurulumda doğrudan `izmir-mcp` çalıştırılabilir.

## Claude Desktop

`claude_desktop_config.json` (macOS: `~/Library/Application Support/Claude/`, Windows: `%APPDATA%\Claude\`):

```json
{
  "mcpServers": {
    "izmir-open-data": {
      "command": "npx",
      "args": ["-y", "-p", "izmir-open-data-js", "izmir-mcp"]
    }
  }
}
```

## Cursor

Proje kökünde `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "izmir-open-data": {
      "command": "npx",
      "args": ["-y", "-p", "izmir-open-data-js", "izmir-mcp"]
    }
  }
}
```

## Claude Code

```bash
claude mcp add izmir-open-data -- npx -y -p izmir-open-data-js izmir-mcp
```

## Yerel derleme

```json
{
  "mcpServers": {
    "izmir-open-data": {
      "command": "node",
      "args": ["/MUTLAK/YOL/izmir-open-data-js/dist/mcp/index.js"]
    }
  }
}
```

## Araçlar

| Araç | Amaç |
| --- | --- |
| `search_datasets` | CKAN kataloğunda arama. |
| `inspect_dataset` | Veri setinin kaynakları ve alan şemaları. |
| `query_datastore` | Datastore kayıtlarını filtreleme, sıralama, sayfalama. |
| `find_nearby_stops` | Koordinata en yakın ESHOT durakları. |
| `summarize_datastore` | Kayıt sayısı, alan şeması ve değer dağılımı. |
| `list_endpoints` | SDK metotlarının listesi. |
| `call_endpoint` | SDK metodunu sıralı argümanlarla çağırma. |

## Örnek istemler

- "Konak'taki otoparkların kapasitelerini listele."
- "38.4192, 27.1287 koordinatına en yakın 5 otobüs durağı hangileri?"
- "Bugünkü nöbetçi eczaneleri ilçelere göre grupla."

## Kontrol

Sunucunun çalıştığını MCP Inspector ile doğrulayabilirsiniz:

```bash
npx @modelcontextprotocol/inspector npx -y -p izmir-open-data-js izmir-mcp
```
