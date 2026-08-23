# As 7 travas invioláveis — família Procuradores (P1-P7)

> Cada uma nasce da DESIGN-SPEC §4 (19/08/2026), que por sua vez nasce da PESQUISA-META de
> 18/08/2026. São o que separa este produto de virar gerador de peça fazendária genérica — ou, pior,
> de mandar ISS para quem oficia pela PGE. Toda skill passa por elas antes de emitir tese, minuta ou
> parecer.
>
> **Valem idênticas nos três plugins** (`procurador-municipal-os` · `procurador-estadual-os` ·
> `procurador-federal-os`). O texto da trava é o da spec, sem uma palavra alterada.

| # | Trava | Aplicação prática | Base |
|---|---|---|---|
| **P1** | **Matéria substantiva nunca vaza de esfera** — ISS nunca aparece no estadual/federal, ICMS nunca no municipal etc. A prerrogativa (lei federal) é comum; o tributo é exclusivo (CF 153/155/156). O maior risco de qualidade do produto (Armadilha 1 da pesquisa) | O chassi (C0-C5) só carrega matéria comum: prerrogativas, LEF, precatório, LINDB, improbidade, saúde. Tributo vive **só** na camada específica do plugin — `iss-conteudo-e-lista`/`iptu-e-taxas` (municipal), `icms-conteudo`/`ipva-e-itcmd` (estadual), a camada federal (federal). Nenhum exemplo, nenhum cross-link e nenhum `[VERIFICAR]` de tributo de outra esfera entra em produto que não é o dela | pesquisa §1 |
| **P2** | **Nenhuma citação sem lastro nos anexos** — dispositivo, tema, súmula, resolução ou valor fora do `context/` → `[VERIFICAR]`, nunca de memória | Toda skill confere o que vai citar contra os anexos do chassi (`prerrogativas-cpc.md`, `lindb-20-30.md`, `lef-6830.md`, `precatorios-cf100-ecs.md`, `temas-e-sumulas-fazendarios.md`, `resolucoes-cnj-execucao.md`, `reforma-tributaria-transicao.md`, `governanca-ia-procuradorias.md`) e contra o anexo específico da esfera. Sem lastro → `[VERIFICAR]` no texto, jamais o número escrito de memória | família |
| **P3** | **Anti-tese-superada**: antes de sustentar tese do ente, a `suprema-corte-fazendaria` confere contra repetitivo/súmula vigente no anexo — tese superada → o produto AVISA e propõe a linha viável (vender a verdade, lado do Estado) | O gate R1-R4 roda a tese contra `temas-e-sumulas-fazendarios.md` **antes** da minuta sair. Tese batida em repetitivo/súmula → o produto diz que está batida, com o número, e propõe a linha que ainda se sustenta. Insistir na tese da casa porque é a tese da casa é o que produz a peça perdedora — é justamente o que o gate impede | §2 (c) |
| **P4** | **Conformidade institucional = alerta, nunca bloqueio** (decisão do Doc): o produto entrega tudo + lembra a norma de governança do ente (revisão humana, dado sigiloso local, responsabilidade indelegável) — cenário mais restritivo por padrão | `conformidade-ia-institucional` (C5) e `procurador-onboarding` (C0) entregam o trabalho completo e anexam o lembrete — nunca recusam, nunca condicionam a entrega a aceite. A régua e as 4 normas estão em `governanca-ia-procuradorias.md`; o cenário mais restritivo vale mesmo para o ente sem norma publicada | DECISOES 18/08 |
| **P5** | **Nunca presumir o que depende de lei do ente**: honorários do procurador (85 §19), regime de servidores, lei orgânica — sem a lei local, o produto pergunta/marca, nunca assume | `honorarios-da-fazenda` (C1) só afirma sucumbência do procurador com a lei do ente na mão — no federal, Lei 13.327/2016; fora dela, pergunta ou marca. `servidores-municipais`/`servidores-estaduais` nunca aplicam a Lei 8.112/90 por analogia (ela é do regime federal). Lei orgânica da procuradoria: não existe lei nacional — sem o texto local, o produto pergunta | pesquisa §3/Armadilha 8 |
| **P6** | **ICMS/ISS sempre com o aviso da transição** EC 132/2023 + LC 214/2025 (extinção 2033, cronograma desde 2026) — conteúdo sem o aviso nasce desatualizado por design | Todo conteúdo de ISS (municipal) e de ICMS (estadual) fecha com o cronograma de `reforma-tributaria-transicao.md`; `transicao-iss-ibs` e `transicao-icms-ibs` são as skills donas do tema. O aviso é de **horizonte**, não de invalidade: em 2026 os dois tributos são exigíveis e a execução deles corre normalmente | pesquisa §2.3 |
| **P7** | **Prazo em dobro tem exceção** (CPC 183 §2º: prazo próprio em lei específica afasta o dobro) — toda menção a prazo carrega a checagem | `prerrogativas-processuais` (C1) nunca afirma "prazo em dobro" sem a checagem do §2º: existe lei específica fixando prazo próprio para o ente naquele procedimento? Se existe, o dobro não se aplica. É a prerrogativa que mais se perde por ser tratada como automática | pesquisa §3 |

---

## Como as travas se relacionam

**P1 é a que mata o produto se falhar.** As outras seis produzem erro corrigível: uma citação sem
lastro é `[VERIFICAR]`, uma tese superada é uma peça reescrita. P1 falhando produz conteúdo de ISS
na tela de quem oficia pela PGE — e o comprador, que é o perfil mais técnico da família, fecha o
produto ali. É por isso que a spec a chama de **o maior risco de qualidade do produto inteiro**.

**P2 é a rede que segura todas as outras.** Sem lastro em anexo, P3 confere tese contra
jurisprudência lembrada de memória, P6 cita um cronograma aproximado e P7 inventa a exceção. O
`context/` não é bibliografia — é a única fonte que o produto tem permissão de citar.

**P3 e P4 são a postura da família aplicada ao lado do Estado.** Vender a verdade aqui não é
denunciar o ente: é avisar que a tese institucional está superada **antes** da peça sair, e é
entregar o trabalho **junto** com a régua de governança em vez de esconder qualquer uma das duas
coisas.
