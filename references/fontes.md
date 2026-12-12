# Fontes (estudo GEO)

Recorte 12/12/2026. Evidência pública cruzada com as teses da skill. Sem nome de agência, podcast ou vendedor.

A skill (`SKILL.md`) é o método. Este arquivo é o caderno das medições. Número que não entra aqui não vira fato.

## Como ler

| Símbolo | Significa |
| --- | --- |
| segura | paper ou log grande; a tese da skill pode citar o número |
| vendor | estudo de ferramenta/agência; usar com o recorte (amostra, motor, país) |
| operacional | regra de casa; ainda sem paper |

Google AI Overviews / AI Mode ≠ ChatGPT / Claude / Perplexity. Um número de um motor não transfere para o outro.

## O que a evidência segura

| Tese da skill | Evidência | Limite |
| --- | --- | --- |
| Unidade = prompt; medir por motor | Semrush Ghost Citations (jun/2026): ChatGPT cita 87% e menciona 20,7%; Gemini menciona 83,7% e cita 21,4%. Discordância 22% no mesmo prompt×domínio. Index 2026: ChatGPT ~15 fontes/resposta, Gemini ~3. | Amostra US/UK e 14 países; não é volume BR. |
| Menção ≠ citação | Ghost Citations: 61,7% das aparições são citação sem o nome da marca no texto. Index: menos da metade do top-100 mencionado entra no top-100 citado. | “Fonte” e “recomendado” na skill são estados distintos de propósito. |
| Stuffing de keyword não é GEO | Aggarwal et al., KDD 2024: Keyword Stuffing não sobe impression; Statistics, Quotation, Cite Sources sobem até ~40% no Position-Adjusted Word Count. | Experimento reescreve página **já** no top-5 do Google; métrica = fatia do texto gerado, não descoberta orgânica. |
| Corpo em tabela / 1-2-3 | GEO-SFE (Yu et al., mar/2026): só estrutura, +17,3% de citation rate (45,0% → 52,8%, p<0,001, d=0,64) em 6 motores. Listas/tabelas: extração 43% maior que prosa. Parágrafos 150–300 palavras. | Paper arXiv; métodos de extração próprios. AirOps (UI ChatGPT): listas+tabelas +2,9 pp no artigo, +13 pp em product page — sinal de apoio, retrieval rank manda. |
| H1 = pergunta | AirOps Fan-Out (abr/2026, UI ChatGPT, 16.851 queries): heading que casa com a query 41% vs 29% fraco. Páginas 500–2.000 palavras melhor; >5.000 pior que <500. Guia “100% dos subtópicos” perde para 26–50%. | Só ChatGPT UI, não API. Heading embedding, não corpo inteiro. |
| `llms.txt` é higiene, não estratégia | Ahrefs (jun/2026): 137.210 domínios, 28% têm o arquivo; 97% desses tiveram **zero** request. Dos 3% com tráfego, 96% bot; retrieval (OAI-SearchBot/Perplexity/Claude search) 1,1%. Bots de IA não caçam 404 do arquivo. John Mueller: muleta temporária para agentes de código, não Search. SE Ranking (~300k): 10,13% adotam; tirar `llms.txt` do XGBoost **melhorou** a predição de citação. Google Search Central (atualizado 02/12/2026): Search **não** usa `llms.txt` nem arquivo especial de IA. | Um vendor (airanklab) alega lift; peso menor que log Ahrefs + Google + SE Ranking. |
| Google AIO ainda é SEO | Search Central, *Succeeding in AI search* (02/12/2026): “from Google Search’s perspective, optimizing for generative AI search is still SEO.” Sem chunk especial, sem schema só-de-IA, menção inautêntica não ajuda. Elegibilidade = indexado + snippet + GSC generative-AI included. `Google-Extended` é treino, não ranking. | Vale para AI Overviews / AI Mode. ChatGPT/Perplexity continuam na matriz da skill. |
| Site lido ≠ citado | AirOps retrieval (mar/2026): 548.534 páginas recuperadas em 15k prompts; **15%** citadas. Rank Google #1 citado 43,2% (3,5× fora do top-20). Fan-out: 89,6% dos prompts ≥2 subqueries; 32,9% das páginas citadas só no fan-out. Fan-Out Effect (UI): retrieval rank 1 = 58,4% citado vs pos. 10 = 14,2%. | Pipeline ChatGPT browse; Bing no retrieval. |
| Terceiro = texto no domínio deles | Ghost Citations: aggregators (Medium, Wikipedia) entram como fonte; marca forte entra como nome. Index: citation core da categoria (NerdWallet/Investopedia no finance) supera publisher genérico. AirOps: DA 20–40 levou 26,0% das citações vs DA 80–100 25,4%; DA alto recuperado mais, citado a 15%. | Não prova “comprar Band/UOL”. Prova que o chat lê o artigo, não a âncora. |
| YouTube no AIO; Reddit caiu no ChatGPT | AskWatch (out–dez/2026, 144.473 respostas): YouTube em **25,9%** das respostas AIO e 0,1% no ChatGPT. Promptwatch: Reddit no ChatGPT Search 3,83% (18/7–7/8) → 0,52% (14–17/8), −86%; AIO só −11%. Forbes/Gizmodo no mesmo recorte. | Mix de prompt muda o %; Profound mede share 8,75% e coverage 37% no AIO. Sempre separar motor. |
| API do modelo ≠ chat do comprador | AirOps Fan-Out mediu **UI** ChatGPT, não a API. Completions da API não reproduzem browse+país do consumidor. Elmo: cliff do Reddit visível na UI, API com web search ficou ~0,4–0,7%. | A skill manda scrape com `country`, não o endpoint. |
| Comparativo nomeia a marca | Ghost Citations: query comparativa (“best”, “vs”, “recommend”) 43,3% de menção, 2,4× a informacional (18% menção / 89% citação). | Reforça página A vs B, não prova volume 2× concorrente. |

