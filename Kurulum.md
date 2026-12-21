# Kurulum

## Gereksinimler

| Ortam | Gereksinim |
| --- | --- |
| Node.js | `>=22.12.0` (`package.json` `engines.node`). CI 22.x ve 24.x sürümlerinde çalışır. |
| Modül biçimi | Yalnızca ESM. Projede `"type": "module"` veya `.mjs` / `.mts` kullanın. |
| Tarayıcı | ESM destekli paketleyici (Vite, webpack, esbuild ve benzerleri). |
| Ağ | Belediye servislerine (`openapi.izmir.bel.tr`, `acikveri.bizizmir.com`) HTTPS erişimi. API anahtarı gerekmez. |

## SDK

```bash
npm install izmir-open-data-js
# veya
pnpm add izmir-open-data-js
yarn add izmir-open-data-js
```

```typescript
import { IzmirAPI } from "izmir-open-data-js";

const api = new IzmirAPI();
const eczaneler = await api.eczaneler.getNobetciList();
```

## CLI

Homebrew (macOS / Linux) `izmir-cli` ve kısa ad `izmir` komutlarını kurar:

```bash
brew install AtaCanYmc/tap/izmir-cli
izmir get nobetcieczaneler
```

npm ile global kurulum veya kurulumsuz çalıştırma:

```bash
npm install -g izmir-open-data-js
izmir-cli search otopark

npx izmir-cli search otopark
```

Kabuk tamamlama için ilgili satırı kabuk yapılandırmanıza ekleyin:

```bash
# ~/.bashrc
source <(izmir-cli completion bash)

# ~/.zshrc (compinit sonrasına)
source <(izmir-cli completion zsh)

# fish
izmir-cli completion fish > ~/.config/fish/completions/izmir-cli.fish
```

## MCP sunucusu

Paket iki çalıştırılabilir dosya içerir (`izmir-cli`, `izmir-mcp`). `npx` ile çalıştırırken `-p` ile paketi, ardından komut adını verin:

```bash
npx -y -p izmir-open-data-js izmir-mcp
```

İstemci yapılandırması için [[MCP Kurulumu|MCP-Kurulumu]] sayfasına bakın.
