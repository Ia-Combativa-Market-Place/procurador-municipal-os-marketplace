---
name: defesa-do-ente-contestacao
description: >-
  A contestação do Município em ação proposta contra o ente — com a indenizatória por
  responsabilidade civil do Estado como caso central. Monta a peça em cinco blocos que não se
  misturam: (1) as prerrogativas no fluxo, com o prazo em dobro do CPC 183 contado da intimação
  pessoal e a checagem obrigatória da exceção do §2º, e a remessa necessária do CPC 496 com os
  três degraus de dispensa do §3º; (2) as preliminares processuais, cada uma com o dispositivo
  conferido antes de entrar; (3) o mérito da responsabilidade — o que o autor precisa provar e as
  excludentes que o ente alega; (4) ônus e prova a produzir; (5) o risco de sucumbência calculado
  pelas faixas escalonadas do CPC 85 §3º com a soma por degraus do §5º. Base fora dos anexos sai
  marcada [VERIFICAR] — nesta camada isso é frequente por desenho, não por falha. Aciona:
  "contestação do ente", "fui citado em ação contra o ente", "defesa em ação de responsabilidade
  civil do Estado", "preliminares da Fazenda", "o prazo aqui é em dobro?".
---

# defesa-do-ente-contestacao — a peça de resposta do ente

Este produto atende o **Município**. A ação chegou contra o ente e a procuradoria tem de
responder. Esta skill monta a estrutura da contestação e — mais importante — separa o que já está
lastreado nos anexos do que precisa ser conferido na fonte antes de entrar na peça.

**Aviso de calibragem, dito de saída:** a responsabilidade civil do Estado é matéria de fundo
constitucional e jurisprudencial, e **os anexos deste produto cobrem o processo, não esse fundo**.
Por isso esta skill marca `[VERIFICAR]` com frequência. Isso não é lacuna do trabalho — é a trava
**P2** funcionando: número lembrado de cor em peça de procuradoria é o defeito que o comprador
enxerga primeiro.

## Quando esta skill entra

- O ente foi citado em ação de conhecimento e o prazo de resposta está correndo.
- Ação indenizatória, obrigação de fazer, anulatória de ato administrativo ou declaratória contra
  o Município, fora das esteiras próprias (execução fiscal, mandado de segurança, saúde, massa).
- O procurador quer o mapa do que alegar, em que ordem, e o custo de perder.

## Bloco 1 — as prerrogativas no fluxo (o que se decide antes de escrever)

Três checagens, nesta ordem, antes da primeira linha:

**Prazo (CPC art. 183, verbatim em `context/prerrogativas-cpc.md`).** O ente goza de prazo em
dobro para todas as suas manifestações processuais, **contado da intimação pessoal** — e a
intimação pessoal se faz por carga, remessa ou meio eletrônico (§1º), não pela publicação.

⚠️ **A checagem do §2º é obrigatória e não é formalidade (trava P7):** *"Não se aplica o benefício
da contagem em dobro quando a lei estabelecer, de forma expressa, prazo próprio para o ente
público."* Antes de afirmar tempestividade, pergunte: **existe lei específica fixando prazo próprio
para o ente neste procedimento?** Se existe, o dobro não incide. É a prerrogativa que mais se perde
por ser tratada como automática.

**Remessa necessária (CPC art. 496).** Ainda não é hora de aplicá-la, mas é hora de saber se ela
existirá: a sentença proferida contra o ente está sujeita ao duplo grau (inciso I) **salvo** se a
condenação ou o proveito econômico for de **valor certo e líquido** inferior ao degrau do §3º —
**1.000 salários-mínimos** (União e autarquias/fundações federais) · **500** (Estados, DF, suas
autarquias/fundações e Municípios que sejam capitais) · **100** (todos os demais Municípios e suas
autarquias/fundações). O degrau é definido pelo **ente**, não pelo valor isolado; identifique qual
é o do Município logo no início. Condenação ilíquida **não** dispensa a remessa.

O §4º é a **segunda porta**, independente do valor: não há remessa quando a sentença se funda em
súmula de tribunal superior (I), acórdão em repetitivo do STF ou do STJ (II), IRDR ou IAC (III), ou
**orientação vinculante firmada no âmbito administrativo do próprio ente** (IV). O inciso IV liga
esta peça ao trabalho consultivo da casa — ver `acoes-de-massa` e `parecer-consultivo`.

**Tese viável (trava P3).** Antes de escolher a linha de defesa, rode-a pelo
`suprema-corte-fazendaria`. Tese institucional já superada em repetitivo ou súmula não vira
contestação: vira aviso e linha alternativa.

## Bloco 2 — preliminares (o que fecha o processo sem discutir o mérito)

Cada preliminar entra **com o dispositivo conferido**; nenhuma entra pelo nome.

| Preliminar | O que se alega | Lastro |
|---|---|---|
| Ilegitimidade passiva | O ente demandado não é o competente para a obrigação pedida | Depende da matéria. Em saúde, atenção: `saude-judicializada` — a solidariedade do **Tema 793/STF** derruba a alegação em bloco |
| Incompetência | Juízo ou foro inadequado para a causa contra o ente | `[VERIFICAR]` — dispositivo na fonte |
| Prescrição / decadência | Pretensão contra a Fazenda extinta pelo decurso do prazo | `[VERIFICAR]` — **o prazo quinquenal contra a Fazenda e a norma que o fixa não constam dos anexos**; conferir antes de alegar |
| Falta de interesse ou de pressuposto | Via inadequada, ausência de pretensão resistida, inépcia | `[VERIFICAR]` |
| Litisconsórcio necessário | A obrigação exige a presença de outro ente | `[VERIFICAR]`; em saúde, ver `saude-judicializada` |