## O que fica operacional

Não trave estes números como paper:

| Afirmação | Status |
| --- | --- |
| Prazo ~60 dias | Ritmo de coorte da casa. Nenhum estudo público fechou “60 dias até SoV”. |
| UTM no chip ~10–25% clicam | Operação. Sem paper neste recorte. |
| Lead ~2× | Hedge: estudos de **taxa** vs orgânico caem ~1,2–4,5×; **volume** ChatGPT ~0,62% das sessões orgânicas Google (Haynes, 100 sites / 145M sessões); Google ainda leva ~27× as conversões absolutas. Siege 1,26× mediana; Focus Digital 1,57× (4,87% vs 3,09%); Haynes 13,8% vs 3,02% nos 55 sites com conversão. Kaiser & Schulze (Marketing Science, 973 lojas) acharam orgânico ~13% **mais** conversão que ChatGPT. |
| 80/20 ≈ 50 prompts; 100–500 | Heurística de cobertura, não GEO-bench. |
| ≥2× o concorrente em URLs | Operação. Sem paper de volume de páginas. |
| Bloco 134–167 palavras | Citability da skill `seo-geo`. GEO-SFE fala 150–300 no parágrafo; AirOps 500–2.000 na página. |
| “SEO só segura GEO se ninguém no nicho fizer GEO” | Tese de casa, não KDD. |

## Papers

### GEO — Aggarwal et al. (KDD 2024)

- arXiv: https://arxiv.org/abs/2311.09735
- ACM: https://doi.org/10.1145/3637528.3671900
- GEO-bench ~10k queries; retrieve Google top-5 + gpt-3.5-turbo; também Perplexity.ai (até +37%).
- Sobe: Statistics Addition, Quotation Addition, Cite Sources (impression até ~40% / 41% Position-Adjusted Word Count, 28% Subjective Impression).
- Não sobe: Keyword Stuffing (SEO clássico).
- Visibilidade = cobertura × posição no **texto gerado**, com a página já candidata. Não mede “entrar no índice do chat”.

### GEO-SFE — Yu, Yang, Ding, Sato (arXiv 31/03/2026)

- https://arxiv.org/abs/2603.29979
- CC BY-NC-SA 4.0. Só reescrita estrutural (macro heading, meso chunk/lista/tabela, micro ênfase).
- +17,3% citation rate, +18,5% qualidade subjetiva, 6 motores.
- Listas/tabelas: extração 43% maior que prosa equivalente; excesso (Fd>0,35) piora leitura humana.
- Parágrafo 150–300 palavras; <150 −23% citação; >300 −31% atenção no meio.

## Google Search Central

- https://developers.google.com/search/docs/fundamentals/ai-optimization-guide (atualizado 02/12/2026)
- Otimizar para busca generativa no Search **ainda é SEO**.
- Search não usa `llms.txt` / arquivo especial de IA (“neither harm nor help”).
- Sem obrigação de chunk; sem schema exclusivo de IA; conteúdo único (não commodity); RAG + query fan-out.
- `Google-Extended` = treino, não ranking.
- GSC: relatórios de IA generativa; elegibilidade = indexado + snippet-eligible + included.

Duas máquinas da skill: o blog que já ranqueia serve AIO/AI Mode; as páginas de pergunta servem a matriz ChatGPT/Claude/Gemini/Perplexity.

## `llms.txt`

1. Ahrefs, Louise Linehan, 15/06/2026 — https://ahrefs.com/blog/llmstxt-study/ — 137k domínios maio/2026; 28% com arquivo; 97% zero request; retrieval bots 1,1% do pouco tráfego.
2. SE Ranking, Yulia Deda, 15/10/2026 — https://seranking.com/blog/llms-txt/ — ~300k; 10,13% adotam; XGBoost melhor sem a variável.
3. Google Search Central — acima.
4. OtterlyAI 90 dias / CueScout 537 SaaS (Fisher p=0,53): tráfego no arquivo irrelevante. Peso menor; mesmo sentido.

Higiene: `robots.txt` libera OAI-SearchBot / GPTBot / PerplexityBot se a marca quer ser lida. Isso não muda a estatística do prompt.

