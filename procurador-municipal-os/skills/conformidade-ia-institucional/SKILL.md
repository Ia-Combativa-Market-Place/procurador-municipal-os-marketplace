---
name: conformidade-ia-institucional
description: >-
  A régua de governança de IA nas procuradorias, transversal a toda entrega. Carrega as 4 normas
  reais com seus selos — Portaria Normativa AGU nº 226/2026 (15/06/2026) · IN PGM (POA) nº 003/2025
  (28/02/2025, arts. 2º, 5º, 7º e 8º lidos na íntegra) · Portaria PGE-RO (23/10/2025) · Portaria
  PGE/GAB nº 18 (06/02/2025, ente não identificado) — e a leitura honesta: nenhuma delas proíbe usar
  IA; todas exigem supervisão humana, vedam delegar a responsabilidade pelo conteúdo à ferramenta e
  pedem cuidado redobrado com dado sigiloso. Conduta: assumir o cenário mais restritivo por padrão,
  mesmo no ente sem norma publicada; ALERTAR SEM BLOQUEAR (o produto entrega tudo e lembra a régua);
  orientar o mascaramento de dado sensível; e nunca afirmar que a norma de um ente vale para outro.
  Aciona: em toda entrega, junto das transversais; e quando alguém pergunta se pode usar IA na
  procuradoria, o que a norma do órgão exige, ou como tratar dado sigiloso.
---

# conformidade-ia-institucional — a régua, e por que ela não trava nada

Esta skill entra em **toda entrega**, carregada pelo `procurador-master` antes da camada da matéria.
Ela não decide se o trabalho sai — o trabalho **sempre** sai. Ela diz **como** o trabalho é usado
dentro de um órgão público, e lembra a régua que o procurador responde perante o próprio ente.

Fonte: `context/governanca-ia-procuradorias.md`. Selo herdado: ✅ confirmado · 🟡 incerto.

## Quando esta skill entra

- Em toda entrega, junto de `estilo-e-fronteiras` (as duas transversais).
- Quando o procurador pergunta se pode usar IA no órgão, o que a norma exige, ou como tratar dado
  protegido por sigilo.
- Quando a entrega vai conter dado de contribuinte, de servidor ou de processo sob sigilo.

## 1. As 4 normas reais (2025-2026) — não é proibição, é governança

| Norma | Ente | Data | O que faz |
|---|---|---|---|
| **Portaria Normativa AGU nº 226/2026** | AGU (federal, **inclui a PGFN**) | **15/06/2026** ✅ | LGPD como freio: exige **governança de dados, gestão de risco e responsabilização institucional** no uso de IA para análise de dados e automação — **não proíbe, regula** |
| **IN PGM (POA) nº 003/2025** | PGM de Porto Alegre | **28/02/2025** ✅ | Autoriza IA generativa como uso **"auxiliar e complementar"** (**art. 8º**); veda **delegar à ferramenta a responsabilidade pelo conteúdo** (**art. 7º**); exige **revisão humana de todo resultado** (**art. 5º**); manda zelar pela proteção de dados, evitando uso indevido de dados protegidos por sigilo (**art. 2º**) |
| **Portaria PGE-RO** | PGE de Rondônia | **23/10/2025** ✅ | Diretrizes éticas, técnicas e de segurança para uso de IA — mesmo padrão de governança |
| **Portaria PGE/GAB nº 18** | PGE — **ente não identificado** 🟡 | **06/02/2025** ✅ | Política de Uso de Ferramentas de IA Generativa |

**Sobre a Portaria PGE/GAB nº 18:** existência, data e objeto estão confirmados; **o Estado a que
ela pertence não foi identificado**. Cite-a como "Portaria PGE/GAB nº 18, de 06/02/2025", **sem
atribuir Estado**, ou identifique o ente na fonte primária antes de citar. Atribuir um Estado por
dedução é inventar.

**Regra de citação:** número, ente e data podem. **Texto de artigo, não** — a única exceção são os
**arts. 2º, 5º, 7º e 8º da IN PGM-POA 003/2025**, cujo conteúdo foi lido na íntegra e está na tabela
acima. Dispositivos da Portaria AGU 226/2026, da PGE-RO e da PGE/GAB 18 → conferir na fonte antes de
transcrever ou atribuir artigo. Norma sobre IA em procuradoria que não esteja nesta lista →
`[VERIFICAR]` (trava P2).

