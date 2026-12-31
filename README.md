# Painel SEO do Marcus — TheBiker Blog

Painel executivo, responsivo e compartilhável (`noindex,nofollow`) para acompanhar a evolução semanal, mensal e trimestral do **TheBiker Blog** no Google, Bing, Inteligências Artificiais (Copilot/ChatGPT/Perplexity/Google) e Microsoft Clarity.

- **Link ao vivo:** https://marcuscapobiangomed-ai.github.io/painel-seo-marcus/
- **Projeto principal:** https://github.com/marcuscapobiangomed-ai/thebikerblog
- **Plano de continuidade completo:** veja `docs/HANDOFF-CONTINUIDADE.md` no repositório `thebikerblog`.

## Último corte publicado (31/12/2026)
- **Quinta de OpenSEO — Semana 1 + Dia 7/30 100% concluído + painel `v25`** (relatório completo em `docs/operations/seo-weekly-2026-12-31.md` no repo `thebikerblog`)
- **39 artigos publicados** (**Dia 7/30:** `eventos-bike-virada-comeco-ano-2027` — *São Silvestre vs. pedal de virada*, deploy inicial `53046267260` / `804b21ba` + nova capa editorial temática `53047603694` / `6e34d05c` em modo `editorial-scene` (`178 KB`, distância de Hamming `22`), **96/96 URLs públicas limpas** no sitemap, **IndexNow HTTP 200 (96 URLs)**, **Chrome live QA OK** (`14/14` imagens, `0` erros console, `0/28` falhas de rede, `53/53` links `#990000`, `33/33` links loja com UTM, `0` overflow), **GSC: sitemap reenviado + 3/3 `Indexação solicitada`** (Dia 7 + 2 duelos `/comparar/`), **Bing URL Submission: 6/6 `Success`** (cota restante `94`), carrossel IG alinhado em `_data/carousels.yml`, buffer restante **`24` pautas `planned`**)
- **Google Search Console:** **57 páginas indexadas** (+3 vs 54; não indexadas caíram de `20 → 14`, **−30%**); **7d (23–29/12):** `16` cliques (+33%) / `1.173` imp. (+10%) / pos. **`7,3º`**; **28d:** `25` cliques (+92%) / `2.366` imp. (+50%); **90d:** `30` cliques (+67%) / `3.200` imp. (+31%). As 3 páginas reotimizadas em 25/12 decolaram (`relacao-marchas`: `0 → 4` cliques, `mercado-bikes-brasil`: `+78%` imp., `tamanho-road-bike`: `4 → 5` cliques)
- **Bing & Copilot AI (3M, 29/09–29/12):** `4` cliques, **`221` imp.** (+42%), **`86` URLs indexadas** (+51%, `0` erros) e **`54` citações de IA em `11` páginas** (+32% vs 41; pico de 19 citações em 23/12)
- **GA4:** `57` sessões / `41` usuários (90d), `35` / `22` (28d), `19` / `10` (7d); `7` `store_click` (90d), `12` `comparison_complete`, `6` `size_calculator_complete`, `2` `ai_referral_visit`
- **Clarity:** **7d:** `21` sessões (0 bots), `5,48` págs/sessão, **Performance `89/100` (10 PVs): LCP `1,3 s`**, INP `140 ms`, CLS `0,019`, `0%` erros JS (Quick Backs `33,33%`, Dead Clicks `28,57%`); **30d:** `41` sessões, Score `86/100` (11 PVs), LCP `2,2 s`
- **Auditoria técnica OpenSEO pós-deploy (`804b21ba`):** **`100/100` real** em **`96/96` URLs HTTP 200** (TTFB mediano `256 ms`) — JSON-LD `oggi-hacker-24` corrigido, 3 páginas internas `promo/` excluídas do sitemap, títulos `/comparar/` ≤ `68c`, 36 descriptions curtas enriquecidas (≥ `120c`), `0` duplicatas, `0` `og:image`/`canonical`/`analytics-events.js` ausentes, `0` `alt` vazios e **UTMs 100% em runtime**
- **Buscas reais em IAs (31/12/2026 — 3 motores):** **Perplexity `6/8` (75%, `5× #1`!)**, **ChatGPT logado `3/8` (38% — 2 blog + 1 loja `#1`)** e **Google/Vertex `8/15` (53% — `11/15` = 73% c/ loja, `5× #1` incl. Dia 4 e Dia 5!)**. Combinado 8 prompts × 3 motores: **`12/24` (50%) blog · `15/24` (62,5%) c/ loja**
- **Aprendizado do Dia 7:** para pautas de calendário/eventos, cena editorial temática (`editorial-scene`) comunica melhor o tema que packshot isolado de acessório; nos produtos inline, checar JSON-LD + `sharp` + `perceptualHash` barrou 3 ativos sub-HD (`380×540`/`380×380`), 3 `OutOfStock`, 1 `HTTP 404` e 1 duplicata `sha256` (`UT800`); e excluir `promo/` do build eliminou todas as duplicatas, `og:image` ausentes e `alt` vazios de uma vez; `STORAGE_KEY` em **`v25`** (gráficos e tabela de histórico agora exibem datas explícitas em cada corte e Metas 30 dias traz `25/12` → `31/12` → `Meta 23/01`)

## Como atualizar no novo PC
```bash
gh repo clone marcuscapobiangomed-ai/painel-seo-marcus
```
Edite os registros de `DEFAULT_DATA` em `index.html` (lembre de subir `STORAGE_KEY` se quiser forçar atualização do cache local do navegador) e dê `git push origin main`.
