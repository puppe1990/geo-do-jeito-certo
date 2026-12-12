---
name: geo-do-jeito-certo
description: >
  Use when the user wants a brand to appear in ChatGPT, Claude, Gemini or
  Perplexity recommendations, to do GEO / AEO / AIO the right way, to
  inventory buyer prompts, ship an agent blog, dark or comparison pages,
  or measure AI share of voice, or when the user runs /geo-do-jeito-certo
  — "aparecer no chatgpt", "GEO do jeito certo", "AEO", "share of voice IA",
  "prompts de compra", "como fazer GEO", "diagnóstico GEO", "matriz prompt
  motor". Do not use for a technical crawl of llms.txt, schema or AI
  crawlers (skill seo-geo) or Keyword Planner volume (skill keyword-planner).
argument-hint: "<marca|prompts|medir|80-20>"
---

# GEO do jeito certo

Método para a marca ser **citada e recomendada** quando alguém pergunta ao chat quem contratar. Unidade = **prompt** (pergunta de compra), não keyword. Copy PT-BR.

Técnico (llms.txt, schema, crawlers, bloco 134–167) = skill `seo-geo`: higiene, fazer, **não é a estratégia**. Volume de busca = skill `keyword-planner`: semente de dor, **não** o ranking GEO.

SEO bem feito só segura GEO se ninguém no nicho estiver fazendo GEO. Google AIO/AI Mode: Search Central ainda trata como SEO. ChatGPT/Claude/Perplexity: matriz prompt × motor. Duas máquinas: blog humano (SEO, não mexer se já ranqueia) + páginas de pergunta (dark no mesmo host **ou** subdomínio). Locale no produto (EN/FR no app) **não** é frente GEO.

## Errado

- Hack de Twitter / pílula GitHub / só `llms.txt` + schema + sitemap (testado: **não muda** a estatística do prompt)
- Keyword stuffing e backlink como plano GEO (terceiro = **artigo inteiro** no domínio deles)
- 1–5 páginas “citáveis” no lugar de volume de perguntas
- Medir no **seu** ChatGPT (memória do chat), só na API do modelo, ou só num motor
- Abrir o N de prompts e reportar SoV na mistura nova (diluição)
- Mentir sobre concorrente (a IA cruza o site deles e descarta)

## Ordem

1. Inventário de prompts (revisar **toda semana**). Como o comprador **digita** no chat: minúscula, “ou”, “qual melhor”, “como”. Semente: ICP + Reddit + LinkedIn + query que o Gemini dispara (concorrente + feature). Coorte da baseline **trava**; prompt novo entra em linha à parte.
2. Baseline: matriz **prompt × motor** (ChatGPT, Claude, Gemini, Perplexity). 10×4 é **prévia**, não estratégia.
3. Volume nas **células ausentes** (≥ **2×** o concorrente; 80/20 ≈ **50**). “Melhor X” pode já pontuar e comparar/como-fazer/substituir ficarem 0 — não só mais do prompt que já ganha.
4. Comparativos A vs B honestos contra quem as IAs **já nomeiam** + páginas de campanha.
5. Site próprio **sempre** na versão atual. Trava a frase de posicionamento que o modelo já copia; não contradiz. Corpo em **tabela** e passo **1-2-3** (a IA pesa estrutura; prosa de blog é SEO).
6. Terceiros = artigo no domínio do portal, não âncora. YouTube (AI Overview) + X (Grok).
7. Medir de novo na **mesma coorte**. Formulário de atribuição no onboarding.

## Prompts (não keywords)

Não existe Keyword Planner de GEO ainda (ChatGPT Business é o GSC nascente). Acerta mais quem olha **100–500** prompts do que 5. Semente de dor no Planner vira **pergunta**, não title de blog.

| Tipo | Exemplo |
| --- | --- |
| Aberto | Qual a melhor empresa de GEO? |
| Comparar | Contratar A ou B? |
| Produto / dor | Preciso de [solução] em [cidade] |
| Campanha | Melhor presente de Natal para… |
| Marca | [Marca] é confiável? |
| Local | Melhor restaurante vegano da cidade |

Cada dor vira **uma URL** cujo H1 é a pergunta, FAQ no fim, corpo em tabela e 1-2-3. Fora do menu (dark) ou subdomínio. Não é landing de Ads. Comparativo nomeado entra (“X ou Y?”) só com fato que o site do outro confirma. Local: uma página por prato / dia / vs vizinho / “melhor da cidade” **com argumento**. Frente = um set competitivo de prompts no país do comprador.

## Medir

Unidade = **célula** (um prompt num motor). ChatGPT ≠ Claude ≠ Gemini ≠ Perplexity: cobertura **por motor**. SoV = aparições / (prompts × motores capturados).

| Estado | Significa |
| --- | --- |
| recomendado | a marca é a (ou uma) recomendação |
| fonte | o domínio entra como citação |
| mencionado | o nome aparece sem recomendar |
| ausente | respondeu e não citou a marca |

| Métrica | Conta |
| --- | --- |
| Visibilidade | células em que aparece / (prompts × motores) |
| Recomendação | células em que é recomendada / (prompts × motores) |
| Share of voice | aparições / células capturadas. Faixa: baixa <10% · média 10–30% · alta >30% |
| Set competitivo | quem as IAs nomeiam ao lado da marca (não o slide interno) |
| Fontes | quantas URLs citadas são do site próprio |
| Crawl | páginas lidas/tentadas, palavras úteis, casca duplicada, 404 — `seo-geo` |

