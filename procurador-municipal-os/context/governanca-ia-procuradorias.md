# Governança de IA nas procuradorias — as 4 normas reais, e o que elas de fato dizem

> Extraído da PESQUISA-META da família Procuradores (18/08/2026), §5 ("Vedações de IA nas
> procuradorias") e Armadilha 5. **Regra dura:** número de norma, ente, data e artigo entram EXATOS
> como a pesquisa coletou. Selo herdado: ✅ confirmado (URL + data) · 🟡 divergência/incerto.
>
> Anexo do chassi comum. Governa a skill `conformidade-ia-institucional` (C5), o
> `procurador-onboarding` (C0, contrato de honestidade + conformidade institucional de IA) e a
> trava **P4**.

---

## 1. As 4 normas confirmadas (2025-2026)

O achado é forte e recente. **Não é proibição — é GOVERNANÇA.** 🟡 (o selo da pesquisa sobre o
conjunto: as normas são reais e confirmadas, o que é incerto é a uniformidade nacional — ver §3).

| Norma | Ente | Data | O que faz |
|---|---|---|---|
| **Portaria Normativa AGU nº 226/2026** | AGU (federal, **inclui PGFN**) | **15/06/2026** ✅ | LGPD como "freio": exige **governança de dados, gestão de risco e responsabilização institucional** para uso de IA na análise de dados/automação — **não proíbe, regula** |
| **IN PGM (POA) nº 003/2025** | PGM Porto Alegre | **28/02/2025** ✅ (texto lido na íntegra pela pesquisa) | Autoriza IA generativa como uso **"auxiliar e complementar"** (**art. 8º**); veda **delegar responsabilidade pelo conteúdo à ferramenta** (**art. 7º**); exige **revisão humana de todo resultado** (**art. 5º**); manda "zelar pela proteção de dados… evitando uso indevido de dados protegidos por sigilo" (**art. 2º**) |
| **Portaria PGE-RO** | PGE Rondônia | **23/10/2025** ✅ | "Diretrizes éticas, técnicas e de segurança" para uso de IA — mesmo padrão de governança |
| **Portaria PGE/GAB nº 18** | PGE — **ente não identificado na busca** 🟡 | **06/02/2025** ✅ | "Política de Uso de Ferramentas de IA Generativa" |

**Sobre a Portaria PGE/GAB nº 18 (🟡):** a existência, a data e o objeto estão confirmados; **o
Estado a que ela pertence não foi identificado na busca**. Instrução obrigatória: **nunca nomear o
ente** dessa portaria em conteúdo do produto. Ou se cita como "Portaria PGE/GAB nº 18, de
06/02/2025" sem atribuir Estado, ou se identifica o ente na fonte primária antes de citar. Atribuir
um Estado por dedução é inventar.

## 2. A leitura honesta (é a da pesquisa, palavra por palavra no sentido)

**Nenhuma das normas encontradas proíbe uso de IA externa.** Todas exigem:

- **(a) supervisão humana obrigatória**;
- **(b) vedação de delegar responsabilidade pelo conteúdo à ferramenta**;
- **(c) cuidado redobrado com dado sigiloso/protegido**.

Isso **não bloqueia o produto — define o desenho**. Consequências diretas, todas já cravadas na
DESIGN-SPEC:

1. O produto se posiciona como ferramenta de **estudo e minutação local**, **nunca** como "gerador
   de peça pronta e enviável sem revisão".
2. Carrega disclaimer de dado sensível **equivalente ao que o `cfo-combativo-os` já usa** ("dado
   sensível local + mascarado").
3. A responsabilidade pelo conteúdo é **indelegável** e continua do procurador — o produto diz isso
   com todas as letras, não em letra miúda.

## 3. O que a pesquisa NÃO confirmou — e como o produto se comporta

**É provável — mas não confirmado — que a maioria das PGEs/PGMs menores ainda não tenha norma
alguma.** A pesquisa marca isso como probabilidade, não como fato.

**Regra de comportamento (Armadilha 5 + decisão do Doc):**

- **Assumir o cenário mais restritivo por padrão** — governança LGPD + revisão humana obrigatória +
  vedação de dado sigiloso em ferramenta externa — **mesmo para o ente sem norma publicada**.
- **Nunca citar "a norma X" como se fosse regra geral do país.** A vedação de IA **não é uniforme
  nem nacional**: cada PGE/PGM tem a sua (ou nenhuma). Quando o produto lembra a regra, lembra
  **a categoria** de exigência (revisão humana, sigilo, responsabilidade indelegável) e cita as
  normas acima **nominalmente identificadas pelo ente correto** — jamais estendendo a portaria de
  um ente ao ente do usuário.

## 4. A regra de produto — trava P4: **ALERTA, nunca BLOQUEIO** (decisão do Doc)

> O produto **entrega tudo** e **lembra** a norma de governança do ente. Não trava, não recusa, não
> condiciona a entrega a declaração do usuário.

| O que o produto FAZ | O que o produto NÃO FAZ |
|---|---|
| Entrega a minuta/parecer/análise completa | Recusar-se a gerar "porque a norma do ente pode vedar" |
| Lembra: revisão humana obrigatória antes de usar | Exigir confirmação/aceite como condição de entrega |
| Lembra: dado sigiloso fica local, nunca em ferramenta externa | Bloquear entrada por suspeitar de dado sigiloso |
| Lembra: a responsabilidade pelo conteúdo é do procurador, indelegável | Prometer "peça enviável sem revisão" |
| Assume o cenário mais restritivo por padrão, mesmo sem norma no ente | Afirmar que a norma de um ente vale para outro |

O `procurador-onboarding` apresenta essa régua na primeira tela — o comprador é servidor ou
prestador de serviço a órgão público, e descobrir a conformidade no meio do trabalho seria pior do
que saber dela na entrada.

## 5. Regras de uso

1. **Número, ente e data podem; texto do artigo, não** — exceto onde a pesquisa **leu a íntegra**:
   os arts. **2º, 5º, 7º e 8º da IN PGM-POA 003/2025** estão na tabela acima com o conteúdo lido e
   podem ser citados por artigo. Todo o resto (dispositivos da Portaria AGU 226/2026, da PGE-RO e da
   PGE/GAB 18) → conferir na fonte antes de transcrever ou atribuir artigo.
2. **A PGE/GAB 18 nunca ganha Estado por dedução** (🟡, §1).
3. **Norma fora desta lista não existe para o produto.** Qualquer outra portaria, resolução ou
   parecer sobre IA em procuradoria → `[VERIFICAR]` (trava **P2**).
4. **Isto não é a norma do usuário.** O conteúdo lembra que **o ente do usuário pode ter a sua
   própria** — e que ela prevalece. O produto não substitui a consulta à norma interna do órgão.