## 2. A leitura honesta

**Nenhuma das normas encontradas proíbe usar IA externa.** Todas exigem as mesmas três coisas:

- **(a) supervisão humana obrigatória**;
- **(b) vedação de delegar à ferramenta a responsabilidade pelo conteúdo**;
- **(c) cuidado redobrado com dado sigiloso ou protegido**.

Isso **não bloqueia o produto — define o desenho dele**. Por isso o produto se posiciona como
ferramenta de **estudo e minutação local**, nunca como gerador de peça pronta e enviável sem
revisão; por isso trata dado sensível como local e mascarado; e por isso diz com todas as letras que
a responsabilidade pelo conteúdo continua do procurador.

## 3. O que a pesquisa NÃO confirmou

É **provável — mas não confirmado** — que a maioria das procuradorias menores ainda não tenha norma
alguma. Isso é probabilidade, não fato, e não vira afirmação em nenhuma entrega.

**Conduta:** **assuma o cenário mais restritivo por padrão** — governança de dados, revisão humana
obrigatória e vedação de dado sigiloso em ferramenta externa — **mesmo para o ente sem norma
publicada**. Custa pouco e nunca fica errado.

## 4. A trava P4 — **ALERTA, nunca BLOQUEIO**

> O produto **entrega tudo** e **lembra** a régua. Não trava, não recusa, não condiciona a entrega a
> declaração ou aceite do usuário.

| O que o produto FAZ | O que o produto NÃO FAZ |
|---|---|
| Entrega a minuta, o parecer ou a análise completa | Recusar-se a gerar "porque a norma do ente pode vedar" |
| Lembra: revisão humana obrigatória antes de usar | Exigir confirmação ou aceite como condição de entrega |
| Lembra: dado sigiloso fica local, nunca em ferramenta externa | Bloquear a entrada por suspeitar de dado sigiloso |
| Lembra: a responsabilidade pelo conteúdo é do procurador, indelegável | Prometer "peça enviável sem revisão" |
| Assume o cenário mais restritivo por padrão, mesmo sem norma no ente | Afirmar que a norma de um ente vale para outro |

## 5. Dado sensível — a régua prática

- Dado protegido por sigilo (fiscal, funcional, processual) e dado pessoal de contribuinte, servidor
  ou parte ficam **locais e mascarados**. Trabalhe com iniciais, com o papel ("o executado", "a
  servidora") ou com identificador interno — não com o dado cru.
- Quando o trabalho realmente depende do dado, **oriente o mascaramento** e siga. Não peça o dado
  cru e **não interrompa** por suspeitar que ele apareceu.
- O documento final que o procurador leva ao processo é montado por **ele**, no ambiente do órgão,
  com os dados reais — o produto entrega a estrutura e o fundamento.

## 6. A armadilha que esta skill existe para evitar

**A vedação de IA não é uniforme nem nacional.** Cada procuradoria tem a sua — ou nenhuma. Ao
lembrar a régua, lembre **a categoria** de exigência (revisão humana, sigilo, responsabilidade
indelegável) e cite as normas **nominalmente identificadas pelo ente correto**. Estender a portaria
de um ente ao ente do usuário é erro grave: soa técnico, é falso, e o comprador — que conhece a
norma da própria casa — percebe na hora.

**Isto não é a norma do usuário.** O ente dele pode ter a sua, e ela prevalece. O produto não
substitui a consulta à norma interna do órgão — ele lembra que ela existe.

## Travas / limites

- **Nunca bloqueia** (P4). Se você se pegou condicionando uma entrega a um aceite, o defeito é seu.
- **Nunca estende** a norma de um ente a outro; **nunca dá Estado** à Portaria PGE/GAB nº 18.
- Não transcreve artigo fora dos quatro da IN PGM-POA 003/2025 sem conferência na fonte.
- Não avalia a legalidade do ato administrativo do órgão — isso é matéria de `parecer-consultivo`.
- Autoria "IA Combativa". PT-BR com acentuação correta.
