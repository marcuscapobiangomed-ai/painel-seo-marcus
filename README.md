# Painel SEO do Marcus — TheBiker Blog

Painel executivo, responsivo e compartilhável (`noindex,nofollow`) para acompanhar a evolução semanal, mensal e trimestral do **TheBiker Blog** no Google, Bing, Inteligências Artificiais (Copilot/ChatGPT/Perplexity/Google) e Microsoft Clarity.

- **Link ao vivo:** https://marcuscapobiangomed-ai.github.io/painel-seo-marcus/
- **Projeto principal:** https://github.com/marcuscapobiangomed-ai/thebikerblog
- **Plano de continuidade completo:** veja `docs/HANDOFF-CONTINUIDADE.md` no repositório `thebikerblog`.

## Último corte publicado (25/12/2026)
- **33 artigos publicados** (com fotos HD oficiais da `thebikershop.com.br` — Dia 1/30: `presente-de-natal-para-ciclista-2026`, 10 itens `InStock` com UTM padronizada, IndexNow HTTP 200)
- **Plano de 30 dias sincronizado** em `bot/editorial-campaign.json` (29 pautas futuras planejadas + 6 reservas)
- **Identidade visual 100% alinhada à loja oficial:** logo `thebiker / B L O G` e favicon `tb` oficiais, redesign de `/sobre/` e 7 páginas `legal/*`, auditoria visual 20/20 (P0/P1/P2 resolvidos) e rodapé compacto
- **11 lançamentos Scott 2026/2027** revalidados em 22/12 (`8 InStock`, `3 OutOfStock`)
- **42 páginas indexadas** no Google (vs 11 no baseline)
- **Citações em IA:** Bing/Copilot `8` citações + GA4 `2` visitas via IA; auditoria 22/12 (`11/20` = 55%: Perplexity `4/5`, ChatGPT `1/5`, Google/Vertex `6/10`); checagem 24/12 (`2/5`); checagem 25/12 (Google/Vertex **`3/5` = 60%**, incluindo o guia UT800 de 22/12)
- **Aprendizado do Dia 1:** validar `HTTP 200` + `InStock` no primeiro bloco `Product` JSON-LD e resolução mínima `800×800 px` da fonte antes de redigir/publicar evita links 404/esgotados, captura acidental do carrossel de relacionados e fotos de baixa resolução
- **Rastreamento expandido de IAs** (ChatGPT, Claude, DeepSeek, Gemini, Perplexity, Copilot, Grok e Mistral) com **bloqueio de tráfego interno/testes** (`?internal_traffic=1` + `navigator.webdriver`) e `STORAGE_KEY` em `v11`
- **Quick Backs** em `23,53%` (30d) / `44,44%` (7d) e **LCP** em `796 ms` (vs `3.120 ms`)

## Como atualizar no novo PC
```bash
gh repo clone marcuscapobiangomed-ai/painel-seo-marcus
```
Edite os registros de `DEFAULT_DATA` em `index.html` (lembre de subir `STORAGE_KEY` se quiser forçar atualização do cache local do navegador) e dê `git push origin main`.