## Menção, citação, motores

1. Semrush + Kevin Indig, Ghost Citations, 09/06/2026 — https://www.semrush.com/blog/the-ghost-citations-study/ — 3.981 aparições, 115 prompts, 14 países, 4 motores.
2. Semrush AI Visibility Index (126M prompts US jan–abr/2026; UK/US jan–jul/2026) — https://ai-visibility-index.semrush.com/ — metodologia: https://ai-visibility-index.semrush.com/methodology
3. Menção vs citação (explicação) — https://www.semrush.com/blog/ai-citations-vs-mentions/

Brasil no Ghost Citations: menção de marca em só 18–22% das respostas (Itália/Brasil/Países Baixos), contra ~50% Índia/Suécia. Medir com `country:"BR"`.

## Retrieval ChatGPT (AirOps, UI)

1. Retrieval + fan-out + SERP — https://www.airops.com/report/influence-of-retrieval-fanout-and-google-serps-in-chatgpt (mar/2026)
2. Fan-Out Effect (Kevin Indig) — https://www.airops.com/report/the-fan-out-effect-what-happens-between-a-query-and-a-citation (13/04/2026) — 16.851 queries × 3 runs, 353.799 páginas, **scrape da UI**.
3. LP Citation Driver — https://www.airops.com/lp/the-ai-citation-driver-report

JSON-LD: 38,5% vs 32% citado (FAQPage/MedicalWebPage no topo). Schema continua higiene `seo-geo`, não substitui a célula ausente.

YouTube no Fan-Out ChatGPT: citation rate 2,4% — o vídeo manda no **AIO**, quase some no ChatGPT.

## YouTube e Reddit

1. AskWatch, dez/2026 — https://askwatch.ai/research/studies/youtube-in-ai-search-2026-12 — YouTube 25,9% AIO / 6,9% AI Mode / 0,1% ChatGPT.
2. Promptwatch, 20/08/2026 — https://promptwatch.com/blog/chatgpt-stop-citing-reddit — Reddit ChatGPT −86%.
3. Forbes no mesmo recorte — https://www.forbes.com/sites/gabrielalinzainescu/2026/08/20/reddit-nearly-vanishes-from-chatgpt-citations-after-openai-search-change/

Inventário da skill (Reddit + LinkedIn + YouTube) permanece: Reddit ainda semente de **como o comprador pergunta**; citação visível no ChatGPT não é mais o canal.

## Conversão e volume (hedge)

| Estudo | Recorte | Volume | Taxa vs orgânico |
| --- | --- | --- | --- |
| Marie Haynes / Search Engine Land, 21/10/2026 | 100 sites, 12 meses GA4, 145M sessões | ChatGPT = 0,62% das sessões orgânicas Google; LLMs juntas 0,73% | 13,8% vs 3,02% nos 55 com conversão (~4,5×); Google 27× conversões absolutas |
| Focus Digital 2026 | 50 sites | AI = 1,52% do orgânico; ChatGPT 88,53% do AI | 4,87% vs 3,09% (~1,57×) |
| Siege Media, jan–mai/2026 | 78 sites | — | mediana 1,26× (finance 1,67×; ecommerce 1,01×) |
| The SEO Works | 63 sites com conversão | AI = 2,6% do volume orgânico | 7,18% vs 6,08% (1,18×); 23/63 pior; B2B produto 0,62× |
| First Page Sage 2026 | B2B | — | ChatGPT lead 4,7% vs Google 1,9% (~2,5×) |
| Kaiser & Schulze, Marketing Science abr/2026 | 973 ecommerce | — | orgânico ~13% **mais** conversão que ChatGPT |

Usar: “lead mais quente, volume pequeno, maioria zero-click”. Não usar um único “~2×”.

Haynes: https://searchengineland.com/chatgpt-sends-less-than-googles-traffic-497705  
Focus: https://focus-digital.co/ai-traffic-statistics/  
Siege: https://www.siegemedia.com/research/ai-traffic-conversion-rates

## Fora deste recorte

Não entra na skill pública (produto de terceiros, não evidência):

- Browser logado falso, compra de portal, CMS específico, % de case nomeado, i18n do app como 3 frentes pagas, success fee.
- “airanklab: `llms.txt` funciona” como fato.
- UTM 10–25%, prazo 60 dias, passagem 134–167 como prova de GEO.

## URLs curtas (skill)

1. https://arxiv.org/abs/2311.09735
2. https://arxiv.org/abs/2603.29979
3. https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
4. https://ahrefs.com/blog/llmstxt-study/
5. https://seranking.com/blog/llms-txt/
6. https://www.semrush.com/blog/the-ghost-citations-study/
7. https://www.airops.com/report/the-fan-out-effect-what-happens-between-a-query-and-a-citation
8. https://askwatch.ai/research/studies/youtube-in-ai-search-2026-12
9. https://promptwatch.com/blog/chatgpt-stop-citing-reddit
10. https://searchengineland.com/chatgpt-sends-less-than-googles-traffic-497705