**Nenhuma preliminar sai só porque cabe.** Preliminar que o juízo rejeita em bloco custa
credibilidade no mérito — escolha as que têm fato concreto por trás.

## Bloco 3 — o mérito da responsabilidade civil do Estado

⚠️ **`[VERIFICAR]` estrutural desta skill.** A base constitucional da responsabilidade objetiva do
Estado, sua redação e os precedentes que a delimitam **não constam dos anexos deste produto**
(controle negativo aplicado: o único "art. 37" do `context/` é o da LEF, sobre auxiliar da Justiça,
matéria diversa). O produto entrega abaixo **a arquitetura do que se discute**; o dispositivo, o
tema e a súmula de cada linha vêm da fonte primária, conferidos pelo procurador.

**O que o autor tem de demonstrar** (roteiro de ataque a cada elemento):

1. **Conduta imputável ao ente** — ação de agente ou omissão de dever concreto. Distinga: a defesa
   de conduta **comissiva** ataca o nexo; a de **omissão** ataca antes o dever — qual norma impunha
   ao ente aquele agir específico, e não um dever genérico. `[VERIFICAR]` o regime aplicável.
2. **Dano** — existente, certo e mensurável. Dano hipotético, futuro incerto ou mero aborrecimento
   não indeniza. Ataque o **quantum** ainda que se conteste o dever: contestar só o *an* e silenciar
   sobre o *quantum* entrega a conta.
3. **Nexo causal** — é aqui que a maioria das defesas ganha ou perde. Aponte a causa real do dano.
4. **Excludentes** — culpa exclusiva da vítima, fato exclusivo de terceiro, caso fortuito ou força
   maior; e, onde couber, a redução por concorrência. Cada uma com `[VERIFICAR]` na fonte antes de
   nomear: são teses de construção jurisprudencial, e citá-las com tema ou súmula errada é pior do
   que sustentá-las pelo fato.

**Ordem que funciona:** fato → excludente → nexo → *quantum*. Nunca comece pelo *quantum*: discutir
valor antes de negar o dever soa como concessão.

## Bloco 4 — prova

Diga **o que o ente vai provar e como**, no corpo da contestação e no pedido de provas: documento
administrativo que demonstre o agir do ente, laudo técnico, prova pericial quando o nexo é técnico,
testemunha do procedimento. O ônus da prova e sua eventual redistribuição têm dispositivo próprio no
CPC — **fora dos anexos**: `[VERIFICAR]` antes de citar artigo. Alegar sem requerer prova é entregar
o ponto na instrução.

## Bloco 5 — o custo de perder (CPC art. 85, verbatim no anexo)

Calcule antes de decidir a estratégia — e leve o número à autoridade quando houver espaço para
acordo ou reconhecimento:

- As faixas do **§3º** vão de 10-20% (até 200 SM) a 1-3% (acima de 100.000 SM), e o **§5º** manda
  aplicar a **faixa inicial e, no que exceder, a subsequente, sucessivamente** — soma por degraus,
  como imposto de renda, **nunca** um percentual único sobre o todo.
- O **§6º-A proíbe** apreciação equitativa quando o valor é líquido ou liquidável, salvo nas
  hipóteses do §8º; e no §8º o **§8º-A** impõe piso (tabela da Seccional da OAB ou 10% do §2º, o que
  for maior). Não há honorário simbólico contra a Fazenda fora dessas regras.
- O **§6º** estende os limites à improcedência e à sentença sem resolução de mérito.
- O **§7º** exclui honorários no cumprimento de sentença **não impugnado** que enseje precatório —
  dado operacional: impugnar sem tese cria a verba que a lei dispensaria.

Honorários **em favor do procurador** (§19) dependem de lei do ente: `honorarios-da-fazenda`, trava
P5 — nunca presuma.

## Travas desta skill

- **P2** — dispositivo, tema, súmula ou valor sem lastro no `context/` sai `[VERIFICAR]`, jamais
  escrito de memória. Nesta skill isso alcança a base da responsabilidade civil do Estado, a
  prescrição contra a Fazenda e as excludentes: são marcações **por desenho**.
- **P7** — nenhuma afirmação de prazo em dobro sem a checagem do CPC 183 §2º.
- **P3** — a linha de defesa passa pelo `suprema-corte-fazendaria` antes de virar peça.
- **P5** — honorários do procurador e regime de servidores nunca por analogia.
- **P1** — nenhuma matéria substantiva de outra esfera entra, nem como exemplo.
- **P4** — a minuta sai completa e sai com o lembrete: revisão humana obrigatória, responsabilidade
  pelo conteúdo indelegável do procurador.

## Cross-links

`prerrogativas-processuais` (183/496 aprofundados) · `honorarios-da-fazenda` (85 e a lei do ente) ·
`lindb-como-metodo` (defesa de ato administrativo antigo: LINDB arts. 22, 23 e 24) ·
`saude-judicializada` (a indenizatória de saúde tem esteira própria) · `acoes-de-massa` (a mesma
tese repetida) · `mandado-de-seguranca-defesa` (rito próprio) · `precatorios-e-rpv` (o que a
condenação vira no fim) · `conformidade-ia-institucional` (a peça sai do gabinete) ·
`suprema-corte-fazendaria` (**QA obrigatória no fecho**) · `estilo-e-fronteiras`.
Fora da casa: `civel-adv-os` (o contencioso pela ótica privada) · `juris-adv-os` (validação de
citação).
