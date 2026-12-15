# wiki-seed

Seed para o workshop **Como estruturar um LLM Wiki**  
com Kellen Carolline Bonassoli  
25 de novembro às 19h · TDC Community

<p align="center">
  <img src="site/banner.png" alt="Banner do workshop Como estruturar um LLM Wiki" width="800">
</p>

<p align="center">
  <a href="https://github.com/eusouakell/wiki-seed/generate"><img alt="Use this template" src="https://img.shields.io/badge/use_this_template-be1035?style=for-the-badge&labelColor=3a3a3a"></a>
  <a href="onboarding.md"><img alt="Comece pelo onboarding" src="https://img.shields.io/badge/comece_pelo-onboarding-ea1945?style=for-the-badge&labelColor=3a3a3a"></a>
  <a href="ROADMAP.md"><img alt="Roteiro de evolução" src="https://img.shields.io/badge/roteiro-evolu%C3%A7%C3%A3o-d7e25b?style=for-the-badge&labelColor=3a3a3a"></a>
</p>

Como organizar o conhecimento para que pessoas e agentes de IA possam acessá-lo de forma eficiente e consistente? Neste workshop exploramos o padrão **OKF** (Open Knowledge Format) e como utilizá-lo para construir uma **LLM Wiki**: uma base de conhecimento estruturada, persistente e acessível tanto por pessoas quanto por agentes.

A abordagem substitui buscas dinâmicas baseadas em vetores (como as do RAG tradicional) por uma estrutura de conhecimento organizada, reutilizável e continuamente evolutiva.

<p align="center">
  <img src="site/preview.svg" alt="Site gerado a partir da wiki" width="800">
</p>

## O que é

Um repositório semente para construir uma LLM Wiki.  
O conhecimento compilado fica em `concepts/`. O site em `site/` é apenas uma superfície para testar se o contexto está utilizável.

O harness já vem pronto.

## Como funciona

1. Crie o seu repositório com **Use this template** e clone-o
2. Leia e responda o `onboarding.md` (apresentação, instalação, personalização e guia de tarefas)
3. Coloque fontes em `raw/` (PDF do LinkedIn + texto curto)
4. Use a skill de ingestão para gerar páginas em `concepts/`
5. O agente usa progressive disclosure: lê o índice global, depois o índice do contexto, e só abre o necessário
6. A skill `skills/site/` preenche o site de exemplo a partir da wiki (teste)

## Estrutura

```
📦 wiki-seed
├── 📁 raw/
├── 📁 concepts/
│   ├── index.md
│   ├── log.md
│   ├── overview.md
│   └── 📁 biblioteca-prisma/
│       ├── index.md
│       ├── linguagem-ubiqua.md
│       └── *.md
├── 📁 skills/
│   ├── 📁 ingest/
│   ├── 📁 query/
│   ├── 📁 lint/
│   ├── 📁 cleanup/
│   ├── 📁 fechar-sessao/
│   └── 📁 site/
├── 📁 templates/
├── 📁 deterministic/
├── AGENTS.md
├── onboarding.md
├── COMPARATIVO.md
└── 📁 site/
```

- `raw/`: fontes imutáveis (com exemplo para o exercício de ingestão)
- `concepts/index.md`: nível 0: catálogo global, lido primeiro
- `concepts/log.md`: histórico parseável
- `concepts/overview.md`: síntese de alto nível
- `concepts/biblioteca-prisma/`: contexto de exemplo (bounded context)
- `.../index.md`: nível 1: índice do contexto
- `.../linguagem-ubiqua.md`: termos que só valem ali
- `.../*.md`: páginas com frontmatter OKF
- `skills/ingest/`: raw → concepts
- `skills/query/`: responde a partir da wiki
- `skills/lint/`: verifica saúde e conformidade
- `skills/cleanup/`: consolida memória e limpa
- `skills/fechar-sessao/`: confere, guarda o que vale e registra
- `skills/site/`: preenche o site de exemplo a partir da wiki
- `templates/`: modelos de página e guia do cabeçalho (o `.okf/` das referências)
- `deterministic/`: limites e orçamentos
- `AGENTS.md`: schema do agente
- `onboarding.md`: apresentação + guia completo
- `COMPARATIVO.md`: RAG tradicional vs LLM Wiki + OKF
- `site/`: superfície de teste