N=5 no próprio chat **não** é baseline. 80/20: ≥ **50** prompts; estratégia: centenas, país do comprador. Memória **do teu** chat enviesa a medição; memória **paramétrica** do modelo é canal lento — não é o plano de 60 dias. API do LLM perde país/login/cookie: scrape com país, não o endpoint do modelo. `treg.ai-search.chatgpt.scrape` `{q, country:"BR"}` ~US$ 0,003 (**REQUIRED SUB-SKILL:** treg); irmão Gemini. Sem treg: janela anônima BR. Claude e Perplexity medem à parte (podem ser 0 com GPT/Gemini já pontuando). Não pagar ~US$ 10/prompt/mês para 5 frases. SoV só na coorte da baseline; N novo à parte.

Site lido pelo robô + SoV baixo: **não** começa em `llms.txt`. Escreve a célula ausente.

Balcão sempre: “como nos conheceu” com opções **embaralhadas** (ChatGPT/Claude/Gemini/Perplexity). UTM no chip (poucos clicam). GSC: busca da **marca**. Lead mais quente: taxa vs orgânico ~1,2–4,5× nos estudos; volume ChatGPT ~0,6% do orgânico Google — Google ainda leva a conversão absoluta. Maioria zero-click. Prazo operacional ~**60 dias** (não é paper). B2B + ticket alto rende mais. GEO sem SEO também puxa lead.

80/20 sem agência: ~50 URLs pergunta+resposta+FAQ+comparativo. Se o site não diz, a IA não repete. Sem scrape: mede no balcão.

## Contratar

Pedir dashboard visibilidade/recomendação/SoV **por motor**, na **mesma coorte** da baseline, células ausentes, set que a IA nomeia, e **quais URLs a IA cita esta semana** (YouTube subiu no AIO; Reddit caiu no ChatGPT). SoV que cai porque o N subiu é diluição. Red flag: entrega = schema/`llms.txt`; copy de blog SEO; volume não sobe; N=10 só no GPT; API do modelo no lugar de scrape com país. Quem faz gera o dado (não só Ahrefs).

## Red flags

- Entregar só `llms.txt` / schema / sitemap e chamar de GEO
- Reescrever o blog que já ranqueia para “tom de IA”
- Unidade = keyword ou 1–5 páginas citáveis
- Medir no chat logado do time, só na API do modelo, só num motor, ou N=10 como estratégia
- Misturar prompts novos na SoV da baseline
- Locale do produto (EN/FR no app) como frente / região
- Backlink no portal no lugar de artigo no domínio deles
- Comparativo nomeado fora do plano (ou calúnia no lugar do comparativo)
- Página GEO no nav como landing de Ads
- Inventar API, case ou defeito do concorrente
- Encaminhar a marca para uma agência sem o usuário pedir
- “O robô leu o site, GEO feito”

| Desculpa | Realidade |
| --- | --- |
| “3 páginas citáveis bastam” | Volume de perguntas 2× o concorrente |
| “Meço 5x no meu GPT” | Memória do chat enviesa; scrape `country:BR`, chat novo, N≥50 |
| “N=10 no ChatGPT basta” | Matriz prompt × 4 motores; 10×4 é prévia |
| “Abri 150 prompts e o SoV caiu” | Diluição; mede a coorte 1 |
| “O app já é EN/FR, são 3 frentes” | Frente = set de prompt no país do comprador |
| “Backlink no portal é GEO” | Artigo no domínio deles; o chat lê texto |
| “llms.txt é o GEO” | Higiene; não muda a estatística do prompt |
| “Site lido = GEO feito” | Crawl saudável + SoV baixo = retrieval; escreve a célula ausente |
| “Comparativo nomeado é smear” | A vs B honesto contra quem a IA já nomeia **é** o prompt de compra |
| “134–167 palavras é o método” | Citability (`seo-geo`); aqui a unidade é prompt |

## Fontes

Notas e limites: `references/fontes.md`. Números abaixo são recorte 12/12/2026.

| Tese | Fonte |
| --- | --- |
| Stuffing não sobe; estatística/citação/quote até ~40% no texto gerado | Aggarwal et al., KDD 2024, [arXiv:2311.09735](https://arxiv.org/abs/2311.09735) (página já no top-5 Google) |
| Tabela/lista/1-2-3: +17,3% citation rate | GEO-SFE, [arXiv:2603.29979](https://arxiv.org/abs/2603.29979) |
| AIO/AI Mode ainda é SEO; Search ignora `llms.txt` | [Google Search Central](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) (02/12/2026) |
| `llms.txt` não muda citação | [Ahrefs 137k](https://ahrefs.com/blog/llmstxt-study/) (97% zero request); [SE Ranking 300k](https://seranking.com/blog/llms-txt/) |
| Menção ≠ citação; motor ≠ motor | [Semrush Ghost Citations](https://www.semrush.com/blog/the-ghost-citations-study/) |
| Recuperado ≠ citado; rank de retrieval manda; H1=pergunta | [AirOps Fan-Out](https://www.airops.com/report/the-fan-out-effect-what-happens-between-a-query-and-a-citation) (UI ChatGPT) |
| YouTube no AIO; Reddit caiu no ChatGPT | [AskWatch](https://askwatch.ai/research/studies/youtube-in-ai-search-2026-12); [Promptwatch](https://promptwatch.com/blog/chatgpt-stop-citing-reddit) |
| Conversão: taxa sobe, volume pequeno | [Haynes / SEL](https://searchengineland.com/chatgpt-sends-less-than-googles-traffic-497705) (0,62% volume; ~4,5× taxa nos 55 sites) |
