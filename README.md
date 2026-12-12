# geo-do-jeito-certo

Skill de agente para fazer GEO: a marca ser citada e recomendada quando alguém pergunta ao chat quem contratar. Unidade = prompt de compra, não keyword.

Repo público: https://github.com/puppe1990/geo-do-jeito-certo

## Instalar

Copie ou faça symlink de `SKILL.md` para a pasta de skills do agente:

```bash
git clone https://github.com/puppe1990/geo-do-jeito-certo.git
ln -s "$(pwd)/geo-do-jeito-certo" ~/.agents/skills/geo-do-jeito-certo
```

Slash: `/geo-do-jeito-certo`. Argumentos: `marca`, `prompts`, `medir`, `80-20`.

## O que a skill manda fazer

1. Inventário de prompts como o comprador digita no chat.
2. Baseline em matriz prompt × motor (ChatGPT, Claude, Gemini, Perplexity).
3. Páginas de pergunta (H1 = pergunta, tabela, 1-2-3, FAQ), dark ou subdomínio. Blog de SEO que já ranqueia fica.
4. Medir de novo na mesma coorte. SoV que cai porque o N subiu é diluição.

Higiene de crawler (`llms.txt`, schema) fica na skill `seo-geo`. Volume de busca, na skill `keyword-planner`.

Papers, logs e limites dos números: [`references/fontes.md`](references/fontes.md).