## Atributos

- **Wiki viva**: `concepts/` com catálogo global, overview e log
- **Contextos delimitados (DDD)**: cada contexto tem índice e linguagem ubíqua próprios
- **Fronteira clara**: `raw/` é imutável; `deterministic/` e `AGENTS.md` controlam o agente
- **OKF**: `type` obrigatório + title, description, tags recomendados
- **Progressive disclosure**: agente lê o índice global, depois o do contexto, e abre só o necessário
- **Seis operações**: ingest, query, lint, cleanup, site e fechar sessão
- **Site como teste**: template que mostra se o contexto funciona
- **Mensurável**: log com formato parseável

## Funcionalidades

- Onboarding completo (apresentação, instalação, personalização e guia de tarefas)
- Skills de ingestão, query, lint, cleanup, site e fechar sessão
- Modelos de página (conceito, pessoa, projeto, decisão) e guia do cabeçalho
- Onboarding que pergunta o seu ambiente (agente, acesso, objetivo) para adaptar o uso
- Site estático pronto para Pages (superfície de teste)
- Glossário e princípios separados
- Roadmap de evolução

## O que se aprende

- Como manter uma wiki que o agente ajuda a construir
- A diferença entre fonte (`raw/`) e conhecimento compilado (`concepts/`)
- Por que o agente precisa de limites claros e progressive disclosure
- Como contextos delimitados (DDD) impedem que regras de um domínio vazem para outro
- Como o formato OKF deixa o conhecimento legível por pessoas e agentes
- Hábitos de medição, limpeza e manutenção desde o início

## Trilha prática (90 min)

Os três exercícios do workshop, um por momento da aula. Todos rodam dentro da pasta do repositório, com o agente de sua preferência.

### Exercício 1 — Navegação JIT

Peça ao agente uma resposta pontual (ex.: "o que já existe na wiki sobre a Biblioteca Prisma?"). Observe que ele lê primeiro `concepts/index.md` (nível 0), abre o índice do contexto (nível 1) e só então as páginas necessárias. É o progressive disclosure na prática. Skill: `skills/query/`.

### Exercício 2 — Ingestão e compounding

A pasta `raw/` traz uma fonte bruta de exemplo: `nota-reuniao-raw.md`, com decisões desencontradas de uma reunião. Peça ao agente para rodar a skill de ingestão sobre ela. Ele deve criar ou atualizar páginas em `concepts/` e registrar a operação no `log.md` e no `index.md` — em vez de empilhar o texto bruto na wiki. Skill: `skills/ingest/`.

### Exercício 3 — LLM Lint

A página `concepts/biblioteca-prisma/lab-lint.md` contém erros de propósito. Peça ao agente para rodar a skill de lint, listar os problemas e propor correções. Skill: `skills/lint/`.

Material de apoio: `PRINCIPLES.md` (regras editoriais e de harness), `templates/` (modelos de página e guia do cabeçalho), `GLOSSARY.md` (glossário transversal; cada contexto tem seu `linguagem-ubiqua.md`) e `COMPARATIVO.md` (RAG tradicional vs LLM Wiki + OKF).

## Guia em PDF

Material de apoio do workshop: [LLM Wiki: do contexto ao portfólio](docs/LLM_Wiki_Kell_Bonassoli.pdf), com 22 páginas. Cobre o modelo mental de contexto, a anatomia da wiki, o passo a passo no GitHub e a evolução até o contexto corporativo. O guia explica; o repositório é o material de prática.

## Exemplo do resultado

