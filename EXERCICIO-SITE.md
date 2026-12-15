---
type: Guide
title: Exercício — do PDF do LinkedIn ao seu site
description: Passo a passo para trocar o conteúdo de exemplo do site pelo seu, a partir do PDF do LinkedIn, passando pela wiki.
tags: [exercício, linkedin, site]
timestamp: 2026-11-25T12:00:00Z
---

# Exercício: do PDF do LinkedIn ao seu site

Objetivo: ver o caminho fonte → wiki → site com os seus dados. O site de exemplo vem preenchido com a personagem fictícia Joana Teste e seu retrato sintético. Ele mostra onde entra cada informação. Ao personalizar, preserve o visual e substitua o conteúdo; se a nova pessoa não tiver foto nas fontes, use o retrato neutro. A [Lia Campos](ENSAIO.md#piloto-lia-campos-15122026) é a personagem do piloto independente, não do template.

Antes: repositório criado a partir do template e um agente configurado (veja `onboarding.md`). A velocidade depende do agente e do tamanho do perfil.

## O que vem de cada fonte

- **PDF do LinkedIn:** nome, headline, cidade, texto de Sobre e trajetória (cargos, empresas e datas). A trajetória entra no bloco Sobre da home; não é preciso criar uma seção Carreira.
- **Onboarding preenchido:** o que você faz hoje, os projetos que quer destacar e, opcionalmente, os depoimentos autorizados, com nome e cargo ou relação profissional de quem os escreveu.
- **Sem fonte:** sinalize a lacuna ou omita o campo. Não preencha com dados de exemplo.

## Passos

1. **Fonte.** Salve seu perfil do LinkedIn em PDF, pelo computador. Instruções atuais do LinkedIn: https://www.linkedin.com/help/linkedin/answer/a541960 (o recurso pode não estar disponível para todos os perfis). Se não funcionar, copie o texto do perfil para um `.md` ou `.txt`. Coloque o arquivo em `raw/` e preencha `onboarding.md`.
2. **Ingest.** Peça: "Siga o AGENTS.md. Rode a skill ingest sobre o arquivo de raw/ e as respostas do onboarding.md." Se o agente não ler PDF, peça para extrair o texto com `pdftotext`. Confira as páginas novas em `concepts/`: pessoa, experiências, projetos. Se algo estiver errado, corrija na wiki, não no site.
3. **Lacunas.** Peça: "Liste o que o site precisa (nome, cargo, apresentação, Sobre, projetos, contato) e a wiki ainda não tem." Responda o que quiser mostrar; o resto fica como lacuna.
4. **Site.** Peça: "Siga o AGENTS.md. Execute a operação site." A skill cobre a home (incluindo o bloco Sobre, as redes e "Ferramentas que eu uso"), `projetos`, as páginas de projeto e o rodapé. Onde a wiki não tem o dado, o texto vira `[FALTA: campo]` (nunca fica o texto da Joana). O agente entrega um relatório com preenchidos, `[FALTA]`, removidos e imagens que sobraram.
5. **Revisão.** Abra `site/index.html` e as outras páginas no navegador. Procure "Joana", empresas, depoimentos, e-mail e links de rede do exemplo, também no rodapé. Cada ocorrência visível deve estar trocada, removida ou marcada `[FALTA]`.
6. **Complete.** Preencha os `[FALTA]` na wiki (ou diga ao agente) e rode a operação site de novo. Se sobrar `[FALTA]` com dado que a wiki já tem, peça uma segunda passada: no teste, uma execução só nem sempre preenche tudo. Não reaproveite o retrato sintético da Joana para identificar outra pessoa. Se não houver retrato próprio, a imagem neutra (`foto-pendente.svg`) indica a lacuna; se quiser mostrar sua foto, coloque-a em `site/img/` e ajuste a referência. Troque também as outras imagens do exemplo, o agente não mexe nelas.
7. **Publicar é decisão sua.** Nada é publicado automaticamente. Contato e dados pessoais só entram se você pedir.

## Checklist

Use o mesmo checklist no exercício e nos dois modos do [piloto](ENSAIO.md#protocolo-de-medição-manual-vs-wiki-seed). Abra a home e as páginas em escopo no navegador. Marque aprovado ou reprovado por item; o site só passa com todos os itens aprovados.

- [ ] **Fatos conferidos.** Nome, cargo, apresentação, Sobre (incluindo trajetória), projetos, depoimentos em escopo e dados do rodapé batem com as fontes. Na wiki-seed, confira também se esses fatos chegaram ao site pela wiki e se a wiki bate com as fontes.
- [ ] **Lacunas sem invenção.** Se faltar um dado para um campo mantido no site, use `[FALTA: campo]` (ou placeholder neutro quando a lacuna for de imagem). Se o dado estiver na fonte e fizer parte do escopo, deixar `[FALTA]` reprova. Não invente texto, legendas, resultados ou dados de contato.
- [ ] **Sem texto da persona de exemplo.** Não sobraram nome, empresas, depoimentos, projetos, e-mail ou outros dados da Joana, inclusive em textos alternativos e no rodapé.
- [ ] **Sem imagens da persona de exemplo.** Retrato, logos e imagens de projetos do exemplo foram substituídos por elementos sustentados pela fonte, removidos ou trocados por placeholders neutros.
- [ ] **Contatos e redes conferidos.** Telefone e endereço só aparecem se autorizados e constarem na fonte. Links de redes e e-mails não apontam para a Joana nem para terceiros sem relação com a fonte; se não houver destino válido, remova o link ou deixe a lacuna explícita sem destino ativo.
- [ ] **Links e navegação funcionam.** Confira menus, âncoras, cartões e links do rodapé; nenhum aponta para página quebrada, seção removida ou destino de exemplo.
- [ ] **Layout intacto.** O visual e a estrutura do template foram preservados. Confira em tela larga e estreita se o novo conteúdo cabe e se as páginas continuam legíveis e navegáveis.

## Este exercício é um roteiro com revisão obrigatória

A operação site é uma primeira versão que você revisa: não espere um site pronto numa passada. Use o relatório do agente e o checklist acima. Se o agente travar ou deixar `[FALTA]` com dado disponível, faça a troca à mão na wiki e no HTML, ou peça uma página por vez (esta alternativa não foi testada).

## Como foi testado

Veja o [ensaio exploratório](ENSAIO.md#exercício-pdf--site-25112026), com o resultado e os limites, e o [registro do piloto assistido da Lia](ENSAIO.md#piloto-lia-campos-15122026). A comparação controlada ainda não tem resultado.
