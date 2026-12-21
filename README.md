# Painel SEO do Marcus — TheBiker Blog

Painel executivo, responsivo e compartilhável (`noindex,nofollow`) para acompanhar a evolução semanal, mensal e trimestral do **TheBiker Blog** no Google, Bing, Inteligências Artificiais (Copilot/ChatGPT) e Microsoft Clarity.

- **Link ao vivo:** https://marcuscapobiangomed-ai.github.io/painel-seo-marcus/
- **Projeto principal:** https://github.com/marcuscapobiangomed-ai/thebikerblog
- **Plano de continuidade completo:** veja `docs/HANDOFF-CONTINUIDADE.md` no repositório `thebikerblog`.

## Último corte publicado (20/12/2026)
- **29 artigos publicados** (com fotos HD oficiais da `thebikershop.com.br`)
- **11 lançamentos Scott 2026/2027** verificados no catálogo `/bikes/`
- **42 páginas indexadas** no Google (vs 11 no baseline)
- **8 citações de IA** no Bing/Copilot (vs 0) + **2 visitas via IA** no GA4 (`ai_referral_visit`)
- **Rastreamento expandido de IAs** (ChatGPT, Claude, DeepSeek, Gemini, Perplexity, Copilot, Grok e Mistral) com **bloqueio de tráfego interno/testes** (`?internal_traffic=1` + `navigator.webdriver`) e `STORAGE_KEY` em `v7`
- **Quick Backs** em `23,53%` (30d) / `44,44%` (7d) e **LCP** em `796 ms` (vs `3.120 ms`)

## Como atualizar no novo PC
```bash
gh repo clone marcuscapobiangomed-ai/painel-seo-marcus
```
Edite os registros de `DEFAULT_DATA` em `index.html` (lembre de subir `STORAGE_KEY` se quiser forçar atualização do cache local do navegador) e dê `git push origin main`.
