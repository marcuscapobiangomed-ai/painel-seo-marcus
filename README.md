# Painel SEO do Marcus — TheBiker Blog

Painel executivo, responsivo e compartilhável (`noindex,nofollow`) para acompanhar a evolução semanal, mensal e trimestral do **TheBiker Blog** no Google, Bing, Inteligências Artificiais (Copilot/ChatGPT/Perplexity/Google) e Microsoft Clarity.

- **Link ao vivo:** https://marcuscapobiangomed-ai.github.io/painel-seo-marcus/
- **Projeto principal:** https://github.com/marcuscapobiangomed-ai/thebikerblog
- **Plano de continuidade completo:** veja `docs/HANDOFF-CONTINUIDADE.md` no repositório `thebikerblog`.

## Último corte publicado (30/12/2026)
- **Dia 5/30 — Retrospectiva 2026 100% concluído (GSC + Bing + visual QA) + painel `v22`** (relatório semanal base em `docs/operations/seo-weekly-2026-12-25.md` no repo `thebikerblog`)
- **37 artigos publicados** (com fotos HD oficiais da `thebikershop.com.br` — **Dia 5/30:** `retrospectiva-thebiker-2026-mais-lidos`, deploy `52616085324` / `d9680193`, **97 URLs** no sitemap, **IndexNow HTTP 200 (97 URLs)**, **Chrome visual QA OK** (`14/14` imagens, `0` erros console, `0/33` falhas de rede, `44/44` links `#990000`), **GSC: `Indexação solicitada`** (30/12), **Bing URL Submission: enviado** (30/12 10:47, quota 99/100), **19 links internos (17 únicos)** + **11 links UTM `thebikershop.com.br`** + 5 automáticos, buffer **26 pautas + 6 reservas**; **Dia 4/30:** `pneu-verao-chuva-largura-pressao-tubeless`, deploy `52331472178`; **Dia 2/30:** `revisao-bike-viagens-fim-de-ano`; **Dia 1/30:** `presente-de-natal-para-ciclista-2026`)
- **Aprendizado do Dia 5:** checar a distância de Hamming do `perceptualHash` contra os manifests existentes antes de gerar ativos evitou falha de deduplicação (`Spark RC Team Issue 2026` colidiu em distância `1 ≤ 3` com `sag-spark-rc-ajuste-preciso`; `Addict Gravel 30 2026` manteve distância `14`). Também confirmamos que `sinalizador-traseiro-radar-garmin-varia-rtl515` ainda entrega `600×600 px` via `-1024-1024.webp` (usado apenas na tabela/texto).
- **Aprendizado do Dia 4:** combinar match de slug no JSON-LD `mainEntity` + `sharp` + checagem do `thebiker-media-catalog.json` evitou 4 ativos sub-HD/OutOfStock e garantiu `100/100` no gate visual; além disso, `readableText` em `bot/src/validation/editorial-text-quality.js` passou a ignorar alvos de URLs markdown (deploy `52335188253`).
- **Aprendizado do Dia 2:** em páginas Nuvemshop (`thebikershop.com.br`), validar `mainEntityOfPage`/URL do bloco JSON-LD `@type: Product` (para ignorar carrossel de relacionados) **e** dimensões reais via `sharp` (pois URLs `-1024-1024.webp` podem entregar assets `< 800×800 px`) antes de redigir garante preço/produto corretos e padrão HD.
- **Google Search Console:** **54 páginas indexadas** (vs 42, +29%), `/sitemap.xml` **Processado** (56 descobertas, zero erro temporário); **7d (18–24/12):** `12` cliques (+300%) / `1.069` imp. (+91%) / pos. `7,5º`; **90d:** `18` cliques (+125%) / `2.446` imp. (+41%)
- **Bing & Copilot AI (3M):** `4` cliques (+300%), `156` imp. (+88%), `57` URLs indexadas e **`41` citações de IA em `8` páginas** (vs `8` em `3` — **+413%**)
- **GA4:** `38` sessões / `32` usuários (90d), `18` / `15` (28d), `11` / `9` (7d); `6` `store_click` (90d), `2` `ai_referral_visit`, `5` `size_calculator_complete`
- **Clarity:** **7d:** `8` sessões (0 bots), **Quick Backs `12,50%`** (vs `44,44%`), **0% dead clicks / erros JS**; **30d:** `23` sessões, Quick Backs `21,74%` (amostra CWV 1 PV: LCP `3,1 s`)
- **Auditoria técnica OpenSEO (deploy `51946223750` / `9931ed49`):** **`100/100`** — `58/58` URLs `HTTP 200` (TTFB mediano `254 ms`), **`0` críticos, `0` alertas e `0` avisos**, `0` links internos 404, **`48/48` `og:image` (100%)**, `0` títulos > 70c, `0` `alt` vazios, `0` descrições curtas, `7/7` arq. IA OK, **UTMs por página/post ativas em 100% dos links da loja** via `analytics-events.js`, **Scott Addict RC Pro Di2 migrada para `2027` (`R$ 94.999`, InStock)** e **3 páginas prioritárias do GSC reotimizadas** (`relacao-marchas`, `tamanho-road-bike`, `mercado-bikes-brasil`)
- **Buscas reais em IAs (25–30/12):** **Google/Vertex `5/5` (100%) em 29/12** e **`4/5` (80%) consolidado / `5/5` domínio em 30/12** — calculadora `#1`, Addict RC Pro vs RC 20 blog, **Dia 4/30 `pneu-verao-chuva-largura-pressao-tubeless` em `#1`**, e `retrospectiva` citando 2 páginas do blog enquanto Dia 5 entra na fila do GSC (Anterior: `3/5` em 28/12, `2/5` em 26/12, `6/10` padrão em 25/12); **Perplexity `6/8` (75%, `4× #1`)** no blog (`7/8` c/ loja); **ChatGPT `1/1` verif.** no Prompt 1 (Prompts 2–8 timeout MCP)
- **Comparator Studio & 33 bicicletas verificadas** em **28/12/2026** (deploy `52403489831` / `d5952156`: **100% das 31 bikes completas `InStock`** da loja + 2 lançamentos 2026, palco sem recorte vertical, `29/33` com peso aproximado exibido, `Alumínio`/`MTB infantil` em PT-BR, **10 páginas estáticas SEO em `/comparar/<duelo>/`** + `api/comparisons.json`, CTAs diretos com UTM nas 33 fichas `/bikes/`, `sitemap.xml` com **`97` URLs** após Dia 5/30, IndexNow `HTTP 200`, 0 erros console, próximo vencimento: `04/01/2027`); `STORAGE_KEY` em **`v22`**

## Como atualizar no novo PC
```bash
gh repo clone marcuscapobiangomed-ai/painel-seo-marcus
```
Edite os registros de `DEFAULT_DATA` em `index.html` (lembre de subir `STORAGE_KEY` se quiser forçar atualização do cache local do navegador) e dê `git push origin main`.