A wiki começa com exemplo e overview.  
Depois da ingestão, `concepts/` tem páginas, `index.md` e `log.md` atualizados.  
**Joana Teste é a personagem fictícia do template.** O exemplo preenchido em [`site/index.html`](site/index.html) mostra onde entram os dados do portfólio. O retrato sintético foi feito para a Joana e fica com ela nesse exemplo (veja [Créditos](CREDITOS.md)). Para trocar esse conteúdo pelo seu, siga o [exercício PDF → site](EXERCICIO-SITE.md) com seu PDF e as respostas do onboarding.

**Lia Campos é o perfil fictício do piloto de medição.** A Lia tem um PDF e uma folha de onboarding próprios. Usar outra personagem ajuda a verificar se o fluxo troca nome, foto, projetos e depoimentos da Joana, sem misturar os perfis. Como as fontes da Lia não tinham foto, a saída local usou um retrato neutro. Ela não substitui a Joana no template.

O [protocolo de medição](ENSAIO.md#protocolo-de-medição-manual-vs-wiki-seed) usa as mesmas duas fontes e o mesmo checklist nos modos manual e wiki-seed. O [registro do piloto da Lia](ENSAIO.md#piloto-lia-campos-15122026) traz **7min07s até a checagem técnica da saída assistida**, sem revisão humana nem rodada manual. Não é uma medida de economia de tempo.

## Do sinal à ação: onde o agente pode errar

A wiki dá contexto para decidir. Ela não dá permissão para agir. Use estas perguntas para revisar uma execução do seed:

![Do sinal à ação: código para sinais, momento e destino; classificador ou LLM com rubrica para decisões; código e revisão humana para limites.](docs/regua-agentes.svg)

Use código para regras objetivas. Um classificador treinado ajuda quando a pergunta é estreita, como identificar uma intenção recorrente. Para julgar a qualidade de uma justificativa, use um LLM com critérios escritos. Reserve revisão humana para decisões de alto impacto e para criar exemplos de referência. São opções para testar a régua, não avaliações prontas do seed.

| Etapa | Pergunta | O que conferir depois |
| --- | --- | --- |
| Sinal | O que mudou e em qual contexto? | A fonte e a mudança que deram início ao trabalho. |
| Momento | Já é hora de agir ou ainda falta algo? | O que precisava estar pronto e quando a ação de fato ocorreu. |
| Decisão | Vale agir, perguntar ou ficar quieto? | O que justificava a decisão: o agente interrompeu à toa ou deixou passar uma necessidade real? |
| Limite | Até onde essa skill pode ir com a permissão que tem? | Compare o que ela propôs ou fez com seu escopo e com o que a pessoa aprovou. |
| Destino | Onde o resultado cabe? | Confira o destino escolhido: `concepts/`, `concepts/log.md`, `site/` ou a conversa. Nem todo resultado deve aparecer no site. |

Exemplo: se o PDF não traz foto, a skill de site marca a falta e usa o retrato neutro. Ela não inventa a foto e não publica o site. O lint e o fechar sessão distinguem o que o agente observou do que um check de fato registrou. Use o log para anotar a decisão e apontar a evidência; se virar difícil rastrear quem decidiu uma recusa importante, o [roadmap](ROADMAP.md#quando-vale-apertar-o-processo) propõe `decided_by`. É uma régua de revisão, não um monitor automático.

O ciclo se fecha no dataset: **decisão logada → falha real → caso novo**. Cada falha que a revisão pega vira um cenário de teste, com contexto, decisão esperada, o que conta como passar e como é a falha. Inclua os casos de ficar quieto: um eval que só mede ação nunca mede contenção. Anote a decisão no log com a evidência apontada, não o histórico inteiro: log gigante ninguém revisa, e eval que não se alimenta de erro real apodrece.

## Para continuar depois

O `ROADMAP.md` mostra os próximos passos. `CONTEXTO-PESSOAL-A-ENTERPRISE.md` explica o que muda quando o contexto sai do uso pessoal.

## Créditos

Wiki-seed é uma síntese autoral construída a partir de referências base: LLM Wiki, ideia apresentada por Andrej Karpathy, e o Open Knowledge Format (OKF). Também adapta ideias de outros kits abertos. Atribuições completas em [`CREDITOS.md`](CREDITOS.md).
