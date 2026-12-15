---
type: Guide
title: Ensaio com agente gratuito
description: Como repetir o teste de ponta a ponta com o OpenCode e modelos gratuitos, e o que foi observado em 24/11/2026.
tags: [ensaio, teste, opencode]
timestamp: 2026-11-24T12:00:00Z
---

# Ensaio com agente gratuito

Teste feito em 24/11/2026 com uma pessoa fictícia (Joana Teste). Nenhum dado real, nenhuma publicação.

## Como repetir

1. Crie seu repositório com **Use this template** e clone-o
2. Instale o OpenCode ([opencode.ai](https://opencode.ai)). Os modelos gratuitos funcionam sem conta
3. Dentro da pasta do repositório, rode `opencode models` e escolha um modelo que termine em `-free`
4. Abra `ensaio/perfil-linkedin-ficticio.txt`, copie o texto para um documento e exporte como PDF (era assim o PDF do teste). Salve como `raw/perfil-linkedin.pdf`
5. Rode cada passo com `opencode run -m opencode/NOME-free "PEDIDO"`:
   - "Leia o onboarding.md e siga o AGENTS.md. Preencha a seção 3 com estas respostas: ... Depois rode a skill de ingestão sobre o PDF em raw/."
   - "Siga o AGENTS.md. Operação query: o que a wiki sabe sobre a Joana?"
   - "Siga o AGENTS.md. Execute a operação site."
   - "Siga o AGENTS.md. Execute a operação cleanup. Só proponha."
   - "Siga o AGENTS.md. Execute a operação fechar sessão."
6. Abra `site/index.html` no navegador

## O que foi observado

| Passo | Resultado |
|-------|-----------|
| Onboarding 3.x preenchido pelo agente | funcionou |
| Ingestão do PDF | o modelo gratuito não leu o PDF direto; o agente usou `pdftotext` e seguiu. Sem `pdftotext`, use texto em `raw/` |
| Query | respondeu certo e citou páginas |
| Site a partir da wiki | preencheu nome, projetos e "Sobre" só com dados da wiki; removeu o cartão sem dado em vez de inventar. |
| Cleanup | só propôs (arquivar o exemplo, atualizar o overview); nada foi removido |
| Fechar sessão | conferiu o que foi salvo, não apagou nem moveu arquivos |

Cada operação levou de 40 s a 1 min 40 s.

## Limites

- Modelo gratuito não é igual a Claude ou Codex: a qualidade e o tempo variam
- A cota gratuita não é publicada e a lista de modelos gratuitos muda. Não conte com isso como garantia
- Rode uma vez antes do workshop e guarde a saída como plano B

## Exercício PDF → site (25/11/2026)

Teste de `EXERCICIO-SITE.md` em clone isolado, com outra pessoa fictícia (Marina Alves, analista de dados, Recife) para ver se sobrava algo da Joana. PDF gerado de texto e lido com `pdftotext`. Agente: OpenCode 1.19.6 com `opencode/deepseek-v4.1-flash-free`. Nada publicado. Capturas feitas em navegador com rolagem real, depois das animações.

**Ingest:** ok em uma passada (cerca de 1 min). Criou o contexto da pessoa, atualizou índice, overview e log; `raw/` intacto.

**Site, execução 1 (skill sem as regras de imagem, menu e legenda, cerca de 6 min):** nome, cargo, apresentação, Sobre e os dois projetos reais nas 7 páginas; `[FALTA]` onde não havia dado; depoimentos, FAQ e prazos removidos. Sobrou o retrato da Joana com o `alt` trocado para o nome novo, o menu "Depoimentos" e uma legenda inventada.

**Site, execução 2 (skill com regras de `alt`, menu e legenda, cerca de 13 min):** nenhum texto visível da Joana, de empresas ou de depoimentos do exemplo. `alt` do retrato virou `[FALTA: foto]`, sem legenda inventada. Mas:
- o retrato da Joana continuava visível ao lado do nome novo (a regra só mexia no `alt`)
- as páginas de projeto e os cartões da home ficaram `[FALTA]` em vez de usar os dois projetos da wiki (a execução 1 tinha preenchido)
- o título do Sobre ficou `[FALTA: frase de apresentação]` apesar de a wiki ter dados
- o menu "Depoimentos" continua, apontando para uma seção marcada `[FALTA]` (não é link quebrado)
- logos de ferramentas do exemplo ficaram no card de ferramentas e na faixa

Conclusão: o resultado varia entre execuções com o modelo gratuito. Uma passada não garante site completo; use o relatório do agente e o checklist, e peça uma segunda passada ("preencha de novo os campos [FALTA] que a wiki cobre") quando sobrar `[FALTA]` com dado disponível.

**Segunda passada de revisão e nova execução (não concluídas):**
- Revisão sobre o resultado da execução 2, com a skill já corrigida, em ~25 min: o agente leu wiki e HTML e não gravou nenhuma edição em `site/`. Interrompida.
- Nova execução completa da operação site em clone do layout com redes e rodapé (commit 666eb2c): ~20 min sem gravar edição em `site/`. Interrompida.
- Por isso as regras novas da skill (retrato trocado por `img/foto-pendente.svg`, redes sociais sem link inventado, rodapé, logos sem fonte) **não foram testadas**: são proposta. Os arquivos grandes de `site/` (a home tem cerca de 40 KB com SVG inline) parecem ser parte do problema com esse modelo, mas isso é hipótese, não medido.
- O layout testado foi o anterior ao Sobre como âncora da home (854f24e e posteriores não foram testados).

## Limites do teste do exercício

- Modelo gratuito não é igual a Claude ou Codex: a qualidade e o tempo variam
- A cota gratuita não é publicada e a lista de modelos gratuitos muda. Não conte com isso como garantia
- Rode uma vez antes do workshop e guarde a saída como plano B
- Teste do exercício: um modelo, perfil curto e fictício, duas execuções do site concluídas e duas tentativas de revisão interrompidas. Não testado com PDF real exportado do LinkedIn nem com outros agentes
## Protocolo de medição: manual vs. wiki-seed

Os testes acima são exploratórios. Eles não têm uma rodada manual equivalente e não demonstram economia de tempo. A comparação controlada ainda não foi executada. O piloto assistido está registrado ao final desta página.

Joana Teste é o exemplo que já vem preenchido no template. Para o piloto, use outra personagem com fontes próprias: isso permite detectar se ficaram dados ou imagens do exemplo. O retrato sintético da Joana pertence ao exemplo; não o use como foto do perfil do piloto.

### Prepare a rodada

1. Use um PDF curto de uma pessoa fictícia diferente da Joana, com alguns campos preenchidos e outros ausentes, para testar tanto a personalização quanto as lacunas. Use também uma folha preenchida de onboarding para a atuação atual, os projetos e os depoimentos. No PDF ficam a identificação, o Sobre e a trajetória. Guarde as duas entradas em `ensaio/` na cópia local do piloto e não as altere entre os modos.
2. Prepare duas cópias limpas do mesmo commit do template. Nas duas, a tarefa é personalizar as mesmas páginas do portfólio, com o mesmo visual e sem publicar. Fixe a lista de páginas, o [checklist comum](EXERCICIO-SITE.md#checklist), quem executa e revisa cada modo e o limite de tempo por modo antes de começar. Não mude esses critérios durante a rodada. Faça instalação e configuração inicial antes do relógio, nos dois modos.
3. Faça a rodada **manual** com uma pessoa lendo o PDF e a folha de onboarding e editando o HTML diretamente, sem IA. Na rodada **wiki-seed**, use o mesmo PDF em `raw/` e as mesmas respostas de onboarding. Siga fontes → ingestão → wiki → site, com revisão humana. Não deixe a ingestão fora da medição e não reutilize conteúdo feito no outro modo. Registre a ordem e a experiência de quem executou cada modo; em outra rodada, inverta a ordem com um perfil equivalente ou use pessoas com experiência parecida para reduzir o efeito de já conhecer a tarefa.

### Cronometre e registre todas as tentativas

- **Tempo corrido:** inicie um relógio por modo na primeira ação com qualquer uma das duas fontes. Não pause nem zere em correções, retomadas ou esperas. Pare na aprovação do checklist, no limite combinado ou se a rodada for abandonada de vez. Registre o acumulado ao fim de cada tentativa. Inclua leitura, ingestão (se houver), edição, revisão, correções e retomadas.
- **Tempo humano ativo:** some os intervalos de trabalho da pessoa em cada tentativa, incluindo orientação do agente, conferência e correções. Não conte espera sem trabalho humano.
- **Tempo de agente:** anote quanto tempo o agente ficou rodando em cada tentativa. Se houver execuções simultâneas, conte cada intervalo de relógio uma vez. No manual, use `não se aplica`. Tempo ativo humano e tempo de agente podem se sobrepor: não some as duas medidas para chegar ao tempo corrido.
- **Checklist e status:** avalie cada item como aprovado ou reprovado e guarde o detalhe por ID da tentativa. Anote aprovados/total na linha ou `não avaliado` quando não houver como verificar. Use `aprovada` se todos os itens passarem, `reprovada` se a entrega foi avaliada e não passou, ou `interrompida` se parou antes de concluir. Em caso de parada, registre etapa, motivo e a última checagem verificável; mantenha essa linha mesmo quando houver retomada.

### Registro de tentativas

Antes da primeira tentativa de cada rodada, anote:

- ID da rodada, data, ordem dos modos, quem executa e quem revisa;
- commit do template, arquivos de entrada e seus hashes SHA-256, páginas em escopo, versão do checklist (commit) e limite de tempo;
- ambiente e, se houver agente, ferramenta, versão e modelo exato.

Use uma linha por tentativa ou retomada, mantendo o mesmo ID da rodada para os dois modos do par. Os campos abaixo são um molde vazio, não resultados.

| Rodada / tentativa | Modo | Etapa | Tempo corrido acumulado (min) | Humano ativo na tentativa (min) | Agente na tentativa (min) | Checklist (aprovados/total) | Status | Motivo da interrupção ou observações |
| --- | --- | --- | ---: | ---: | ---: | --- | --- | --- |
| | | | | | | | | |

### Leia o resultado

Para cada modo, use o tempo corrido da última linha e some o tempo humano ativo das suas tentativas. Se os dois modos passarem no mesmo checklist, subtraia o valor wiki-seed do valor manual separadamente para tempo corrido e trabalho humano ativo. Se um modo não passar, registre que a comparação ficou incompleta, com o que faltou e o tempo gasto; não calcule economia.

Relate o que aconteceu nesse perfil, nesse template e nesse ambiente. Citações dão rastreabilidade, mas não provam ganho. Estimativas de fornecedores não entram na conta. Como contexto externo, a [Wix estima 3 a 7 dias para criar um portfólio manualmente](https://pt.wix.com/blog/quanto-tempo-demora-criar-site). É uma estimativa comercial com outro escopo, não o tempo da rodada manual deste piloto. O protocolo e o checklist prontos não significam que o piloto foi executado: ele só fecha quando os dois modos forem tentados e todas as tentativas estiverem registradas.

### Piloto Lia Campos: 15/12/2026

Lia Campos é a personagem fictícia desta rodada, distinta da Joana Teste. O template inicial tinha os dados e o retrato sintético da Joana; as fontes novas não incluíam foto da Lia. O resultado medido usou o retrato neutro e ficou no clone local, sem substituir o exemplo do template.

Rodada `WS-2026-12-15-LIA-01`. Ordem prevista: wiki-seed e depois manual. A rodada manual não foi executada. A primeira rodada aconteceu em clone local, sem publicação, com OpenCode 1.19.6 (`opencode/deepseek-v4.1-flash-free`) em Linux, com assistência adicional por IA e checagem em Chrome. Sem participação ou revisão humana até este registro.

- **Template e checklist:** commit `8510bfd5752c6fa73257ccb4a67b29f585f48eb8`. Escopo: home, página de projetos e as quatro páginas de case existentes. Limite do piloto fixado antes de começar: 45 min. As chamadas do OpenCode tiveram limites técnicos separados (100 a 102 s), registrados como interrupções abaixo.
- **Entradas congeladas:** `perfil-linkedin-piloto.pdf` (perfil e trajetória fictícios), SHA-256 `a2d38264fcfee4bc2f14db8e9f414f7f98877b6c19b3e932ba468ae1349f1440`; `onboarding-lia-campos.md` (atuação, dois cases e um depoimento fictício), SHA-256 `9f663342f83db435fde76ba5010c29cf9fdb4009f54ca89485f765a3ec6c6d4d`.

| Tentativa | Modo e etapa | Tempo corrido acumulado | Humano ativo | Tempo de OpenCode | Checklist técnico | Status e observações |
| --- | --- | ---: | --- | ---: | --- | --- |
| W1 | Wiki-seed: ingestão | 1min40s | 0s; sem intervenção humana | 1min40s | Não avaliado | Interrompida pelo limite da chamada. O OpenCode extraiu o PDF e leu a folha de onboarding, sem gravar a wiki. |
| W2 | Wiki-seed: retomada da ingestão | 2min55s | 0s; sem intervenção humana | 25s | Não avaliado | Ingestão concluída. O OpenCode gravou o perfil com referências, os índices, a síntese e o log. |
| W3 | Wiki-seed: operação site no OpenCode | 4min47s | 0s; sem intervenção humana | 1min42s | Não avaliado | Interrompida pelo limite da chamada, com edição parcial da home. A operação autônoma do site não terminou. |
| W4 | Wiki-seed: conclusão assistida e revisão técnica | 7min07s | 0s; sem revisão humana | Não usado nesta etapa | 7/7 técnicos | HTML finalizado com assistência adicional por IA, usando apenas os fatos que a wiki compilou. A janela dessa etapa até a checagem durou 1min44s, não tempo ativo isolado do agente. Faltou revisão humana; não é uma rodada aprovada pelo protocolo. |
| M1 | Manual (sem IA) | Não medido | Não medido | Não se aplica | Não avaliado | Não executada. |

**Checagem técnica da saída assistida:** verifiquei (1) fatos e rastro das duas fontes, (2) lacunas sem invenção, (3) ausência de textos da Joana, (4) ausência de fotos, logos e imagens de exemplo, (5) ausência de contato e redes sem fonte, (6) links e âncoras válidos e (7) layout legível nas seis páginas a 390 e 1280 px, com CSS e JS intactos. Prova de mapeamento: trajetória com dois empregos e datas dentro do Sobre, sem nova seção Carreira; dois cases e um depoimento com nome e cargo; retrato neutro, duas páginas excedentes com `[FALTA: projeto]` e fora dos cartões. Nada publicado.

**Como ler os tempos:** 7min07s até a checagem técnica da saída assistida; dentro desse tempo, 3min47s em chamadas do OpenCode. Não compare como se fosse uma medição de ganho: os 3 a 7 dias da Wix são uma estimativa comercial para outro escopo, não uma rodada manual com as mesmas fontes, o mesmo template e o mesmo checklist.
